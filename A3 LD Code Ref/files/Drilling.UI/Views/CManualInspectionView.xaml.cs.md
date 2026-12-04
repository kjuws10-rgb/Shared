# Drilling.UI/Views/CManualInspectionView.xaml.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 1ae1e0ec14397888be6f3d084c575f7c210c34af |
| 원본 SHA256 | 52be416cb1f654c0cb1957a73e584282166f11d230e5ae98baab2a210c065509 |
| 파일 분류 | code |
| 원본 크기/행 | 101,245 bytes / 1,344 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/ed912554c316618c102c.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CManualInspectionView | ClassDeclaration | 18–1344 | CManualInspectionView: UserControl |
| Choice | RecordDeclaration | 20–23 | Choice |
| ScatterGroup | RecordDeclaration | 24–24 | ScatterGroup |
| WorkspaceViewBookmark | RecordDeclaration | 25–68 | WorkspaceViewBookmark |
| GridRow | ClassDeclaration | 69–82 | GridRow: INotifyPropertyChanged |
| FilterProjection | RecordStructDeclaration | 96–96 | FilterProjection |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| ToString | MethodDeclaration | L22–22 | string Drilling.UI.Views.CManualInspectionView.Choice.ToString() |
| RecipeId | PropertyDeclaration | L27–27 | string Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.RecipeId |
| get_RecipeId | GetAccessorDeclaration | L27–27 | string Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.RecipeId.get |
| set_RecipeId | InitAccessorDeclaration | L27–27 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.RecipeId.init |
| RunId | PropertyDeclaration | L28–28 | string Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.RunId |
| get_RunId | GetAccessorDeclaration | L28–28 | string Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.RunId.get |
| set_RunId | InitAccessorDeclaration | L28–28 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.RunId.init |
| CoordinateSignature | PropertyDeclaration | L29–29 | string Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.CoordinateSignature |
| get_CoordinateSignature | GetAccessorDeclaration | L29–29 | string Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.CoordinateSignature.get |
| set_CoordinateSignature | InitAccessorDeclaration | L29–29 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.CoordinateSignature.init |
| Keys | PropertyDeclaration | L30–30 | string[] Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Keys |
| get_Keys | GetAccessorDeclaration | L30–30 | string[] Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Keys.get |
| set_Keys | InitAccessorDeclaration | L30–30 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Keys.init |
| FocusKey | PropertyDeclaration | L31–31 | string? Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.FocusKey |
| get_FocusKey | GetAccessorDeclaration | L31–31 | string? Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.FocusKey.get |
| set_FocusKey | InitAccessorDeclaration | L31–31 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.FocusKey.init |
| ReferenceKey | PropertyDeclaration | L32–32 | string? Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ReferenceKey |
| get_ReferenceKey | GetAccessorDeclaration | L32–32 | string? Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ReferenceKey.get |
| set_ReferenceKey | InitAccessorDeclaration | L32–32 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ReferenceKey.init |
| Cell | PropertyDeclaration | L33–33 | int Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Cell |
| get_Cell | GetAccessorDeclaration | L33–33 | int Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Cell.get |
| set_Cell | InitAccessorDeclaration | L33–33 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Cell.init |
| Head | PropertyDeclaration | L34–34 | int Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Head |
| get_Head | GetAccessorDeclaration | L34–34 | int Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Head.get |
| set_Head | InitAccessorDeclaration | L34–34 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Head.init |
| Judge | PropertyDeclaration | L35–35 | string Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Judge |
| get_Judge | GetAccessorDeclaration | L35–35 | string Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Judge.get |
| set_Judge | InitAccessorDeclaration | L35–35 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Judge.init |
| Source | PropertyDeclaration | L36–36 | string Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Source |
| get_Source | GetAccessorDeclaration | L36–36 | string Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Source.get |
| set_Source | InitAccessorDeclaration | L36–36 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Source.init |
| Query | PropertyDeclaration | L37–37 | string Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Query |
| get_Query | GetAccessorDeclaration | L37–37 | string Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Query.get |
| set_Query | InitAccessorDeclaration | L37–37 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Query.init |
| Sort | PropertyDeclaration | L38–38 | string Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Sort |
| get_Sort | GetAccessorDeclaration | L38–38 | string Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Sort.get |
| set_Sort | InitAccessorDeclaration | L38–38 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Sort.init |
| Page | PropertyDeclaration | L39–39 | int Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Page |
| get_Page | GetAccessorDeclaration | L39–39 | int Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Page.get |
| set_Page | InitAccessorDeclaration | L39–39 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Page.init |
| MapZoom | PropertyDeclaration | L40–40 | double Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.MapZoom |
| get_MapZoom | GetAccessorDeclaration | L40–40 | double Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.MapZoom.get |
| set_MapZoom | InitAccessorDeclaration | L40–40 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.MapZoom.init |
| MapPan | PropertyDeclaration | L41–41 | Vector Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.MapPan |
| get_MapPan | GetAccessorDeclaration | L41–41 | Vector Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.MapPan.get |
| set_MapPan | InitAccessorDeclaration | L41–41 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.MapPan.init |
| ScatterScope | PropertyDeclaration | L42–42 | string Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterScope |
| get_ScatterScope | GetAccessorDeclaration | L42–42 | string Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterScope.get |
| set_ScatterScope | InitAccessorDeclaration | L42–42 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterScope.init |
| ScatterHead | PropertyDeclaration | L43–43 | int Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterHead |
| get_ScatterHead | GetAccessorDeclaration | L43–43 | int Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterHead.get |
| set_ScatterHead | InitAccessorDeclaration | L43–43 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterHead.init |
| ScatterOriginal | PropertyDeclaration | L44–44 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterOriginal |
| get_ScatterOriginal | GetAccessorDeclaration | L44–44 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterOriginal.get |
| set_ScatterOriginal | InitAccessorDeclaration | L44–44 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterOriginal.init |
| ScatterFollowSelection | PropertyDeclaration | L45–45 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterFollowSelection |
| get_ScatterFollowSelection | GetAccessorDeclaration | L45–45 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterFollowSelection.get |
| set_ScatterFollowSelection | InitAccessorDeclaration | L45–45 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterFollowSelection.init |
| ScatterCells | PropertyDeclaration | L46–46 | int[] Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterCells |
| get_ScatterCells | GetAccessorDeclaration | L46–46 | int[] Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterCells.get |
| set_ScatterCells | InitAccessorDeclaration | L46–46 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterCells.init |
| ScatterAuto | PropertyDeclaration | L47–47 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterAuto |
| get_ScatterAuto | GetAccessorDeclaration | L47–47 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterAuto.get |
| set_ScatterAuto | InitAccessorDeclaration | L47–47 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterAuto.init |
| ScatterZoom | PropertyDeclaration | L48–48 | double Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterZoom |
| get_ScatterZoom | GetAccessorDeclaration | L48–48 | double Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterZoom.get |
| set_ScatterZoom | InitAccessorDeclaration | L48–48 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterZoom.init |
| ScatterRange | PropertyDeclaration | L49–49 | (double MinX, double MaxX, double MinY, double MaxY) Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterRange |
| get_ScatterRange | GetAccessorDeclaration | L49–49 | (double MinX, double MaxX, double MinY, double MaxY) Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterRange.get |
| set_ScatterRange | InitAccessorDeclaration | L49–49 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterRange.init |
| ScatterHalfRangeInput | PropertyDeclaration | L50–50 | string Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterHalfRangeInput |
| get_ScatterHalfRangeInput | GetAccessorDeclaration | L50–50 | string Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterHalfRangeInput.get |
| set_ScatterHalfRangeInput | InitAccessorDeclaration | L50–50 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterHalfRangeInput.init |
| MeasurementMode | PropertyDeclaration | L51–51 | string Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.MeasurementMode |
| get_MeasurementMode | GetAccessorDeclaration | L51–51 | string Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.MeasurementMode.get |
| set_MeasurementMode | InitAccessorDeclaration | L51–51 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.MeasurementMode.init |
| InspectorOpen | PropertyDeclaration | L52–52 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.InspectorOpen |
| get_InspectorOpen | GetAccessorDeclaration | L52–52 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.InspectorOpen.get |
| set_InspectorOpen | InitAccessorDeclaration | L52–52 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.InspectorOpen.init |
| LeftInspectorOpen | PropertyDeclaration | L53–53 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.LeftInspectorOpen |
| get_LeftInspectorOpen | GetAccessorDeclaration | L53–53 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.LeftInspectorOpen.get |
| set_LeftInspectorOpen | InitAccessorDeclaration | L53–53 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.LeftInspectorOpen.init |
| LeftPaneIndex | PropertyDeclaration | L54–54 | int Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.LeftPaneIndex |
| get_LeftPaneIndex | GetAccessorDeclaration | L54–54 | int Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.LeftPaneIndex.get |
| set_LeftPaneIndex | InitAccessorDeclaration | L54–54 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.LeftPaneIndex.init |
| RightPaneIndex | PropertyDeclaration | L55–55 | int Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.RightPaneIndex |
| get_RightPaneIndex | GetAccessorDeclaration | L55–55 | int Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.RightPaneIndex.get |
| set_RightPaneIndex | InitAccessorDeclaration | L55–55 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.RightPaneIndex.init |
| ScatterPaneIndex | PropertyDeclaration | L56–56 | int Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterPaneIndex |
| get_ScatterPaneIndex | GetAccessorDeclaration | L56–56 | int Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterPaneIndex.get |
| set_ScatterPaneIndex | InitAccessorDeclaration | L56–56 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterPaneIndex.init |
| SettingsPaneIndex | PropertyDeclaration | L57–57 | int Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.SettingsPaneIndex |
| get_SettingsPaneIndex | GetAccessorDeclaration | L57–57 | int Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.SettingsPaneIndex.get |
| set_SettingsPaneIndex | InitAccessorDeclaration | L57–57 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.SettingsPaneIndex.init |
| ResultsOpen | PropertyDeclaration | L58–58 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ResultsOpen |
| get_ResultsOpen | GetAccessorDeclaration | L58–58 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ResultsOpen.get |
| set_ResultsOpen | InitAccessorDeclaration | L58–58 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ResultsOpen.init |
| ScatterOpen | PropertyDeclaration | L59–59 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterOpen |
| get_ScatterOpen | GetAccessorDeclaration | L59–59 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterOpen.get |
| set_ScatterOpen | InitAccessorDeclaration | L59–59 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterOpen.init |
| WorkInfoOpen | PropertyDeclaration | L60–60 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.WorkInfoOpen |
| get_WorkInfoOpen | GetAccessorDeclaration | L60–60 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.WorkInfoOpen.get |
| set_WorkInfoOpen | InitAccessorDeclaration | L60–60 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.WorkInfoOpen.init |
| SearchOpen | PropertyDeclaration | L61–61 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.SearchOpen |
| get_SearchOpen | GetAccessorDeclaration | L61–61 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.SearchOpen.get |
| set_SearchOpen | InitAccessorDeclaration | L61–61 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.SearchOpen.init |
| ReferenceOpen | PropertyDeclaration | L62–62 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ReferenceOpen |
| get_ReferenceOpen | GetAccessorDeclaration | L62–62 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ReferenceOpen.get |
| set_ReferenceOpen | InitAccessorDeclaration | L62–62 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ReferenceOpen.init |
| CorrectionOpen | PropertyDeclaration | L63–63 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.CorrectionOpen |
| get_CorrectionOpen | GetAccessorDeclaration | L63–63 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.CorrectionOpen.get |
| set_CorrectionOpen | InitAccessorDeclaration | L63–63 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.CorrectionOpen.init |
| SettingsOpen | PropertyDeclaration | L64–64 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.SettingsOpen |
| get_SettingsOpen | GetAccessorDeclaration | L64–64 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.SettingsOpen.get |
| set_SettingsOpen | InitAccessorDeclaration | L64–64 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.SettingsOpen.init |
| PointDetailsOpen | PropertyDeclaration | L65–65 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.PointDetailsOpen |
| get_PointDetailsOpen | GetAccessorDeclaration | L65–65 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.PointDetailsOpen.get |
| set_PointDetailsOpen | InitAccessorDeclaration | L65–65 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.PointDetailsOpen.init |
| WorkspaceOffset | PropertyDeclaration | L66–66 | double Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.WorkspaceOffset |
| get_WorkspaceOffset | GetAccessorDeclaration | L66–66 | double Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.WorkspaceOffset.get |
| set_WorkspaceOffset | InitAccessorDeclaration | L66–66 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.WorkspaceOffset.init |
| InspectorOffset | PropertyDeclaration | L67–67 | double Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.InspectorOffset |
| get_InspectorOffset | GetAccessorDeclaration | L67–67 | double Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.InspectorOffset.get |
| set_InspectorOffset | InitAccessorDeclaration | L67–67 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.InspectorOffset.init |
| _selected | FieldDeclaration | L71–71 | bool Drilling.UI.Views.CManualInspectionView.GridRow._selected |
| Point | PropertyDeclaration | L72–72 | Drilling.UI.Views.CManualInspectionUiPoint Drilling.UI.Views.CManualInspectionView.GridRow.Point |
| get_Point | GetAccessorDeclaration | L72–72 | Drilling.UI.Views.CManualInspectionUiPoint Drilling.UI.Views.CManualInspectionView.GridRow.Point.get |
| MeasurementLevelText | PropertyDeclaration | L73–73 | string Drilling.UI.Views.CManualInspectionView.GridRow.MeasurementLevelText |
| MeasurementOriginText | PropertyDeclaration | L74–74 | string Drilling.UI.Views.CManualInspectionView.GridRow.MeasurementOriginText |
| IsSelectable | PropertyDeclaration | L75–75 | bool Drilling.UI.Views.CManualInspectionView.GridRow.IsSelectable |
| IsSelected | PropertyDeclaration | L76–80 | bool Drilling.UI.Views.CManualInspectionView.GridRow.IsSelected |
| get_IsSelected | GetAccessorDeclaration | L78–78 | bool Drilling.UI.Views.CManualInspectionView.GridRow.IsSelected.get |
| set_IsSelected | SetAccessorDeclaration | L79–79 | void Drilling.UI.Views.CManualInspectionView.GridRow.IsSelected.set |
| PropertyChanged | EventFieldDeclaration | L81–81 | System.ComponentModel.PropertyChangedEventHandler? Drilling.UI.Views.CManualInspectionView.GridRow.PropertyChanged |
| _controller | FieldDeclaration | L84–84 | Drilling.UI.Views.IManualInspectionController? Drilling.UI.Views.CManualInspectionView._controller |
| _snapshot | FieldDeclaration | L85–85 | Drilling.UI.Views.CManualInspectionUiSnapshot Drilling.UI.Views.CManualInspectionView._snapshot |
| _selected | FieldDeclaration | L86–86 | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionView._selected |
| _scatterCells | FieldDeclaration | L87–87 | System.Collections.Generic.HashSet<int> Drilling.UI.Views.CManualInspectionView._scatterCells |
| _points | FieldDeclaration | L88–88 | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionView._points |
| _filtered | FieldDeclaration | L89–89 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionView._filtered |
| _projectedPoints | FieldDeclaration | L90–90 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? Drilling.UI.Views.CManualInspectionView._projectedPoints |
| _projectedCellLayouts | FieldDeclaration | L91–91 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCellLayout>? Drilling.UI.Views.CManualInspectionView._projectedCellLayouts |
| _cellChoices | FieldDeclaration | L92–92 | int[] Drilling.UI.Views.CManualInspectionView._cellChoices |
| _headChoices | FieldDeclaration | L92–92 | int[] Drilling.UI.Views.CManualInspectionView._headChoices |
| _scatterProjectedPoints | FieldDeclaration | L93–93 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? Drilling.UI.Views.CManualInspectionView._scatterProjectedPoints |
| _scatterRenderedSelection | FieldDeclaration | L94–94 | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionView._scatterRenderedSelection |
| _scatterRenderSignature | FieldDeclaration | L95–95 | string Drilling.UI.Views.CManualInspectionView._scatterRenderSignature |
| _filteredSource | FieldDeclaration | L97–97 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? Drilling.UI.Views.CManualInspectionView._filteredSource |
| _scopedSource | FieldDeclaration | L97–97 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? Drilling.UI.Views.CManualInspectionView._scopedSource |
| _rowsSource | FieldDeclaration | L97–97 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? Drilling.UI.Views.CManualInspectionView._rowsSource |
| _rowStatsSource | FieldDeclaration | L97–97 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? Drilling.UI.Views.CManualInspectionView._rowStatsSource |
| _filteredCache | FieldDeclaration | L98–98 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionView._filteredCache |
| _scopedCache | FieldDeclaration | L98–98 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionView._scopedCache |
| _scatterDisplay | FieldDeclaration | L98–98 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionView._scatterDisplay |
| _filterProjection | FieldDeclaration | L99–99 | Drilling.UI.Views.CManualInspectionView.FilterProjection Drilling.UI.Views.CManualInspectionView._filterProjection |
| _scopedCell | FieldDeclaration | L100–100 | int Drilling.UI.Views.CManualInspectionView._scopedCell |
| _scopedHead | FieldDeclaration | L100–100 | int Drilling.UI.Views.CManualInspectionView._scopedHead |
| _rowsPage | FieldDeclaration | L100–100 | int Drilling.UI.Views.CManualInspectionView._rowsPage |
| _rowsSelection | FieldDeclaration | L101–101 | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionView._rowsSelection |
| _filteredKeys | FieldDeclaration | L102–102 | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionView._filteredKeys |
| _rowsLevelSignature | FieldDeclaration | L103–103 | string Drilling.UI.Views.CManualInspectionView._rowsLevelSignature |
| _legendSignature | FieldDeclaration | L103–103 | string Drilling.UI.Views.CManualInspectionView._legendSignature |
| _renderedRevisions | FieldDeclaration | L104–104 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiRevision>? Drilling.UI.Views.CManualInspectionView._renderedRevisions |
| _wideLayout | FieldDeclaration | L105–105 | bool? Drilling.UI.Views.CManualInspectionView._wideLayout |
| _focusKey | FieldDeclaration | L106–106 | string? Drilling.UI.Views.CManualInspectionView._focusKey |
| _representativeKey | FieldDeclaration | L107–107 | string? Drilling.UI.Views.CManualInspectionView._representativeKey |
| _runId | FieldDeclaration | L108–108 | string Drilling.UI.Views.CManualInspectionView._runId |
| _localMessage | FieldDeclaration | L109–109 | string Drilling.UI.Views.CManualInspectionView._localMessage |
| _localMessageVersion | FieldDeclaration | L110–110 | long Drilling.UI.Views.CManualInspectionView._localMessageVersion |
| _cell | FieldDeclaration | L111–111 | int Drilling.UI.Views.CManualInspectionView._cell |
| _head | FieldDeclaration | L112–112 | int Drilling.UI.Views.CManualInspectionView._head |
| _judge | FieldDeclaration | L113–113 | string Drilling.UI.Views.CManualInspectionView._judge |
| _source | FieldDeclaration | L114–114 | string Drilling.UI.Views.CManualInspectionView._source |
| _query | FieldDeclaration | L115–115 | string Drilling.UI.Views.CManualInspectionView._query |
| _sort | FieldDeclaration | L116–116 | string Drilling.UI.Views.CManualInspectionView._sort |
| _scatterScope | FieldDeclaration | L117–117 | string Drilling.UI.Views.CManualInspectionView._scatterScope |
| _scatterHead | FieldDeclaration | L118–118 | int Drilling.UI.Views.CManualInspectionView._scatterHead |
| _scatterOriginal | FieldDeclaration | L119–119 | bool Drilling.UI.Views.CManualInspectionView._scatterOriginal |
| _scatterFollowSelection | FieldDeclaration | L120–120 | bool Drilling.UI.Views.CManualInspectionView._scatterFollowSelection |
| _workspaceViewBookmark | FieldDeclaration | L121–121 | Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark? Drilling.UI.Views.CManualInspectionView._workspaceViewBookmark |
| _page | FieldDeclaration | L122–122 | int Drilling.UI.Views.CManualInspectionView._page |
| _updating | FieldDeclaration | L123–123 | bool Drilling.UI.Views.CManualInspectionView._updating |
| _attached | FieldDeclaration | L124–124 | bool Drilling.UI.Views.CManualInspectionView._attached |
| _requests | FieldDeclaration | L125–125 | int Drilling.UI.Views.CManualInspectionView._requests |
| _actionConfirmationPending | FieldDeclaration | L126–126 | bool Drilling.UI.Views.CManualInspectionView._actionConfirmationPending |
| _refreshPending | FieldDeclaration | L127–127 | int Drilling.UI.Views.CManualInspectionView._refreshPending |
| _lastMeasurementSequence | FieldDeclaration | L128–128 | long Drilling.UI.Views.CManualInspectionView._lastMeasurementSequence |
| _lastLimitsVersion | FieldDeclaration | L129–129 | long Drilling.UI.Views.CManualInspectionView._lastLimitsVersion |
| _lastLimitsSignature | FieldDeclaration | L130–130 | string Drilling.UI.Views.CManualInspectionView._lastLimitsSignature |
| PageSize | FieldDeclaration | L131–131 | int Drilling.UI.Views.CManualInspectionView.PageSize |
| Busy | PropertyDeclaration | L132–132 | bool Drilling.UI.Views.CManualInspectionView.Busy |
| ConfirmationForTesting | PropertyDeclaration | L134–134 | System.Func<string, string, string, bool>? Drilling.UI.Views.CManualInspectionView.ConfirmationForTesting |
| get_ConfirmationForTesting | GetAccessorDeclaration | L134–134 | System.Func<string, string, string, bool>? Drilling.UI.Views.CManualInspectionView.ConfirmationForTesting.get |
| set_ConfirmationForTesting | SetAccessorDeclaration | L134–134 | void Drilling.UI.Views.CManualInspectionView.ConfirmationForTesting.set |
| NumericInputForTesting | PropertyDeclaration | L135–135 | System.Func<string, string, string?>? Drilling.UI.Views.CManualInspectionView.NumericInputForTesting |
| get_NumericInputForTesting | GetAccessorDeclaration | L135–135 | System.Func<string, string, string?>? Drilling.UI.Views.CManualInspectionView.NumericInputForTesting.get |
| set_NumericInputForTesting | SetAccessorDeclaration | L135–135 | void Drilling.UI.Views.CManualInspectionView.NumericInputForTesting.set |
| .ctor | ConstructorDeclaration | L137–159 | Drilling.UI.Views.CManualInspectionView.CManualInspectionView() |
| SetChoices | MethodDeclaration | L161–166 | void Drilling.UI.Views.CManualInspectionView.SetChoices(ComboBox, System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionView.Choice>, string) |
| Value | MethodDeclaration | L167–167 | string Drilling.UI.Views.CManualInspectionView.Value(ComboBox, string) |
| Number | MethodDeclaration | L168–173 | double Drilling.UI.Views.CManualInspectionView.Number(TextBox) |
| View_Loaded | MethodDeclaration | L175–175 | void Drilling.UI.Views.CManualInspectionView.View_Loaded(object, RoutedEventArgs) |
| View_LayoutUpdated | MethodDeclaration | L176–201 | void Drilling.UI.Views.CManualInspectionView.View_LayoutUpdated(object?, System.EventArgs) |
| _sidePaneTransition | FieldDeclaration | L202–202 | bool Drilling.UI.Views.CManualInspectionView._sidePaneTransition |
| LeftPane_SelectionChanged | MethodDeclaration | L203–204 | void Drilling.UI.Views.CManualInspectionView.LeftPane_SelectionChanged(object, SelectionChangedEventArgs) |
| RightPane_SelectionChanged | MethodDeclaration | L205–206 | void Drilling.UI.Views.CManualInspectionView.RightPane_SelectionChanged(object, SelectionChangedEventArgs) |
| ScatterPane_SelectionChanged | MethodDeclaration | L209–214 | void Drilling.UI.Views.CManualInspectionView.ScatterPane_SelectionChanged(object, SelectionChangedEventArgs) |
| SettingsPane_SelectionChanged | MethodDeclaration | L215–219 | void Drilling.UI.Views.CManualInspectionView.SettingsPane_SelectionChanged(object, SelectionChangedEventArgs) |
| ActivateSidePane | MethodDeclaration | L220–242 | void Drilling.UI.Views.CManualInspectionView.ActivateSidePane(bool) |
| SideSection_Expanded | MethodDeclaration | L243–260 | void Drilling.UI.Views.CManualInspectionView.SideSection_Expanded(object, RoutedEventArgs) |
| View_Unloaded | MethodDeclaration | L261–261 | void Drilling.UI.Views.CManualInspectionView.View_Unloaded(object, RoutedEventArgs) |
| View_DataContextChanged | MethodDeclaration | L262–267 | void Drilling.UI.Views.CManualInspectionView.View_DataContextChanged(object, DependencyPropertyChangedEventArgs) |
| AttachController | MethodDeclaration | L268–272 | void Drilling.UI.Views.CManualInspectionView.AttachController() |
| DetachController | MethodDeclaration | L273–277 | void Drilling.UI.Views.CManualInspectionView.DetachController() |
| Controller_Changed | MethodDeclaration | L278–286 | void Drilling.UI.Views.CManualInspectionView.Controller_Changed(object?, System.EventArgs) |
| FocusPoint | PropertyDeclaration | L288–290 | Drilling.UI.Views.CManualInspectionUiPoint? Drilling.UI.Views.CManualInspectionView.FocusPoint |
| Refresh | MethodDeclaration | L292–393 | void Drilling.UI.Views.CManualInspectionView.Refresh() |
| SelectValue | MethodDeclaration | L399–399 | void Drilling.UI.Views.CManualInspectionView.SelectValue(ComboBox, string) |
| FilteredPoints | MethodDeclaration | L400–421 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionView.FilteredPoints() |
| RefreshFinalOffsetInfo | MethodDeclaration | L424–444 | void Drilling.UI.Views.CManualInspectionView.RefreshFinalOffsetInfo() |
| RefreshRows | MethodDeclaration | L450–477 | void Drilling.UI.Views.CManualInspectionView.RefreshRows() |
| RefreshReference | MethodDeclaration | L479–491 | void Drilling.UI.Views.CManualInspectionView.RefreshReference() |
| ReferenceValues | MethodDeclaration | L493–501 | (double? X, double? Y) Drilling.UI.Views.CManualInspectionView.ReferenceValues(Drilling.UI.Views.CManualInspectionUiPoint) |
| RefreshCorrection | MethodDeclaration | L503–524 | void Drilling.UI.Views.CManualInspectionView.RefreshCorrection() |
| RefreshDetails | MethodDeclaration | L526–559 | void Drilling.UI.Views.CManualInspectionView.RefreshDetails() |
| RefreshProgress | MethodDeclaration | L561–579 | void Drilling.UI.Views.CManualInspectionView.RefreshProgress() |
| RefreshButtons | MethodDeclaration | L581–615 | void Drilling.UI.Views.CManualInspectionView.RefreshButtons() |
| MapLegend | MethodDeclaration | L617–617 | string Drilling.UI.Views.CManualInspectionView.MapLegend() |
| AddLegend | MethodDeclaration | L619–625 | void Drilling.UI.Views.CManualInspectionView.AddLegend(WrapPanel, string, Brush) |
| RefreshMapLegend | MethodDeclaration | L626–642 | void Drilling.UI.Views.CManualInspectionView.RefreshMapLegend() |
| RefreshScatter | MethodDeclaration | L644–721 | void Drilling.UI.Views.CManualInspectionView.RefreshScatter() |
| Label | MethodDeclaration | L724–724 | TextBlock Drilling.UI.Views.CManualInspectionView.Label(string) |
| Button | MethodDeclaration | L725–729 | Button Drilling.UI.Views.CManualInspectionView.Button(string, System.Action, bool) |
| ChangeSelection | MethodDeclaration | L731–740 | void Drilling.UI.Views.CManualInspectionView.ChangeSelection(Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| Map_SelectionRequested | MethodDeclaration | L741–741 | void Drilling.UI.Views.CManualInspectionView.Map_SelectionRequested(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| Scatter_SelectionRequested | MethodDeclaration | L742–753 | void Drilling.UI.Views.CManualInspectionView.Scatter_SelectionRequested(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| RowCheckChanged | MethodDeclaration | L754–759 | void Drilling.UI.Views.CManualInspectionView.RowCheckChanged(Drilling.UI.Views.CManualInspectionView.GridRow) |
| Ancestor | MethodDeclaration | L760–768 | T? Drilling.UI.Views.CManualInspectionView.Ancestor<T>(DependencyObject?) |
| ResultGrid_LeftButtonDown | MethodDeclaration | L769–776 | void Drilling.UI.Views.CManualInspectionView.ResultGrid_LeftButtonDown(object, MouseButtonEventArgs) |
| ResultGrid_RightButtonDown | MethodDeclaration | L777–783 | void Drilling.UI.Views.CManualInspectionView.ResultGrid_RightButtonDown(object, MouseButtonEventArgs) |
| ResultGrid_SelectionChanged | MethodDeclaration | L784–789 | void Drilling.UI.Views.CManualInspectionView.ResultGrid_SelectionChanged(object, SelectionChangedEventArgs) |
| Filter_Changed | MethodDeclaration | L791–796 | void Drilling.UI.Views.CManualInspectionView.Filter_Changed(object, SelectionChangedEventArgs) |
| Search_Changed | MethodDeclaration | L797–797 | void Drilling.UI.Views.CManualInspectionView.Search_Changed(object, TextChangedEventArgs) |
| ResetFilters_Click | MethodDeclaration | L798–798 | void Drilling.UI.Views.CManualInspectionView.ResetFilters_Click(object, RoutedEventArgs) |
| Scatter_Changed | MethodDeclaration | L801–802 | void Drilling.UI.Views.CManualInspectionView.Scatter_Changed(object, SelectionChangedEventArgs) |
| ScatterScope_Click | MethodDeclaration | L804–809 | void Drilling.UI.Views.CManualInspectionView.ScatterScope_Click(object, RoutedEventArgs) |
| SetMapCellScope | MethodDeclaration | L810–817 | void Drilling.UI.Views.CManualInspectionView.SetMapCellScope(int) |
| LocateCurrent_Click | MethodDeclaration | L818–836 | void Drilling.UI.Views.CManualInspectionView.LocateCurrent_Click(object, RoutedEventArgs) |
| RefreshScatterAxis | MethodDeclaration | L837–843 | void Drilling.UI.Views.CManualInspectionView.RefreshScatterAxis() |
| ScatterAuto_Click | MethodDeclaration | L844–844 | void Drilling.UI.Views.CManualInspectionView.ScatterAuto_Click(object, RoutedEventArgs) |
| ScatterZoomIn_Click | MethodDeclaration | L845–845 | void Drilling.UI.Views.CManualInspectionView.ScatterZoomIn_Click(object, RoutedEventArgs) |
| ScatterZoomOut_Click | MethodDeclaration | L846–846 | void Drilling.UI.Views.CManualInspectionView.ScatterZoomOut_Click(object, RoutedEventArgs) |
| ScatterRangeApply_Click | MethodDeclaration | L847–853 | void Drilling.UI.Views.CManualInspectionView.ScatterRangeApply_Click(object, RoutedEventArgs) |
| ScatterRange_KeyDown | MethodDeclaration | L854–857 | void Drilling.UI.Views.CManualInspectionView.ScatterRange_KeyDown(object, KeyEventArgs) |
| SelectNg_Click | MethodDeclaration | L858–858 | void Drilling.UI.Views.CManualInspectionView.SelectNg_Click(object, RoutedEventArgs) |
| SelectAll_Click | MethodDeclaration | L859–859 | void Drilling.UI.Views.CManualInspectionView.SelectAll_Click(object, RoutedEventArgs) |
| ClearSelection_Click | MethodDeclaration | L860–860 | void Drilling.UI.Views.CManualInspectionView.ClearSelection_Click(object, RoutedEventArgs) |
| PreviousPage_Click | MethodDeclaration | L861–861 | void Drilling.UI.Views.CManualInspectionView.PreviousPage_Click(object, RoutedEventArgs) |
| NextPage_Click | MethodDeclaration | L862–862 | void Drilling.UI.Views.CManualInspectionView.NextPage_Click(object, RoutedEventArgs) |
| ZoomIn_Click | MethodDeclaration | L863–863 | void Drilling.UI.Views.CManualInspectionView.ZoomIn_Click(object, RoutedEventArgs) |
| ZoomOut_Click | MethodDeclaration | L864–864 | void Drilling.UI.Views.CManualInspectionView.ZoomOut_Click(object, RoutedEventArgs) |
| ZoomReset_Click | MethodDeclaration | L865–865 | void Drilling.UI.Views.CManualInspectionView.ZoomReset_Click(object, RoutedEventArgs) |
| SelectionTools_Click | MethodDeclaration | L866–873 | void Drilling.UI.Views.CManualInspectionView.SelectionTools_Click(object, RoutedEventArgs) |
| SetReference_Click | MethodDeclaration | L874–878 | void Drilling.UI.Views.CManualInspectionView.SetReference_Click(object, RoutedEventArgs) |
| ClearReference_Click | MethodDeclaration | L880–880 | void Drilling.UI.Views.CManualInspectionView.ClearReference_Click(object, RoutedEventArgs) |
| CellBulkCount | MethodDeclaration | L882–883 | int Drilling.UI.Views.CManualInspectionView.CellBulkCount(Drilling.UI.Views.CManualInspectionUiSnapshot, int) |
| CellBulkSummary | MethodDeclaration | L884–885 | string Drilling.UI.Views.CManualInspectionView.CellBulkSummary(Drilling.UI.Views.CManualInspectionUiSnapshot, int) |
| BulkCells | MethodDeclaration | L886–888 | int[] Drilling.UI.Views.CManualInspectionView.BulkCells() |
| PendingMatches | MethodDeclaration | L889–890 | bool Drilling.UI.Views.CManualInspectionView.PendingMatches(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IReadOnlyList<int>) |
| BulkScopeMatches | MethodDeclaration | L891–892 | bool Drilling.UI.Views.CManualInspectionView.BulkScopeMatches(Drilling.UI.Views.CManualInspectionUiRequest) |
| BulkScopeText | MethodDeclaration | L893–893 | string Drilling.UI.Views.CManualInspectionView.BulkScopeText(System.Collections.Generic.IReadOnlyList<int>) |
| BulkSummary | MethodDeclaration | L894–896 | string Drilling.UI.Views.CManualInspectionView.BulkSummary(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IReadOnlyList<int>) |
| Request | MethodDeclaration | L898–911 | Drilling.UI.Views.CManualInspectionUiRequest Drilling.UI.Views.CManualInspectionView.Request(System.Collections.Generic.IEnumerable<string>?, long?) |
| CaptureWorkspaceView | MethodDeclaration | L912–929 | Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark Drilling.UI.Views.CManualInspectionView.CaptureWorkspaceView() |
| RestoreWorkspaceView | MethodDeclaration | L930–968 | void Drilling.UI.Views.CManualInspectionView.RestoreWorkspaceView(Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark) |
| Execute | MethodDeclaration | L969–1055 | System.Threading.Tasks.Task<bool> Drilling.UI.Views.CManualInspectionView.Execute(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest?) |
| CanConfirm | LocalFunctionStatement | L995–999 | bool CanConfirm(Drilling.UI.Views.CManualInspectionUiSnapshot) |
| AllowedDuringOffsetEdit | MethodDeclaration | L1057–1061 | bool Drilling.UI.Views.CManualInspectionView.AllowedDuringOffsetEdit(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION) |
| Map_OperationRequested | MethodDeclaration | L1063–1079 | void Drilling.UI.Views.CManualInspectionView.Map_OperationRequested(object?, Drilling.UI.Views.CManualInspectionOperationEventArgs) |
| Action_Click | MethodDeclaration | L1080–1096 | void Drilling.UI.Views.CManualInspectionView.Action_Click(object, RoutedEventArgs) |
| ActionTitle | MethodDeclaration | L1098–1108 | string Drilling.UI.Views.CManualInspectionView.ActionTitle(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION) |
| DescribeAction | MethodDeclaration | L1109–1122 | string Drilling.UI.Views.CManualInspectionView.DescribeAction(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiSnapshot, int) |
| ConfirmOperation | MethodDeclaration | L1124–1150 | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionView.ConfirmOperation(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, System.Collections.Generic.IEnumerable<string>, long, string) |
| ExpandFlyingKeys | MethodDeclaration | L1152–1156 | string[] Drilling.UI.Views.CManualInspectionView.ExpandFlyingKeys(System.Collections.Generic.IEnumerable<string>) |
| CopyReference_Click | MethodDeclaration | L1158–1165 | void Drilling.UI.Views.CManualInspectionView.CopyReference_Click(object, RoutedEventArgs) |
| InputMeasurementValues | MethodDeclaration | L1167–1200 | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionView.InputMeasurementValues(string, long) |
| Input | LocalFunctionStatement | L1192–1199 | string? Input(string, double?) |
| Rollback_Click | MethodDeclaration | L1204–1205 | void Drilling.UI.Views.CManualInspectionView.Rollback_Click(object, RoutedEventArgs) |
| Limits_Click | MethodDeclaration | L1209–1213 | void Drilling.UI.Views.CManualInspectionView.Limits_Click(object, RoutedEventArgs) |
| Levels_Click | MethodDeclaration | L1215–1245 | void Drilling.UI.Views.CManualInspectionView.Levels_Click(object, RoutedEventArgs) |
| Add | LocalFunctionStatement | L1224–1224 | void Add(UIElement, int, int) |
| ValidatedLevelNames | MethodDeclaration | L1247–1253 | string[] Drilling.UI.Views.CManualInspectionView.ValidatedLevelNames(System.Collections.Generic.IEnumerable<string>) |
| Files_Click | MethodDeclaration | L1254–1277 | void Drilling.UI.Views.CManualInspectionView.Files_Click(object, RoutedEventArgs) |
| NewMenu | MethodDeclaration | L1279–1280 | ContextMenu Drilling.UI.Views.CManualInspectionView.NewMenu(Button) |
| ReturnToPreviousWorkspace | MethodDeclaration | L1281–1286 | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionView.ReturnToPreviousWorkspace() |
| Confirm | MethodDeclaration | L1288–1304 | bool Drilling.UI.Views.CManualInspectionView.Confirm(string, UIElement, string, bool) |
| DescriptionText | MethodDeclaration | L1305–1310 | string Drilling.UI.Views.CManualInspectionView.DescriptionText(UIElement) |
| ShowMessage | MethodDeclaration | L1311–1318 | void Drilling.UI.Views.CManualInspectionView.ShowMessage(string) |
| RefreshMessage | MethodDeclaration | L1319–1324 | void Drilling.UI.Views.CManualInspectionView.RefreshMessage() |
| View_PreviewKeyDown | MethodDeclaration | L1325–1343 | void Drilling.UI.Views.CManualInspectionView.View_PreviewKeyDown(object, KeyEventArgs) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `ToString` · L22–22

[Drilling.UI/Views/CManualInspectionView.xaml.cs:22–22](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L22-L22)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionView.Choice.ToString() |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:606:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `RecipeId` · L27–27

[Drilling.UI/Views/CManualInspectionView.xaml.cs:27–27](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L27-L27)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.RecipeId |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_RecipeId` · L27–27

[Drilling.UI/Views/CManualInspectionView.xaml.cs:27–27](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L27-L27)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.RecipeId.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_RecipeId` · L27–27

[Drilling.UI/Views/CManualInspectionView.xaml.cs:27–27](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L27-L27)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.RecipeId.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `RunId` · L28–28

[Drilling.UI/Views/CManualInspectionView.xaml.cs:28–28](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L28-L28)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.RunId |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_RunId` · L28–28

[Drilling.UI/Views/CManualInspectionView.xaml.cs:28–28](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L28-L28)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.RunId.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_RunId` · L28–28

[Drilling.UI/Views/CManualInspectionView.xaml.cs:28–28](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L28-L28)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.RunId.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CoordinateSignature` · L29–29

[Drilling.UI/Views/CManualInspectionView.xaml.cs:29–29](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L29-L29)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.CoordinateSignature |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CoordinateSignature` · L29–29

[Drilling.UI/Views/CManualInspectionView.xaml.cs:29–29](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L29-L29)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.CoordinateSignature.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_CoordinateSignature` · L29–29

[Drilling.UI/Views/CManualInspectionView.xaml.cs:29–29](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L29-L29)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.CoordinateSignature.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Keys` · L30–30

[Drilling.UI/Views/CManualInspectionView.xaml.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L30-L30)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string[] Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Keys |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string[] |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Keys` · L30–30

[Drilling.UI/Views/CManualInspectionView.xaml.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L30-L30)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string[] Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Keys.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string[] |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Keys` · L30–30

[Drilling.UI/Views/CManualInspectionView.xaml.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L30-L30)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Keys.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string[] | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `FocusKey` · L31–31

[Drilling.UI/Views/CManualInspectionView.xaml.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L31-L31)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.FocusKey |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_FocusKey` · L31–31

[Drilling.UI/Views/CManualInspectionView.xaml.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L31-L31)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.FocusKey.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_FocusKey` · L31–31

[Drilling.UI/Views/CManualInspectionView.xaml.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L31-L31)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.FocusKey.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ReferenceKey` · L32–32

[Drilling.UI/Views/CManualInspectionView.xaml.cs:32–32](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L32-L32)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ReferenceKey |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ReferenceKey` · L32–32

[Drilling.UI/Views/CManualInspectionView.xaml.cs:32–32](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L32-L32)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ReferenceKey.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ReferenceKey` · L32–32

[Drilling.UI/Views/CManualInspectionView.xaml.cs:32–32](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L32-L32)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ReferenceKey.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Cell` · L33–33

[Drilling.UI/Views/CManualInspectionView.xaml.cs:33–33](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L33-L33)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Cell |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Cell` · L33–33

[Drilling.UI/Views/CManualInspectionView.xaml.cs:33–33](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L33-L33)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Cell.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Cell` · L33–33

[Drilling.UI/Views/CManualInspectionView.xaml.cs:33–33](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L33-L33)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Cell.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Head` · L34–34

[Drilling.UI/Views/CManualInspectionView.xaml.cs:34–34](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L34-L34)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Head |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Head` · L34–34

[Drilling.UI/Views/CManualInspectionView.xaml.cs:34–34](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L34-L34)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Head.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Head` · L34–34

[Drilling.UI/Views/CManualInspectionView.xaml.cs:34–34](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L34-L34)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Head.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Judge` · L35–35

[Drilling.UI/Views/CManualInspectionView.xaml.cs:35–35](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L35-L35)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Judge |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Judge` · L35–35

[Drilling.UI/Views/CManualInspectionView.xaml.cs:35–35](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L35-L35)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Judge.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Judge` · L35–35

[Drilling.UI/Views/CManualInspectionView.xaml.cs:35–35](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L35-L35)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Judge.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Source` · L36–36

[Drilling.UI/Views/CManualInspectionView.xaml.cs:36–36](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L36-L36)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Source |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Source` · L36–36

[Drilling.UI/Views/CManualInspectionView.xaml.cs:36–36](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L36-L36)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Source.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Source` · L36–36

[Drilling.UI/Views/CManualInspectionView.xaml.cs:36–36](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L36-L36)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Source.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Query` · L37–37

[Drilling.UI/Views/CManualInspectionView.xaml.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L37-L37)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Query |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Query` · L37–37

[Drilling.UI/Views/CManualInspectionView.xaml.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L37-L37)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Query.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Query` · L37–37

[Drilling.UI/Views/CManualInspectionView.xaml.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L37-L37)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Query.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Sort` · L38–38

[Drilling.UI/Views/CManualInspectionView.xaml.cs:38–38](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L38-L38)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Sort |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Sort` · L38–38

[Drilling.UI/Views/CManualInspectionView.xaml.cs:38–38](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L38-L38)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Sort.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Sort` · L38–38

[Drilling.UI/Views/CManualInspectionView.xaml.cs:38–38](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L38-L38)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Sort.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Page` · L39–39

[Drilling.UI/Views/CManualInspectionView.xaml.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L39-L39)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Page |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Page` · L39–39

[Drilling.UI/Views/CManualInspectionView.xaml.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L39-L39)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Page.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Page` · L39–39

[Drilling.UI/Views/CManualInspectionView.xaml.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L39-L39)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.Page.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `MapZoom` · L40–40

[Drilling.UI/Views/CManualInspectionView.xaml.cs:40–40](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L40-L40)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.MapZoom |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_MapZoom` · L40–40

[Drilling.UI/Views/CManualInspectionView.xaml.cs:40–40](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L40-L40)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.MapZoom.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_MapZoom` · L40–40

[Drilling.UI/Views/CManualInspectionView.xaml.cs:40–40](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L40-L40)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.MapZoom.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `MapPan` · L41–41

[Drilling.UI/Views/CManualInspectionView.xaml.cs:41–41](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L41-L41)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Vector Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.MapPan |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Vector |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_MapPan` · L41–41

[Drilling.UI/Views/CManualInspectionView.xaml.cs:41–41](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L41-L41)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Vector Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.MapPan.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Vector |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_MapPan` · L41–41

[Drilling.UI/Views/CManualInspectionView.xaml.cs:41–41](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L41-L41)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.MapPan.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | Vector | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ScatterScope` · L42–42

[Drilling.UI/Views/CManualInspectionView.xaml.cs:42–42](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L42-L42)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterScope |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ScatterScope` · L42–42

[Drilling.UI/Views/CManualInspectionView.xaml.cs:42–42](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L42-L42)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterScope.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ScatterScope` · L42–42

[Drilling.UI/Views/CManualInspectionView.xaml.cs:42–42](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L42-L42)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterScope.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ScatterHead` · L43–43

[Drilling.UI/Views/CManualInspectionView.xaml.cs:43–43](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L43-L43)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterHead |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ScatterHead` · L43–43

[Drilling.UI/Views/CManualInspectionView.xaml.cs:43–43](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L43-L43)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterHead.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ScatterHead` · L43–43

[Drilling.UI/Views/CManualInspectionView.xaml.cs:43–43](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L43-L43)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterHead.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ScatterOriginal` · L44–44

[Drilling.UI/Views/CManualInspectionView.xaml.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L44-L44)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterOriginal |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ScatterOriginal` · L44–44

[Drilling.UI/Views/CManualInspectionView.xaml.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L44-L44)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterOriginal.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ScatterOriginal` · L44–44

[Drilling.UI/Views/CManualInspectionView.xaml.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L44-L44)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterOriginal.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ScatterFollowSelection` · L45–45

[Drilling.UI/Views/CManualInspectionView.xaml.cs:45–45](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L45-L45)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterFollowSelection |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ScatterFollowSelection` · L45–45

[Drilling.UI/Views/CManualInspectionView.xaml.cs:45–45](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L45-L45)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterFollowSelection.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ScatterFollowSelection` · L45–45

[Drilling.UI/Views/CManualInspectionView.xaml.cs:45–45](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L45-L45)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterFollowSelection.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ScatterCells` · L46–46

[Drilling.UI/Views/CManualInspectionView.xaml.cs:46–46](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L46-L46)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int[] Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterCells |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int[] |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ScatterCells` · L46–46

[Drilling.UI/Views/CManualInspectionView.xaml.cs:46–46](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L46-L46)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int[] Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterCells.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int[] |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ScatterCells` · L46–46

[Drilling.UI/Views/CManualInspectionView.xaml.cs:46–46](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L46-L46)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterCells.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int[] | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ScatterAuto` · L47–47

[Drilling.UI/Views/CManualInspectionView.xaml.cs:47–47](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L47-L47)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterAuto |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ScatterAuto` · L47–47

[Drilling.UI/Views/CManualInspectionView.xaml.cs:47–47](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L47-L47)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterAuto.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ScatterAuto` · L47–47

[Drilling.UI/Views/CManualInspectionView.xaml.cs:47–47](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L47-L47)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterAuto.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ScatterZoom` · L48–48

[Drilling.UI/Views/CManualInspectionView.xaml.cs:48–48](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L48-L48)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterZoom |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ScatterZoom` · L48–48

[Drilling.UI/Views/CManualInspectionView.xaml.cs:48–48](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L48-L48)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterZoom.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ScatterZoom` · L48–48

[Drilling.UI/Views/CManualInspectionView.xaml.cs:48–48](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L48-L48)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterZoom.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ScatterRange` · L49–49

[Drilling.UI/Views/CManualInspectionView.xaml.cs:49–49](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L49-L49)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (double MinX, double MaxX, double MinY, double MaxY) Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterRange |
| 접근/수식자 | Public / public |
| 반환/값 타입 | (double MinX, double MaxX, double MinY, double MaxY) |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ScatterRange` · L49–49

[Drilling.UI/Views/CManualInspectionView.xaml.cs:49–49](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L49-L49)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (double MinX, double MaxX, double MinY, double MaxY) Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterRange.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | (double MinX, double MaxX, double MinY, double MaxY) |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ScatterRange` · L49–49

[Drilling.UI/Views/CManualInspectionView.xaml.cs:49–49](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L49-L49)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterRange.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | (double MinX, double MaxX, double MinY, double MaxY) | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ScatterHalfRangeInput` · L50–50

[Drilling.UI/Views/CManualInspectionView.xaml.cs:50–50](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L50-L50)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterHalfRangeInput |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ScatterHalfRangeInput` · L50–50

[Drilling.UI/Views/CManualInspectionView.xaml.cs:50–50](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L50-L50)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterHalfRangeInput.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ScatterHalfRangeInput` · L50–50

[Drilling.UI/Views/CManualInspectionView.xaml.cs:50–50](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L50-L50)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterHalfRangeInput.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `MeasurementMode` · L51–51

[Drilling.UI/Views/CManualInspectionView.xaml.cs:51–51](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L51-L51)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.MeasurementMode |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_MeasurementMode` · L51–51

[Drilling.UI/Views/CManualInspectionView.xaml.cs:51–51](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L51-L51)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.MeasurementMode.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_MeasurementMode` · L51–51

[Drilling.UI/Views/CManualInspectionView.xaml.cs:51–51](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L51-L51)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.MeasurementMode.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `InspectorOpen` · L52–52

[Drilling.UI/Views/CManualInspectionView.xaml.cs:52–52](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L52-L52)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.InspectorOpen |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_InspectorOpen` · L52–52

[Drilling.UI/Views/CManualInspectionView.xaml.cs:52–52](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L52-L52)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.InspectorOpen.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_InspectorOpen` · L52–52

[Drilling.UI/Views/CManualInspectionView.xaml.cs:52–52](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L52-L52)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.InspectorOpen.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `LeftInspectorOpen` · L53–53

[Drilling.UI/Views/CManualInspectionView.xaml.cs:53–53](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L53-L53)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.LeftInspectorOpen |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_LeftInspectorOpen` · L53–53

[Drilling.UI/Views/CManualInspectionView.xaml.cs:53–53](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L53-L53)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.LeftInspectorOpen.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_LeftInspectorOpen` · L53–53

[Drilling.UI/Views/CManualInspectionView.xaml.cs:53–53](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L53-L53)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.LeftInspectorOpen.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `LeftPaneIndex` · L54–54

[Drilling.UI/Views/CManualInspectionView.xaml.cs:54–54](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L54-L54)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.LeftPaneIndex |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_LeftPaneIndex` · L54–54

[Drilling.UI/Views/CManualInspectionView.xaml.cs:54–54](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L54-L54)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.LeftPaneIndex.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_LeftPaneIndex` · L54–54

[Drilling.UI/Views/CManualInspectionView.xaml.cs:54–54](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L54-L54)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.LeftPaneIndex.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `RightPaneIndex` · L55–55

[Drilling.UI/Views/CManualInspectionView.xaml.cs:55–55](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L55-L55)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.RightPaneIndex |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_RightPaneIndex` · L55–55

[Drilling.UI/Views/CManualInspectionView.xaml.cs:55–55](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L55-L55)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.RightPaneIndex.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_RightPaneIndex` · L55–55

[Drilling.UI/Views/CManualInspectionView.xaml.cs:55–55](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L55-L55)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.RightPaneIndex.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ScatterPaneIndex` · L56–56

[Drilling.UI/Views/CManualInspectionView.xaml.cs:56–56](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L56-L56)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterPaneIndex |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ScatterPaneIndex` · L56–56

[Drilling.UI/Views/CManualInspectionView.xaml.cs:56–56](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L56-L56)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterPaneIndex.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ScatterPaneIndex` · L56–56

[Drilling.UI/Views/CManualInspectionView.xaml.cs:56–56](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L56-L56)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterPaneIndex.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `SettingsPaneIndex` · L57–57

[Drilling.UI/Views/CManualInspectionView.xaml.cs:57–57](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L57-L57)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.SettingsPaneIndex |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_SettingsPaneIndex` · L57–57

[Drilling.UI/Views/CManualInspectionView.xaml.cs:57–57](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L57-L57)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.SettingsPaneIndex.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_SettingsPaneIndex` · L57–57

[Drilling.UI/Views/CManualInspectionView.xaml.cs:57–57](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L57-L57)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.SettingsPaneIndex.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ResultsOpen` · L58–58

[Drilling.UI/Views/CManualInspectionView.xaml.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L58-L58)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ResultsOpen |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ResultsOpen` · L58–58

[Drilling.UI/Views/CManualInspectionView.xaml.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L58-L58)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ResultsOpen.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ResultsOpen` · L58–58

[Drilling.UI/Views/CManualInspectionView.xaml.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L58-L58)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ResultsOpen.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ScatterOpen` · L59–59

[Drilling.UI/Views/CManualInspectionView.xaml.cs:59–59](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L59-L59)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterOpen |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ScatterOpen` · L59–59

[Drilling.UI/Views/CManualInspectionView.xaml.cs:59–59](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L59-L59)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterOpen.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ScatterOpen` · L59–59

[Drilling.UI/Views/CManualInspectionView.xaml.cs:59–59](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L59-L59)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ScatterOpen.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `WorkInfoOpen` · L60–60

[Drilling.UI/Views/CManualInspectionView.xaml.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L60-L60)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.WorkInfoOpen |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_WorkInfoOpen` · L60–60

[Drilling.UI/Views/CManualInspectionView.xaml.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L60-L60)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.WorkInfoOpen.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_WorkInfoOpen` · L60–60

[Drilling.UI/Views/CManualInspectionView.xaml.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L60-L60)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.WorkInfoOpen.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `SearchOpen` · L61–61

[Drilling.UI/Views/CManualInspectionView.xaml.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L61-L61)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.SearchOpen |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_SearchOpen` · L61–61

[Drilling.UI/Views/CManualInspectionView.xaml.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L61-L61)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.SearchOpen.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_SearchOpen` · L61–61

[Drilling.UI/Views/CManualInspectionView.xaml.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L61-L61)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.SearchOpen.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ReferenceOpen` · L62–62

[Drilling.UI/Views/CManualInspectionView.xaml.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L62-L62)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ReferenceOpen |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ReferenceOpen` · L62–62

[Drilling.UI/Views/CManualInspectionView.xaml.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L62-L62)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ReferenceOpen.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ReferenceOpen` · L62–62

[Drilling.UI/Views/CManualInspectionView.xaml.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L62-L62)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.ReferenceOpen.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CorrectionOpen` · L63–63

[Drilling.UI/Views/CManualInspectionView.xaml.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L63-L63)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.CorrectionOpen |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CorrectionOpen` · L63–63

[Drilling.UI/Views/CManualInspectionView.xaml.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L63-L63)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.CorrectionOpen.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_CorrectionOpen` · L63–63

[Drilling.UI/Views/CManualInspectionView.xaml.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L63-L63)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.CorrectionOpen.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `SettingsOpen` · L64–64

[Drilling.UI/Views/CManualInspectionView.xaml.cs:64–64](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L64-L64)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.SettingsOpen |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_SettingsOpen` · L64–64

[Drilling.UI/Views/CManualInspectionView.xaml.cs:64–64](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L64-L64)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.SettingsOpen.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_SettingsOpen` · L64–64

[Drilling.UI/Views/CManualInspectionView.xaml.cs:64–64](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L64-L64)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.SettingsOpen.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `PointDetailsOpen` · L65–65

[Drilling.UI/Views/CManualInspectionView.xaml.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L65-L65)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.PointDetailsOpen |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_PointDetailsOpen` · L65–65

[Drilling.UI/Views/CManualInspectionView.xaml.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L65-L65)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.PointDetailsOpen.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_PointDetailsOpen` · L65–65

[Drilling.UI/Views/CManualInspectionView.xaml.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L65-L65)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.PointDetailsOpen.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `WorkspaceOffset` · L66–66

[Drilling.UI/Views/CManualInspectionView.xaml.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L66-L66)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.WorkspaceOffset |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_WorkspaceOffset` · L66–66

[Drilling.UI/Views/CManualInspectionView.xaml.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L66-L66)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.WorkspaceOffset.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_WorkspaceOffset` · L66–66

[Drilling.UI/Views/CManualInspectionView.xaml.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L66-L66)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.WorkspaceOffset.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `InspectorOffset` · L67–67

[Drilling.UI/Views/CManualInspectionView.xaml.cs:67–67](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L67-L67)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.InspectorOffset |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_InspectorOffset` · L67–67

[Drilling.UI/Views/CManualInspectionView.xaml.cs:67–67](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L67-L67)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.InspectorOffset.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_InspectorOffset` · L67–67

[Drilling.UI/Views/CManualInspectionView.xaml.cs:67–67](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L67-L67)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.InspectorOffset.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:814:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_selected` · L71–71

[Drilling.UI/Views/CManualInspectionView.xaml.cs:71–71](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L71-L71)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionView.GridRow._selected |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:3028:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 71 | variable-initializer | 변수의 초기값을 지정합니다: _selected = selected |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Point` · L72–72

[Drilling.UI/Views/CManualInspectionView.xaml.cs:72–72](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L72-L72)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiPoint Drilling.UI.Views.CManualInspectionView.GridRow.Point |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiPoint |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:3028:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Point` · L72–72

[Drilling.UI/Views/CManualInspectionView.xaml.cs:72–72](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L72-L72)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiPoint Drilling.UI.Views.CManualInspectionView.GridRow.Point.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiPoint |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:3028:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `MeasurementLevelText` · L73–73

[Drilling.UI/Views/CManualInspectionView.xaml.cs:73–73](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L73-L73)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionView.GridRow.MeasurementLevelText |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:3028:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 73 | conditional-expression | 조건에 따라 결과식을 선택합니다: measurementLevel >= 0 ? $"L{measurementLevel + 1}" : "—" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `MeasurementOriginText` · L74–74

[Drilling.UI/Views/CManualInspectionView.xaml.cs:74–74](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L74-L74)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionView.GridRow.MeasurementOriginText |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:3028:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 74 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(Point.DisplayedMeasurementOrigin) |
| 74 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(Point.DisplayedMeasurementOrigin) ? Point.MeasurementBasisText : Point.DisplayedMeasurementOrigin |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsSelectable` · L75–75

[Drilling.UI/Views/CManualInspectionView.xaml.cs:75–75](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L75-L75)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionView.GridRow.IsSelectable |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:3028:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsSelected` · L76–80

[Drilling.UI/Views/CManualInspectionView.xaml.cs:76–80](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L76-L80)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionView.GridRow.IsSelected |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:3028:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsSelected` · L78–78

[Drilling.UI/Views/CManualInspectionView.xaml.cs:78–78](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L78-L78)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionView.GridRow.IsSelected.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:3028:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_IsSelected` · L79–79

[Drilling.UI/Views/CManualInspectionView.xaml.cs:79–79](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L79-L79)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.GridRow.IsSelected.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:3028:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 79 | .Invoke | resolved · 동적 구현 선택 가능 | void System.ComponentModel.PropertyChangedEventHandler.Invoke(object?, System.ComponentModel.PropertyChangedEventArgs) |
| 79 | new | resolved | System.ComponentModel.PropertyChangedEventArgs.PropertyChangedEventArgs(string?) |
| 79 | nameof | unresolved | None |
| 79 | changed | resolved · 동적 구현 선택 가능 | void System.Action<Drilling.UI.Views.CManualInspectionView.GridRow>.Invoke(Drilling.UI.Views.CManualInspectionView.GridRow) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 79 | assignment | 값을 대상에 대입합니다: _selected = value |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new(nameof(IsSelected))) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(nameof(IsSelected)) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(IsSelected) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: changed(this) |
| 79 | if | 조건에 따라 분기합니다: if (_selected == value) |
| 79 | return | 호출자에게 값 또는 제어를 반환합니다: return; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["set_IsSelected"]
 N0["L79 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `PropertyChanged` · L81–81

[Drilling.UI/Views/CManualInspectionView.xaml.cs:81–81](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L81-L81)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.ComponentModel.PropertyChangedEventHandler? Drilling.UI.Views.CManualInspectionView.GridRow.PropertyChanged |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.ComponentModel.PropertyChangedEventHandler? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:3028:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_controller` · L84–84

[Drilling.UI/Views/CManualInspectionView.xaml.cs:84–84](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L84-L84)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.IManualInspectionController? Drilling.UI.Views.CManualInspectionView._controller |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.IManualInspectionController? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_snapshot` · L85–85

[Drilling.UI/Views/CManualInspectionView.xaml.cs:85–85](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L85-L85)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiSnapshot Drilling.UI.Views.CManualInspectionView._snapshot |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiSnapshot |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 85 | new | resolved | Drilling.UI.Views.CManualInspectionUiSnapshot.CManualInspectionUiSnapshot() · Drilling.UI/Views/CManualInspectionUiContract.cs:184 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 85 | variable-initializer | 변수의 초기값을 지정합니다: _snapshot = new() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_selected` · L86–86

[Drilling.UI/Views/CManualInspectionView.xaml.cs:86–86](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L86-L86)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionView._selected |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.HashSet<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 86 | new | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |
| 86 | variable-initializer | 변수의 초기값을 지정합니다: _selected = new(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_scatterCells` · L87–87

[Drilling.UI/Views/CManualInspectionView.xaml.cs:87–87](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L87-L87)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.HashSet<int> Drilling.UI.Views.CManualInspectionView._scatterCells |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.HashSet<int> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 87 | variable-initializer | 변수의 초기값을 지정합니다: _scatterCells = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_points` · L88–88

[Drilling.UI/Views/CManualInspectionView.xaml.cs:88–88](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L88-L88)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionView._points |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 88 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |
| 88 | variable-initializer | 변수의 초기값을 지정합니다: _points = new(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_filtered` · L89–89

[Drilling.UI/Views/CManualInspectionView.xaml.cs:89–89](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L89-L89)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionView._filtered |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 89 | variable-initializer | 변수의 초기값을 지정합니다: _filtered = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_projectedPoints` · L90–90

[Drilling.UI/Views/CManualInspectionView.xaml.cs:90–90](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L90-L90)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? Drilling.UI.Views.CManualInspectionView._projectedPoints |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_projectedCellLayouts` · L91–91

[Drilling.UI/Views/CManualInspectionView.xaml.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L91-L91)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCellLayout>? Drilling.UI.Views.CManualInspectionView._projectedCellLayouts |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCellLayout>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_cellChoices` · L92–92

[Drilling.UI/Views/CManualInspectionView.xaml.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L92-L92)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int[] Drilling.UI.Views.CManualInspectionView._cellChoices |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int[] |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 92 | variable-initializer | 변수의 초기값을 지정합니다: _cellChoices = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_headChoices` · L92–92

[Drilling.UI/Views/CManualInspectionView.xaml.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L92-L92)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int[] Drilling.UI.Views.CManualInspectionView._headChoices |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int[] |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 92 | variable-initializer | 변수의 초기값을 지정합니다: _headChoices = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_scatterProjectedPoints` · L93–93

[Drilling.UI/Views/CManualInspectionView.xaml.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L93-L93)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? Drilling.UI.Views.CManualInspectionView._scatterProjectedPoints |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_scatterRenderedSelection` · L94–94

[Drilling.UI/Views/CManualInspectionView.xaml.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L94-L94)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionView._scatterRenderedSelection |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.HashSet<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 94 | new | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |
| 94 | variable-initializer | 변수의 초기값을 지정합니다: _scatterRenderedSelection = new(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_scatterRenderSignature` · L95–95

[Drilling.UI/Views/CManualInspectionView.xaml.cs:95–95](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L95-L95)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionView._scatterRenderSignature |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 95 | variable-initializer | 변수의 초기값을 지정합니다: _scatterRenderSignature = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_filteredSource` · L97–97

[Drilling.UI/Views/CManualInspectionView.xaml.cs:97–97](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L97-L97)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? Drilling.UI.Views.CManualInspectionView._filteredSource |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_scopedSource` · L97–97

[Drilling.UI/Views/CManualInspectionView.xaml.cs:97–97](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L97-L97)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? Drilling.UI.Views.CManualInspectionView._scopedSource |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_rowsSource` · L97–97

[Drilling.UI/Views/CManualInspectionView.xaml.cs:97–97](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L97-L97)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? Drilling.UI.Views.CManualInspectionView._rowsSource |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_rowStatsSource` · L97–97

[Drilling.UI/Views/CManualInspectionView.xaml.cs:97–97](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L97-L97)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? Drilling.UI.Views.CManualInspectionView._rowStatsSource |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_filteredCache` · L98–98

[Drilling.UI/Views/CManualInspectionView.xaml.cs:98–98](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L98-L98)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionView._filteredCache |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 98 | variable-initializer | 변수의 초기값을 지정합니다: _filteredCache = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_scopedCache` · L98–98

[Drilling.UI/Views/CManualInspectionView.xaml.cs:98–98](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L98-L98)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionView._scopedCache |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 98 | variable-initializer | 변수의 초기값을 지정합니다: _scopedCache = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_scatterDisplay` · L98–98

[Drilling.UI/Views/CManualInspectionView.xaml.cs:98–98](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L98-L98)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionView._scatterDisplay |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 98 | variable-initializer | 변수의 초기값을 지정합니다: _scatterDisplay = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_filterProjection` · L99–99

[Drilling.UI/Views/CManualInspectionView.xaml.cs:99–99](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L99-L99)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionView.FilterProjection Drilling.UI.Views.CManualInspectionView._filterProjection |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionView.FilterProjection |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_scopedCell` · L100–100

[Drilling.UI/Views/CManualInspectionView.xaml.cs:100–100](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L100-L100)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionView._scopedCell |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_scopedHead` · L100–100

[Drilling.UI/Views/CManualInspectionView.xaml.cs:100–100](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L100-L100)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionView._scopedHead |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_rowsPage` · L100–100

[Drilling.UI/Views/CManualInspectionView.xaml.cs:100–100](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L100-L100)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionView._rowsPage |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 100 | variable-initializer | 변수의 초기값을 지정합니다: _rowsPage = -1 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_rowsSelection` · L101–101

[Drilling.UI/Views/CManualInspectionView.xaml.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L101-L101)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionView._rowsSelection |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.HashSet<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 101 | new | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |
| 101 | variable-initializer | 변수의 초기값을 지정합니다: _rowsSelection = new(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_filteredKeys` · L102–102

[Drilling.UI/Views/CManualInspectionView.xaml.cs:102–102](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L102-L102)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionView._filteredKeys |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.HashSet<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 102 | new | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |
| 102 | variable-initializer | 변수의 초기값을 지정합니다: _filteredKeys = new(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_rowsLevelSignature` · L103–103

[Drilling.UI/Views/CManualInspectionView.xaml.cs:103–103](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L103-L103)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionView._rowsLevelSignature |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 103 | variable-initializer | 변수의 초기값을 지정합니다: _rowsLevelSignature = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_legendSignature` · L103–103

[Drilling.UI/Views/CManualInspectionView.xaml.cs:103–103](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L103-L103)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionView._legendSignature |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 103 | variable-initializer | 변수의 초기값을 지정합니다: _legendSignature = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_renderedRevisions` · L104–104

[Drilling.UI/Views/CManualInspectionView.xaml.cs:104–104](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L104-L104)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiRevision>? Drilling.UI.Views.CManualInspectionView._renderedRevisions |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiRevision>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_wideLayout` · L105–105

[Drilling.UI/Views/CManualInspectionView.xaml.cs:105–105](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L105-L105)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool? Drilling.UI.Views.CManualInspectionView._wideLayout |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_focusKey` · L106–106

[Drilling.UI/Views/CManualInspectionView.xaml.cs:106–106](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L106-L106)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionView._focusKey |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_representativeKey` · L107–107

[Drilling.UI/Views/CManualInspectionView.xaml.cs:107–107](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L107-L107)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionView._representativeKey |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_runId` · L108–108

[Drilling.UI/Views/CManualInspectionView.xaml.cs:108–108](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L108-L108)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionView._runId |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 108 | variable-initializer | 변수의 초기값을 지정합니다: _runId = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_localMessage` · L109–109

[Drilling.UI/Views/CManualInspectionView.xaml.cs:109–109](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L109-L109)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionView._localMessage |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 109 | variable-initializer | 변수의 초기값을 지정합니다: _localMessage = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_localMessageVersion` · L110–110

[Drilling.UI/Views/CManualInspectionView.xaml.cs:110–110](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L110-L110)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.UI.Views.CManualInspectionView._localMessageVersion |
| 접근/수식자 | Private / private |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 110 | variable-initializer | 변수의 초기값을 지정합니다: _localMessageVersion = -1 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_cell` · L111–111

[Drilling.UI/Views/CManualInspectionView.xaml.cs:111–111](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L111-L111)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionView._cell |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_head` · L112–112

[Drilling.UI/Views/CManualInspectionView.xaml.cs:112–112](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L112-L112)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionView._head |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_judge` · L113–113

[Drilling.UI/Views/CManualInspectionView.xaml.cs:113–113](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L113-L113)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionView._judge |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 113 | variable-initializer | 변수의 초기값을 지정합니다: _judge = "ALL" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_source` · L114–114

[Drilling.UI/Views/CManualInspectionView.xaml.cs:114–114](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L114-L114)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionView._source |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 114 | variable-initializer | 변수의 초기값을 지정합니다: _source = "ALL" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_query` · L115–115

[Drilling.UI/Views/CManualInspectionView.xaml.cs:115–115](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L115-L115)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionView._query |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 115 | variable-initializer | 변수의 초기값을 지정합니다: _query = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sort` · L116–116

[Drilling.UI/Views/CManualInspectionView.xaml.cs:116–116](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L116-L116)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionView._sort |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 116 | variable-initializer | 변수의 초기값을 지정합니다: _sort = "shot" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_scatterScope` · L117–117

[Drilling.UI/Views/CManualInspectionView.xaml.cs:117–117](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L117-L117)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionView._scatterScope |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 117 | variable-initializer | 변수의 초기값을 지정합니다: _scatterScope = "HEAD" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_scatterHead` · L118–118

[Drilling.UI/Views/CManualInspectionView.xaml.cs:118–118](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L118-L118)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionView._scatterHead |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_scatterOriginal` · L119–119

[Drilling.UI/Views/CManualInspectionView.xaml.cs:119–119](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L119-L119)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionView._scatterOriginal |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_scatterFollowSelection` · L120–120

[Drilling.UI/Views/CManualInspectionView.xaml.cs:120–120](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L120-L120)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionView._scatterFollowSelection |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_workspaceViewBookmark` · L121–121

[Drilling.UI/Views/CManualInspectionView.xaml.cs:121–121](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L121-L121)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark? Drilling.UI.Views.CManualInspectionView._workspaceViewBookmark |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_page` · L122–122

[Drilling.UI/Views/CManualInspectionView.xaml.cs:122–122](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L122-L122)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionView._page |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_updating` · L123–123

[Drilling.UI/Views/CManualInspectionView.xaml.cs:123–123](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L123-L123)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionView._updating |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_attached` · L124–124

[Drilling.UI/Views/CManualInspectionView.xaml.cs:124–124](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L124-L124)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionView._attached |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_requests` · L125–125

[Drilling.UI/Views/CManualInspectionView.xaml.cs:125–125](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L125-L125)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionView._requests |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_actionConfirmationPending` · L126–126

[Drilling.UI/Views/CManualInspectionView.xaml.cs:126–126](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L126-L126)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionView._actionConfirmationPending |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_refreshPending` · L127–127

[Drilling.UI/Views/CManualInspectionView.xaml.cs:127–127](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L127-L127)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionView._refreshPending |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lastMeasurementSequence` · L128–128

[Drilling.UI/Views/CManualInspectionView.xaml.cs:128–128](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L128-L128)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.UI.Views.CManualInspectionView._lastMeasurementSequence |
| 접근/수식자 | Private / private |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lastLimitsVersion` · L129–129

[Drilling.UI/Views/CManualInspectionView.xaml.cs:129–129](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L129-L129)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.UI.Views.CManualInspectionView._lastLimitsVersion |
| 접근/수식자 | Private / private |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 129 | variable-initializer | 변수의 초기값을 지정합니다: _lastLimitsVersion = -1 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lastLimitsSignature` · L130–130

[Drilling.UI/Views/CManualInspectionView.xaml.cs:130–130](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L130-L130)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionView._lastLimitsSignature |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 130 | variable-initializer | 변수의 초기값을 지정합니다: _lastLimitsSignature = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `PageSize` · L131–131

[Drilling.UI/Views/CManualInspectionView.xaml.cs:131–131](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L131-L131)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionView.PageSize |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 131 | variable-initializer | 변수의 초기값을 지정합니다: PageSize = 50 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Busy` · L132–132

[Drilling.UI/Views/CManualInspectionView.xaml.cs:132–132](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L132-L132)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionView.Busy |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ConfirmationForTesting` · L134–134

[Drilling.UI/Views/CManualInspectionView.xaml.cs:134–134](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L134-L134)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<string, string, string, bool>? Drilling.UI.Views.CManualInspectionView.ConfirmationForTesting |
| 접근/수식자 | Internal / internal |
| 반환/값 타입 | System.Func<string, string, string, bool>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ConfirmationForTesting` · L134–134

[Drilling.UI/Views/CManualInspectionView.xaml.cs:134–134](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L134-L134)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<string, string, string, bool>? Drilling.UI.Views.CManualInspectionView.ConfirmationForTesting.get |
| 접근/수식자 | Internal / get |
| 반환/값 타입 | System.Func<string, string, string, bool>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_ConfirmationForTesting` · L134–134

[Drilling.UI/Views/CManualInspectionView.xaml.cs:134–134](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L134-L134)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.ConfirmationForTesting.set |
| 접근/수식자 | Internal / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Func<string, string, string, bool>? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `NumericInputForTesting` · L135–135

[Drilling.UI/Views/CManualInspectionView.xaml.cs:135–135](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L135-L135)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<string, string, string?>? Drilling.UI.Views.CManualInspectionView.NumericInputForTesting |
| 접근/수식자 | Internal / internal |
| 반환/값 타입 | System.Func<string, string, string?>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_NumericInputForTesting` · L135–135

[Drilling.UI/Views/CManualInspectionView.xaml.cs:135–135](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L135-L135)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<string, string, string?>? Drilling.UI.Views.CManualInspectionView.NumericInputForTesting.get |
| 접근/수식자 | Internal / get |
| 반환/값 타입 | System.Func<string, string, string?>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_NumericInputForTesting` · L135–135

[Drilling.UI/Views/CManualInspectionView.xaml.cs:135–135](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L135-L135)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.NumericInputForTesting.set |
| 접근/수식자 | Internal / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Func<string, string, string?>? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L137–159

[Drilling.UI/Views/CManualInspectionView.xaml.cs:137–159](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L137-L159)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionView.CManualInspectionView() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [tests/ManualInspection/UiHarness/BulkFinalConsistencyCases.cs:69–69](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/BulkFinalConsistencyCases.cs#L69-L69) | new CManualInspectionView | False |
| [tests/ManualInspection/UiHarness/BulkFinalConsistencyCases.cs:110–110](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/BulkFinalConsistencyCases.cs#L110-L110) | new CManualInspectionView | False |
| [tests/ManualInspection/UiHarness/BulkFinalConsistencyCases.cs:152–152](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/BulkFinalConsistencyCases.cs#L152-L152) | new CManualInspectionView | False |
| [tests/ManualInspection/UiHarness/BulkHistoryCases.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/BulkHistoryCases.cs#L15-L15) | new CManualInspectionView | False |
| [tests/ManualInspection/UiHarness/CellCsvWorkflowCases.cs:56–56](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/CellCsvWorkflowCases.cs#L56-L56) | new CManualInspectionView | False |
| [tests/ManualInspection/UiHarness/CellCsvWorkflowCases.cs:84–84](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/CellCsvWorkflowCases.cs#L84-L84) | new CManualInspectionView | False |
| [tests/ManualInspection/UiHarness/CellCsvWorkflowCases.cs:116–116](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/CellCsvWorkflowCases.cs#L116-L116) | new CManualInspectionView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:87–87](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L87-L87) | new CManualInspectionView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:389–389](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L389-L389) | new CManualInspectionView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:506–506](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L506-L506) | new CManualInspectionView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:629–629](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L629-L629) | new CManualInspectionView | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:50–51](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L50-L51) | new CManualInspectionView | False |
| [tests/ManualInspection/UiHarness/ExistingFinalCsvCases.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/ExistingFinalCsvCases.cs#L66-L66) | new CManualInspectionView | False |
| [tests/ManualInspection/UiHarness/ExistingFinalCsvCases.cs:98–98](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/ExistingFinalCsvCases.cs#L98-L98) | new CManualInspectionView | False |
| [tests/ManualInspection/UiHarness/FinalOffsetCases.cs:56–56](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/FinalOffsetCases.cs#L56-L56) | new CManualInspectionView | False |
| [tests/ManualInspection/UiHarness/FinalOffsetCases.cs:79–79](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/FinalOffsetCases.cs#L79-L79) | new CManualInspectionView | False |
| [tests/ManualInspection/UiHarness/HardeningCases.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/HardeningCases.cs#L16-L16) | new CManualInspectionView | False |
| [tests/ManualInspection/UiHarness/LocateCellBulkCases.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/LocateCellBulkCases.cs#L31-L31) | new CManualInspectionView | False |
| [tests/ManualInspection/UiHarness/LocateCellBulkCases.cs:90–90](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/LocateCellBulkCases.cs#L90-L90) | new CManualInspectionView | False |
| [tests/ManualInspection/UiHarness/LocateCellBulkCases.cs:138–138](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/LocateCellBulkCases.cs#L138-L138) | new CManualInspectionView | False |
| [tests/ManualInspection/UiHarness/MapFirstCases.cs:22–22](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/MapFirstCases.cs#L22-L22) | new CManualInspectionView | False |
| [tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs#L16-L16) | new CManualInspectionView | False |
| [tests/ManualInspection/UiHarness/OffsetInitCases.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/OffsetInitCases.cs#L14-L14) | new CManualInspectionView | False |
| [tests/ManualInspection/UiHarness/OffsetInitCases.cs:43–43](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/OffsetInitCases.cs#L43-L43) | new CManualInspectionView | False |
| [tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/PerformanceProgressCases.cs#L30-L30) | new CManualInspectionView | False |
| [tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:120–120](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/PerformanceProgressCases.cs#L120-L120) | new CManualInspectionView | False |
| [tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:147–147](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/PerformanceProgressCases.cs#L147-L147) | new CManualInspectionView | False |
| [tests/ManualInspection/UiHarness/Program.cs:47–47](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/Program.cs#L47-L47) | new CManualInspectionView | False |
| [tests/ManualInspection/UiHarness/Program.cs:174–174](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/Program.cs#L174-L174) | new CManualInspectionView | False |
| [tests/ManualInspection/UiHarness/Program.cs:247–247](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/Program.cs#L247-L247) | new CManualInspectionView | False |
| [tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs#L37-L37) | new CManualInspectionView | False |
| [tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs#L82-L82) | new CManualInspectionView | False |
| [tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs:110–110](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs#L110-L110) | new CManualInspectionView | False |
| [tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:42–42](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L42-L42) | new CManualInspectionView | False |
| [tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:88–88](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L88-L88) | new CManualInspectionView | False |
| [tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:121–121](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L121-L121) | new CManualInspectionView | False |
| [tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:138–138](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L138-L138) | new CManualInspectionView | False |
| [tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:159–159](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L159-L159) | new CManualInspectionView | False |
| [tests/ManualInspection/UiHarness/RepresentativeCases.cs:33–33](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/RepresentativeCases.cs#L33-L33) | new CManualInspectionView | False |
| [tests/ManualInspection/UiHarness/SidePanelsCases.cs:35–35](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/SidePanelsCases.cs#L35-L35) | new CManualInspectionView | False |
| [tests/ManualInspection/UiHarness/SidePanelsCases.cs:128–128](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/SidePanelsCases.cs#L128-L128) | new CManualInspectionView | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:27–27](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L27-L27) | new CManualInspectionView | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 139 | InitializeComponent | unresolved | None |
| 141 | SetChoices | candidate | OverloadResolutionFailure |
| 141 | new | resolved | Drilling.UI.Views.CManualInspectionView.Choice.Choice(string, string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:20 |
| 141 | new | resolved | Drilling.UI.Views.CManualInspectionView.Choice.Choice(string, string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:20 |
| 141 | new | resolved | Drilling.UI.Views.CManualInspectionView.Choice.Choice(string, string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:20 |
| 141 | new | resolved | Drilling.UI.Views.CManualInspectionView.Choice.Choice(string, string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:20 |
| 141 | new | resolved | Drilling.UI.Views.CManualInspectionView.Choice.Choice(string, string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:20 |
| 141 | new | resolved | Drilling.UI.Views.CManualInspectionView.Choice.Choice(string, string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:20 |
| 142 | SetChoices | candidate | OverloadResolutionFailure |
| 142 | new | resolved | Drilling.UI.Views.CManualInspectionView.Choice.Choice(string, string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:20 |
| 142 | new | resolved | Drilling.UI.Views.CManualInspectionView.Choice.Choice(string, string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:20 |
| 142 | new | resolved | Drilling.UI.Views.CManualInspectionView.Choice.Choice(string, string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:20 |
| 142 | new | resolved | Drilling.UI.Views.CManualInspectionView.Choice.Choice(string, string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:20 |
| 142 | new | resolved | Drilling.UI.Views.CManualInspectionView.Choice.Choice(string, string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:20 |
| 142 | new | resolved | Drilling.UI.Views.CManualInspectionView.Choice.Choice(string, string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:20 |
| 142 | new | resolved | Drilling.UI.Views.CManualInspectionView.Choice.Choice(string, string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:20 |
| 143 | SetChoices | candidate | OverloadResolutionFailure |
| 143 | new | resolved | Drilling.UI.Views.CManualInspectionView.Choice.Choice(string, string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:20 |
| 143 | new | resolved | Drilling.UI.Views.CManualInspectionView.Choice.Choice(string, string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:20 |
| 143 | new | resolved | Drilling.UI.Views.CManualInspectionView.Choice.Choice(string, string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:20 |
| 144 | SetChoices | candidate | OverloadResolutionFailure |
| 144 | new | resolved | Drilling.UI.Views.CManualInspectionView.Choice.Choice(string, string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:20 |
| 144 | new | resolved | Drilling.UI.Views.CManualInspectionView.Choice.Choice(string, string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:20 |
| 145 | SetChoices | candidate | OverloadResolutionFailure |
| 145 | new | resolved | Drilling.UI.Views.CManualInspectionView.Choice.Choice(string, string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:20 |
| 145 | new | resolved | Drilling.UI.Views.CManualInspectionView.Choice.Choice(string, string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:20 |
| 148 | SetMapCellScope | resolved | void Drilling.UI.Views.CManualInspectionView.SetMapCellScope(int) · Drilling.UI/Views/CManualInspectionView.xaml.cs:810 |
| 149 | SetMapCellScope | candidate | OverloadResolutionFailure |
| 153 | e.Keys.FirstOrDefault | unresolved | None |
| 153 | InputMeasurementValues | candidate | OverloadResolutionFailure |
| 158 | RefreshScatterAxis | resolved | void Drilling.UI.Views.CManualInspectionView.RefreshScatterAxis() · Drilling.UI/Views/CManualInspectionView.xaml.cs:837 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InitializeComponent() |
| 140 | assignment | 값을 대상에 대입합니다: _updating = true |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetChoices(JudgeFilter, [new("ALL", "전체 결과"), new("MEASURED", "측정됨"), new("OK", "측정 OK"), new("NG", "측정 NG"), new("ERROR", "최근 수신 오류"), new("UNMEASURED", "미측정")], "ALL") |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("ALL", "전체 결과") |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("MEASURED", "측정됨") |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("OK", "측정 OK") |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("NG", "측정 NG") |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("ERROR", "최근 수신 오류") |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("UNMEASURED", "미측정") |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetChoices(SourceFilter, [new("ALL", "전체 출처"), new("MEASURED", "MEASURED"), new("IMPORTED", "IMPORTED · 불러온 결과"), new("INTERPOLATED", "INTERPOLATED"), new("MANUAL", "MANUAL"), new("OPERATOR", "OPERATOR · 수동 확정"), new("KE… |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("ALL", "전체 출처") |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("MEASURED", "MEASURED") |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("IMPORTED", "IMPORTED · 불러온 결과") |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("INTERPOLATED", "INTERPOLATED") |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("MANUAL", "MANUAL") |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("OPERATOR", "OPERATOR · 수동 확정") |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("KEPT", "KEPT") |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetChoices(SortFilter, [new("shot", "Shot 순"), new("cell", "Cell 순"), new("error", "편차 크기 순")], "shot") |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("shot", "Shot 순") |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("cell", "Cell 순") |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("error", "편차 크기 순") |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetChoices(ScatterDataCombo, [new("WORKING", "측정 편차"), new("ORIGINAL", "원측정 기록")], "WORKING") |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("WORKING", "측정 편차") |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("ORIGINAL", "원측정 기록") |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetChoices(MeasurementModeCombo, [new("P2P", "P2P · 선택점"), new("FLYING", "Flying · 해당 행 전체")], "P2P") |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("P2P", "P2P · 선택점") |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("FLYING", "Flying · 해당 행 전체") |
| 146 | assignment | 값을 대상에 대입합니다: _updating = false |
| 147 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: PositionMap.SelectionRequested += Map_SelectionRequested |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetMapCellScope(0) |
| 148 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: PositionMap.AllCellsRequested += (_, _) => SetMapCellScope(0) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetMapCellScope(cell) |
| 149 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: PositionMap.CellRequested += (_, cell) => SetMapCellScope(cell) |
| 150 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: PositionMap.OperationRequested += Map_OperationRequested |
| 151 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: PositionMap.ValueInputRequested += async (_, e) => { if (e.Keys.FirstOrDefault() is { } key) await InputMeasurementValues(key, e.ExpectedVersion); } |
| 153 | await | 비동기 완료를 기다립니다: await InputMeasurementValues(key, e.ExpectedVersion) |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.Keys.FirstOrDefault() |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InputMeasurementValues(key, e.ExpectedVersion) |
| 153 | if | 조건에 따라 분기합니다: if (e.Keys.FirstOrDefault() is { } key) |
| 155 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: PositionMap.MessageRequested += ShowMessage |
| 156 | assignment | 값을 대상에 대입합니다: ZoomResetButton.Content = $"{PositionMap.Zoom * 100:0}% · 맞춤" |
| 156 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: PositionMap.ViewChanged += (_, _) => ZoomResetButton.Content = $"{PositionMap.Zoom * 100:0}% · 맞춤" |
| 157 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: ScatterPlot.SelectionRequested += Scatter_SelectionRequested |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshScatterAxis() |
| 158 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: ScatterPlot.ViewChanged += (_, _) => RefreshScatterAxis() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M[".ctor"]
 N0["L153 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetChoices` · L161–166

[Drilling.UI/Views/CManualInspectionView.xaml.cs:161–166](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L161-L166)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.SetChoices(ComboBox, System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionView.Choice>, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| combo | ComboBox | None | False /  |
| choices | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionView.Choice> | None | False /  |
| selected | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:699–699](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L699-L699) | SetChoices | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1220–1220](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1220-L1220) | SetChoices | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 163 | nameof | unresolved | None |
| 164 | choices.ToArray | resolved | Drilling.UI.Views.CManualInspectionView.Choice[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionView.Choice>.ToArray<Drilling.UI.Views.CManualInspectionView.Choice>() |
| 165 | items.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionView.Choice? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionView.Choice>.FirstOrDefault<Drilling.UI.Views.CManualInspectionView.Choice>(System.Func<Drilling.UI.Views.CManualInspectionView.Choice, bool>) |
| 165 | items.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionView.Choice? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionView.Choice>.FirstOrDefault<Drilling.UI.Views.CManualInspectionView.Choice>() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 163 | assignment | 값을 대상에 대입합니다: combo.DisplayMemberPath = nameof(Choice.Label) |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(Choice.Label) |
| 164 | assignment | 값을 대상에 대입합니다: combo.ItemsSource = items |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: choices.ToArray() |
| 164 | local-declaration | 지역 변수를 선언합니다: var items = choices.ToArray(); |
| 164 | variable-initializer | 변수의 초기값을 지정합니다: items = choices.ToArray() |
| 165 | assignment | 값을 대상에 대입합니다: combo.SelectedItem = items.FirstOrDefault(x => x.Value == selected) ?? items.FirstOrDefault() |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: items.FirstOrDefault(x => x.Value == selected) |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: items.FirstOrDefault() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Value` · L167–167

[Drilling.UI/Views/CManualInspectionView.xaml.cs:167–167](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L167-L167)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionView.Value(ComboBox, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| combo | ComboBox | None | False /  |
| fallback | string | None | True / "" |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:700–700](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L700-L700) | Value | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1240–1240](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1240-L1240) | Value | False |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Number` · L168–173

[Drilling.UI/Views/CManualInspectionView.xaml.cs:168–173](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L168-L173)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionView.Number(TextBox) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| box | TextBox | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 170 | double.TryParse | candidate | OverloadResolutionFailure |
| 171 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 171 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(box.Text, NumberStyles.Float, CultureInfo.InvariantCulture, out var value) |
| 170 | if | 조건에 따라 분기합니다: if (!double.TryParse(box.Text, NumberStyles.Float, CultureInfo.InvariantCulture, out var value) &#124;&#124; !double.IsFinite(value) &#124;&#124; value <= 0) |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(value) |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("한계값은 0보다 큰 유한 숫자여야 합니다.") |
| 171 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("한계값은 0보다 큰 유한 숫자여야 합니다."); |
| 172 | return | 호출자에게 값 또는 제어를 반환합니다: return value; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Number"]
 N0["L170 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `View_Loaded` · L175–175

[Drilling.UI/Views/CManualInspectionView.xaml.cs:175–175](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L175-L175)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.View_Loaded(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 175 | AttachController | resolved | void Drilling.UI.Views.CManualInspectionView.AttachController() · Drilling.UI/Views/CManualInspectionView.xaml.cs:268 |
| 175 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionView.Refresh() · Drilling.UI/Views/CManualInspectionView.xaml.cs:292 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AttachController() |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `View_LayoutUpdated` · L176–201

[Drilling.UI/Views/CManualInspectionView.xaml.cs:176–201](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L176-L201)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.View_LayoutUpdated(object?, System.EventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object? | None | False /  |
| e | System.EventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 185 | new Thickness | unresolved | None |
| 195 | Math.Clamp | candidate | OverloadResolutionFailure |
| 195 | double.IsFinite | candidate | OverloadResolutionFailure |
| 196 | Math.Abs | candidate | OverloadResolutionFailure |
| 199 | Math.Abs | candidate | OverloadResolutionFailure |
| 200 | Math.Abs | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 178 | if | 조건에 따라 분기합니다: if (!IsInitialized &#124;&#124; WorkspaceBody is null) |
| 178 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 179 | local-declaration | 지역 변수를 선언합니다: var wide = ActualWidth >= 1300 && ActualHeight >= 700; |
| 179 | variable-initializer | 변수의 초기값을 지정합니다: wide = ActualWidth >= 1300 && ActualHeight >= 700 |
| 180 | if | 조건에 따라 분기합니다: if (_wideLayout != wide) |
| 182 | assignment | 값을 대상에 대입합니다: _wideLayout = wide |
| 184 | assignment | 값을 대상에 대입합니다: InspectorColumn.Width = GridLength.Auto |
| 185 | assignment | 값을 대상에 대입합니다: PointSummaryPanel.Padding = new Thickness(wide ? 12 : 6) |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Thickness(wide ? 12 : 6) |
| 185 | conditional-expression | 조건에 따라 결과식을 선택합니다: wide ? 12 : 6 |
| 186 | assignment | 값을 대상에 대입합니다: PointTitleText.FontSize = wide ? 23 : 19 |
| 186 | conditional-expression | 조건에 따라 결과식을 선택합니다: wide ? 23 : 19 |
| 187 | assignment | 값을 대상에 대입합니다: PointErrorText.FontSize = wide ? 13 : 11 |
| 187 | conditional-expression | 조건에 따라 결과식을 선택합니다: wide ? 13 : 11 |
| 188 | assignment | 값을 대상에 대입합니다: SelectionSummaryText.Visibility = SelectionLevelsText.Visibility = wide ? Visibility.Visible : Visibility.Collapsed |
| 188 | assignment | 값을 대상에 대입합니다: SelectionLevelsText.Visibility = wide ? Visibility.Visible : Visibility.Collapsed |
| 188 | conditional-expression | 조건에 따라 결과식을 선택합니다: wide ? Visibility.Visible : Visibility.Collapsed |
| 192 | local-declaration | 지역 변수를 선언합니다: var viewport = WorkspaceScroll.ViewportHeight; |
| 192 | variable-initializer | 변수의 초기값을 지정합니다: viewport = WorkspaceScroll.ViewportHeight |
| 193 | assignment | 값을 대상에 대입합니다: PositionMap.MinHeight = 1 |
| 193 | if | 조건에 따라 분기합니다: if (PositionMap.MinHeight != 1) |
| 194 | assignment | 값을 대상에 대입합니다: WorkspaceBody.MinHeight = 0 |
| 194 | if | 조건에 따라 분기합니다: if (WorkspaceBody.MinHeight != 0) |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(double.IsFinite(viewport) ? viewport * .28 : 120, 88, 150) |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(viewport) |
| 195 | conditional-expression | 조건에 따라 결과식을 선택합니다: double.IsFinite(viewport) ? viewport * .28 : 120 |
| 195 | local-declaration | 지역 변수를 선언합니다: var tableHeight = Math.Clamp(double.IsFinite(viewport) ? viewport * .28 : 120, 88, 150); |
| 195 | variable-initializer | 변수의 초기값을 지정합니다: tableHeight = Math.Clamp(double.IsFinite(viewport) ? viewport * .28 : 120, 88, 150) |
| 196 | assignment | 값을 대상에 대입합니다: ResultsSectionContent.MaxHeight=tableHeight |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(ResultsSectionContent.MaxHeight-tableHeight) |
| 196 | if | 조건에 따라 분기합니다: if (Math.Abs(ResultsSectionContent.MaxHeight-tableHeight)>.5) |
| 197 | local-declaration | 지역 변수를 선언합니다: var compact = ActualWidth < 1300; |
| 197 | variable-initializer | 변수의 초기값을 지정합니다: compact = ActualWidth < 1300 |
| 198 | conditional-expression | 조건에 따라 결과식을 선택합니다: compact ? 230d : 250d |
| 198 | conditional-expression | 조건에 따라 결과식을 선택합니다: compact ? 260d : 280d |
| 198 | local-declaration | 지역 변수를 선언합니다: var leftWidth = compact ? 230d : 250d; |
| 198 | local-declaration | 지역 변수를 선언합니다: var rightWidth = compact ? 260d : 280d; |
| 198 | variable-initializer | 변수의 초기값을 지정합니다: leftWidth = compact ? 230d : 250d |
| 198 | variable-initializer | 변수의 초기값을 지정합니다: rightWidth = compact ? 260d : 280d |
| 199 | assignment | 값을 대상에 대입합니다: LeftInspectorScroll.Width=leftWidth |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(LeftInspectorScroll.Width-leftWidth) |
| 199 | if | 조건에 따라 분기합니다: if (Math.Abs(LeftInspectorScroll.Width-leftWidth)>.5) |
| 200 | assignment | 값을 대상에 대입합니다: InspectorScroll.Width=rightWidth |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(InspectorScroll.Width-rightWidth) |
| 200 | if | 조건에 따라 분기합니다: if (Math.Abs(InspectorScroll.Width-rightWidth)>.5) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["View_LayoutUpdated"]
 N0["L178 if"]
 M -->|포함| N0
 N1["L180 if"]
 M -->|포함| N1
 N2["L193 if"]
 M -->|포함| N2
 N3["L194 if"]
 M -->|포함| N3
 N4["L196 if"]
 M -->|포함| N4
 N5["L199 if"]
 M -->|포함| N5
 N6["L200 if"]
 M -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sidePaneTransition` · L202–202

[Drilling.UI/Views/CManualInspectionView.xaml.cs:202–202](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L202-L202)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionView._sidePaneTransition |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LeftPane_SelectionChanged` · L203–204

[Drilling.UI/Views/CManualInspectionView.xaml.cs:203–204](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L203-L204)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.LeftPane_SelectionChanged(object, SelectionChangedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | SelectionChangedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 204 | ReferenceEquals | candidate | OverloadResolutionFailure |
| 204 | ActivateSidePane | resolved | void Drilling.UI.Views.CManualInspectionView.ActivateSidePane(bool) · Drilling.UI/Views/CManualInspectionView.xaml.cs:220 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(e.OriginalSource,sender) |
| 204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ActivateSidePane(true) |
| 204 | if | 조건에 따라 분기합니다: if (ReferenceEquals(e.OriginalSource,sender)) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["LeftPane_SelectionChanged"]
 N0["L204 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RightPane_SelectionChanged` · L205–206

[Drilling.UI/Views/CManualInspectionView.xaml.cs:205–206](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L205-L206)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.RightPane_SelectionChanged(object, SelectionChangedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | SelectionChangedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 206 | ReferenceEquals | candidate | OverloadResolutionFailure |
| 206 | ActivateSidePane | resolved | void Drilling.UI.Views.CManualInspectionView.ActivateSidePane(bool) · Drilling.UI/Views/CManualInspectionView.xaml.cs:220 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(e.OriginalSource,sender) |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ActivateSidePane(false) |
| 206 | if | 조건에 따라 분기합니다: if (ReferenceEquals(e.OriginalSource,sender)) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RightPane_SelectionChanged"]
 N0["L206 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ScatterPane_SelectionChanged` · L209–214

[Drilling.UI/Views/CManualInspectionView.xaml.cs:209–214](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L209-L214)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.ScatterPane_SelectionChanged(object, SelectionChangedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | SelectionChangedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 211 | ReferenceEquals | candidate | OverloadResolutionFailure |
| 213 | ScatterPlot.InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(e.OriginalSource,sender) |
| 211 | if | 조건에 따라 분기합니다: if (!ReferenceEquals(e.OriginalSource,sender) &#124;&#124; !IsInitialized &#124;&#124; _updating &#124;&#124; _sidePaneTransition) |
| 211 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 212 | assignment | 값을 대상에 대입합니다: ScatterSettingsSection.IsExpanded=true |
| 212 | if | 조건에 따라 분기합니다: if (ScatterPaneTabs.SelectedIndex==2) |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ScatterPlot.InvalidateVisual() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ScatterPane_SelectionChanged"]
 N0["L211 if"]
 M -->|포함| N0
 N1["L212 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SettingsPane_SelectionChanged` · L215–219

[Drilling.UI/Views/CManualInspectionView.xaml.cs:215–219](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L215-L219)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.SettingsPane_SelectionChanged(object, SelectionChangedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | SelectionChangedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 217 | ReferenceEquals | candidate | OverloadResolutionFailure |
| 218 | Levels_Click | resolved | void Drilling.UI.Views.CManualInspectionView.Levels_Click(object, RoutedEventArgs) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1215 |
| 218 | new RoutedEventArgs | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 217 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(e.OriginalSource,sender) |
| 217 | if | 조건에 따라 분기합니다: if (!ReferenceEquals(e.OriginalSource,sender) &#124;&#124; !IsInitialized &#124;&#124; _updating &#124;&#124; _sidePaneTransition) |
| 217 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 218 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Levels_Click(this,new RoutedEventArgs()) |
| 218 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs() |
| 218 | if | 조건에 따라 분기합니다: if (SettingsPaneTabs.SelectedIndex==2 && LevelSettingsPanel.Children.Count==0) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SettingsPane_SelectionChanged"]
 N0["L217 if"]
 M -->|포함| N0
 N1["L218 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ActivateSidePane` · L220–242

[Drilling.UI/Views/CManualInspectionView.xaml.cs:220–242](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L220-L242)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.ActivateSidePane(bool) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| left | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:204–204](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L204-L204) | ActivateSidePane | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:206–206](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L206-L206) | ActivateSidePane | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:258–258](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L258-L258) | ActivateSidePane | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:259–259](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L259-L259) | ActivateSidePane | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 222 | if | 조건에 따라 분기합니다: if (!IsInitialized &#124;&#124; _updating &#124;&#124; _sidePaneTransition &#124;&#124; LeftPaneTabs is null &#124;&#124; RightPaneTabs is null) |
| 222 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 223 | assignment | 값을 대상에 대입합니다: _sidePaneTransition=true |
| 224 | try | 예외 처리 범위입니다: try |
| 226 | if | 조건에 따라 분기합니다: if (left) |
| 228 | assignment | 값을 대상에 대입합니다: LeftInspectorSection.IsExpanded=true |
| 229 | assignment | 값을 대상에 대입합니다: WorkInfoSection.IsExpanded=true |
| 229 | if | 조건에 따라 분기합니다: if (LeftPaneTabs.SelectedIndex==0) |
| 230 | assignment | 값을 대상에 대입합니다: ScatterSection.IsExpanded=true |
| 230 | else | 앞 조건이 거짓인 경로입니다: else |
| 230 | if | 조건에 따라 분기합니다: if (LeftPaneTabs.SelectedIndex==3) |
| 231 | assignment | 값을 대상에 대입합니다: SettingsSection.IsExpanded=true |
| 231 | else | 앞 조건이 거짓인 경로입니다: else |
| 231 | if | 조건에 따라 분기합니다: if (LeftPaneTabs.SelectedIndex==4) |
| 233 | else | 앞 조건이 거짓인 경로입니다: else |
| 235 | assignment | 값을 대상에 대입합니다: InspectorSection.IsExpanded=true |
| 236 | assignment | 값을 대상에 대입합니다: PointDetailsSection.IsExpanded=true |
| 236 | if | 조건에 따라 분기합니다: if (RightPaneTabs.SelectedIndex==0) |
| 237 | assignment | 값을 대상에 대입합니다: ReferenceSection.IsExpanded=true |
| 237 | else | 앞 조건이 거짓인 경로입니다: else |
| 237 | if | 조건에 따라 분기합니다: if (RightPaneTabs.SelectedIndex==1) |
| 238 | assignment | 값을 대상에 대입합니다: CorrectionSection.IsExpanded=true |
| 238 | else | 앞 조건이 거짓인 경로입니다: else |
| 238 | if | 조건에 따라 분기합니다: if (RightPaneTabs.SelectedIndex==2) |
| 241 | assignment | 값을 대상에 대입합니다: _sidePaneTransition=false |
| 241 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ActivateSidePane"]
 N0["L222 if"]
 M -->|포함| N0
 N1["L224 try"]
 M -->|포함| N1
 N2["L226 if"]
 N1 -->|포함| N2
 N3["L229 if"]
 N2 -->|포함| N3
 N4["L230 else"]
 N3 -->|포함| N4
 N5["L230 if"]
 N3 -->|포함| N5
 N6["L231 else"]
 N4 -->|포함| N6
 N7["L231 if"]
 N4 -->|포함| N7
 N8["L233 else"]
 N2 -->|포함| N8
 N9["L236 if"]
 N8 -->|포함| N9
 N10["L237 else"]
 N9 -->|포함| N10
 N11["L237 if"]
 N9 -->|포함| N11
 N12["L238 else"]
 N10 -->|포함| N12
 N13["L238 if"]
 N10 -->|포함| N13
 N14["L241 finally"]
 N1 -->|포함| N14
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SideSection_Expanded` · L243–260

[Drilling.UI/Views/CManualInspectionView.xaml.cs:243–260](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L243-L260)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.SideSection_Expanded(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 245 | ReferenceEquals | candidate | OverloadResolutionFailure |
| 258 | ReferenceEquals | candidate | OverloadResolutionFailure |
| 258 | ActivateSidePane | resolved | void Drilling.UI.Views.CManualInspectionView.ActivateSidePane(bool) · Drilling.UI/Views/CManualInspectionView.xaml.cs:220 |
| 259 | ReferenceEquals | candidate | OverloadResolutionFailure |
| 259 | ActivateSidePane | resolved | void Drilling.UI.Views.CManualInspectionView.ActivateSidePane(bool) · Drilling.UI/Views/CManualInspectionView.xaml.cs:220 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(e.OriginalSource,sender) |
| 245 | if | 조건에 따라 분기합니다: if (!ReferenceEquals(e.OriginalSource,sender) &#124;&#124; !IsInitialized &#124;&#124; _updating &#124;&#124; _sidePaneTransition &#124;&#124; LeftPaneTabs is null &#124;&#124; RightPaneTabs is null) |
| 246 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 247 | assignment | 값을 대상에 대입합니다: _sidePaneTransition=true |
| 248 | try | 예외 처리 범위입니다: try |
| 250 | local-declaration | 지역 변수를 선언합니다: var name=(sender as FrameworkElement)?.Name; |
| 250 | variable-initializer | 변수의 초기값을 지정합니다: name=(sender as FrameworkElement)?.Name |
| 251 | local-declaration | 지역 변수를 선언합니다: int? left=name switch { "WorkInfoSection" or "SearchSection"=>0,"ScatterSection" or "ScatterSettingsSection"=>3,"SettingsSection"=>4,_=>null }; |
| 251 | switch-expression | 값별 결과식을 선택합니다: name switch { "WorkInfoSection" or "SearchSection"=>0,"ScatterSection" or "ScatterSettingsSection"=>3,"SettingsSection"=>4,_=>null } |
| 251 | variable-initializer | 변수의 초기값을 지정합니다: left=name switch { "WorkInfoSection" or "SearchSection"=>0,"ScatterSection" or "ScatterSettingsSection"=>3,"SettingsSection"=>4,_=>null } |
| 252 | local-declaration | 지역 변수를 선언합니다: int? right=name switch { "PointDetailsSection"=>0,"ReferenceSection"=>1,"CorrectionSection"=>2,_=>null }; |
| 252 | switch-expression | 값별 결과식을 선택합니다: name switch { "PointDetailsSection"=>0,"ReferenceSection"=>1,"CorrectionSection"=>2,_=>null } |
| 252 | variable-initializer | 변수의 초기값을 지정합니다: right=name switch { "PointDetailsSection"=>0,"ReferenceSection"=>1,"CorrectionSection"=>2,_=>null } |
| 253 | assignment | 값을 대상에 대입합니다: LeftInspectorSection.IsExpanded=true |
| 253 | assignment | 값을 대상에 대입합니다: LeftPaneTabs.SelectedIndex=li |
| 253 | if | 조건에 따라 분기합니다: if (left is int li) |
| 254 | assignment | 값을 대상에 대입합니다: InspectorSection.IsExpanded=true |
| 254 | assignment | 값을 대상에 대입합니다: RightPaneTabs.SelectedIndex=ri |
| 254 | if | 조건에 따라 분기합니다: if (right is int ri) |
| 255 | assignment | 값을 대상에 대입합니다: ScatterPaneTabs.SelectedIndex=2 |
| 255 | if | 조건에 따라 분기합니다: if (name=="ScatterSettingsSection") |
| 257 | assignment | 값을 대상에 대입합니다: _sidePaneTransition=false |
| 257 | finally | 종료 정리 구간입니다: finally |
| 258 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(sender,LeftInspectorSection) |
| 258 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ActivateSidePane(true) |
| 258 | if | 조건에 따라 분기합니다: if (ReferenceEquals(sender,LeftInspectorSection)) |
| 259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(sender,InspectorSection) |
| 259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ActivateSidePane(false) |
| 259 | else | 앞 조건이 거짓인 경로입니다: else |
| 259 | if | 조건에 따라 분기합니다: if (ReferenceEquals(sender,InspectorSection)) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SideSection_Expanded"]
 N0["L245 if"]
 M -->|포함| N0
 N1["L248 try"]
 M -->|포함| N1
 N2["L251 switch-expression"]
 N1 -->|포함| N2
 N3["L252 switch-expression"]
 N1 -->|포함| N3
 N4["L253 if"]
 N1 -->|포함| N4
 N5["L254 if"]
 N1 -->|포함| N5
 N6["L255 if"]
 N1 -->|포함| N6
 N7["L257 finally"]
 N1 -->|포함| N7
 N8["L258 if"]
 M -->|포함| N8
 N9["L259 else"]
 N8 -->|포함| N9
 N10["L259 if"]
 N8 -->|포함| N10
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `View_Unloaded` · L261–261

[Drilling.UI/Views/CManualInspectionView.xaml.cs:261–261](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L261-L261)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.View_Unloaded(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 261 | DetachController | resolved | void Drilling.UI.Views.CManualInspectionView.DetachController() · Drilling.UI/Views/CManualInspectionView.xaml.cs:273 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 261 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DetachController() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `View_DataContextChanged` · L262–267

[Drilling.UI/Views/CManualInspectionView.xaml.cs:262–267](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L262-L267)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.View_DataContextChanged(object, DependencyPropertyChangedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | DependencyPropertyChangedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 264 | DetachController | resolved | void Drilling.UI.Views.CManualInspectionView.DetachController() · Drilling.UI/Views/CManualInspectionView.xaml.cs:273 |
| 265 | AttachController | resolved | void Drilling.UI.Views.CManualInspectionView.AttachController() · Drilling.UI/Views/CManualInspectionView.xaml.cs:268 |
| 266 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionView.Refresh() · Drilling.UI/Views/CManualInspectionView.xaml.cs:292 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 264 | assignment | 값을 대상에 대입합니다: _controller = DataContext as IManualInspectionController |
| 264 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DetachController() |
| 265 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AttachController() |
| 265 | if | 조건에 따라 분기합니다: if (IsLoaded) |
| 266 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 266 | if | 조건에 따라 분기합니다: if (IsInitialized) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["View_DataContextChanged"]
 N0["L265 if"]
 M -->|포함| N0
 N1["L266 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AttachController` · L268–272

[Drilling.UI/Views/CManualInspectionView.xaml.cs:268–272](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L268-L272)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.AttachController() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:175–175](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L175-L175) | AttachController | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:265–265](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L265-L265) | AttachController | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 270 | assignment | 값을 대상에 대입합니다: _controller = DataContext as IManualInspectionController |
| 271 | assignment | 값을 대상에 대입합니다: _attached = true |
| 271 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: _controller.Changed += Controller_Changed |
| 271 | if | 조건에 따라 분기합니다: if (_controller is not null && !_attached) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AttachController"]
 N0["L271 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DetachController` · L273–277

[Drilling.UI/Views/CManualInspectionView.xaml.cs:273–277](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L273-L277)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.DetachController() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:261–261](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L261-L261) | DetachController | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:264–264](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L264-L264) | DetachController | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 275 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: _controller.Changed -= Controller_Changed |
| 275 | if | 조건에 따라 분기합니다: if (_controller is not null && _attached) |
| 276 | assignment | 값을 대상에 대입합니다: _attached = false |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DetachController"]
 N0["L275 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Controller_Changed` · L278–286

[Drilling.UI/Views/CManualInspectionView.xaml.cs:278–286](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L278-L286)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.Controller_Changed(object?, System.EventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object? | None | False /  |
| e | System.EventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 280 | Dispatcher.CheckAccess | unresolved | None |
| 282 | Interlocked.Exchange | resolved | int System.Threading.Interlocked.Exchange(ref int, int) |
| 283 | Dispatcher.BeginInvoke | unresolved | None |
| 283 | new Action | unresolved | None |
| 283 | Interlocked.Exchange | resolved | int System.Threading.Interlocked.Exchange(ref int, int) |
| 283 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionView.Refresh() · Drilling.UI/Views/CManualInspectionView.xaml.cs:292 |
| 285 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionView.Refresh() · Drilling.UI/Views/CManualInspectionView.xaml.cs:292 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatcher.CheckAccess() |
| 280 | if | 조건에 따라 분기합니다: if (!Dispatcher.CheckAccess()) |
| 282 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.Exchange(ref _refreshPending, 1) |
| 282 | if | 조건에 따라 분기합니다: if (Interlocked.Exchange(ref _refreshPending, 1) != 0) |
| 282 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 283 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatcher.BeginInvoke(DispatcherPriority.Background, new Action(() => { Interlocked.Exchange(ref _refreshPending, 0); Refresh(); })) |
| 283 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Action(() => { Interlocked.Exchange(ref _refreshPending, 0); Refresh(); }) |
| 283 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.Exchange(ref _refreshPending, 0) |
| 283 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 283 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 285 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Controller_Changed"]
 N0["L280 if"]
 M -->|포함| N0
 N1["L282 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `FocusPoint` · L288–290

[Drilling.UI/Views/CManualInspectionView.xaml.cs:288–290](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L288-L290)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiPoint? Drilling.UI.Views.CManualInspectionView.FocusPoint |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiPoint? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 288 | _points.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.TryGetValue(string, out Drilling.UI.Views.CManualInspectionUiPoint) |
| 289 | _snapshot.Points.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiPoint? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.FirstOrDefault<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 289 | _selected.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 290 | _filtered.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiPoint? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.FirstOrDefault<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 290 | _filtered.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiPoint? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.FirstOrDefault<Drilling.UI.Views.CManualInspectionUiPoint>() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 288 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _points.TryGetValue(_focusKey, out var point) |
| 288 | conditional-expression | 조건에 따라 결과식을 선택합니다: _focusKey is not null && _points.TryGetValue(_focusKey, out var point) ? point : (_selected.Count == 0 ? null : _snapshot.Points.FirstOrDefault(p => _selected.Contains(p.Key))) ?? _filtered.FirstOrDefault(p => !p.IsMasked) ?? _fil |
| 289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.FirstOrDefault(p => _selected.Contains(p.Key)) |
| 289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Contains(p.Key) |
| 289 | conditional-expression | 조건에 따라 결과식을 선택합니다: _selected.Count == 0 ? null : _snapshot.Points.FirstOrDefault(p => _selected.Contains(p.Key)) |
| 290 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _filtered.FirstOrDefault(p => !p.IsMasked) |
| 290 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _filtered.FirstOrDefault() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Refresh` · L292–393

[Drilling.UI/Views/CManualInspectionView.xaml.cs:292–393](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L292-L393)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.Refresh() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:175–175](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L175-L175) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:266–266](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L266-L266) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:283–283](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L283-L283) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:285–285](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L285-L285) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:700–700](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L700-L700) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:712–712](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L712-L712) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:713–713](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L713-L713) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:717–717](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L717-L717) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:718–718](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L718-L718) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:719–719](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L719-L719) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:739–739](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L739-L739) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:795–795](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L795-L795) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:797–797](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L797-L797) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:798–798](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L798-L798) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:802–802](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L802-L802) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:808–808](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L808-L808) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:816–816](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L816-L816) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:833–833](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L833-L833) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:860–860](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L860-L860) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:861–861](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L861-L861) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:862–862](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L862-L862) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:877–877](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L877-L877) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:880–880](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L880-L880) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:934–934](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L934-L934) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:962–962](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L962-L962) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:981–981](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L981-L981) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1030–1030](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1030-L1030) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1033–1033](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1033-L1033) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1054–1054](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1054-L1054) | Refresh | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1185–1185](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1185-L1185) | Refresh | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 298 | new | resolved | Drilling.UI.Views.CManualInspectionUiSnapshot.CManualInspectionUiSnapshot() · Drilling.UI/Views/CManualInspectionUiContract.cs:184 |
| 301 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 302 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 306 | _snapshot.Points.GroupBy(p => p.Key, StringComparer.Ordinal).ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.UI.Views.CManualInspectionUiPoint>>.ToDictionary<System.Linq.IGrouping<string, Drilling.UI.Views.CManualInspectionUiPoint>, string, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<System.Linq.IGrouping<string, Drilling.UI.Views.CManualInspectionUiPoint>, string>, System.Func<System.Linq.IGrouping<string, Drilling.UI.Views.CManualInspectionUiPoint>, Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IEqualityComparer<string>?) |
| 306 | _snapshot.Points.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.UI.Views.CManualInspectionUiPoint>> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.GroupBy<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 306 | g.First | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.First<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 309 | _snapshot.Points.Select(p => p.HeadNo).Where(head => head is >= 1 and <= 8).Distinct().OrderBy(x => x).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 309 | _snapshot.Points.Select(p => p.HeadNo).Where(head => head is >= 1 and <= 8).Distinct().OrderBy | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.OrderBy<int, int>(System.Func<int, int>) |
| 309 | _snapshot.Points.Select(p => p.HeadNo).Where(head => head is >= 1 and <= 8).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 309 | _snapshot.Points.Select(p => p.HeadNo).Where | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Where<int>(System.Func<int, bool>) |
| 309 | _snapshot.Points.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 314 | _snapshot.Points.Select(p => p.CellNo).Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where(cell => cell > 0).Distinct().OrderBy(cell => cell).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 314 | _snapshot.Points.Select(p => p.CellNo).Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where(cell => cell > 0).Distinct().OrderBy | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.OrderBy<int, int>(System.Func<int, int>) |
| 314 | _snapshot.Points.Select(p => p.CellNo).Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where(cell => cell > 0).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 314 | _snapshot.Points.Select(p => p.CellNo).Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Where<int>(System.Func<int, bool>) |
| 314 | _snapshot.Points.Select(p => p.CellNo).Concat | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Concat<int>(System.Collections.Generic.IEnumerable<int>) |
| 314 | _snapshot.Points.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 314 | _snapshot.CellLayouts.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Select<Drilling.UI.Views.CManualInspectionUiCellLayout, int>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, int>) |
| 318 | _selected.RemoveWhere | resolved | int System.Collections.Generic.HashSet<string>.RemoveWhere(System.Predicate<string>) |
| 318 | _points.ContainsKey | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.ContainsKey(string) |
| 322 | _selected.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 323 | _snapshot.Points.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiPoint? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.FirstOrDefault<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 328 | _scatterCells.Clear | resolved | void System.Collections.Generic.HashSet<int>.Clear() |
| 328 | _scatterCells.Add | resolved | bool System.Collections.Generic.HashSet<int>.Add(int) |
| 331 | _points.ContainsKey | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.ContainsKey(string) |
| 335 | cells.Contains | resolved | bool System.ReadOnlySpan<int>.Contains<int>(int) |
| 335 | cells.FirstOrDefault | resolved | int System.Collections.Generic.IEnumerable<int>.FirstOrDefault<int>() |
| 336 | heads.Contains | resolved | bool System.ReadOnlySpan<int>.Contains<int>(int) |
| 339 | SetChoices | candidate | OverloadResolutionFailure |
| 339 | new[] { new Choice("0", "전체 Cell") }.Concat | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionView.Choice> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionView.Choice>.Concat<Drilling.UI.Views.CManualInspectionView.Choice>(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionView.Choice>) |
| 339 | new Choice | resolved | Drilling.UI.Views.CManualInspectionView.Choice.Choice(string, string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:20 |
| 339 | cells.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionView.Choice> System.Collections.Generic.IEnumerable<int>.Select<int, Drilling.UI.Views.CManualInspectionView.Choice>(System.Func<int, Drilling.UI.Views.CManualInspectionView.Choice>) |
| 339 | new Choice | resolved | Drilling.UI.Views.CManualInspectionView.Choice.Choice(string, string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:20 |
| 339 | n.ToString | resolved · 동적 구현 선택 가능 | string int.ToString() |
| 339 | _cell.ToString | resolved · 동적 구현 선택 가능 | string int.ToString() |
| 340 | SetChoices | candidate | OverloadResolutionFailure |
| 340 | new[] { new Choice("0", "전체 Head") }.Concat | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionView.Choice> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionView.Choice>.Concat<Drilling.UI.Views.CManualInspectionView.Choice>(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionView.Choice>) |
| 340 | new Choice | resolved | Drilling.UI.Views.CManualInspectionView.Choice.Choice(string, string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:20 |
| 340 | heads.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionView.Choice> System.Collections.Generic.IEnumerable<int>.Select<int, Drilling.UI.Views.CManualInspectionView.Choice>(System.Func<int, Drilling.UI.Views.CManualInspectionView.Choice>) |
| 340 | new Choice | resolved | Drilling.UI.Views.CManualInspectionView.Choice.Choice(string, string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:20 |
| 340 | n.ToString | resolved · 동적 구현 선택 가능 | string int.ToString() |
| 340 | _head.ToString | resolved · 동적 구현 선택 가능 | string int.ToString() |
| 342 | SelectValue | candidate | OverloadResolutionFailure |
| 342 | _cell.ToString | resolved · 동적 구현 선택 가능 | string int.ToString() |
| 342 | SelectValue | candidate | OverloadResolutionFailure |
| 342 | _head.ToString | resolved · 동적 구현 선택 가능 | string int.ToString() |
| 349 | _points.ContainsKey | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.ContainsKey(string) |
| 351 | Dispatcher.BeginInvoke | unresolved | None |
| 351 | new Action | unresolved | None |
| 351 | InspectorScroll.ScrollToTop | unresolved | None |
| 353 | SelectValue | candidate | OverloadResolutionFailure |
| 353 | SelectValue | candidate | OverloadResolutionFailure |
| 353 | SelectValue | candidate | OverloadResolutionFailure |
| 354 | SelectValue | candidate | OverloadResolutionFailure |
| 355 | FilteredPoints | resolved | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionView.FilteredPoints() · Drilling.UI/Views/CManualInspectionView.xaml.cs:400 |
| 358 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 360 | _snapshot.StatusText.ReplaceLineEndings | resolved | string string.ReplaceLineEndings(string) |
| 362 | StatusText.SetResourceReference | unresolved | None |
| 363 | CManualInspectionUiPoint.Number | resolved | string Drilling.UI.Views.CManualInspectionUiPoint.Number(double?, bool) · Drilling.UI/Views/CManualInspectionUiContract.cs:124 |
| 363 | CManualInspectionUiPoint.Number | resolved | string Drilling.UI.Views.CManualInspectionUiPoint.Number(double?, bool) · Drilling.UI/Views/CManualInspectionUiContract.cs:124 |
| 364 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 366 | RefreshFinalOffsetInfo | resolved | void Drilling.UI.Views.CManualInspectionView.RefreshFinalOffsetInfo() · Drilling.UI/Views/CManualInspectionView.xaml.cs:424 |
| 368 | RefreshMessage | resolved | void Drilling.UI.Views.CManualInspectionView.RefreshMessage() · Drilling.UI/Views/CManualInspectionView.xaml.cs:1319 |
| 369 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 372 | _snapshot.Points.Where(p => (_cell == 0 &#124;&#124; p.CellNo == _cell) && (_head == 0 &#124;&#124; p.HeadNo == _head)).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 372 | _snapshot.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 375 | PositionMap.Configure | unresolved | None |
| 376 | _selected.Count | resolved | int System.Collections.Generic.IEnumerable<string>.Count<string>(System.Func<string, bool>) |
| 376 | _filteredKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 382 | string.IsNullOrWhiteSpace | candidate | OverloadResolutionFailure |
| 383 | string.IsNullOrWhiteSpace | candidate | OverloadResolutionFailure |
| 384 | MapLegend | resolved | string Drilling.UI.Views.CManualInspectionView.MapLegend() · Drilling.UI/Views/CManualInspectionView.xaml.cs:617 |
| 387 | RefreshMapLegend | resolved | void Drilling.UI.Views.CManualInspectionView.RefreshMapLegend() · Drilling.UI/Views/CManualInspectionView.xaml.cs:626 |
| 390 | RefreshRows | resolved | void Drilling.UI.Views.CManualInspectionView.RefreshRows() · Drilling.UI/Views/CManualInspectionView.xaml.cs:450 |
| 390 | RefreshReference | resolved | void Drilling.UI.Views.CManualInspectionView.RefreshReference() · Drilling.UI/Views/CManualInspectionView.xaml.cs:479 |
| 390 | RefreshCorrection | resolved | void Drilling.UI.Views.CManualInspectionView.RefreshCorrection() · Drilling.UI/Views/CManualInspectionView.xaml.cs:503 |
| 390 | RefreshDetails | resolved | void Drilling.UI.Views.CManualInspectionView.RefreshDetails() · Drilling.UI/Views/CManualInspectionView.xaml.cs:526 |
| 390 | RefreshScatter | resolved | void Drilling.UI.Views.CManualInspectionView.RefreshScatter() · Drilling.UI/Views/CManualInspectionView.xaml.cs:644 |
| 390 | RefreshButtons | resolved | void Drilling.UI.Views.CManualInspectionView.RefreshButtons() · Drilling.UI/Views/CManualInspectionView.xaml.cs:581 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 294 | if | 조건에 따라 분기합니다: if (!IsInitialized &#124;&#124; _updating) |
| 294 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 295 | assignment | 값을 대상에 대입합니다: _updating = true |
| 296 | try | 예외 처리 범위입니다: try |
| 298 | assignment | 값을 대상에 대입합니다: _snapshot = _controller?.Snapshot ?? new() |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_projectedPoints, _snapshot.Points) |
| 301 | local-declaration | 지역 변수를 선언합니다: var pointsChanged = !ReferenceEquals(_projectedPoints, _snapshot.Points); |
| 301 | variable-initializer | 변수의 초기값을 지정합니다: pointsChanged = !ReferenceEquals(_projectedPoints, _snapshot.Points) |
| 302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_projectedCellLayouts, _snapshot.CellLayouts) |
| 302 | local-declaration | 지역 변수를 선언합니다: var cellsChanged = !ReferenceEquals(_projectedCellLayouts, _snapshot.CellLayouts); |
| 302 | variable-initializer | 변수의 초기값을 지정합니다: cellsChanged = !ReferenceEquals(_projectedCellLayouts, _snapshot.CellLayouts) |
| 303 | if | 조건에 따라 분기합니다: if (pointsChanged) |
| 305 | assignment | 값을 대상에 대입합니다: _projectedPoints = _snapshot.Points |
| 306 | assignment | 값을 대상에 대입합니다: _points = _snapshot.Points.GroupBy(p => p.Key, StringComparer.Ordinal).ToDictionary(g => g.Key, g => g.First(), StringComparer.Ordinal) |
| 306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.GroupBy(p => p.Key, StringComparer.Ordinal).ToDictionary(g => g.Key, g => g.First(), StringComparer.Ordinal) |
| 306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.GroupBy(p => p.Key, StringComparer.Ordinal) |
| 306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.First() |
| 309 | assignment | 값을 대상에 대입합니다: _headChoices = _snapshot.Points.Select(p => p.HeadNo).Where(head => head is >= 1 and <= 8).Distinct().OrderBy(x => x).ToArray() |
| 309 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(p => p.HeadNo).Where(head => head is >= 1 and <= 8).Distinct().OrderBy(x => x).ToArray() |
| 309 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(p => p.HeadNo).Where(head => head is >= 1 and <= 8).Distinct().OrderBy(x => x) |
| 309 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(p => p.HeadNo).Where(head => head is >= 1 and <= 8).Distinct() |
| 309 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(p => p.HeadNo).Where(head => head is >= 1 and <= 8) |
| 309 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(p => p.HeadNo) |
| 311 | if | 조건에 따라 분기합니다: if (pointsChanged &#124;&#124; cellsChanged) |
| 313 | assignment | 값을 대상에 대입합니다: _projectedCellLayouts = _snapshot.CellLayouts |
| 314 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(p => p.CellNo).Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) |
| 314 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(p => p.CellNo) |
| 314 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.CellLayouts.Select(cell => cell.CellNo) |
| 314 | assignment | 값을 대상에 대입합니다: _cellChoices = _snapshot.Points.Select(p => p.CellNo).Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where(cell => cell > 0).Distinct().OrderBy(cell => cell).ToArray() |
| 314 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(p => p.CellNo).Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where(cell => cell > 0).Distinct().OrderBy(cell => cell).ToArray() |
| 314 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(p => p.CellNo).Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where(cell => cell > 0).Distinct().OrderBy(cell => cell) |
| 314 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(p => p.CellNo).Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where(cell => cell > 0).Distinct() |
| 314 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(p => p.CellNo).Concat(_snapshot.CellLayouts.Select(cell => cell.CellNo)) .Where(cell => cell > 0) |
| 316 | assignment | 값을 대상에 대입합니다: _scatterProjectedPoints = null |
| 316 | if | 조건에 따라 분기합니다: if (cellsChanged) |
| 318 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.RemoveWhere(k => !_points.ContainsKey(k)) |
| 318 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _points.ContainsKey(k) |
| 319 | local-declaration | 지역 변수를 선언합니다: var workspaceIdentity = _snapshot.RecipeId + "&#124;" + _snapshot.RunId + "&#124;" + _snapshot.CoordinateSignature; |
| 319 | variable-initializer | 변수의 초기값을 지정합니다: workspaceIdentity = _snapshot.RecipeId + "&#124;" + _snapshot.RunId + "&#124;" + _snapshot.CoordinateSignature |
| 320 | if | 조건에 따라 분기합니다: if (_runId != workspaceIdentity) |
| 322 | assignment | 값을 대상에 대입합니다: _runId = workspaceIdentity |
| 322 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 322 | assignment | 값을 대상에 대입합니다: _representativeKey = null |
| 322 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Clear() |
| 323 | assignment | 값을 대상에 대입합니다: _cell = _snapshot.Points.FirstOrDefault()?.CellNo ?? 0 |
| 323 | assignment | 값을 대상에 대입합니다: _head = 0 |
| 323 | assignment | 값을 대상에 대입합니다: _judge = _source = "ALL" |
| 323 | assignment | 값을 대상에 대입합니다: _source = "ALL" |
| 323 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.FirstOrDefault() |
| 324 | assignment | 값을 대상에 대입합니다: _query = "" |
| 324 | assignment | 값을 대상에 대입합니다: _page = 0 |
| 324 | assignment | 값을 대상에 대입합니다: SearchBox.Text = "" |
| 325 | assignment | 값을 대상에 대입합니다: _localMessage = "" |
| 326 | assignment | 값을 대상에 대입합니다: _scatterScope = "HEAD" |
| 326 | assignment | 값을 대상에 대입합니다: _scatterHead = 0 |
| 326 | assignment | 값을 대상에 대입합니다: _scatterOriginal = false |
| 326 | assignment | 값을 대상에 대입합니다: _scatterFollowSelection = false |
| 327 | assignment | 값을 대상에 대입합니다: PositionMap.IsPanTool = false |
| 327 | assignment | 값을 대상에 대입합니다: PositionMap.Cursor = Cursors.Cross |
| 328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _scatterCells.Clear() |
| 328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _scatterCells.Add(_cell) |
| 328 | if | 조건에 따라 분기합니다: if (_cell != 0) |
| 331 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _points.ContainsKey(_representativeKey) |
| 331 | if | 조건에 따라 분기합니다: if (_representativeKey is not null && !_points.ContainsKey(_representativeKey)) |
| 332 | assignment | 값을 대상에 대입합니다: _representativeKey = null |
| 333 | local-declaration | 지역 변수를 선언합니다: var cells = _cellChoices; |
| 333 | variable-initializer | 변수의 초기값을 지정합니다: cells = _cellChoices |
| 334 | local-declaration | 지역 변수를 선언합니다: var heads = _headChoices; |
| 334 | variable-initializer | 변수의 초기값을 지정합니다: heads = _headChoices |
| 335 | assignment | 값을 대상에 대입합니다: _cell = cells.FirstOrDefault() |
| 335 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Contains(_cell) |
| 335 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.FirstOrDefault() |
| 335 | if | 조건에 따라 분기합니다: if (_cell != 0 && !cells.Contains(_cell)) |
| 336 | assignment | 값을 대상에 대입합니다: _head = 0 |
| 336 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads.Contains(_head) |
| 336 | if | 조건에 따라 분기합니다: if (_head != 0 && !heads.Contains(_head)) |
| 337 | if | 조건에 따라 분기합니다: if (pointsChanged &#124;&#124; cellsChanged) |
| 339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetChoices(CellFilter, new[] { new Choice("0", "전체 Cell") }.Concat(cells.Select(n => new Choice(n.ToString(), $"Cell {n}"))), _cell.ToString()) |
| 339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[] { new Choice("0", "전체 Cell") }.Concat(cells.Select(n => new Choice(n.ToString(), $"Cell {n}"))) |
| 339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Choice("0", "전체 Cell") |
| 339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Select(n => new Choice(n.ToString(), $"Cell {n}")) |
| 339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Choice(n.ToString(), $"Cell {n}") |
| 339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: n.ToString() |
| 339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cell.ToString() |
| 340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetChoices(HeadFilter, new[] { new Choice("0", "전체 Head") }.Concat(heads.Select(n => new Choice(n.ToString(), $"Head {n}"))), _head.ToString()) |
| 340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[] { new Choice("0", "전체 Head") }.Concat(heads.Select(n => new Choice(n.ToString(), $"Head {n}"))) |
| 340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Choice("0", "전체 Head") |
| 340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads.Select(n => new Choice(n.ToString(), $"Head {n}")) |
| 340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Choice(n.ToString(), $"Head {n}") |
| 340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: n.ToString() |
| 340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _head.ToString() |
| 342 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectValue(CellFilter, _cell.ToString()) |
| 342 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cell.ToString() |
| 342 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectValue(HeadFilter, _head.ToString()) |
| 342 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _head.ToString() |
| 342 | else | 앞 조건이 거짓인 경로입니다: else |
| 343 | local-declaration | 지역 변수를 선언합니다: var newMeasurement = _snapshot.MeasurementSequence > _lastMeasurementSequence; |
| 343 | variable-initializer | 변수의 초기값을 지정합니다: newMeasurement = _snapshot.MeasurementSequence > _lastMeasurementSequence |
| 344 | assignment | 값을 대상에 대입합니다: _lastMeasurementSequence = _snapshot.MeasurementSequence |
| 345 | if | 조건에 따라 분기합니다: if (newMeasurement) |
| 349 | assignment | 값을 대상에 대입합니다: _focusKey = measuredKey |
| 349 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _points.ContainsKey(measuredKey) |
| 349 | if | 조건에 따라 분기합니다: if (_snapshot.LastMeasuredPointKey is { } measuredKey && _points.ContainsKey(measuredKey)) |
| 350 | assignment | 값을 대상에 대입합니다: InspectorSection.IsExpanded = true |
| 351 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatcher.BeginInvoke(DispatcherPriority.Loaded, new Action(() => InspectorScroll.ScrollToTop())) |
| 351 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Action(() => InspectorScroll.ScrollToTop()) |
| 351 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InspectorScroll.ScrollToTop() |
| 353 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectValue(JudgeFilter, _judge) |
| 353 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectValue(SourceFilter, _source) |
| 353 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectValue(SortFilter, _sort) |
| 354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectValue(ScatterDataCombo, _scatterOriginal ? "ORIGINAL" : "WORKING") |
| 354 | conditional-expression | 조건에 따라 결과식을 선택합니다: _scatterOriginal ? "ORIGINAL" : "WORKING" |
| 355 | assignment | 값을 대상에 대입합니다: _filtered = FilteredPoints() |
| 355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FilteredPoints() |
| 356 | assignment | 값을 대상에 대입합니다: ContextText.Text = $"{(_snapshot.IsSimulation ? "SIM · 설비 명령 없음" : "실제 설비")} &#124; Recipe {_snapshot.RecipeId}{(_snapshot.IsOffsetEditPending ? " · Offset 미저장" : "")}" |
| 356 | conditional-expression | 조건에 따라 결과식을 선택합니다: _snapshot.IsSimulation ? "SIM · 설비 명령 없음" : "실제 설비" |
| 356 | conditional-expression | 조건에 따라 결과식을 선택합니다: _snapshot.IsOffsetEditPending ? " · Offset 미저장" : "" |
| 357 | assignment | 값을 대상에 대입합니다: ContextText.ToolTip = $"Recipe {_snapshot.RecipeId}\nRun {_snapshot.RunId}\n활성 보정 {_snapshot.ActiveRevisionId}" |
| 358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(_snapshot.SynchronizationText) |
| 358 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(_snapshot.SynchronizationText) ? "" : "\n" + _snapshot.SynchronizationText |
| 358 | local-declaration | 지역 변수를 선언합니다: var statusDetails = _snapshot.StatusText + (string.IsNullOrWhiteSpace(_snapshot.SynchronizationText) ? "" : "\n" + _snapshot.SynchronizationText); |
| 358 | variable-initializer | 변수의 초기값을 지정합니다: statusDetails = _snapshot.StatusText + (string.IsNullOrWhiteSpace(_snapshot.SynchronizationText) ? "" : "\n" + _snapshot.SynchronizationText) |
| 359 | conditional-expression | 조건에 따라 결과식을 선택합니다: Busy ? "진행 중 · " : "" |
| 359 | assignment | 값을 대상에 대입합니다: StatusText.Text = (Busy ? "진행 중 · " : "") + (_snapshot.SyncPending ? "동기화 대기 · " : "") + _snapshot.StatusText.ReplaceLineEndings(" · ") |
| 360 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.StatusText.ReplaceLineEndings(" · ") |
| 360 | conditional-expression | 조건에 따라 결과식을 선택합니다: _snapshot.SyncPending ? "동기화 대기 · " : "" |
| 361 | assignment | 값을 대상에 대입합니다: StatusText.ToolTip = statusDetails + (_snapshot.SyncPending ? "\n새 결과 대기 중 · 현재 작업을 마치면 반영합니다." : "") |
| 361 | conditional-expression | 조건에 따라 결과식을 선택합니다: _snapshot.SyncPending ? "\n새 결과 대기 중 · 현재 작업을 마치면 반영합니다." : "" |
| 362 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StatusText.SetResourceReference(TextBlock.ForegroundProperty, Busy ? "AccentTextBrush" : "TextPrimaryBrush") |
| 362 | conditional-expression | 조건에 따라 결과식을 선택합니다: Busy ? "AccentTextBrush" : "TextPrimaryBrush" |
| 363 | assignment | 값을 대상에 대입합니다: StagePositionText.Text = $"확인한 위치 X {CManualInspectionUiPoint.Number(_snapshot.StageXmm)} / Y {CManualInspectionUiPoint.Number(_snapshot.StageYmm)} mm" |
| 363 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionUiPoint.Number(_snapshot.StageXmm) |
| 363 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionUiPoint.Number(_snapshot.StageYmm) |
| 364 | assignment | 값을 대상에 대입합니다: PersistenceText.Text = _snapshot.PersistenceText + (string.IsNullOrWhiteSpace(_snapshot.SourcePath) ? "" : " · " + _snapshot.SourcePath) |
| 364 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(_snapshot.SourcePath) |
| 364 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(_snapshot.SourcePath) ? "" : " · " + _snapshot.SourcePath |
| 365 | assignment | 값을 대상에 대입합니다: PersistenceText.ToolTip = PersistenceText.Text |
| 366 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshFinalOffsetInfo() |
| 367 | assignment | 값을 대상에 대입합니다: _localMessage = "" |
| 367 | if | 조건에 따라 분기합니다: if (_localMessageVersion != _snapshot.Version) |
| 368 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMessage() |
| 369 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_scopedSource, _snapshot.Points) |
| 369 | if | 조건에 따라 분기합니다: if (!ReferenceEquals(_scopedSource, _snapshot.Points) &#124;&#124; _scopedCell != _cell &#124;&#124; _scopedHead != _head) |
| 371 | assignment | 값을 대상에 대입합니다: _scopedSource = _snapshot.Points |
| 371 | assignment | 값을 대상에 대입합니다: _scopedCell = _cell |
| 371 | assignment | 값을 대상에 대입합니다: _scopedHead = _head |
| 372 | assignment | 값을 대상에 대입합니다: _scopedCache = _snapshot.Points.Where(p => (_cell == 0 &#124;&#124; p.CellNo == _cell) && (_head == 0 &#124;&#124; p.HeadNo == _head)).ToArray() |
| 372 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(p => (_cell == 0 &#124;&#124; p.CellNo == _cell) && (_head == 0 &#124;&#124; p.HeadNo == _head)).ToArray() |
| 372 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(p => (_cell == 0 &#124;&#124; p.CellNo == _cell) && (_head == 0 &#124;&#124; p.HeadNo == _head)) |
| 374 | local-declaration | 지역 변수를 선언합니다: var scoped = _scopedCache; |
| 374 | variable-initializer | 변수의 초기값을 지정합니다: scoped = _scopedCache |
| 375 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PositionMap.Configure(_snapshot, scoped, _filtered, _selected, _focusKey, _representativeKey, "level", $"{_cell}&#124;{_head}", showCellOverview: _cell == 0) |
| 376 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Count(key => _filteredKeys.Contains(key)) |
| 376 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _filteredKeys.Contains(key) |
| 376 | local-declaration | 지역 변수를 선언합니다: var visibleSelection = _selected.Count(key => _filteredKeys.Contains(key)); |
| 376 | variable-initializer | 변수의 초기값을 지정합니다: visibleSelection = _selected.Count(key => _filteredKeys.Contains(key)) |
| 377 | local-declaration | 지역 변수를 선언합니다: var hiddenSelection = _selected.Count - visibleSelection; |
| 377 | variable-initializer | 변수의 초기값을 지정합니다: hiddenSelection = _selected.Count - visibleSelection |
| 378 | assignment | 값을 대상에 대입합니다: SelectionCountText.Text = $"선택 {_selected.Count:N0}점" + (hiddenSelection > 0 ? $" · 숨김 {hiddenSelection:N0}점" : "") + $" · 지도 {_filtered.Count:N0}점" |
| 378 | conditional-expression | 조건에 따라 결과식을 선택합니다: hiddenSelection > 0 ? $" · 숨김 {hiddenSelection:N0}점" : "" |
| 379 | assignment | 값을 대상에 대입합니다: SelectionCountText.ToolTip = $"선택 집합 전체 {_selected.Count:N0}점 = 현재 지도에서 보이는 선택 {visibleSelection:N0}점 + 다른 Cell/Head·필터로 숨겨진 선택 {hiddenSelection:N0}점.\n지도 {_filtered.Count:N0} / 전체 {_snapshot.Points.Count:N0}점. 우클릭 동작의 확인창에서 실제 실행 |
| 380 | assignment | 값을 대상에 대입합니다: FilterNoticeText.Text = _head != 0 &#124;&#124; _judge != "ALL" &#124;&#124; _source != "ALL" &#124;&#124; _query.Length > 0 ? "세부 필터가 지도·표에 적용되어 있습니다. 산포도는 별도 범위를 사용합니다." : "" |
| 380 | conditional-expression | 조건에 따라 결과식을 선택합니다: _head != 0 &#124;&#124; _judge != "ALL" &#124;&#124; _source != "ALL" &#124;&#124; _query.Length > 0 ? "세부 필터가 지도·표에 적용되어 있습니다. 산포도는 별도 범위를 사용합니다." : "" |
| 382 | assignment | 값을 대상에 대입합니다: FilterNoticeText.Visibility = string.IsNullOrWhiteSpace(FilterNoticeText.Text) ? Visibility.Collapsed : Visibility.Visible |
| 382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(FilterNoticeText.Text) |
| 382 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(FilterNoticeText.Text) ? Visibility.Collapsed : Visibility.Visible |
| 383 | assignment | 값을 대상에 대입합니다: WorkInfoSection.Header = string.IsNullOrWhiteSpace(FilterNoticeText.Text) ? "필터 · 범례 · 작업 정보" : "필터 · 범례 · 작업 정보 · 필터 적용 중" |
| 383 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(FilterNoticeText.Text) |
| 383 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(FilterNoticeText.Text) ? "필터 · 범례 · 작업 정보" : "필터 · 범례 · 작업 정보 · 필터 적용 중" |
| 384 | assignment | 값을 대상에 대입합니다: MapLegendText.Text = MapLegend() |
| 384 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MapLegend() |
| 385 | assignment | 값을 대상에 대입합니다: MapLegendText.ToolTip = MapLegendText.Text |
| 386 | assignment | 값을 대상에 대입합니다: MapLegendItems.ToolTip = MapLegendText.Text |
| 387 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMapLegend() |
| 388 | assignment | 값을 대상에 대입합니다: ColorDescriptionText.Text = "측정 편차 Δ · NG 빨강 · 초기화/미측정 회색" |
| 389 | assignment | 값을 대상에 대입합니다: ColorDescriptionText.ToolTip = "지도와 표는 현재 측정·복사 편차를 보여줍니다. 실측과 대표 복사 모두 일괄 보정에서 각 점의 기존 Review Offset에 이번 편차를 반영합니다. 같은 편차라도 기존값에 따라 최종값은 달라집니다." |
| 390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshRows() |
| 390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshReference() |
| 390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshCorrection() |
| 390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshDetails() |
| 390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshScatter() |
| 390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshButtons() |
| 392 | assignment | 값을 대상에 대입합니다: _updating = false |
| 392 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Refresh"]
 N0["L294 if"]
 M -->|포함| N0
 N1["L296 try"]
 M -->|포함| N1
 N2["L303 if"]
 N1 -->|포함| N2
 N3["L311 if"]
 N1 -->|포함| N3
 N4["L316 if"]
 N3 -->|포함| N4
 N5["L320 if"]
 N1 -->|포함| N5
 N6["L328 if"]
 N5 -->|포함| N6
 N7["L331 if"]
 N1 -->|포함| N7
 N8["L335 if"]
 N1 -->|포함| N8
 N9["L336 if"]
 N1 -->|포함| N9
 N10["L337 if"]
 N1 -->|포함| N10
 N11["L342 else"]
 N10 -->|포함| N11
 N12["L345 if"]
 N1 -->|포함| N12
 N13["L349 if"]
 N12 -->|포함| N13
 N14["L367 if"]
 N1 -->|포함| N14
 N15["L369 if"]
 N1 -->|포함| N15
 N16["L392 finally"]
 N1 -->|포함| N16
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SelectValue` · L399–399

[Drilling.UI/Views/CManualInspectionView.xaml.cs:399–399](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L399-L399)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.SelectValue(ComboBox, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| combo | ComboBox | None | False /  |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 399 | combo.Items.OfType<Choice>().FirstOrDefault | unresolved | None |
| 399 | combo.Items.OfType<Choice> | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 399 | assignment | 값을 대상에 대입합니다: combo.SelectedItem = combo.Items.OfType<Choice>().FirstOrDefault(x => x.Value == value) |
| 399 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: combo.Items.OfType<Choice>().FirstOrDefault(x => x.Value == value) |
| 399 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: combo.Items.OfType<Choice>() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FilteredPoints` · L400–421

[Drilling.UI/Views/CManualInspectionView.xaml.cs:400–421](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L400-L421)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionView.FilteredPoints() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:355–355](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L355-L355) | FilteredPoints | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 402 | new FilterProjection | resolved | Drilling.UI.Views.CManualInspectionView.FilterProjection.FilterProjection(int, int, string, string, string, string, string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:96 |
| 403 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 404 | _snapshot.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 410 | (p.Key + " " + p.Identity).Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 411 | (_sort switch { "cell" => points.OrderBy(p => p.CellNo).ThenBy(p => p.HeadNo).ThenBy(p => p.ShotNo).ThenBy(p => p.BeamNo), "error" => points.OrderByDescending(p => CManualInspectionLevels.Metric(p.MeasurementXUm,p.MeasurementYUm,_snapshot.LevelMetric) ?? double.NegativeInfinity).ThenBy(p => p.Key, StringComparer.Ordinal), _ => points.OrderBy(p => p… | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 413 | points.OrderBy(p => p.CellNo).ThenBy(p => p.HeadNo).ThenBy(p => p.ShotNo).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ThenBy<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 413 | points.OrderBy(p => p.CellNo).ThenBy(p => p.HeadNo).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ThenBy<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 413 | points.OrderBy(p => p.CellNo).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ThenBy<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 413 | points.OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.OrderBy<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 414 | points.OrderByDescending(p => CManualInspectionLevels.Metric(p.MeasurementXUm,p.MeasurementYUm,_snapshot.LevelMetric) ?? double.NegativeInfinity).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ThenBy<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>, System.Collections.Generic.IComparer<string>?) |
| 414 | points.OrderByDescending | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.OrderByDescending<Drilling.UI.Views.CManualInspectionUiPoint, double>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, double>) |
| 414 | CManualInspectionLevels.Metric | resolved | double? Drilling.UI.Views.CManualInspectionLevels.Metric(double?, double?, string) · Drilling.UI/Views/CManualInspectionUiContract.cs:159 |
| 416 | points.OrderBy(p => p.ShotNo).ThenBy(p => p.CellNo).ThenBy(p => p.HeadNo).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ThenBy<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 416 | points.OrderBy(p => p.ShotNo).ThenBy(p => p.CellNo).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ThenBy<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 416 | points.OrderBy(p => p.ShotNo).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ThenBy<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 416 | points.OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.OrderBy<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 419 | _filteredCache.Select(p => p.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 419 | _filteredCache.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 402 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FilterProjection(_cell, _head, _judge, _source, _query, _sort, _snapshot.LevelMetric) |
| 402 | local-declaration | 지역 변수를 선언합니다: var projection = new FilterProjection(_cell, _head, _judge, _source, _query, _sort, _snapshot.LevelMetric); |
| 402 | variable-initializer | 변수의 초기값을 지정합니다: projection = new FilterProjection(_cell, _head, _judge, _source, _query, _sort, _snapshot.LevelMetric) |
| 403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_filteredSource, _snapshot.Points) |
| 403 | if | 조건에 따라 분기합니다: if (ReferenceEquals(_filteredSource, _snapshot.Points) && _filterProjection == projection) |
| 403 | return | 호출자에게 값 또는 제어를 반환합니다: return _filteredCache; |
| 404 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(p => (_cell == 0 &#124;&#124; p.CellNo == _cell) && (_head == 0 &#124;&#124; p.HeadNo == _head) && (_judge == "ALL" &#124;&#124; _judge == "MEASURED" && p.HasMeasurementHistory &#124;&#124; _judge == "UNMEASURED" && !p.IsMasked && !p.Has… |
| 404 | local-declaration | 지역 변수를 선언합니다: var points = _snapshot.Points.Where(p => (_cell == 0 &#124;&#124; p.CellNo == _cell) && (_head == 0 &#124;&#124; p.HeadNo == _head) && (_judge == "ALL" &#124;&#124; _judge == "MEASURED" && p.HasMeasurementHistory &#124;&#124; _judge == "UNMEASURED" && !p.IsMasked && !p. |
| 404 | variable-initializer | 변수의 초기값을 지정합니다: points = _snapshot.Points.Where(p => (_cell == 0 &#124;&#124; p.CellNo == _cell) && (_head == 0 &#124;&#124; p.HeadNo == _head) && (_judge == "ALL" &#124;&#124; _judge == "MEASURED" && p.HasMeasurementHistory &#124;&#124; _judge == "UNMEASURED" && !p.IsMasked && !p.HasM |
| 409 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.IsProxy ? "MANUAL" : p.MeasurementSourceCode |
| 410 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (p.Key + " " + p.Identity).Contains(_query, StringComparison.OrdinalIgnoreCase) |
| 411 | assignment | 값을 대상에 대입합니다: _filteredCache = (_sort switch { "cell" => points.OrderBy(p => p.CellNo).ThenBy(p => p.HeadNo).ThenBy(p => p.ShotNo).ThenBy(p => p.BeamNo), "error" => points.OrderByDescending(p => CManualInspectionLevels.Metric(p.MeasurementXUm,p |
| 411 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (_sort switch { "cell" => points.OrderBy(p => p.CellNo).ThenBy(p => p.HeadNo).ThenBy(p => p.ShotNo).ThenBy(p => p.BeamNo), "error" => points.OrderByDescending(p => CManualInspectionLevels.Metric(p.MeasurementXUm,p.Measur… |
| 411 | switch-expression | 값별 결과식을 선택합니다: _sort switch { "cell" => points.OrderBy(p => p.CellNo).ThenBy(p => p.HeadNo).ThenBy(p => p.ShotNo).ThenBy(p => p.BeamNo), "error" => points.OrderByDescending(p => CManualInspectionLevels.Metric(p.MeasurementXUm,p.MeasurementYUm,_s |
| 413 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.OrderBy(p => p.CellNo).ThenBy(p => p.HeadNo).ThenBy(p => p.ShotNo).ThenBy(p => p.BeamNo) |
| 413 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.OrderBy(p => p.CellNo).ThenBy(p => p.HeadNo).ThenBy(p => p.ShotNo) |
| 413 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.OrderBy(p => p.CellNo).ThenBy(p => p.HeadNo) |
| 413 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.OrderBy(p => p.CellNo) |
| 414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionLevels.Metric(p.MeasurementXUm,p.MeasurementYUm,_snapshot.LevelMetric) |
| 414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.OrderByDescending(p => CManualInspectionLevels.Metric(p.MeasurementXUm,p.MeasurementYUm,_snapshot.LevelMetric) ?? double.NegativeInfinity).ThenBy(p => p.Key, StringComparer.Ordinal) |
| 414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.OrderByDescending(p => CManualInspectionLevels.Metric(p.MeasurementXUm,p.MeasurementYUm,_snapshot.LevelMetric) ?? double.NegativeInfinity) |
| 416 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.OrderBy(p => p.ShotNo).ThenBy(p => p.CellNo).ThenBy(p => p.HeadNo).ThenBy(p => p.BeamNo) |
| 416 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.OrderBy(p => p.ShotNo).ThenBy(p => p.CellNo).ThenBy(p => p.HeadNo) |
| 416 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.OrderBy(p => p.ShotNo).ThenBy(p => p.CellNo) |
| 416 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.OrderBy(p => p.ShotNo) |
| 418 | assignment | 값을 대상에 대입합니다: _filteredSource = _snapshot.Points |
| 418 | assignment | 값을 대상에 대입합니다: _filterProjection = projection |
| 419 | assignment | 값을 대상에 대입합니다: _filteredKeys = _filteredCache.Select(p => p.Key).ToHashSet(StringComparer.Ordinal) |
| 419 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _filteredCache.Select(p => p.Key).ToHashSet(StringComparer.Ordinal) |
| 419 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _filteredCache.Select(p => p.Key) |
| 420 | return | 호출자에게 값 또는 제어를 반환합니다: return _filteredCache; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FilteredPoints"]
 N0["L403 if"]
 M -->|포함| N0
 N1["L411 switch-expression"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshFinalOffsetInfo` · L424–444

[Drilling.UI/Views/CManualInspectionView.xaml.cs:424–444](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L424-L444)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.RefreshFinalOffsetInfo() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:366–366](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L366-L366) | RefreshFinalOffsetInfo | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 427 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 432 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 433 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 439 | _snapshot.FinalOffsetStatusText.Contains | resolved | bool string.Contains(string, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 426 | local-declaration | 지역 변수를 선언합니다: var known = _snapshot.HasFinalOffsetSnapshot; |
| 426 | variable-initializer | 변수의 초기값을 지정합니다: known = _snapshot.HasFinalOffsetSnapshot |
| 427 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(_snapshot.FinalOffsetFilePath) |
| 427 | local-declaration | 지역 변수를 선언합니다: var hasFile = known && !string.IsNullOrWhiteSpace(_snapshot.FinalOffsetFilePath); |
| 427 | variable-initializer | 변수의 초기값을 지정합니다: hasFile = known && !string.IsNullOrWhiteSpace(_snapshot.FinalOffsetFilePath) |
| 428 | assignment | 값을 대상에 대입합니다: FinalOffsetFileText.Text = hasFile ? _snapshot.FinalOffsetFileName : known ? "아직 저장된 최종 보정 파일 없음" : "최종 저장값 확인 대기" |
| 428 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasFile ? _snapshot.FinalOffsetFileName : known ? "아직 저장된 최종 보정 파일 없음" : "최종 저장값 확인 대기" |
| 428 | conditional-expression | 조건에 따라 결과식을 선택합니다: known ? "아직 저장된 최종 보정 파일 없음" : "최종 저장값 확인 대기" |
| 429 | assignment | 값을 대상에 대입합니다: FinalOffsetFileText.ToolTip = hasFile ? _snapshot.FinalOffsetFilePath + "\nSHA-256 " + _snapshot.FinalOffsetContentSha256 : _snapshot.FinalOffsetStatusText |
| 429 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasFile ? _snapshot.FinalOffsetFilePath + "\nSHA-256 " + _snapshot.FinalOffsetContentSha256 : _snapshot.FinalOffsetStatusText |
| 430 | assignment | 값을 대상에 대입합니다: FinalOffsetInfoText.Text = hasFile ? $"{_snapshot.FinalOffsetSavedAt:MM-dd HH:mm:ss} · {_snapshot.FinalOffsetRowCount:N0} Shot · Init {_snapshot.FinalOffsetInitializedRowCount:N0}\nDESIGN µm · " + (string.IsNullOrWhiteSpace(_snaps |
| 430 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasFile ? $"{_snapshot.FinalOffsetSavedAt:MM-dd HH:mm:ss} · {_snapshot.FinalOffsetRowCount:N0} Shot · Init {_snapshot.FinalOffsetInitializedRowCount:N0}\nDESIGN µm · " + (string.IsNullOrWhiteSpace(_snapshot.LastSaveVerificationTex |
| 432 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(_snapshot.LastSaveVerificationText) |
| 432 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(_snapshot.LastSaveVerificationText) ? "저장된 최종값" : _snapshot.LastSaveVerificationText |
| 433 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(_snapshot.LastSaveVerificationText) |
| 433 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(_snapshot.LastSaveVerificationText) ? _snapshot.FinalOffsetStatusText : _snapshot.LastSaveVerificationText + "\n최종 CSV 재조회 필요 · DESIGN µm" |
| 435 | assignment | 값을 대상에 대입합니다: FinalOffsetInfoText.ToolTip = _snapshot.FinalOffsetStatusText + "\n" + _snapshot.LastSaveVerificationText |
| 438 | assignment | 값을 대상에 대입합니다: FinalCsvSourceText.Text = "Offset CSV · " + (hasFile ? _snapshot.FinalOffsetFileName : known ? "저장 CSV 없음" : _snapshot.FinalOffsetStatusText.Contains("실패", StringComparison.Ordinal) ? "CSV 읽기 확인 필요" : "CSV 확인 중") |
| 438 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasFile ? _snapshot.FinalOffsetFileName : known ? "저장 CSV 없음" : _snapshot.FinalOffsetStatusText.Contains("실패", StringComparison.Ordinal) ? "CSV 읽기 확인 필요" : "CSV 확인 중" |
| 439 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.FinalOffsetStatusText.Contains("실패", StringComparison.Ordinal) |
| 439 | conditional-expression | 조건에 따라 결과식을 선택합니다: known ? "저장 CSV 없음" : _snapshot.FinalOffsetStatusText.Contains("실패", StringComparison.Ordinal) ? "CSV 읽기 확인 필요" : "CSV 확인 중" |
| 439 | conditional-expression | 조건에 따라 결과식을 선택합니다: _snapshot.FinalOffsetStatusText.Contains("실패", StringComparison.Ordinal) ? "CSV 읽기 확인 필요" : "CSV 확인 중" |
| 440 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasFile ? _snapshot.FinalOffsetFilePath + "\nSHA-256 " + _snapshot.FinalOffsetContentSha256 + "\n" : "" |
| 440 | assignment | 값을 대상에 대입합니다: FinalCsvSourceBadge.ToolTip = (hasFile ? _snapshot.FinalOffsetFilePath + "\nSHA-256 " + _snapshot.FinalOffsetContentSha256 + "\n" : "") + _snapshot.FinalOffsetStatusText + "\n현재 저장된 CSV · 측정/복사 작업값과 별도" |
| 442 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: ContextText.ToolTip += "\n최종 Review Offset: " + (hasFile ? _snapshot.FinalOffsetFilePath : FinalOffsetFileText.Text) |
| 442 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasFile ? _snapshot.FinalOffsetFilePath : FinalOffsetFileText.Text |
| 443 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: StatusText.ToolTip += "\n" + _snapshot.FinalOffsetStatusText |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshRows` · L450–477

[Drilling.UI/Views/CManualInspectionView.xaml.cs:450–477](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L450-L477)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.RefreshRows() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:390–390](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L390-L390) | RefreshRows | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 452 | Math.Max | resolved | int System.Math.Max(int, int) |
| 452 | Math.Ceiling | resolved | double System.Math.Ceiling(double) |
| 452 | Math.Clamp | resolved | int System.Math.Clamp(int, int, int) |
| 453 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 453 | _snapshot.LevelBoundsUm.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<double>.Select<double, string>(System.Func<double, string>) |
| 453 | value.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 454 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 454 | _rowsSelection.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 457 | _rowsSelection.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 457 | _rowsSelection.UnionWith | resolved | void System.Collections.Generic.HashSet<string>.UnionWith(System.Collections.Generic.IEnumerable<string>) |
| 458 | _filtered.Skip(_page * PageSize).Take(PageSize) .Select(point => new GridRow(point, _selected.Contains(point.Key), RowCheckChanged, CManualInspectionDrawing.Level(point,_snapshot))).ToArray | resolved | Drilling.UI.Views.CManualInspectionView.GridRow[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionView.GridRow>.ToArray<Drilling.UI.Views.CManualInspectionView.GridRow>() |
| 458 | _filtered.Skip(_page * PageSize).Take(PageSize) .Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionView.GridRow> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionView.GridRow>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionView.GridRow>) |
| 458 | _filtered.Skip(_page * PageSize).Take | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Take<Drilling.UI.Views.CManualInspectionUiPoint>(int) |
| 458 | _filtered.Skip | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Skip<Drilling.UI.Views.CManualInspectionUiPoint>(int) |
| 459 | new GridRow | resolved | Drilling.UI.Views.CManualInspectionView.GridRow.GridRow(Drilling.UI.Views.CManualInspectionUiPoint, bool, System.Action<Drilling.UI.Views.CManualInspectionView.GridRow>, int) · Drilling.UI/Views/CManualInspectionView.xaml.cs:69 |
| 459 | _selected.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 459 | CManualInspectionDrawing.Level | resolved | int Drilling.UI.Views.CManualInspectionDrawing.Level(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiSnapshot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1881 |
| 463 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 452 | assignment | 값을 대상에 대입합니다: _page = Math.Clamp(_page, 0, pages - 1) |
| 452 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, (int)Math.Ceiling(_filtered.Count / (double)PageSize)) |
| 452 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling(_filtered.Count / (double)PageSize) |
| 452 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(_page, 0, pages - 1) |
| 452 | local-declaration | 지역 변수를 선언합니다: var pages = Math.Max(1, (int)Math.Ceiling(_filtered.Count / (double)PageSize)); |
| 452 | variable-initializer | 변수의 초기값을 지정합니다: pages = Math.Max(1, (int)Math.Ceiling(_filtered.Count / (double)PageSize)) |
| 453 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("&#124;", _snapshot.LevelBoundsUm.Select(value => value.ToString("R", CultureInfo.InvariantCulture))) |
| 453 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.LevelBoundsUm.Select(value => value.ToString("R", CultureInfo.InvariantCulture)) |
| 453 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.ToString("R", CultureInfo.InvariantCulture) |
| 453 | local-declaration | 지역 변수를 선언합니다: var levels = _snapshot.LevelMetric + "&#124;" + string.Join("&#124;", _snapshot.LevelBoundsUm.Select(value => value.ToString("R", CultureInfo.InvariantCulture))); |
| 453 | variable-initializer | 변수의 초기값을 지정합니다: levels = _snapshot.LevelMetric + "&#124;" + string.Join("&#124;", _snapshot.LevelBoundsUm.Select(value => value.ToString("R", CultureInfo.InvariantCulture))) |
| 454 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_rowsSource, _filtered) |
| 454 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _rowsSelection.SetEquals(_selected) |
| 454 | if | 조건에 따라 분기합니다: if (!ReferenceEquals(_rowsSource, _filtered) &#124;&#124; _rowsPage != _page &#124;&#124; _rowsLevelSignature != levels &#124;&#124; !_rowsSelection.SetEquals(_selected)) |
| 456 | assignment | 값을 대상에 대입합니다: _rowsSource = _filtered |
| 456 | assignment | 값을 대상에 대입합니다: _rowsPage = _page |
| 456 | assignment | 값을 대상에 대입합니다: _rowsLevelSignature = levels |
| 457 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _rowsSelection.Clear() |
| 457 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _rowsSelection.UnionWith(_selected) |
| 458 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _filtered.Skip(_page * PageSize).Take(PageSize) |
| 458 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _filtered.Skip(_page * PageSize) |
| 458 | assignment | 값을 대상에 대입합니다: ResultGrid.ItemsSource = _filtered.Skip(_page * PageSize).Take(PageSize) .Select(point => new GridRow(point, _selected.Contains(point.Key), RowCheckChanged, CManualInspectionDrawing.Level(point,_snapshot))).ToArray() |
| 458 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _filtered.Skip(_page * PageSize).Take(PageSize) .Select(point => new GridRow(point, _selected.Contains(point.Key), RowCheckChanged, CManualInspectionDrawing.Level(point,_snapshot))).ToArray() |
| 458 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _filtered.Skip(_page * PageSize).Take(PageSize) .Select(point => new GridRow(point, _selected.Contains(point.Key), RowCheckChanged, CManualInspectionDrawing.Level(point,_snapshot))) |
| 459 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new GridRow(point, _selected.Contains(point.Key), RowCheckChanged, CManualInspectionDrawing.Level(point,_snapshot)) |
| 459 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Contains(point.Key) |
| 459 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Level(point,_snapshot) |
| 461 | assignment | 값을 대상에 대입합니다: PageText.Text = $"{_page + 1} / {pages} 페이지" |
| 462 | assignment | 값을 대상에 대입합니다: PreviousPageButton.IsEnabled = _page > 0 |
| 462 | assignment | 값을 대상에 대입합니다: NextPageButton.IsEnabled = _page + 1 < pages |
| 463 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_rowStatsSource, _filtered) |
| 463 | if | 조건에 따라 분기합니다: if (!ReferenceEquals(_rowStatsSource, _filtered)) |
| 465 | assignment | 값을 대상에 대입합니다: _rowStatsSource = _filtered |
| 466 | local-declaration | 지역 변수를 선언합니다: var measured = 0; |
| 466 | local-declaration | 지역 변수를 선언합니다: var ok = 0; |
| 466 | local-declaration | 지역 변수를 선언합니다: var ng = 0; |
| 466 | local-declaration | 지역 변수를 선언합니다: var errors = 0; |
| 466 | local-declaration | 지역 변수를 선언합니다: var missing = 0; |
| 466 | variable-initializer | 변수의 초기값을 지정합니다: measured = 0 |
| 466 | variable-initializer | 변수의 초기값을 지정합니다: ok = 0 |
| 466 | variable-initializer | 변수의 초기값을 지정합니다: ng = 0 |
| 466 | variable-initializer | 변수의 초기값을 지정합니다: errors = 0 |
| 466 | variable-initializer | 변수의 초기값을 지정합니다: missing = 0 |
| 467 | foreach | 컬렉션 요소를 순회합니다: foreach (var point in _filtered) |
| 469 | local-declaration | 지역 변수를 선언합니다: var history = point.HasMeasurementHistory; |
| 469 | variable-initializer | 변수의 초기값을 지정합니다: history = point.HasMeasurementHistory |
| 470 | if | 조건에 따라 분기합니다: if (history) |
| 470 | if | 조건에 따라 분기합니다: if (point.WorkingJudge == "OK") |
| 471 | if | 조건에 따라 분기합니다: if (point.WorkingJudge == "NG") |
| 472 | if | 조건에 따라 분기합니다: if (point.WorkingJudge == "ERROR") |
| 473 | if | 조건에 따라 분기합니다: if (!point.IsMasked && !history) |
| 475 | assignment | 값을 대상에 대입합니다: ResultStatsText.Text = $"측정됨 {measured:N0} · OK {ok:N0} · NG {ng:N0} · 최근 오류 {errors:N0} · 값 없음 {missing:N0}" |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RefreshRows"]
 N0["L454 if"]
 M -->|포함| N0
 N1["L463 if"]
 M -->|포함| N1
 N2["L467 foreach"]
 N1 -->|포함| N2
 N3["L470 if"]
 N2 -->|포함| N3
 N4["L470 if"]
 N2 -->|포함| N4
 N5["L471 if"]
 N2 -->|포함| N5
 N6["L472 if"]
 N2 -->|포함| N6
 N7["L473 if"]
 N2 -->|포함| N7
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshReference` · L479–491

[Drilling.UI/Views/CManualInspectionView.xaml.cs:479–491](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L479-L491)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.RefreshReference() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:390–390](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L390-L390) | RefreshReference | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 481 | _points.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.TryGetValue(string, out Drilling.UI.Views.CManualInspectionUiPoint) |
| 482 | ReferenceValues | resolved | (double? X, double? Y) Drilling.UI.Views.CManualInspectionView.ReferenceValues(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionView.xaml.cs:493 |
| 485 | CManualInspectionUiPoint.Pair | resolved | string Drilling.UI.Views.CManualInspectionUiPoint.Pair(double?, double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:126 |
| 487 | ReferenceText.SetResourceReference | unresolved | None |
| 488 | _selected.Count | resolved | int System.Collections.Generic.IEnumerable<string>.Count<string>(System.Func<string, bool>) |
| 488 | _points.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.TryGetValue(string, out Drilling.UI.Views.CManualInspectionUiPoint) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 481 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _points.TryGetValue(_representativeKey, out var point) |
| 481 | conditional-expression | 조건에 따라 결과식을 선택합니다: _representativeKey is not null && _points.TryGetValue(_representativeKey, out var point) ? point : null |
| 481 | local-declaration | 지역 변수를 선언합니다: var reference = _representativeKey is not null && _points.TryGetValue(_representativeKey, out var point) ? point : null; |
| 481 | variable-initializer | 변수의 초기값을 지정합니다: reference = _representativeKey is not null && _points.TryGetValue(_representativeKey, out var point) ? point : null |
| 482 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceValues(reference) |
| 482 | conditional-expression | 조건에 따라 결과식을 선택합니다: reference is null ? (X:(double?)null, Y:(double?)null) : ReferenceValues(reference) |
| 482 | local-declaration | 지역 변수를 선언합니다: var values = reference is null ? (X:(double?)null, Y:(double?)null) : ReferenceValues(reference); |
| 482 | variable-initializer | 변수의 초기값을 지정합니다: values = reference is null ? (X:(double?)null, Y:(double?)null) : ReferenceValues(reference) |
| 483 | assignment | 값을 대상에 대입합니다: ReferenceText.Text = reference is null ? "원하는 점을 선택한 뒤 ‘대표값으로 지정’하세요." : $"★ {reference.Key} · {reference.ReferenceValueJudge}\n" + (reference.CanCopyAsReference ? $"대표 편차 Δ {CManualInspectionUiPoint.Pair(values.X, values.Y)} µm"  |
| 483 | conditional-expression | 조건에 따라 결과식을 선택합니다: reference is null ? "원하는 점을 선택한 뒤 ‘대표값으로 지정’하세요." : $"★ {reference.Key} · {reference.ReferenceValueJudge}\n" + (reference.CanCopyAsReference ? $"대표 편차 Δ {CManualInspectionUiPoint.Pair(values.X, values.Y)} µm" : reference.CanCopyRe |
| 484 | conditional-expression | 조건에 따라 결과식을 선택합니다: reference.CanCopyAsReference ? $"대표 편차 Δ {CManualInspectionUiPoint.Pair(values.X, values.Y)} µm" : reference.CanCopyReferenceState ? "빈 측정 상태 · CSV 저장 전 작업 상태만 복사" : "복사할 측정 편차 없음" |
| 485 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionUiPoint.Pair(values.X, values.Y) |
| 486 | conditional-expression | 조건에 따라 결과식을 선택합니다: reference.CanCopyReferenceState ? "빈 측정 상태 · CSV 저장 전 작업 상태만 복사" : "복사할 측정 편차 없음" |
| 487 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceText.SetResourceReference(TextBlock.ForegroundProperty, reference?.WorkingJudge == "NG" ? "ButtonDangerBrush" : "AccentTextBrush") |
| 487 | conditional-expression | 조건에 따라 결과식을 선택합니다: reference?.WorkingJudge == "NG" ? "ButtonDangerBrush" : "AccentTextBrush" |
| 488 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Count(key => key != _representativeKey && _points.TryGetValue(key, out var target) && !target.IsMasked) |
| 488 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _points.TryGetValue(key, out var target) |
| 488 | local-declaration | 지역 변수를 선언합니다: var count = _selected.Count(key => key != _representativeKey && _points.TryGetValue(key, out var target) && !target.IsMasked); |
| 488 | variable-initializer | 변수의 초기값을 지정합니다: count = _selected.Count(key => key != _representativeKey && _points.TryGetValue(key, out var target) && !target.IsMasked) |
| 489 | assignment | 값을 대상에 대입합니다: CopyReferenceButton.Content = $"대표 편차 복사 · {count}점" |
| 490 | assignment | 값을 대상에 대입합니다: CopyReferenceButton.ToolTip = "선택점에 대표 편차와 상태를 복사합니다. 아직 CSV에는 저장하지 않습니다. 일괄 보정에서 각 대상의 기존 Review Offset에 복사한 편차를 반영합니다." |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReferenceValues` · L493–501

[Drilling.UI/Views/CManualInspectionView.xaml.cs:493–501](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L493-L501)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (double? X, double? Y) Drilling.UI.Views.CManualInspectionView.ReferenceValues(Drilling.UI.Views.CManualInspectionUiPoint) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | (double? X, double? Y) |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.UI.Views.CManualInspectionUiPoint | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:482–482](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L482-L482) | ReferenceValues | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1011–1011](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1011-L1011) | ReferenceValues | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 497 | if | 조건에 따라 분기합니다: if (!point.CanCopyAsReference) |
| 497 | return | 호출자에게 값 또는 제어를 반환합니다: return (null, null); |
| 498 | if | 조건에 따라 분기합니다: if (point.ReferenceFinalXUm.HasValue &#124;&#124; point.ReferenceFinalYUm.HasValue) |
| 499 | return | 호출자에게 값 또는 제어를 반환합니다: return (point.ReferenceFinalXUm, point.ReferenceFinalYUm); |
| 500 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.HasMeasurementHistory ? (point.MeasurementXUm, point.MeasurementYUm) : (null, null) |
| 500 | return | 호출자에게 값 또는 제어를 반환합니다: return point.HasMeasurementHistory ? (point.MeasurementXUm, point.MeasurementYUm) : (null, null); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReferenceValues"]
 N0["L497 if"]
 M -->|포함| N0
 N1["L498 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshCorrection` · L503–524

[Drilling.UI/Views/CManualInspectionView.xaml.cs:503–524](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L503-L524)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.RefreshCorrection() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:390–390](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L390-L390) | RefreshCorrection | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 508 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 512 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 512 | _renderedRevisions.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiRevision>.SequenceEqual<Drilling.UI.Views.CManualInspectionUiRevision>(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiRevision>) |
| 513 | _snapshot.Revisions.Take(8).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiRevision[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiRevision>.ToArray<Drilling.UI.Views.CManualInspectionUiRevision>() |
| 513 | _snapshot.Revisions.Take | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiRevision> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiRevision>.Take<Drilling.UI.Views.CManualInspectionUiRevision>(int) |
| 515 | FormattableString.Invariant | resolved | string System.FormattableString.Invariant(System.FormattableString) |
| 518 | _snapshot.DeltaLimitUm.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 519 | _snapshot.TotalLimitUm.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 520 | _snapshot.ScannerFieldMm.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 505 | local-declaration | 지역 변수를 선언합니다: var pendingCell=_snapshot.PendingOffsetCellNo; |
| 505 | variable-initializer | 변수의 초기값을 지정합니다: pendingCell=_snapshot.PendingOffsetCellNo |
| 506 | assignment | 값을 대상에 대입합니다: SaveStatusText.Text=_snapshot.IsOffsetEditPending ? $"Cell {pendingCell} · {(_snapshot.OffsetInitPending ? "초기화" : "가져온 편차")} 작업 · 아직 CSV 미저장" : !string.IsNullOrWhiteSpace(_snapshot.LastSaveVerificationText) ? _snapshot.LastSaveVe |
| 506 | conditional-expression | 조건에 따라 결과식을 선택합니다: _snapshot.IsOffsetEditPending ? $"Cell {pendingCell} · {(_snapshot.OffsetInitPending ? "초기화" : "가져온 편차")} 작업 · 아직 CSV 미저장" : !string.IsNullOrWhiteSpace(_snapshot.LastSaveVerificationText) ? _snapshot.LastSaveVerificationText : _ce |
| 507 | conditional-expression | 조건에 따라 결과식을 선택합니다: _snapshot.OffsetInitPending ? "초기화" : "가져온 편차" |
| 508 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(_snapshot.LastSaveVerificationText) |
| 508 | conditional-expression | 조건에 따라 결과식을 선택합니다: !string.IsNullOrWhiteSpace(_snapshot.LastSaveVerificationText) ? _snapshot.LastSaveVerificationText : _cell>0?"측정·복사 후 현재 Cell 일괄 보정에서 CSV에 저장합니다.":"측정·복사 후 선택 Cell들 일괄 보정에서 CSV에 저장합니다." |
| 509 | conditional-expression | 조건에 따라 결과식을 선택합니다: _cell>0?"측정·복사 후 현재 Cell 일괄 보정에서 CSV에 저장합니다.":"측정·복사 후 선택 Cell들 일괄 보정에서 CSV에 저장합니다." |
| 510 | assignment | 값을 대상에 대입합니다: SaveStatusText.ToolTip=_snapshot.OffsetSummaryText+"\n"+_snapshot.FinalOffsetStatusText |
| 511 | assignment | 값을 대상에 대입합니다: CorrectionSection.Header=_snapshot.IsOffsetEditPending ? $"Cell {pendingCell} 작업 저장" : _cell>0?"현재 Cell CSV 저장":"선택 Cell들 CSV 저장" |
| 511 | conditional-expression | 조건에 따라 결과식을 선택합니다: _snapshot.IsOffsetEditPending ? $"Cell {pendingCell} 작업 저장" : _cell>0?"현재 Cell CSV 저장":"선택 Cell들 CSV 저장" |
| 511 | conditional-expression | 조건에 따라 결과식을 선택합니다: _cell>0?"현재 Cell CSV 저장":"선택 Cell들 CSV 저장" |
| 512 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_renderedRevisions,_snapshot.Revisions) |
| 512 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _renderedRevisions.SequenceEqual(_snapshot.Revisions) |
| 512 | if | 조건에 따라 분기합니다: if (!ReferenceEquals(_renderedRevisions,_snapshot.Revisions) && (_renderedRevisions is null &#124;&#124; !_renderedRevisions.SequenceEqual(_snapshot.Revisions))) |
| 513 | assignment | 값을 대상에 대입합니다: RevisionItems.ItemsSource=_snapshot.Revisions.Take(8).ToArray() |
| 513 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Revisions.Take(8).ToArray() |
| 513 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Revisions.Take(8) |
| 514 | assignment | 값을 대상에 대입합니다: _renderedRevisions=_snapshot.Revisions |
| 515 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormattableString.Invariant($"{_snapshot.DeltaLimitUm:R}&#124;{_snapshot.TotalLimitUm:R}&#124;{_snapshot.ScannerFieldMm:R}") |
| 515 | local-declaration | 지역 변수를 선언합니다: var signature=FormattableString.Invariant($"{_snapshot.DeltaLimitUm:R}&#124;{_snapshot.TotalLimitUm:R}&#124;{_snapshot.ScannerFieldMm:R}"); |
| 515 | variable-initializer | 변수의 초기값을 지정합니다: signature=FormattableString.Invariant($"{_snapshot.DeltaLimitUm:R}&#124;{_snapshot.TotalLimitUm:R}&#124;{_snapshot.ScannerFieldMm:R}") |
| 516 | if | 조건에 따라 분기합니다: if (_lastLimitsVersion!=_snapshot.Version && _lastLimitsSignature!=signature) |
| 518 | assignment | 값을 대상에 대입합니다: DeltaLimitInput.Text=_snapshot.DeltaLimitUm.ToString("G",CultureInfo.InvariantCulture) |
| 518 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.DeltaLimitUm.ToString("G",CultureInfo.InvariantCulture) |
| 519 | assignment | 값을 대상에 대입합니다: TotalLimitInput.Text=_snapshot.TotalLimitUm.ToString("G",CultureInfo.InvariantCulture) |
| 519 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.TotalLimitUm.ToString("G",CultureInfo.InvariantCulture) |
| 520 | assignment | 값을 대상에 대입합니다: FieldLimitInput.Text=_snapshot.ScannerFieldMm.ToString("G",CultureInfo.InvariantCulture) |
| 520 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.ScannerFieldMm.ToString("G",CultureInfo.InvariantCulture) |
| 521 | assignment | 값을 대상에 대입합니다: _lastLimitsSignature=signature |
| 523 | assignment | 값을 대상에 대입합니다: _lastLimitsVersion=_snapshot.Version |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RefreshCorrection"]
 N0["L512 if"]
 M -->|포함| N0
 N1["L516 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshDetails` · L526–559

[Drilling.UI/Views/CManualInspectionView.xaml.cs:526–559](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L526-L559)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.RefreshDetails() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:390–390](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L390-L390) | RefreshDetails | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 532 | PointJudgesText.SetResourceReference | unresolved | None |
| 533 | CManualInspectionDrawing.Level | resolved | int Drilling.UI.Views.CManualInspectionDrawing.Level(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiSnapshot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1881 |
| 538 | _snapshot.FinalInitializedPointKeys.Contains | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlySet<string>.Contains(string) |
| 539 | _snapshot.FinalAppliedPointKeys.Contains | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlySet<string>.Contains(string) |
| 539 | _snapshot.FinalOffsetPoints.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Views.CManualInspectionUiOffset>.TryGetValue(string, out Drilling.UI.Views.CManualInspectionUiOffset) |
| 540 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 540 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 541 | CManualInspectionUiPoint.Pair | resolved | string Drilling.UI.Views.CManualInspectionUiPoint.Pair(double?, double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:126 |
| 544 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 546 | _selected.Select(key=>_points.GetValueOrDefault(key)).OfType<CManualInspectionUiPoint>().ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 546 | _selected.Select(key=>_points.GetValueOrDefault(key)).OfType<CManualInspectionUiPoint> | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.IEnumerable.OfType<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 546 | _selected.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint?> System.Collections.Generic.IEnumerable<string>.Select<string, Drilling.UI.Views.CManualInspectionUiPoint?>(System.Func<string, Drilling.UI.Views.CManualInspectionUiPoint?>) |
| 546 | _points.GetValueOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiPoint? System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.GetValueOrDefault<string, Drilling.UI.Views.CManualInspectionUiPoint>(string) |
| 547 | selected.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Count<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 547 | _filteredKeys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 549 | selected.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Count<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 550 | selected.Select(point=>CManualInspectionDrawing.Level(point,_snapshot)).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 550 | selected.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 550 | CManualInspectionDrawing.Level | resolved | int Drilling.UI.Views.CManualInspectionDrawing.Level(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiSnapshot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1881 |
| 551 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 551 | Enumerable.Range(0,4).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<int>.Select<int, string>(System.Func<int, string>) |
| 551 | Enumerable.Range | resolved | System.Collections.Generic.IEnumerable<int> System.Linq.Enumerable.Range(int, int) |
| 551 | levels.Count | resolved | int System.Collections.Generic.IEnumerable<int>.Count<int>(System.Func<int, bool>) |
| 554 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 555 | _points.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.TryGetValue(string, out Drilling.UI.Views.CManualInspectionUiPoint) |
| 556 | LastMeasurementText.SetResourceReference | unresolved | None |
| 557 | RefreshProgress | resolved | void Drilling.UI.Views.CManualInspectionView.RefreshProgress() · Drilling.UI/Views/CManualInspectionView.xaml.cs:561 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 528 | local-declaration | 지역 변수를 선언합니다: var p=FocusPoint; |
| 528 | variable-initializer | 변수의 초기값을 지정합니다: p=FocusPoint |
| 529 | assignment | 값을 대상에 대입합니다: PointTitleText.Text=p is null?"선택 없음":$"Cell {p.CellNo} · Head {p.HeadNo}" |
| 529 | conditional-expression | 조건에 따라 결과식을 선택합니다: p is null?"선택 없음":$"Cell {p.CellNo} · Head {p.HeadNo}" |
| 530 | assignment | 값을 대상에 대입합니다: PointIdentityText.Text=p is null?"":$"Shot {p.ShotNo} · Beam {p.BeamNo}" |
| 530 | conditional-expression | 조건에 따라 결과식을 선택합니다: p is null?"":$"Shot {p.ShotNo} · Beam {p.BeamNo}" |
| 531 | assignment | 값을 대상에 대입합니다: PointJudgesText.Text=p?.MeasurementStatusText ?? "측정 위치를 선택하세요." |
| 532 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PointJudgesText.SetResourceReference(TextBlock.ForegroundProperty,p?.WorkingJudge=="NG"?"ButtonDangerBrush":p?.WorkingJudge=="ERROR"?"ButtonWarningBrush":"TextPrimaryBrush") |
| 532 | conditional-expression | 조건에 따라 결과식을 선택합니다: p?.WorkingJudge=="NG"?"ButtonDangerBrush":p?.WorkingJudge=="ERROR"?"ButtonWarningBrush":"TextPrimaryBrush" |
| 532 | conditional-expression | 조건에 따라 결과식을 선택합니다: p?.WorkingJudge=="ERROR"?"ButtonWarningBrush":"TextPrimaryBrush" |
| 533 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Level(p,_snapshot) |
| 533 | conditional-expression | 조건에 따라 결과식을 선택합니다: p is null?-1:CManualInspectionDrawing.Level(p,_snapshot) |
| 533 | local-declaration | 지역 변수를 선언합니다: var level=p is null?-1:CManualInspectionDrawing.Level(p,_snapshot); |
| 533 | variable-initializer | 변수의 초기값을 지정합니다: level=p is null?-1:CManualInspectionDrawing.Level(p,_snapshot) |
| 534 | assignment | 값을 대상에 대입합니다: PointErrorText.Text=p is null?"":p.HasMeasurementHistory ? $"측정 편차 ΔX/Y {p.MeasurementErrorText} µm"+(level>=0?$" · L{level+1}":"") : "측정 ΔX/Y · 유효 측정 편차 없음" |
| 534 | conditional-expression | 조건에 따라 결과식을 선택합니다: p is null?"":p.HasMeasurementHistory ? $"측정 편차 ΔX/Y {p.MeasurementErrorText} µm"+(level>=0?$" · L{level+1}":"") : "측정 ΔX/Y · 유효 측정 편차 없음" |
| 534 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.HasMeasurementHistory ? $"측정 편차 ΔX/Y {p.MeasurementErrorText} µm"+(level>=0?$" · L{level+1}":"") : "측정 ΔX/Y · 유효 측정 편차 없음" |
| 535 | conditional-expression | 조건에 따라 결과식을 선택합니다: level>=0?$" · L{level+1}":"" |
| 536 | assignment | 값을 대상에 대입합니다: PointErrorText.ToolTip=p is null?"":p.MeasurementBasisText+(p.IsOperatorResult?"\n"+p.OperatorReason:"") |
| 536 | conditional-expression | 조건에 따라 결과식을 선택합니다: p is null?"":p.MeasurementBasisText+(p.IsOperatorResult?"\n"+p.OperatorReason:"") |
| 536 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.IsOperatorResult?"\n"+p.OperatorReason:"" |
| 537 | assignment | 값을 대상에 대입합니다: PointFinalOffsetText.Text=p is null?"":!_snapshot.HasFinalOffsetSnapshot?"최종 저장 F X/Y · 확인 불가" :_snapshot.FinalInitializedPointKeys.Contains(p.Key)?"최종 저장 F X/Y · 값 없음 (초기화)" :_snapshot.FinalAppliedPointKeys.Contains(p.Key)&&_snap |
| 537 | conditional-expression | 조건에 따라 결과식을 선택합니다: p is null?"":!_snapshot.HasFinalOffsetSnapshot?"최종 저장 F X/Y · 확인 불가" :_snapshot.FinalInitializedPointKeys.Contains(p.Key)?"최종 저장 F X/Y · 값 없음 (초기화)" :_snapshot.FinalAppliedPointKeys.Contains(p.Key)&&_snapshot.FinalOffsetPoints.Try |
| 537 | conditional-expression | 조건에 따라 결과식을 선택합니다: !_snapshot.HasFinalOffsetSnapshot?"최종 저장 F X/Y · 확인 불가" :_snapshot.FinalInitializedPointKeys.Contains(p.Key)?"최종 저장 F X/Y · 값 없음 (초기화)" :_snapshot.FinalAppliedPointKeys.Contains(p.Key)&&_snapshot.FinalOffsetPoints.TryGetValue(p.Ke |
| 538 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.FinalInitializedPointKeys.Contains(p.Key) |
| 538 | conditional-expression | 조건에 따라 결과식을 선택합니다: _snapshot.FinalInitializedPointKeys.Contains(p.Key)?"최종 저장 F X/Y · 값 없음 (초기화)" :_snapshot.FinalAppliedPointKeys.Contains(p.Key)&&_snapshot.FinalOffsetPoints.TryGetValue(p.Key,out var saved) &&double.IsFinite(saved.XUm)&&double.IsF |
| 539 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.FinalAppliedPointKeys.Contains(p.Key) |
| 539 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.FinalOffsetPoints.TryGetValue(p.Key,out var saved) |
| 539 | conditional-expression | 조건에 따라 결과식을 선택합니다: _snapshot.FinalAppliedPointKeys.Contains(p.Key)&&_snapshot.FinalOffsetPoints.TryGetValue(p.Key,out var saved) &&double.IsFinite(saved.XUm)&&double.IsFinite(saved.YUm) ?$"최종 저장 F X/Y {CManualInspectionUiPoint.Pair(saved.XUm,saved.Y |
| 540 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(saved.XUm) |
| 540 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(saved.YUm) |
| 541 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionUiPoint.Pair(saved.XUm,saved.YUm) |
| 543 | assignment | 값을 대상에 대입합니다: PointFinalOffsetText.ToolTip=PointFinalOffsetText.Text+"\n마지막 저장 파일의 Review Offset입니다. 측정 편차·미저장 작업값과 구분합니다.\n"+_snapshot.FinalOffsetFilePath+"\n"+_snapshot.FinalOffsetStatusText |
| 544 | assignment | 값을 대상에 대입합니다: PointDetailsText.Text=p is null?"":$"설계 X / Y {p.DesignXmm:0.###} / {p.DesignYmm:0.###} mm\n측정 출처: {(string.IsNullOrWhiteSpace(p.DisplayedMeasurementOrigin)?p.MeasurementBasisText:p.DisplayedMeasurementOrigin)}\n{p.MeasurementSour |
| 544 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(p.DisplayedMeasurementOrigin) |
| 544 | conditional-expression | 조건에 따라 결과식을 선택합니다: p is null?"":$"설계 X / Y {p.DesignXmm:0.###} / {p.DesignYmm:0.###} mm\n측정 출처: {(string.IsNullOrWhiteSpace(p.DisplayedMeasurementOrigin)?p.MeasurementBasisText:p.DisplayedMeasurementOrigin)}\n{p.MeasurementSourcePath}\n{p.Key}" |
| 544 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(p.DisplayedMeasurementOrigin)?p.MeasurementBasisText:p.DisplayedMeasurementOrigin |
| 545 | assignment | 값을 대상에 대입합니다: PointDetailsText.ToolTip=p?.Details |
| 546 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Select(key=>_points.GetValueOrDefault(key)).OfType<CManualInspectionUiPoint>().ToArray() |
| 546 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Select(key=>_points.GetValueOrDefault(key)).OfType<CManualInspectionUiPoint>() |
| 546 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Select(key=>_points.GetValueOrDefault(key)) |
| 546 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _points.GetValueOrDefault(key) |
| 546 | local-declaration | 지역 변수를 선언합니다: var selected=_selected.Select(key=>_points.GetValueOrDefault(key)).OfType<CManualInspectionUiPoint>().ToArray(); |
| 546 | variable-initializer | 변수의 초기값을 지정합니다: selected=_selected.Select(key=>_points.GetValueOrDefault(key)).OfType<CManualInspectionUiPoint>().ToArray() |
| 547 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.Count(point=>!_filteredKeys.Contains(point.Key)) |
| 547 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _filteredKeys.Contains(point.Key) |
| 547 | local-declaration | 지역 변수를 선언합니다: var hidden=selected.Count(point=>!_filteredKeys.Contains(point.Key)); |
| 547 | variable-initializer | 변수의 초기값을 지정합니다: hidden=selected.Count(point=>!_filteredKeys.Contains(point.Key)) |
| 548 | assignment | 값을 대상에 대입합니다: PointScopeText.Text=p is null?"포커스 위치 없음":$"선택 {selected.Length:N0}점"+(hidden>0?$" · 숨김 {hidden:N0}점":"") |
| 548 | conditional-expression | 조건에 따라 결과식을 선택합니다: p is null?"포커스 위치 없음":$"선택 {selected.Length:N0}점"+(hidden>0?$" · 숨김 {hidden:N0}점":"") |
| 548 | conditional-expression | 조건에 따라 결과식을 선택합니다: hidden>0?$" · 숨김 {hidden:N0}점":"" |
| 549 | assignment | 값을 대상에 대입합니다: SelectionSummaryText.Text=$"선택 {selected.Length:N0}점 · 숨김 {hidden:N0}점\n유효 편차 {selected.Count(point=>point.HasMeasurementHistory):N0}점" |
| 549 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.Count(point=>point.HasMeasurementHistory) |
| 550 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.Select(point=>CManualInspectionDrawing.Level(point,_snapshot)).ToArray() |
| 550 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.Select(point=>CManualInspectionDrawing.Level(point,_snapshot)) |
| 550 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Level(point,_snapshot) |
| 550 | local-declaration | 지역 변수를 선언합니다: var levels=selected.Select(point=>CManualInspectionDrawing.Level(point,_snapshot)).ToArray(); |
| 550 | variable-initializer | 변수의 초기값을 지정합니다: levels=selected.Select(point=>CManualInspectionDrawing.Level(point,_snapshot)).ToArray() |
| 551 | assignment | 값을 대상에 대입합니다: SelectionLevelsText.Text="선택 측정 편차 Level\n"+string.Join(" · ",Enumerable.Range(0,4).Select(i=>$"L{i+1} {levels.Count(value=>value==i):N0}")) |
| 551 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(" · ",Enumerable.Range(0,4).Select(i=>$"L{i+1} {levels.Count(value=>value==i):N0}")) |
| 551 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0,4).Select(i=>$"L{i+1} {levels.Count(value=>value==i):N0}") |
| 551 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0,4) |
| 551 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: levels.Count(value=>value==i) |
| 552 | assignment | 값을 대상에 대입합니다: SelectionLevelsText.ToolTip="현재 측정·복사 편차입니다. 저장된 Review Offset만 있는 점은 측정값으로 표시하지 않습니다." |
| 553 | assignment | 값을 대상에 대입합니다: LastMeasurementText.Text=_snapshot.LastMeasurementText |
| 554 | assignment | 값을 대상에 대입합니다: LastMeasurementText.Visibility=string.IsNullOrWhiteSpace(_snapshot.LastMeasurementText)?Visibility.Collapsed:Visibility.Visible |
| 554 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(_snapshot.LastMeasurementText) |
| 554 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(_snapshot.LastMeasurementText)?Visibility.Collapsed:Visibility.Visible |
| 555 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _points.TryGetValue(latestKey,out var latestPoint) |
| 555 | conditional-expression | 조건에 따라 결과식을 선택합니다: _snapshot.LastMeasuredPointKey is {} latestKey && _points.TryGetValue(latestKey,out var latestPoint)?latestPoint:null |
| 555 | local-declaration | 지역 변수를 선언합니다: var latest=_snapshot.LastMeasuredPointKey is {} latestKey && _points.TryGetValue(latestKey,out var latestPoint)?latestPoint:null; |
| 555 | variable-initializer | 변수의 초기값을 지정합니다: latest=_snapshot.LastMeasuredPointKey is {} latestKey && _points.TryGetValue(latestKey,out var latestPoint)?latestPoint:null |
| 556 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LastMeasurementText.SetResourceReference(TextBlock.ForegroundProperty,latest?.WorkingJudge=="NG"?"ButtonDangerBrush":latest?.WorkingJudge=="ERROR"?"ButtonWarningBrush":"AccentTextBrush") |
| 556 | conditional-expression | 조건에 따라 결과식을 선택합니다: latest?.WorkingJudge=="NG"?"ButtonDangerBrush":latest?.WorkingJudge=="ERROR"?"ButtonWarningBrush":"AccentTextBrush" |
| 556 | conditional-expression | 조건에 따라 결과식을 선택합니다: latest?.WorkingJudge=="ERROR"?"ButtonWarningBrush":"AccentTextBrush" |
| 557 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshProgress() |
| 558 | assignment | 값을 대상에 대입합니다: RetryButton.Visibility=_snapshot.HasIncomplete?Visibility.Visible:Visibility.Collapsed |
| 558 | conditional-expression | 조건에 따라 결과식을 선택합니다: _snapshot.HasIncomplete?Visibility.Visible:Visibility.Collapsed |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshProgress` · L561–579

[Drilling.UI/Views/CManualInspectionView.xaml.cs:561–579](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L561-L579)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.RefreshProgress() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:557–557](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L557-L557) | RefreshProgress | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 565 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 578 | Math.Clamp | resolved | double System.Math.Clamp(double, double, double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 563 | local-declaration | 지역 변수를 선언합니다: var busy=Busy; |
| 563 | variable-initializer | 변수의 초기값을 지정합니다: busy=Busy |
| 564 | local-declaration | 지역 변수를 선언합니다: var stage=_snapshot.ProgressStage; |
| 564 | variable-initializer | 변수의 초기값을 지정합니다: stage=_snapshot.ProgressStage |
| 565 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(_snapshot.ProgressText) |
| 565 | conditional-expression | 조건에 따라 결과식을 선택합니다: !string.IsNullOrWhiteSpace(_snapshot.ProgressText)?_snapshot.ProgressText:stage switch { "PREPARING"=>"준비 중", "MOVING"=>"이동 중", "MEASURING"=>"측정 응답 대기", "SAVING"=>"저장 중", "REFRESHING"=>"결과 확인 중", "STOPPING"=>"중지 정리 중", _=>"처리 중" } |
| 565 | local-declaration | 지역 변수를 선언합니다: var phase=!string.IsNullOrWhiteSpace(_snapshot.ProgressText)?_snapshot.ProgressText:stage switch { "PREPARING"=>"준비 중", "MOVING"=>"이동 중", "MEASURING"=>"측정 응답 대기", "SAVING"=>"저장 중", "REFRESHING"=>"결과 확인 중", "STOPPING"=>"중지 정리 중", _ |
| 565 | switch-expression | 값별 결과식을 선택합니다: stage switch { "PREPARING"=>"준비 중", "MOVING"=>"이동 중", "MEASURING"=>"측정 응답 대기", "SAVING"=>"저장 중", "REFRESHING"=>"결과 확인 중", "STOPPING"=>"중지 정리 중", _=>"처리 중" } |
| 565 | variable-initializer | 변수의 초기값을 지정합니다: phase=!string.IsNullOrWhiteSpace(_snapshot.ProgressText)?_snapshot.ProgressText:stage switch { "PREPARING"=>"준비 중", "MOVING"=>"이동 중", "MEASURING"=>"측정 응답 대기", "SAVING"=>"저장 중", "REFRESHING"=>"결과 확인 중", "STOPPING"=>"중지 정리 중", _=>"처 |
| 570 | local-declaration | 지역 변수를 선언합니다: var counts=_snapshot.TotalCount>0 && (stage is "MOVING" or "MEASURING" or "IDLE"); |
| 570 | variable-initializer | 변수의 초기값을 지정합니다: counts=_snapshot.TotalCount>0 && (stage is "MOVING" or "MEASURING" or "IDLE") |
| 571 | conditional-expression | 조건에 따라 결과식을 선택합니다: counts?$" · {_snapshot.CompletedCount:N0}/{_snapshot.TotalCount:N0}점":"" |
| 571 | assignment | 값을 대상에 대입합니다: JobProgressText.Text=busy?phase+(counts?$" · {_snapshot.CompletedCount:N0}/{_snapshot.TotalCount:N0}점":"") :_snapshot.HasIncomplete?$"잔여 {_snapshot.RemainingCount:N0}점":"" |
| 571 | conditional-expression | 조건에 따라 결과식을 선택합니다: busy?phase+(counts?$" · {_snapshot.CompletedCount:N0}/{_snapshot.TotalCount:N0}점":"") :_snapshot.HasIncomplete?$"잔여 {_snapshot.RemainingCount:N0}점":"" |
| 572 | conditional-expression | 조건에 따라 결과식을 선택합니다: _snapshot.HasIncomplete?$"잔여 {_snapshot.RemainingCount:N0}점":"" |
| 573 | assignment | 값을 대상에 대입합니다: JobProgressPanel.Visibility=busy?Visibility.Visible:Visibility.Collapsed |
| 573 | conditional-expression | 조건에 따라 결과식을 선택합니다: busy?Visibility.Visible:Visibility.Collapsed |
| 574 | assignment | 값을 대상에 대입합니다: StatusText.Visibility=busy?Visibility.Collapsed:Visibility.Visible |
| 574 | conditional-expression | 조건에 따라 결과식을 선택합니다: busy?Visibility.Collapsed:Visibility.Visible |
| 575 | assignment | 값을 대상에 대입합니다: JobProgressPanel.ToolTip=_snapshot.StatusText |
| 576 | assignment | 값을 대상에 대입합니다: JobProgressBar.IsIndeterminate=busy && (_snapshot.IsProgressIndeterminate &#124;&#124; stage=="IDLE" &#124;&#124; _snapshot.TotalCount<=0) |
| 577 | assignment | 값을 대상에 대입합니다: JobProgressBar.Visibility=busy?Visibility.Visible:Visibility.Collapsed |
| 577 | conditional-expression | 조건에 따라 결과식을 선택합니다: busy?Visibility.Visible:Visibility.Collapsed |
| 578 | assignment | 값을 대상에 대입합니다: JobProgressBar.Value=_snapshot.TotalCount>0?Math.Clamp(100d*_snapshot.CompletedCount/_snapshot.TotalCount,0,100):0 |
| 578 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(100d*_snapshot.CompletedCount/_snapshot.TotalCount,0,100) |
| 578 | conditional-expression | 조건에 따라 결과식을 선택합니다: _snapshot.TotalCount>0?Math.Clamp(100d*_snapshot.CompletedCount/_snapshot.TotalCount,0,100):0 |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RefreshProgress"]
 N0["L565 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshButtons` · L581–615

[Drilling.UI/Views/CManualInspectionView.xaml.cs:581–615](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L581-L615)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.RefreshButtons() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:390–390](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L390-L390) | RefreshButtons | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1024–1024](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1024-L1024) | RefreshButtons | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1027–1027](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1027-L1027) | RefreshButtons | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1037–1037](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1037-L1037) | RefreshButtons | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1174–1174](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1174-L1174) | RefreshButtons | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1183–1183](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1183-L1183) | RefreshButtons | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 585 | BulkCells | resolved | int[] Drilling.UI.Views.CManualInspectionView.BulkCells() · Drilling.UI/Views/CManualInspectionView.xaml.cs:886 |
| 586 | PendingMatches | resolved | bool Drilling.UI.Views.CManualInspectionView.PendingMatches(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IReadOnlyList<int>) · Drilling.UI/Views/CManualInspectionView.xaml.cs:889 |
| 588 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 588 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 595 | BulkScopeText | resolved | string Drilling.UI.Views.CManualInspectionView.BulkScopeText(System.Collections.Generic.IReadOnlyList<int>) · Drilling.UI/Views/CManualInspectionView.xaml.cs:893 |
| 596 | BulkSummary | resolved | string Drilling.UI.Views.CManualInspectionView.BulkSummary(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IReadOnlyList<int>) · Drilling.UI/Views/CManualInspectionView.xaml.cs:894 |
| 606 | _points.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.TryGetValue(string, out Drilling.UI.Views.CManualInspectionUiPoint) |
| 608 | _selected.Any | resolved | bool System.Collections.Generic.IEnumerable<string>.Any<string>(System.Func<string, bool>) |
| 608 | _points.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.TryGetValue(string, out Drilling.UI.Views.CManualInspectionUiPoint) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 583 | local-declaration | 지역 변수를 선언합니다: var idle=!Busy; |
| 583 | local-declaration | 지역 변수를 선언합니다: var writable=idle && _snapshot.Points.Count>0; |
| 583 | variable-initializer | 변수의 초기값을 지정합니다: idle=!Busy |
| 583 | variable-initializer | 변수의 초기값을 지정합니다: writable=idle && _snapshot.Points.Count>0 |
| 584 | local-declaration | 지역 변수를 선언합니다: var operate=writable && !_snapshot.IsOffsetEditPending; |
| 584 | variable-initializer | 변수의 초기값을 지정합니다: operate=writable && !_snapshot.IsOffsetEditPending |
| 585 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BulkCells() |
| 585 | local-declaration | 지역 변수를 선언합니다: var bulkCells=BulkCells(); |
| 585 | variable-initializer | 변수의 초기값을 지정합니다: bulkCells=BulkCells() |
| 586 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PendingMatches(_snapshot,bulkCells) |
| 586 | local-declaration | 지역 변수를 선언합니다: var pendingHere=PendingMatches(_snapshot,bulkCells); |
| 586 | variable-initializer | 변수의 초기값을 지정합니다: pendingHere=PendingMatches(_snapshot,bulkCells) |
| 587 | assignment | 값을 대상에 대입합니다: MeasureCurrentButton.IsEnabled=operate && FocusPoint is {IsMasked:false} && _selected.Count<=1 && double.IsFinite(_snapshot.StageXmm) && double.IsFinite(_snapshot.StageYmm) |
| 588 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(_snapshot.StageXmm) |
| 588 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(_snapshot.StageYmm) |
| 589 | assignment | 값을 대상에 대입합니다: LocateCurrentButton.IsEnabled=writable |
| 590 | assignment | 값을 대상에 대입합니다: LoadRecipeButton.IsEnabled=idle && !_snapshot.IsOffsetEditPending |
| 591 | assignment | 값을 대상에 대입합니다: LoadRecipeButton.ToolTip=_snapshot.IsOffsetEditPending?"현재 작업을 CSV에 저장하거나 취소한 뒤 새로고침하세요.":"현재 자료를 다시 읽습니다." |
| 591 | conditional-expression | 조건에 따라 결과식을 선택합니다: _snapshot.IsOffsetEditPending?"현재 작업을 CSV에 저장하거나 취소한 뒤 새로고침하세요.":"현재 자료를 다시 읽습니다." |
| 592 | assignment | 값을 대상에 대입합니다: FilesButton.IsEnabled=idle |
| 593 | assignment | 값을 대상에 대입합니다: BulkApplyButton.IsEnabled=writable && pendingHere && bulkCells.Length>0 |
| 594 | assignment | 값을 대상에 대입합니다: BulkApplyButton.Content=_cell>0?$"Cell {_cell} 일괄 보정 · CSV 저장":$"선택 {bulkCells.Length} Cell 일괄 보정 · CSV 저장" |
| 594 | conditional-expression | 조건에 따라 결과식을 선택합니다: _cell>0?$"Cell {_cell} 일괄 보정 · CSV 저장":$"선택 {bulkCells.Length} Cell 일괄 보정 · CSV 저장" |
| 595 | assignment | 값을 대상에 대입합니다: BulkApplyButton.ToolTip=bulkCells.Length==0?"전체 Cell 보기에서 보정할 Cell의 측정점을 드래그로 선택하세요.":!pendingHere?$"Cell {_snapshot.PendingOffsetCellNo} 작업을 먼저 저장하거나 취소하세요.":$"{BulkScopeText(bulkCells)} 전체의 유효한 측정·복사 편차를 기존 Review Offset에 반영합니다. |
| 595 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BulkScopeText(bulkCells) |
| 595 | conditional-expression | 조건에 따라 결과식을 선택합니다: bulkCells.Length==0?"전체 Cell 보기에서 보정할 Cell의 측정점을 드래그로 선택하세요.":!pendingHere?$"Cell {_snapshot.PendingOffsetCellNo} 작업을 먼저 저장하거나 취소하세요.":$"{BulkScopeText(bulkCells)} 전체의 유효한 측정·복사 편차를 기존 Review Offset에 반영합니다. 점 필터·선택은 Cell을 정하는 데만 사 |
| 595 | conditional-expression | 조건에 따라 결과식을 선택합니다: !pendingHere?$"Cell {_snapshot.PendingOffsetCellNo} 작업을 먼저 저장하거나 취소하세요.":$"{BulkScopeText(bulkCells)} 전체의 유효한 측정·복사 편차를 기존 Review Offset에 반영합니다. 점 필터·선택은 Cell을 정하는 데만 사용하며, 다른 Cell과 보호 Offset은 유지합니다." |
| 596 | assignment | 값을 대상에 대입합니다: BulkSummaryText.Text=BulkSummary(_snapshot,bulkCells) |
| 596 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BulkSummary(_snapshot,bulkCells) |
| 597 | assignment | 값을 대상에 대입합니다: OffsetInitButton.IsEnabled=writable && (_snapshot.IsOffsetEditPending &#124;&#124; _cell>0) |
| 598 | assignment | 값을 대상에 대입합니다: OffsetInitButton.Content=_snapshot.IsOffsetEditPending?$"Cell {_snapshot.PendingOffsetCellNo} 작업 취소":_cell>0?$"Cell {_cell} Offset Init":"현재 Cell Offset Init" |
| 598 | conditional-expression | 조건에 따라 결과식을 선택합니다: _snapshot.IsOffsetEditPending?$"Cell {_snapshot.PendingOffsetCellNo} 작업 취소":_cell>0?$"Cell {_cell} Offset Init":"현재 Cell Offset Init" |
| 598 | conditional-expression | 조건에 따라 결과식을 선택합니다: _cell>0?$"Cell {_cell} Offset Init":"현재 Cell Offset Init" |
| 599 | assignment | 값을 대상에 대입합니다: OffsetInitButton.Tag=_snapshot.IsOffsetEditPending?"CancelOffsetEdit":"InitializeOffsets" |
| 599 | conditional-expression | 조건에 따라 결과식을 선택합니다: _snapshot.IsOffsetEditPending?"CancelOffsetEdit":"InitializeOffsets" |
| 600 | assignment | 값을 대상에 대입합니다: OffsetInitButton.ToolTip=_snapshot.IsOffsetEditPending?"미저장 Offset 작업 전의 작업값으로 돌아갑니다. CSV는 바꾸지 않습니다.":"현재 Cell의 마지막 저장 Review Offset까지 값 없음으로 즉시 저장합니다. 다음 보정은 기존값 0부터 시작합니다. 다른 Cell과 보호 Offset은 유지합니다." |
| 600 | conditional-expression | 조건에 따라 결과식을 선택합니다: _snapshot.IsOffsetEditPending?"미저장 Offset 작업 전의 작업값으로 돌아갑니다. CSV는 바꾸지 않습니다.":"현재 Cell의 마지막 저장 Review Offset까지 값 없음으로 즉시 저장합니다. 다음 보정은 기존값 0부터 시작합니다. 다른 Cell과 보호 Offset은 유지합니다." |
| 601 | assignment | 값을 대상에 대입합니다: RollbackButton.IsEnabled=operate && _snapshot.CanUndoOffsets |
| 601 | assignment | 값을 대상에 대입합니다: RollbackButton.Content=$"되돌리기 ({_snapshot.UndoOffsetCount})" |
| 602 | assignment | 값을 대상에 대입합니다: RedoOffsetsButton.IsEnabled=operate && _snapshot.CanRedoOffsets |
| 602 | assignment | 값을 대상에 대입합니다: RedoOffsetsButton.Content=$"다시 적용 ({_snapshot.RedoOffsetCount})" |
| 603 | assignment | 값을 대상에 대입합니다: OffsetHistoryText.Text=_snapshot.OffsetHistoryText |
| 604 | assignment | 값을 대상에 대입합니다: SetReferenceButton.IsEnabled=idle && FocusPoint?.CanBeReference==true |
| 605 | assignment | 값을 대상에 대입합니다: ClearReferenceButton.IsEnabled=idle && _representativeKey is not null |
| 606 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _points.TryGetValue(_representativeKey,out var reference) |
| 606 | assignment | 값을 대상에 대입합니다: CopyReferenceButton.IsEnabled=operate && _representativeKey is not null && _points.TryGetValue(_representativeKey,out var reference) && (reference.CanCopyAsReference &#124;&#124; reference.CanCopyReferenceState) && _selected.Any(key=>key!=_ |
| 608 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Any(key=>key!=_representativeKey && _points.TryGetValue(key,out var point) && !point.IsMasked) |
| 608 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _points.TryGetValue(key,out var point) |
| 609 | assignment | 값을 대상에 대입합니다: UndoCopyButton.IsEnabled=operate && !_snapshot.HasIncomplete && _snapshot.CanUndoCopy |
| 610 | assignment | 값을 대상에 대입합니다: UndoCopyButton.Visibility=_snapshot.CanUndoCopy?Visibility.Visible:Visibility.Collapsed |
| 610 | conditional-expression | 조건에 따라 결과식을 선택합니다: _snapshot.CanUndoCopy?Visibility.Visible:Visibility.Collapsed |
| 611 | assignment | 값을 대상에 대입합니다: StopButton.IsEnabled=Busy |
| 612 | assignment | 값을 대상에 대입합니다: RetryButton.IsEnabled=operate && _snapshot.HasIncomplete && _snapshot.RemainingCount>0 |
| 613 | assignment | 값을 대상에 대입합니다: SaveLimitsButton.IsEnabled=LevelsButton.IsEnabled=idle |
| 613 | assignment | 값을 대상에 대입합니다: LevelsButton.IsEnabled=idle |
| 614 | assignment | 값을 대상에 대입합니다: MeasurementModeCombo.IsEnabled=operate |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `MapLegend` · L617–617

[Drilling.UI/Views/CManualInspectionView.xaml.cs:617–617](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L617-L617)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionView.MapLegend() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:384–384](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L384-L384) | MapLegend | False |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AddLegend` · L619–625

[Drilling.UI/Views/CManualInspectionView.xaml.cs:619–625](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L619-L625)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.AddLegend(WrapPanel, string, Brush) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| panel | WrapPanel | None | False /  |
| name | string | None | False /  |
| brush | Brush | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 621 | new StackPanel | unresolved | None |
| 621 | new Thickness | unresolved | None |
| 622 | chip.Children.Add | unresolved | None |
| 622 | new Border | unresolved | None |
| 622 | new CornerRadius | unresolved | None |
| 622 | new Thickness | unresolved | None |
| 623 | new TextBlock | unresolved | None |
| 624 | text.SetResourceReference | unresolved | None |
| 624 | chip.Children.Add | unresolved | None |
| 624 | panel.Children.Add | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 621 | assignment | 값을 대상에 대입합니다: Orientation = Orientation.Horizontal |
| 621 | assignment | 값을 대상에 대입합니다: Margin = new Thickness(0, 0, 13, 5) |
| 621 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StackPanel { Orientation = Orientation.Horizontal, Margin = new Thickness(0, 0, 13, 5) } |
| 621 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Thickness(0, 0, 13, 5) |
| 621 | local-declaration | 지역 변수를 선언합니다: var chip = new StackPanel { Orientation = Orientation.Horizontal, Margin = new Thickness(0, 0, 13, 5) }; |
| 621 | variable-initializer | 변수의 초기값을 지정합니다: chip = new StackPanel { Orientation = Orientation.Horizontal, Margin = new Thickness(0, 0, 13, 5) } |
| 622 | assignment | 값을 대상에 대입합니다: Background = brush |
| 622 | assignment | 값을 대상에 대입합니다: Width = 10 |
| 622 | assignment | 값을 대상에 대입합니다: Height = 10 |
| 622 | assignment | 값을 대상에 대입합니다: CornerRadius = new CornerRadius(2) |
| 622 | assignment | 값을 대상에 대입합니다: Margin = new Thickness(0, 0, 5, 0) |
| 622 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: chip.Children.Add(new Border { Background = brush, Width = 10, Height = 10, CornerRadius = new CornerRadius(2), Margin = new Thickness(0, 0, 5, 0) }) |
| 622 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Border { Background = brush, Width = 10, Height = 10, CornerRadius = new CornerRadius(2), Margin = new Thickness(0, 0, 5, 0) } |
| 622 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CornerRadius(2) |
| 622 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Thickness(0, 0, 5, 0) |
| 623 | assignment | 값을 대상에 대입합니다: Text = name |
| 623 | assignment | 값을 대상에 대입합니다: FontSize = 11 |
| 623 | assignment | 값을 대상에 대입합니다: VerticalAlignment = VerticalAlignment.Center |
| 623 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TextBlock { Text = name, FontSize = 11, VerticalAlignment = VerticalAlignment.Center } |
| 623 | local-declaration | 지역 변수를 선언합니다: var text = new TextBlock { Text = name, FontSize = 11, VerticalAlignment = VerticalAlignment.Center }; |
| 623 | variable-initializer | 변수의 초기값을 지정합니다: text = new TextBlock { Text = name, FontSize = 11, VerticalAlignment = VerticalAlignment.Center } |
| 624 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.SetResourceReference(TextBlock.ForegroundProperty, "TextMutedBrush") |
| 624 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: chip.Children.Add(text) |
| 624 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: panel.Children.Add(chip) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshMapLegend` · L626–642

[Drilling.UI/Views/CManualInspectionView.xaml.cs:626–642](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L626-L642)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.RefreshMapLegend() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:387–387](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L387-L387) | RefreshMapLegend | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 628 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 629 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 629 | _snapshot.LevelBoundsUm.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<double>.Select<double, string>(System.Func<double, string>) |
| 629 | value.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 632 | MapLegendItems.Children.Clear | unresolved | None |
| 636 | _snapshot.LevelBoundsUm[i].ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 637 | _snapshot.LevelBoundsUm[2].ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 638 | AddLegend | candidate | OverloadResolutionFailure |
| 638 | CManualInspectionDrawing.Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1874 |
| 640 | AddLegend | candidate | OverloadResolutionFailure |
| 640 | CManualInspectionDrawing.Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1874 |
| 641 | AddLegend | candidate | OverloadResolutionFailure |
| 641 | CManualInspectionDrawing.Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1874 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 628 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("&#124;",_snapshot.LevelNames) |
| 628 | local-declaration | 지역 변수를 선언합니다: var signature=_snapshot.LevelMetric+"&#124;"+string.Join("&#124;",_snapshot.LevelNames)+"&#124;" +string.Join("&#124;",_snapshot.LevelBoundsUm.Select(value=>value.ToString("R",CultureInfo.InvariantCulture))); |
| 628 | variable-initializer | 변수의 초기값을 지정합니다: signature=_snapshot.LevelMetric+"&#124;"+string.Join("&#124;",_snapshot.LevelNames)+"&#124;" +string.Join("&#124;",_snapshot.LevelBoundsUm.Select(value=>value.ToString("R",CultureInfo.InvariantCulture))) |
| 629 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("&#124;",_snapshot.LevelBoundsUm.Select(value=>value.ToString("R",CultureInfo.InvariantCulture))) |
| 629 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.LevelBoundsUm.Select(value=>value.ToString("R",CultureInfo.InvariantCulture)) |
| 629 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.ToString("R",CultureInfo.InvariantCulture) |
| 630 | if | 조건에 따라 분기합니다: if (_legendSignature==signature) |
| 630 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 631 | assignment | 값을 대상에 대입합니다: _legendSignature=signature |
| 632 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MapLegendItems.Children.Clear() |
| 633 | local-declaration | 지역 변수를 선언합니다: var colors=new[]{"#2E9076","#B88B2A","#CA754A","#BE4F68"}; |
| 633 | variable-initializer | 변수의 초기값을 지정합니다: colors=new[]{"#2E9076","#B88B2A","#CA754A","#BE4F68"} |
| 634 | variable-initializer | 변수의 초기값을 지정합니다: i=0 |
| 634 | for | 초기화·조건·증감이 있는 반복입니다: for (var i=0; i<4; i++) |
| 636 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.LevelBoundsUm[i].ToString("G",CultureInfo.InvariantCulture) |
| 636 | conditional-expression | 조건에 따라 결과식을 선택합니다: i<3 && _snapshot.LevelBoundsUm.Count>i?" ≤ "+_snapshot.LevelBoundsUm[i].ToString("G",CultureInfo.InvariantCulture) :_snapshot.LevelBoundsUm.Count>2?" > "+_snapshot.LevelBoundsUm[2].ToString("G",CultureInfo.InvariantCulture):"" |
| 636 | local-declaration | 지역 변수를 선언합니다: var bound=i<3 && _snapshot.LevelBoundsUm.Count>i?" ≤ "+_snapshot.LevelBoundsUm[i].ToString("G",CultureInfo.InvariantCulture) :_snapshot.LevelBoundsUm.Count>2?" > "+_snapshot.LevelBoundsUm[2].ToString("G",CultureInfo.InvariantCultu |
| 636 | variable-initializer | 변수의 초기값을 지정합니다: bound=i<3 && _snapshot.LevelBoundsUm.Count>i?" ≤ "+_snapshot.LevelBoundsUm[i].ToString("G",CultureInfo.InvariantCulture) :_snapshot.LevelBoundsUm.Count>2?" > "+_snapshot.LevelBoundsUm[2].ToString("G",CultureInfo.InvariantCulture): |
| 637 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.LevelBoundsUm[2].ToString("G",CultureInfo.InvariantCulture) |
| 637 | conditional-expression | 조건에 따라 결과식을 선택합니다: _snapshot.LevelBoundsUm.Count>2?" > "+_snapshot.LevelBoundsUm[2].ToString("G",CultureInfo.InvariantCulture):"" |
| 638 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddLegend(MapLegendItems,$"L{i+1} {(_snapshot.LevelNames.Count>i?_snapshot.LevelNames[i]:"")} {bound} µm",CManualInspectionDrawing.Color(colors[i])) |
| 638 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Color(colors[i]) |
| 638 | conditional-expression | 조건에 따라 결과식을 선택합니다: _snapshot.LevelNames.Count>i?_snapshot.LevelNames[i]:"" |
| 640 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddLegend(MapLegendItems,"유효 측정 없음",CManualInspectionDrawing.Color("#DBE4EA")) |
| 640 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Color("#DBE4EA") |
| 641 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddLegend(MapLegendItems,"NG",CManualInspectionDrawing.Color("#C74242")) |
| 641 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Color("#C74242") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RefreshMapLegend"]
 N0["L630 if"]
 M -->|포함| N0
 N1["L634 for"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshScatter` · L644–721

[Drilling.UI/Views/CManualInspectionView.xaml.cs:644–721](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L644-L721)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.RefreshScatter() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:390–390](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L390-L390) | RefreshScatter | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 648 | _scatterCells.Clear | resolved | void System.Collections.Generic.HashSet<int>.Clear() |
| 649 | _points.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.TryGetValue(string, out Drilling.UI.Views.CManualInspectionUiPoint) |
| 649 | _scatterCells.Add | resolved | bool System.Collections.Generic.HashSet<int>.Add(int) |
| 651 | _snapshot.Points.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiPoint? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.FirstOrDefault<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 653 | FormattableString.Invariant | resolved | string System.FormattableString.Invariant(System.FormattableString) |
| 654 | string.Join | resolved | string string.Join<int>(string?, System.Collections.Generic.IEnumerable<int>) |
| 654 | _scatterCells.OrderBy | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.OrderBy<int, int>(System.Func<int, int>) |
| 655 | FormattableString.Invariant | resolved | string System.FormattableString.Invariant(System.FormattableString) |
| 656 | ScatterPlot.UpdateInteractionContext | unresolved | None |
| 657 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 658 | _scatterRenderedSelection.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 663 | _scatterRenderedSelection.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 663 | _scatterRenderedSelection.UnionWith | resolved | void System.Collections.Generic.HashSet<string>.UnionWith(System.Collections.Generic.IEnumerable<string>) |
| 664 | ScatterPlot.Configure | unresolved | None |
| 669 | _scatterRenderedSelection.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 669 | _scatterRenderedSelection.UnionWith | resolved | void System.Collections.Generic.HashSet<string>.UnionWith(System.Collections.Generic.IEnumerable<string>) |
| 670 | _snapshot.Points.Where(point=>_scatterScope=="CELL"?point.CellNo==currentCell:_scatterScope=="HEAD"?_scatterHead==0 &#124;&#124; point.HeadNo==_scatterHead:_scatterCells.Contains(point.CellNo)).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 670 | _snapshot.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 670 | _scatterCells.Contains | resolved | bool System.Collections.Generic.HashSet<int>.Contains(int) |
| 671 | range.Select(point=>point with {WorkingJudge=point.OriginalJudge,WorkingXUm=point.OriginalXUm,WorkingYUm=point.OriginalYUm, IsProxy=false,IsOperatorResult=false,OperatorReason="",HasAppliedOffset=false,IsMeasurementOffsetInitialized=false,IsMeasurementStateCleared=false,CanUseImportedForCorrection=false}).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 671 | range.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 674 | ScatterPlot.Configure | unresolved | None |
| 676 | RefreshScatterAxis | resolved | void Drilling.UI.Views.CManualInspectionView.RefreshScatterAxis() · Drilling.UI/Views/CManualInspectionView.xaml.cs:837 |
| 677 | CManualInspectionUiPoint.Pair | candidate | OverloadResolutionFailure |
| 677 | CManualInspectionUiPoint.Number | candidate | OverloadResolutionFailure |
| 677 | CManualInspectionUiPoint.Number | candidate | OverloadResolutionFailure |
| 677 | CManualInspectionUiPoint.Number | candidate | OverloadResolutionFailure |
| 680 | display.GroupBy(p => byHead ? p.HeadNo : p.CellNo).OrderBy(g => g.Key).Select(g => { var stat = CManualInspectionScatterMetrics.Calculate(g); return new ScatterGroup((byHead ? "H" : "C") + g.Key, stat.Count, CManualInspectionUiPoint.Pair(stat.MeanX, stat.MeanY)); }).ToArray | resolved | Drilling.UI.Views.CManualInspectionView.ScatterGroup[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionView.ScatterGroup>.ToArray<Drilling.UI.Views.CManualInspectionView.ScatterGroup>() |
| 680 | display.GroupBy(p => byHead ? p.HeadNo : p.CellNo).OrderBy(g => g.Key).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionView.ScatterGroup> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>>.Select<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>, Drilling.UI.Views.CManualInspectionView.ScatterGroup>(System.Func<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>, Drilling.UI.Views.CManualInspectionView.ScatterGroup>) |
| 680 | display.GroupBy(p => byHead ? p.HeadNo : p.CellNo).OrderBy | resolved | System.Linq.IOrderedEnumerable<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>>.OrderBy<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>, int>(System.Func<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>, int>) |
| 680 | display.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.GroupBy<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 682 | CManualInspectionScatterMetrics.Calculate | resolved | Drilling.UI.Views.CManualInspectionScatterMetrics Drilling.UI.Views.CManualInspectionScatterMetrics.Calculate(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>) · Drilling.UI/Views/CManualInspectionScatterControl.cs:28 |
| 683 | new ScatterGroup | resolved | Drilling.UI.Views.CManualInspectionView.ScatterGroup.ScatterGroup(string, int, string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:24 |
| 683 | CManualInspectionUiPoint.Pair | resolved | string Drilling.UI.Views.CManualInspectionUiPoint.Pair(double?, double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:126 |
| 686 | ScatterLegendItems.Children.Clear | unresolved | None |
| 689 | int.TryParse | resolved | bool int.TryParse(System.ReadOnlySpan<char>, out int) |
| 689 | group.Group.AsSpan | resolved | System.ReadOnlySpan<char> string?.AsSpan(int) |
| 689 | Math.Max | resolved | int System.Math.Max(int, int) |
| 690 | AddLegend | candidate | OverloadResolutionFailure |
| 690 | CManualInspectionDrawing.Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1874 |
| 692 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 692 | groups.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionView.ScatterGroup>.Select<Drilling.UI.Views.CManualInspectionView.ScatterGroup, string>(System.Func<Drilling.UI.Views.CManualInspectionView.ScatterGroup, string>) |
| 693 | FindResource | unresolved | None |
| 694 | ScatterScopeControls.Children.Clear | unresolved | None |
| 695 | ScatterScopeControls.Children.Add | unresolved | None |
| 695 | Label | resolved | TextBlock Drilling.UI.Views.CManualInspectionView.Label(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:724 |
| 698 | new WrapPanel | unresolved | None |
| 698 | new ComboBox | unresolved | None |
| 698 | FindResource | unresolved | None |
| 698 | new Thickness | unresolved | None |
| 699 | SetChoices | resolved | void Drilling.UI.Views.CManualInspectionView.SetChoices(ComboBox, System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionView.Choice>, string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:161 |
| 699 | new[] { new Choice("0", "모든 Head 겹쳐 보기") }.Concat | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionView.Choice> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionView.Choice>.Concat<Drilling.UI.Views.CManualInspectionView.Choice>(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionView.Choice>) |
| 699 | new Choice | resolved | Drilling.UI.Views.CManualInspectionView.Choice.Choice(string, string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:20 |
| 699 | _headChoices.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionView.Choice> System.Collections.Generic.IEnumerable<int>.Select<int, Drilling.UI.Views.CManualInspectionView.Choice>(System.Func<int, Drilling.UI.Views.CManualInspectionView.Choice>) |
| 699 | new Choice | resolved | Drilling.UI.Views.CManualInspectionView.Choice.Choice(string, string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:20 |
| 699 | x.ToString | resolved · 동적 구현 선택 가능 | string int.ToString() |
| 699 | _scatterHead.ToString | resolved · 동적 구현 선택 가능 | string int.ToString() |
| 700 | int.Parse | resolved | int int.Parse(string, System.IFormatProvider?) |
| 700 | Value | resolved | string Drilling.UI.Views.CManualInspectionView.Value(ComboBox, string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:167 |
| 700 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionView.Refresh() · Drilling.UI/Views/CManualInspectionView.xaml.cs:292 |
| 701 | panel.Children.Add | unresolved | None |
| 701 | panel.Children.Add | unresolved | None |
| 701 | Label | resolved | TextBlock Drilling.UI.Views.CManualInspectionView.Label(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:724 |
| 701 | ScatterScopeControls.Children.Add | unresolved | None |
| 705 | ScatterScopeControls.Children.Add | unresolved | None |
| 705 | Label | resolved | TextBlock Drilling.UI.Views.CManualInspectionView.Label(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:724 |
| 708 | new WrapPanel | unresolved | None |
| 711 | new CheckBox | unresolved | None |
| 711 | _scatterCells.Contains | resolved | bool System.Collections.Generic.HashSet<int>.Contains(int) |
| 711 | FindResource | unresolved | None |
| 711 | new Thickness | unresolved | None |
| 712 | _scatterCells.Add | resolved | bool System.Collections.Generic.HashSet<int>.Add(int) |
| 712 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionView.Refresh() · Drilling.UI/Views/CManualInspectionView.xaml.cs:292 |
| 713 | _scatterCells.Remove | resolved | bool System.Collections.Generic.HashSet<int>.Remove(int) |
| 713 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionView.Refresh() · Drilling.UI/Views/CManualInspectionView.xaml.cs:292 |
| 713 | panel.Children.Add | unresolved | None |
| 715 | ScatterScopeControls.Children.Add | unresolved | None |
| 716 | new WrapPanel | unresolved | None |
| 717 | buttons.Children.Add | unresolved | None |
| 717 | Button | resolved | Button Drilling.UI.Views.CManualInspectionView.Button(string, System.Action, bool) · Drilling.UI/Views/CManualInspectionView.xaml.cs:725 |
| 717 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionView.Refresh() · Drilling.UI/Views/CManualInspectionView.xaml.cs:292 |
| 718 | buttons.Children.Add | unresolved | None |
| 718 | Button | resolved | Button Drilling.UI.Views.CManualInspectionView.Button(string, System.Action, bool) · Drilling.UI/Views/CManualInspectionView.xaml.cs:725 |
| 718 | _scatterCells.Clear | resolved | void System.Collections.Generic.HashSet<int>.Clear() |
| 718 | _scatterCells.UnionWith | resolved | void System.Collections.Generic.HashSet<int>.UnionWith(System.Collections.Generic.IEnumerable<int>) |
| 718 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionView.Refresh() · Drilling.UI/Views/CManualInspectionView.xaml.cs:292 |
| 719 | buttons.Children.Add | unresolved | None |
| 719 | Button | resolved | Button Drilling.UI.Views.CManualInspectionView.Button(string, System.Action, bool) · Drilling.UI/Views/CManualInspectionView.xaml.cs:725 |
| 719 | _scatterCells.Clear | resolved | void System.Collections.Generic.HashSet<int>.Clear() |
| 719 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionView.Refresh() · Drilling.UI/Views/CManualInspectionView.xaml.cs:292 |
| 719 | ScatterScopeControls.Children.Add | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 646 | if | 조건에 따라 분기합니다: if (_scatterScope=="CELLS" && _scatterFollowSelection) |
| 648 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _scatterCells.Clear() |
| 649 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _points.TryGetValue(key,out var point) |
| 649 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _scatterCells.Add(point.CellNo) |
| 649 | foreach | 컬렉션 요소를 순회합니다: foreach (var key in _selected) |
| 649 | if | 조건에 따라 분기합니다: if (_points.TryGetValue(key,out var point) && !point.IsMasked) |
| 651 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.FirstOrDefault() |
| 651 | conditional-expression | 조건에 따라 결과식을 선택합니다: _cell!=0?_cell:FocusPoint?.CellNo ?? _snapshot.Points.FirstOrDefault()?.CellNo ?? 0 |
| 651 | local-declaration | 지역 변수를 선언합니다: var currentCell=_cell!=0?_cell:FocusPoint?.CellNo ?? _snapshot.Points.FirstOrDefault()?.CellNo ?? 0; |
| 651 | variable-initializer | 변수의 초기값을 지정합니다: currentCell=_cell!=0?_cell:FocusPoint?.CellNo ?? _snapshot.Points.FirstOrDefault()?.CellNo ?? 0 |
| 652 | conditional-expression | 조건에 따라 결과식을 선택합니다: _scatterOriginal?"ORIGINAL":"WORKING" |
| 652 | local-declaration | 지역 변수를 선언합니다: var kind=_scatterOriginal?"ORIGINAL":"WORKING"; |
| 652 | variable-initializer | 변수의 초기값을 지정합니다: kind=_scatterOriginal?"ORIGINAL":"WORKING" |
| 653 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormattableString.Invariant($"{_scatterScope}&#124;{(_scatterScope=="CELL"?currentCell:0)}&#124;{_scatterHead}&#124;{kind}&#124;{_snapshot.ToleranceXUm:R}&#124;{_snapshot.ToleranceYUm:R}") |
| 653 | conditional-expression | 조건에 따라 결과식을 선택합니다: _scatterScope=="CELL"?currentCell:0 |
| 653 | local-declaration | 지역 변수를 선언합니다: var signature=FormattableString.Invariant($"{_scatterScope}&#124;{(_scatterScope=="CELL"?currentCell:0)}&#124;{_scatterHead}&#124;{kind}&#124;{_snapshot.ToleranceXUm:R}&#124;{_snapshot.ToleranceYUm:R}") +"&#124;"+_scatterFollowSelection+"&#124;"+string.Join(",",_sc |
| 653 | variable-initializer | 변수의 초기값을 지정합니다: signature=FormattableString.Invariant($"{_scatterScope}&#124;{(_scatterScope=="CELL"?currentCell:0)}&#124;{_scatterHead}&#124;{kind}&#124;{_snapshot.ToleranceXUm:R}&#124;{_snapshot.ToleranceYUm:R}") +"&#124;"+_scatterFollowSelection+"&#124;"+string.Join(",",_scatte |
| 654 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(",",_scatterCells.OrderBy(cell=>cell)) |
| 654 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _scatterCells.OrderBy(cell=>cell) |
| 655 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormattableString.Invariant($"{_snapshot.Version}&#124;{_snapshot.RecipeId}&#124;{_snapshot.RunId}") |
| 655 | local-declaration | 지역 변수를 선언합니다: var contextIdentity=FormattableString.Invariant($"{_snapshot.Version}&#124;{_snapshot.RecipeId}&#124;{_snapshot.RunId}"); |
| 655 | variable-initializer | 변수의 초기값을 지정합니다: contextIdentity=FormattableString.Invariant($"{_snapshot.Version}&#124;{_snapshot.RecipeId}&#124;{_snapshot.RunId}") |
| 656 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ScatterPlot.UpdateInteractionContext(_focusKey,contextIdentity,signature) |
| 657 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_scatterProjectedPoints,_snapshot.Points) |
| 657 | local-declaration | 지역 변수를 선언합니다: var samePopulation=ReferenceEquals(_scatterProjectedPoints,_snapshot.Points) && _scatterRenderSignature==signature; |
| 657 | variable-initializer | 변수의 초기값을 지정합니다: samePopulation=ReferenceEquals(_scatterProjectedPoints,_snapshot.Points) && _scatterRenderSignature==signature |
| 658 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _scatterRenderedSelection.SetEquals(_selected) |
| 658 | if | 조건에 따라 분기합니다: if (samePopulation && _scatterRenderedSelection.SetEquals(_selected)) |
| 658 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 659 | if | 조건에 따라 분기합니다: if (samePopulation) |
| 663 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _scatterRenderedSelection.Clear() |
| 663 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _scatterRenderedSelection.UnionWith(_selected) |
| 664 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ScatterPlot.Configure(_scatterDisplay,_selected,_scatterScope=="HEAD",_snapshot.ToleranceXUm,_snapshot.ToleranceYUm, _scatterScope=="CELLS" && _scatterCells.Count==0?"산포도를 볼 Cell을 선택하세요.":"이 범위에 유효한 측정 편차가 없습니다.",_focusK… |
| 665 | conditional-expression | 조건에 따라 결과식을 선택합니다: _scatterScope=="CELLS" && _scatterCells.Count==0?"산포도를 볼 Cell을 선택하세요.":"이 범위에 유효한 측정 편차가 없습니다." |
| 666 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 668 | assignment | 값을 대상에 대입합니다: _scatterProjectedPoints=_snapshot.Points |
| 668 | assignment | 값을 대상에 대입합니다: _scatterRenderSignature=signature |
| 669 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _scatterRenderedSelection.Clear() |
| 669 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _scatterRenderedSelection.UnionWith(_selected) |
| 670 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(point=>_scatterScope=="CELL"?point.CellNo==currentCell:_scatterScope=="HEAD"?_scatterHead==0 &#124;&#124; point.HeadNo==_scatterHead:_scatterCells.Contains(point.CellNo)).ToArray() |
| 670 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(point=>_scatterScope=="CELL"?point.CellNo==currentCell:_scatterScope=="HEAD"?_scatterHead==0 &#124;&#124; point.HeadNo==_scatterHead:_scatterCells.Contains(point.CellNo)) |
| 670 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _scatterCells.Contains(point.CellNo) |
| 670 | conditional-expression | 조건에 따라 결과식을 선택합니다: _scatterScope=="CELL"?point.CellNo==currentCell:_scatterScope=="HEAD"?_scatterHead==0 &#124;&#124; point.HeadNo==_scatterHead:_scatterCells.Contains(point.CellNo) |
| 670 | conditional-expression | 조건에 따라 결과식을 선택합니다: _scatterScope=="HEAD"?_scatterHead==0 &#124;&#124; point.HeadNo==_scatterHead:_scatterCells.Contains(point.CellNo) |
| 670 | local-declaration | 지역 변수를 선언합니다: var range=_snapshot.Points.Where(point=>_scatterScope=="CELL"?point.CellNo==currentCell:_scatterScope=="HEAD"?_scatterHead==0 &#124;&#124; point.HeadNo==_scatterHead:_scatterCells.Contains(point.CellNo)).ToArray(); |
| 670 | variable-initializer | 변수의 초기값을 지정합니다: range=_snapshot.Points.Where(point=>_scatterScope=="CELL"?point.CellNo==currentCell:_scatterScope=="HEAD"?_scatterHead==0 &#124;&#124; point.HeadNo==_scatterHead:_scatterCells.Contains(point.CellNo)).ToArray() |
| 671 | assignment | 값을 대상에 대입합니다: WorkingJudge=point.OriginalJudge |
| 671 | assignment | 값을 대상에 대입합니다: WorkingXUm=point.OriginalXUm |
| 671 | assignment | 값을 대상에 대입합니다: WorkingYUm=point.OriginalYUm |
| 671 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: range.Select(point=>point with {WorkingJudge=point.OriginalJudge,WorkingXUm=point.OriginalXUm,WorkingYUm=point.OriginalYUm, IsProxy=false,IsOperatorResult=false,OperatorReason="",HasAppliedOffset=false,IsMeasurementOffse… |
| 671 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: range.Select(point=>point with {WorkingJudge=point.OriginalJudge,WorkingXUm=point.OriginalXUm,WorkingYUm=point.OriginalYUm, IsProxy=false,IsOperatorResult=false,OperatorReason="",HasAppliedOffset=false,IsMeasurementOffse… |
| 671 | conditional-expression | 조건에 따라 결과식을 선택합니다: _scatterOriginal?range.Select(point=>point with {WorkingJudge=point.OriginalJudge,WorkingXUm=point.OriginalXUm,WorkingYUm=point.OriginalYUm, IsProxy=false,IsOperatorResult=false,OperatorReason="",HasAppliedOffset=false,IsMeasureme |
| 671 | local-declaration | 지역 변수를 선언합니다: var display=_scatterOriginal?range.Select(point=>point with {WorkingJudge=point.OriginalJudge,WorkingXUm=point.OriginalXUm,WorkingYUm=point.OriginalYUm, IsProxy=false,IsOperatorResult=false,OperatorReason="",HasAppliedOffset=false |
| 671 | variable-initializer | 변수의 초기값을 지정합니다: display=_scatterOriginal?range.Select(point=>point with {WorkingJudge=point.OriginalJudge,WorkingXUm=point.OriginalXUm,WorkingYUm=point.OriginalYUm, IsProxy=false,IsOperatorResult=false,OperatorReason="",HasAppliedOffset=false,IsM |
| 672 | assignment | 값을 대상에 대입합니다: IsProxy=false |
| 672 | assignment | 값을 대상에 대입합니다: IsOperatorResult=false |
| 672 | assignment | 값을 대상에 대입합니다: OperatorReason="" |
| 672 | assignment | 값을 대상에 대입합니다: HasAppliedOffset=false |
| 672 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=false |
| 672 | assignment | 값을 대상에 대입합니다: IsMeasurementStateCleared=false |
| 672 | assignment | 값을 대상에 대입합니다: CanUseImportedForCorrection=false |
| 673 | assignment | 값을 대상에 대입합니다: _scatterDisplay=display |
| 674 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ScatterPlot.Configure(display,_selected,_scatterScope=="HEAD",_snapshot.ToleranceXUm,_snapshot.ToleranceYUm, _scatterScope=="CELLS" && _scatterCells.Count==0?"산포도를 볼 Cell을 선택하세요.":"이 범위에 유효한 측정 편차가 없습니다.",_focusKey,conte… |
| 675 | conditional-expression | 조건에 따라 결과식을 선택합니다: _scatterScope=="CELLS" && _scatterCells.Count==0?"산포도를 볼 Cell을 선택하세요.":"이 범위에 유효한 측정 편차가 없습니다." |
| 676 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshScatterAxis() |
| 676 | local-declaration | 지역 변수를 선언합니다: var m=ScatterPlot.Metrics; |
| 676 | variable-initializer | 변수의 초기값을 지정합니다: m=ScatterPlot.Metrics |
| 677 | assignment | 값을 대상에 대입합니다: ScatterMetricsText.Text=$"전체 위치 {m.Total:N0}점\n{(_scatterOriginal?"원측정":"현재 측정/복사")} {m.Count:N0}점\n평균 ΔX / ΔY\n{CManualInspectionUiPoint.Pair(m.MeanX,m.MeanY)} µm\n표준편차 σX / σY\n{CManualInspectionUiPoint.Number(m.SigmaX)} / {CMan |
| 677 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionUiPoint.Pair(m.MeanX,m.MeanY) |
| 677 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionUiPoint.Number(m.SigmaX) |
| 677 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionUiPoint.Number(m.SigmaY) |
| 677 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionUiPoint.Number(m.MaximumVector) |
| 677 | conditional-expression | 조건에 따라 결과식을 선택합니다: _scatterOriginal?"원측정":"현재 측정/복사" |
| 678 | assignment | 값을 대상에 대입합니다: ScatterExcludedText.Text=$"제외: Masking {m.Masked} · 미측정 {m.Unmeasured} · 수신 오류 {m.Errors} · 수치 없음 {m.Invalid}점. σ는 모집단 기준입니다." |
| 679 | local-declaration | 지역 변수를 선언합니다: var byHead = _scatterScope == "HEAD"; |
| 679 | variable-initializer | 변수의 초기값을 지정합니다: byHead = _scatterScope == "HEAD" |
| 680 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: display.GroupBy(p => byHead ? p.HeadNo : p.CellNo).OrderBy(g => g.Key) |
| 680 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: display.GroupBy(p => byHead ? p.HeadNo : p.CellNo) |
| 680 | conditional-expression | 조건에 따라 결과식을 선택합니다: byHead ? p.HeadNo : p.CellNo |
| 680 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: display.GroupBy(p => byHead ? p.HeadNo : p.CellNo).OrderBy(g => g.Key).Select(g => { var stat = CManualInspectionScatterMetrics.Calculate(g); return new ScatterGroup((byHead ? "H" : "C") + g.Key, stat.Count, CManualInspe… |
| 680 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: display.GroupBy(p => byHead ? p.HeadNo : p.CellNo).OrderBy(g => g.Key).Select(g => { var stat = CManualInspectionScatterMetrics.Calculate(g); return new ScatterGroup((byHead ? "H" : "C") + g.Key, stat.Count, CManualInspe… |
| 680 | local-declaration | 지역 변수를 선언합니다: var groups = display.GroupBy(p => byHead ? p.HeadNo : p.CellNo).OrderBy(g => g.Key).Select(g => { var stat = CManualInspectionScatterMetrics.Calculate(g); return new ScatterGroup((byHead ? "H" : "C") + g.Key, stat.Count, CManualIn |
| 680 | variable-initializer | 변수의 초기값을 지정합니다: groups = display.GroupBy(p => byHead ? p.HeadNo : p.CellNo).OrderBy(g => g.Key).Select(g => { var stat = CManualInspectionScatterMetrics.Calculate(g); return new ScatterGroup((byHead ? "H" : "C") + g.Key, stat.Count, CManualInspec |
| 682 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionScatterMetrics.Calculate(g) |
| 682 | local-declaration | 지역 변수를 선언합니다: var stat = CManualInspectionScatterMetrics.Calculate(g); |
| 682 | variable-initializer | 변수의 초기값을 지정합니다: stat = CManualInspectionScatterMetrics.Calculate(g) |
| 683 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ScatterGroup((byHead ? "H" : "C") + g.Key, stat.Count, CManualInspectionUiPoint.Pair(stat.MeanX, stat.MeanY)) |
| 683 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionUiPoint.Pair(stat.MeanX, stat.MeanY) |
| 683 | conditional-expression | 조건에 따라 결과식을 선택합니다: byHead ? "H" : "C" |
| 683 | return | 호출자에게 값 또는 제어를 반환합니다: return new ScatterGroup((byHead ? "H" : "C") + g.Key, stat.Count, CManualInspectionUiPoint.Pair(stat.MeanX, stat.MeanY)); |
| 685 | assignment | 값을 대상에 대입합니다: ScatterGroupsGrid.ItemsSource = groups |
| 686 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ScatterLegendItems.Children.Clear() |
| 687 | variable-initializer | 변수의 초기값을 지정합니다: i = 0 |
| 687 | for | 초기화·조건·증감이 있는 반복입니다: for (var i = 0; i < groups.Length; i++) |
| 689 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(group.Group.AsSpan(1), out var h) |
| 689 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Group.AsSpan(1) |
| 689 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, h - 1) |
| 689 | conditional-expression | 조건에 따라 결과식을 선택합니다: byHead && int.TryParse(group.Group.AsSpan(1), out var h) ? Math.Max(0, h - 1) : i |
| 689 | local-declaration | 지역 변수를 선언합니다: var group = groups[i]; |
| 689 | local-declaration | 지역 변수를 선언합니다: var index = byHead && int.TryParse(group.Group.AsSpan(1), out var h) ? Math.Max(0, h - 1) : i; |
| 689 | variable-initializer | 변수의 초기값을 지정합니다: group = groups[i] |
| 689 | variable-initializer | 변수의 초기값을 지정합니다: index = byHead && int.TryParse(group.Group.AsSpan(1), out var h) ? Math.Max(0, h - 1) : i |
| 690 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddLegend(ScatterLegendItems, group.Group, CManualInspectionDrawing.Color(CManualInspectionDrawing.HeadColors[index % 8])) |
| 690 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Color(CManualInspectionDrawing.HeadColors[index % 8]) |
| 692 | assignment | 값을 대상에 대입합니다: ScatterLegendText.Text = string.Join(" · ", groups.Select(g => g.Group)) + " 평균 + · (0,0): 목표 · " + (_scatterOriginal ? "원측정 기록" : "현재 측정/복사 편차") |
| 692 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(" · ", groups.Select(g => g.Group)) |
| 692 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Select(g => g.Group) |
| 692 | conditional-expression | 조건에 따라 결과식을 선택합니다: _scatterOriginal ? "원측정 기록" : "현재 측정/복사 편차" |
| 693 | assignment | 값을 대상에 대입합니다: b.Style = (Style)FindResource((string)b.Tag == _scatterScope ? "ManualPrimaryButton" : "ManualButton") |
| 693 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FindResource((string)b.Tag == _scatterScope ? "ManualPrimaryButton" : "ManualButton") |
| 693 | conditional-expression | 조건에 따라 결과식을 선택합니다: (string)b.Tag == _scatterScope ? "ManualPrimaryButton" : "ManualButton" |
| 693 | foreach | 컬렉션 요소를 순회합니다: foreach (var b in new[] { ScatterCellButton, ScatterHeadButton, ScatterCellsButton }) |
| 694 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ScatterScopeControls.Children.Clear() |
| 695 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ScatterScopeControls.Children.Add(Label($"Cell {currentCell} 전체 · 지도 선택·NG·검색 필터와 관계없이 셀 전체를 봅니다.")) |
| 695 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Label($"Cell {currentCell} 전체 · 지도 선택·NG·검색 필터와 관계없이 셀 전체를 봅니다.") |
| 695 | if | 조건에 따라 분기합니다: if (_scatterScope == "CELL") |
| 696 | else | 앞 조건이 거짓인 경로입니다: else |
| 696 | if | 조건에 따라 분기합니다: if (_scatterScope == "HEAD") |
| 698 | assignment | 값을 대상에 대입합니다: Width = 190 |
| 698 | assignment | 값을 대상에 대입합니다: Style = (Style)FindResource("ManualComboBox") |
| 698 | assignment | 값을 대상에 대입합니다: Margin = new Thickness(0, 0, 9, 4) |
| 698 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new WrapPanel() |
| 698 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ComboBox { Width = 190, Style = (Style)FindResource("ManualComboBox"), Margin = new Thickness(0, 0, 9, 4) } |
| 698 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FindResource("ManualComboBox") |
| 698 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Thickness(0, 0, 9, 4) |
| 698 | local-declaration | 지역 변수를 선언합니다: var panel = new WrapPanel(); |
| 698 | local-declaration | 지역 변수를 선언합니다: var combo = new ComboBox { Width = 190, Style = (Style)FindResource("ManualComboBox"), Margin = new Thickness(0, 0, 9, 4) }; |
| 698 | variable-initializer | 변수의 초기값을 지정합니다: panel = new WrapPanel() |
| 698 | variable-initializer | 변수의 초기값을 지정합니다: combo = new ComboBox { Width = 190, Style = (Style)FindResource("ManualComboBox"), Margin = new Thickness(0, 0, 9, 4) } |
| 699 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetChoices(combo, new[] { new Choice("0", "모든 Head 겹쳐 보기") }.Concat(_headChoices.Select(x => new Choice(x.ToString(), $"Head {x}"))), _scatterHead.ToString()) |
| 699 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[] { new Choice("0", "모든 Head 겹쳐 보기") }.Concat(_headChoices.Select(x => new Choice(x.ToString(), $"Head {x}"))) |
| 699 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Choice("0", "모든 Head 겹쳐 보기") |
| 699 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _headChoices.Select(x => new Choice(x.ToString(), $"Head {x}")) |
| 699 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Choice(x.ToString(), $"Head {x}") |
| 699 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: x.ToString() |
| 699 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _scatterHead.ToString() |
| 700 | assignment | 값을 대상에 대입합니다: _scatterHead = int.Parse(Value(combo, "0"), CultureInfo.InvariantCulture) |
| 700 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.Parse(Value(combo, "0"), CultureInfo.InvariantCulture) |
| 700 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Value(combo, "0") |
| 700 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 700 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: combo.SelectionChanged += (_, _) => { if (_updating) return; _scatterHead = int.Parse(Value(combo, "0"), CultureInfo.InvariantCulture); Refresh(); } |
| 700 | if | 조건에 따라 분기합니다: if (_updating) |
| 700 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 701 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: panel.Children.Add(combo) |
| 701 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: panel.Children.Add(Label("지도 Cell·판정 필터와 관계없이 모든 Cell에서 모읍니다.")) |
| 701 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Label("지도 Cell·판정 필터와 관계없이 모든 Cell에서 모읍니다.") |
| 701 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ScatterScopeControls.Children.Add(panel) |
| 703 | else | 앞 조건이 거짓인 경로입니다: else |
| 705 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ScatterScopeControls.Children.Add(Label(_scatterFollowSelection ? $"지도 선택을 따라갑니다 · 선택점이 속한 {_scatterCells.Count:N0}개 Cell의 전체 결과." : $"직접 고른 {_scatterCells.Count:N0}개 Cell · 지도 선택과 독립된 범위입니다.")) |
| 705 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Label(_scatterFollowSelection ? $"지도 선택을 따라갑니다 · 선택점이 속한 {_scatterCells.Count:N0}개 Cell의 전체 결과." : $"직접 고른 {_scatterCells.Count:N0}개 Cell · 지도 선택과 독립된 범위입니다.") |
| 705 | conditional-expression | 조건에 따라 결과식을 선택합니다: _scatterFollowSelection ? $"지도 선택을 따라갑니다 · 선택점이 속한 {_scatterCells.Count:N0}개 Cell의 전체 결과." : $"직접 고른 {_scatterCells.Count:N0}개 Cell · 지도 선택과 독립된 범위입니다." |
| 708 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new WrapPanel() |
| 708 | local-declaration | 지역 변수를 선언합니다: var panel = new WrapPanel(); |
| 708 | variable-initializer | 변수의 초기값을 지정합니다: panel = new WrapPanel() |
| 709 | foreach | 컬렉션 요소를 순회합니다: foreach (var cell in _cellChoices) |
| 711 | assignment | 값을 대상에 대입합니다: Content = "C" + cell |
| 711 | assignment | 값을 대상에 대입합니다: IsChecked = _scatterCells.Contains(cell) |
| 711 | assignment | 값을 대상에 대입합니다: Style = (Style)FindResource("ManualCheck") |
| 711 | assignment | 값을 대상에 대입합니다: Margin = new Thickness(0, 0, 10, 6) |
| 711 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CheckBox { Content = "C" + cell, IsChecked = _scatterCells.Contains(cell), Style = (Style)FindResource("ManualCheck"), Margin = new Thickness(0, 0, 10, 6) } |
| 711 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _scatterCells.Contains(cell) |
| 711 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FindResource("ManualCheck") |
| 711 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Thickness(0, 0, 10, 6) |
| 711 | local-declaration | 지역 변수를 선언합니다: var check = new CheckBox { Content = "C" + cell, IsChecked = _scatterCells.Contains(cell), Style = (Style)FindResource("ManualCheck"), Margin = new Thickness(0, 0, 10, 6) }; |
| 711 | variable-initializer | 변수의 초기값을 지정합니다: check = new CheckBox { Content = "C" + cell, IsChecked = _scatterCells.Contains(cell), Style = (Style)FindResource("ManualCheck"), Margin = new Thickness(0, 0, 10, 6) } |
| 712 | assignment | 값을 대상에 대입합니다: _scatterFollowSelection = false |
| 712 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _scatterCells.Add(cell) |
| 712 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 712 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: check.Checked += (_, _) => { if (!_updating) { _scatterFollowSelection = false; _scatterCells.Add(cell); Refresh(); } } |
| 712 | if | 조건에 따라 분기합니다: if (!_updating) |
| 713 | assignment | 값을 대상에 대입합니다: _scatterFollowSelection = false |
| 713 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _scatterCells.Remove(cell) |
| 713 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 713 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: panel.Children.Add(check) |
| 713 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: check.Unchecked += (_, _) => { if (!_updating) { _scatterFollowSelection = false; _scatterCells.Remove(cell); Refresh(); } } |
| 713 | if | 조건에 따라 분기합니다: if (!_updating) |
| 715 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ScatterScopeControls.Children.Add(panel) |
| 716 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new WrapPanel() |
| 716 | local-declaration | 지역 변수를 선언합니다: var buttons = new WrapPanel(); |
| 716 | variable-initializer | 변수의 초기값을 지정합니다: buttons = new WrapPanel() |
| 717 | assignment | 값을 대상에 대입합니다: _scatterFollowSelection = true |
| 717 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: buttons.Children.Add(Button("지도 선택 Cell 따라가기", () => { _scatterFollowSelection = true; Refresh(); })) |
| 717 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Button("지도 선택 Cell 따라가기", () => { _scatterFollowSelection = true; Refresh(); }) |
| 717 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 718 | assignment | 값을 대상에 대입합니다: _scatterFollowSelection = false |
| 718 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: buttons.Children.Add(Button("모든 셀", () => { _scatterFollowSelection = false; _scatterCells.Clear(); _scatterCells.UnionWith(_cellChoices); Refresh(); })) |
| 718 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Button("모든 셀", () => { _scatterFollowSelection = false; _scatterCells.Clear(); _scatterCells.UnionWith(_cellChoices); Refresh(); }) |
| 718 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _scatterCells.Clear() |
| 718 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _scatterCells.UnionWith(_cellChoices) |
| 718 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 719 | assignment | 값을 대상에 대입합니다: _scatterFollowSelection = false |
| 719 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: buttons.Children.Add(Button("비우기", () => { _scatterFollowSelection = false; _scatterCells.Clear(); Refresh(); })) |
| 719 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Button("비우기", () => { _scatterFollowSelection = false; _scatterCells.Clear(); Refresh(); }) |
| 719 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _scatterCells.Clear() |
| 719 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 719 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ScatterScopeControls.Children.Add(buttons) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RefreshScatter"]
 N0["L646 if"]
 M -->|포함| N0
 N1["L649 foreach"]
 N0 -->|포함| N1
 N2["L649 if"]
 N0 -->|포함| N2
 N3["L658 if"]
 M -->|포함| N3
 N4["L659 if"]
 M -->|포함| N4
 N5["L687 for"]
 M -->|포함| N5
 N6["L693 foreach"]
 M -->|포함| N6
 N7["L695 if"]
 M -->|포함| N7
 N8["L696 else"]
 N7 -->|포함| N8
 N9["L696 if"]
 N7 -->|포함| N9
 N10["L700 if"]
 N8 -->|포함| N10
 N11["L703 else"]
 N8 -->|포함| N11
 N12["L709 foreach"]
 N11 -->|포함| N12
 N13["L712 if"]
 N12 -->|포함| N13
 N14["L713 if"]
 N12 -->|포함| N14
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Label` · L724–724

[Drilling.UI/Views/CManualInspectionView.xaml.cs:724–724](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L724-L724)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | TextBlock Drilling.UI.Views.CManualInspectionView.Label(string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | TextBlock |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| text | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:695–695](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L695-L695) | Label | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:701–701](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L701-L701) | Label | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:705–707](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L705-L707) | Label | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1007–1007](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1007-L1007) | Label | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1012–1012](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1012-L1012) | Label | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1016–1021](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1016-L1021) | Label | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1022–1022](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1022-L1022) | Label | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1091–1091](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1091-L1091) | Label | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1141–1141](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1141-L1141) | Label | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1142–1142](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1142-L1142) | Label | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1143–1144](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1143-L1144) | Label | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1146–1146](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1146-L1146) | Label | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1225–1225](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1225-L1225) | Label | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1225–1225](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1225-L1225) | Label | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1225–1225](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1225-L1225) | Label | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1229–1229](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1229-L1229) | Label | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1232–1232](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1232-L1232) | Label | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 724 | new TextBlock | unresolved | None |
| 724 | new Thickness | unresolved | None |
| 724 | label.SetResourceReference | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 724 | assignment | 값을 대상에 대입합니다: Text = text |
| 724 | assignment | 값을 대상에 대입합니다: TextWrapping = TextWrapping.Wrap |
| 724 | assignment | 값을 대상에 대입합니다: FontSize = 11 |
| 724 | assignment | 값을 대상에 대입합니다: Margin = new Thickness(0, 3, 0, 4) |
| 724 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TextBlock { Text = text, TextWrapping = TextWrapping.Wrap, FontSize = 11, Margin = new Thickness(0, 3, 0, 4) } |
| 724 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Thickness(0, 3, 0, 4) |
| 724 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: label.SetResourceReference(TextBlock.ForegroundProperty, "TextMutedBrush") |
| 724 | local-declaration | 지역 변수를 선언합니다: var label = new TextBlock { Text = text, TextWrapping = TextWrapping.Wrap, FontSize = 11, Margin = new Thickness(0, 3, 0, 4) }; |
| 724 | return | 호출자에게 값 또는 제어를 반환합니다: return label; |
| 724 | variable-initializer | 변수의 초기값을 지정합니다: label = new TextBlock { Text = text, TextWrapping = TextWrapping.Wrap, FontSize = 11, Margin = new Thickness(0, 3, 0, 4) } |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Button` · L725–729

[Drilling.UI/Views/CManualInspectionView.xaml.cs:725–729](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L725-L729)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Button Drilling.UI.Views.CManualInspectionView.Button(string, System.Action, bool) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Button |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| text | string | None | False /  |
| action | System.Action | None | False /  |
| primary | bool | None | True / false |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:717–717](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L717-L717) | Button | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:718–718](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L718-L718) | Button | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:719–719](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L719-L719) | Button | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1235–1243](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1235-L1243) | Button | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1297–1297](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1297-L1297) | Button | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1299–1299](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1299-L1299) | Button | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 727 | new Button | unresolved | None |
| 727 | FindResource | unresolved | None |
| 728 | action | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 727 | assignment | 값을 대상에 대입합니다: Content = text |
| 727 | assignment | 값을 대상에 대입합니다: Style = (Style)FindResource(primary ? "ManualPrimaryButton" : "ManualButton") |
| 727 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Button { Content = text, Style = (Style)FindResource(primary ? "ManualPrimaryButton" : "ManualButton") } |
| 727 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FindResource(primary ? "ManualPrimaryButton" : "ManualButton") |
| 727 | conditional-expression | 조건에 따라 결과식을 선택합니다: primary ? "ManualPrimaryButton" : "ManualButton" |
| 727 | local-declaration | 지역 변수를 선언합니다: var button = new Button { Content = text, Style = (Style)FindResource(primary ? "ManualPrimaryButton" : "ManualButton") }; |
| 727 | variable-initializer | 변수의 초기값을 지정합니다: button = new Button { Content = text, Style = (Style)FindResource(primary ? "ManualPrimaryButton" : "ManualButton") } |
| 728 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: action() |
| 728 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: button.Click += (_, _) => action() |
| 728 | return | 호출자에게 값 또는 제어를 반환합니다: return button; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ChangeSelection` · L731–740

[Drilling.UI/Views/CManualInspectionView.xaml.cs:731–740](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L731-L740)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.ChangeSelection(Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| e | Drilling.UI.Views.CManualInspectionSelectionEventArgs | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:741–741](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L741-L741) | ChangeSelection | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:752–752](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L752-L752) | ChangeSelection | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:773–773](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L773-L773) | ChangeSelection | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:775–775](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L775-L775) | ChangeSelection | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:780–780](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L780-L780) | ChangeSelection | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:781–781](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L781-L781) | ChangeSelection | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:788–788](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L788-L788) | ChangeSelection | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:858–858](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L858-L858) | ChangeSelection | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:859–859](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L859-L859) | ChangeSelection | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 733 | _selected.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 735 | _points.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.TryGetValue(string, out Drilling.UI.Views.CManualInspectionUiPoint) |
| 736 | _selected.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 736 | _selected.Remove | resolved | bool System.Collections.Generic.HashSet<string>.Remove(string) |
| 736 | _selected.Add | resolved | bool System.Collections.Generic.HashSet<string>.Add(string) |
| 739 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionView.Refresh() · Drilling.UI/Views/CManualInspectionView.xaml.cs:292 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 733 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Clear() |
| 733 | if | 조건에 따라 분기합니다: if (!e.Additive) |
| 734 | foreach | 컬렉션 요소를 순회합니다: foreach (var key in e.Keys) |
| 735 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _points.TryGetValue(key, out var p) |
| 735 | if | 조건에 따라 분기합니다: if (_points.TryGetValue(key, out var p) && !p.IsMasked) |
| 736 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Contains(key) |
| 736 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Remove(key) |
| 736 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Add(key) |
| 736 | else | 앞 조건이 거짓인 경로입니다: else |
| 736 | if | 조건에 따라 분기합니다: if (e.Toggle && _selected.Contains(key)) |
| 737 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 737 | if | 조건에 따라 분기합니다: if (e.ClearFocus) |
| 738 | assignment | 값을 대상에 대입합니다: _focusKey = e.FocusKey |
| 738 | else | 앞 조건이 거짓인 경로입니다: else |
| 738 | if | 조건에 따라 분기합니다: if (e.FocusKey is not null) |
| 739 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ChangeSelection"]
 N0["L733 if"]
 M -->|포함| N0
 N1["L734 foreach"]
 M -->|포함| N1
 N2["L735 if"]
 N1 -->|포함| N2
 N3["L736 else"]
 N2 -->|포함| N3
 N4["L736 if"]
 N2 -->|포함| N4
 N5["L737 if"]
 M -->|포함| N5
 N6["L738 else"]
 N5 -->|포함| N6
 N7["L738 if"]
 N5 -->|포함| N7
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Map_SelectionRequested` · L741–741

[Drilling.UI/Views/CManualInspectionView.xaml.cs:741–741](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L741-L741)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.Map_SelectionRequested(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object? | None | False /  |
| e | Drilling.UI.Views.CManualInspectionSelectionEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 741 | ChangeSelection | resolved | void Drilling.UI.Views.CManualInspectionView.ChangeSelection(Drilling.UI.Views.CManualInspectionSelectionEventArgs) · Drilling.UI/Views/CManualInspectionView.xaml.cs:731 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 741 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ChangeSelection(e) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Scatter_SelectionRequested` · L742–753

[Drilling.UI/Views/CManualInspectionView.xaml.cs:742–753](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L742-L753)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.Scatter_SelectionRequested(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object? | None | False /  |
| e | Drilling.UI.Views.CManualInspectionSelectionEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 746 | _points.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.TryGetValue(string, out Drilling.UI.Views.CManualInspectionUiPoint) |
| 746 | _filtered.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Any<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 752 | ChangeSelection | resolved | void Drilling.UI.Views.CManualInspectionView.ChangeSelection(Drilling.UI.Views.CManualInspectionSelectionEventArgs) · Drilling.UI/Views/CManualInspectionView.xaml.cs:731 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 746 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _points.TryGetValue(e.FocusKey, out var p) |
| 746 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _filtered.Any(q => q.Key == p.Key) |
| 746 | if | 조건에 따라 분기합니다: if (e.FocusKey is not null && _points.TryGetValue(e.FocusKey, out var p) && !_filtered.Any(q => q.Key == p.Key)) |
| 748 | assignment | 값을 대상에 대입합니다: _cell = p.CellNo |
| 748 | if | 조건에 따라 분기합니다: if (_cell != 0 && _cell != p.CellNo) |
| 749 | assignment | 값을 대상에 대입합니다: _head = 0 |
| 749 | if | 조건에 따라 분기합니다: if (_head != 0 && _head != p.HeadNo) |
| 750 | assignment | 값을 대상에 대입합니다: _judge = _source = "ALL" |
| 750 | assignment | 값을 대상에 대입합니다: _source = "ALL" |
| 750 | assignment | 값을 대상에 대입합니다: _query = "" |
| 750 | assignment | 값을 대상에 대입합니다: _page = 0 |
| 750 | assignment | 값을 대상에 대입합니다: SearchBox.Text = "" |
| 752 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ChangeSelection(e) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Scatter_SelectionRequested"]
 N0["L746 if"]
 M -->|포함| N0
 N1["L748 if"]
 N0 -->|포함| N1
 N2["L749 if"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RowCheckChanged` · L754–759

[Drilling.UI/Views/CManualInspectionView.xaml.cs:754–759](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L754-L759)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.RowCheckChanged(Drilling.UI.Views.CManualInspectionView.GridRow) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| row | Drilling.UI.Views.CManualInspectionView.GridRow | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 757 | _selected.Add | resolved | bool System.Collections.Generic.HashSet<string>.Add(string) |
| 757 | _selected.Remove | resolved | bool System.Collections.Generic.HashSet<string>.Remove(string) |
| 758 | Dispatcher.BeginInvoke | unresolved | None |
| 758 | new Action | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 756 | if | 조건에 따라 분기합니다: if (_updating) |
| 756 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 757 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Add(row.Point.Key) |
| 757 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Remove(row.Point.Key) |
| 757 | else | 앞 조건이 거짓인 경로입니다: else |
| 757 | if | 조건에 따라 분기합니다: if (row.IsSelected && !row.Point.IsMasked) |
| 758 | assignment | 값을 대상에 대입합니다: _focusKey = row.Point.Key |
| 758 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatcher.BeginInvoke(DispatcherPriority.Background, new Action(Refresh)) |
| 758 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Action(Refresh) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RowCheckChanged"]
 N0["L756 if"]
 M -->|포함| N0
 N1["L757 else"]
 M -->|포함| N1
 N2["L757 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Ancestor` · L760–768

[Drilling.UI/Views/CManualInspectionView.xaml.cs:760–768](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L760-L768)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | T? Drilling.UI.Views.CManualInspectionView.Ancestor<T>(DependencyObject?) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | T? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| node | DependencyObject? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 765 | ContentOperations.GetParent | unresolved | None |
| 765 | VisualTreeHelper.GetParent | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 762 | for | 초기화·조건·증감이 있는 반복입니다: for (; node is not null; ) |
| 764 | if | 조건에 따라 분기합니다: if (node is T match) |
| 764 | return | 호출자에게 값 또는 제어를 반환합니다: return match; |
| 765 | assignment | 값을 대상에 대입합니다: node = node is ContentElement content ? ContentOperations.GetParent(content) ?? (content as FrameworkContentElement)?.Parent : VisualTreeHelper.GetParent(node) |
| 765 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ContentOperations.GetParent(content) |
| 765 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: VisualTreeHelper.GetParent(node) |
| 765 | conditional-expression | 조건에 따라 결과식을 선택합니다: node is ContentElement content ? ContentOperations.GetParent(content) ?? (content as FrameworkContentElement)?.Parent : VisualTreeHelper.GetParent(node) |
| 767 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Ancestor"]
 N0["L762 for"]
 M -->|포함| N0
 N1["L764 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResultGrid_LeftButtonDown` · L769–776

[Drilling.UI/Views/CManualInspectionView.xaml.cs:769–776](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L769-L776)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.ResultGrid_LeftButtonDown(object, MouseButtonEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | MouseButtonEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 771 | Ancestor<CheckBox> | candidate | OverloadResolutionFailure |
| 772 | Ancestor<DataGridRow> | candidate | OverloadResolutionFailure |
| 773 | ChangeSelection | resolved | void Drilling.UI.Views.CManualInspectionView.ChangeSelection(Drilling.UI.Views.CManualInspectionSelectionEventArgs) · Drilling.UI/Views/CManualInspectionView.xaml.cs:731 |
| 773 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 774 | Keyboard.Modifiers.HasFlag | unresolved | None |
| 775 | ChangeSelection | resolved | void Drilling.UI.Views.CManualInspectionView.ChangeSelection(Drilling.UI.Views.CManualInspectionSelectionEventArgs) · Drilling.UI/Views/CManualInspectionView.xaml.cs:731 |
| 775 | new | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 771 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ancestor<CheckBox>(e.OriginalSource as DependencyObject) |
| 771 | if | 조건에 따라 분기합니다: if (Ancestor<CheckBox>(e.OriginalSource as DependencyObject) is not null) |
| 771 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 772 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ancestor<DataGridRow>(e.OriginalSource as DependencyObject) |
| 772 | if | 조건에 따라 분기합니다: if (row is null) |
| 772 | local-declaration | 지역 변수를 선언합니다: var row = Ancestor<DataGridRow>(e.OriginalSource as DependencyObject)?.Item as GridRow; |
| 772 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 772 | variable-initializer | 변수의 초기값을 지정합니다: row = Ancestor<DataGridRow>(e.OriginalSource as DependencyObject)?.Item as GridRow |
| 773 | assignment | 값을 대상에 대입합니다: e.Handled = true |
| 773 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ChangeSelection(new([], row.Point.Key, true)) |
| 773 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new([], row.Point.Key, true) |
| 773 | if | 조건에 따라 분기합니다: if (row.Point.IsMasked) |
| 773 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 774 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Keyboard.Modifiers.HasFlag(ModifierKeys.Control) |
| 774 | local-declaration | 지역 변수를 선언합니다: var ctrl = Keyboard.Modifiers.HasFlag(ModifierKeys.Control); |
| 774 | variable-initializer | 변수의 초기값을 지정합니다: ctrl = Keyboard.Modifiers.HasFlag(ModifierKeys.Control) |
| 775 | assignment | 값을 대상에 대입합니다: e.Handled = true |
| 775 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ChangeSelection(new([row.Point.Key], row.Point.Key, ctrl, ctrl)) |
| 775 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new([row.Point.Key], row.Point.Key, ctrl, ctrl) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ResultGrid_LeftButtonDown"]
 N0["L771 if"]
 M -->|포함| N0
 N1["L772 if"]
 M -->|포함| N1
 N2["L773 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResultGrid_RightButtonDown` · L777–783

[Drilling.UI/Views/CManualInspectionView.xaml.cs:777–783](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L777-L783)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.ResultGrid_RightButtonDown(object, MouseButtonEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | MouseButtonEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 779 | Ancestor<DataGridRow> | candidate | OverloadResolutionFailure |
| 780 | ChangeSelection | resolved | void Drilling.UI.Views.CManualInspectionView.ChangeSelection(Drilling.UI.Views.CManualInspectionSelectionEventArgs) · Drilling.UI/Views/CManualInspectionView.xaml.cs:731 |
| 780 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 781 | ChangeSelection | resolved | void Drilling.UI.Views.CManualInspectionView.ChangeSelection(Drilling.UI.Views.CManualInspectionSelectionEventArgs) · Drilling.UI/Views/CManualInspectionView.xaml.cs:731 |
| 781 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 781 | _selected.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 781 | _selected.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 782 | PositionMap.ShowOperationMenu | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 779 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ancestor<DataGridRow>(e.OriginalSource as DependencyObject) |
| 779 | if | 조건에 따라 분기합니다: if (row is null) |
| 779 | local-declaration | 지역 변수를 선언합니다: var row = Ancestor<DataGridRow>(e.OriginalSource as DependencyObject)?.Item as GridRow; |
| 779 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 779 | variable-initializer | 변수의 초기값을 지정합니다: row = Ancestor<DataGridRow>(e.OriginalSource as DependencyObject)?.Item as GridRow |
| 780 | assignment | 값을 대상에 대입합니다: e.Handled = true |
| 780 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ChangeSelection(new([], row.Point.Key, true)) |
| 780 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new([], row.Point.Key, true) |
| 780 | if | 조건에 따라 분기합니다: if (row.Point.IsMasked) |
| 780 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 781 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ChangeSelection(new(_selected.Contains(row.Point.Key) ? [] : [row.Point.Key], row.Point.Key, _selected.Contains(row.Point.Key))) |
| 781 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(_selected.Contains(row.Point.Key) ? [] : [row.Point.Key], row.Point.Key, _selected.Contains(row.Point.Key)) |
| 781 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Contains(row.Point.Key) |
| 781 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Contains(row.Point.Key) |
| 781 | conditional-expression | 조건에 따라 결과식을 선택합니다: _selected.Contains(row.Point.Key) ? [] : [row.Point.Key] |
| 782 | assignment | 값을 대상에 대입합니다: e.Handled = true |
| 782 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PositionMap.ShowOperationMenu() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ResultGrid_RightButtonDown"]
 N0["L779 if"]
 M -->|포함| N0
 N1["L780 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResultGrid_SelectionChanged` · L784–789

[Drilling.UI/Views/CManualInspectionView.xaml.cs:784–789](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L784-L789)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.ResultGrid_SelectionChanged(object, SelectionChangedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | SelectionChangedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 787 | Keyboard.IsKeyDown | unresolved | None |
| 787 | Keyboard.IsKeyDown | unresolved | None |
| 788 | ChangeSelection | resolved | void Drilling.UI.Views.CManualInspectionView.ChangeSelection(Drilling.UI.Views.CManualInspectionSelectionEventArgs) · Drilling.UI/Views/CManualInspectionView.xaml.cs:731 |
| 788 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 786 | if | 조건에 따라 분기합니다: if (!_updating && ResultGrid.SelectedItem is GridRow selected && !selected.Point.IsMasked && (Keyboard.IsKeyDown(Key.Up) &#124;&#124; Keyboard.IsKeyDown(Key.Down))) |
| 787 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Keyboard.IsKeyDown(Key.Up) |
| 787 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Keyboard.IsKeyDown(Key.Down) |
| 788 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ChangeSelection(new([selected.Point.Key], selected.Point.Key)) |
| 788 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new([selected.Point.Key], selected.Point.Key) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ResultGrid_SelectionChanged"]
 N0["L786 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Filter_Changed` · L791–796

[Drilling.UI/Views/CManualInspectionView.xaml.cs:791–796](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L791-L796)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.Filter_Changed(object, SelectionChangedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | SelectionChangedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 794 | int.Parse | resolved | int int.Parse(string, System.IFormatProvider?) |
| 794 | Value | candidate | OverloadResolutionFailure |
| 794 | int.Parse | resolved | int int.Parse(string, System.IFormatProvider?) |
| 794 | Value | candidate | OverloadResolutionFailure |
| 795 | Value | candidate | OverloadResolutionFailure |
| 795 | Value | candidate | OverloadResolutionFailure |
| 795 | Value | candidate | OverloadResolutionFailure |
| 795 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionView.Refresh() · Drilling.UI/Views/CManualInspectionView.xaml.cs:292 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 793 | if | 조건에 따라 분기합니다: if (_updating) |
| 793 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 794 | assignment | 값을 대상에 대입합니다: _cell = int.Parse(Value(CellFilter, "0"), CultureInfo.InvariantCulture) |
| 794 | assignment | 값을 대상에 대입합니다: _head = int.Parse(Value(HeadFilter, "0"), CultureInfo.InvariantCulture) |
| 794 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.Parse(Value(CellFilter, "0"), CultureInfo.InvariantCulture) |
| 794 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Value(CellFilter, "0") |
| 794 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.Parse(Value(HeadFilter, "0"), CultureInfo.InvariantCulture) |
| 794 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Value(HeadFilter, "0") |
| 795 | assignment | 값을 대상에 대입합니다: _judge = Value(JudgeFilter, "ALL") |
| 795 | assignment | 값을 대상에 대입합니다: _source = Value(SourceFilter, "ALL") |
| 795 | assignment | 값을 대상에 대입합니다: _sort = Value(SortFilter, "shot") |
| 795 | assignment | 값을 대상에 대입합니다: _page = 0 |
| 795 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Value(JudgeFilter, "ALL") |
| 795 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Value(SourceFilter, "ALL") |
| 795 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Value(SortFilter, "shot") |
| 795 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Filter_Changed"]
 N0["L793 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Search_Changed` · L797–797

[Drilling.UI/Views/CManualInspectionView.xaml.cs:797–797](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L797-L797)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.Search_Changed(object, TextChangedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | TextChangedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 797 | SearchBox.Text.Trim | unresolved | None |
| 797 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionView.Refresh() · Drilling.UI/Views/CManualInspectionView.xaml.cs:292 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 797 | assignment | 값을 대상에 대입합니다: _query = SearchBox.Text.Trim() |
| 797 | assignment | 값을 대상에 대입합니다: _page = 0 |
| 797 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SearchBox.Text.Trim() |
| 797 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 797 | if | 조건에 따라 분기합니다: if (_updating) |
| 797 | return | 호출자에게 값 또는 제어를 반환합니다: return; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Search_Changed"]
 N0["L797 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResetFilters_Click` · L798–798

[Drilling.UI/Views/CManualInspectionView.xaml.cs:798–798](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L798-L798)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.ResetFilters_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 798 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionView.Refresh() · Drilling.UI/Views/CManualInspectionView.xaml.cs:292 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 798 | assignment | 값을 대상에 대입합니다: _head = 0 |
| 798 | assignment | 값을 대상에 대입합니다: _judge = _source = "ALL" |
| 798 | assignment | 값을 대상에 대입합니다: _source = "ALL" |
| 798 | assignment | 값을 대상에 대입합니다: _query = "" |
| 798 | assignment | 값을 대상에 대입합니다: _page = 0 |
| 798 | assignment | 값을 대상에 대입합니다: _updating = true |
| 798 | assignment | 값을 대상에 대입합니다: SearchBox.Text = "" |
| 798 | assignment | 값을 대상에 대입합니다: _updating = false |
| 798 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Scatter_Changed` · L801–802

[Drilling.UI/Views/CManualInspectionView.xaml.cs:801–802](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L801-L802)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.Scatter_Changed(object, SelectionChangedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | SelectionChangedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 802 | Value | candidate | OverloadResolutionFailure |
| 802 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionView.Refresh() · Drilling.UI/Views/CManualInspectionView.xaml.cs:292 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 802 | assignment | 값을 대상에 대입합니다: _scatterOriginal=Value(ScatterDataCombo,"WORKING")=="ORIGINAL" |
| 802 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Value(ScatterDataCombo,"WORKING") |
| 802 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 802 | if | 조건에 따라 분기합니다: if (_updating) |
| 802 | return | 호출자에게 값 또는 제어를 반환합니다: return; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Scatter_Changed"]
 N0["L802 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ScatterScope_Click` · L804–809

[Drilling.UI/Views/CManualInspectionView.xaml.cs:804–809](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L804-L809)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.ScatterScope_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 808 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionView.Refresh() · Drilling.UI/Views/CManualInspectionView.xaml.cs:292 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 806 | assignment | 값을 대상에 대입합니다: _scatterScope = ((Button)sender).Tag as string ?? "CELL" |
| 807 | assignment | 값을 대상에 대입합니다: _scatterFollowSelection = true |
| 807 | if | 조건에 따라 분기합니다: if (_scatterScope == "CELLS") |
| 808 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ScatterScope_Click"]
 N0["L807 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetMapCellScope` · L810–817

[Drilling.UI/Views/CManualInspectionView.xaml.cs:810–817](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L810-L817)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.SetMapCellScope(int) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cell | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:148–148](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L148-L148) | SetMapCellScope | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 812 | _cellChoices.Contains | resolved | bool System.ReadOnlySpan<int>.Contains<int>(int) |
| 814 | _points.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.TryGetValue(string, out Drilling.UI.Views.CManualInspectionUiPoint) |
| 816 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionView.Refresh() · Drilling.UI/Views/CManualInspectionView.xaml.cs:292 |
| 816 | PositionMap.ResetView | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 812 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellChoices.Contains(cell) |
| 812 | if | 조건에 따라 분기합니다: if (cell != 0 && !_cellChoices.Contains(cell)) |
| 812 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 813 | assignment | 값을 대상에 대입합니다: _cell = cell |
| 813 | assignment | 값을 대상에 대입합니다: _head = 0 |
| 813 | assignment | 값을 대상에 대입합니다: _judge = _source = "ALL" |
| 813 | assignment | 값을 대상에 대입합니다: _source = "ALL" |
| 813 | assignment | 값을 대상에 대입합니다: _query = "" |
| 813 | assignment | 값을 대상에 대입합니다: _page = 0 |
| 814 | assignment | 값을 대상에 대입합니다: _focusKey = null |
| 814 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _points.TryGetValue(_focusKey, out var focus) |
| 814 | if | 조건에 따라 분기합니다: if (_focusKey is not null && _points.TryGetValue(_focusKey, out var focus) && cell != 0 && focus.CellNo != cell) |
| 815 | assignment | 값을 대상에 대입합니다: _updating = true |
| 815 | assignment | 값을 대상에 대입합니다: SearchBox.Text = "" |
| 815 | assignment | 값을 대상에 대입합니다: _updating = false |
| 816 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 816 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PositionMap.ResetView() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetMapCellScope"]
 N0["L812 if"]
 M -->|포함| N0
 N1["L814 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LocateCurrent_Click` · L818–836

[Drilling.UI/Views/CManualInspectionView.xaml.cs:818–836](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L818-L836)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.LocateCurrent_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 823 | Execute | resolved | System.Threading.Tasks.Task<bool> Drilling.UI.Views.CManualInspectionView.Execute(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest?) · Drilling.UI/Views/CManualInspectionView.xaml.cs:969 |
| 824 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 827 | ShowMessage | resolved | void Drilling.UI.Views.CManualInspectionView.ShowMessage(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1311 |
| 828 | _points.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.TryGetValue(string, out Drilling.UI.Views.CManualInspectionUiPoint) |
| 829 | ShowMessage | resolved | void Drilling.UI.Views.CManualInspectionView.ShowMessage(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1311 |
| 831 | _selected.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 831 | _selected.Add | resolved | bool System.Collections.Generic.HashSet<string>.Add(string) |
| 833 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionView.Refresh() · Drilling.UI/Views/CManualInspectionView.xaml.cs:292 |
| 834 | PositionMap.LocatePoint | unresolved | None |
| 835 | ShowMessage | resolved | void Drilling.UI.Views.CManualInspectionView.ShowMessage(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1311 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 820 | if | 조건에 따라 분기합니다: if (_controller is null &#124;&#124; Busy) |
| 820 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 821 | local-declaration | 지역 변수를 선언합니다: var controller=_controller; |
| 821 | variable-initializer | 변수의 초기값을 지정합니다: controller=_controller |
| 822 | local-declaration | 지역 변수를 선언합니다: var before=controller.Snapshot; |
| 822 | variable-initializer | 변수의 초기값을 지정합니다: before=controller.Snapshot |
| 823 | await | 비동기 완료를 기다립니다: await Execute(EN_MANUAL_INSPECTION_UI_ACTION.LocateCurrentPosition) |
| 823 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Execute(EN_MANUAL_INSPECTION_UI_ACTION.LocateCurrentPosition) |
| 823 | if | 조건에 따라 분기합니다: if (!await Execute(EN_MANUAL_INSPECTION_UI_ACTION.LocateCurrentPosition)) |
| 823 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 824 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(controller,_controller) |
| 824 | if | 조건에 따라 분기합니다: if (!ReferenceEquals(controller,_controller)) |
| 824 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 825 | local-declaration | 지역 변수를 선언합니다: var after=controller.Snapshot; |
| 825 | variable-initializer | 변수의 초기값을 지정합니다: after=controller.Snapshot |
| 826 | if | 조건에 따라 분기합니다: if (after.RecipeId!=before.RecipeId &#124;&#124; after.RunId!=before.RunId &#124;&#124; after.CoordinateSignature!=before.CoordinateSignature) |
| 827 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowMessage("위치를 확인하는 동안 작업 기준이 바뀌었습니다. 다시 찾으세요.") |
| 827 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 828 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _points.TryGetValue(key,out var point) |
| 828 | if | 조건에 따라 분기합니다: if (after.CurrentPositionPointKey is not { } key &#124;&#124; !_points.TryGetValue(key,out var point)) |
| 829 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowMessage("현재 좌표와 일치하는 측정점이 없습니다. 최근 점을 대신 표시하지 않습니다.") |
| 829 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 830 | assignment | 값을 대상에 대입합니다: _cell=point.CellNo |
| 830 | assignment | 값을 대상에 대입합니다: _head=0 |
| 830 | assignment | 값을 대상에 대입합니다: _judge=_source="ALL" |
| 830 | assignment | 값을 대상에 대입합니다: _source="ALL" |
| 830 | assignment | 값을 대상에 대입합니다: _query="" |
| 830 | assignment | 값을 대상에 대입합니다: _page=0 |
| 831 | assignment | 값을 대상에 대입합니다: _focusKey=key |
| 831 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Clear() |
| 831 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Add(key) |
| 831 | if | 조건에 따라 분기합니다: if (!point.IsMasked) |
| 832 | assignment | 값을 대상에 대입합니다: _updating=true |
| 832 | assignment | 값을 대상에 대입합니다: SearchBox.Text="" |
| 832 | assignment | 값을 대상에 대입합니다: _updating=false |
| 833 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 834 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PositionMap.LocatePoint(key) |
| 834 | if | 조건에 따라 분기합니다: if (PositionMap.LocatePoint(key)) |
| 835 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowMessage($"현 위치 · Cell {point.CellNo} / Shot {point.ShotNo} / Beam {point.BeamNo} · 설비 이동 없음") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["LocateCurrent_Click"]
 N0["L820 if"]
 M -->|포함| N0
 N1["L823 if"]
 M -->|포함| N1
 N2["L824 if"]
 M -->|포함| N2
 N3["L826 if"]
 M -->|포함| N3
 N4["L828 if"]
 M -->|포함| N4
 N5["L831 if"]
 M -->|포함| N5
 N6["L834 if"]
 M -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshScatterAxis` · L837–843

[Drilling.UI/Views/CManualInspectionView.xaml.cs:837–843](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L837-L843)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.RefreshScatterAxis() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:158–158](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L158-L158) | RefreshScatterAxis | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:676–676](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L676-L676) | RefreshScatterAxis | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 841 | FindResource | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 839 | if | 조건에 따라 분기합니다: if (!IsInitialized) |
| 839 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 840 | assignment | 값을 대상에 대입합니다: ScatterAxisText.Text = (ScatterPlot.IsAutoScale ? "Auto · " : "고정 · ") + ScatterPlot.RangeText + " · X/Y 동일 축척 · 더블클릭 Auto 맞춤" |
| 840 | conditional-expression | 조건에 따라 결과식을 선택합니다: ScatterPlot.IsAutoScale ? "Auto · " : "고정 · " |
| 841 | assignment | 값을 대상에 대입합니다: ScatterAutoButton.Style = (Style)FindResource(ScatterPlot.IsAutoScale ? "ManualPrimaryButton" : "ManualButton") |
| 841 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FindResource(ScatterPlot.IsAutoScale ? "ManualPrimaryButton" : "ManualButton") |
| 841 | conditional-expression | 조건에 따라 결과식을 선택합니다: ScatterPlot.IsAutoScale ? "ManualPrimaryButton" : "ManualButton" |
| 842 | assignment | 값을 대상에 대입합니다: ScatterFitButton.Content = $"{ScatterPlot.Zoom * 100:0}% · 맞춤" |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RefreshScatterAxis"]
 N0["L839 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ScatterAuto_Click` · L844–844

[Drilling.UI/Views/CManualInspectionView.xaml.cs:844–844](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L844-L844)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.ScatterAuto_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 844 | ScatterPlot.ResetView | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 844 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ScatterPlot.ResetView() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ScatterZoomIn_Click` · L845–845

[Drilling.UI/Views/CManualInspectionView.xaml.cs:845–845](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L845-L845)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.ScatterZoomIn_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 845 | ScatterPlot.ZoomAt | unresolved | None |
| 845 | new Point | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 845 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ScatterPlot.ZoomAt(1.25, new Point(ScatterPlot.ActualWidth / 2, ScatterPlot.ActualHeight / 2)) |
| 845 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(ScatterPlot.ActualWidth / 2, ScatterPlot.ActualHeight / 2) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ScatterZoomOut_Click` · L846–846

[Drilling.UI/Views/CManualInspectionView.xaml.cs:846–846](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L846-L846)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.ScatterZoomOut_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 846 | ScatterPlot.ZoomAt | unresolved | None |
| 846 | new Point | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 846 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ScatterPlot.ZoomAt(0.8, new Point(ScatterPlot.ActualWidth / 2, ScatterPlot.ActualHeight / 2)) |
| 846 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(ScatterPlot.ActualWidth / 2, ScatterPlot.ActualHeight / 2) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ScatterRangeApply_Click` · L847–853

[Drilling.UI/Views/CManualInspectionView.xaml.cs:847–853](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L847-L853)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.ScatterRangeApply_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 849 | double.TryParse | candidate | OverloadResolutionFailure |
| 849 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 850 | ShowMessage | resolved | void Drilling.UI.Views.CManualInspectionView.ShowMessage(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1311 |
| 851 | ScatterPlot.SetFixedHalfRange | unresolved | None |
| 852 | ShowMessage | resolved | void Drilling.UI.Views.CManualInspectionView.ShowMessage(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1311 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 849 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(ScatterRangeInput.Text, NumberStyles.Float, CultureInfo.InvariantCulture, out var range) |
| 849 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(range) |
| 849 | if | 조건에 따라 분기합니다: if (!double.TryParse(ScatterRangeInput.Text, NumberStyles.Float, CultureInfo.InvariantCulture, out var range) &#124;&#124; !double.IsFinite(range) &#124;&#124; range <= 0) |
| 850 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowMessage("산포도 ±범위는 0보다 큰 유한 숫자(µm)로 입력하세요.") |
| 850 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 851 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ScatterPlot.SetFixedHalfRange(range) |
| 851 | try | 예외 처리 범위입니다: try |
| 852 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowMessage(error.Message) |
| 852 | catch | 지정 예외를 처리합니다: catch (ArgumentException error) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ScatterRangeApply_Click"]
 N0["L849 if"]
 M -->|포함| N0
 N1["L851 try"]
 M -->|포함| N1
 N2["L852 catch"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ScatterRange_KeyDown` · L854–857

[Drilling.UI/Views/CManualInspectionView.xaml.cs:854–857](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L854-L857)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.ScatterRange_KeyDown(object, KeyEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | KeyEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 856 | ScatterRangeApply_Click | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 856 | assignment | 값을 대상에 대입합니다: e.Handled = true |
| 856 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ScatterRangeApply_Click(sender, e) |
| 856 | if | 조건에 따라 분기합니다: if (e.Key == Key.Enter) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ScatterRange_KeyDown"]
 N0["L856 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SelectNg_Click` · L858–858

[Drilling.UI/Views/CManualInspectionView.xaml.cs:858–858](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L858-L858)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.SelectNg_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:870–870](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L870-L870) | SelectNg_Click | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 858 | ChangeSelection | resolved | void Drilling.UI.Views.CManualInspectionView.ChangeSelection(Drilling.UI.Views.CManualInspectionSelectionEventArgs) · Drilling.UI/Views/CManualInspectionView.xaml.cs:731 |
| 858 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 858 | _filtered.Where(p => !p.IsMasked && p.WorkingJudge == "NG").Select(p => p.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 858 | _filtered.Where(p => !p.IsMasked && p.WorkingJudge == "NG").Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 858 | _filtered.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 858 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ChangeSelection(new(_filtered.Where(p => !p.IsMasked && p.WorkingJudge == "NG").Select(p => p.Key).ToArray(), null)) |
| 858 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(_filtered.Where(p => !p.IsMasked && p.WorkingJudge == "NG").Select(p => p.Key).ToArray(), null) |
| 858 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _filtered.Where(p => !p.IsMasked && p.WorkingJudge == "NG").Select(p => p.Key).ToArray() |
| 858 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _filtered.Where(p => !p.IsMasked && p.WorkingJudge == "NG").Select(p => p.Key) |
| 858 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _filtered.Where(p => !p.IsMasked && p.WorkingJudge == "NG") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SelectAll_Click` · L859–859

[Drilling.UI/Views/CManualInspectionView.xaml.cs:859–859](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L859-L859)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.SelectAll_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:870–870](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L870-L870) | SelectAll_Click | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 859 | ChangeSelection | resolved | void Drilling.UI.Views.CManualInspectionView.ChangeSelection(Drilling.UI.Views.CManualInspectionSelectionEventArgs) · Drilling.UI/Views/CManualInspectionView.xaml.cs:731 |
| 859 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 859 | _filtered.Where(p => !p.IsMasked).Select(p => p.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 859 | _filtered.Where(p => !p.IsMasked).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 859 | _filtered.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 859 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ChangeSelection(new(_filtered.Where(p => !p.IsMasked).Select(p => p.Key).ToArray(), null)) |
| 859 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(_filtered.Where(p => !p.IsMasked).Select(p => p.Key).ToArray(), null) |
| 859 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _filtered.Where(p => !p.IsMasked).Select(p => p.Key).ToArray() |
| 859 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _filtered.Where(p => !p.IsMasked).Select(p => p.Key) |
| 859 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _filtered.Where(p => !p.IsMasked) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ClearSelection_Click` · L860–860

[Drilling.UI/Views/CManualInspectionView.xaml.cs:860–860](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L860-L860)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.ClearSelection_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:870–870](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L870-L870) | ClearSelection_Click | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 860 | _selected.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 860 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionView.Refresh() · Drilling.UI/Views/CManualInspectionView.xaml.cs:292 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 860 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Clear() |
| 860 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PreviousPage_Click` · L861–861

[Drilling.UI/Views/CManualInspectionView.xaml.cs:861–861](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L861-L861)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.PreviousPage_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 861 | Math.Max | resolved | int System.Math.Max(int, int) |
| 861 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionView.Refresh() · Drilling.UI/Views/CManualInspectionView.xaml.cs:292 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 861 | assignment | 값을 대상에 대입합니다: _page = Math.Max(0, _page - 1) |
| 861 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, _page - 1) |
| 861 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NextPage_Click` · L862–862

[Drilling.UI/Views/CManualInspectionView.xaml.cs:862–862](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L862-L862)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.NextPage_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 862 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionView.Refresh() · Drilling.UI/Views/CManualInspectionView.xaml.cs:292 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 862 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ZoomIn_Click` · L863–863

[Drilling.UI/Views/CManualInspectionView.xaml.cs:863–863](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L863-L863)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.ZoomIn_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 863 | PositionMap.ZoomAt | unresolved | None |
| 863 | new Point | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 863 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PositionMap.ZoomAt(1.25, new Point(PositionMap.ActualWidth / 2, PositionMap.ActualHeight / 2)) |
| 863 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(PositionMap.ActualWidth / 2, PositionMap.ActualHeight / 2) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ZoomOut_Click` · L864–864

[Drilling.UI/Views/CManualInspectionView.xaml.cs:864–864](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L864-L864)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.ZoomOut_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 864 | PositionMap.ZoomAt | unresolved | None |
| 864 | new Point | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 864 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PositionMap.ZoomAt(0.8, new Point(PositionMap.ActualWidth / 2, PositionMap.ActualHeight / 2)) |
| 864 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(PositionMap.ActualWidth / 2, PositionMap.ActualHeight / 2) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ZoomReset_Click` · L865–865

[Drilling.UI/Views/CManualInspectionView.xaml.cs:865–865](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L865-L865)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.ZoomReset_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 865 | PositionMap.ResetView | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 865 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PositionMap.ResetView() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SelectionTools_Click` · L866–873

[Drilling.UI/Views/CManualInspectionView.xaml.cs:866–873](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L866-L873)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.SelectionTools_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 868 | NewMenu | resolved | ContextMenu Drilling.UI.Views.CManualInspectionView.NewMenu(Button) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1279 |
| 870 | SelectAll_Click | resolved | void Drilling.UI.Views.CManualInspectionView.SelectAll_Click(object, RoutedEventArgs) · Drilling.UI/Views/CManualInspectionView.xaml.cs:859 |
| 870 | SelectNg_Click | resolved | void Drilling.UI.Views.CManualInspectionView.SelectNg_Click(object, RoutedEventArgs) · Drilling.UI/Views/CManualInspectionView.xaml.cs:858 |
| 870 | ClearSelection_Click | resolved | void Drilling.UI.Views.CManualInspectionView.ClearSelection_Click(object, RoutedEventArgs) · Drilling.UI/Views/CManualInspectionView.xaml.cs:860 |
| 871 | new MenuItem | unresolved | None |
| 871 | action | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |
| 871 | menu.Items.Add | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 868 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NewMenu((Button)sender) |
| 868 | local-declaration | 지역 변수를 선언합니다: var menu = NewMenu((Button)sender); |
| 868 | variable-initializer | 변수의 초기값을 지정합니다: menu = NewMenu((Button)sender) |
| 869 | foreach | 컬렉션 요소를 순회합니다: foreach (var (label, action) in new (string, Action)[] { ("보이는 점 전체 선택", () => SelectAll_Click(sender,e)), ("보이는 NG만 선택", () => SelectNg_Click(sender,e)), ("선택 해제", () => ClearSelection_Click(sender,e)) }) { var item = new MenuIte |
| 870 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectAll_Click(sender,e) |
| 870 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectNg_Click(sender,e) |
| 870 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearSelection_Click(sender,e) |
| 871 | assignment | 값을 대상에 대입합니다: Header = label |
| 871 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new MenuItem { Header = label } |
| 871 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: action() |
| 871 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.Add(item) |
| 871 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: item.Click += (_, _) => action() |
| 871 | local-declaration | 지역 변수를 선언합니다: var item = new MenuItem { Header = label }; |
| 871 | variable-initializer | 변수의 초기값을 지정합니다: item = new MenuItem { Header = label } |
| 872 | assignment | 값을 대상에 대입합니다: ((Button)sender).ContextMenu = menu |
| 872 | assignment | 값을 대상에 대입합니다: menu.IsOpen = true |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SelectionTools_Click"]
 N0["L869 foreach"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetReference_Click` · L874–878

[Drilling.UI/Views/CManualInspectionView.xaml.cs:874–878](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L874-L878)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.SetReference_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 876 | ShowMessage | resolved | void Drilling.UI.Views.CManualInspectionView.ShowMessage(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1311 |
| 877 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionView.Refresh() · Drilling.UI/Views/CManualInspectionView.xaml.cs:292 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 876 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowMessage("대표점으로 지정할 위치를 선택하세요.") |
| 876 | if | 조건에 따라 분기합니다: if (Busy &#124;&#124; FocusPoint?.CanBeReference != true) |
| 876 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 877 | assignment | 값을 대상에 대입합니다: _representativeKey=FocusPoint.Key |
| 877 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetReference_Click"]
 N0["L876 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ClearReference_Click` · L880–880

[Drilling.UI/Views/CManualInspectionView.xaml.cs:880–880](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L880-L880)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.ClearReference_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 880 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionView.Refresh() · Drilling.UI/Views/CManualInspectionView.xaml.cs:292 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 880 | assignment | 값을 대상에 대입합니다: _representativeKey = null |
| 880 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CellBulkCount` · L882–883

[Drilling.UI/Views/CManualInspectionView.xaml.cs:882–883](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L882-L883)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionView.CellBulkCount(Drilling.UI.Views.CManualInspectionUiSnapshot, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| snapshot | Drilling.UI.Views.CManualInspectionUiSnapshot | None | False /  |
| cell | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:896–896](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L896-L896) | CellBulkCount | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:999–999](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L999-L999) | CellBulkCount | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 883 | snapshot.CellBulkEligibleCounts.GetValueOrDefault | resolved | int System.Collections.Generic.IReadOnlyDictionary<int, int>.GetValueOrDefault<int, int>(int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 883 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.CellBulkEligibleCounts.GetValueOrDefault(cell) |
| 883 | conditional-expression | 조건에 따라 결과식을 선택합니다: cell>0?snapshot.CellBulkEligibleCounts.GetValueOrDefault(cell):0 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CellBulkSummary` · L884–885

[Drilling.UI/Views/CManualInspectionView.xaml.cs:884–885](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L884-L885)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionView.CellBulkSummary(Drilling.UI.Views.CManualInspectionUiSnapshot, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| snapshot | Drilling.UI.Views.CManualInspectionUiSnapshot | None | False /  |
| cell | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:895–895](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L895-L895) | CellBulkSummary | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 885 | snapshot.CellBulkSummaryTexts.GetValueOrDefault | resolved | string? System.Collections.Generic.IReadOnlyDictionary<int, string>.GetValueOrDefault<int, string>(int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 885 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.CellBulkSummaryTexts.GetValueOrDefault(cell) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BulkCells` · L886–888

[Drilling.UI/Views/CManualInspectionView.xaml.cs:886–888](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L886-L888)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int[] Drilling.UI.Views.CManualInspectionView.BulkCells() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int[] |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:585–585](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L585-L585) | BulkCells | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:892–892](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L892-L892) | BulkCells | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:903–903](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L903-L903) | BulkCells | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 886 | _selected .Select(key=>_points.GetValueOrDefault(key)).OfType<CManualInspectionUiPoint>() .Where(point=>!point.IsMasked && point.CellNo>0).Select(point=>point.CellNo).Distinct().Order().ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 886 | _selected .Select(key=>_points.GetValueOrDefault(key)).OfType<CManualInspectionUiPoint>() .Where(point=>!point.IsMasked && point.CellNo>0).Select(point=>point.CellNo).Distinct().Order | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.Order<int>() |
| 886 | _selected .Select(key=>_points.GetValueOrDefault(key)).OfType<CManualInspectionUiPoint>() .Where(point=>!point.IsMasked && point.CellNo>0).Select(point=>point.CellNo).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 886 | _selected .Select(key=>_points.GetValueOrDefault(key)).OfType<CManualInspectionUiPoint>() .Where(point=>!point.IsMasked && point.CellNo>0).Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 886 | _selected .Select(key=>_points.GetValueOrDefault(key)).OfType<CManualInspectionUiPoint>() .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 886 | _selected .Select(key=>_points.GetValueOrDefault(key)).OfType<CManualInspectionUiPoint> | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.IEnumerable.OfType<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 886 | _selected .Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint?> System.Collections.Generic.IEnumerable<string>.Select<string, Drilling.UI.Views.CManualInspectionUiPoint?>(System.Func<string, Drilling.UI.Views.CManualInspectionUiPoint?>) |
| 887 | _points.GetValueOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiPoint? System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.GetValueOrDefault<string, Drilling.UI.Views.CManualInspectionUiPoint>(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 886 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected .Select(key=>_points.GetValueOrDefault(key)).OfType<CManualInspectionUiPoint>() |
| 886 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected .Select(key=>_points.GetValueOrDefault(key)) |
| 886 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected .Select(key=>_points.GetValueOrDefault(key)).OfType<CManualInspectionUiPoint>() .Where(point=>!point.IsMasked && point.CellNo>0).Select(point=>point.CellNo).Distinct().Order().ToArray() |
| 886 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected .Select(key=>_points.GetValueOrDefault(key)).OfType<CManualInspectionUiPoint>() .Where(point=>!point.IsMasked && point.CellNo>0).Select(point=>point.CellNo).Distinct().Order() |
| 886 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected .Select(key=>_points.GetValueOrDefault(key)).OfType<CManualInspectionUiPoint>() .Where(point=>!point.IsMasked && point.CellNo>0).Select(point=>point.CellNo).Distinct() |
| 886 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected .Select(key=>_points.GetValueOrDefault(key)).OfType<CManualInspectionUiPoint>() .Where(point=>!point.IsMasked && point.CellNo>0).Select(point=>point.CellNo) |
| 886 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected .Select(key=>_points.GetValueOrDefault(key)).OfType<CManualInspectionUiPoint>() .Where(point=>!point.IsMasked && point.CellNo>0) |
| 886 | conditional-expression | 조건에 따라 결과식을 선택합니다: _cell>0?[_cell]:_selected .Select(key=>_points.GetValueOrDefault(key)).OfType<CManualInspectionUiPoint>() .Where(point=>!point.IsMasked && point.CellNo>0).Select(point=>point.CellNo).Distinct().Order().ToArray() |
| 887 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _points.GetValueOrDefault(key) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PendingMatches` · L889–890

[Drilling.UI/Views/CManualInspectionView.xaml.cs:889–890](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L889-L890)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionView.PendingMatches(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IReadOnlyList<int>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| snapshot | Drilling.UI.Views.CManualInspectionUiSnapshot | None | False /  |
| cells | System.Collections.Generic.IReadOnlyList<int> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:586–586](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L586-L586) | PendingMatches | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:983–983](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L983-L983) | PendingMatches | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:998–998](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L998-L998) | PendingMatches | False |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BulkScopeMatches` · L891–892

[Drilling.UI/Views/CManualInspectionView.xaml.cs:891–892](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L891-L892)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionView.BulkScopeMatches(Drilling.UI.Views.CManualInspectionUiRequest) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| request | Drilling.UI.Views.CManualInspectionUiRequest | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:985–985](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L985-L985) | BulkScopeMatches | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:998–998](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L998-L998) | BulkScopeMatches | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 892 | request.CellNos.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<int>.SequenceEqual<int>(System.Collections.Generic.IEnumerable<int>) |
| 892 | BulkCells | resolved | int[] Drilling.UI.Views.CManualInspectionView.BulkCells() · Drilling.UI/Views/CManualInspectionView.xaml.cs:886 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 892 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.CellNos.SequenceEqual(BulkCells()) |
| 892 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BulkCells() |
| 892 | conditional-expression | 조건에 따라 결과식을 선택합니다: _cell>0?_cell:null |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BulkScopeText` · L893–893

[Drilling.UI/Views/CManualInspectionView.xaml.cs:893–893](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L893-L893)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionView.BulkScopeText(System.Collections.Generic.IReadOnlyList<int>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cells | System.Collections.Generic.IReadOnlyList<int> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:595–595](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L595-L595) | BulkScopeText | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1018–1018](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1018-L1018) | BulkScopeText | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 893 | string.Join | resolved | string string.Join<int>(string?, System.Collections.Generic.IEnumerable<int>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 893 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(", ",cells) |
| 893 | conditional-expression | 조건에 따라 결과식을 선택합니다: cells.Count==1?$"Cell {cells[0]}":$"선택 Cell {string.Join(", ",cells)}" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BulkSummary` · L894–896

[Drilling.UI/Views/CManualInspectionView.xaml.cs:894–896](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L894-L896)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionView.BulkSummary(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IReadOnlyList<int>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| snapshot | Drilling.UI.Views.CManualInspectionUiSnapshot | None | False /  |
| cells | System.Collections.Generic.IReadOnlyList<int> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:596–596](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L596-L596) | BulkSummary | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1003–1003](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1003-L1003) | BulkSummary | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1018–1018](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1018-L1018) | BulkSummary | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 895 | CellBulkSummary | resolved | string Drilling.UI.Views.CManualInspectionView.CellBulkSummary(Drilling.UI.Views.CManualInspectionUiSnapshot, int) · Drilling.UI/Views/CManualInspectionView.xaml.cs:884 |
| 896 | cells.Sum | resolved | int System.Collections.Generic.IEnumerable<int>.Sum<int>(System.Func<int, int>) |
| 896 | CellBulkCount | resolved | int Drilling.UI.Views.CManualInspectionView.CellBulkCount(Drilling.UI.Views.CManualInspectionUiSnapshot, int) · Drilling.UI/Views/CManualInspectionView.xaml.cs:882 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 895 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CellBulkSummary(snapshot,cells[0]) |
| 895 | conditional-expression | 조건에 따라 결과식을 선택합니다: cells.Count==0?"전체 Cell 보기 · 보정할 Cell의 측정점을 선택하세요.":cells.Count==1?CellBulkSummary(snapshot,cells[0]) :$"선택 {cells.Count} Cell · 보정 가능한 새 OK {cells.Sum(cell=>CellBulkCount(snapshot,cell)):N0}점" |
| 895 | conditional-expression | 조건에 따라 결과식을 선택합니다: cells.Count==1?CellBulkSummary(snapshot,cells[0]) :$"선택 {cells.Count} Cell · 보정 가능한 새 OK {cells.Sum(cell=>CellBulkCount(snapshot,cell)):N0}점" |
| 896 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Sum(cell=>CellBulkCount(snapshot,cell)) |
| 896 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CellBulkCount(snapshot,cell) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Request` · L898–911

[Drilling.UI/Views/CManualInspectionView.xaml.cs:898–911](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L898-L911)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiRequest Drilling.UI.Views.CManualInspectionView.Request(System.Collections.Generic.IEnumerable<string>?, long?) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiRequest |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| keys | System.Collections.Generic.IEnumerable<string>? | None | True / null |
| expectedVersion | long? | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:972–972](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L972-L972) | Request | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1067–1067](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1067-L1067) | Request | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1074–1074](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1074-L1074) | Request | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1091–1091](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1091-L1091) | Request | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1095–1095](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1095-L1095) | Request | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1137–1137](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1137-L1137) | Request | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1164–1164](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1164-L1164) | Request | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1189–1189](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1189-L1189) | Request | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1205–1205](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1205-L1205) | Request | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1211–1211](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1211-L1211) | Request | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1240–1240](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1240-L1240) | Request | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1272–1272](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1272-L1272) | Request | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1285–1285](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1285-L1285) | Request | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 898 | new | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:290 |
| 901 | (keys ?? _snapshot.Points.Where(p => _selected.Contains(p.Key)).Select(p => p.Key)).Distinct(StringComparer.Ordinal).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 901 | (keys ?? _snapshot.Points.Where(p => _selected.Contains(p.Key)).Select(p => p.Key)).Distinct | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Distinct<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 901 | _snapshot.Points.Where(p => _selected.Contains(p.Key)).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 901 | _snapshot.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 901 | _selected.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 903 | BulkCells | resolved | int[] Drilling.UI.Views.CManualInspectionView.BulkCells() · Drilling.UI/Views/CManualInspectionView.xaml.cs:886 |
| 905 | Value | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 898 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { ExpectedVersion = expectedVersion ?? _snapshot.Version, Keys = (keys ?? _snapshot.Points.Where(p => _selected.Contains(p.Key)).Select(p => p.Key)).Distinct(StringComparer.Ordinal).ToArray(), CurrentCellNo = _cell… |
| 900 | assignment | 값을 대상에 대입합니다: ExpectedVersion = expectedVersion ?? _snapshot.Version |
| 901 | assignment | 값을 대상에 대입합니다: Keys = (keys ?? _snapshot.Points.Where(p => _selected.Contains(p.Key)).Select(p => p.Key)).Distinct(StringComparer.Ordinal).ToArray() |
| 901 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (keys ?? _snapshot.Points.Where(p => _selected.Contains(p.Key)).Select(p => p.Key)).Distinct(StringComparer.Ordinal).ToArray() |
| 901 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (keys ?? _snapshot.Points.Where(p => _selected.Contains(p.Key)).Select(p => p.Key)).Distinct(StringComparer.Ordinal) |
| 901 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(p => _selected.Contains(p.Key)).Select(p => p.Key) |
| 901 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(p => _selected.Contains(p.Key)) |
| 901 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Contains(p.Key) |
| 902 | assignment | 값을 대상에 대입합니다: CurrentCellNo = _cell>0?_cell:null |
| 902 | conditional-expression | 조건에 따라 결과식을 선택합니다: _cell>0?_cell:null |
| 903 | assignment | 값을 대상에 대입합니다: CellNos = BulkCells() |
| 903 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BulkCells() |
| 904 | assignment | 값을 대상에 대입합니다: FocusKey = FocusPoint?.Key |
| 904 | assignment | 값을 대상에 대입합니다: ReferenceKey = _representativeKey |
| 905 | assignment | 값을 대상에 대입합니다: MeasurementMode = Value(MeasurementModeCombo, "P2P") |
| 905 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Value(MeasurementModeCombo, "P2P") |
| 906 | assignment | 값을 대상에 대입합니다: Scenario = "same" |
| 906 | assignment | 값을 대상에 대입합니다: Fault = "NONE" |
| 906 | assignment | 값을 대상에 대입합니다: Speed = 1 |
| 907 | assignment | 값을 대상에 대입합니다: AllowManual = true |
| 908 | assignment | 값을 대상에 대입합니다: OffsetInitScope = "CELL" |
| 909 | assignment | 값을 대상에 대입합니다: OffsetInitCellNo = _cell>0?_cell:null |
| 909 | conditional-expression | 조건에 따라 결과식을 선택합니다: _cell>0?_cell:null |
| 910 | assignment | 값을 대상에 대입합니다: OffsetInitHeadNo = null |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CaptureWorkspaceView` · L912–929

[Drilling.UI/Views/CManualInspectionView.xaml.cs:912–929](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L912-L929)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark Drilling.UI.Views.CManualInspectionView.CaptureWorkspaceView() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1036–1036](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1036-L1036) | CaptureWorkspaceView | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 912 | new | resolved | Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark.WorkspaceViewBookmark() · Drilling.UI/Views/CManualInspectionView.xaml.cs:25 |
| 914 | _selected.ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 918 | _scatterCells.ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 920 | Value | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 912 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { RecipeId = _snapshot.RecipeId, RunId = _snapshot.RunId, CoordinateSignature = _snapshot.CoordinateSignature, Keys = _selected.ToArray(), FocusKey = _focusKey, ReferenceKey = _representativeKey, Cell = _cell, Head… |
| 914 | assignment | 값을 대상에 대입합니다: RecipeId = _snapshot.RecipeId |
| 914 | assignment | 값을 대상에 대입합니다: RunId = _snapshot.RunId |
| 914 | assignment | 값을 대상에 대입합니다: CoordinateSignature = _snapshot.CoordinateSignature |
| 914 | assignment | 값을 대상에 대입합니다: Keys = _selected.ToArray() |
| 914 | assignment | 값을 대상에 대입합니다: FocusKey = _focusKey |
| 914 | assignment | 값을 대상에 대입합니다: ReferenceKey = _representativeKey |
| 914 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.ToArray() |
| 915 | assignment | 값을 대상에 대입합니다: Cell = _cell |
| 915 | assignment | 값을 대상에 대입합니다: Head = _head |
| 915 | assignment | 값을 대상에 대입합니다: Judge = _judge |
| 915 | assignment | 값을 대상에 대입합니다: Source = _source |
| 915 | assignment | 값을 대상에 대입합니다: Query = _query |
| 915 | assignment | 값을 대상에 대입합니다: Sort = _sort |
| 915 | assignment | 값을 대상에 대입합니다: Page = _page |
| 916 | assignment | 값을 대상에 대입합니다: MapZoom = PositionMap.Zoom |
| 916 | assignment | 값을 대상에 대입합니다: MapPan = PositionMap.Pan |
| 917 | assignment | 값을 대상에 대입합니다: ScatterScope = _scatterScope |
| 917 | assignment | 값을 대상에 대입합니다: ScatterHead = _scatterHead |
| 917 | assignment | 값을 대상에 대입합니다: ScatterOriginal = _scatterOriginal |
| 918 | assignment | 값을 대상에 대입합니다: ScatterFollowSelection = _scatterFollowSelection |
| 918 | assignment | 값을 대상에 대입합니다: ScatterCells = _scatterCells.ToArray() |
| 918 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _scatterCells.ToArray() |
| 919 | assignment | 값을 대상에 대입합니다: ScatterAuto = ScatterPlot.IsAutoScale |
| 919 | assignment | 값을 대상에 대입합니다: ScatterZoom = ScatterPlot.Zoom |
| 919 | assignment | 값을 대상에 대입합니다: ScatterRange = (ScatterPlot.MinXUm, ScatterPlot.MaxXUm, ScatterPlot.MinYUm, ScatterPlot.MaxYUm) |
| 920 | assignment | 값을 대상에 대입합니다: ScatterHalfRangeInput = ScatterRangeInput.Text |
| 920 | assignment | 값을 대상에 대입합니다: MeasurementMode = Value(MeasurementModeCombo, "P2P") |
| 920 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Value(MeasurementModeCombo, "P2P") |
| 921 | assignment | 값을 대상에 대입합니다: InspectorOpen = InspectorSection.IsExpanded |
| 921 | assignment | 값을 대상에 대입합니다: LeftInspectorOpen=LeftInspectorSection.IsExpanded |
| 922 | assignment | 값을 대상에 대입합니다: LeftPaneIndex=LeftPaneTabs.SelectedIndex |
| 922 | assignment | 값을 대상에 대입합니다: RightPaneIndex=RightPaneTabs.SelectedIndex |
| 923 | assignment | 값을 대상에 대입합니다: ScatterPaneIndex=ScatterPaneTabs.SelectedIndex |
| 923 | assignment | 값을 대상에 대입합니다: SettingsPaneIndex=SettingsPaneTabs.SelectedIndex |
| 924 | assignment | 값을 대상에 대입합니다: ResultsOpen = ResultsSection.IsExpanded |
| 924 | assignment | 값을 대상에 대입합니다: ScatterOpen = ScatterSection.IsExpanded |
| 925 | assignment | 값을 대상에 대입합니다: WorkInfoOpen = WorkInfoSection.IsExpanded |
| 925 | assignment | 값을 대상에 대입합니다: SearchOpen = SearchSection.IsExpanded |
| 926 | assignment | 값을 대상에 대입합니다: ReferenceOpen = ReferenceSection.IsExpanded |
| 926 | assignment | 값을 대상에 대입합니다: CorrectionOpen = CorrectionSection.IsExpanded |
| 927 | assignment | 값을 대상에 대입합니다: SettingsOpen = SettingsSection.IsExpanded |
| 927 | assignment | 값을 대상에 대입합니다: PointDetailsOpen = PointDetailsSection.IsExpanded |
| 928 | assignment | 값을 대상에 대입합니다: WorkspaceOffset = WorkspaceScroll.VerticalOffset |
| 928 | assignment | 값을 대상에 대입합니다: InspectorOffset = InspectorScroll.VerticalOffset |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RestoreWorkspaceView` · L930–968

[Drilling.UI/Views/CManualInspectionView.xaml.cs:930–968](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L930-L968)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.RestoreWorkspaceView(Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| bookmark | Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1048–1048](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1048-L1048) | RestoreWorkspaceView | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 934 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionView.Refresh() · Drilling.UI/Views/CManualInspectionView.xaml.cs:292 |
| 936 | _cellChoices.Contains | resolved | bool System.ReadOnlySpan<int>.Contains<int>(int) |
| 936 | _cellChoices.FirstOrDefault | resolved | int System.Collections.Generic.IEnumerable<int>.FirstOrDefault<int>() |
| 937 | _headChoices.Contains | resolved | bool System.ReadOnlySpan<int>.Contains<int>(int) |
| 939 | _selected.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 941 | _points.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.TryGetValue(string, out Drilling.UI.Views.CManualInspectionUiPoint) |
| 941 | _selected.Add | resolved | bool System.Collections.Generic.HashSet<string>.Add(string) |
| 942 | _points.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.TryGetValue(string, out Drilling.UI.Views.CManualInspectionUiPoint) |
| 943 | _points.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.TryGetValue(string, out Drilling.UI.Views.CManualInspectionUiPoint) |
| 944 | _headChoices.Contains | resolved | bool System.ReadOnlySpan<int>.Contains<int>(int) |
| 946 | _scatterCells.Clear | resolved | void System.Collections.Generic.HashSet<int>.Clear() |
| 946 | _scatterCells.UnionWith | resolved | void System.Collections.Generic.HashSet<int>.UnionWith(System.Collections.Generic.IEnumerable<int>) |
| 946 | bookmark.ScatterCells.Where | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Where<int>(System.Func<int, bool>) |
| 951 | SelectValue | candidate | OverloadResolutionFailure |
| 962 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionView.Refresh() · Drilling.UI/Views/CManualInspectionView.xaml.cs:292 |
| 962 | UpdateLayout | unresolved | None |
| 963 | PositionMap.RestoreView | unresolved | None |
| 963 | PositionMap.ResetView | unresolved | None |
| 965 | ScatterPlot.SetFixedRange | unresolved | None |
| 966 | ScatterPlot.ResetView | unresolved | None |
| 967 | WorkspaceScroll.ScrollToVerticalOffset | unresolved | None |
| 967 | InspectorScroll.ScrollToVerticalOffset | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 934 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 935 | local-declaration | 지역 변수를 선언합니다: var sameFrame = bookmark.RecipeId == _snapshot.RecipeId && bookmark.RunId == _snapshot.RunId && bookmark.CoordinateSignature == _snapshot.CoordinateSignature; |
| 935 | variable-initializer | 변수의 초기값을 지정합니다: sameFrame = bookmark.RecipeId == _snapshot.RecipeId && bookmark.RunId == _snapshot.RunId && bookmark.CoordinateSignature == _snapshot.CoordinateSignature |
| 936 | assignment | 값을 대상에 대입합니다: _cell = bookmark.Cell == 0 &#124;&#124; _cellChoices.Contains(bookmark.Cell) ? bookmark.Cell : _cellChoices.FirstOrDefault() |
| 936 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellChoices.Contains(bookmark.Cell) |
| 936 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cellChoices.FirstOrDefault() |
| 936 | conditional-expression | 조건에 따라 결과식을 선택합니다: bookmark.Cell == 0 &#124;&#124; _cellChoices.Contains(bookmark.Cell) ? bookmark.Cell : _cellChoices.FirstOrDefault() |
| 937 | assignment | 값을 대상에 대입합니다: _head = bookmark.Head == 0 &#124;&#124; _headChoices.Contains(bookmark.Head) ? bookmark.Head : 0 |
| 937 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _headChoices.Contains(bookmark.Head) |
| 937 | conditional-expression | 조건에 따라 결과식을 선택합니다: bookmark.Head == 0 &#124;&#124; _headChoices.Contains(bookmark.Head) ? bookmark.Head : 0 |
| 938 | assignment | 값을 대상에 대입합니다: _judge = bookmark.Judge |
| 938 | assignment | 값을 대상에 대입합니다: _source = bookmark.Source |
| 938 | assignment | 값을 대상에 대입합니다: _query = bookmark.Query |
| 938 | assignment | 값을 대상에 대입합니다: _sort = bookmark.Sort |
| 938 | assignment | 값을 대상에 대입합니다: _page = bookmark.Page |
| 939 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Clear() |
| 940 | foreach | 컬렉션 요소를 순회합니다: foreach (var key in bookmark.Keys) |
| 940 | if | 조건에 따라 분기합니다: if (sameFrame) |
| 941 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _points.TryGetValue(key, out var point) |
| 941 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Add(key) |
| 941 | if | 조건에 따라 분기합니다: if (_points.TryGetValue(key, out var point) && !point.IsMasked) |
| 942 | assignment | 값을 대상에 대입합니다: _focusKey = sameFrame && bookmark.FocusKey is not null && _points.TryGetValue(bookmark.FocusKey, out var focus) && !focus.IsMasked ? bookmark.FocusKey : null |
| 942 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _points.TryGetValue(bookmark.FocusKey, out var focus) |
| 942 | conditional-expression | 조건에 따라 결과식을 선택합니다: sameFrame && bookmark.FocusKey is not null && _points.TryGetValue(bookmark.FocusKey, out var focus) && !focus.IsMasked ? bookmark.FocusKey : null |
| 943 | assignment | 값을 대상에 대입합니다: _representativeKey = sameFrame && bookmark.ReferenceKey is not null && _points.TryGetValue(bookmark.ReferenceKey, out var reference) && reference.CanBeReference ? bookmark.ReferenceKey : null |
| 943 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _points.TryGetValue(bookmark.ReferenceKey, out var reference) |
| 943 | conditional-expression | 조건에 따라 결과식을 선택합니다: sameFrame && bookmark.ReferenceKey is not null && _points.TryGetValue(bookmark.ReferenceKey, out var reference) && reference.CanBeReference ? bookmark.ReferenceKey : null |
| 944 | assignment | 값을 대상에 대입합니다: _scatterScope = bookmark.ScatterScope |
| 944 | assignment | 값을 대상에 대입합니다: _scatterHead = bookmark.ScatterHead == 0 &#124;&#124; _headChoices.Contains(bookmark.ScatterHead) ? bookmark.ScatterHead : 0 |
| 944 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _headChoices.Contains(bookmark.ScatterHead) |
| 944 | conditional-expression | 조건에 따라 결과식을 선택합니다: bookmark.ScatterHead == 0 &#124;&#124; _headChoices.Contains(bookmark.ScatterHead) ? bookmark.ScatterHead : 0 |
| 945 | assignment | 값을 대상에 대입합니다: _scatterOriginal = bookmark.ScatterOriginal |
| 945 | assignment | 값을 대상에 대입합니다: _scatterFollowSelection = bookmark.ScatterFollowSelection |
| 946 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _scatterCells.Clear() |
| 946 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _scatterCells.UnionWith(bookmark.ScatterCells.Where(_cellChoices.Contains)) |
| 946 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bookmark.ScatterCells.Where(_cellChoices.Contains) |
| 947 | assignment | 값을 대상에 대입합니다: _updating = true |
| 948 | try | 예외 처리 범위입니다: try |
| 950 | assignment | 값을 대상에 대입합니다: SearchBox.Text = _query |
| 950 | assignment | 값을 대상에 대입합니다: ScatterRangeInput.Text = bookmark.ScatterHalfRangeInput |
| 951 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectValue(MeasurementModeCombo, bookmark.MeasurementMode) |
| 952 | assignment | 값을 대상에 대입합니다: InspectorSection.IsExpanded = bookmark.InspectorOpen |
| 952 | assignment | 값을 대상에 대입합니다: ResultsSection.IsExpanded = bookmark.ResultsOpen |
| 953 | assignment | 값을 대상에 대입합니다: ScatterSection.IsExpanded = bookmark.ScatterOpen |
| 953 | assignment | 값을 대상에 대입합니다: WorkInfoSection.IsExpanded = bookmark.WorkInfoOpen |
| 953 | assignment | 값을 대상에 대입합니다: SearchSection.IsExpanded = bookmark.SearchOpen |
| 954 | assignment | 값을 대상에 대입합니다: ReferenceSection.IsExpanded = bookmark.ReferenceOpen |
| 954 | assignment | 값을 대상에 대입합니다: CorrectionSection.IsExpanded = bookmark.CorrectionOpen |
| 955 | assignment | 값을 대상에 대입합니다: SettingsSection.IsExpanded = bookmark.SettingsOpen |
| 955 | assignment | 값을 대상에 대입합니다: PointDetailsSection.IsExpanded = bookmark.PointDetailsOpen |
| 956 | assignment | 값을 대상에 대입합니다: LeftInspectorSection.IsExpanded=bookmark.LeftInspectorOpen |
| 957 | assignment | 값을 대상에 대입합니다: LeftPaneTabs.SelectedIndex=bookmark.LeftPaneIndex |
| 957 | assignment | 값을 대상에 대입합니다: RightPaneTabs.SelectedIndex=bookmark.RightPaneIndex |
| 958 | assignment | 값을 대상에 대입합니다: ScatterPaneTabs.SelectedIndex=bookmark.ScatterPaneIndex |
| 959 | assignment | 값을 대상에 대입합니다: SettingsPaneTabs.SelectedIndex=bookmark.SettingsPaneIndex |
| 961 | assignment | 값을 대상에 대입합니다: _updating = false |
| 961 | finally | 종료 정리 구간입니다: finally |
| 962 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 962 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateLayout() |
| 963 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PositionMap.RestoreView(bookmark.MapZoom, bookmark.MapPan) |
| 963 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PositionMap.ResetView() |
| 963 | else | 앞 조건이 거짓인 경로입니다: else |
| 963 | if | 조건에 따라 분기합니다: if (sameFrame) |
| 964 | if | 조건에 따라 분기합니다: if (sameFrame && !bookmark.ScatterAuto) |
| 965 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ScatterPlot.SetFixedRange(bookmark.ScatterRange.MinX, bookmark.ScatterRange.MaxX, bookmark.ScatterRange.MinY, bookmark.ScatterRange.MaxY, bookmark.ScatterZoom) |
| 966 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ScatterPlot.ResetView() |
| 966 | else | 앞 조건이 거짓인 경로입니다: else |
| 967 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WorkspaceScroll.ScrollToVerticalOffset(bookmark.WorkspaceOffset) |
| 967 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InspectorScroll.ScrollToVerticalOffset(bookmark.InspectorOffset) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RestoreWorkspaceView"]
 N0["L940 foreach"]
 M -->|포함| N0
 N1["L940 if"]
 M -->|포함| N1
 N2["L941 if"]
 N0 -->|포함| N2
 N3["L948 try"]
 M -->|포함| N3
 N4["L961 finally"]
 N3 -->|포함| N4
 N5["L963 else"]
 M -->|포함| N5
 N6["L963 if"]
 M -->|포함| N6
 N7["L964 if"]
 M -->|포함| N7
 N8["L966 else"]
 N7 -->|포함| N8
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Execute` · L969–1055

[Drilling.UI/Views/CManualInspectionView.xaml.cs:969–1055](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L969-L1055)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<bool> Drilling.UI.Views.CManualInspectionView.Execute(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest?) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task<bool> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| action | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION | None | False /  |
| request | Drilling.UI.Views.CManualInspectionUiRequest? | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:823–823](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L823-L823) | Execute | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1067–1067](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1067-L1067) | Execute | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1074–1074](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1074-L1074) | Execute | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1093–1093](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1093-L1093) | Execute | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1095–1095](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1095-L1095) | Execute | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1138–1138](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1138-L1138) | Execute | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1149–1149](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1149-L1149) | Execute | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1164–1164](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1164-L1164) | Execute | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1189–1190](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1189-L1190) | Execute | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1205–1205](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1205-L1205) | Execute | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1211–1211](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1211-L1211) | Execute | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1240–1240](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1240-L1240) | Execute | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1273–1273](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1273-L1273) | Execute | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1285–1285](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1285-L1285) | Execute | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1338–1338](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1338-L1338) | Execute | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 971 | ShowMessage | resolved | void Drilling.UI.Views.CManualInspectionView.ShowMessage(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1311 |
| 972 | Request | resolved | Drilling.UI.Views.CManualInspectionUiRequest Drilling.UI.Views.CManualInspectionView.Request(System.Collections.Generic.IEnumerable<string>?, long?) · Drilling.UI/Views/CManualInspectionView.xaml.cs:898 |
| 976 | ShowMessage | resolved | void Drilling.UI.Views.CManualInspectionView.ShowMessage(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1311 |
| 979 | ShowMessage | resolved | void Drilling.UI.Views.CManualInspectionView.ShowMessage(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1311 |
| 981 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionView.Refresh() · Drilling.UI/Views/CManualInspectionView.xaml.cs:292 |
| 981 | ShowMessage | resolved | void Drilling.UI.Views.CManualInspectionView.ShowMessage(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1311 |
| 982 | AllowedDuringOffsetEdit | resolved | bool Drilling.UI.Views.CManualInspectionView.AllowedDuringOffsetEdit(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1057 |
| 983 | PendingMatches | resolved | bool Drilling.UI.Views.CManualInspectionView.PendingMatches(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IReadOnlyList<int>) · Drilling.UI/Views/CManualInspectionView.xaml.cs:889 |
| 984 | ShowMessage | resolved | void Drilling.UI.Views.CManualInspectionView.ShowMessage(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1311 |
| 985 | BulkScopeMatches | resolved | bool Drilling.UI.Views.CManualInspectionView.BulkScopeMatches(Drilling.UI.Views.CManualInspectionUiRequest) · Drilling.UI/Views/CManualInspectionView.xaml.cs:891 |
| 986 | ShowMessage | resolved | void Drilling.UI.Views.CManualInspectionView.ShowMessage(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1311 |
| 989 | ShowMessage | resolved | void Drilling.UI.Views.CManualInspectionView.ShowMessage(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1311 |
| 991 | ShowMessage | resolved | void Drilling.UI.Views.CManualInspectionView.ShowMessage(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1311 |
| 1000 | CanConfirm | resolved | bool CanConfirm(Drilling.UI.Views.CManualInspectionUiSnapshot) · Drilling.UI/Views/CManualInspectionView.xaml.cs:995 |
| 1003 | ShowMessage | resolved | void Drilling.UI.Views.CManualInspectionView.ShowMessage(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1311 |
| 1003 | BulkSummary | resolved | string Drilling.UI.Views.CManualInspectionView.BulkSummary(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IReadOnlyList<int>) · Drilling.UI/Views/CManualInspectionView.xaml.cs:894 |
| 1007 | new StackPanel | unresolved | None |
| 1007 | panel.Children.Add | unresolved | None |
| 1007 | Label | resolved | TextBlock Drilling.UI.Views.CManualInspectionView.Label(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:724 |
| 1009 | current.Points.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiPoint? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.FirstOrDefault<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1011 | ReferenceValues | resolved | (double? X, double? Y) Drilling.UI.Views.CManualInspectionView.ReferenceValues(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionView.xaml.cs:493 |
| 1012 | panel.Children.Add | unresolved | None |
| 1012 | Label | resolved | TextBlock Drilling.UI.Views.CManualInspectionView.Label(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:724 |
| 1012 | CManualInspectionUiPoint.Pair | resolved | string Drilling.UI.Views.CManualInspectionUiPoint.Pair(double?, double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:126 |
| 1016 | panel.Children.Add | unresolved | None |
| 1016 | Label | resolved | TextBlock Drilling.UI.Views.CManualInspectionView.Label(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:724 |
| 1017 | frozen.Keys.Distinct(StringComparer.Ordinal).Count | resolved | int System.Collections.Generic.IEnumerable<string>.Count<string>() |
| 1017 | frozen.Keys.Distinct | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Distinct<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1018 | BulkScopeText | resolved | string Drilling.UI.Views.CManualInspectionView.BulkScopeText(System.Collections.Generic.IReadOnlyList<int>) · Drilling.UI/Views/CManualInspectionView.xaml.cs:893 |
| 1018 | BulkSummary | resolved | string Drilling.UI.Views.CManualInspectionView.BulkSummary(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IReadOnlyList<int>) · Drilling.UI/Views/CManualInspectionView.xaml.cs:894 |
| 1022 | panel.Children.Add | unresolved | None |
| 1022 | Label | resolved | TextBlock Drilling.UI.Views.CManualInspectionView.Label(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:724 |
| 1024 | RefreshButtons | resolved | void Drilling.UI.Views.CManualInspectionView.RefreshButtons() · Drilling.UI/Views/CManualInspectionView.xaml.cs:581 |
| 1025 | Confirm | candidate | OverloadResolutionFailure |
| 1026 | ShowMessage | resolved | void Drilling.UI.Views.CManualInspectionView.ShowMessage(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1311 |
| 1027 | RefreshButtons | resolved | void Drilling.UI.Views.CManualInspectionView.RefreshButtons() · Drilling.UI/Views/CManualInspectionView.xaml.cs:581 |
| 1028 | ShowMessage | resolved | void Drilling.UI.Views.CManualInspectionView.ShowMessage(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1311 |
| 1029 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1030 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionView.Refresh() · Drilling.UI/Views/CManualInspectionView.xaml.cs:292 |
| 1030 | ShowMessage | resolved | void Drilling.UI.Views.CManualInspectionView.ShowMessage(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1311 |
| 1032 | CanConfirm | resolved | bool CanConfirm(Drilling.UI.Views.CManualInspectionUiSnapshot) · Drilling.UI/Views/CManualInspectionView.xaml.cs:995 |
| 1033 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionView.Refresh() · Drilling.UI/Views/CManualInspectionView.xaml.cs:292 |
| 1033 | ShowMessage | resolved | void Drilling.UI.Views.CManualInspectionView.ShowMessage(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1311 |
| 1036 | CaptureWorkspaceView | resolved | Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark Drilling.UI.Views.CManualInspectionView.CaptureWorkspaceView() · Drilling.UI/Views/CManualInspectionView.xaml.cs:912 |
| 1037 | RefreshButtons | resolved | void Drilling.UI.Views.CManualInspectionView.RefreshButtons() · Drilling.UI/Views/CManualInspectionView.xaml.cs:581 |
| 1040 | _controller.ExecuteAsync | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task Drilling.UI.Views.IManualInspectionController.ExecuteAsync(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) · Drilling.UI/Views/CManualInspectionUiContract.cs:13 |
| 1048 | RestoreWorkspaceView | resolved | void Drilling.UI.Views.CManualInspectionView.RestoreWorkspaceView(Drilling.UI.Views.CManualInspectionView.WorkspaceViewBookmark) · Drilling.UI/Views/CManualInspectionView.xaml.cs:930 |
| 1053 | ShowMessage | resolved | void Drilling.UI.Views.CManualInspectionView.ShowMessage(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1311 |
| 1054 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionView.Refresh() · Drilling.UI/Views/CManualInspectionView.xaml.cs:292 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 971 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowMessage("Manual Inspection 제어기가 연결되지 않았습니다.") |
| 971 | if | 조건에 따라 분기합니다: if (_controller is null) |
| 971 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 972 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Request() |
| 972 | local-declaration | 지역 변수를 선언합니다: var frozen = request ?? Request(); |
| 972 | variable-initializer | 변수의 초기값을 지정합니다: frozen = request ?? Request() |
| 973 | local-declaration | 지역 변수를 선언합니다: var current = _controller.Snapshot; |
| 973 | variable-initializer | 변수의 초기값을 지정합니다: current = _controller.Snapshot |
| 974 | if | 조건에 따라 분기합니다: if (action is EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets or EN_MANUAL_INSPECTION_UI_ACTION.Calculate or EN_MANUAL_INSPECTION_UI_ACTION.Validate or EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 976 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowMessage("보정은 일괄 보정 · CSV 저장에서 진행하세요.") |
| 976 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 977 | if | 조건에 따라 분기합니다: if (action != EN_MANUAL_INSPECTION_UI_ACTION.Stop) |
| 979 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowMessage("동작 중입니다. 완료 또는 중지 후 조작하세요.") |
| 979 | if | 조건에 따라 분기합니다: if (Busy &#124;&#124; current.IsBusy) |
| 979 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 980 | if | 조건에 따라 분기합니다: if (frozen.ExpectedVersion != current.Version) |
| 981 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 981 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowMessage("확인 중 측정 기준이 바뀌었습니다. 현재 자료를 확인한 뒤 다시 요청하세요.") |
| 981 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 982 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AllowedDuringOffsetEdit(action) |
| 982 | if | 조건에 따라 분기합니다: if (current.IsOffsetEditPending && (!AllowedDuringOffsetEdit(action) &#124;&#124; action == EN_MANUAL_INSPECTION_UI_ACTION.BulkApply && !PendingMatches(current,frozen.CellNos))) |
| 983 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PendingMatches(current,frozen.CellNos) |
| 984 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowMessage($"Cell {current.PendingOffsetCellNo} 작업을 일괄 보정으로 저장하거나 취소하세요.") |
| 984 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 985 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BulkScopeMatches(frozen) |
| 985 | if | 조건에 따라 분기합니다: if (action == EN_MANUAL_INSPECTION_UI_ACTION.BulkApply && !BulkScopeMatches(frozen)) |
| 986 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowMessage("보정할 Cell을 선택하세요. 전체 Cell 보기에서는 선택한 Cell만 저장합니다.") |
| 986 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 987 | if | 조건에 따라 분기합니다: if ((action is EN_MANUAL_INSPECTION_UI_ACTION.ImportOffsetBundle or EN_MANUAL_INSPECTION_UI_ACTION.InitializeOffsets) && (frozen.CurrentCellNo is not > 0 &#124;&#124; frozen.CurrentCellNo != _cell)) |
| 989 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowMessage("작업할 Cell 하나를 먼저 열어주세요. 전체 Cell 보기에서는 실행하지 않습니다.") |
| 989 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 990 | if | 조건에 따라 분기합니다: if (current.HasIncomplete && (action is EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile or EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace)) |
| 991 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowMessage("미완료 측정의 잔여점을 완료한 뒤 파일을 불러오거나 이전 작업으로 돌아가세요.") |
| 991 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 993 | if | 조건에 따라 분기합니다: if (action is EN_MANUAL_INSPECTION_UI_ACTION.BulkApply or EN_MANUAL_INSPECTION_UI_ACTION.CopyReference) |
| 1000 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CanConfirm(current) |
| 1000 | if | 조건에 따라 분기합니다: if (!CanConfirm(current)) |
| 1002 | assignment | 값을 대상에 대입합니다: InspectorSection.IsExpanded = true |
| 1002 | assignment | 값을 대상에 대입합니다: RightPaneTabs.SelectedIndex = 2 |
| 1002 | assignment | 값을 대상에 대입합니다: CorrectionSection.IsExpanded = true |
| 1003 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowMessage(action == EN_MANUAL_INSPECTION_UI_ACTION.BulkApply ? BulkSummary(current, frozen.CellNos) : "대표와 복사할 대상을 확인하세요.") |
| 1003 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BulkSummary(current, frozen.CellNos) |
| 1003 | conditional-expression | 조건에 따라 결과식을 선택합니다: action == EN_MANUAL_INSPECTION_UI_ACTION.BulkApply ? BulkSummary(current, frozen.CellNos) : "대표와 복사할 대상을 확인하세요." |
| 1004 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1006 | local-declaration | 지역 변수를 선언합니다: var confirmingController = _controller; |
| 1006 | variable-initializer | 변수의 초기값을 지정합니다: confirmingController = _controller |
| 1007 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StackPanel() |
| 1007 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: panel.Children.Add(Label($"Recipe {current.RecipeId} · Run {current.RunId}")) |
| 1007 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Label($"Recipe {current.RecipeId} · Run {current.RunId}") |
| 1007 | local-declaration | 지역 변수를 선언합니다: var panel = new StackPanel(); |
| 1007 | variable-initializer | 변수의 초기값을 지정합니다: panel = new StackPanel() |
| 1008 | local-declaration | 지역 변수를 선언합니다: var copying = action == EN_MANUAL_INSPECTION_UI_ACTION.CopyReference; |
| 1008 | variable-initializer | 변수의 초기값을 지정합니다: copying = action == EN_MANUAL_INSPECTION_UI_ACTION.CopyReference |
| 1009 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: current.Points.FirstOrDefault(point => point.Key == frozen.ReferenceKey) |
| 1009 | if | 조건에 따라 분기합니다: if (copying && current.Points.FirstOrDefault(point => point.Key == frozen.ReferenceKey) is { } reference) |
| 1011 | assignment | 값을 대상에 대입합니다: var (x,y) = ReferenceValues(reference) |
| 1011 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceValues(reference) |
| 1012 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: panel.Children.Add(Label($"대표 {reference.Key} · {reference.ReferenceValueJudge} · 편차 Δ {CManualInspectionUiPoint.Pair(x,y)} µm")) |
| 1012 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Label($"대표 {reference.Key} · {reference.ReferenceValueJudge} · 편차 Δ {CManualInspectionUiPoint.Pair(x,y)} µm") |
| 1012 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionUiPoint.Pair(x,y) |
| 1014 | conditional-expression | 조건에 따라 결과식을 선택합니다: copying ? "대표 편차 복사 확인" : "선택 Cell 일괄 보정 확인" |
| 1014 | local-declaration | 지역 변수를 선언합니다: var title = copying ? "대표 편차 복사 확인" : "선택 Cell 일괄 보정 확인"; |
| 1014 | variable-initializer | 변수의 초기값을 지정합니다: title = copying ? "대표 편차 복사 확인" : "선택 Cell 일괄 보정 확인" |
| 1015 | conditional-expression | 조건에 따라 결과식을 선택합니다: copying ? "편차 복사" : "선택 Cell CSV 저장" |
| 1015 | local-declaration | 지역 변수를 선언합니다: var confirmText = copying ? "편차 복사" : "선택 Cell CSV 저장"; |
| 1015 | variable-initializer | 변수의 초기값을 지정합니다: confirmText = copying ? "편차 복사" : "선택 Cell CSV 저장" |
| 1016 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: panel.Children.Add(Label(copying ? $"선택한 {frozen.Keys.Distinct(StringComparer.Ordinal).Count():N0}점에 대표 편차와 상태를 복사합니다.\n저장할 때 각 대상의 기존 Review Offset에 복사한 편차를 반영하므로, 기존값이 다르면 최종값도 다릅니다. 원측정 기록은 유지합니다.\n아직 CSV에는 저장하지 않습니다.… |
| 1016 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Label(copying ? $"선택한 {frozen.Keys.Distinct(StringComparer.Ordinal).Count():N0}점에 대표 편차와 상태를 복사합니다.\n저장할 때 각 대상의 기존 Review Offset에 복사한 편차를 반영하므로, 기존값이 다르면 최종값도 다릅니다. 원측정 기록은 유지합니다.\n아직 CSV에는 저장하지 않습니다. 일괄 보정에서 유효한 OK만 저장… |
| 1016 | conditional-expression | 조건에 따라 결과식을 선택합니다: copying ? $"선택한 {frozen.Keys.Distinct(StringComparer.Ordinal).Count():N0}점에 대표 편차와 상태를 복사합니다.\n저장할 때 각 대상의 기존 Review Offset에 복사한 편차를 반영하므로, 기존값이 다르면 최종값도 다릅니다. 원측정 기록은 유지합니다.\n아직 CSV에는 저장하지 않습니다. 일괄 보정에서 유효한 OK만 저장합니다.\nNG·빈 측정 상태 |
| 1017 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frozen.Keys.Distinct(StringComparer.Ordinal).Count() |
| 1017 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frozen.Keys.Distinct(StringComparer.Ordinal) |
| 1018 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BulkScopeText(frozen.CellNos) |
| 1018 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BulkSummary(current,frozen.CellNos) |
| 1019 | conditional-expression | 조건에 따라 결과식을 선택합니다: current.OffsetInitPending ? "현재 Cell의 측정 기반 Offset을 값 없음으로 저장합니다. 0 측정으로 만들지 않습니다.\n" : "실측·대표 복사의 편차 Δ는 각 점의 기존 Review Offset B에 반영합니다(F = B + Δ). 가져온 최종 Offset 파일은 파일값으로 저장합니다.\n" |
| 1022 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: panel.Children.Add(Label("장비를 이동하지 않습니다. 취소하면 작업값과 CSV는 바뀌지 않습니다.")) |
| 1022 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Label("장비를 이동하지 않습니다. 취소하면 작업값과 CSV는 바뀌지 않습니다.") |
| 1023 | local-declaration | 지역 변수를 선언합니다: bool accepted; |
| 1024 | assignment | 값을 대상에 대입합니다: _actionConfirmationPending = true |
| 1024 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshButtons() |
| 1025 | assignment | 값을 대상에 대입합니다: accepted = Confirm(title,panel,confirmText) |
| 1025 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Confirm(title,panel,confirmText) |
| 1025 | try | 예외 처리 범위입니다: try |
| 1026 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowMessage("작업 확인창을 열지 못했습니다. " + error.Message) |
| 1026 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 1026 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1027 | assignment | 값을 대상에 대입합니다: _actionConfirmationPending = false |
| 1027 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshButtons() |
| 1027 | finally | 종료 정리 구간입니다: finally |
| 1028 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowMessage(confirmText + "을 취소했습니다.") |
| 1028 | if | 조건에 따라 분기합니다: if (!accepted) |
| 1028 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1029 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(confirmingController,_controller) |
| 1029 | if | 조건에 따라 분기합니다: if (!ReferenceEquals(confirmingController,_controller) &#124;&#124; _controller is null &#124;&#124; frozen.ExpectedVersion != _controller.Snapshot.Version) |
| 1030 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 1030 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowMessage("확인 중 측정 기준이 바뀌었습니다. 현재 자료를 확인한 뒤 다시 요청하세요.") |
| 1030 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1031 | assignment | 값을 대상에 대입합니다: current = _controller.Snapshot |
| 1032 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CanConfirm(current) |
| 1032 | if | 조건에 따라 분기합니다: if (Busy &#124;&#124; current.IsBusy &#124;&#124; !CanConfirm(current)) |
| 1033 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 1033 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowMessage("확인 중 Cell 또는 작업 상태가 바뀌었습니다. 다시 요청하세요.") |
| 1033 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1035 | conditional-expression | 조건에 따라 결과식을 선택합니다: action == EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile ? current.CanReturnToPreviousWorkspace ? _workspaceViewBookmark : CaptureWorkspaceView() : null |
| 1035 | local-declaration | 지역 변수를 선언합니다: var beforeFile = action == EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile ? current.CanReturnToPreviousWorkspace ? _workspaceViewBookmark : CaptureWorkspaceView() : null; |
| 1035 | variable-initializer | 변수의 초기값을 지정합니다: beforeFile = action == EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile ? current.CanReturnToPreviousWorkspace ? _workspaceViewBookmark : CaptureWorkspaceView() : null |
| 1036 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CaptureWorkspaceView() |
| 1036 | conditional-expression | 조건에 따라 결과식을 선택합니다: current.CanReturnToPreviousWorkspace ? _workspaceViewBookmark : CaptureWorkspaceView() |
| 1037 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshButtons() |
| 1038 | try | 예외 처리 범위입니다: try |
| 1040 | await | 비동기 완료를 기다립니다: await _controller.ExecuteAsync(action,frozen) |
| 1040 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _controller.ExecuteAsync(action,frozen) |
| 1041 | local-declaration | 지역 변수를 선언합니다: var after = _controller.Snapshot; |
| 1041 | variable-initializer | 변수의 초기값을 지정합니다: after = _controller.Snapshot |
| 1042 | if | 조건에 따라 분기합니다: if (action == EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile && after.CanReturnToPreviousWorkspace && (!current.CanReturnToPreviousWorkspace &#124;&#124; _workspaceViewBookmark is null)) |
| 1043 | assignment | 값을 대상에 대입합니다: _workspaceViewBookmark = beforeFile |
| 1044 | if | 조건에 따라 분기합니다: if ((action is EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace or EN_MANUAL_INSPECTION_UI_ACTION.Refresh or EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) && current.CanReturnToPreviousWorkspace && !after.CanRetu…) |
| 1047 | assignment | 값을 대상에 대입합니다: _workspaceViewBookmark = null |
| 1047 | local-declaration | 지역 변수를 선언합니다: var bookmark = _workspaceViewBookmark; |
| 1047 | variable-initializer | 변수의 초기값을 지정합니다: bookmark = _workspaceViewBookmark |
| 1048 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RestoreWorkspaceView(bookmark) |
| 1048 | if | 조건에 따라 분기합니다: if (bookmark is not null) |
| 1050 | assignment | 값을 대상에 대입합니다: _workspaceViewBookmark = null |
| 1050 | else | 앞 조건이 거짓인 경로입니다: else |
| 1050 | if | 조건에 따라 분기합니다: if (action != EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile && !after.CanReturnToPreviousWorkspace) |
| 1051 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 1053 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowMessage(error.Message) |
| 1053 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 1053 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1054 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 1054 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Execute"]
 N0["L971 if"]
 M -->|포함| N0
 N1["L974 if"]
 M -->|포함| N1
 N2["L977 if"]
 M -->|포함| N2
 N3["L979 if"]
 N2 -->|포함| N3
 N4["L980 if"]
 N2 -->|포함| N4
 N5["L982 if"]
 N2 -->|포함| N5
 N6["L985 if"]
 N2 -->|포함| N6
 N7["L987 if"]
 N2 -->|포함| N7
 N8["L990 if"]
 N2 -->|포함| N8
 N9["L993 if"]
 M -->|포함| N9
 N10["L1000 if"]
 N9 -->|포함| N10
 N11["L1009 if"]
 N9 -->|포함| N11
 N12["L1025 try"]
 N9 -->|포함| N12
 N13["L1026 catch"]
 N12 -->|포함| N13
 N14["L1027 finally"]
 N12 -->|포함| N14
 N15["L1028 if"]
 N9 -->|포함| N15
 N16["L1029 if"]
 N9 -->|포함| N16
 N17["L1032 if"]
 N9 -->|포함| N17
 N18["L1038 try"]
 M -->|포함| N18
 N19["L1042 if"]
 N18 -->|포함| N19
 N20["L1044 if"]
 N18 -->|포함| N20
 N21["L1048 if"]
 N20 -->|포함| N21
 N22["L1050 else"]
 N20 -->|포함| N22
 N23["L1050 if"]
 N20 -->|포함| N23
 N24["L1053 catch"]
 N18 -->|포함| N24
 N25["L1054 finally"]
 N18 -->|포함| N25
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `CanConfirm` · L995–999

[Drilling.UI/Views/CManualInspectionView.xaml.cs:995–999](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L995-L999)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool CanConfirm(Drilling.UI.Views.CManualInspectionUiSnapshot) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| snapshot | Drilling.UI.Views.CManualInspectionUiSnapshot | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1000–1000](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1000-L1000) | CanConfirm | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1032–1032](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1032-L1032) | CanConfirm | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 997 | snapshot.Points.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Any<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 998 | BulkScopeMatches | resolved | bool Drilling.UI.Views.CManualInspectionView.BulkScopeMatches(Drilling.UI.Views.CManualInspectionUiRequest) · Drilling.UI/Views/CManualInspectionView.xaml.cs:891 |
| 998 | PendingMatches | resolved | bool Drilling.UI.Views.CManualInspectionView.PendingMatches(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IReadOnlyList<int>) · Drilling.UI/Views/CManualInspectionView.xaml.cs:889 |
| 999 | frozen.CellNos.Sum | resolved | int System.Collections.Generic.IEnumerable<int>.Sum<int>(System.Func<int, int>) |
| 999 | CellBulkCount | resolved | int Drilling.UI.Views.CManualInspectionView.CellBulkCount(Drilling.UI.Views.CManualInspectionUiSnapshot, int) · Drilling.UI/Views/CManualInspectionView.xaml.cs:882 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 995 | conditional-expression | 조건에 따라 결과식을 선택합니다: action == EN_MANUAL_INSPECTION_UI_ACTION.CopyReference ? !snapshot.IsOffsetEditPending && frozen.Keys.Count > 0 && snapshot.Points.Any(point => point.Key == frozen.ReferenceKey && (point.CanCopyAsReference &#124;&#124; point.CanCopyReferenc |
| 997 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.Points.Any(point => point.Key == frozen.ReferenceKey && (point.CanCopyAsReference &#124;&#124; point.CanCopyReferenceState)) |
| 998 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BulkScopeMatches(frozen) |
| 998 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PendingMatches(snapshot,frozen.CellNos) |
| 999 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frozen.CellNos.Sum(cell=>CellBulkCount(snapshot,cell)) |
| 999 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CellBulkCount(snapshot,cell) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AllowedDuringOffsetEdit` · L1057–1061

[Drilling.UI/Views/CManualInspectionView.xaml.cs:1057–1061](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1057-L1061)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionView.AllowedDuringOffsetEdit(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| action | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:982–982](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L982-L982) | AllowedDuringOffsetEdit | False |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Map_OperationRequested` · L1063–1079

[Drilling.UI/Views/CManualInspectionView.xaml.cs:1063–1079](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1063-L1079)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.Map_OperationRequested(object?, Drilling.UI.Views.CManualInspectionOperationEventArgs) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object? | None | False /  |
| e | Drilling.UI.Views.CManualInspectionOperationEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1067 | Execute | resolved | System.Threading.Tasks.Task<bool> Drilling.UI.Views.CManualInspectionView.Execute(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest?) · Drilling.UI/Views/CManualInspectionView.xaml.cs:969 |
| 1067 | Request | resolved | Drilling.UI.Views.CManualInspectionUiRequest Drilling.UI.Views.CManualInspectionView.Request(System.Collections.Generic.IEnumerable<string>?, long?) · Drilling.UI/Views/CManualInspectionView.xaml.cs:898 |
| 1072 | ShowMessage | resolved | void Drilling.UI.Views.CManualInspectionView.ShowMessage(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1311 |
| 1073 | e.Keys.FirstOrDefault | resolved | string? System.Collections.Generic.IEnumerable<string>.FirstOrDefault<string>() |
| 1074 | Execute | resolved | System.Threading.Tasks.Task<bool> Drilling.UI.Views.CManualInspectionView.Execute(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest?) · Drilling.UI/Views/CManualInspectionView.xaml.cs:969 |
| 1074 | Request | resolved | Drilling.UI.Views.CManualInspectionUiRequest Drilling.UI.Views.CManualInspectionView.Request(System.Collections.Generic.IEnumerable<string>?, long?) · Drilling.UI/Views/CManualInspectionView.xaml.cs:898 |
| 1077 | ConfirmOperation | resolved | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionView.ConfirmOperation(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, System.Collections.Generic.IEnumerable<string>, long, string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1124 |
| 1078 | Value | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1065 | if | 조건에 따라 분기합니다: if (e.Action == EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement) |
| 1067 | assignment | 값을 대상에 대입합니다: Reason = "사용자 수동 측정 완료 · OK 확정" |
| 1067 | await | 비동기 완료를 기다립니다: await Execute(e.Action, Request(e.Keys, e.ExpectedVersion) with { Reason = "사용자 수동 측정 완료 · OK 확정" }) |
| 1067 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Execute(e.Action, Request(e.Keys, e.ExpectedVersion) with { Reason = "사용자 수동 측정 완료 · OK 확정" }) |
| 1067 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Request(e.Keys, e.ExpectedVersion) |
| 1068 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1070 | if | 조건에 따라 분기합니다: if (e.Action == EN_MANUAL_INSPECTION_UI_ACTION.ShowPoint) |
| 1072 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowMessage("메뉴를 연 뒤 측정 기준이 바뀌었습니다. 다시 선택하세요.") |
| 1072 | if | 조건에 따라 분기합니다: if (e.ExpectedVersion != _snapshot.Version) |
| 1072 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1073 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.Keys.FirstOrDefault() |
| 1073 | if | 조건에 따라 분기합니다: if (key is null) |
| 1073 | local-declaration | 지역 변수를 선언합니다: var key = e.Keys.FirstOrDefault(); |
| 1073 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1073 | variable-initializer | 변수의 초기값을 지정합니다: key = e.Keys.FirstOrDefault() |
| 1074 | assignment | 값을 대상에 대입합니다: FocusKey = key |
| 1074 | await | 비동기 완료를 기다립니다: await Execute(e.Action, Request([key], e.ExpectedVersion) with { FocusKey = key }) |
| 1074 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Execute(e.Action, Request([key], e.ExpectedVersion) with { FocusKey = key }) |
| 1074 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Request([key], e.ExpectedVersion) |
| 1075 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1077 | await | 비동기 완료를 기다립니다: await ConfirmOperation(e.Action, e.Keys, e.ExpectedVersion, e.Action is EN_MANUAL_INSPECTION_UI_ACTION.Move or EN_MANUAL_INSPECTION_UI_ACTION.Measure ? "P2P" : Value(MeasurementModeCombo,"P2P")) |
| 1077 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ConfirmOperation(e.Action, e.Keys, e.ExpectedVersion, e.Action is EN_MANUAL_INSPECTION_UI_ACTION.Move or EN_MANUAL_INSPECTION_UI_ACTION.Measure ? "P2P" : Value(MeasurementModeCombo,"P2P")) |
| 1078 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Value(MeasurementModeCombo,"P2P") |
| 1078 | conditional-expression | 조건에 따라 결과식을 선택합니다: e.Action is EN_MANUAL_INSPECTION_UI_ACTION.Move or EN_MANUAL_INSPECTION_UI_ACTION.Measure ? "P2P" : Value(MeasurementModeCombo,"P2P") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Map_OperationRequested"]
 N0["L1065 if"]
 M -->|포함| N0
 N1["L1070 if"]
 M -->|포함| N1
 N2["L1072 if"]
 N1 -->|포함| N2
 N3["L1073 if"]
 N1 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Action_Click` · L1080–1096

[Drilling.UI/Views/CManualInspectionView.xaml.cs:1080–1096](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1080-L1096)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.Action_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1082 | Enum.TryParse<EN_MANUAL_INSPECTION_UI_ACTION> | resolved | bool System.Enum.TryParse<Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION>(string?, out Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION) |
| 1086 | _selected.ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1087 | ConfirmOperation | resolved | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionView.ConfirmOperation(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, System.Collections.Generic.IEnumerable<string>, long, string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1124 |
| 1087 | Value | candidate | OverloadResolutionFailure |
| 1091 | Request | resolved | Drilling.UI.Views.CManualInspectionUiRequest Drilling.UI.Views.CManualInspectionView.Request(System.Collections.Generic.IEnumerable<string>?, long?) · Drilling.UI/Views/CManualInspectionView.xaml.cs:898 |
| 1091 | new StackPanel | unresolved | None |
| 1091 | panel.Children.Add | unresolved | None |
| 1091 | Label | resolved | TextBlock Drilling.UI.Views.CManualInspectionView.Label(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:724 |
| 1092 | Confirm | candidate | OverloadResolutionFailure |
| 1093 | Execute | resolved | System.Threading.Tasks.Task<bool> Drilling.UI.Views.CManualInspectionView.Execute(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest?) · Drilling.UI/Views/CManualInspectionView.xaml.cs:969 |
| 1095 | Execute | resolved | System.Threading.Tasks.Task<bool> Drilling.UI.Views.CManualInspectionView.Execute(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest?) · Drilling.UI/Views/CManualInspectionView.xaml.cs:969 |
| 1095 | Request | resolved | Drilling.UI.Views.CManualInspectionUiRequest Drilling.UI.Views.CManualInspectionView.Request(System.Collections.Generic.IEnumerable<string>?, long?) · Drilling.UI/Views/CManualInspectionView.xaml.cs:898 |
| 1095 | _snapshot.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1082 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enum.TryParse<EN_MANUAL_INSPECTION_UI_ACTION>(button.Tag as string,out var action) |
| 1082 | if | 조건에 따라 분기합니다: if (sender is not Button button &#124;&#124; !Enum.TryParse<EN_MANUAL_INSPECTION_UI_ACTION>(button.Tag as string,out var action)) |
| 1082 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1083 | if | 조건에 따라 분기합니다: if (action is EN_MANUAL_INSPECTION_UI_ACTION.Move or EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure or EN_MANUAL_INSPECTION_UI_ACTION.Measure) |
| 1085 | local-declaration | 지역 변수를 선언합니다: var selected=action!=EN_MANUAL_INSPECTION_UI_ACTION.Measure && _selected.Count>0; |
| 1085 | variable-initializer | 변수의 초기값을 지정합니다: selected=action!=EN_MANUAL_INSPECTION_UI_ACTION.Measure && _selected.Count>0 |
| 1086 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.ToArray() |
| 1086 | conditional-expression | 조건에 따라 결과식을 선택합니다: selected?_selected.ToArray():FocusPoint is null?[]:new[]{FocusPoint.Key} |
| 1086 | conditional-expression | 조건에 따라 결과식을 선택합니다: FocusPoint is null?[]:new[]{FocusPoint.Key} |
| 1086 | local-declaration | 지역 변수를 선언합니다: var keys=selected?_selected.ToArray():FocusPoint is null?[]:new[]{FocusPoint.Key}; |
| 1086 | variable-initializer | 변수의 초기값을 지정합니다: keys=selected?_selected.ToArray():FocusPoint is null?[]:new[]{FocusPoint.Key} |
| 1087 | await | 비동기 완료를 기다립니다: await ConfirmOperation(action,keys,_snapshot.Version,selected?Value(MeasurementModeCombo,"P2P"):"P2P") |
| 1087 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ConfirmOperation(action,keys,_snapshot.Version,selected?Value(MeasurementModeCombo,"P2P"):"P2P") |
| 1087 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Value(MeasurementModeCombo,"P2P") |
| 1087 | conditional-expression | 조건에 따라 결과식을 선택합니다: selected?Value(MeasurementModeCombo,"P2P"):"P2P" |
| 1087 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1089 | if | 조건에 따라 분기합니다: if (action==EN_MANUAL_INSPECTION_UI_ACTION.RetryRemaining) |
| 1091 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Request() |
| 1091 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StackPanel() |
| 1091 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: panel.Children.Add(Label($"남은 {_snapshot.RemainingCount:N0}점으로 이동 후 측정합니다.")) |
| 1091 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Label($"남은 {_snapshot.RemainingCount:N0}점으로 이동 후 측정합니다.") |
| 1091 | local-declaration | 지역 변수를 선언합니다: var request=Request(); |
| 1091 | local-declaration | 지역 변수를 선언합니다: var panel=new StackPanel(); |
| 1091 | variable-initializer | 변수의 초기값을 지정합니다: request=Request() |
| 1091 | variable-initializer | 변수의 초기값을 지정합니다: panel=new StackPanel() |
| 1092 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Confirm("남은 위치 이동 후 재측정",panel,"이동 후 재측정") |
| 1092 | if | 조건에 따라 분기합니다: if (!Confirm("남은 위치 이동 후 재측정",panel,"이동 후 재측정")) |
| 1092 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1093 | await | 비동기 완료를 기다립니다: await Execute(action,request) |
| 1093 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Execute(action,request) |
| 1093 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1095 | await | 비동기 완료를 기다립니다: await Execute(action,Request(action==EN_MANUAL_INSPECTION_UI_ACTION.ExportCsv?_snapshot.Points.Select(p=>p.Key):null)) |
| 1095 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Execute(action,Request(action==EN_MANUAL_INSPECTION_UI_ACTION.ExportCsv?_snapshot.Points.Select(p=>p.Key):null)) |
| 1095 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Request(action==EN_MANUAL_INSPECTION_UI_ACTION.ExportCsv?_snapshot.Points.Select(p=>p.Key):null) |
| 1095 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Select(p=>p.Key) |
| 1095 | conditional-expression | 조건에 따라 결과식을 선택합니다: action==EN_MANUAL_INSPECTION_UI_ACTION.ExportCsv?_snapshot.Points.Select(p=>p.Key):null |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Action_Click"]
 N0["L1082 if"]
 M -->|포함| N0
 N1["L1083 if"]
 M -->|포함| N1
 N2["L1089 if"]
 M -->|포함| N2
 N3["L1092 if"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ActionTitle` · L1098–1108

[Drilling.UI/Views/CManualInspectionView.xaml.cs:1098–1108](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1098-L1108)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionView.ActionTitle(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| action | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1107 | action.ToString | resolved · 동적 구현 선택 가능 | string System.Enum.ToString() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1098 | switch-expression | 값별 결과식을 선택합니다: action switch { EN_MANUAL_INSPECTION_UI_ACTION.Refresh or EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe => "결과 새로고침", EN_MANUAL_INSPECTION_UI_ACTION.Calculate => "현재 Cell CSV 저장 사용", EN_MANUAL_INSPECTION_UI_ACTION.Validate => " |
| 1107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: action.ToString() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ActionTitle"]
 N0["L1098 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DescribeAction` · L1109–1122

[Drilling.UI/Views/CManualInspectionView.xaml.cs:1109–1122](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1109-L1122)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionView.DescribeAction(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiSnapshot, int) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| action | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION | None | False /  |
| snapshot | Drilling.UI.Views.CManualInspectionUiSnapshot | None | False /  |
| count | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [tests/ManualInspection/UiHarness/OffsetInitCases.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/OffsetInitCases.cs#L21-L21) | CManualInspectionView.DescribeAction | False |
| [tests/ManualInspection/UiHarness/Program.cs:282–282](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/Program.cs#L282-L282) | CManualInspectionView.DescribeAction | False |
| [tests/ManualInspection/UiHarness/Program.cs:293–293](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/Program.cs#L293-L293) | CManualInspectionView.DescribeAction | False |
| [tests/ManualInspection/UiHarness/Program.cs:294–294](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/Program.cs#L294-L294) | CManualInspectionView.DescribeAction | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1109 | switch-expression | 값별 결과식을 선택합니다: action switch { EN_MANUAL_INSPECTION_UI_ACTION.Refresh => "현재 표시한 자료를 다시 읽으며, 파일 작업 중에는 원래 작업 복귀 지점과 현재 측정을 유지합니다. 새 자료의 미적용 후보는 적용 전 재검증해야 하며, 새로고침은 장비를 이동하지 않고 보정 파일도 저장하지 않습니다.", EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe |
| 1112 | conditional-expression | 조건에 따라 결과식을 선택합니다: snapshot.CanReturnToPreviousWorkspace ? "파일 불러오기 전 작업으로 돌아갑니다. 현재 활성 보정과 실제 Stage 위치는 원복하지 않습니다." : "현재 Recipe의 측정 결과와 활성 보정값을 다시 확인합니다. 장비 이동이나 보정 저장은 실행하지 않습니다." |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DescribeAction"]
 N0["L1109 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ConfirmOperation` · L1124–1150

[Drilling.UI/Views/CManualInspectionView.xaml.cs:1124–1150](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1124-L1150)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionView.ConfirmOperation(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, System.Collections.Generic.IEnumerable<string>, long, string) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| action | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION | None | False /  |
| keys | System.Collections.Generic.IEnumerable<string> | None | False /  |
| expectedVersion | long | None | False /  |
| mode | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1077–1078](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1077-L1078) | ConfirmOperation | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1087–1087](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1087-L1087) | ConfirmOperation | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1127 | ShowMessage | resolved | void Drilling.UI.Views.CManualInspectionView.ShowMessage(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1311 |
| 1128 | ShowMessage | resolved | void Drilling.UI.Views.CManualInspectionView.ShowMessage(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1311 |
| 1129 | ShowMessage | resolved | void Drilling.UI.Views.CManualInspectionView.ShowMessage(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1311 |
| 1130 | keys.Distinct(StringComparer.Ordinal).Where(k => _points.TryGetValue(k, out var p) && !p.IsMasked).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1130 | keys.Distinct(StringComparer.Ordinal).Where | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Where<string>(System.Func<string, bool>) |
| 1130 | keys.Distinct | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Distinct<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1130 | _points.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.TryGetValue(string, out Drilling.UI.Views.CManualInspectionUiPoint) |
| 1131 | ShowMessage | resolved | void Drilling.UI.Views.CManualInspectionView.ShowMessage(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1311 |
| 1135 | ExpandFlyingKeys | resolved | string[] Drilling.UI.Views.CManualInspectionView.ExpandFlyingKeys(System.Collections.Generic.IEnumerable<string>) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1152 |
| 1137 | Request | resolved | Drilling.UI.Views.CManualInspectionUiRequest Drilling.UI.Views.CManualInspectionView.Request(System.Collections.Generic.IEnumerable<string>?, long?) · Drilling.UI/Views/CManualInspectionView.xaml.cs:898 |
| 1138 | Execute | resolved | System.Threading.Tasks.Task<bool> Drilling.UI.Views.CManualInspectionView.Execute(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest?) · Drilling.UI/Views/CManualInspectionView.xaml.cs:969 |
| 1140 | new StackPanel | unresolved | None |
| 1141 | panel.Children.Add | unresolved | None |
| 1141 | Label | resolved | TextBlock Drilling.UI.Views.CManualInspectionView.Label(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:724 |
| 1142 | panel.Children.Add | unresolved | None |
| 1142 | Label | resolved | TextBlock Drilling.UI.Views.CManualInspectionView.Label(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:724 |
| 1142 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 1142 | actual.Take | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Take<string>(int) |
| 1143 | panel.Children.Add | unresolved | None |
| 1143 | Label | resolved | TextBlock Drilling.UI.Views.CManualInspectionView.Label(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:724 |
| 1146 | panel.Children.Add | unresolved | None |
| 1146 | Label | resolved | TextBlock Drilling.UI.Views.CManualInspectionView.Label(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:724 |
| 1147 | Confirm | candidate | OverloadResolutionFailure |
| 1148 | ShowMessage | resolved | void Drilling.UI.Views.CManualInspectionView.ShowMessage(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1311 |
| 1149 | Execute | resolved | System.Threading.Tasks.Task<bool> Drilling.UI.Views.CManualInspectionView.Execute(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest?) · Drilling.UI/Views/CManualInspectionView.xaml.cs:969 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1126 | if | 조건에 따라 분기합니다: if (action==EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasureCorrect) |
| 1127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowMessage("이동 후 측정한 뒤 일괄 보정을 사용하세요.") |
| 1127 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowMessage("동작 중입니다. 완료 또는 중지 후 조작하세요.") |
| 1128 | if | 조건에 따라 분기합니다: if (Busy) |
| 1128 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowMessage("작업 메뉴를 연 뒤 기준이 바뀌었습니다. 다시 선택하세요.") |
| 1129 | if | 조건에 따라 분기합니다: if (expectedVersion != _snapshot.Version) |
| 1129 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Distinct(StringComparer.Ordinal).Where(k => _points.TryGetValue(k, out var p) && !p.IsMasked).ToArray() |
| 1130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Distinct(StringComparer.Ordinal).Where(k => _points.TryGetValue(k, out var p) && !p.IsMasked) |
| 1130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Distinct(StringComparer.Ordinal) |
| 1130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _points.TryGetValue(k, out var p) |
| 1130 | local-declaration | 지역 변수를 선언합니다: var requested = keys.Distinct(StringComparer.Ordinal).Where(k => _points.TryGetValue(k, out var p) && !p.IsMasked).ToArray(); |
| 1130 | variable-initializer | 변수의 초기값을 지정합니다: requested = keys.Distinct(StringComparer.Ordinal).Where(k => _points.TryGetValue(k, out var p) && !p.IsMasked).ToArray() |
| 1131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowMessage("이동·측정할 위치를 선택하세요.") |
| 1131 | if | 조건에 따라 분기합니다: if (requested.Length == 0) |
| 1131 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1132 | local-declaration | 지역 변수를 선언합니다: var actual = requested; |
| 1132 | variable-initializer | 변수의 초기값을 지정합니다: actual = requested |
| 1133 | if | 조건에 따라 분기합니다: if (mode == "FLYING" && action != EN_MANUAL_INSPECTION_UI_ACTION.Move) |
| 1135 | assignment | 값을 대상에 대입합니다: actual = ExpandFlyingKeys(requested) |
| 1135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExpandFlyingKeys(requested) |
| 1137 | assignment | 값을 대상에 대입합니다: MeasurementMode = mode |
| 1137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Request(actual, expectedVersion) |
| 1137 | local-declaration | 지역 변수를 선언합니다: var request = Request(actual, expectedVersion) with { MeasurementMode = mode }; |
| 1137 | variable-initializer | 변수의 초기값을 지정합니다: request = Request(actual, expectedVersion) with { MeasurementMode = mode } |
| 1138 | await | 비동기 완료를 기다립니다: await Execute(action,request) |
| 1138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Execute(action,request) |
| 1138 | if | 조건에 따라 분기합니다: if (action==EN_MANUAL_INSPECTION_UI_ACTION.Measure) |
| 1138 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1139 | local-declaration | 지역 변수를 선언합니다: var title = action switch { EN_MANUAL_INSPECTION_UI_ACTION.Move => "이동만", EN_MANUAL_INSPECTION_UI_ACTION.Measure => "현재 위치 측정", _ => "이동 후 측정" }; |
| 1139 | switch-expression | 값별 결과식을 선택합니다: action switch { EN_MANUAL_INSPECTION_UI_ACTION.Move => "이동만", EN_MANUAL_INSPECTION_UI_ACTION.Measure => "현재 위치 측정", _ => "이동 후 측정" } |
| 1139 | variable-initializer | 변수의 초기값을 지정합니다: title = action switch { EN_MANUAL_INSPECTION_UI_ACTION.Move => "이동만", EN_MANUAL_INSPECTION_UI_ACTION.Measure => "현재 위치 측정", _ => "이동 후 측정" } |
| 1140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StackPanel() |
| 1140 | local-declaration | 지역 변수를 선언합니다: var panel = new StackPanel(); |
| 1140 | variable-initializer | 변수의 초기값을 지정합니다: panel = new StackPanel() |
| 1141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: panel.Children.Add(Label($"{(_snapshot.IsSimulation ? "SIM · 설비 명령 없음" : "실제 설비 작업")}\nRecipe {_snapshot.RecipeId} · Run {_snapshot.RunId}\n선택 {requested.Length:N0}점 → 실행 {actual.Length:N0}점 · {mode}")) |
| 1141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Label($"{(_snapshot.IsSimulation ? "SIM · 설비 명령 없음" : "실제 설비 작업")}\nRecipe {_snapshot.RecipeId} · Run {_snapshot.RunId}\n선택 {requested.Length:N0}점 → 실행 {actual.Length:N0}점 · {mode}") |
| 1141 | conditional-expression | 조건에 따라 결과식을 선택합니다: _snapshot.IsSimulation ? "SIM · 설비 명령 없음" : "실제 설비 작업" |
| 1142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: panel.Children.Add(Label(string.Join("\n", actual.Take(12)) + (actual.Length > 12 ? $"\n… 전체 {actual.Length:N0}점" : ""))) |
| 1142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Label(string.Join("\n", actual.Take(12)) + (actual.Length > 12 ? $"\n… 전체 {actual.Length:N0}점" : "")) |
| 1142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("\n", actual.Take(12)) |
| 1142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: actual.Take(12) |
| 1142 | conditional-expression | 조건에 따라 결과식을 선택합니다: actual.Length > 12 ? $"\n… 전체 {actual.Length:N0}점" : "" |
| 1143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: panel.Children.Add(Label(action == EN_MANUAL_INSPECTION_UI_ACTION.Move ? "선택 위치로 순서대로 이동합니다. 측정과 보정은 하지 않습니다." : "새 측정 결과만 취득합니다. 측정 완료 후 일괄 보정을 별도로 실행하세요.")) |
| 1143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Label(action == EN_MANUAL_INSPECTION_UI_ACTION.Move ? "선택 위치로 순서대로 이동합니다. 측정과 보정은 하지 않습니다." : "새 측정 결과만 취득합니다. 측정 완료 후 일괄 보정을 별도로 실행하세요.") |
| 1143 | conditional-expression | 조건에 따라 결과식을 선택합니다: action == EN_MANUAL_INSPECTION_UI_ACTION.Move ? "선택 위치로 순서대로 이동합니다. 측정과 보정은 하지 않습니다." : "새 측정 결과만 취득합니다. 측정 완료 후 일괄 보정을 별도로 실행하세요." |
| 1145 | if | 조건에 따라 분기합니다: if (_snapshot.HasIncomplete) |
| 1146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: panel.Children.Add(Label("새 작업을 시작하면 이전 잔여 목록 대신 지금 선택한 위치를 실행합니다. 완료한 측정과 실패 이력은 보존합니다.")) |
| 1146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Label("새 작업을 시작하면 이전 잔여 목록 대신 지금 선택한 위치를 실행합니다. 완료한 측정과 실패 이력은 보존합니다.") |
| 1147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Confirm(title, panel, title + " 실행") |
| 1147 | if | 조건에 따라 분기합니다: if (!Confirm(title, panel, title + " 실행")) |
| 1147 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowMessage("대상 확인 중 작업 기준이 바뀌었습니다. 다시 선택하세요.") |
| 1148 | if | 조건에 따라 분기합니다: if (_snapshot.Version != expectedVersion) |
| 1148 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1149 | await | 비동기 완료를 기다립니다: await Execute(action, request) |
| 1149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Execute(action, request) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ConfirmOperation"]
 N0["L1126 if"]
 M -->|포함| N0
 N1["L1128 if"]
 M -->|포함| N1
 N2["L1129 if"]
 M -->|포함| N2
 N3["L1131 if"]
 M -->|포함| N3
 N4["L1133 if"]
 M -->|포함| N4
 N5["L1138 if"]
 M -->|포함| N5
 N6["L1139 switch-expression"]
 M -->|포함| N6
 N7["L1145 if"]
 M -->|포함| N7
 N8["L1147 if"]
 M -->|포함| N8
 N9["L1148 if"]
 M -->|포함| N9
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExpandFlyingKeys` · L1152–1156

[Drilling.UI/Views/CManualInspectionView.xaml.cs:1152–1156](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1152-L1156)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string[] Drilling.UI.Views.CManualInspectionView.ExpandFlyingKeys(System.Collections.Generic.IEnumerable<string>) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string[] |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| selected | System.Collections.Generic.IEnumerable<string> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1135–1135](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1135-L1135) | ExpandFlyingKeys | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1154 | selected.Where(_points.ContainsKey).Select(k => _points[k]).Select(p => (p.CellNo, p.HeadNo, p.Row, p.BeamNo)).ToHashSet | resolved | System.Collections.Generic.HashSet<(int CellNo, int HeadNo, int Row, int BeamNo)> System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo, int Row, int BeamNo)>.ToHashSet<(int CellNo, int HeadNo, int Row, int BeamNo)>() |
| 1154 | selected.Where(_points.ContainsKey).Select(k => _points[k]).Select | resolved | System.Collections.Generic.IEnumerable<(int CellNo, int HeadNo, int Row, int BeamNo)> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int HeadNo, int Row, int BeamNo)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, (int CellNo, int HeadNo, int Row, int BeamNo)>) |
| 1154 | selected.Where(_points.ContainsKey).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<string>.Select<string, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<string, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 1154 | selected.Where | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Where<string>(System.Func<string, bool>) |
| 1155 | _snapshot.Points.Where(p => !p.IsMasked && groups.Contains((p.CellNo, p.HeadNo, p.Row, p.BeamNo))).Select(p => p.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1155 | _snapshot.Points.Where(p => !p.IsMasked && groups.Contains((p.CellNo, p.HeadNo, p.Row, p.BeamNo))).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 1155 | _snapshot.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 1155 | groups.Contains | resolved | bool System.Collections.Generic.HashSet<(int CellNo, int HeadNo, int Row, int BeamNo)>.Contains((int CellNo, int HeadNo, int Row, int BeamNo)) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.Where(_points.ContainsKey).Select(k => _points[k]).Select(p => (p.CellNo, p.HeadNo, p.Row, p.BeamNo)).ToHashSet() |
| 1154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.Where(_points.ContainsKey).Select(k => _points[k]).Select(p => (p.CellNo, p.HeadNo, p.Row, p.BeamNo)) |
| 1154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.Where(_points.ContainsKey).Select(k => _points[k]) |
| 1154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.Where(_points.ContainsKey) |
| 1154 | local-declaration | 지역 변수를 선언합니다: var groups = selected.Where(_points.ContainsKey).Select(k => _points[k]).Select(p => (p.CellNo, p.HeadNo, p.Row, p.BeamNo)).ToHashSet(); |
| 1154 | variable-initializer | 변수의 초기값을 지정합니다: groups = selected.Where(_points.ContainsKey).Select(k => _points[k]).Select(p => (p.CellNo, p.HeadNo, p.Row, p.BeamNo)).ToHashSet() |
| 1155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(p => !p.IsMasked && groups.Contains((p.CellNo, p.HeadNo, p.Row, p.BeamNo))).Select(p => p.Key).ToArray() |
| 1155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(p => !p.IsMasked && groups.Contains((p.CellNo, p.HeadNo, p.Row, p.BeamNo))).Select(p => p.Key) |
| 1155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(p => !p.IsMasked && groups.Contains((p.CellNo, p.HeadNo, p.Row, p.BeamNo))) |
| 1155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Contains((p.CellNo, p.HeadNo, p.Row, p.BeamNo)) |
| 1155 | return | 호출자에게 값 또는 제어를 반환합니다: return _snapshot.Points.Where(p => !p.IsMasked && groups.Contains((p.CellNo, p.HeadNo, p.Row, p.BeamNo))).Select(p => p.Key).ToArray(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CopyReference_Click` · L1158–1165

[Drilling.UI/Views/CManualInspectionView.xaml.cs:1158–1165](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1158-L1165)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.CopyReference_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1160 | _points.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.TryGetValue(string, out Drilling.UI.Views.CManualInspectionUiPoint) |
| 1161 | _selected.Where(k=>k!=reference.Key && _points.TryGetValue(k,out var p) && !p.IsMasked).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1161 | _selected.Where | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Where<string>(System.Func<string, bool>) |
| 1161 | _points.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.TryGetValue(string, out Drilling.UI.Views.CManualInspectionUiPoint) |
| 1162 | ShowMessage | resolved | void Drilling.UI.Views.CManualInspectionView.ShowMessage(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1311 |
| 1163 | string.IsNullOrWhiteSpace | candidate | OverloadResolutionFailure |
| 1163 | CopyReasonInput.Text.Trim | unresolved | None |
| 1164 | Execute | resolved | System.Threading.Tasks.Task<bool> Drilling.UI.Views.CManualInspectionView.Execute(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest?) · Drilling.UI/Views/CManualInspectionView.xaml.cs:969 |
| 1164 | Request | resolved | Drilling.UI.Views.CManualInspectionUiRequest Drilling.UI.Views.CManualInspectionView.Request(System.Collections.Generic.IEnumerable<string>?, long?) · Drilling.UI/Views/CManualInspectionView.xaml.cs:898 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _points.TryGetValue(_representativeKey,out var reference) |
| 1160 | if | 조건에 따라 분기합니다: if (Busy &#124;&#124; _representativeKey is null &#124;&#124; !_points.TryGetValue(_representativeKey,out var reference) &#124;&#124; !(reference.CanCopyAsReference &#124;&#124; reference.CanCopyReferenceState)) |
| 1160 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Where(k=>k!=reference.Key && _points.TryGetValue(k,out var p) && !p.IsMasked).ToArray() |
| 1161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Where(k=>k!=reference.Key && _points.TryGetValue(k,out var p) && !p.IsMasked) |
| 1161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _points.TryGetValue(k,out var p) |
| 1161 | local-declaration | 지역 변수를 선언합니다: var keys=_selected.Where(k=>k!=reference.Key && _points.TryGetValue(k,out var p) && !p.IsMasked).ToArray(); |
| 1161 | variable-initializer | 변수의 초기값을 지정합니다: keys=_selected.Where(k=>k!=reference.Key && _points.TryGetValue(k,out var p) && !p.IsMasked).ToArray() |
| 1162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowMessage("대표점 이외의 대상을 선택하세요.") |
| 1162 | if | 조건에 따라 분기합니다: if (keys.Length==0) |
| 1162 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(CopyReasonInput.Text) |
| 1163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CopyReasonInput.Text.Trim() |
| 1163 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(CopyReasonInput.Text)?"대표값 동일 반영":CopyReasonInput.Text.Trim() |
| 1163 | local-declaration | 지역 변수를 선언합니다: var reason=string.IsNullOrWhiteSpace(CopyReasonInput.Text)?"대표값 동일 반영":CopyReasonInput.Text.Trim(); |
| 1163 | variable-initializer | 변수의 초기값을 지정합니다: reason=string.IsNullOrWhiteSpace(CopyReasonInput.Text)?"대표값 동일 반영":CopyReasonInput.Text.Trim() |
| 1164 | assignment | 값을 대상에 대입합니다: Reason=reason |
| 1164 | await | 비동기 완료를 기다립니다: await Execute(EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,Request(keys) with {Reason=reason}) |
| 1164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Execute(EN_MANUAL_INSPECTION_UI_ACTION.CopyReference,Request(keys) with {Reason=reason}) |
| 1164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Request(keys) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CopyReference_Click"]
 N0["L1160 if"]
 M -->|포함| N0
 N1["L1162 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InputMeasurementValues` · L1167–1200

[Drilling.UI/Views/CManualInspectionView.xaml.cs:1167–1200](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1167-L1200)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionView.InputMeasurementValues(string, long) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| key | string | None | False /  |
| expectedVersion | long | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1170 | _points.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.TryGetValue(string, out Drilling.UI.Views.CManualInspectionUiPoint) |
| 1171 | ShowMessage | resolved | void Drilling.UI.Views.CManualInspectionView.ShowMessage(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1311 |
| 1174 | RefreshButtons | resolved | void Drilling.UI.Views.CManualInspectionView.RefreshButtons() · Drilling.UI/Views/CManualInspectionView.xaml.cs:581 |
| 1177 | Input | resolved | string? Input(string, double?) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1192 |
| 1179 | Input | resolved | string? Input(string, double?) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1192 |
| 1182 | ShowMessage | resolved | void Drilling.UI.Views.CManualInspectionView.ShowMessage(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1311 |
| 1183 | RefreshButtons | resolved | void Drilling.UI.Views.CManualInspectionView.RefreshButtons() · Drilling.UI/Views/CManualInspectionView.xaml.cs:581 |
| 1184 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1185 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionView.Refresh() · Drilling.UI/Views/CManualInspectionView.xaml.cs:292 |
| 1185 | ShowMessage | resolved | void Drilling.UI.Views.CManualInspectionView.ShowMessage(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1311 |
| 1186 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 1186 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1187 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 1187 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1188 | ShowMessage | resolved | void Drilling.UI.Views.CManualInspectionView.ShowMessage(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1311 |
| 1189 | Execute | resolved | System.Threading.Tasks.Task<bool> Drilling.UI.Views.CManualInspectionView.Execute(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest?) · Drilling.UI/Views/CManualInspectionView.xaml.cs:969 |
| 1189 | Request | resolved | Drilling.UI.Views.CManualInspectionUiRequest Drilling.UI.Views.CManualInspectionView.Request(System.Collections.Generic.IEnumerable<string>?, long?) · Drilling.UI/Views/CManualInspectionView.xaml.cs:898 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1169 | if | 조건에 따라 분기합니다: if (Busy &#124;&#124; _controller is null &#124;&#124; expectedVersion != _controller.Snapshot.Version &#124;&#124; _snapshot.IsOffsetEditPending &#124;&#124; !_points.TryGetValue(key, out var point) &#124;&#124; point.IsMasked) |
| 1170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _points.TryGetValue(key, out var point) |
| 1171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowMessage("현재 측정 기준과 선택점을 확인한 뒤 편차를 입력하세요.") |
| 1171 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1172 | local-declaration | 지역 변수를 선언합니다: var controller = _controller; |
| 1172 | variable-initializer | 변수의 초기값을 지정합니다: controller = _controller |
| 1173 | local-declaration | 지역 변수를 선언합니다: string? xText = null, yText = null; |
| 1173 | variable-initializer | 변수의 초기값을 지정합니다: xText = null |
| 1173 | variable-initializer | 변수의 초기값을 지정합니다: yText = null |
| 1174 | assignment | 값을 대상에 대입합니다: _actionConfirmationPending = true |
| 1174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshButtons() |
| 1175 | try | 예외 처리 범위입니다: try |
| 1177 | assignment | 값을 대상에 대입합니다: xText = Input("X 편차 · µm · " + point.Identity, point.WorkingXUm) |
| 1177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Input("X 편차 · µm · " + point.Identity, point.WorkingXUm) |
| 1178 | if | 조건에 따라 분기합니다: if (xText is null) |
| 1178 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1179 | assignment | 값을 대상에 대입합니다: yText = Input("Y 편차 · µm · " + point.Identity, point.WorkingYUm) |
| 1179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Input("Y 편차 · µm · " + point.Identity, point.WorkingYUm) |
| 1180 | if | 조건에 따라 분기합니다: if (yText is null) |
| 1180 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1182 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowMessage("편차 입력창을 열지 못했습니다. " + error.Message) |
| 1182 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 1182 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1183 | assignment | 값을 대상에 대입합니다: _actionConfirmationPending = false |
| 1183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshButtons() |
| 1183 | finally | 종료 정리 구간입니다: finally |
| 1184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(controller, _controller) |
| 1184 | if | 조건에 따라 분기합니다: if (!ReferenceEquals(controller, _controller) &#124;&#124; expectedVersion != controller.Snapshot.Version &#124;&#124; Busy) |
| 1185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 1185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowMessage("입력 중 측정 기준이 바뀌었습니다. 현재 자료를 확인한 뒤 다시 입력하세요.") |
| 1185 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(xText, NumberStyles.Float, CultureInfo.InvariantCulture, out var x) |
| 1186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(x) |
| 1186 | if | 조건에 따라 분기합니다: if (!double.TryParse(xText, NumberStyles.Float, CultureInfo.InvariantCulture, out var x) &#124;&#124; !double.IsFinite(x) &#124;&#124; !double.TryParse(yText, NumberStyles.Float, CultureInfo.InvariantCulture, out var y) &#124;&#124; !double.IsFinite(y)) |
| 1187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(yText, NumberStyles.Float, CultureInfo.InvariantCulture, out var y) |
| 1187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(y) |
| 1188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowMessage("X/Y 편차는 유효한 숫자로 입력하세요. 값이 없으면 0으로 만들지 않습니다.") |
| 1188 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Request([key], expectedVersion) |
| 1189 | await | 비동기 완료를 기다립니다: await Execute(EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement, Request([key], expectedVersion) with { ForcedXUm = x, ForcedYUm = y, Reason = "사용자 키패드 편차 입력 · 수동 OK 확정" }) |
| 1189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Execute(EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement, Request([key], expectedVersion) with { ForcedXUm = x, ForcedYUm = y, Reason = "사용자 키패드 편차 입력 · 수동 OK 확정" }) |
| 1190 | assignment | 값을 대상에 대입합니다: ForcedXUm = x |
| 1190 | assignment | 값을 대상에 대입합니다: ForcedYUm = y |
| 1190 | assignment | 값을 대상에 대입합니다: Reason = "사용자 키패드 편차 입력 · 수동 OK 확정" |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["InputMeasurementValues"]
 N0["L1169 if"]
 M -->|포함| N0
 N1["L1175 try"]
 M -->|포함| N1
 N2["L1178 if"]
 N1 -->|포함| N2
 N3["L1180 if"]
 N1 -->|포함| N3
 N4["L1182 catch"]
 N1 -->|포함| N4
 N5["L1183 finally"]
 N1 -->|포함| N5
 N6["L1184 if"]
 M -->|포함| N6
 N7["L1186 if"]
 M -->|포함| N7
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Input` · L1192–1199

[Drilling.UI/Views/CManualInspectionView.xaml.cs:1192–1199](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1192-L1199)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Input(string, double?) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| prompt | string | None | False /  |
| current | double? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1177–1177](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1177-L1177) | Input | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1179–1179](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1179-L1179) | Input | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1194 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1194 | number.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 1195 | NumericInputForTesting | resolved · 동적 구현 선택 가능 | string? System.Func<string, string, string?>.Invoke(string, string) |
| 1196 | new CValueInputDialog | candidate | OverloadResolutionFailure |
| 1197 | Window.GetWindow | unresolved | None |
| 1198 | dialog.ShowDialog | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(number) |
| 1194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: number.ToString("G17", CultureInfo.InvariantCulture) |
| 1194 | conditional-expression | 조건에 따라 결과식을 선택합니다: current is double number && double.IsFinite(number) ? number.ToString("G17", CultureInfo.InvariantCulture) : "" |
| 1194 | local-declaration | 지역 변수를 선언합니다: var value = current is double number && double.IsFinite(number) ? number.ToString("G17", CultureInfo.InvariantCulture) : ""; |
| 1194 | variable-initializer | 변수의 초기값을 지정합니다: value = current is double number && double.IsFinite(number) ? number.ToString("G17", CultureInfo.InvariantCulture) : "" |
| 1195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NumericInputForTesting(prompt, value) |
| 1195 | if | 조건에 따라 분기합니다: if (NumericInputForTesting is not null) |
| 1195 | return | 호출자에게 값 또는 제어를 반환합니다: return NumericInputForTesting(prompt, value); |
| 1196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CValueInputDialog(prompt, value, EN_RECIPE_DATA_TYPE.Double, -1_000_000, 1_000_000) { Owner = Window.GetWindow(this) } |
| 1196 | local-declaration | 지역 변수를 선언합니다: var dialog = new CValueInputDialog(prompt, value, EN_RECIPE_DATA_TYPE.Double, -1_000_000, 1_000_000) { Owner = Window.GetWindow(this) }; |
| 1196 | variable-initializer | 변수의 초기값을 지정합니다: dialog = new CValueInputDialog(prompt, value, EN_RECIPE_DATA_TYPE.Double, -1_000_000, 1_000_000) { Owner = Window.GetWindow(this) } |
| 1197 | assignment | 값을 대상에 대입합니다: Owner = Window.GetWindow(this) |
| 1197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Window.GetWindow(this) |
| 1198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dialog.ShowDialog() |
| 1198 | conditional-expression | 조건에 따라 결과식을 선택합니다: dialog.ShowDialog() == true ? dialog.ResultValue : null |
| 1198 | return | 호출자에게 값 또는 제어를 반환합니다: return dialog.ShowDialog() == true ? dialog.ResultValue : null; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Input"]
 N0["L1195 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Rollback_Click` · L1204–1205

[Drilling.UI/Views/CManualInspectionView.xaml.cs:1204–1205](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1204-L1205)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.Rollback_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1205 | Execute | resolved | System.Threading.Tasks.Task<bool> Drilling.UI.Views.CManualInspectionView.Execute(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest?) · Drilling.UI/Views/CManualInspectionView.xaml.cs:969 |
| 1205 | Request | resolved | Drilling.UI.Views.CManualInspectionUiRequest Drilling.UI.Views.CManualInspectionView.Request(System.Collections.Generic.IEnumerable<string>?, long?) · Drilling.UI/Views/CManualInspectionView.xaml.cs:898 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1205 | await | 비동기 완료를 기다립니다: await Execute(EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets,Request()) |
| 1205 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Execute(EN_MANUAL_INSPECTION_UI_ACTION.UndoOffsets,Request()) |
| 1205 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Request() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Limits_Click` · L1209–1213

[Drilling.UI/Views/CManualInspectionView.xaml.cs:1209–1213](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1209-L1213)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.Limits_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1211 | Execute | resolved | System.Threading.Tasks.Task<bool> Drilling.UI.Views.CManualInspectionView.Execute(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest?) · Drilling.UI/Views/CManualInspectionView.xaml.cs:969 |
| 1211 | Request | resolved | Drilling.UI.Views.CManualInspectionUiRequest Drilling.UI.Views.CManualInspectionView.Request(System.Collections.Generic.IEnumerable<string>?, long?) · Drilling.UI/Views/CManualInspectionView.xaml.cs:898 |
| 1211 | Number | candidate | OverloadResolutionFailure |
| 1211 | Number | candidate | OverloadResolutionFailure |
| 1211 | Number | candidate | OverloadResolutionFailure |
| 1212 | ShowMessage | resolved | void Drilling.UI.Views.CManualInspectionView.ShowMessage(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1311 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1211 | assignment | 값을 대상에 대입합니다: DeltaLimitUm=Number(DeltaLimitInput) |
| 1211 | assignment | 값을 대상에 대입합니다: TotalLimitUm=Number(TotalLimitInput) |
| 1211 | assignment | 값을 대상에 대입합니다: ScannerFieldMm=Number(FieldLimitInput) |
| 1211 | await | 비동기 완료를 기다립니다: await Execute(EN_MANUAL_INSPECTION_UI_ACTION.UpdateLimits,Request() with {DeltaLimitUm=Number(DeltaLimitInput),TotalLimitUm=Number(TotalLimitInput),ScannerFieldMm=Number(FieldLimitInput)}) |
| 1211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Execute(EN_MANUAL_INSPECTION_UI_ACTION.UpdateLimits,Request() with {DeltaLimitUm=Number(DeltaLimitInput),TotalLimitUm=Number(TotalLimitInput),ScannerFieldMm=Number(FieldLimitInput)}) |
| 1211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Request() |
| 1211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number(DeltaLimitInput) |
| 1211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number(TotalLimitInput) |
| 1211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number(FieldLimitInput) |
| 1211 | try | 예외 처리 범위입니다: try |
| 1212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowMessage(error.Message) |
| 1212 | catch | 지정 예외를 처리합니다: catch (Exception error) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Limits_Click"]
 N0["L1211 try"]
 M -->|포함| N0
 N1["L1212 catch"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Levels_Click` · L1215–1245

[Drilling.UI/Views/CManualInspectionView.xaml.cs:1215–1245](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1215-L1245)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.Levels_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:218–218](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L218-L218) | Levels_Click | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1218 | LevelSettingsPanel.Children.Clear | unresolved | None |
| 1219 | new ComboBox | unresolved | None |
| 1219 | FindResource | unresolved | None |
| 1220 | SetChoices | resolved | void Drilling.UI.Views.CManualInspectionView.SetChoices(ComboBox, System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionView.Choice>, string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:161 |
| 1220 | new | resolved | Drilling.UI.Views.CManualInspectionView.Choice.Choice(string, string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:20 |
| 1220 | new | resolved | Drilling.UI.Views.CManualInspectionView.Choice.Choice(string, string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:20 |
| 1220 | LevelSettingsPanel.Children.Add | unresolved | None |
| 1221 | new Grid | unresolved | None |
| 1221 | new Thickness | unresolved | None |
| 1222 | grid.ColumnDefinitions.Add | unresolved | None |
| 1222 | new | unresolved | None |
| 1222 | new GridLength | unresolved | None |
| 1222 | grid.ColumnDefinitions.Add | unresolved | None |
| 1222 | new | unresolved | None |
| 1222 | new GridLength | unresolved | None |
| 1222 | grid.ColumnDefinitions.Add | unresolved | None |
| 1222 | new | unresolved | None |
| 1222 | new GridLength | unresolved | None |
| 1223 | grid.RowDefinitions.Add | unresolved | None |
| 1223 | new | unresolved | None |
| 1225 | Add | candidate | OverloadResolutionFailure |
| 1225 | Label | resolved | TextBlock Drilling.UI.Views.CManualInspectionView.Label(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:724 |
| 1225 | Add | candidate | OverloadResolutionFailure |
| 1225 | Label | resolved | TextBlock Drilling.UI.Views.CManualInspectionView.Label(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:724 |
| 1225 | Add | candidate | OverloadResolutionFailure |
| 1225 | Label | resolved | TextBlock Drilling.UI.Views.CManualInspectionView.Label(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:724 |
| 1226 | new List<TextBox> | resolved | System.Collections.Generic.List<TextBox>.List() |
| 1226 | new List<TextBox> | resolved | System.Collections.Generic.List<TextBox>.List() |
| 1229 | grid.RowDefinitions.Add | unresolved | None |
| 1229 | new | unresolved | None |
| 1229 | Add | candidate | OverloadResolutionFailure |
| 1229 | Label | resolved | TextBlock Drilling.UI.Views.CManualInspectionView.Label(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:724 |
| 1229 | (i+1).ToString | resolved · 동적 구현 선택 가능 | string int.ToString() |
| 1230 | new TextBox | unresolved | None |
| 1230 | _snapshot.LevelNames.ElementAtOrDefault | resolved | string? System.Collections.Generic.IEnumerable<string>.ElementAtOrDefault<string>(int) |
| 1230 | FindResource | unresolved | None |
| 1230 | new Thickness | unresolved | None |
| 1230 | names.Add | resolved | void System.Collections.Generic.List<TextBox>.Add(TextBox) |
| 1230 | Add | candidate | OverloadResolutionFailure |
| 1231 | new TextBox | unresolved | None |
| 1231 | _snapshot.LevelBoundsUm.ElementAtOrDefault(i).ToString | resolved | string double.ToString(System.IFormatProvider?) |
| 1231 | _snapshot.LevelBoundsUm.ElementAtOrDefault | resolved | double System.Collections.Generic.IEnumerable<double>.ElementAtOrDefault<double>(int) |
| 1231 | FindResource | unresolved | None |
| 1231 | new Thickness | unresolved | None |
| 1231 | bounds.Add | resolved | void System.Collections.Generic.List<TextBox>.Add(TextBox) |
| 1231 | Add | candidate | OverloadResolutionFailure |
| 1232 | Add | candidate | OverloadResolutionFailure |
| 1232 | Label | resolved | TextBlock Drilling.UI.Views.CManualInspectionView.Label(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:724 |
| 1234 | LevelSettingsPanel.Children.Add | unresolved | None |
| 1235 | Button | resolved | Button Drilling.UI.Views.CManualInspectionView.Button(string, System.Action, bool) · Drilling.UI/Views/CManualInspectionView.xaml.cs:725 |
| 1239 | bounds.Select(Number).ToArray | resolved | double[] System.Collections.Generic.IEnumerable<double>.ToArray<double>() |
| 1239 | bounds.Select | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<TextBox>.Select<TextBox, double>(System.Func<TextBox, double>) |
| 1239 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1240 | Execute | resolved | System.Threading.Tasks.Task<bool> Drilling.UI.Views.CManualInspectionView.Execute(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest?) · Drilling.UI/Views/CManualInspectionView.xaml.cs:969 |
| 1240 | Request | resolved | Drilling.UI.Views.CManualInspectionUiRequest Drilling.UI.Views.CManualInspectionView.Request(System.Collections.Generic.IEnumerable<string>?, long?) · Drilling.UI/Views/CManualInspectionView.xaml.cs:898 |
| 1240 | Value | resolved | string Drilling.UI.Views.CManualInspectionView.Value(ComboBox, string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:167 |
| 1240 | ValidatedLevelNames | candidate | OverloadResolutionFailure |
| 1240 | names.Select | resolved | System.Collections.Generic.IEnumerable<> System.Collections.Generic.IEnumerable<TextBox>.Select<TextBox, >(System.Func<TextBox, >) |
| 1242 | ShowMessage | resolved | void Drilling.UI.Views.CManualInspectionView.ShowMessage(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1311 |
| 1244 | LevelSettingsPanel.Children.Add | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1217 | assignment | 값을 대상에 대입합니다: LeftInspectorSection.IsExpanded=true |
| 1217 | assignment | 값을 대상에 대입합니다: LeftPaneTabs.SelectedIndex=4 |
| 1217 | assignment | 값을 대상에 대입합니다: SettingsSection.IsExpanded=true |
| 1217 | assignment | 값을 대상에 대입합니다: SettingsPaneTabs.SelectedIndex=2 |
| 1218 | assignment | 값을 대상에 대입합니다: LevelSettingsPanel.Visibility=Visibility.Visible |
| 1218 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LevelSettingsPanel.Children.Clear() |
| 1219 | assignment | 값을 대상에 대입합니다: Style=(Style)FindResource("ManualComboBox") |
| 1219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ComboBox {Style=(Style)FindResource("ManualComboBox")} |
| 1219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FindResource("ManualComboBox") |
| 1219 | local-declaration | 지역 변수를 선언합니다: var metric=new ComboBox {Style=(Style)FindResource("ManualComboBox")}; |
| 1219 | variable-initializer | 변수의 초기값을 지정합니다: metric=new ComboBox {Style=(Style)FindResource("ManualComboBox")} |
| 1220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetChoices(metric,[new("MAX_AXIS","max(&#124;X&#124;, &#124;Y&#124;)"),new("RADIAL","벡터 크기")],_snapshot.LevelMetric) |
| 1220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("MAX_AXIS","max(&#124;X&#124;, &#124;Y&#124;)") |
| 1220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("RADIAL","벡터 크기") |
| 1220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LevelSettingsPanel.Children.Add(metric) |
| 1221 | assignment | 값을 대상에 대입합니다: Margin=new Thickness(0,4,0,4) |
| 1221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Grid{Margin=new Thickness(0,4,0,4)} |
| 1221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Thickness(0,4,0,4) |
| 1221 | local-declaration | 지역 변수를 선언합니다: var grid=new Grid{Margin=new Thickness(0,4,0,4)}; |
| 1221 | variable-initializer | 변수의 초기값을 지정합니다: grid=new Grid{Margin=new Thickness(0,4,0,4)} |
| 1222 | assignment | 값을 대상에 대입합니다: Width=new GridLength(24) |
| 1222 | assignment | 값을 대상에 대입합니다: Width=new GridLength(1,GridUnitType.Star) |
| 1222 | assignment | 값을 대상에 대입합니다: Width=new GridLength(64) |
| 1222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: grid.ColumnDefinitions.Add(new(){Width=new GridLength(24)}) |
| 1222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){Width=new GridLength(24)} |
| 1222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new GridLength(24) |
| 1222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: grid.ColumnDefinitions.Add(new(){Width=new GridLength(1,GridUnitType.Star)}) |
| 1222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){Width=new GridLength(1,GridUnitType.Star)} |
| 1222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new GridLength(1,GridUnitType.Star) |
| 1222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: grid.ColumnDefinitions.Add(new(){Width=new GridLength(64)}) |
| 1222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){Width=new GridLength(64)} |
| 1222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new GridLength(64) |
| 1223 | assignment | 값을 대상에 대입합니다: Height=GridLength.Auto |
| 1223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: grid.RowDefinitions.Add(new(){Height=GridLength.Auto}) |
| 1223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){Height=GridLength.Auto} |
| 1225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Add(Label("L"),0,0) |
| 1225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Label("L") |
| 1225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Add(Label("이름"),0,1) |
| 1225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Label("이름") |
| 1225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Add(Label("상한 µm"),0,2) |
| 1225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Label("상한 µm") |
| 1226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<TextBox>() |
| 1226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<TextBox>() |
| 1226 | local-declaration | 지역 변수를 선언합니다: var names=new List<TextBox>(); |
| 1226 | local-declaration | 지역 변수를 선언합니다: var bounds=new List<TextBox>(); |
| 1226 | variable-initializer | 변수의 초기값을 지정합니다: names=new List<TextBox>() |
| 1226 | variable-initializer | 변수의 초기값을 지정합니다: bounds=new List<TextBox>() |
| 1227 | variable-initializer | 변수의 초기값을 지정합니다: i=0 |
| 1227 | for | 초기화·조건·증감이 있는 반복입니다: for (var i=0; i<4; i++) |
| 1229 | assignment | 값을 대상에 대입합니다: Height=GridLength.Auto |
| 1229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: grid.RowDefinitions.Add(new(){Height=GridLength.Auto}) |
| 1229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){Height=GridLength.Auto} |
| 1229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Add(Label((i+1).ToString()),i+1,0) |
| 1229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Label((i+1).ToString()) |
| 1229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (i+1).ToString() |
| 1230 | assignment | 값을 대상에 대입합니다: Text=_snapshot.LevelNames.ElementAtOrDefault(i)??$"L{i+1}" |
| 1230 | assignment | 값을 대상에 대입합니다: Style=(Style)FindResource("ManualInput") |
| 1230 | assignment | 값을 대상에 대입합니다: Margin=new Thickness(0,2,4,2) |
| 1230 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TextBox {Text=_snapshot.LevelNames.ElementAtOrDefault(i)??$"L{i+1}",Style=(Style)FindResource("ManualInput"),Margin=new Thickness(0,2,4,2)} |
| 1230 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.LevelNames.ElementAtOrDefault(i) |
| 1230 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FindResource("ManualInput") |
| 1230 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Thickness(0,2,4,2) |
| 1230 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: names.Add(name) |
| 1230 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Add(name,i+1,1) |
| 1230 | local-declaration | 지역 변수를 선언합니다: var name=new TextBox {Text=_snapshot.LevelNames.ElementAtOrDefault(i)??$"L{i+1}",Style=(Style)FindResource("ManualInput"),Margin=new Thickness(0,2,4,2)}; |
| 1230 | variable-initializer | 변수의 초기값을 지정합니다: name=new TextBox {Text=_snapshot.LevelNames.ElementAtOrDefault(i)??$"L{i+1}",Style=(Style)FindResource("ManualInput"),Margin=new Thickness(0,2,4,2)} |
| 1231 | assignment | 값을 대상에 대입합니다: Text=_snapshot.LevelBoundsUm.ElementAtOrDefault(i).ToString(CultureInfo.InvariantCulture) |
| 1231 | assignment | 값을 대상에 대입합니다: Style=(Style)FindResource("ManualInput") |
| 1231 | assignment | 값을 대상에 대입합니다: Margin=new Thickness(0,2,0,2) |
| 1231 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TextBox {Text=_snapshot.LevelBoundsUm.ElementAtOrDefault(i).ToString(CultureInfo.InvariantCulture),Style=(Style)FindResource("ManualInput"),Margin=new Thickness(0,2,0,2)} |
| 1231 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.LevelBoundsUm.ElementAtOrDefault(i).ToString(CultureInfo.InvariantCulture) |
| 1231 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.LevelBoundsUm.ElementAtOrDefault(i) |
| 1231 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FindResource("ManualInput") |
| 1231 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Thickness(0,2,0,2) |
| 1231 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bounds.Add(bound) |
| 1231 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Add(bound,i+1,2) |
| 1231 | local-declaration | 지역 변수를 선언합니다: var bound=new TextBox {Text=_snapshot.LevelBoundsUm.ElementAtOrDefault(i).ToString(CultureInfo.InvariantCulture),Style=(Style)FindResource("ManualInput"),Margin=new Thickness(0,2,0,2)}; |
| 1231 | variable-initializer | 변수의 초기값을 지정합니다: bound=new TextBox {Text=_snapshot.LevelBoundsUm.ElementAtOrDefault(i).ToString(CultureInfo.InvariantCulture),Style=(Style)FindResource("ManualInput"),Margin=new Thickness(0,2,0,2)} |
| 1231 | if | 조건에 따라 분기합니다: if (i<3) |
| 1232 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Add(Label("초과"),i+1,2) |
| 1232 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Label("초과") |
| 1232 | else | 앞 조건이 거짓인 경로입니다: else |
| 1234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LevelSettingsPanel.Children.Add(grid) |
| 1235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Button("Level 적용",async()=> { try { var values=bounds.Select(Number).ToArray();if(values[0]>=values[1]&#124;&#124;values[1]>=values[2]) throw new InvalidOperationException("경계값은 작은 순서로 입력하세요."); await Execute(EN_MANUAL_INSPECTION_… |
| 1235 | local-declaration | 지역 변수를 선언합니다: var save=Button("Level 적용",async()=> { try { var values=bounds.Select(Number).ToArray();if(values[0]>=values[1]&#124;&#124;values[1]>=values[2]) throw new InvalidOperationException("경계값은 작은 순서로 입력하세요."); await Execute(EN_MANUAL_INSPECTION_U |
| 1235 | variable-initializer | 변수의 초기값을 지정합니다: save=Button("Level 적용",async()=> { try { var values=bounds.Select(Number).ToArray();if(values[0]>=values[1]&#124;&#124;values[1]>=values[2]) throw new InvalidOperationException("경계값은 작은 순서로 입력하세요."); await Execute(EN_MANUAL_INSPECTION_UI_AC |
| 1237 | try | 예외 처리 범위입니다: try |
| 1239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bounds.Select(Number).ToArray() |
| 1239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bounds.Select(Number) |
| 1239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("경계값은 작은 순서로 입력하세요.") |
| 1239 | if | 조건에 따라 분기합니다: if (values[0]>=values[1]&#124;&#124;values[1]>=values[2]) |
| 1239 | local-declaration | 지역 변수를 선언합니다: var values=bounds.Select(Number).ToArray(); |
| 1239 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("경계값은 작은 순서로 입력하세요."); |
| 1239 | variable-initializer | 변수의 초기값을 지정합니다: values=bounds.Select(Number).ToArray() |
| 1240 | assignment | 값을 대상에 대입합니다: LevelMetric=Value(metric) |
| 1240 | assignment | 값을 대상에 대입합니다: LevelBoundsUm=values |
| 1240 | assignment | 값을 대상에 대입합니다: LevelNames=ValidatedLevelNames(names.Select(n=>n.Text)) |
| 1240 | await | 비동기 완료를 기다립니다: await Execute(EN_MANUAL_INSPECTION_UI_ACTION.UpdateLevels,Request() with {LevelMetric=Value(metric),LevelBoundsUm=values,LevelNames=ValidatedLevelNames(names.Select(n=>n.Text))}) |
| 1240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Execute(EN_MANUAL_INSPECTION_UI_ACTION.UpdateLevels,Request() with {LevelMetric=Value(metric),LevelBoundsUm=values,LevelNames=ValidatedLevelNames(names.Select(n=>n.Text))}) |
| 1240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Request() |
| 1240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Value(metric) |
| 1240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidatedLevelNames(names.Select(n=>n.Text)) |
| 1240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: names.Select(n=>n.Text) |
| 1242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowMessage(error.Message) |
| 1242 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 1244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LevelSettingsPanel.Children.Add(save) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Levels_Click"]
 N0["L1227 for"]
 M -->|포함| N0
 N1["L1231 if"]
 N0 -->|포함| N1
 N2["L1232 else"]
 N1 -->|포함| N2
 N3["L1237 try"]
 M -->|포함| N3
 N4["L1239 if"]
 N3 -->|포함| N4
 N5["L1242 catch"]
 N3 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Add` · L1224–1224

[Drilling.UI/Views/CManualInspectionView.xaml.cs:1224–1224](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1224-L1224)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Add(UIElement, int, int) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| element | UIElement | None | False /  |
| row | int | None | False /  |
| column | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1224 | Grid.SetRow | unresolved | None |
| 1224 | Grid.SetColumn | unresolved | None |
| 1224 | grid.Children.Add | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Grid.SetRow(element,row) |
| 1224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Grid.SetColumn(element,column) |
| 1224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: grid.Children.Add(element) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValidatedLevelNames` · L1247–1253

[Drilling.UI/Views/CManualInspectionView.xaml.cs:1247–1253](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1247-L1253)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string[] Drilling.UI.Views.CManualInspectionView.ValidatedLevelNames(System.Collections.Generic.IEnumerable<string>) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | string[] |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| names | System.Collections.Generic.IEnumerable<string> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [tests/ManualInspection/UiHarness/Program.cs:215–215](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/Program.cs#L215-L215) | CManualInspectionView.ValidatedLevelNames | False |
| [tests/ManualInspection/UiHarness/Program.cs:216–216](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/Program.cs#L216-L216) | CManualInspectionView.ValidatedLevelNames | False |
| [tests/ManualInspection/UiHarness/Program.cs:217–217](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/Program.cs#L217-L217) | CManualInspectionView.ValidatedLevelNames | False |
| [tests/ManualInspection/UiHarness/Program.cs:218–218](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/UiHarness/Program.cs#L218-L218) | CManualInspectionView.ValidatedLevelNames | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1249 | names.Select(n => n?.Trim() ?? "").ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1249 | names.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Select<string, string>(System.Func<string, string>) |
| 1249 | .Trim | resolved | string string.Trim() |
| 1250 | values.Any | resolved | bool System.Collections.Generic.IEnumerable<string>.Any<string>(System.Func<string, bool>) |
| 1250 | values.Distinct(StringComparer.Ordinal).Count | resolved | int System.Collections.Generic.IEnumerable<string>.Count<string>() |
| 1250 | values.Distinct | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Distinct<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1251 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: names.Select(n => n?.Trim() ?? "").ToArray() |
| 1249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: names.Select(n => n?.Trim() ?? "") |
| 1249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Trim() |
| 1249 | local-declaration | 지역 변수를 선언합니다: var values = names.Select(n => n?.Trim() ?? "").ToArray(); |
| 1249 | variable-initializer | 변수의 초기값을 지정합니다: values = names.Select(n => n?.Trim() ?? "").ToArray() |
| 1250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Any(n => n.Length is < 1 or > 20) |
| 1250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Distinct(StringComparer.Ordinal).Count() |
| 1250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Distinct(StringComparer.Ordinal) |
| 1250 | if | 조건에 따라 분기합니다: if (values.Length != 4 &#124;&#124; values.Any(n => n.Length is < 1 or > 20) &#124;&#124; values.Distinct(StringComparer.Ordinal).Count() != 4) |
| 1251 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("네 레벨의 이름을 중복 없이 1~20자로 입력하세요.") |
| 1251 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("네 레벨의 이름을 중복 없이 1~20자로 입력하세요."); |
| 1252 | return | 호출자에게 값 또는 제어를 반환합니다: return values; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ValidatedLevelNames"]
 N0["L1250 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Files_Click` · L1254–1277

[Drilling.UI/Views/CManualInspectionView.xaml.cs:1254–1277](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1254-L1277)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.Files_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1256 | NewMenu | candidate | OverloadResolutionFailure |
| 1262 | new MenuItem | unresolved | None |
| 1268 | ToolTipService.SetShowOnDisabled | unresolved | None |
| 1269 | item.SetResourceReference | unresolved | None |
| 1272 | Request | resolved | Drilling.UI.Views.CManualInspectionUiRequest Drilling.UI.Views.CManualInspectionView.Request(System.Collections.Generic.IEnumerable<string>?, long?) · Drilling.UI/Views/CManualInspectionView.xaml.cs:898 |
| 1273 | Execute | resolved | System.Threading.Tasks.Task<bool> Drilling.UI.Views.CManualInspectionView.Execute(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest?) · Drilling.UI/Views/CManualInspectionView.xaml.cs:969 |
| 1274 | menu.Items.Add | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1256 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NewMenu(FilesButton) |
| 1256 | local-declaration | 지역 변수를 선언합니다: var menu = NewMenu(FilesButton); |
| 1256 | variable-initializer | 변수의 초기값을 지정합니다: menu = NewMenu(FilesButton) |
| 1257 | foreach | 컬렉션 요소를 순회합니다: foreach (var (label, action) in new[] { ("통합 Offset 파일 가져오기", EN_MANUAL_INSPECTION_UI_ACTION.ImportOffsetBundle), ("현재 Offset 데이터 내보내기 (CSV)", EN_MANUAL_INSPECTION_UI_ACTION.ExportCurrentOffsetCsv) }) { var imports = action == EN_ |
| 1261 | local-declaration | 지역 변수를 선언합니다: var imports = action == EN_MANUAL_INSPECTION_UI_ACTION.ImportOffsetBundle; |
| 1261 | variable-initializer | 변수의 초기값을 지정합니다: imports = action == EN_MANUAL_INSPECTION_UI_ACTION.ImportOffsetBundle |
| 1262 | assignment | 값을 대상에 대입합니다: Header = label |
| 1262 | assignment | 값을 대상에 대입합니다: IsEnabled = !Busy && !_snapshot.IsOffsetEditPending && (!imports &#124;&#124; _cell > 0) && (!imports &#124;&#124; !_snapshot.HasIncomplete) && _snapshot.Points.Count > 0 |
| 1262 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new MenuItem { Header = label, IsEnabled = !Busy && !_snapshot.IsOffsetEditPending && (!imports &#124;&#124; _cell > 0) && (!imports &#124;&#124; !_snapshot.HasIncomplete) && _snapshot.Points.Count > 0, ToolTip = _snapshot.IsOffsetEditPendi… |
| 1262 | local-declaration | 지역 변수를 선언합니다: var item = new MenuItem { Header = label, IsEnabled = !Busy && !_snapshot.IsOffsetEditPending && (!imports &#124;&#124; _cell > 0) && (!imports &#124;&#124; !_snapshot.HasIncomplete) && _snapshot.Points.Count > 0, ToolTip = _snapshot.IsOffsetEditPend |
| 1262 | variable-initializer | 변수의 초기값을 지정합니다: item = new MenuItem { Header = label, IsEnabled = !Busy && !_snapshot.IsOffsetEditPending && (!imports &#124;&#124; _cell > 0) && (!imports &#124;&#124; !_snapshot.HasIncomplete) && _snapshot.Points.Count > 0, ToolTip = _snapshot.IsOffsetEditPending  |
| 1264 | assignment | 값을 대상에 대입합니다: ToolTip = _snapshot.IsOffsetEditPending ? "현재 Cell 작업을 일괄 보정으로 CSV에 저장하거나 취소하세요." : imports && _snapshot.HasIncomplete ? "미완료 측정의 잔여점을 먼저 완료하세요." : imports ? "전체 파일을 검증한 뒤 현재 Cell의 작업 편차만 가져옵니다. 실제 저장은 현재 Cell 일괄 보정에서 합니다." : "현재  |
| 1264 | conditional-expression | 조건에 따라 결과식을 선택합니다: _snapshot.IsOffsetEditPending ? "현재 Cell 작업을 일괄 보정으로 CSV에 저장하거나 취소하세요." : imports && _snapshot.HasIncomplete ? "미완료 측정의 잔여점을 먼저 완료하세요." : imports ? "전체 파일을 검증한 뒤 현재 Cell의 작업 편차만 가져옵니다. 실제 저장은 현재 Cell 일괄 보정에서 합니다." : "현재 모델의 저장된 누적 |
| 1265 | conditional-expression | 조건에 따라 결과식을 선택합니다: imports && _snapshot.HasIncomplete ? "미완료 측정의 잔여점을 먼저 완료하세요." : imports ? "전체 파일을 검증한 뒤 현재 Cell의 작업 편차만 가져옵니다. 실제 저장은 현재 Cell 일괄 보정에서 합니다." : "현재 모델의 저장된 누적 Review Offset 전체를 기존 최종 CSV와 동일한 형식으로 내보냅니다. 기본 위치는 해당 모델의 reviewoffset 폴 |
| 1266 | conditional-expression | 조건에 따라 결과식을 선택합니다: imports ? "전체 파일을 검증한 뒤 현재 Cell의 작업 편차만 가져옵니다. 실제 저장은 현재 Cell 일괄 보정에서 합니다." : "현재 모델의 저장된 누적 Review Offset 전체를 기존 최종 CSV와 동일한 형식으로 내보냅니다. 기본 위치는 해당 모델의 reviewoffset 폴더이며 파일명을 바꿀 수 있습니다. 미적용 후보는 포함하지 않습니다." |
| 1268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToolTipService.SetShowOnDisabled(item, true) |
| 1269 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.SetResourceReference(Control.ForegroundProperty, "TextPrimaryBrush") |
| 1270 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: item.Click += async (_, _) => { var frozen = Request(); await Execute(action, frozen); } |
| 1272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Request() |
| 1272 | local-declaration | 지역 변수를 선언합니다: var frozen = Request(); |
| 1272 | variable-initializer | 변수의 초기값을 지정합니다: frozen = Request() |
| 1273 | await | 비동기 완료를 기다립니다: await Execute(action, frozen) |
| 1273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Execute(action, frozen) |
| 1274 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.Add(item) |
| 1276 | assignment | 값을 대상에 대입합니다: FilesButton.ContextMenu = menu |
| 1276 | assignment | 값을 대상에 대입합니다: menu.IsOpen = true |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Files_Click"]
 N0["L1257 foreach"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NewMenu` · L1279–1280

[Drilling.UI/Views/CManualInspectionView.xaml.cs:1279–1280](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1279-L1280)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | ContextMenu Drilling.UI.Views.CManualInspectionView.NewMenu(Button) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | ContextMenu |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| owner | Button | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:868–868](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L868-L868) | NewMenu | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1280 | CManualInspectionDrawing.CreateContextMenu | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.CreateContextMenu(owner) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReturnToPreviousWorkspace` · L1281–1286

[Drilling.UI/Views/CManualInspectionView.xaml.cs:1281–1286](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1281-L1286)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionView.ReturnToPreviousWorkspace() |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1284 | ShowMessage | resolved | void Drilling.UI.Views.CManualInspectionView.ShowMessage(string) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1311 |
| 1285 | Execute | resolved | System.Threading.Tasks.Task<bool> Drilling.UI.Views.CManualInspectionView.Execute(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest?) · Drilling.UI/Views/CManualInspectionView.xaml.cs:969 |
| 1285 | Request | resolved | Drilling.UI.Views.CManualInspectionUiRequest Drilling.UI.Views.CManualInspectionView.Request(System.Collections.Generic.IEnumerable<string>?, long?) · Drilling.UI/Views/CManualInspectionView.xaml.cs:898 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1283 | if | 조건에 따라 분기합니다: if (Busy &#124;&#124; !_snapshot.CanReturnToPreviousWorkspace) |
| 1283 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1284 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowMessage("미완료 측정을 먼저 완료하세요.") |
| 1284 | if | 조건에 따라 분기합니다: if (_snapshot.HasIncomplete) |
| 1284 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1285 | await | 비동기 완료를 기다립니다: await Execute(EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace,Request()) |
| 1285 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Execute(EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace,Request()) |
| 1285 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Request() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReturnToPreviousWorkspace"]
 N0["L1283 if"]
 M -->|포함| N0
 N1["L1284 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Confirm` · L1288–1304

[Drilling.UI/Views/CManualInspectionView.xaml.cs:1288–1304](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1288-L1304)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionView.Confirm(string, UIElement, string, bool) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| title | string | None | False /  |
| content | UIElement | None | False /  |
| confirmText | string | None | False /  |
| informationOnly | bool | None | True / false |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1290 | ConfirmationForTesting | resolved · 동적 구현 선택 가능 | bool System.Func<string, string, string, bool>.Invoke(string, string, string) |
| 1290 | DescriptionText | resolved | string Drilling.UI.Views.CManualInspectionView.DescriptionText(UIElement) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1305 |
| 1291 | new Window | unresolved | None |
| 1292 | Math.Max | candidate | OverloadResolutionFailure |
| 1293 | Window.GetWindow | unresolved | None |
| 1294 | window.SetResourceReference | unresolved | None |
| 1294 | window.SetResourceReference | unresolved | None |
| 1295 | new StackPanel | unresolved | None |
| 1295 | new Thickness | unresolved | None |
| 1295 | panel.Children.Add | unresolved | None |
| 1296 | new WrapPanel | unresolved | None |
| 1296 | new Thickness | unresolved | None |
| 1297 | Button | resolved | Button Drilling.UI.Views.CManualInspectionView.Button(string, System.Action, bool) · Drilling.UI/Views/CManualInspectionView.xaml.cs:725 |
| 1298 | buttons.Children.Add | unresolved | None |
| 1299 | Button | resolved | Button Drilling.UI.Views.CManualInspectionView.Button(string, System.Action, bool) · Drilling.UI/Views/CManualInspectionView.xaml.cs:725 |
| 1299 | buttons.Children.Add | unresolved | None |
| 1301 | panel.Children.Add | unresolved | None |
| 1302 | new ScrollViewer | unresolved | None |
| 1303 | window.ShowDialog | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1290 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ConfirmationForTesting(title, DescriptionText(content), confirmText) |
| 1290 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DescriptionText(content) |
| 1290 | if | 조건에 따라 분기합니다: if (ConfirmationForTesting is not null) |
| 1290 | return | 호출자에게 값 또는 제어를 반환합니다: return ConfirmationForTesting(title, DescriptionText(content), confirmText); |
| 1291 | assignment | 값을 대상에 대입합니다: Title = title |
| 1291 | assignment | 값을 대상에 대입합니다: Width = 790 |
| 1291 | assignment | 값을 대상에 대입합니다: SizeToContent = SizeToContent.Height |
| 1291 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Window { Title = title, Width = 790, SizeToContent = SizeToContent.Height, MaxHeight = Math.Max(420, SystemParameters.WorkArea.Height - 70), WindowStartupLocation = WindowStartupLocation.CenterOwner, ShowInTaskbar = … |
| 1291 | local-declaration | 지역 변수를 선언합니다: var window = new Window { Title = title, Width = 790, SizeToContent = SizeToContent.Height, MaxHeight = Math.Max(420, SystemParameters.WorkArea.Height - 70), WindowStartupLocation = WindowStartupLocation.CenterOwner, ShowInTaskbar |
| 1291 | variable-initializer | 변수의 초기값을 지정합니다: window = new Window { Title = title, Width = 790, SizeToContent = SizeToContent.Height, MaxHeight = Math.Max(420, SystemParameters.WorkArea.Height - 70), WindowStartupLocation = WindowStartupLocation.CenterOwner, ShowInTaskbar = f |
| 1292 | assignment | 값을 대상에 대입합니다: MaxHeight = Math.Max(420, SystemParameters.WorkArea.Height - 70) |
| 1292 | assignment | 값을 대상에 대입합니다: WindowStartupLocation = WindowStartupLocation.CenterOwner |
| 1292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(420, SystemParameters.WorkArea.Height - 70) |
| 1293 | assignment | 값을 대상에 대입합니다: ShowInTaskbar = false |
| 1293 | assignment | 값을 대상에 대입합니다: ResizeMode = ResizeMode.CanResize |
| 1293 | assignment | 값을 대상에 대입합니다: Owner = Window.GetWindow(this) |
| 1293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Window.GetWindow(this) |
| 1294 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.SetResourceReference(Control.BackgroundProperty, "PanelBackgroundBrush") |
| 1294 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.SetResourceReference(Control.ForegroundProperty, "TextPrimaryBrush") |
| 1295 | assignment | 값을 대상에 대입합니다: Margin = new Thickness(18) |
| 1295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StackPanel { Margin = new Thickness(18) } |
| 1295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Thickness(18) |
| 1295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: panel.Children.Add(content) |
| 1295 | local-declaration | 지역 변수를 선언합니다: var panel = new StackPanel { Margin = new Thickness(18) }; |
| 1295 | variable-initializer | 변수의 초기값을 지정합니다: panel = new StackPanel { Margin = new Thickness(18) } |
| 1296 | assignment | 값을 대상에 대입합니다: HorizontalAlignment = HorizontalAlignment.Right |
| 1296 | assignment | 값을 대상에 대입합니다: Margin = new Thickness(0, 16, 0, 0) |
| 1296 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new WrapPanel { HorizontalAlignment = HorizontalAlignment.Right, Margin = new Thickness(0, 16, 0, 0) } |
| 1296 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Thickness(0, 16, 0, 0) |
| 1296 | local-declaration | 지역 변수를 선언합니다: var buttons = new WrapPanel { HorizontalAlignment = HorizontalAlignment.Right, Margin = new Thickness(0, 16, 0, 0) }; |
| 1296 | variable-initializer | 변수의 초기값을 지정합니다: buttons = new WrapPanel { HorizontalAlignment = HorizontalAlignment.Right, Margin = new Thickness(0, 16, 0, 0) } |
| 1297 | assignment | 값을 대상에 대입합니다: window.DialogResult = true |
| 1297 | assignment | 값을 대상에 대입합니다: accept.IsDefault = true |
| 1297 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Button(confirmText, () => window.DialogResult = true, !informationOnly) |
| 1297 | local-declaration | 지역 변수를 선언합니다: var accept = Button(confirmText, () => window.DialogResult = true, !informationOnly); |
| 1297 | variable-initializer | 변수의 초기값을 지정합니다: accept = Button(confirmText, () => window.DialogResult = true, !informationOnly) |
| 1298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: buttons.Children.Add(accept) |
| 1299 | assignment | 값을 대상에 대입합니다: window.DialogResult = false |
| 1299 | assignment | 값을 대상에 대입합니다: cancel.IsCancel = true |
| 1299 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Button("취소", () => window.DialogResult = false) |
| 1299 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: buttons.Children.Add(cancel) |
| 1299 | if | 조건에 따라 분기합니다: if (!informationOnly) |
| 1299 | local-declaration | 지역 변수를 선언합니다: var cancel = Button("취소", () => window.DialogResult = false); |
| 1299 | variable-initializer | 변수의 초기값을 지정합니다: cancel = Button("취소", () => window.DialogResult = false) |
| 1300 | assignment | 값을 대상에 대입합니다: window.DialogResult = false |
| 1300 | assignment | 값을 대상에 대입합니다: e.Handled = true |
| 1300 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: window.PreviewKeyDown += (_, e) => { if (e.Key == Key.Escape) { window.DialogResult = false; e.Handled = true; } } |
| 1300 | if | 조건에 따라 분기합니다: if (e.Key == Key.Escape) |
| 1301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: panel.Children.Add(buttons) |
| 1302 | assignment | 값을 대상에 대입합니다: window.Content = new ScrollViewer { Content = panel, VerticalScrollBarVisibility = ScrollBarVisibility.Auto, HorizontalScrollBarVisibility = ScrollBarVisibility.Disabled } |
| 1302 | assignment | 값을 대상에 대입합니다: Content = panel |
| 1302 | assignment | 값을 대상에 대입합니다: VerticalScrollBarVisibility = ScrollBarVisibility.Auto |
| 1302 | assignment | 값을 대상에 대입합니다: HorizontalScrollBarVisibility = ScrollBarVisibility.Disabled |
| 1302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ScrollViewer { Content = panel, VerticalScrollBarVisibility = ScrollBarVisibility.Auto, HorizontalScrollBarVisibility = ScrollBarVisibility.Disabled } |
| 1303 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.ShowDialog() |
| 1303 | return | 호출자에게 값 또는 제어를 반환합니다: return window.ShowDialog() == true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Confirm"]
 N0["L1290 if"]
 M -->|포함| N0
 N1["L1299 if"]
 M -->|포함| N1
 N2["L1300 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DescriptionText` · L1305–1310

[Drilling.UI/Views/CManualInspectionView.xaml.cs:1305–1310](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1305-L1310)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionView.DescriptionText(UIElement) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| element | UIElement | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1290–1290](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1290-L1290) | DescriptionText | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1308–1308](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1308-L1308) | DescriptionText | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1307 | string.Join | candidate | OverloadResolutionFailure |
| 1307 | panel.Children.OfType<UIElement>().Select | unresolved | None |
| 1307 | panel.Children.OfType<UIElement> | unresolved | None |
| 1308 | DescriptionText | resolved | string Drilling.UI.Views.CManualInspectionView.DescriptionText(UIElement) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1305 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1305 | switch-expression | 값별 결과식을 선택합니다: element switch { TextBlock text => text.Text, Panel panel => string.Join("\n", panel.Children.OfType<UIElement>().Select(DescriptionText)), ContentControl content when content.Content is UIElement child => DescriptionText(child),  |
| 1307 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("\n", panel.Children.OfType<UIElement>().Select(DescriptionText)) |
| 1307 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: panel.Children.OfType<UIElement>().Select(DescriptionText) |
| 1307 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: panel.Children.OfType<UIElement>() |
| 1308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DescriptionText(child) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DescriptionText"]
 N0["L1305 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ShowMessage` · L1311–1318

[Drilling.UI/Views/CManualInspectionView.xaml.cs:1311–1318](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1311-L1318)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.ShowMessage(string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| message | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:827–827](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L827-L827) | ShowMessage | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:829–829](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L829-L829) | ShowMessage | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:835–835](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L835-L835) | ShowMessage | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:850–850](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L850-L850) | ShowMessage | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:852–852](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L852-L852) | ShowMessage | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:876–876](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L876-L876) | ShowMessage | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:971–971](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L971-L971) | ShowMessage | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:976–976](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L976-L976) | ShowMessage | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:979–979](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L979-L979) | ShowMessage | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:981–981](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L981-L981) | ShowMessage | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:984–984](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L984-L984) | ShowMessage | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:986–986](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L986-L986) | ShowMessage | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:989–989](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L989-L989) | ShowMessage | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:991–991](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L991-L991) | ShowMessage | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1003–1003](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1003-L1003) | ShowMessage | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1026–1026](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1026-L1026) | ShowMessage | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1028–1028](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1028-L1028) | ShowMessage | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1030–1030](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1030-L1030) | ShowMessage | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1033–1033](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1033-L1033) | ShowMessage | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1053–1053](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1053-L1053) | ShowMessage | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1072–1072](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1072-L1072) | ShowMessage | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1127–1127](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1127-L1127) | ShowMessage | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1128–1128](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1128-L1128) | ShowMessage | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1129–1129](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1129-L1129) | ShowMessage | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1131–1131](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1131-L1131) | ShowMessage | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1148–1148](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1148-L1148) | ShowMessage | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1162–1162](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1162-L1162) | ShowMessage | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1171–1171](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1171-L1171) | ShowMessage | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1182–1182](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1182-L1182) | ShowMessage | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1185–1185](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1185-L1185) | ShowMessage | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1188–1188](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1188-L1188) | ShowMessage | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1212–1212](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1212-L1212) | ShowMessage | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1242–1242](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1242-L1242) | ShowMessage | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1284–1284](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1284-L1284) | ShowMessage | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1317 | RefreshMessage | resolved | void Drilling.UI.Views.CManualInspectionView.RefreshMessage() · Drilling.UI/Views/CManualInspectionView.xaml.cs:1319 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1315 | assignment | 값을 대상에 대입합니다: _localMessage = message |
| 1316 | assignment | 값을 대상에 대입합니다: _localMessageVersion = _controller?.Snapshot.Version ?? _snapshot.Version |
| 1317 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMessage() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshMessage` · L1319–1324

[Drilling.UI/Views/CManualInspectionView.xaml.cs:1319–1324](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1319-L1324)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.RefreshMessage() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:368–368](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L368-L368) | RefreshMessage | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:1317–1317](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1317-L1317) | RefreshMessage | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1321 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1323 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(_localMessage) |
| 1321 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(_localMessage) ? _snapshot.Message : _localMessage |
| 1321 | local-declaration | 지역 변수를 선언합니다: var message = string.IsNullOrWhiteSpace(_localMessage) ? _snapshot.Message : _localMessage; |
| 1321 | variable-initializer | 변수의 초기값을 지정합니다: message = string.IsNullOrWhiteSpace(_localMessage) ? _snapshot.Message : _localMessage |
| 1322 | assignment | 값을 대상에 대입합니다: MessageText.Text = message |
| 1322 | assignment | 값을 대상에 대입합니다: MessageText.ToolTip = message |
| 1323 | assignment | 값을 대상에 대입합니다: MessageText.Visibility = string.IsNullOrWhiteSpace(message) ? Visibility.Collapsed : Visibility.Visible |
| 1323 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(message) |
| 1323 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(message) ? Visibility.Collapsed : Visibility.Visible |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `View_PreviewKeyDown` · L1325–1343

[Drilling.UI/Views/CManualInspectionView.xaml.cs:1325–1343](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionView.xaml.cs#L1325-L1343)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionView.View_PreviewKeyDown(object, KeyEventArgs) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionView.xaml.cs:541:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | KeyEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1328 | PositionMap.TryCancelGesture | unresolved | None |
| 1329 | Keyboard.Modifiers.HasFlag | unresolved | None |
| 1330 | SearchBox.Focus | unresolved | None |
| 1330 | SearchBox.SelectAll | unresolved | None |
| 1331 | Keyboard.Modifiers.HasFlag | unresolved | None |
| 1332 | Ancestor<TextBox> | candidate | OverloadResolutionFailure |
| 1332 | Ancestor<ComboBox> | candidate | OverloadResolutionFailure |
| 1334 | Keyboard.Modifiers.HasFlag | unresolved | None |
| 1335 | PositionMap.PanBy | unresolved | None |
| 1335 | new Vector | unresolved | None |
| 1335 | new Vector | unresolved | None |
| 1335 | new Vector | unresolved | None |
| 1335 | new Vector | unresolved | None |
| 1338 | Execute | resolved | System.Threading.Tasks.Task<bool> Drilling.UI.Views.CManualInspectionView.Execute(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest?) · Drilling.UI/Views/CManualInspectionView.xaml.cs:969 |
| 1339 | Keyboard.Modifiers.HasFlag | unresolved | None |
| 1340 | Ancestor<TextBox> | candidate | OverloadResolutionFailure |
| 1341 | Ancestor<ComboBox> | candidate | OverloadResolutionFailure |
| 1342 | PositionMap.ShowOperationMenu | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1327 | conditional-expression | 조건에 따라 결과식을 선택합니다: e.Key == Key.System ? e.SystemKey : e.Key |
| 1327 | local-declaration | 지역 변수를 선언합니다: var key = e.Key == Key.System ? e.SystemKey : e.Key; |
| 1327 | variable-initializer | 변수의 초기값을 지정합니다: key = e.Key == Key.System ? e.SystemKey : e.Key |
| 1328 | assignment | 값을 대상에 대입합니다: e.Handled = true |
| 1328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PositionMap.TryCancelGesture() |
| 1328 | if | 조건에 따라 분기합니다: if (key == Key.Escape && PositionMap.TryCancelGesture()) |
| 1328 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1329 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Keyboard.Modifiers.HasFlag(ModifierKeys.Control) |
| 1329 | if | 조건에 따라 분기합니다: if (Keyboard.Modifiers.HasFlag(ModifierKeys.Control) && key == Key.F) |
| 1330 | assignment | 값을 대상에 대입합니다: LeftInspectorSection.IsExpanded = true |
| 1330 | assignment | 값을 대상에 대입합니다: LeftPaneTabs.SelectedIndex=0 |
| 1330 | assignment | 값을 대상에 대입합니다: WorkInfoSection.IsExpanded = true |
| 1330 | assignment | 값을 대상에 대입합니다: SearchSection.IsExpanded = true |
| 1330 | assignment | 값을 대상에 대입합니다: e.Handled = true |
| 1330 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SearchBox.Focus() |
| 1330 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SearchBox.SelectAll() |
| 1330 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1331 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Keyboard.Modifiers.HasFlag(ModifierKeys.Alt) |
| 1331 | if | 조건에 따라 분기합니다: if (Keyboard.Modifiers.HasFlag(ModifierKeys.Alt) && key is Key.Left or Key.Right or Key.Up or Key.Down && Ancestor<TextBox>(e.OriginalSource as DependencyObject) is null && Ancestor<ComboBox>(e.OriginalSource as DependencyOb…) |
| 1332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ancestor<TextBox>(e.OriginalSource as DependencyObject) |
| 1332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ancestor<ComboBox>(e.OriginalSource as DependencyObject) |
| 1334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Keyboard.Modifiers.HasFlag(ModifierKeys.Shift) |
| 1334 | conditional-expression | 조건에 따라 결과식을 선택합니다: Keyboard.Modifiers.HasFlag(ModifierKeys.Shift) ? 100 : 40 |
| 1334 | local-declaration | 지역 변수를 선언합니다: var step = Keyboard.Modifiers.HasFlag(ModifierKeys.Shift) ? 100 : 40; |
| 1334 | variable-initializer | 변수의 초기값을 지정합니다: step = Keyboard.Modifiers.HasFlag(ModifierKeys.Shift) ? 100 : 40 |
| 1335 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PositionMap.PanBy(key switch { Key.Left => new Vector(-step, 0), Key.Right => new Vector(step, 0), Key.Up => new Vector(0, -step), _ => new Vector(0, step) }) |
| 1335 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(-step, 0) |
| 1335 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(step, 0) |
| 1335 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(0, -step) |
| 1335 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(0, step) |
| 1335 | switch-expression | 값별 결과식을 선택합니다: key switch { Key.Left => new Vector(-step, 0), Key.Right => new Vector(step, 0), Key.Up => new Vector(0, -step), _ => new Vector(0, step) } |
| 1336 | assignment | 값을 대상에 대입합니다: e.Handled = true |
| 1336 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1338 | assignment | 값을 대상에 대입합니다: e.Handled = true |
| 1338 | await | 비동기 완료를 기다립니다: await Execute(EN_MANUAL_INSPECTION_UI_ACTION.Stop) |
| 1338 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Execute(EN_MANUAL_INSPECTION_UI_ACTION.Stop) |
| 1338 | if | 조건에 따라 분기합니다: if (e.Key == Key.Escape && Busy) |
| 1339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Keyboard.Modifiers.HasFlag(ModifierKeys.Shift) |
| 1339 | else | 앞 조건이 거짓인 경로입니다: else |
| 1339 | if | 조건에 따라 분기합니다: if ((e.Key == Key.Apps &#124;&#124; e.Key == Key.F10 && Keyboard.Modifiers.HasFlag(ModifierKeys.Shift)) && Ancestor<TextBox>(e.OriginalSource as DependencyObject) is null && Ancestor<ComboBox>(e.OriginalSource as DependencyObject) is …) |
| 1340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ancestor<TextBox>(e.OriginalSource as DependencyObject) |
| 1341 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Ancestor<ComboBox>(e.OriginalSource as DependencyObject) |
| 1342 | assignment | 값을 대상에 대입합니다: e.Handled = true |
| 1342 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PositionMap.ShowOperationMenu() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["View_PreviewKeyDown"]
 N0["L1328 if"]
 M -->|포함| N0
 N1["L1329 if"]
 M -->|포함| N1
 N2["L1331 if"]
 M -->|포함| N2
 N3["L1335 switch-expression"]
 N2 -->|포함| N3
 N4["L1338 if"]
 M -->|포함| N4
 N5["L1339 else"]
 N4 -->|포함| N5
 N6["L1339 if"]
 N4 -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.UI/Views/CManualInspectionView.xaml.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
