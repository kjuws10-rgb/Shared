# Drilling.UI/Views/CManualInspectionScatterControl.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 20f78e62955134bfb69f97bca39bf93ccfaaa30f |
| 원본 SHA256 | b235410900c61e3361ecd10ca5804c636a2a4a1c2aef270980c10c72630b4655 |
| 파일 분류 | code |
| 원본 크기/행 | 31,920 bytes / 532 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/902397b979a208f502b3.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CManualInspectionScatterMetrics | RecordDeclaration | 11–75 | CManualInspectionScatterMetrics |
| CManualInspectionScatterControl | ClassDeclaration | 78–532 | CManualInspectionScatterControl: Control |
| ClickSelection | RecordDeclaration | 106–106 | ClickSelection |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| Total | PropertyDeclaration | L13–13 | int Drilling.UI.Views.CManualInspectionScatterMetrics.Total |
| get_Total | GetAccessorDeclaration | L13–13 | int Drilling.UI.Views.CManualInspectionScatterMetrics.Total.get |
| set_Total | InitAccessorDeclaration | L13–13 | void Drilling.UI.Views.CManualInspectionScatterMetrics.Total.init |
| Count | PropertyDeclaration | L14–14 | int Drilling.UI.Views.CManualInspectionScatterMetrics.Count |
| get_Count | GetAccessorDeclaration | L14–14 | int Drilling.UI.Views.CManualInspectionScatterMetrics.Count.get |
| set_Count | InitAccessorDeclaration | L14–14 | void Drilling.UI.Views.CManualInspectionScatterMetrics.Count.init |
| ProxyCount | PropertyDeclaration | L15–15 | int Drilling.UI.Views.CManualInspectionScatterMetrics.ProxyCount |
| get_ProxyCount | GetAccessorDeclaration | L15–15 | int Drilling.UI.Views.CManualInspectionScatterMetrics.ProxyCount.get |
| set_ProxyCount | InitAccessorDeclaration | L15–15 | void Drilling.UI.Views.CManualInspectionScatterMetrics.ProxyCount.init |
| CorrectionBasedCount | PropertyDeclaration | L16–16 | int Drilling.UI.Views.CManualInspectionScatterMetrics.CorrectionBasedCount |
| get_CorrectionBasedCount | GetAccessorDeclaration | L16–16 | int Drilling.UI.Views.CManualInspectionScatterMetrics.CorrectionBasedCount.get |
| set_CorrectionBasedCount | InitAccessorDeclaration | L16–16 | void Drilling.UI.Views.CManualInspectionScatterMetrics.CorrectionBasedCount.init |
| Masked | PropertyDeclaration | L17–17 | int Drilling.UI.Views.CManualInspectionScatterMetrics.Masked |
| get_Masked | GetAccessorDeclaration | L17–17 | int Drilling.UI.Views.CManualInspectionScatterMetrics.Masked.get |
| set_Masked | InitAccessorDeclaration | L17–17 | void Drilling.UI.Views.CManualInspectionScatterMetrics.Masked.init |
| Unmeasured | PropertyDeclaration | L18–18 | int Drilling.UI.Views.CManualInspectionScatterMetrics.Unmeasured |
| get_Unmeasured | GetAccessorDeclaration | L18–18 | int Drilling.UI.Views.CManualInspectionScatterMetrics.Unmeasured.get |
| set_Unmeasured | InitAccessorDeclaration | L18–18 | void Drilling.UI.Views.CManualInspectionScatterMetrics.Unmeasured.init |
| Errors | PropertyDeclaration | L19–19 | int Drilling.UI.Views.CManualInspectionScatterMetrics.Errors |
| get_Errors | GetAccessorDeclaration | L19–19 | int Drilling.UI.Views.CManualInspectionScatterMetrics.Errors.get |
| set_Errors | InitAccessorDeclaration | L19–19 | void Drilling.UI.Views.CManualInspectionScatterMetrics.Errors.init |
| Invalid | PropertyDeclaration | L20–20 | int Drilling.UI.Views.CManualInspectionScatterMetrics.Invalid |
| get_Invalid | GetAccessorDeclaration | L20–20 | int Drilling.UI.Views.CManualInspectionScatterMetrics.Invalid.get |
| set_Invalid | InitAccessorDeclaration | L20–20 | void Drilling.UI.Views.CManualInspectionScatterMetrics.Invalid.init |
| MeanX | PropertyDeclaration | L21–21 | double? Drilling.UI.Views.CManualInspectionScatterMetrics.MeanX |
| get_MeanX | GetAccessorDeclaration | L21–21 | double? Drilling.UI.Views.CManualInspectionScatterMetrics.MeanX.get |
| set_MeanX | InitAccessorDeclaration | L21–21 | void Drilling.UI.Views.CManualInspectionScatterMetrics.MeanX.init |
| MeanY | PropertyDeclaration | L22–22 | double? Drilling.UI.Views.CManualInspectionScatterMetrics.MeanY |
| get_MeanY | GetAccessorDeclaration | L22–22 | double? Drilling.UI.Views.CManualInspectionScatterMetrics.MeanY.get |
| set_MeanY | InitAccessorDeclaration | L22–22 | void Drilling.UI.Views.CManualInspectionScatterMetrics.MeanY.init |
| SigmaX | PropertyDeclaration | L23–23 | double? Drilling.UI.Views.CManualInspectionScatterMetrics.SigmaX |
| get_SigmaX | GetAccessorDeclaration | L23–23 | double? Drilling.UI.Views.CManualInspectionScatterMetrics.SigmaX.get |
| set_SigmaX | InitAccessorDeclaration | L23–23 | void Drilling.UI.Views.CManualInspectionScatterMetrics.SigmaX.init |
| SigmaY | PropertyDeclaration | L24–24 | double? Drilling.UI.Views.CManualInspectionScatterMetrics.SigmaY |
| get_SigmaY | GetAccessorDeclaration | L24–24 | double? Drilling.UI.Views.CManualInspectionScatterMetrics.SigmaY.get |
| set_SigmaY | InitAccessorDeclaration | L24–24 | void Drilling.UI.Views.CManualInspectionScatterMetrics.SigmaY.init |
| MaximumVector | PropertyDeclaration | L25–25 | double? Drilling.UI.Views.CManualInspectionScatterMetrics.MaximumVector |
| get_MaximumVector | GetAccessorDeclaration | L25–25 | double? Drilling.UI.Views.CManualInspectionScatterMetrics.MaximumVector.get |
| set_MaximumVector | InitAccessorDeclaration | L25–25 | void Drilling.UI.Views.CManualInspectionScatterMetrics.MaximumVector.init |
| ValidPoints | PropertyDeclaration | L26–26 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionScatterMetrics.ValidPoints |
| get_ValidPoints | GetAccessorDeclaration | L26–26 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionScatterMetrics.ValidPoints.get |
| set_ValidPoints | InitAccessorDeclaration | L26–26 | void Drilling.UI.Views.CManualInspectionScatterMetrics.ValidPoints.init |
| Calculate | MethodDeclaration | L28–74 | Drilling.UI.Views.CManualInspectionScatterMetrics Drilling.UI.Views.CManualInspectionScatterMetrics.Calculate(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>) |
| _points | FieldDeclaration | L80–80 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionScatterControl._points |
| _selected | FieldDeclaration | L81–81 | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionScatterControl._selected |
| _hits | FieldDeclaration | L82–82 | System.Collections.Generic.List<(string Key, Point Point)> Drilling.UI.Views.CManualInspectionScatterControl._hits |
| _hitBuckets | FieldDeclaration | L83–83 | System.Collections.Generic.Dictionary<(int X, int Y), System.Collections.Generic.List<int>> Drilling.UI.Views.CManualInspectionScatterControl._hitBuckets |
| _pointByKey | FieldDeclaration | L84–84 | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionScatterControl._pointByKey |
| _columnCountByCell | FieldDeclaration | L85–85 | System.Collections.Generic.Dictionary<int, int> Drilling.UI.Views.CManualInspectionScatterControl._columnCountByCell |
| _tip | FieldDeclaration | L86–86 | ToolTip Drilling.UI.Views.CManualInspectionScatterControl._tip |
| _hoverKey | FieldDeclaration | L87–87 | string? Drilling.UI.Views.CManualInspectionScatterControl._hoverKey |
| _hoverSignature | FieldDeclaration | L88–88 | string Drilling.UI.Views.CManualInspectionScatterControl._hoverSignature |
| _cycleCluster | FieldDeclaration | L89–89 | string Drilling.UI.Views.CManualInspectionScatterControl._cycleCluster |
| _cycleIndex | FieldDeclaration | L90–90 | int Drilling.UI.Views.CManualInspectionScatterControl._cycleIndex |
| _byHead | FieldDeclaration | L91–91 | bool Drilling.UI.Views.CManualInspectionScatterControl._byHead |
| _toleranceX | FieldDeclaration | L92–92 | double Drilling.UI.Views.CManualInspectionScatterControl._toleranceX |
| _toleranceY | FieldDeclaration | L93–93 | double Drilling.UI.Views.CManualInspectionScatterControl._toleranceY |
| _dataKind | FieldDeclaration | L94–94 | string Drilling.UI.Views.CManualInspectionScatterControl._dataKind |
| IsOffsetData | PropertyDeclaration | L95–95 | bool Drilling.UI.Views.CManualInspectionScatterControl.IsOffsetData |
| _emptyText | FieldDeclaration | L96–96 | string Drilling.UI.Views.CManualInspectionScatterControl._emptyText |
| _autoScale | FieldDeclaration | L97–97 | bool Drilling.UI.Views.CManualInspectionScatterControl._autoScale |
| _halfRange | FieldDeclaration | L98–98 | double Drilling.UI.Views.CManualInspectionScatterControl._halfRange |
| _referenceHalfRange | FieldDeclaration | L99–99 | double Drilling.UI.Views.CManualInspectionScatterControl._referenceHalfRange |
| _gridUnitUm | FieldDeclaration | L100–100 | double? Drilling.UI.Views.CManualInspectionScatterControl._gridUnitUm |
| _centerX | FieldDeclaration | L101–101 | double Drilling.UI.Views.CManualInspectionScatterControl._centerX |
| _centerY | FieldDeclaration | L101–101 | double Drilling.UI.Views.CManualInspectionScatterControl._centerY |
| _displayValuesInMm | FieldDeclaration | L102–102 | bool Drilling.UI.Views.CManualInspectionScatterControl._displayValuesInMm |
| _plotBounds | FieldDeclaration | L103–103 | Rect Drilling.UI.Views.CManualInspectionScatterControl._plotBounds |
| _focusKey | FieldDeclaration | L104–104 | string? Drilling.UI.Views.CManualInspectionScatterControl._focusKey |
| _contextIdentity | FieldDeclaration | L105–105 | string Drilling.UI.Views.CManualInspectionScatterControl._contextIdentity |
| _scopeIdentity | FieldDeclaration | L105–105 | string Drilling.UI.Views.CManualInspectionScatterControl._scopeIdentity |
| _selectionBeforeClick | FieldDeclaration | L107–107 | Drilling.UI.Views.CManualInspectionScatterControl.ClickSelection? Drilling.UI.Views.CManualInspectionScatterControl._selectionBeforeClick |
| _selectionDispatching | FieldDeclaration | L108–108 | bool Drilling.UI.Views.CManualInspectionScatterControl._selectionDispatching |
| SelectionRequested | EventFieldDeclaration | L109–109 | System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>? Drilling.UI.Views.CManualInspectionScatterControl.SelectionRequested |
| ViewChanged | EventFieldDeclaration | L110–110 | System.EventHandler? Drilling.UI.Views.CManualInspectionScatterControl.ViewChanged |
| Metrics | PropertyDeclaration | L111–111 | Drilling.UI.Views.CManualInspectionScatterMetrics Drilling.UI.Views.CManualInspectionScatterControl.Metrics |
| get_Metrics | GetAccessorDeclaration | L111–111 | Drilling.UI.Views.CManualInspectionScatterMetrics Drilling.UI.Views.CManualInspectionScatterControl.Metrics.get |
| set_Metrics | SetAccessorDeclaration | L111–111 | void Drilling.UI.Views.CManualInspectionScatterControl.Metrics.set |
| DataKind | PropertyDeclaration | L112–112 | string Drilling.UI.Views.CManualInspectionScatterControl.DataKind |
| IsAutoScale | PropertyDeclaration | L113–113 | bool Drilling.UI.Views.CManualInspectionScatterControl.IsAutoScale |
| Zoom | PropertyDeclaration | L114–114 | double Drilling.UI.Views.CManualInspectionScatterControl.Zoom |
| MinXUm | PropertyDeclaration | L115–115 | double Drilling.UI.Views.CManualInspectionScatterControl.MinXUm |
| MaxXUm | PropertyDeclaration | L116–116 | double Drilling.UI.Views.CManualInspectionScatterControl.MaxXUm |
| MinYUm | PropertyDeclaration | L117–117 | double Drilling.UI.Views.CManualInspectionScatterControl.MinYUm |
| MaxYUm | PropertyDeclaration | L118–118 | double Drilling.UI.Views.CManualInspectionScatterControl.MaxYUm |
| GridUnitUm | PropertyDeclaration | L119–119 | double? Drilling.UI.Views.CManualInspectionScatterControl.GridUnitUm |
| DisplayValuesInMm | PropertyDeclaration | L120–130 | bool Drilling.UI.Views.CManualInspectionScatterControl.DisplayValuesInMm |
| get_DisplayValuesInMm | GetAccessorDeclaration | L122–122 | bool Drilling.UI.Views.CManualInspectionScatterControl.DisplayValuesInMm.get |
| set_DisplayValuesInMm | SetAccessorDeclaration | L123–129 | void Drilling.UI.Views.CManualInspectionScatterControl.DisplayValuesInMm.set |
| RangeText | PropertyDeclaration | L131–132 | string Drilling.UI.Views.CManualInspectionScatterControl.RangeText |
| .ctor | ConstructorDeclaration | L134–146 | Drilling.UI.Views.CManualInspectionScatterControl.CManualInspectionScatterControl() |
| OnCreateAutomationPeer | MethodDeclaration | L148–148 | AutomationPeer Drilling.UI.Views.CManualInspectionScatterControl.OnCreateAutomationPeer() |
| Configure | MethodDeclaration | L150–174 | void Drilling.UI.Views.CManualInspectionScatterControl.Configure(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IEnumerable<string>, bool, double, double, string, string?, string, string, string) |
| UpdateInteractionContext | MethodDeclaration | L177–182 | void Drilling.UI.Views.CManualInspectionScatterControl.UpdateInteractionContext(string?, string, string) |
| SetFixedHalfRange | MethodDeclaration | L184–189 | void Drilling.UI.Views.CManualInspectionScatterControl.SetFixedHalfRange(double) |
| SetFixedRange | MethodDeclaration | L192–201 | void Drilling.UI.Views.CManualInspectionScatterControl.SetFixedRange(double, double, double, double, double) |
| ResetView | MethodDeclaration | L203–203 | void Drilling.UI.Views.CManualInspectionScatterControl.ResetView() |
| SetGridUnit | MethodDeclaration | L205–211 | void Drilling.UI.Views.CManualInspectionScatterControl.SetGridUnit(double) |
| FitPopulation | MethodDeclaration | L213–219 | void Drilling.UI.Views.CManualInspectionScatterControl.FitPopulation() |
| ValidRange | MethodDeclaration | L221–223 | bool Drilling.UI.Views.CManualInspectionScatterControl.ValidRange(double, double, double) |
| SetRange | MethodDeclaration | L225–229 | void Drilling.UI.Views.CManualInspectionScatterControl.SetRange(double, double, double, bool, double) |
| ClearHover | MethodDeclaration | L231–237 | void Drilling.UI.Views.CManualInspectionScatterControl.ClearHover() |
| ZoomAt | MethodDeclaration | L239–250 | void Drilling.UI.Views.CManualInspectionScatterControl.ZoomAt(double, Point) |
| PlotBounds | MethodDeclaration | L252–259 | Rect Drilling.UI.Views.CManualInspectionScatterControl.PlotBounds() |
| Normalized | MethodDeclaration | L261–262 | double Drilling.UI.Views.CManualInspectionScatterControl.Normalized(double, double, double) |
| AxisNumber | MethodDeclaration | L263–264 | string Drilling.UI.Views.CManualInspectionScatterControl.AxisNumber(double) |
| DisplayAxisNumber | MethodDeclaration | L266–268 | string Drilling.UI.Views.CManualInspectionScatterControl.DisplayAxisNumber(double) |
| DisplayUnit | PropertyDeclaration | L269–269 | string Drilling.UI.Views.CManualInspectionScatterControl.DisplayUnit |
| DisplayPair | MethodDeclaration | L270–279 | string Drilling.UI.Views.CManualInspectionScatterControl.DisplayPair(double?, double?) |
| Number | LocalFunctionStatement | L272–277 | string Number(double?) |
| UpdateAutomationHelpText | MethodDeclaration | L281–288 | void Drilling.UI.Views.CManualInspectionScatterControl.UpdateAutomationHelpText() |
| OnRender | MethodDeclaration | L290–393 | void Drilling.UI.Views.CManualInspectionScatterControl.OnRender(DrawingContext) |
| DrawGrid | MethodDeclaration | L395–411 | void Drilling.UI.Views.CManualInspectionScatterControl.DrawGrid(DrawingContext, Rect, Brush, double) |
| GridValues | MethodDeclaration | L413–423 | System.Collections.Generic.IEnumerable<double> Drilling.UI.Views.CManualInspectionScatterControl.GridValues(double, double, double) |
| OnMouseLeftButtonDown | MethodDeclaration | L425–431 | void Drilling.UI.Views.CManualInspectionScatterControl.OnMouseLeftButtonDown(MouseButtonEventArgs) |
| HitGroup | MethodDeclaration | L436–452 | System.Collections.Generic.List<(string Key, Point Point)> Drilling.UI.Views.CManualInspectionScatterControl.HitGroup(Point) |
| SelectHit | MethodDeclaration | L454–470 | bool Drilling.UI.Views.CManualInspectionScatterControl.SelectHit(Point, bool) |
| TryResetOnDoubleClick | MethodDeclaration | L472–484 | bool Drilling.UI.Views.CManualInspectionScatterControl.TryResetOnDoubleClick(int) |
| OnMouseMove | MethodDeclaration | L486–503 | void Drilling.UI.Views.CManualInspectionScatterControl.OnMouseMove(MouseEventArgs) |
| OnMouseLeave | MethodDeclaration | L505–508 | void Drilling.UI.Views.CManualInspectionScatterControl.OnMouseLeave(MouseEventArgs) |
| PointDisplayIdentity | MethodDeclaration | L510–515 | string Drilling.UI.Views.CManualInspectionScatterControl.PointDisplayIdentity(Drilling.UI.Views.CManualInspectionUiPoint) |
| MatrixShotName | MethodDeclaration | L517–531 | string Drilling.UI.Views.CManualInspectionScatterControl.MatrixShotName(int, int) |

## 멤버별 상세 계약·호출·처리 해설

### PropertyDeclaration `Total` · L13–13

[Drilling.UI/Views/CManualInspectionScatterControl.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L13-L13)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionScatterMetrics.Total |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:250:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Total` · L13–13

[Drilling.UI/Views/CManualInspectionScatterControl.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L13-L13)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionScatterMetrics.Total.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:250:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Total` · L13–13

[Drilling.UI/Views/CManualInspectionScatterControl.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L13-L13)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionScatterMetrics.Total.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:250:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Count` · L14–14

[Drilling.UI/Views/CManualInspectionScatterControl.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L14-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionScatterMetrics.Count |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:250:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Count` · L14–14

[Drilling.UI/Views/CManualInspectionScatterControl.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L14-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionScatterMetrics.Count.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:250:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Count` · L14–14

[Drilling.UI/Views/CManualInspectionScatterControl.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L14-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionScatterMetrics.Count.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:250:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ProxyCount` · L15–15

[Drilling.UI/Views/CManualInspectionScatterControl.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionScatterMetrics.ProxyCount |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:250:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ProxyCount` · L15–15

[Drilling.UI/Views/CManualInspectionScatterControl.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionScatterMetrics.ProxyCount.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:250:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ProxyCount` · L15–15

[Drilling.UI/Views/CManualInspectionScatterControl.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionScatterMetrics.ProxyCount.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:250:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CorrectionBasedCount` · L16–16

[Drilling.UI/Views/CManualInspectionScatterControl.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionScatterMetrics.CorrectionBasedCount |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:250:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CorrectionBasedCount` · L16–16

[Drilling.UI/Views/CManualInspectionScatterControl.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionScatterMetrics.CorrectionBasedCount.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:250:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_CorrectionBasedCount` · L16–16

[Drilling.UI/Views/CManualInspectionScatterControl.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionScatterMetrics.CorrectionBasedCount.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:250:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Masked` · L17–17

[Drilling.UI/Views/CManualInspectionScatterControl.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionScatterMetrics.Masked |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:250:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Masked` · L17–17

[Drilling.UI/Views/CManualInspectionScatterControl.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionScatterMetrics.Masked.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:250:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Masked` · L17–17

[Drilling.UI/Views/CManualInspectionScatterControl.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionScatterMetrics.Masked.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:250:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Unmeasured` · L18–18

[Drilling.UI/Views/CManualInspectionScatterControl.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L18-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionScatterMetrics.Unmeasured |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:250:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Unmeasured` · L18–18

[Drilling.UI/Views/CManualInspectionScatterControl.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L18-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionScatterMetrics.Unmeasured.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:250:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Unmeasured` · L18–18

[Drilling.UI/Views/CManualInspectionScatterControl.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L18-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionScatterMetrics.Unmeasured.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:250:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Errors` · L19–19

[Drilling.UI/Views/CManualInspectionScatterControl.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionScatterMetrics.Errors |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:250:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Errors` · L19–19

[Drilling.UI/Views/CManualInspectionScatterControl.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionScatterMetrics.Errors.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:250:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Errors` · L19–19

[Drilling.UI/Views/CManualInspectionScatterControl.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionScatterMetrics.Errors.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:250:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Invalid` · L20–20

[Drilling.UI/Views/CManualInspectionScatterControl.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L20-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionScatterMetrics.Invalid |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:250:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Invalid` · L20–20

[Drilling.UI/Views/CManualInspectionScatterControl.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L20-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionScatterMetrics.Invalid.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:250:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Invalid` · L20–20

[Drilling.UI/Views/CManualInspectionScatterControl.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L20-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionScatterMetrics.Invalid.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:250:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `MeanX` · L21–21

[Drilling.UI/Views/CManualInspectionScatterControl.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L21-L21)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionScatterMetrics.MeanX |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:250:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_MeanX` · L21–21

[Drilling.UI/Views/CManualInspectionScatterControl.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L21-L21)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionScatterMetrics.MeanX.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:250:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_MeanX` · L21–21

[Drilling.UI/Views/CManualInspectionScatterControl.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L21-L21)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionScatterMetrics.MeanX.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:250:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `MeanY` · L22–22

[Drilling.UI/Views/CManualInspectionScatterControl.cs:22–22](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L22-L22)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionScatterMetrics.MeanY |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:250:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_MeanY` · L22–22

[Drilling.UI/Views/CManualInspectionScatterControl.cs:22–22](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L22-L22)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionScatterMetrics.MeanY.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:250:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_MeanY` · L22–22

[Drilling.UI/Views/CManualInspectionScatterControl.cs:22–22](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L22-L22)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionScatterMetrics.MeanY.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:250:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `SigmaX` · L23–23

[Drilling.UI/Views/CManualInspectionScatterControl.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L23-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionScatterMetrics.SigmaX |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:250:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_SigmaX` · L23–23

[Drilling.UI/Views/CManualInspectionScatterControl.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L23-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionScatterMetrics.SigmaX.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:250:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_SigmaX` · L23–23

[Drilling.UI/Views/CManualInspectionScatterControl.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L23-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionScatterMetrics.SigmaX.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:250:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `SigmaY` · L24–24

[Drilling.UI/Views/CManualInspectionScatterControl.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L24-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionScatterMetrics.SigmaY |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:250:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_SigmaY` · L24–24

[Drilling.UI/Views/CManualInspectionScatterControl.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L24-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionScatterMetrics.SigmaY.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:250:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_SigmaY` · L24–24

[Drilling.UI/Views/CManualInspectionScatterControl.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L24-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionScatterMetrics.SigmaY.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:250:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `MaximumVector` · L25–25

[Drilling.UI/Views/CManualInspectionScatterControl.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L25-L25)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionScatterMetrics.MaximumVector |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:250:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_MaximumVector` · L25–25

[Drilling.UI/Views/CManualInspectionScatterControl.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L25-L25)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionScatterMetrics.MaximumVector.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:250:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_MaximumVector` · L25–25

[Drilling.UI/Views/CManualInspectionScatterControl.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L25-L25)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionScatterMetrics.MaximumVector.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:250:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ValidPoints` · L26–26

[Drilling.UI/Views/CManualInspectionScatterControl.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L26-L26)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionScatterMetrics.ValidPoints |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:250:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ValidPoints` · L26–26

[Drilling.UI/Views/CManualInspectionScatterControl.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L26-L26)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionScatterMetrics.ValidPoints.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:250:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ValidPoints` · L26–26

[Drilling.UI/Views/CManualInspectionScatterControl.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L26-L26)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionScatterMetrics.ValidPoints.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:250:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Calculate` · L28–74

[Drilling.UI/Views/CManualInspectionScatterControl.cs:28–74](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L28-L74)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionScatterMetrics Drilling.UI.Views.CManualInspectionScatterMetrics.Calculate(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionScatterMetrics |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:250:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| points | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:165–165](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L165-L165) | CManualInspectionScatterMetrics.Calculate | False |
| [Drilling.UI/Views/CManualInspectionView.xaml.cs:682–682](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionView.xaml.cs#L682-L682) | CManualInspectionScatterMetrics.Calculate | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L80-L80) | CManualInspectionScatterMetrics.Calculate | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 30 | points.ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 31 | new List<CManualInspectionUiPoint> | resolved | System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionUiPoint>.List() |
| 39 | CManualInspectionUiPoint.Finite | resolved | bool Drilling.UI.Views.CManualInspectionUiPoint.Finite(double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:123 |
| 39 | CManualInspectionUiPoint.Finite | resolved | bool Drilling.UI.Views.CManualInspectionUiPoint.Finite(double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:123 |
| 39 | valid.Add | resolved | void System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionUiPoint>.Add(Drilling.UI.Views.CManualInspectionUiPoint) |
| 53 | Math.Abs | resolved | double System.Math.Abs(double) |
| 53 | Math.Abs | resolved | double System.Math.Abs(double) |
| 53 | Math.Max | resolved | double System.Math.Max(double, double) |
| 54 | Math.Max | resolved | double System.Math.Max(double, double) |
| 54 | Math.Sqrt | resolved | double System.Math.Sqrt(double) |
| 58 | valid.Select(p => Math.Abs(p.MeasurementXUm!.Value)).DefaultIfEmpty(0).Max | resolved | double System.Collections.Generic.IEnumerable<double>.Max() |
| 58 | valid.Select(p => Math.Abs(p.MeasurementXUm!.Value)).DefaultIfEmpty | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<double>.DefaultIfEmpty<double>(double) |
| 58 | valid.Select | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, double>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, double>) |
| 58 | Math.Abs | resolved | double System.Math.Abs(double) |
| 59 | valid.Select(p => Math.Abs(p.MeasurementYUm!.Value)).DefaultIfEmpty(0).Max | resolved | double System.Collections.Generic.IEnumerable<double>.Max() |
| 59 | valid.Select(p => Math.Abs(p.MeasurementYUm!.Value)).DefaultIfEmpty | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<double>.DefaultIfEmpty<double>(double) |
| 59 | valid.Select | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, double>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, double>) |
| 59 | Math.Abs | resolved | double System.Math.Abs(double) |
| 63 | Math.Pow | resolved | double System.Math.Pow(double, double) |
| 64 | Math.Pow | resolved | double System.Math.Pow(double, double) |
| 66 | new CManualInspectionScatterMetrics | resolved | Drilling.UI.Views.CManualInspectionScatterMetrics.CManualInspectionScatterMetrics() · Drilling.UI/Views/CManualInspectionScatterControl.cs:11 |
| 68 | valid.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Count<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 68 | valid.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Count<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 71 | Math.Sqrt | resolved | double System.Math.Sqrt(double) |
| 71 | Math.Sqrt | resolved | double System.Math.Sqrt(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.ToArray() |
| 30 | local-declaration | 지역 변수를 선언합니다: var source = points.ToArray(); |
| 30 | variable-initializer | 변수의 초기값을 지정합니다: source = points.ToArray() |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<CManualInspectionUiPoint>() |
| 31 | local-declaration | 지역 변수를 선언합니다: var valid = new List<CManualInspectionUiPoint>(); |
| 31 | variable-initializer | 변수의 초기값을 지정합니다: valid = new List<CManualInspectionUiPoint>() |
| 32 | local-declaration | 지역 변수를 선언합니다: var masked = 0; |
| 32 | local-declaration | 지역 변수를 선언합니다: var unmeasured = 0; |
| 32 | local-declaration | 지역 변수를 선언합니다: var errors = 0; |
| 32 | local-declaration | 지역 변수를 선언합니다: var invalid = 0; |
| 32 | variable-initializer | 변수의 초기값을 지정합니다: masked = 0 |
| 32 | variable-initializer | 변수의 초기값을 지정합니다: unmeasured = 0 |
| 32 | variable-initializer | 변수의 초기값을 지정합니다: errors = 0 |
| 32 | variable-initializer | 변수의 초기값을 지정합니다: invalid = 0 |
| 33 | foreach | 컬렉션 요소를 순회합니다: foreach (var p in source) |
| 35 | if | 조건에 따라 분기합니다: if (p.IsMasked) |
| 36 | else | 앞 조건이 거짓인 경로입니다: else |
| 36 | if | 조건에 따라 분기합니다: if (p.IsMeasurementOffsetInitialized) |
| 37 | else | 앞 조건이 거짓인 경로입니다: else |
| 37 | if | 조건에 따라 분기합니다: if (p.HasMeasurementHistory) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionUiPoint.Finite(p.MeasurementXUm) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionUiPoint.Finite(p.MeasurementYUm) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: valid.Add(p) |
| 39 | if | 조건에 따라 분기합니다: if (CManualInspectionUiPoint.Finite(p.MeasurementXUm) && CManualInspectionUiPoint.Finite(p.MeasurementYUm)) |
| 40 | else | 앞 조건이 거짓인 경로입니다: else |
| 42 | else | 앞 조건이 거짓인 경로입니다: else |
| 42 | if | 조건에 따라 분기합니다: if (p.WorkingJudge == "UNMEASURED") |
| 43 | else | 앞 조건이 거짓인 경로입니다: else |
| 43 | if | 조건에 따라 분기합니다: if (p.WorkingJudge == "ERROR") |
| 44 | else | 앞 조건이 거짓인 경로입니다: else |
| 46 | local-declaration | 지역 변수를 선언합니다: double meanX = 0, meanY = 0, max = 0; |
| 46 | variable-initializer | 변수의 초기값을 지정합니다: meanX = 0 |
| 46 | variable-initializer | 변수의 초기값을 지정합니다: meanY = 0 |
| 46 | variable-initializer | 변수의 초기값을 지정합니다: max = 0 |
| 47 | variable-initializer | 변수의 초기값을 지정합니다: i = 0 |
| 47 | for | 초기화·조건·증감이 있는 반복입니다: for (var i = 0; i < valid.Count; i++) |
| 49 | local-declaration | 지역 변수를 선언합니다: var p = valid[i]; |
| 49 | local-declaration | 지역 변수를 선언합니다: var n = i + 1.0; |
| 49 | variable-initializer | 변수의 초기값을 지정합니다: p = valid[i] |
| 49 | variable-initializer | 변수의 초기값을 지정합니다: n = i + 1.0 |
| 51 | assignment | 값을 대상에 대입합니다: meanX = meanX * (i / n) + p.MeasurementXUm!.Value / n |
| 52 | assignment | 값을 대상에 대입합니다: meanY = meanY * (i / n) + p.MeasurementYUm!.Value / n |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(p.MeasurementXUm.Value) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(p.MeasurementYUm.Value) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(x, y) |
| 53 | local-declaration | 지역 변수를 선언합니다: var x = Math.Abs(p.MeasurementXUm.Value); |
| 53 | local-declaration | 지역 변수를 선언합니다: var y = Math.Abs(p.MeasurementYUm.Value); |
| 53 | local-declaration | 지역 변수를 선언합니다: var scale = Math.Max(x, y); |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: x = Math.Abs(p.MeasurementXUm.Value) |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: y = Math.Abs(p.MeasurementYUm.Value) |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: scale = Math.Max(x, y) |
| 54 | assignment | 값을 대상에 대입합니다: max = Math.Max(max, scale == 0 ? 0 : scale * Math.Sqrt((x / scale) * (x / scale) + (y / scale) * (y / scale))) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(max, scale == 0 ? 0 : scale * Math.Sqrt((x / scale) * (x / scale) + (y / scale) * (y / scale))) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sqrt((x / scale) * (x / scale) + (y / scale) * (y / scale)) |
| 54 | conditional-expression | 조건에 따라 결과식을 선택합니다: scale == 0 ? 0 : scale * Math.Sqrt((x / scale) * (x / scale) + (y / scale) * (y / scale)) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: valid.Select(p => Math.Abs(p.MeasurementXUm!.Value)).DefaultIfEmpty(0).Max() |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: valid.Select(p => Math.Abs(p.MeasurementXUm!.Value)).DefaultIfEmpty(0) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: valid.Select(p => Math.Abs(p.MeasurementXUm!.Value)) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(p.MeasurementXUm!.Value) |
| 58 | local-declaration | 지역 변수를 선언합니다: var scaleX = valid.Select(p => Math.Abs(p.MeasurementXUm!.Value)).DefaultIfEmpty(0).Max(); |
| 58 | variable-initializer | 변수의 초기값을 지정합니다: scaleX = valid.Select(p => Math.Abs(p.MeasurementXUm!.Value)).DefaultIfEmpty(0).Max() |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: valid.Select(p => Math.Abs(p.MeasurementYUm!.Value)).DefaultIfEmpty(0).Max() |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: valid.Select(p => Math.Abs(p.MeasurementYUm!.Value)).DefaultIfEmpty(0) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: valid.Select(p => Math.Abs(p.MeasurementYUm!.Value)) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(p.MeasurementYUm!.Value) |
| 59 | local-declaration | 지역 변수를 선언합니다: var scaleY = valid.Select(p => Math.Abs(p.MeasurementYUm!.Value)).DefaultIfEmpty(0).Max(); |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: scaleY = valid.Select(p => Math.Abs(p.MeasurementYUm!.Value)).DefaultIfEmpty(0).Max() |
| 60 | local-declaration | 지역 변수를 선언합니다: double sx = 0, sy = 0; |
| 60 | variable-initializer | 변수의 초기값을 지정합니다: sx = 0 |
| 60 | variable-initializer | 변수의 초기값을 지정합니다: sy = 0 |
| 61 | foreach | 컬렉션 요소를 순회합니다: foreach (var p in valid) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Pow(p.MeasurementXUm!.Value / scaleX - meanX / scaleX, 2) |
| 63 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: sx += Math.Pow(p.MeasurementXUm!.Value / scaleX - meanX / scaleX, 2) / valid.Count |
| 63 | if | 조건에 따라 분기합니다: if (scaleX > 0) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Pow(p.MeasurementYUm!.Value / scaleY - meanY / scaleY, 2) |
| 64 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: sy += Math.Pow(p.MeasurementYUm!.Value / scaleY - meanY / scaleY, 2) / valid.Count |
| 64 | if | 조건에 따라 분기합니다: if (scaleY > 0) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionScatterMetrics { Total = source.Length, Count = valid.Count, ProxyCount = valid.Count(p => p.IsProxy), CorrectionBasedCount = valid.Count(p => p.UsesAppliedMeasurement), Masked = masked, Unmeasured =… |
| 66 | return | 호출자에게 값 또는 제어를 반환합니다: return new CManualInspectionScatterMetrics { Total = source.Length, Count = valid.Count, ProxyCount = valid.Count(p => p.IsProxy), CorrectionBasedCount = valid.Count(p => p.UsesAppliedMeasurement), Masked = masked, Unmeasured = un |
| 68 | assignment | 값을 대상에 대입합니다: Total = source.Length |
| 68 | assignment | 값을 대상에 대입합니다: Count = valid.Count |
| 68 | assignment | 값을 대상에 대입합니다: ProxyCount = valid.Count(p => p.IsProxy) |
| 68 | assignment | 값을 대상에 대입합니다: CorrectionBasedCount = valid.Count(p => p.UsesAppliedMeasurement) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: valid.Count(p => p.IsProxy) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: valid.Count(p => p.UsesAppliedMeasurement) |
| 69 | assignment | 값을 대상에 대입합니다: Masked = masked |
| 69 | assignment | 값을 대상에 대입합니다: Unmeasured = unmeasured |
| 69 | assignment | 값을 대상에 대입합니다: Errors = errors |
| 69 | assignment | 값을 대상에 대입합니다: Invalid = invalid |
| 70 | assignment | 값을 대상에 대입합니다: MeanX = valid.Count == 0 ? null : meanX |
| 70 | assignment | 값을 대상에 대입합니다: MeanY = valid.Count == 0 ? null : meanY |
| 70 | conditional-expression | 조건에 따라 결과식을 선택합니다: valid.Count == 0 ? null : meanX |
| 70 | conditional-expression | 조건에 따라 결과식을 선택합니다: valid.Count == 0 ? null : meanY |
| 71 | assignment | 값을 대상에 대입합니다: SigmaX = valid.Count == 0 ? null : Math.Sqrt(sx) * scaleX |
| 71 | assignment | 값을 대상에 대입합니다: SigmaY = valid.Count == 0 ? null : Math.Sqrt(sy) * scaleY |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sqrt(sx) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sqrt(sy) |
| 71 | conditional-expression | 조건에 따라 결과식을 선택합니다: valid.Count == 0 ? null : Math.Sqrt(sx) * scaleX |
| 71 | conditional-expression | 조건에 따라 결과식을 선택합니다: valid.Count == 0 ? null : Math.Sqrt(sy) * scaleY |
| 72 | assignment | 값을 대상에 대입합니다: MaximumVector = valid.Count == 0 ? null : max |
| 72 | assignment | 값을 대상에 대입합니다: ValidPoints = valid |
| 72 | conditional-expression | 조건에 따라 결과식을 선택합니다: valid.Count == 0 ? null : max |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Calculate"]
 N0["L33 foreach"]
 M -->|포함| N0
 N1["L35 if"]
 N0 -->|포함| N1
 N2["L36 else"]
 N1 -->|포함| N2
 N3["L36 if"]
 N1 -->|포함| N3
 N4["L37 else"]
 N2 -->|포함| N4
 N5["L37 if"]
 N2 -->|포함| N5
 N6["L39 if"]
 N4 -->|포함| N6
 N7["L40 else"]
 N6 -->|포함| N7
 N8["L42 else"]
 N4 -->|포함| N8
 N9["L42 if"]
 N4 -->|포함| N9
 N10["L43 else"]
 N8 -->|포함| N10
 N11["L43 if"]
 N8 -->|포함| N11
 N12["L44 else"]
 N10 -->|포함| N12
 N13["L47 for"]
 M -->|포함| N13
 N14["L61 foreach"]
 M -->|포함| N14
 N15["L63 if"]
 N14 -->|포함| N15
 N16["L64 if"]
 N14 -->|포함| N16
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_points` · L80–80

[Drilling.UI/Views/CManualInspectionScatterControl.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L80-L80)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionScatterControl._points |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 80 | variable-initializer | 변수의 초기값을 지정합니다: _points = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_selected` · L81–81

[Drilling.UI/Views/CManualInspectionScatterControl.cs:81–81](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L81-L81)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.HashSet<string> Drilling.UI.Views.CManualInspectionScatterControl._selected |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.HashSet<string> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 81 | new | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |
| 81 | variable-initializer | 변수의 초기값을 지정합니다: _selected = new(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_hits` · L82–82

[Drilling.UI/Views/CManualInspectionScatterControl.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L82-L82)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.List<(string Key, Point Point)> Drilling.UI.Views.CManualInspectionScatterControl._hits |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.List<(string Key, Point Point)> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 82 | variable-initializer | 변수의 초기값을 지정합니다: _hits = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_hitBuckets` · L83–83

[Drilling.UI/Views/CManualInspectionScatterControl.cs:83–83](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L83-L83)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<(int X, int Y), System.Collections.Generic.List<int>> Drilling.UI.Views.CManualInspectionScatterControl._hitBuckets |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.Dictionary<(int X, int Y), System.Collections.Generic.List<int>> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 83 | variable-initializer | 변수의 초기값을 지정합니다: _hitBuckets = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_pointByKey` · L84–84

[Drilling.UI/Views/CManualInspectionScatterControl.cs:84–84](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L84-L84)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint> Drilling.UI.Views.CManualInspectionScatterControl._pointByKey |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 84 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.Ordinal) |
| 84 | variable-initializer | 변수의 초기값을 지정합니다: _pointByKey = new(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_columnCountByCell` · L85–85

[Drilling.UI/Views/CManualInspectionScatterControl.cs:85–85](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L85-L85)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<int, int> Drilling.UI.Views.CManualInspectionScatterControl._columnCountByCell |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.Dictionary<int, int> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 85 | variable-initializer | 변수의 초기값을 지정합니다: _columnCountByCell = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_tip` · L86–86

[Drilling.UI/Views/CManualInspectionScatterControl.cs:86–86](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L86-L86)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | ToolTip Drilling.UI.Views.CManualInspectionScatterControl._tip |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | ToolTip |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 86 | new | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 86 | assignment | 값을 대상에 대입합니다: Placement = System.Windows.Controls.Primitives.PlacementMode.MousePoint |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { Placement = System.Windows.Controls.Primitives.PlacementMode.MousePoint } |
| 86 | variable-initializer | 변수의 초기값을 지정합니다: _tip = new() { Placement = System.Windows.Controls.Primitives.PlacementMode.MousePoint } |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_hoverKey` · L87–87

[Drilling.UI/Views/CManualInspectionScatterControl.cs:87–87](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L87-L87)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionScatterControl._hoverKey |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_hoverSignature` · L88–88

[Drilling.UI/Views/CManualInspectionScatterControl.cs:88–88](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L88-L88)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionScatterControl._hoverSignature |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 88 | variable-initializer | 변수의 초기값을 지정합니다: _hoverSignature = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_cycleCluster` · L89–89

[Drilling.UI/Views/CManualInspectionScatterControl.cs:89–89](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L89-L89)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionScatterControl._cycleCluster |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 89 | variable-initializer | 변수의 초기값을 지정합니다: _cycleCluster = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_cycleIndex` · L90–90

[Drilling.UI/Views/CManualInspectionScatterControl.cs:90–90](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L90-L90)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionScatterControl._cycleIndex |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_byHead` · L91–91

[Drilling.UI/Views/CManualInspectionScatterControl.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L91-L91)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionScatterControl._byHead |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_toleranceX` · L92–92

[Drilling.UI/Views/CManualInspectionScatterControl.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L92-L92)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionScatterControl._toleranceX |
| 접근/수식자 | Private / private |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 92 | variable-initializer | 변수의 초기값을 지정합니다: _toleranceX = 5 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_toleranceY` · L93–93

[Drilling.UI/Views/CManualInspectionScatterControl.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L93-L93)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionScatterControl._toleranceY |
| 접근/수식자 | Private / private |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 93 | variable-initializer | 변수의 초기값을 지정합니다: _toleranceY = 5 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_dataKind` · L94–94

[Drilling.UI/Views/CManualInspectionScatterControl.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L94-L94)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionScatterControl._dataKind |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 94 | variable-initializer | 변수의 초기값을 지정합니다: _dataKind = "WORKING" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsOffsetData` · L95–95

[Drilling.UI/Views/CManualInspectionScatterControl.cs:95–95](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L95-L95)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionScatterControl.IsOffsetData |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_emptyText` · L96–96

[Drilling.UI/Views/CManualInspectionScatterControl.cs:96–96](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L96-L96)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionScatterControl._emptyText |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 96 | variable-initializer | 변수의 초기값을 지정합니다: _emptyText = "이 범위에 유효한 측정값이 없습니다." |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_autoScale` · L97–97

[Drilling.UI/Views/CManualInspectionScatterControl.cs:97–97](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L97-L97)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionScatterControl._autoScale |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 97 | variable-initializer | 변수의 초기값을 지정합니다: _autoScale = true |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_halfRange` · L98–98

[Drilling.UI/Views/CManualInspectionScatterControl.cs:98–98](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L98-L98)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionScatterControl._halfRange |
| 접근/수식자 | Private / private |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 98 | variable-initializer | 변수의 초기값을 지정합니다: _halfRange = 5 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_referenceHalfRange` · L99–99

[Drilling.UI/Views/CManualInspectionScatterControl.cs:99–99](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L99-L99)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionScatterControl._referenceHalfRange |
| 접근/수식자 | Private / private |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 99 | variable-initializer | 변수의 초기값을 지정합니다: _referenceHalfRange = 5 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_gridUnitUm` · L100–100

[Drilling.UI/Views/CManualInspectionScatterControl.cs:100–100](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L100-L100)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionScatterControl._gridUnitUm |
| 접근/수식자 | Private / private |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_centerX` · L101–101

[Drilling.UI/Views/CManualInspectionScatterControl.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L101-L101)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionScatterControl._centerX |
| 접근/수식자 | Private / private |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_centerY` · L101–101

[Drilling.UI/Views/CManualInspectionScatterControl.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L101-L101)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionScatterControl._centerY |
| 접근/수식자 | Private / private |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_displayValuesInMm` · L102–102

[Drilling.UI/Views/CManualInspectionScatterControl.cs:102–102](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L102-L102)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionScatterControl._displayValuesInMm |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_plotBounds` · L103–103

[Drilling.UI/Views/CManualInspectionScatterControl.cs:103–103](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L103-L103)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Rect Drilling.UI.Views.CManualInspectionScatterControl._plotBounds |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Rect |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_focusKey` · L104–104

[Drilling.UI/Views/CManualInspectionScatterControl.cs:104–104](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L104-L104)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Views.CManualInspectionScatterControl._focusKey |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_contextIdentity` · L105–105

[Drilling.UI/Views/CManualInspectionScatterControl.cs:105–105](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L105-L105)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionScatterControl._contextIdentity |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 105 | variable-initializer | 변수의 초기값을 지정합니다: _contextIdentity = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_scopeIdentity` · L105–105

[Drilling.UI/Views/CManualInspectionScatterControl.cs:105–105](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L105-L105)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionScatterControl._scopeIdentity |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 105 | variable-initializer | 변수의 초기값을 지정합니다: _scopeIdentity = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_selectionBeforeClick` · L107–107

[Drilling.UI/Views/CManualInspectionScatterControl.cs:107–107](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L107-L107)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionScatterControl.ClickSelection? Drilling.UI.Views.CManualInspectionScatterControl._selectionBeforeClick |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionScatterControl.ClickSelection? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_selectionDispatching` · L108–108

[Drilling.UI/Views/CManualInspectionScatterControl.cs:108–108](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L108-L108)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionScatterControl._selectionDispatching |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `SelectionRequested` · L109–109

[Drilling.UI/Views/CManualInspectionScatterControl.cs:109–109](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L109-L109)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>? Drilling.UI.Views.CManualInspectionScatterControl.SelectionRequested |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `ViewChanged` · L110–110

[Drilling.UI/Views/CManualInspectionScatterControl.cs:110–110](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L110-L110)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.EventHandler? Drilling.UI.Views.CManualInspectionScatterControl.ViewChanged |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.EventHandler? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Metrics` · L111–111

[Drilling.UI/Views/CManualInspectionScatterControl.cs:111–111](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L111-L111)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionScatterMetrics Drilling.UI.Views.CManualInspectionScatterControl.Metrics |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionScatterMetrics |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 111 | new | resolved | Drilling.UI.Views.CManualInspectionScatterMetrics.CManualInspectionScatterMetrics() · Drilling.UI/Views/CManualInspectionScatterControl.cs:11 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Metrics` · L111–111

[Drilling.UI/Views/CManualInspectionScatterControl.cs:111–111](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L111-L111)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionScatterMetrics Drilling.UI.Views.CManualInspectionScatterControl.Metrics.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionScatterMetrics |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_Metrics` · L111–111

[Drilling.UI/Views/CManualInspectionScatterControl.cs:111–111](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L111-L111)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionScatterControl.Metrics.set |
| 접근/수식자 | Private / private, set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | Drilling.UI.Views.CManualInspectionScatterMetrics | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `DataKind` · L112–112

[Drilling.UI/Views/CManualInspectionScatterControl.cs:112–112](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L112-L112)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionScatterControl.DataKind |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsAutoScale` · L113–113

[Drilling.UI/Views/CManualInspectionScatterControl.cs:113–113](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L113-L113)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionScatterControl.IsAutoScale |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Zoom` · L114–114

[Drilling.UI/Views/CManualInspectionScatterControl.cs:114–114](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L114-L114)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionScatterControl.Zoom |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `MinXUm` · L115–115

[Drilling.UI/Views/CManualInspectionScatterControl.cs:115–115](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L115-L115)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionScatterControl.MinXUm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `MaxXUm` · L116–116

[Drilling.UI/Views/CManualInspectionScatterControl.cs:116–116](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L116-L116)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionScatterControl.MaxXUm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `MinYUm` · L117–117

[Drilling.UI/Views/CManualInspectionScatterControl.cs:117–117](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L117-L117)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionScatterControl.MinYUm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `MaxYUm` · L118–118

[Drilling.UI/Views/CManualInspectionScatterControl.cs:118–118](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L118-L118)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionScatterControl.MaxYUm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `GridUnitUm` · L119–119

[Drilling.UI/Views/CManualInspectionScatterControl.cs:119–119](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L119-L119)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Views.CManualInspectionScatterControl.GridUnitUm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `DisplayValuesInMm` · L120–130

[Drilling.UI/Views/CManualInspectionScatterControl.cs:120–130](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L120-L130)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionScatterControl.DisplayValuesInMm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_DisplayValuesInMm` · L122–122

[Drilling.UI/Views/CManualInspectionScatterControl.cs:122–122](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L122-L122)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionScatterControl.DisplayValuesInMm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_DisplayValuesInMm` · L123–129

[Drilling.UI/Views/CManualInspectionScatterControl.cs:123–129](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L123-L129)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionScatterControl.DisplayValuesInMm.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 127 | UpdateAutomationHelpText | resolved | void Drilling.UI.Views.CManualInspectionScatterControl.UpdateAutomationHelpText() · Drilling.UI/Views/CManualInspectionScatterControl.cs:281 |
| 128 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 125 | if | 조건에 따라 분기합니다: if (_displayValuesInMm == value) |
| 125 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 126 | assignment | 값을 대상에 대입합니다: _displayValuesInMm = value |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateAutomationHelpText() |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["set_DisplayValuesInMm"]
 N0["L125 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `RangeText` · L131–132

[Drilling.UI/Views/CManualInspectionScatterControl.cs:131–132](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L131-L132)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionScatterControl.RangeText |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 131 | DisplayAxisNumber | resolved | string Drilling.UI.Views.CManualInspectionScatterControl.DisplayAxisNumber(double) · Drilling.UI/Views/CManualInspectionScatterControl.cs:266 |
| 131 | DisplayAxisNumber | resolved | string Drilling.UI.Views.CManualInspectionScatterControl.DisplayAxisNumber(double) · Drilling.UI/Views/CManualInspectionScatterControl.cs:266 |
| 131 | DisplayAxisNumber | resolved | string Drilling.UI.Views.CManualInspectionScatterControl.DisplayAxisNumber(double) · Drilling.UI/Views/CManualInspectionScatterControl.cs:266 |
| 131 | DisplayAxisNumber | resolved | string Drilling.UI.Views.CManualInspectionScatterControl.DisplayAxisNumber(double) · Drilling.UI/Views/CManualInspectionScatterControl.cs:266 |
| 132 | DisplayAxisNumber | resolved | string Drilling.UI.Views.CManualInspectionScatterControl.DisplayAxisNumber(double) · Drilling.UI/Views/CManualInspectionScatterControl.cs:266 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayAxisNumber(MinXUm) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayAxisNumber(MaxXUm) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayAxisNumber(MinYUm) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayAxisNumber(MaxYUm) |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayAxisNumber(unit) |
| 132 | conditional-expression | 조건에 따라 결과식을 선택합니다: _gridUnitUm is double unit ? $" / UNIT {DisplayAxisNumber(unit)} {DisplayUnit}" : "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L134–146

[Drilling.UI/Views/CManualInspectionScatterControl.cs:134–146](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L134-L146)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionScatterControl.CManualInspectionScatterControl() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:41–41](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L41-L41) | new CManualInspectionScatterControl | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:202–202](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L202-L202) | new CManualInspectionScatterControl | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 137 | SetResourceReference | unresolved | None |
| 138 | SetResourceReference | unresolved | None |
| 139 | SetResourceReference | unresolved | None |
| 141 | ToolTipService.SetInitialShowDelay | unresolved | None |
| 142 | ToolTipService.SetShowDuration | unresolved | None |
| 143 | AutomationProperties.SetName | unresolved | None |
| 144 | UpdateAutomationHelpText | resolved | void Drilling.UI.Views.CManualInspectionScatterControl.UpdateAutomationHelpText() · Drilling.UI/Views/CManualInspectionScatterControl.cs:281 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 136 | assignment | 값을 대상에 대입합니다: Focusable = true |
| 136 | assignment | 값을 대상에 대입합니다: MinHeight = 270 |
| 136 | assignment | 값을 대상에 대입합니다: ClipToBounds = true |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetResourceReference(BackgroundProperty, "GridBackgroundBrush") |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetResourceReference(ForegroundProperty, "TextPrimaryBrush") |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetResourceReference(BorderBrushProperty, "GridLineBrush") |
| 140 | assignment | 값을 대상에 대입합니다: ToolTip = _tip |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToolTipService.SetInitialShowDelay(this, 180) |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToolTipService.SetShowDuration(this, 15000) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AutomationProperties.SetName(this, "리뷰 측정 편차 산포도") |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateAutomationHelpText() |
| 145 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = false |
| 145 | assignment | 값을 대상에 대입합니다: _hoverKey = null |
| 145 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: Unloaded += (_, _) => { _tip.IsOpen = false; _hoverKey = null; } |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnCreateAutomationPeer` · L148–148

[Drilling.UI/Views/CManualInspectionScatterControl.cs:148–148](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L148-L148)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | AutomationPeer Drilling.UI.Views.CManualInspectionScatterControl.OnCreateAutomationPeer() |
| 접근/수식자 | Protected / protected, override |
| 반환/값 타입 | AutomationPeer |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 148 | new CManualInspectionSurfacePeer | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSurfacePeer(this) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Configure` · L150–174

[Drilling.UI/Views/CManualInspectionScatterControl.cs:150–174](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L150-L174)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionScatterControl.Configure(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IEnumerable<string>, bool, double, double, string, string?, string, string, string) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| points | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> | None | False /  |
| selectedKeys | System.Collections.Generic.IEnumerable<string> | None | False /  |
| byHead | bool | None | False /  |
| toleranceXUm | double | None | False /  |
| toleranceYUm | double | None | False /  |
| emptyText | string | None | False /  |
| focusKey | string? | None | True / null |
| contextIdentity | string | None | True / "" |
| scopeIdentity | string | None | True / "" |
| dataKind | string | None | True / "WORKING" |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L44-L44) | scatter.Configure | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:55–55](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L55-L55) | scatter.Configure | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L58-L58) | scatter.Configure | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:64–64](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L64-L64) | scatter.Configure | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L76-L76) | scatter.Configure | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:78–78](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L78-L78) | scatter.Configure | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:206–206](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L206-L206) | standaloneScatter.Configure | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:216–216](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L216-L216) | standaloneScatter.Configure | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:219–219](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L219-L219) | standaloneScatter.Configure | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:225–225](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L225-L225) | standaloneScatter.Configure | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 154 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 155 | _points.Zip(points).All | resolved | bool System.Collections.Generic.IEnumerable<(Drilling.UI.Views.CManualInspectionUiPoint First, Drilling.UI.Views.CManualInspectionUiPoint Second)>.All<(Drilling.UI.Views.CManualInspectionUiPoint First, Drilling.UI.Views.CManualInspectionUiPoint Second)>(System.Func<(Drilling.UI.Views.CManualInspectionUiPoint First, Drilling.UI.Views.CManualInspectionUiPoint Second), bool>) |
| 155 | _points.Zip | resolved | System.Collections.Generic.IEnumerable<(Drilling.UI.Views.CManualInspectionUiPoint First, Drilling.UI.Views.CManualInspectionUiPoint Second)> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Zip<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>) |
| 155 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 158 | UpdateInteractionContext | resolved | void Drilling.UI.Views.CManualInspectionScatterControl.UpdateInteractionContext(string?, string, string) · Drilling.UI/Views/CManualInspectionScatterControl.cs:177 |
| 159 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEnumerable<string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 161 | AutomationProperties.SetName | unresolved | None |
| 162 | UpdateAutomationHelpText | resolved | void Drilling.UI.Views.CManualInspectionScatterControl.UpdateAutomationHelpText() · Drilling.UI/Views/CManualInspectionScatterControl.cs:281 |
| 165 | CManualInspectionScatterMetrics.Calculate | resolved | Drilling.UI.Views.CManualInspectionScatterMetrics Drilling.UI.Views.CManualInspectionScatterMetrics.Calculate(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>) · Drilling.UI/Views/CManualInspectionScatterControl.cs:28 |
| 166 | _pointByKey.Clear | resolved | void System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.Clear() |
| 167 | points.GroupBy(point => point.CellNo) .ToDictionary | resolved | System.Collections.Generic.Dictionary<int, int> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>>.ToDictionary<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>, int, int>(System.Func<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>, int>, System.Func<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>, int>) |
| 167 | points.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.GroupBy<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 168 | Math.Max | resolved | int System.Math.Max(int, int) |
| 168 | group.Select(point => point.Column).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<int>.Count<int>() |
| 168 | group.Select(point => point.Column).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 168 | group.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 169 | FitPopulation | resolved | void Drilling.UI.Views.CManualInspectionScatterControl.FitPopulation() · Drilling.UI/Views/CManualInspectionScatterControl.cs:213 |
| 173 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_points, points) |
| 154 | local-declaration | 지역 변수를 선언합니다: var samePoints = ReferenceEquals(_points, points) &#124;&#124; _points.Count == points.Count && _points.Zip(points).All(pair => ReferenceEquals(pair.First, pair.Second)); |
| 154 | variable-initializer | 변수의 초기값을 지정합니다: samePoints = ReferenceEquals(_points, points) &#124;&#124; _points.Count == points.Count && _points.Zip(points).All(pair => ReferenceEquals(pair.First, pair.Second)) |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _points.Zip(points).All(pair => ReferenceEquals(pair.First, pair.Second)) |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _points.Zip(points) |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(pair.First, pair.Second) |
| 156 | local-declaration | 지역 변수를 선언합니다: var changedScale = _toleranceX != toleranceXUm &#124;&#124; _toleranceY != toleranceYUm &#124;&#124; _byHead != byHead &#124;&#124; _dataKind != dataKind; |
| 156 | variable-initializer | 변수의 초기값을 지정합니다: changedScale = _toleranceX != toleranceXUm &#124;&#124; _toleranceY != toleranceYUm &#124;&#124; _byHead != byHead &#124;&#124; _dataKind != dataKind |
| 157 | assignment | 값을 대상에 대입합니다: _selectionBeforeClick = null |
| 157 | if | 조건에 따라 분기합니다: if (!_selectionDispatching && !samePoints) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateInteractionContext(focusKey, contextIdentity, scopeIdentity) |
| 159 | assignment | 값을 대상에 대입합니다: _points = points |
| 159 | assignment | 값을 대상에 대입합니다: _selected = new HashSet<string>(selectedKeys, StringComparer.Ordinal) |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(selectedKeys, StringComparer.Ordinal) |
| 160 | assignment | 값을 대상에 대입합니다: _byHead = byHead |
| 160 | assignment | 값을 대상에 대입합니다: _toleranceX = toleranceXUm |
| 160 | assignment | 값을 대상에 대입합니다: _toleranceY = toleranceYUm |
| 160 | assignment | 값을 대상에 대입합니다: _emptyText = emptyText |
| 160 | assignment | 값을 대상에 대입합니다: _dataKind = dataKind |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AutomationProperties.SetName(this, IsOffsetData ? "통합 보정값 산포도" : "리뷰 측정 편차 산포도") |
| 161 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsOffsetData ? "통합 보정값 산포도" : "리뷰 측정 편차 산포도" |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateAutomationHelpText() |
| 163 | if | 조건에 따라 분기합니다: if (!samePoints) |
| 165 | assignment | 값을 대상에 대입합니다: Metrics = CManualInspectionScatterMetrics.Calculate(points) |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionScatterMetrics.Calculate(points) |
| 166 | assignment | 값을 대상에 대입합니다: _pointByKey[point.Key] = point |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _pointByKey.Clear() |
| 166 | foreach | 컬렉션 요소를 순회합니다: foreach (var point in points) |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.GroupBy(point => point.CellNo) |
| 167 | assignment | 값을 대상에 대입합니다: _columnCountByCell = points.GroupBy(point => point.CellNo) .ToDictionary(group => group.Key, group => Math.Max(1, group.Select(point => point.Column).Distinct().Count())) |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.GroupBy(point => point.CellNo) .ToDictionary(group => group.Key, group => Math.Max(1, group.Select(point => point.Column).Distinct().Count())) |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, group.Select(point => point.Column).Distinct().Count()) |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(point => point.Column).Distinct().Count() |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(point => point.Column).Distinct() |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(point => point.Column) |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FitPopulation() |
| 169 | if | 조건에 따라 분기합니다: if (_autoScale) |
| 171 | if | 조건에 따라 분기합니다: if (!samePoints &#124;&#124; changedScale) |
| 172 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = false |
| 172 | assignment | 값을 대상에 대입합니다: _hoverSignature = "" |
| 172 | assignment | 값을 대상에 대입합니다: _hoverKey = null |
| 172 | assignment | 값을 대상에 대입합니다: _cycleCluster = "" |
| 172 | assignment | 값을 대상에 대입합니다: _cycleIndex = 0 |
| 173 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Configure"]
 N0["L157 if"]
 M -->|포함| N0
 N1["L163 if"]
 M -->|포함| N1
 N2["L166 foreach"]
 N1 -->|포함| N2
 N3["L169 if"]
 N1 -->|포함| N3
 N4["L171 if"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateInteractionContext` · L177–182

[Drilling.UI/Views/CManualInspectionScatterControl.cs:177–182](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L177-L182)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionScatterControl.UpdateInteractionContext(string?, string, string) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

원본 XML 주석:

````xml
/// <summary>Updates provenance/focus even when a host reuses the exact chart population.</summary>
````

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| focusKey | string? | None | False /  |
| contextIdentity | string | None | False /  |
| scopeIdentity | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:158–158](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L158-L158) | UpdateInteractionContext | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 179 | if | 조건에 따라 분기합니다: if (_contextIdentity != contextIdentity &#124;&#124; !_selectionDispatching && _scopeIdentity != scopeIdentity) |
| 180 | assignment | 값을 대상에 대입합니다: _selectionBeforeClick = null |
| 181 | assignment | 값을 대상에 대입합니다: _focusKey = focusKey |
| 181 | assignment | 값을 대상에 대입합니다: _contextIdentity = contextIdentity |
| 181 | assignment | 값을 대상에 대입합니다: _scopeIdentity = scopeIdentity |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateInteractionContext"]
 N0["L179 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetFixedHalfRange` · L184–189

[Drilling.UI/Views/CManualInspectionScatterControl.cs:184–189](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L184-L189)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionScatterControl.SetFixedHalfRange(double) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| halfRangeUm | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:50–50](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L50-L50) | scatter.SetFixedHalfRange | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:71–71](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L71-L71) | scatter.SetFixedHalfRange | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:204–204](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L204-L204) | scatter.SetFixedHalfRange | False |
| [tests/ManualInspection/UiHarness/OffsetInitCases.cs:52–52](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/OffsetInitCases.cs#L52-L52) | plot.SetFixedHalfRange | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 186 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 187 | new ArgumentOutOfRangeException | resolved | System.ArgumentOutOfRangeException.ArgumentOutOfRangeException(string?, string?) |
| 187 | nameof | unresolved | None |
| 188 | SetRange | resolved | void Drilling.UI.Views.CManualInspectionScatterControl.SetRange(double, double, double, bool, double) · Drilling.UI/Views/CManualInspectionScatterControl.cs:225 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(halfRangeUm) |
| 186 | if | 조건에 따라 분기합니다: if (!double.IsFinite(halfRangeUm) &#124;&#124; halfRangeUm <= 0) |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentOutOfRangeException(nameof(halfRangeUm), "고정 축 범위는 0보다 큰 유한한 µm 값이어야 합니다.") |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(halfRangeUm) |
| 187 | throw | 예외를 발생/전달합니다: throw new ArgumentOutOfRangeException(nameof(halfRangeUm), "고정 축 범위는 0보다 큰 유한한 µm 값이어야 합니다."); |
| 188 | assignment | 값을 대상에 대입합니다: _selectionBeforeClick = null |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetRange(0, 0, halfRangeUm, false) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetFixedHalfRange"]
 N0["L186 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetFixedRange` · L192–201

[Drilling.UI/Views/CManualInspectionScatterControl.cs:192–201](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L192-L201)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionScatterControl.SetFixedRange(double, double, double, double, double) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

원본 XML 주석:

````xml
/// <summary>Restores a bookmarked view. Both axes use the same half range; a wider requested axis wins.</summary>
````

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| minXUm | double | None | False /  |
| maxXUm | double | None | False /  |
| minYUm | double | None | False /  |
| maxYUm | double | None | False /  |
| referenceZoom | double | None | True / 1 |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1625–1625](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1625-L1625) | scatter.SetFixedRange | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 194 | new[] { minXUm, maxXUm, minYUm, maxYUm }.All | resolved | bool System.Collections.Generic.IEnumerable<double>.All<double>(System.Func<double, bool>) |
| 195 | new ArgumentOutOfRangeException | resolved | System.ArgumentOutOfRangeException.ArgumentOutOfRangeException(string?, string?) |
| 195 | nameof | unresolved | None |
| 196 | Math.Max | resolved | double System.Math.Max(double, double) |
| 198 | ValidRange | resolved | bool Drilling.UI.Views.CManualInspectionScatterControl.ValidRange(double, double, double) · Drilling.UI/Views/CManualInspectionScatterControl.cs:221 |
| 198 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 198 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 199 | new ArgumentOutOfRangeException | resolved | System.ArgumentOutOfRangeException.ArgumentOutOfRangeException(string?, string?) |
| 199 | nameof | unresolved | None |
| 200 | SetRange | resolved | void Drilling.UI.Views.CManualInspectionScatterControl.SetRange(double, double, double, bool, double) · Drilling.UI/Views/CManualInspectionScatterControl.cs:225 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[] { minXUm, maxXUm, minYUm, maxYUm }.All(double.IsFinite) |
| 194 | if | 조건에 따라 분기합니다: if (!new[] { minXUm, maxXUm, minYUm, maxYUm }.All(double.IsFinite) &#124;&#124; minXUm >= maxXUm &#124;&#124; minYUm >= maxYUm) |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentOutOfRangeException(nameof(minXUm), "축 범위는 유한한 최소값보다 큰 최대값이어야 합니다.") |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(minXUm) |
| 195 | throw | 예외를 발생/전달합니다: throw new ArgumentOutOfRangeException(nameof(minXUm), "축 범위는 유한한 최소값보다 큰 최대값이어야 합니다."); |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(maxXUm / 2 - minXUm / 2, maxYUm / 2 - minYUm / 2) |
| 196 | local-declaration | 지역 변수를 선언합니다: var half = Math.Max(maxXUm / 2 - minXUm / 2, maxYUm / 2 - minYUm / 2); |
| 196 | variable-initializer | 변수의 초기값을 지정합니다: half = Math.Max(maxXUm / 2 - minXUm / 2, maxYUm / 2 - minYUm / 2) |
| 197 | local-declaration | 지역 변수를 선언합니다: var cx = minXUm / 2 + maxXUm / 2; |
| 197 | local-declaration | 지역 변수를 선언합니다: var cy = minYUm / 2 + maxYUm / 2; |
| 197 | variable-initializer | 변수의 초기값을 지정합니다: cx = minXUm / 2 + maxXUm / 2 |
| 197 | variable-initializer | 변수의 초기값을 지정합니다: cy = minYUm / 2 + maxYUm / 2 |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidRange(cx, cy, half) |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(referenceZoom) |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(half * referenceZoom) |
| 198 | if | 조건에 따라 분기합니다: if (!ValidRange(cx, cy, half) &#124;&#124; !double.IsFinite(referenceZoom) &#124;&#124; referenceZoom <= 0 &#124;&#124; !double.IsFinite(half * referenceZoom)) |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentOutOfRangeException(nameof(minXUm), "표현 가능한 축 범위/배율을 벗어났습니다.") |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(minXUm) |
| 199 | throw | 예외를 발생/전달합니다: throw new ArgumentOutOfRangeException(nameof(minXUm), "표현 가능한 축 범위/배율을 벗어났습니다."); |
| 200 | assignment | 값을 대상에 대입합니다: _selectionBeforeClick = null |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetRange(cx, cy, half, false, referenceZoom) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetFixedRange"]
 N0["L194 if"]
 M -->|포함| N0
 N1["L198 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResetView` · L203–203

[Drilling.UI/Views/CManualInspectionScatterControl.cs:203–203](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L203-L203)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionScatterControl.ResetView() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:483–483](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L483-L483) | ResetView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:57–57](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L57-L57) | scatter.ResetView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:74–74](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L74-L74) | scatter.ResetView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L76-L76) | scatter.ResetView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:78–78](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L78-L78) | scatter.ResetView | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:211–211](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L211-L211) | scatter.ResetView | False |
| [tests/ManualInspection/UiHarness/OffsetInitCases.cs:52–52](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/OffsetInitCases.cs#L52-L52) | plot.ResetView | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 203 | FitPopulation | resolved | void Drilling.UI.Views.CManualInspectionScatterControl.FitPopulation() · Drilling.UI/Views/CManualInspectionScatterControl.cs:213 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 203 | assignment | 값을 대상에 대입합니다: _selectionBeforeClick = null |
| 203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FitPopulation() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetGridUnit` · L205–211

[Drilling.UI/Views/CManualInspectionScatterControl.cs:205–211](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L205-L211)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionScatterControl.SetGridUnit(double) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| gridUnitUm | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1626–1626](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1626-L1626) | scatter.SetGridUnit | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 207 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 208 | new ArgumentOutOfRangeException | resolved | System.ArgumentOutOfRangeException.ArgumentOutOfRangeException(string?, string?) |
| 208 | nameof | unresolved | None |
| 210 | ClearHover | resolved | void Drilling.UI.Views.CManualInspectionScatterControl.ClearHover() · Drilling.UI/Views/CManualInspectionScatterControl.cs:231 |
| 210 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler.Invoke(object?, System.EventArgs) |
| 210 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(gridUnitUm) |
| 207 | if | 조건에 따라 분기합니다: if (!double.IsFinite(gridUnitUm) &#124;&#124; gridUnitUm <= 0) |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentOutOfRangeException(nameof(gridUnitUm), "격자 단위는 0보다 큰 유한한 µm 값이어야 합니다.") |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(gridUnitUm) |
| 208 | throw | 예외를 발생/전달합니다: throw new ArgumentOutOfRangeException(nameof(gridUnitUm), "격자 단위는 0보다 큰 유한한 µm 값이어야 합니다."); |
| 209 | assignment | 값을 대상에 대입합니다: _gridUnitUm = gridUnitUm |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearHover() |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, EventArgs.Empty) |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetGridUnit"]
 N0["L207 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FitPopulation` · L213–219

[Drilling.UI/Views/CManualInspectionScatterControl.cs:213–219](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L213-L219)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionScatterControl.FitPopulation() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:169–169](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L169-L169) | FitPopulation | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:203–203](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L203-L203) | FitPopulation | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 215 | Metrics.ValidPoints.Select(point => Math.Max(Math.Abs(point.MeasurementXUm!.Value), Math.Abs(point.MeasurementYUm!.Value))).DefaultIfEmpty(0).Max | resolved | double System.Collections.Generic.IEnumerable<double>.Max() |
| 215 | Metrics.ValidPoints.Select(point => Math.Max(Math.Abs(point.MeasurementXUm!.Value), Math.Abs(point.MeasurementYUm!.Value))).DefaultIfEmpty | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<double>.DefaultIfEmpty<double>(double) |
| 215 | Metrics.ValidPoints.Select | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, double>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, double>) |
| 215 | Math.Max | resolved | double System.Math.Max(double, double) |
| 215 | Math.Abs | resolved | double System.Math.Abs(double) |
| 215 | Math.Abs | resolved | double System.Math.Abs(double) |
| 217 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 218 | SetRange | resolved | void Drilling.UI.Views.CManualInspectionScatterControl.SetRange(double, double, double, bool, double) · Drilling.UI/Views/CManualInspectionScatterControl.cs:225 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Metrics.ValidPoints.Select(point => Math.Max(Math.Abs(point.MeasurementXUm!.Value), Math.Abs(point.MeasurementYUm!.Value))).DefaultIfEmpty(0).Max() |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Metrics.ValidPoints.Select(point => Math.Max(Math.Abs(point.MeasurementXUm!.Value), Math.Abs(point.MeasurementYUm!.Value))).DefaultIfEmpty(0) |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Metrics.ValidPoints.Select(point => Math.Max(Math.Abs(point.MeasurementXUm!.Value), Math.Abs(point.MeasurementYUm!.Value))) |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(Math.Abs(point.MeasurementXUm!.Value), Math.Abs(point.MeasurementYUm!.Value)) |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(point.MeasurementXUm!.Value) |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(point.MeasurementYUm!.Value) |
| 215 | local-declaration | 지역 변수를 선언합니다: var maximum = Metrics.ValidPoints.Select(point => Math.Max(Math.Abs(point.MeasurementXUm!.Value), Math.Abs(point.MeasurementYUm!.Value))).DefaultIfEmpty(0).Max(); |
| 215 | variable-initializer | 변수의 초기값을 지정합니다: maximum = Metrics.ValidPoints.Select(point => Math.Max(Math.Abs(point.MeasurementXUm!.Value), Math.Abs(point.MeasurementYUm!.Value))).DefaultIfEmpty(0).Max() |
| 216 | local-declaration | 지역 변수를 선언합니다: var padded = maximum * 1.12; |
| 216 | variable-initializer | 변수의 초기값을 지정합니다: padded = maximum * 1.12 |
| 217 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(padded) |
| 217 | conditional-expression | 조건에 따라 결과식을 선택합니다: maximum == 0 ? .001 : double.IsFinite(padded) && padded > 0 ? padded : maximum |
| 217 | conditional-expression | 조건에 따라 결과식을 선택합니다: double.IsFinite(padded) && padded > 0 ? padded : maximum |
| 217 | local-declaration | 지역 변수를 선언합니다: var range = maximum == 0 ? .001 : double.IsFinite(padded) && padded > 0 ? padded : maximum; |
| 217 | variable-initializer | 변수의 초기값을 지정합니다: range = maximum == 0 ? .001 : double.IsFinite(padded) && padded > 0 ? padded : maximum |
| 218 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetRange(0, 0, range, true) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValidRange` · L221–223

[Drilling.UI/Views/CManualInspectionScatterControl.cs:221–223](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L221-L223)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionScatterControl.ValidRange(double, double, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cx | double | None | False /  |
| cy | double | None | False /  |
| half | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:198–198](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L198-L198) | ValidRange | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 221 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 221 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 222 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 222 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 222 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 223 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 223 | double.IsFinite | resolved | bool double.IsFinite(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(cx) |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(cy) |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(half) |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(cx - half) |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(cx + half) |
| 223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(cy - half) |
| 223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(cy + half) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetRange` · L225–229

[Drilling.UI/Views/CManualInspectionScatterControl.cs:225–229](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L225-L229)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionScatterControl.SetRange(double, double, double, bool, double) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cx | double | None | False /  |
| cy | double | None | False /  |
| half | double | None | False /  |
| automatic | bool | None | False /  |
| referenceZoom | double | None | True / 1 |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:188–188](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L188-L188) | SetRange | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:200–200](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L200-L200) | SetRange | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:218–218](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L218-L218) | SetRange | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 228 | ClearHover | resolved | void Drilling.UI.Views.CManualInspectionScatterControl.ClearHover() · Drilling.UI/Views/CManualInspectionScatterControl.cs:231 |
| 228 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler.Invoke(object?, System.EventArgs) |
| 228 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 227 | assignment | 값을 대상에 대입합니다: _centerX = cx |
| 227 | assignment | 값을 대상에 대입합니다: _centerY = cy |
| 227 | assignment | 값을 대상에 대입합니다: _halfRange = half |
| 227 | assignment | 값을 대상에 대입합니다: _referenceHalfRange = half * referenceZoom |
| 227 | assignment | 값을 대상에 대입합니다: _autoScale = automatic |
| 228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearHover() |
| 228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, EventArgs.Empty) |
| 228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ClearHover` · L231–237

[Drilling.UI/Views/CManualInspectionScatterControl.cs:231–237](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L231-L237)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionScatterControl.ClearHover() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:210–210](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L210-L210) | ClearHover | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:228–228](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L228-L228) | ClearHover | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:249–249](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L249-L249) | ClearHover | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 236 | _hits.Clear | resolved | void System.Collections.Generic.List<(string Key, Point Point)>.Clear() |
| 236 | _hitBuckets.Clear | resolved | void System.Collections.Generic.Dictionary<(int X, int Y), System.Collections.Generic.List<int>>.Clear() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 233 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = false |
| 233 | assignment | 값을 대상에 대입합니다: _hoverSignature = "" |
| 233 | assignment | 값을 대상에 대입합니다: _hoverKey = null |
| 233 | assignment | 값을 대상에 대입합니다: _cycleCluster = "" |
| 233 | assignment | 값을 대상에 대입합니다: _cycleIndex = 0 |
| 236 | assignment | 값을 대상에 대입합니다: _plotBounds = Rect.Empty |
| 236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hits.Clear() |
| 236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hitBuckets.Clear() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ZoomAt` · L239–250

[Drilling.UI/Views/CManualInspectionScatterControl.cs:239–250](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L239-L250)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionScatterControl.ZoomAt(double, Point) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| factor | double | None | False /  |
| origin | Point | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L62-L62) | scatter.ZoomAt | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L66-L66) | scatter.ZoomAt | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:67–67](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L67-L67) | scatter.ZoomAt | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:204–204](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L204-L204) | scatter.ZoomAt | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 241 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 241 | double.IsFinite | candidate | OverloadResolutionFailure |
| 241 | double.IsFinite | candidate | OverloadResolutionFailure |
| 242 | PlotBounds | resolved | Rect Drilling.UI.Views.CManualInspectionScatterControl.PlotBounds() · Drilling.UI/Views/CManualInspectionScatterControl.cs:252 |
| 244 | Math.Clamp | candidate | OverloadResolutionFailure |
| 245 | Math.Clamp | candidate | OverloadResolutionFailure |
| 247 | ValidRange | candidate | OverloadResolutionFailure |
| 247 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 249 | ClearHover | resolved | void Drilling.UI.Views.CManualInspectionScatterControl.ClearHover() · Drilling.UI/Views/CManualInspectionScatterControl.cs:231 |
| 249 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler.Invoke(object?, System.EventArgs) |
| 249 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(factor) |
| 241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(origin.X) |
| 241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(origin.Y) |
| 241 | if | 조건에 따라 분기합니다: if (!double.IsFinite(factor) &#124;&#124; factor <= 0 &#124;&#124; factor == 1 &#124;&#124; !double.IsFinite(origin.X) &#124;&#124; !double.IsFinite(origin.Y)) |
| 241 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PlotBounds() |
| 242 | if | 조건에 따라 분기합니다: if (plot.IsEmpty &#124;&#124; plot.Width <= 0) |
| 242 | local-declaration | 지역 변수를 선언합니다: var plot = PlotBounds(); |
| 242 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 242 | variable-initializer | 변수의 초기값을 지정합니다: plot = PlotBounds() |
| 243 | local-declaration | 지역 변수를 선언합니다: var next = _halfRange / factor; |
| 243 | variable-initializer | 변수의 초기값을 지정합니다: next = _halfRange / factor |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp((origin.X - (plot.Left + plot.Width / 2)) / (plot.Width / 2), -1, 1) |
| 244 | local-declaration | 지역 변수를 선언합니다: var nx = Math.Clamp((origin.X - (plot.Left + plot.Width / 2)) / (plot.Width / 2), -1, 1); |
| 244 | variable-initializer | 변수의 초기값을 지정합니다: nx = Math.Clamp((origin.X - (plot.Left + plot.Width / 2)) / (plot.Width / 2), -1, 1) |
| 245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(((plot.Top + plot.Height / 2) - origin.Y) / (plot.Height / 2), -1, 1) |
| 245 | local-declaration | 지역 변수를 선언합니다: var ny = Math.Clamp(((plot.Top + plot.Height / 2) - origin.Y) / (plot.Height / 2), -1, 1); |
| 245 | variable-initializer | 변수의 초기값을 지정합니다: ny = Math.Clamp(((plot.Top + plot.Height / 2) - origin.Y) / (plot.Height / 2), -1, 1) |
| 246 | local-declaration | 지역 변수를 선언합니다: var cx = _centerX + nx * (_halfRange - next); |
| 246 | local-declaration | 지역 변수를 선언합니다: var cy = _centerY + ny * (_halfRange - next); |
| 246 | variable-initializer | 변수의 초기값을 지정합니다: cx = _centerX + nx * (_halfRange - next) |
| 246 | variable-initializer | 변수의 초기값을 지정합니다: cy = _centerY + ny * (_halfRange - next) |
| 247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidRange(cx, cy, next) |
| 247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(_referenceHalfRange / next) |
| 247 | if | 조건에 따라 분기합니다: if (!ValidRange(cx, cy, next) &#124;&#124; !double.IsFinite(_referenceHalfRange / next)) |
| 247 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 248 | assignment | 값을 대상에 대입합니다: _halfRange = next |
| 248 | assignment | 값을 대상에 대입합니다: _centerX = cx |
| 248 | assignment | 값을 대상에 대입합니다: _centerY = cy |
| 248 | assignment | 값을 대상에 대입합니다: _autoScale = false |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearHover() |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, EventArgs.Empty) |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ZoomAt"]
 N0["L241 if"]
 M -->|포함| N0
 N1["L242 if"]
 M -->|포함| N1
 N2["L247 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PlotBounds` · L252–259

[Drilling.UI/Views/CManualInspectionScatterControl.cs:252–259](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L252-L259)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Rect Drilling.UI.Views.CManualInspectionScatterControl.PlotBounds() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Rect |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:242–242](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L242-L242) | PlotBounds | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:294–294](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L294-L294) | PlotBounds | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 257 | Math.Max | candidate | OverloadResolutionFailure |
| 257 | Math.Min | candidate | OverloadResolutionFailure |
| 258 | new Rect | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 254 | if | 조건에 따라 분기합니다: if (ActualWidth < 90 &#124;&#124; ActualHeight < 100) |
| 254 | return | 호출자에게 값 또는 제어를 반환합니다: return Rect.Empty; |
| 255 | local-declaration | 지역 변수를 선언합니다: const double left = 55, right = 26, top = 44, bottom = 52; |
| 255 | variable-initializer | 변수의 초기값을 지정합니다: left = 55 |
| 255 | variable-initializer | 변수의 초기값을 지정합니다: right = 26 |
| 255 | variable-initializer | 변수의 초기값을 지정합니다: top = 44 |
| 255 | variable-initializer | 변수의 초기값을 지정합니다: bottom = 52 |
| 256 | local-declaration | 지역 변수를 선언합니다: var width = ActualWidth - left - right; |
| 256 | local-declaration | 지역 변수를 선언합니다: var height = ActualHeight - top - bottom; |
| 256 | variable-initializer | 변수의 초기값을 지정합니다: width = ActualWidth - left - right |
| 256 | variable-initializer | 변수의 초기값을 지정합니다: height = ActualHeight - top - bottom |
| 257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, Math.Min(width, height)) |
| 257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(width, height) |
| 257 | local-declaration | 지역 변수를 선언합니다: var size = Math.Max(1, Math.Min(width, height)); |
| 257 | variable-initializer | 변수의 초기값을 지정합니다: size = Math.Max(1, Math.Min(width, height)) |
| 258 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(left + (width - size) / 2, top + (height - size) / 2, size, size) |
| 258 | return | 호출자에게 값 또는 제어를 반환합니다: return new Rect(left + (width - size) / 2, top + (height - size) / 2, size, size); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["PlotBounds"]
 N0["L254 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Normalized` · L261–262

[Drilling.UI/Views/CManualInspectionScatterControl.cs:261–262](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L261-L262)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Views.CManualInspectionScatterControl.Normalized(double, double, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |
| center | double | None | False /  |
| half | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:304–304](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L304-L304) | Normalized | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:304–304](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L304-L304) | Normalized | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:309–309](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L309-L309) | Normalized | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:309–309](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L309-L309) | Normalized | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:310–310](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L310-L310) | Normalized | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:310–310](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L310-L310) | Normalized | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:337–337](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L337-L337) | Normalized | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:338–338](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L338-L338) | Normalized | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:364–364](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L364-L364) | Normalized | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:365–365](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L365-L365) | Normalized | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 262 | double.IsFinite | resolved | bool double.IsFinite(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 262 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(delta) |
| 262 | conditional-expression | 조건에 따라 결과식을 선택합니다: double.IsFinite(delta) ? delta / half : value / half - center / half |
| 262 | local-declaration | 지역 변수를 선언합니다: var delta = value - center; |
| 262 | return | 호출자에게 값 또는 제어를 반환합니다: return double.IsFinite(delta) ? delta / half : value / half - center / half; |
| 262 | variable-initializer | 변수의 초기값을 지정합니다: delta = value - center |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AxisNumber` · L263–264

[Drilling.UI/Views/CManualInspectionScatterControl.cs:263–264](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L263-L264)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionScatterControl.AxisNumber(double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:268–268](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L268-L268) | AxisNumber | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 263 | Math.Abs | resolved | double System.Math.Abs(double) |
| 263 | Math.Abs | resolved | double System.Math.Abs(double) |
| 264 | value.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 264 | value.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(value) |
| 263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(value) |
| 263 | conditional-expression | 조건에 따라 결과식을 선택합니다: value != 0 && (Math.Abs(value) < .01 &#124;&#124; Math.Abs(value) >= 10000) ? value.ToString("0.##E+0", CultureInfo.InvariantCulture) : value.ToString("0.###", CultureInfo.InvariantCulture) |
| 264 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.ToString("0.##E+0", CultureInfo.InvariantCulture) |
| 264 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.ToString("0.###", CultureInfo.InvariantCulture) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DisplayAxisNumber` · L266–268

[Drilling.UI/Views/CManualInspectionScatterControl.cs:266–268](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L266-L268)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionScatterControl.DisplayAxisNumber(double) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:131–131](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L131-L131) | DisplayAxisNumber | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:131–131](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L131-L131) | DisplayAxisNumber | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:131–131](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L131-L131) | DisplayAxisNumber | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:131–131](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L131-L131) | DisplayAxisNumber | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:132–132](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L132-L132) | DisplayAxisNumber | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:328–328](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L328-L328) | DisplayAxisNumber | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:328–328](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L328-L328) | DisplayAxisNumber | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:403–403](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L403-L403) | DisplayAxisNumber | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:409–409](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L409-L409) | DisplayAxisNumber | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 267 | (value / 1000.0).ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 268 | AxisNumber | resolved | string Drilling.UI.Views.CManualInspectionScatterControl.AxisNumber(double) · Drilling.UI/Views/CManualInspectionScatterControl.cs:263 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 266 | conditional-expression | 조건에 따라 결과식을 선택합니다: _displayValuesInMm ? (value / 1000.0).ToString("0.######", CultureInfo.InvariantCulture) : AxisNumber(value) |
| 267 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (value / 1000.0).ToString("0.######", CultureInfo.InvariantCulture) |
| 268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AxisNumber(value) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `DisplayUnit` · L269–269

[Drilling.UI/Views/CManualInspectionScatterControl.cs:269–269](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L269-L269)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionScatterControl.DisplayUnit |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 269 | conditional-expression | 조건에 따라 결과식을 선택합니다: _displayValuesInMm ? "mm" : "µm" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DisplayPair` · L270–279

[Drilling.UI/Views/CManualInspectionScatterControl.cs:270–279](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L270-L279)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionScatterControl.DisplayPair(double?, double?) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| x | double? | None | False /  |
| y | double? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:497–497](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L497-L497) | DisplayPair | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:498–498](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L498-L498) | DisplayPair | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 278 | Number | resolved | string Number(double?) · Drilling.UI/Views/CManualInspectionScatterControl.cs:272 |
| 278 | Number | resolved | string Number(double?) · Drilling.UI/Views/CManualInspectionScatterControl.cs:272 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number(x) |
| 278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number(y) |
| 278 | return | 호출자에게 값 또는 제어를 반환합니다: return $"{Number(x)} / {Number(y)}"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Number` · L272–277

[Drilling.UI/Views/CManualInspectionScatterControl.cs:272–277](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L272-L277)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Number(double?) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:278–278](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L278-L278) | Number | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:278–278](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L278-L278) | Number | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 274 | CManualInspectionUiPoint.Finite | resolved | bool Drilling.UI.Views.CManualInspectionUiPoint.Finite(double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:123 |
| 276 | displayed.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 274 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionUiPoint.Finite(value) |
| 274 | if | 조건에 따라 분기합니다: if (!CManualInspectionUiPoint.Finite(value)) |
| 274 | return | 호출자에게 값 또는 제어를 반환합니다: return "—"; |
| 275 | conditional-expression | 조건에 따라 결과식을 선택합니다: _displayValuesInMm ? value!.Value / 1000.0 : value!.Value |
| 275 | local-declaration | 지역 변수를 선언합니다: var displayed = _displayValuesInMm ? value!.Value / 1000.0 : value!.Value; |
| 275 | variable-initializer | 변수의 초기값을 지정합니다: displayed = _displayValuesInMm ? value!.Value / 1000.0 : value!.Value |
| 276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displayed.ToString(_displayValuesInMm ? "+0.0000;-0.0000;0.0000" : "+0.000;-0.000;0.000", CultureInfo.InvariantCulture) |
| 276 | conditional-expression | 조건에 따라 결과식을 선택합니다: _displayValuesInMm ? "+0.0000;-0.0000;0.0000" : "+0.000;-0.000;0.000" |
| 276 | return | 호출자에게 값 또는 제어를 반환합니다: return displayed.ToString(_displayValuesInMm ? "+0.0000;-0.0000;0.0000" : "+0.000;-0.000;0.000", CultureInfo.InvariantCulture); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Number"]
 N0["L274 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateAutomationHelpText` · L281–288

[Drilling.UI/Views/CManualInspectionScatterControl.cs:281–288](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L281-L288)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionScatterControl.UpdateAutomationHelpText() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:127–127](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L127-L127) | UpdateAutomationHelpText | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:144–144](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L144-L144) | UpdateAutomationHelpText | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:162–162](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L162-L162) | UpdateAutomationHelpText | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 283 | AutomationProperties.SetHelpText | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 283 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AutomationProperties.SetHelpText(this, (IsOffsetData ? $"가로/세로는 누적 통합 보정값 X/Y {DisplayUnit}입니다. 측정 잔류 오차나 공차 판정과 구분합니다. " : $"가로 ΔX, 세로 ΔY는 {DisplayUnit}이며 점선은 실제 측정 공차입니다. ") + "두 축 축척은 같으며 더블클릭은 현재 모집단 자동 맞춤입니다. 겹친 점은 … |
| 284 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsOffsetData ? $"가로/세로는 누적 통합 보정값 X/Y {DisplayUnit}입니다. 측정 잔류 오차나 공차 판정과 구분합니다. " : $"가로 ΔX, 세로 ΔY는 {DisplayUnit}이며 점선은 실제 측정 공차입니다. " |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnRender` · L290–393

[Drilling.UI/Views/CManualInspectionScatterControl.cs:290–393](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L290-L393)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionScatterControl.OnRender(DrawingContext) |
| 접근/수식자 | Protected / protected, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| dc | DrawingContext | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 292 | base.OnRender | unresolved | None |
| 292 | _hits.Clear | resolved | void System.Collections.Generic.List<(string Key, Point Point)>.Clear() |
| 292 | _hitBuckets.Clear | resolved | void System.Collections.Generic.Dictionary<(int X, int Y), System.Collections.Generic.List<int>>.Clear() |
| 293 | dc.DrawRectangle | unresolved | None |
| 293 | new Rect | unresolved | None |
| 294 | PlotBounds | resolved | Rect Drilling.UI.Views.CManualInspectionScatterControl.PlotBounds() · Drilling.UI/Views/CManualInspectionScatterControl.cs:252 |
| 298 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 298 | Math.Abs | resolved | double System.Math.Abs(double) |
| 299 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 299 | Math.Abs | resolved | double System.Math.Abs(double) |
| 301 | dc.DrawRectangle | unresolved | None |
| 301 | new Pen | unresolved | None |
| 303 | DrawGrid | candidate | OverloadResolutionFailure |
| 304 | Normalized | resolved | double Drilling.UI.Views.CManualInspectionScatterControl.Normalized(double, double, double) · Drilling.UI/Views/CManualInspectionScatterControl.cs:261 |
| 304 | Normalized | resolved | double Drilling.UI.Views.CManualInspectionScatterControl.Normalized(double, double, double) · Drilling.UI/Views/CManualInspectionScatterControl.cs:261 |
| 305 | new Pen | unresolved | None |
| 306 | Math.Abs | resolved | double System.Math.Abs(double) |
| 306 | dc.DrawLine | unresolved | None |
| 306 | new | unresolved | None |
| 306 | new | unresolved | None |
| 307 | Math.Abs | resolved | double System.Math.Abs(double) |
| 307 | dc.DrawLine | unresolved | None |
| 307 | new | unresolved | None |
| 307 | new | unresolved | None |
| 308 | new Pen | unresolved | None |
| 308 | CManualInspectionDrawing.Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1820 |
| 309 | Normalized | resolved | double Drilling.UI.Views.CManualInspectionScatterControl.Normalized(double, double, double) · Drilling.UI/Views/CManualInspectionScatterControl.cs:261 |
| 309 | Normalized | resolved | double Drilling.UI.Views.CManualInspectionScatterControl.Normalized(double, double, double) · Drilling.UI/Views/CManualInspectionScatterControl.cs:261 |
| 310 | Normalized | resolved | double Drilling.UI.Views.CManualInspectionScatterControl.Normalized(double, double, double) · Drilling.UI/Views/CManualInspectionScatterControl.cs:261 |
| 310 | Normalized | resolved | double Drilling.UI.Views.CManualInspectionScatterControl.Normalized(double, double, double) · Drilling.UI/Views/CManualInspectionScatterControl.cs:261 |
| 311 | Math.Clamp | resolved | double System.Math.Clamp(double, double, double) |
| 311 | Math.Clamp | resolved | double System.Math.Clamp(double, double, double) |
| 312 | Math.Clamp | resolved | double System.Math.Clamp(double, double, double) |
| 312 | Math.Clamp | resolved | double System.Math.Clamp(double, double, double) |
| 317 | dc.DrawRectangle | unresolved | None |
| 317 | CManualInspectionDrawing.Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1820 |
| 317 | new Rect | unresolved | None |
| 317 | Math.Max | candidate | OverloadResolutionFailure |
| 317 | Math.Max | candidate | OverloadResolutionFailure |
| 318 | Math.Abs | resolved | double System.Math.Abs(double) |
| 318 | dc.DrawLine | unresolved | None |
| 318 | new | unresolved | None |
| 318 | new | unresolved | None |
| 319 | Math.Abs | resolved | double System.Math.Abs(double) |
| 319 | dc.DrawLine | unresolved | None |
| 319 | new | unresolved | None |
| 319 | new | unresolved | None |
| 320 | Math.Abs | resolved | double System.Math.Abs(double) |
| 320 | dc.DrawLine | unresolved | None |
| 320 | new | unresolved | None |
| 320 | new | unresolved | None |
| 321 | Math.Abs | resolved | double System.Math.Abs(double) |
| 321 | dc.DrawLine | unresolved | None |
| 321 | new | unresolved | None |
| 321 | new | unresolved | None |
| 323 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 323 | new Point | unresolved | None |
| 323 | Math.Max | candidate | OverloadResolutionFailure |
| 324 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 324 | new Point | unresolved | None |
| 325 | new[] { tx0, tx1, ty0, ty1 }.All | resolved | bool System.Collections.Generic.IEnumerable<double>.All<double>(System.Func<double, bool>) |
| 325 | Math.Abs | resolved | double System.Math.Abs(double) |
| 326 | Math.Abs | resolved | double System.Math.Abs(double) |
| 326 | Math.Abs | resolved | double System.Math.Abs(double) |
| 327 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 328 | DisplayAxisNumber | resolved | string Drilling.UI.Views.CManualInspectionScatterControl.DisplayAxisNumber(double) · Drilling.UI/Views/CManualInspectionScatterControl.cs:266 |
| 328 | DisplayAxisNumber | resolved | string Drilling.UI.Views.CManualInspectionScatterControl.DisplayAxisNumber(double) · Drilling.UI/Views/CManualInspectionScatterControl.cs:266 |
| 330 | new Point | unresolved | None |
| 330 | Math.Max | candidate | OverloadResolutionFailure |
| 331 | Metrics.ValidPoints.Select(p => _byHead ? p.HeadNo : p.CellNo).Distinct().OrderBy(x => x).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 331 | Metrics.ValidPoints.Select(p => _byHead ? p.HeadNo : p.CellNo).Distinct().OrderBy | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.OrderBy<int, int>(System.Func<int, int>) |
| 331 | Metrics.ValidPoints.Select(p => _byHead ? p.HeadNo : p.CellNo).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 331 | Metrics.ValidPoints.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 332 | groups.Select((number, index) => (number, index)).ToDictionary | resolved | System.Collections.Generic.Dictionary<int, int> System.Collections.Generic.IEnumerable<(int number, int index)>.ToDictionary<(int number, int index), int, int>(System.Func<(int number, int index), int>, System.Func<(int number, int index), int>) |
| 332 | groups.Select | resolved | System.Collections.Generic.IEnumerable<(int number, int index)> System.Collections.Generic.IEnumerable<int>.Select<int, (int number, int index)>(System.Func<int, int, (int number, int index)>) |
| 333 | dc.PushClip | unresolved | None |
| 333 | new RectangleGeometry | unresolved | None |
| 334 | new List<(CManualInspectionUiPoint Point, Point At)> | resolved | System.Collections.Generic.List<(Drilling.UI.Views.CManualInspectionUiPoint Point, Point At)>.List() |
| 337 | Normalized | resolved | double Drilling.UI.Views.CManualInspectionScatterControl.Normalized(double, double, double) · Drilling.UI/Views/CManualInspectionScatterControl.cs:261 |
| 338 | Normalized | resolved | double Drilling.UI.Views.CManualInspectionScatterControl.Normalized(double, double, double) · Drilling.UI/Views/CManualInspectionScatterControl.cs:261 |
| 339 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 339 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 339 | Math.Abs | resolved | double System.Math.Abs(double) |
| 339 | Math.Abs | resolved | double System.Math.Abs(double) |
| 342 | Math.Max | resolved | int System.Math.Max(int, int) |
| 343 | CManualInspectionDrawing.Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1820 |
| 344 | CManualInspectionDrawing.Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1820 |
| 345 | CManualInspectionDrawing.Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1820 |
| 346 | _selected.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 347 | CManualInspectionDrawing.Marker | resolved | void Drilling.UI.Views.CManualInspectionDrawing.Marker(DrawingContext, Point, double, Brush, string, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1867 |
| 347 | new Point | unresolved | None |
| 349 | selectedHits.Add | resolved | void System.Collections.Generic.List<(Drilling.UI.Views.CManualInspectionUiPoint Point, Point At)>.Add((Drilling.UI.Views.CManualInspectionUiPoint Point, Point At)) |
| 349 | new Point | unresolved | None |
| 350 | _hits.Add | resolved | void System.Collections.Generic.List<(string Key, Point Point)>.Add((string Key, Point Point)) |
| 350 | new Point | unresolved | None |
| 351 | Math.Floor | candidate | OverloadResolutionFailure |
| 351 | Math.Floor | candidate | OverloadResolutionFailure |
| 352 | _hitBuckets.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<(int X, int Y), System.Collections.Generic.List<int>>.TryGetValue((int X, int Y), out System.Collections.Generic.List<int>) |
| 353 | bucket.Add | resolved | void System.Collections.Generic.List<int>.Add(int) |
| 357 | _selected.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 358 | dc.DrawEllipse | unresolved | None |
| 358 | new Pen | unresolved | None |
| 359 | dc.DrawEllipse | unresolved | None |
| 359 | new Pen | unresolved | None |
| 359 | CManualInspectionDrawing.Resource | candidate | OverloadResolutionFailure |
| 362 | CManualInspectionUiPoint.Finite | resolved | bool Drilling.UI.Views.CManualInspectionUiPoint.Finite(double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:123 |
| 362 | CManualInspectionUiPoint.Finite | resolved | bool Drilling.UI.Views.CManualInspectionUiPoint.Finite(double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:123 |
| 364 | Normalized | resolved | double Drilling.UI.Views.CManualInspectionScatterControl.Normalized(double, double, double) · Drilling.UI/Views/CManualInspectionScatterControl.cs:261 |
| 365 | Normalized | resolved | double Drilling.UI.Views.CManualInspectionScatterControl.Normalized(double, double, double) · Drilling.UI/Views/CManualInspectionScatterControl.cs:261 |
| 366 | new Pen | unresolved | None |
| 367 | double.IsFinite | candidate | OverloadResolutionFailure |
| 367 | double.IsFinite | candidate | OverloadResolutionFailure |
| 367 | plot.Contains | unresolved | None |
| 367 | new Point | unresolved | None |
| 369 | dc.DrawLine | unresolved | None |
| 369 | new Point | unresolved | None |
| 369 | new Point | unresolved | None |
| 370 | dc.DrawLine | unresolved | None |
| 370 | new Point | unresolved | None |
| 370 | new Point | unresolved | None |
| 373 | dc.Pop | unresolved | None |
| 378 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 378 | new Point | unresolved | None |
| 378 | Math.Max | candidate | OverloadResolutionFailure |
| 382 | groups.Take | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Take<int>(int) |
| 384 | Math.Max | resolved | int System.Math.Max(int, int) |
| 385 | CManualInspectionDrawing.Color | resolved | Brush Drilling.UI.Views.CManualInspectionDrawing.Color(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1820 |
| 386 | CManualInspectionDrawing.Marker | resolved | void Drilling.UI.Views.CManualInspectionDrawing.Marker(DrawingContext, Point, double, Brush, string, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1867 |
| 386 | new Point | unresolved | None |
| 387 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 387 | new Point | unresolved | None |
| 391 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 392 | new Point | unresolved | None |
| 392 | Math.Max | candidate | OverloadResolutionFailure |
| 392 | Math.Max | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnRender(dc) |
| 292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hits.Clear() |
| 292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hitBuckets.Clear() |
| 293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dc.DrawRectangle(Background ?? Brushes.Transparent, null, new Rect(0, 0, ActualWidth, ActualHeight)) |
| 293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(0, 0, ActualWidth, ActualHeight) |
| 294 | assignment | 값을 대상에 대입합니다: _plotBounds = PlotBounds() |
| 294 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PlotBounds() |
| 295 | if | 조건에 따라 분기합니다: if (_plotBounds.IsEmpty) |
| 295 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 296 | local-declaration | 지역 변수를 선언합니다: var plot = _plotBounds; |
| 296 | local-declaration | 지역 변수를 선언합니다: var size = plot.Width; |
| 296 | variable-initializer | 변수의 초기값을 지정합니다: plot = _plotBounds |
| 296 | variable-initializer | 변수의 초기값을 지정합니다: size = plot.Width |
| 297 | local-declaration | 지역 변수를 선언합니다: var cx = plot.Left + size / 2; |
| 297 | local-declaration | 지역 변수를 선언합니다: var cy = plot.Top + size / 2; |
| 297 | variable-initializer | 변수의 초기값을 지정합니다: cx = plot.Left + size / 2 |
| 297 | variable-initializer | 변수의 초기값을 지정합니다: cy = plot.Top + size / 2 |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(_toleranceX) |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(_toleranceX) |
| 298 | conditional-expression | 조건에 따라 결과식을 선택합니다: double.IsFinite(_toleranceX) ? Math.Abs(_toleranceX) : 0 |
| 298 | local-declaration | 지역 변수를 선언합니다: var tolX = double.IsFinite(_toleranceX) ? Math.Abs(_toleranceX) : 0; |
| 298 | variable-initializer | 변수의 초기값을 지정합니다: tolX = double.IsFinite(_toleranceX) ? Math.Abs(_toleranceX) : 0 |
| 299 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(_toleranceY) |
| 299 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(_toleranceY) |
| 299 | conditional-expression | 조건에 따라 결과식을 선택합니다: double.IsFinite(_toleranceY) ? Math.Abs(_toleranceY) : 0 |
| 299 | local-declaration | 지역 변수를 선언합니다: var tolY = double.IsFinite(_toleranceY) ? Math.Abs(_toleranceY) : 0; |
| 299 | variable-initializer | 변수의 초기값을 지정합니다: tolY = double.IsFinite(_toleranceY) ? Math.Abs(_toleranceY) : 0 |
| 300 | local-declaration | 지역 변수를 선언합니다: var line = BorderBrush ?? Brushes.LightGray; |
| 300 | variable-initializer | 변수의 초기값을 지정합니다: line = BorderBrush ?? Brushes.LightGray |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dc.DrawRectangle(null, new Pen(line, .8), plot) |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(line, .8) |
| 302 | conditional-expression | 조건에 따라 결과식을 선택합니다: _gridUnitUm is > 0 ? _gridUnitUm.Value : _halfRange / 2 |
| 302 | local-declaration | 지역 변수를 선언합니다: var gridUnit = _gridUnitUm is > 0 ? _gridUnitUm.Value : _halfRange / 2; |
| 302 | variable-initializer | 변수의 초기값을 지정합니다: gridUnit = _gridUnitUm is > 0 ? _gridUnitUm.Value : _halfRange / 2 |
| 303 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawGrid(dc, plot, line, gridUnit) |
| 304 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalized(0, _centerX, _halfRange) |
| 304 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalized(0, _centerY, _halfRange) |
| 304 | local-declaration | 지역 변수를 선언합니다: var zx = Normalized(0, _centerX, _halfRange); |
| 304 | local-declaration | 지역 변수를 선언합니다: var zy = Normalized(0, _centerY, _halfRange); |
| 304 | variable-initializer | 변수의 초기값을 지정합니다: zx = Normalized(0, _centerX, _halfRange) |
| 304 | variable-initializer | 변수의 초기값을 지정합니다: zy = Normalized(0, _centerY, _halfRange) |
| 305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(Foreground ?? line, .95) |
| 305 | local-declaration | 지역 변수를 선언합니다: var zeroPen = new Pen(Foreground ?? line, .95); |
| 305 | variable-initializer | 변수의 초기값을 지정합니다: zeroPen = new Pen(Foreground ?? line, .95) |
| 306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(zx) |
| 306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dc.DrawLine(zeroPen, new(cx + zx * size / 2, plot.Top), new(cx + zx * size / 2, plot.Bottom)) |
| 306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(cx + zx * size / 2, plot.Top) |
| 306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(cx + zx * size / 2, plot.Bottom) |
| 306 | if | 조건에 따라 분기합니다: if (Math.Abs(zx) <= 1) |
| 307 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(zy) |
| 307 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dc.DrawLine(zeroPen, new(plot.Left, cy - zy * size / 2), new(plot.Right, cy - zy * size / 2)) |
| 307 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(plot.Left, cy - zy * size / 2) |
| 307 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(plot.Right, cy - zy * size / 2) |
| 307 | if | 조건에 따라 분기합니다: if (Math.Abs(zy) <= 1) |
| 308 | assignment | 값을 대상에 대입합니다: DashStyle = DashStyles.Dash |
| 308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(CManualInspectionDrawing.Color("#B99A5B"), 1.2) { DashStyle = DashStyles.Dash } |
| 308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Color("#B99A5B") |
| 308 | local-declaration | 지역 변수를 선언합니다: var tolerancePen = new Pen(CManualInspectionDrawing.Color("#B99A5B"), 1.2) { DashStyle = DashStyles.Dash }; |
| 308 | variable-initializer | 변수의 초기값을 지정합니다: tolerancePen = new Pen(CManualInspectionDrawing.Color("#B99A5B"), 1.2) { DashStyle = DashStyles.Dash } |
| 309 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalized(-tolX, _centerX, _halfRange) |
| 309 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalized(tolX, _centerX, _halfRange) |
| 309 | local-declaration | 지역 변수를 선언합니다: var tx0 = Normalized(-tolX, _centerX, _halfRange); |
| 309 | local-declaration | 지역 변수를 선언합니다: var tx1 = Normalized(tolX, _centerX, _halfRange); |
| 309 | variable-initializer | 변수의 초기값을 지정합니다: tx0 = Normalized(-tolX, _centerX, _halfRange) |
| 309 | variable-initializer | 변수의 초기값을 지정합니다: tx1 = Normalized(tolX, _centerX, _halfRange) |
| 310 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalized(-tolY, _centerY, _halfRange) |
| 310 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalized(tolY, _centerY, _halfRange) |
| 310 | local-declaration | 지역 변수를 선언합니다: var ty0 = Normalized(-tolY, _centerY, _halfRange); |
| 310 | local-declaration | 지역 변수를 선언합니다: var ty1 = Normalized(tolY, _centerY, _halfRange); |
| 310 | variable-initializer | 변수의 초기값을 지정합니다: ty0 = Normalized(-tolY, _centerY, _halfRange) |
| 310 | variable-initializer | 변수의 초기값을 지정합니다: ty1 = Normalized(tolY, _centerY, _halfRange) |
| 311 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(tx0, -1, 1) |
| 311 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(tx1, -1, 1) |
| 311 | local-declaration | 지역 변수를 선언합니다: var left = cx + Math.Clamp(tx0, -1, 1) * size / 2; |
| 311 | local-declaration | 지역 변수를 선언합니다: var right = cx + Math.Clamp(tx1, -1, 1) * size / 2; |
| 311 | variable-initializer | 변수의 초기값을 지정합니다: left = cx + Math.Clamp(tx0, -1, 1) * size / 2 |
| 311 | variable-initializer | 변수의 초기값을 지정합니다: right = cx + Math.Clamp(tx1, -1, 1) * size / 2 |
| 312 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(ty1, -1, 1) |
| 312 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(ty0, -1, 1) |
| 312 | local-declaration | 지역 변수를 선언합니다: var top = cy - Math.Clamp(ty1, -1, 1) * size / 2; |
| 312 | local-declaration | 지역 변수를 선언합니다: var bottom = cy - Math.Clamp(ty0, -1, 1) * size / 2; |
| 312 | variable-initializer | 변수의 초기값을 지정합니다: top = cy - Math.Clamp(ty1, -1, 1) * size / 2 |
| 312 | variable-initializer | 변수의 초기값을 지정합니다: bottom = cy - Math.Clamp(ty0, -1, 1) * size / 2 |
| 315 | if | 조건에 따라 분기합니다: if (!IsOffsetData) |
| 317 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dc.DrawRectangle(CManualInspectionDrawing.Color("#0AB99A5B"), null, new Rect(left, top, Math.Max(0, right - left), Math.Max(0, bottom - top))) |
| 317 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Color("#0AB99A5B") |
| 317 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(left, top, Math.Max(0, right - left), Math.Max(0, bottom - top)) |
| 317 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, right - left) |
| 317 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, bottom - top) |
| 318 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(tx0) |
| 318 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dc.DrawLine(tolerancePen, new(left, top), new(left, bottom)) |
| 318 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(left, top) |
| 318 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(left, bottom) |
| 318 | if | 조건에 따라 분기합니다: if (Math.Abs(tx0) <= 1) |
| 319 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(tx1) |
| 319 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dc.DrawLine(tolerancePen, new(right, top), new(right, bottom)) |
| 319 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(right, top) |
| 319 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(right, bottom) |
| 319 | if | 조건에 따라 분기합니다: if (Math.Abs(tx1) <= 1) |
| 320 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(ty0) |
| 320 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dc.DrawLine(tolerancePen, new(left, bottom), new(right, bottom)) |
| 320 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(left, bottom) |
| 320 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(right, bottom) |
| 320 | if | 조건에 따라 분기합니다: if (Math.Abs(ty0) <= 1) |
| 321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(ty1) |
| 321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dc.DrawLine(tolerancePen, new(left, top), new(right, top)) |
| 321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(left, top) |
| 321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(right, top) |
| 321 | if | 조건에 따라 분기합니다: if (Math.Abs(ty1) <= 1) |
| 323 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(dc, this, IsOffsetData ? $"보정 X ({DisplayUnit})" : $"ΔX ({DisplayUnit})", new Point(Math.Max(0, cx + size / 2 - (IsOffsetData ? 70 : 44)), cy + size / 2 + 22), 10, Foreground) |
| 323 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(Math.Max(0, cx + size / 2 - (IsOffsetData ? 70 : 44)), cy + size / 2 + 22) |
| 323 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, cx + size / 2 - (IsOffsetData ? 70 : 44)) |
| 323 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsOffsetData ? $"보정 X ({DisplayUnit})" : $"ΔX ({DisplayUnit})" |
| 323 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsOffsetData ? 70 : 44 |
| 324 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(dc, this, IsOffsetData ? $"보정 Y ({DisplayUnit})" : $"ΔY ({DisplayUnit})", new Point(8, 3), 10, Foreground) |
| 324 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(8, 3) |
| 324 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsOffsetData ? $"보정 Y ({DisplayUnit})" : $"ΔY ({DisplayUnit})" |
| 325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[] { tx0, tx1, ty0, ty1 }.All(value => Math.Abs(value) > 1) |
| 325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(value) |
| 325 | local-declaration | 지역 변수를 선언합니다: var toleranceOutside = new[] { tx0, tx1, ty0, ty1 }.All(value => Math.Abs(value) > 1); |
| 325 | variable-initializer | 변수의 초기값을 지정합니다: toleranceOutside = new[] { tx0, tx1, ty0, ty1 }.All(value => Math.Abs(value) > 1) |
| 326 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(zx) |
| 326 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(zy) |
| 326 | local-declaration | 지역 변수를 선언합니다: var zeroOutside = Math.Abs(zx) > 1 &#124;&#124; Math.Abs(zy) > 1; |
| 326 | variable-initializer | 변수의 초기값을 지정합니다: zeroOutside = Math.Abs(zx) > 1 &#124;&#124; Math.Abs(zy) > 1 |
| 327 | conditional-expression | 조건에 따라 결과식을 선택합니다: _dataKind == "OFFSETS_DRAFT" ? " · 미저장" : "" |
| 327 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsOffsetData ? "통합 보정값 · 누적 보정량 · 동일 축척" + (_dataKind == "OFFSETS_DRAFT" ? " · 미저장" : "") : $"공차 X ±{DisplayAxisNumber(tolX)} / Y ±{DisplayAxisNumber(tolY)} {DisplayUnit} · 동일 축척" + (toleranceOutside ? " · 공차 경계 축 밖" : "") |
| 327 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(dc, this, (IsOffsetData ? "통합 보정값 · 누적 보정량 · 동일 축척" + (_dataKind == "OFFSETS_DRAFT" ? " · 미저장" : "") : $"공차 X ±{DisplayAxisNumber(tolX)} / Y ±{DisplayAxisNumber(tolY)} {DisplayUnit} · 동일 축척"… |
| 328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayAxisNumber(tolX) |
| 328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayAxisNumber(tolY) |
| 328 | conditional-expression | 조건에 따라 결과식을 선택합니다: toleranceOutside ? " · 공차 경계 축 밖" : "" |
| 329 | conditional-expression | 조건에 따라 결과식을 선택합니다: zeroOutside ? " · 원점 축 밖" : "" |
| 330 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(8, 19) |
| 330 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, ActualWidth - 16) |
| 331 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Metrics.ValidPoints.Select(p => _byHead ? p.HeadNo : p.CellNo).Distinct().OrderBy(x => x).ToArray() |
| 331 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Metrics.ValidPoints.Select(p => _byHead ? p.HeadNo : p.CellNo).Distinct().OrderBy(x => x) |
| 331 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Metrics.ValidPoints.Select(p => _byHead ? p.HeadNo : p.CellNo).Distinct() |
| 331 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Metrics.ValidPoints.Select(p => _byHead ? p.HeadNo : p.CellNo) |
| 331 | conditional-expression | 조건에 따라 결과식을 선택합니다: _byHead ? p.HeadNo : p.CellNo |
| 331 | local-declaration | 지역 변수를 선언합니다: var groups = Metrics.ValidPoints.Select(p => _byHead ? p.HeadNo : p.CellNo).Distinct().OrderBy(x => x).ToArray(); |
| 331 | variable-initializer | 변수의 초기값을 지정합니다: groups = Metrics.ValidPoints.Select(p => _byHead ? p.HeadNo : p.CellNo).Distinct().OrderBy(x => x).ToArray() |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Select((number, index) => (number, index)).ToDictionary(pair => pair.number, pair => pair.index) |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Select((number, index) => (number, index)) |
| 332 | local-declaration | 지역 변수를 선언합니다: var groupIndices = groups.Select((number, index) => (number, index)).ToDictionary(pair => pair.number, pair => pair.index); |
| 332 | variable-initializer | 변수의 초기값을 지정합니다: groupIndices = groups.Select((number, index) => (number, index)).ToDictionary(pair => pair.number, pair => pair.index) |
| 333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dc.PushClip(new RectangleGeometry(plot)) |
| 333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RectangleGeometry(plot) |
| 334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<(CManualInspectionUiPoint Point, Point At)>() |
| 334 | local-declaration | 지역 변수를 선언합니다: var selectedHits = new List<(CManualInspectionUiPoint Point, Point At)>(); |
| 334 | variable-initializer | 변수의 초기값을 지정합니다: selectedHits = new List<(CManualInspectionUiPoint Point, Point At)>() |
| 335 | foreach | 컬렉션 요소를 순회합니다: foreach (var point in Metrics.ValidPoints) |
| 337 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalized(point.MeasurementXUm!.Value, _centerX, _halfRange) |
| 337 | local-declaration | 지역 변수를 선언합니다: var nx = Normalized(point.MeasurementXUm!.Value, _centerX, _halfRange); |
| 337 | variable-initializer | 변수의 초기값을 지정합니다: nx = Normalized(point.MeasurementXUm!.Value, _centerX, _halfRange) |
| 338 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalized(point.MeasurementYUm!.Value, _centerY, _halfRange) |
| 338 | local-declaration | 지역 변수를 선언합니다: var ny = Normalized(point.MeasurementYUm!.Value, _centerY, _halfRange); |
| 338 | variable-initializer | 변수의 초기값을 지정합니다: ny = Normalized(point.MeasurementYUm!.Value, _centerY, _halfRange) |
| 339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(nx) |
| 339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(ny) |
| 339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(nx) |
| 339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(ny) |
| 339 | continue | 다음 반복으로 진행합니다: continue; |
| 339 | if | 조건에 따라 분기합니다: if (!double.IsFinite(nx) &#124;&#124; !double.IsFinite(ny) &#124;&#124; Math.Abs(nx) > 1 &#124;&#124; Math.Abs(ny) > 1) |
| 340 | local-declaration | 지역 변수를 선언합니다: var x = cx + nx * size / 2; |
| 340 | local-declaration | 지역 변수를 선언합니다: var y = cy - ny * size / 2; |
| 340 | variable-initializer | 변수의 초기값을 지정합니다: x = cx + nx * size / 2 |
| 340 | variable-initializer | 변수의 초기값을 지정합니다: y = cy - ny * size / 2 |
| 341 | conditional-expression | 조건에 따라 결과식을 선택합니다: _byHead ? point.HeadNo : point.CellNo |
| 341 | local-declaration | 지역 변수를 선언합니다: var group = _byHead ? point.HeadNo : point.CellNo; |
| 341 | variable-initializer | 변수의 초기값을 지정합니다: group = _byHead ? point.HeadNo : point.CellNo |
| 342 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, group - 1) |
| 342 | conditional-expression | 조건에 따라 결과식을 선택합니다: _byHead ? Math.Max(0, group - 1) : groupIndices[group] |
| 342 | local-declaration | 지역 변수를 선언합니다: var index = _byHead ? Math.Max(0, group - 1) : groupIndices[group]; |
| 342 | variable-initializer | 변수의 초기값을 지정합니다: index = _byHead ? Math.Max(0, group - 1) : groupIndices[group] |
| 343 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Color("#D16776") |
| 343 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.WorkingJudge == "NG" ? CManualInspectionDrawing.Color("#D16776") : point.WorkingJudge == "ERROR" ? CManualInspectionDrawing.Color("#D39A45") : CManualInspectionDrawing.Color(CManualInspectionDrawing.HeadColors[index % CManua |
| 343 | local-declaration | 지역 변수를 선언합니다: var brush = point.WorkingJudge == "NG" ? CManualInspectionDrawing.Color("#D16776") : point.WorkingJudge == "ERROR" ? CManualInspectionDrawing.Color("#D39A45") : CManualInspectionDrawing.Color(CManualInspectionDrawing.HeadColors[in |
| 343 | variable-initializer | 변수의 초기값을 지정합니다: brush = point.WorkingJudge == "NG" ? CManualInspectionDrawing.Color("#D16776") : point.WorkingJudge == "ERROR" ? CManualInspectionDrawing.Color("#D39A45") : CManualInspectionDrawing.Color(CManualInspectionDrawing.HeadColors[index  |
| 344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Color("#D39A45") |
| 344 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.WorkingJudge == "ERROR" ? CManualInspectionDrawing.Color("#D39A45") : CManualInspectionDrawing.Color(CManualInspectionDrawing.HeadColors[index % CManualInspectionDrawing.HeadColors.Length]) |
| 345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Color(CManualInspectionDrawing.HeadColors[index % CManualInspectionDrawing.HeadColors.Length]) |
| 346 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Contains(point.Key) |
| 346 | local-declaration | 지역 변수를 선언합니다: var selected = _selected.Contains(point.Key); |
| 346 | variable-initializer | 변수의 초기값을 지정합니다: selected = _selected.Contains(point.Key) |
| 347 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(x, y) |
| 347 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.WorkingJudge == "NG" ? 3.4 : 2.8 |
| 347 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Marker(dc, new Point(x, y), point.WorkingJudge == "NG" ? 3.4 : 2.8, brush, "circle", false) |
| 349 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedHits.Add((point, new Point(x, y))) |
| 349 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(x, y) |
| 349 | if | 조건에 따라 분기합니다: if (selected &#124;&#124; point.Key == _hoverKey) |
| 350 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hits.Add((point.Key, new Point(x, y))) |
| 350 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(x, y) |
| 351 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Floor(x / 24) |
| 351 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Floor(y / 24) |
| 351 | local-declaration | 지역 변수를 선언합니다: var bucketKey = ((int)Math.Floor(x / 24), (int)Math.Floor(y / 24)); |
| 351 | variable-initializer | 변수의 초기값을 지정합니다: bucketKey = ((int)Math.Floor(x / 24), (int)Math.Floor(y / 24)) |
| 352 | assignment | 값을 대상에 대입합니다: _hitBuckets[bucketKey] = bucket = [] |
| 352 | assignment | 값을 대상에 대입합니다: bucket = [] |
| 352 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hitBuckets.TryGetValue(bucketKey, out var bucket) |
| 352 | if | 조건에 따라 분기합니다: if (!_hitBuckets.TryGetValue(bucketKey, out var bucket)) |
| 353 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bucket.Add(_hits.Count - 1) |
| 355 | foreach | 컬렉션 요소를 순회합니다: foreach (var hit in selectedHits) |
| 357 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Contains(hit.Point.Key) |
| 357 | local-declaration | 지역 변수를 선언합니다: var selected = _selected.Contains(hit.Point.Key); |
| 357 | variable-initializer | 변수의 초기값을 지정합니다: selected = _selected.Contains(hit.Point.Key) |
| 358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dc.DrawEllipse(null, new Pen(Background ?? Brushes.White, selected ? 4 : 3), hit.At, selected ? 6 : 5.5, selected ? 6 : 5.5) |
| 358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(Background ?? Brushes.White, selected ? 4 : 3) |
| 358 | conditional-expression | 조건에 따라 결과식을 선택합니다: selected ? 4 : 3 |
| 358 | conditional-expression | 조건에 따라 결과식을 선택합니다: selected ? 6 : 5.5 |
| 358 | conditional-expression | 조건에 따라 결과식을 선택합니다: selected ? 6 : 5.5 |
| 359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue), selected ? 2 : 1) |
| 359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue) |
| 359 | conditional-expression | 조건에 따라 결과식을 선택합니다: selected ? 2 : 1 |
| 359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dc.DrawEllipse(null, new Pen(CManualInspectionDrawing.Resource(this, "AccentBrush", Brushes.SteelBlue), selected ? 2 : 1), hit.At, selected ? 6 : 5.5, selected ? 6 : 5.5) |
| 360 | conditional-expression | 조건에 따라 결과식을 선택합니다: selected ? 6 : 5.5 |
| 360 | conditional-expression | 조건에 따라 결과식을 선택합니다: selected ? 6 : 5.5 |
| 362 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionUiPoint.Finite(Metrics.MeanX) |
| 362 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionUiPoint.Finite(Metrics.MeanY) |
| 362 | if | 조건에 따라 분기합니다: if (Metrics.Count > 0 && CManualInspectionUiPoint.Finite(Metrics.MeanX) && CManualInspectionUiPoint.Finite(Metrics.MeanY)) |
| 364 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalized(Metrics.MeanX!.Value, _centerX, _halfRange) |
| 364 | local-declaration | 지역 변수를 선언합니다: var x = cx + Normalized(Metrics.MeanX!.Value, _centerX, _halfRange) * size / 2; |
| 364 | variable-initializer | 변수의 초기값을 지정합니다: x = cx + Normalized(Metrics.MeanX!.Value, _centerX, _halfRange) * size / 2 |
| 365 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalized(Metrics.MeanY!.Value, _centerY, _halfRange) |
| 365 | local-declaration | 지역 변수를 선언합니다: var y = cy - Normalized(Metrics.MeanY!.Value, _centerY, _halfRange) * size / 2; |
| 365 | variable-initializer | 변수의 초기값을 지정합니다: y = cy - Normalized(Metrics.MeanY!.Value, _centerY, _halfRange) * size / 2 |
| 366 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(Foreground ?? Brushes.Black, 2) |
| 366 | local-declaration | 지역 변수를 선언합니다: var meanPen = new Pen(Foreground ?? Brushes.Black, 2); |
| 366 | variable-initializer | 변수의 초기값을 지정합니다: meanPen = new Pen(Foreground ?? Brushes.Black, 2) |
| 367 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(x) |
| 367 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(y) |
| 367 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plot.Contains(new Point(x, y)) |
| 367 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(x, y) |
| 367 | if | 조건에 따라 분기합니다: if (double.IsFinite(x) && double.IsFinite(y) && plot.Contains(new Point(x, y))) |
| 369 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dc.DrawLine(meanPen, new Point(x - 6, y), new Point(x + 6, y)) |
| 369 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(x - 6, y) |
| 369 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(x + 6, y) |
| 370 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dc.DrawLine(meanPen, new Point(x, y - 6), new Point(x, y + 6)) |
| 370 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(x, y - 6) |
| 370 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(x, y + 6) |
| 373 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dc.Pop() |
| 374 | conditional-expression | 조건에 따라 결과식을 선택합니다: ActualWidth < 350 ? $"{(IsOffsetData ? "보정값" : "NG 빨강")} · + 평균 · {_hits.Count:N0}/{Metrics.Count:N0}점" : IsOffsetData ? $"통합 보정값 · + 평균 · {_hits.Count:N0}/{Metrics.Count:N0}점" : $"NG 빨강 · 출처는 점 위에서 확인 · + 평균 · {_hits.Count:N0}/{M |
| 374 | local-declaration | 지역 변수를 선언합니다: var legend = ActualWidth < 350 ? $"{(IsOffsetData ? "보정값" : "NG 빨강")} · + 평균 · {_hits.Count:N0}/{Metrics.Count:N0}점" : IsOffsetData ? $"통합 보정값 · + 평균 · {_hits.Count:N0}/{Metrics.Count:N0}점" : $"NG 빨강 · 출처는 점 위에서 확인 · + 평균 · {_hits |
| 374 | variable-initializer | 변수의 초기값을 지정합니다: legend = ActualWidth < 350 ? $"{(IsOffsetData ? "보정값" : "NG 빨강")} · + 평균 · {_hits.Count:N0}/{Metrics.Count:N0}점" : IsOffsetData ? $"통합 보정값 · + 평균 · {_hits.Count:N0}/{Metrics.Count:N0}점" : $"NG 빨강 · 출처는 점 위에서 확인 · + 평균 · {_hits.Cou |
| 375 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsOffsetData ? "보정값" : "NG 빨강" |
| 376 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsOffsetData ? $"통합 보정값 · + 평균 · {_hits.Count:N0}/{Metrics.Count:N0}점" : $"NG 빨강 · 출처는 점 위에서 확인 · + 평균 · {_hits.Count:N0}/{Metrics.Count:N0}점" |
| 378 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(dc, this, legend, new Point(8, ActualHeight - 16), 9, Foreground, false, Math.Max(1, ActualWidth - 16)) |
| 378 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(8, ActualHeight - 16) |
| 378 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, ActualWidth - 16) |
| 379 | if | 조건에 따라 분기합니다: if (ActualWidth > 470) |
| 381 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsOffsetData ? 100d : 65d |
| 381 | local-declaration | 지역 변수를 선언합니다: var x = IsOffsetData ? 100d : 65d; |
| 381 | local-declaration | 지역 변수를 선언합니다: var y = 4d; |
| 381 | variable-initializer | 변수의 초기값을 지정합니다: x = IsOffsetData ? 100d : 65d |
| 381 | variable-initializer | 변수의 초기값을 지정합니다: y = 4d |
| 382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: groups.Take(8) |
| 382 | foreach | 컬렉션 요소를 순회합니다: foreach (var group in groups.Take(8)) |
| 384 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, group - 1) |
| 384 | conditional-expression | 조건에 따라 결과식을 선택합니다: _byHead ? Math.Max(0, group - 1) : groupIndices[group] |
| 384 | local-declaration | 지역 변수를 선언합니다: var index = _byHead ? Math.Max(0, group - 1) : groupIndices[group]; |
| 384 | variable-initializer | 변수의 초기값을 지정합니다: index = _byHead ? Math.Max(0, group - 1) : groupIndices[group] |
| 385 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Color(CManualInspectionDrawing.HeadColors[index % CManualInspectionDrawing.HeadColors.Length]) |
| 385 | local-declaration | 지역 변수를 선언합니다: var color = CManualInspectionDrawing.Color(CManualInspectionDrawing.HeadColors[index % CManualInspectionDrawing.HeadColors.Length]); |
| 385 | variable-initializer | 변수의 초기값을 지정합니다: color = CManualInspectionDrawing.Color(CManualInspectionDrawing.HeadColors[index % CManualInspectionDrawing.HeadColors.Length]) |
| 386 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Marker(dc, new Point(x + 3, y + 5), 2.5, color, "circle", false) |
| 386 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(x + 3, y + 5) |
| 387 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(dc, this, (_byHead ? "H" : "C") + group, new Point(x + 9, y - 1), 9, Foreground) |
| 387 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(x + 9, y - 1) |
| 387 | conditional-expression | 조건에 따라 결과식을 선택합니다: _byHead ? "H" : "C" |
| 388 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: x += 42 |
| 391 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(dc, this, _emptyText, new Point(Math.Max(8, ActualWidth / 2 - 125), ActualHeight / 2 - 10), 12, Foreground, false, Math.Max(1, ActualWidth - 16)) |
| 391 | if | 조건에 따라 분기합니다: if (Metrics.Count == 0) |
| 392 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(Math.Max(8, ActualWidth / 2 - 125), ActualHeight / 2 - 10) |
| 392 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(8, ActualWidth / 2 - 125) |
| 392 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, ActualWidth - 16) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnRender"]
 N0["L295 if"]
 M -->|포함| N0
 N1["L306 if"]
 M -->|포함| N1
 N2["L307 if"]
 M -->|포함| N2
 N3["L315 if"]
 M -->|포함| N3
 N4["L318 if"]
 N3 -->|포함| N4
 N5["L319 if"]
 N3 -->|포함| N5
 N6["L320 if"]
 N3 -->|포함| N6
 N7["L321 if"]
 N3 -->|포함| N7
 N8["L335 foreach"]
 M -->|포함| N8
 N9["L339 if"]
 N8 -->|포함| N9
 N10["L349 if"]
 N8 -->|포함| N10
 N11["L352 if"]
 N8 -->|포함| N11
 N12["L355 foreach"]
 M -->|포함| N12
 N13["L362 if"]
 M -->|포함| N13
 N14["L367 if"]
 N13 -->|포함| N14
 N15["L379 if"]
 M -->|포함| N15
 N16["L382 foreach"]
 N15 -->|포함| N16
 N17["L391 if"]
 M -->|포함| N17
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DrawGrid` · L395–411

[Drilling.UI/Views/CManualInspectionScatterControl.cs:395–411](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L395-L411)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionScatterControl.DrawGrid(DrawingContext, Rect, Brush, double) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| context | DrawingContext | None | False /  |
| plot | Rect | None | False /  |
| line | Brush | None | False /  |
| unit | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 397 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 398 | new Pen | unresolved | None |
| 399 | GridValues | resolved | System.Collections.Generic.IEnumerable<double> Drilling.UI.Views.CManualInspectionScatterControl.GridValues(double, double, double) · Drilling.UI/Views/CManualInspectionScatterControl.cs:413 |
| 402 | context.DrawLine | unresolved | None |
| 402 | new Point | unresolved | None |
| 402 | new Point | unresolved | None |
| 403 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 403 | DisplayAxisNumber | resolved | string Drilling.UI.Views.CManualInspectionScatterControl.DisplayAxisNumber(double) · Drilling.UI/Views/CManualInspectionScatterControl.cs:266 |
| 403 | new Point | unresolved | None |
| 405 | GridValues | resolved | System.Collections.Generic.IEnumerable<double> Drilling.UI.Views.CManualInspectionScatterControl.GridValues(double, double, double) · Drilling.UI/Views/CManualInspectionScatterControl.cs:413 |
| 408 | context.DrawLine | unresolved | None |
| 408 | new Point | unresolved | None |
| 408 | new Point | unresolved | None |
| 409 | CManualInspectionDrawing.Text | candidate | OverloadResolutionFailure |
| 409 | DisplayAxisNumber | resolved | string Drilling.UI.Views.CManualInspectionScatterControl.DisplayAxisNumber(double) · Drilling.UI/Views/CManualInspectionScatterControl.cs:266 |
| 409 | new Point | unresolved | None |
| 409 | Math.Max | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 397 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(unit) |
| 397 | if | 조건에 따라 분기합니다: if (!double.IsFinite(unit) &#124;&#124; unit <= 0) |
| 397 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 398 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(line, .5) |
| 398 | local-declaration | 지역 변수를 선언합니다: var pen = new Pen(line, .5); |
| 398 | variable-initializer | 변수의 초기값을 지정합니다: pen = new Pen(line, .5) |
| 399 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GridValues(MinXUm, MaxXUm, unit) |
| 399 | foreach | 컬렉션 요소를 순회합니다: foreach (var value in GridValues(MinXUm, MaxXUm, unit)) |
| 401 | local-declaration | 지역 변수를 선언합니다: var x = plot.Left + (value - MinXUm) / (MaxXUm - MinXUm) * plot.Width; |
| 401 | variable-initializer | 변수의 초기값을 지정합니다: x = plot.Left + (value - MinXUm) / (MaxXUm - MinXUm) * plot.Width |
| 402 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawLine(pen, new Point(x, plot.Top), new Point(x, plot.Bottom)) |
| 402 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(x, plot.Top) |
| 402 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(x, plot.Bottom) |
| 403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, DisplayAxisNumber(value), new Point(x - 13, plot.Bottom + 6), 9, Foreground, false, 47) |
| 403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayAxisNumber(value) |
| 403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(x - 13, plot.Bottom + 6) |
| 405 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GridValues(MinYUm, MaxYUm, unit) |
| 405 | foreach | 컬렉션 요소를 순회합니다: foreach (var value in GridValues(MinYUm, MaxYUm, unit)) |
| 407 | local-declaration | 지역 변수를 선언합니다: var y = plot.Bottom - (value - MinYUm) / (MaxYUm - MinYUm) * plot.Height; |
| 407 | variable-initializer | 변수의 초기값을 지정합니다: y = plot.Bottom - (value - MinYUm) / (MaxYUm - MinYUm) * plot.Height |
| 408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawLine(pen, new Point(plot.Left, y), new Point(plot.Right, y)) |
| 408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(plot.Left, y) |
| 408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(plot.Right, y) |
| 409 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Text(context, this, DisplayAxisNumber(value), new Point(Math.Max(1, plot.Left - 49), y - 6), 9, Foreground, false, 47) |
| 409 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayAxisNumber(value) |
| 409 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(Math.Max(1, plot.Left - 49), y - 6) |
| 409 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, plot.Left - 49) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DrawGrid"]
 N0["L397 if"]
 M -->|포함| N0
 N1["L399 foreach"]
 M -->|포함| N1
 N2["L405 foreach"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GridValues` · L413–423

[Drilling.UI/Views/CManualInspectionScatterControl.cs:413–423](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L413-L423)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IEnumerable<double> Drilling.UI.Views.CManualInspectionScatterControl.GridValues(double, double, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.IEnumerable<double> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| minimum | double | None | False /  |
| maximum | double | None | False /  |
| unit | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:399–399](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L399-L399) | GridValues | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:405–405](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L405-L405) | GridValues | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 415 | Math.Ceiling | resolved | double System.Math.Ceiling(double) |
| 416 | Math.Floor | resolved | double System.Math.Floor(double) |
| 421 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 421 | Math.Abs | resolved | double System.Math.Abs(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 415 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling(minimum / unit - 1e-10) |
| 415 | local-declaration | 지역 변수를 선언합니다: var first = (long)Math.Ceiling(minimum / unit - 1e-10); |
| 415 | variable-initializer | 변수의 초기값을 지정합니다: first = (long)Math.Ceiling(minimum / unit - 1e-10) |
| 416 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Floor(maximum / unit + 1e-10) |
| 416 | local-declaration | 지역 변수를 선언합니다: var last = (long)Math.Floor(maximum / unit + 1e-10); |
| 416 | variable-initializer | 변수의 초기값을 지정합니다: last = (long)Math.Floor(maximum / unit + 1e-10) |
| 417 | if | 조건에 따라 분기합니다: if (last < first &#124;&#124; last - first > 80) |
| 417 | yield | 열거값/종료를 전달합니다: yield break; |
| 418 | variable-initializer | 변수의 초기값을 지정합니다: index = first |
| 418 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = first; index <= last; index++) |
| 420 | local-declaration | 지역 변수를 선언합니다: var value = index * unit; |
| 420 | variable-initializer | 변수의 초기값을 지정합니다: value = index * unit |
| 421 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(value) |
| 421 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(value) |
| 421 | conditional-expression | 조건에 따라 결과식을 선택합니다: Math.Abs(value) < unit * 1e-10 ? 0 : value |
| 421 | if | 조건에 따라 분기합니다: if (double.IsFinite(value)) |
| 421 | yield | 열거값/종료를 전달합니다: yield return Math.Abs(value) < unit * 1e-10 ? 0 : value; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GridValues"]
 N0["L417 if"]
 M -->|포함| N0
 N1["L418 for"]
 M -->|포함| N1
 N2["L421 if"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnMouseLeftButtonDown` · L425–431

[Drilling.UI/Views/CManualInspectionScatterControl.cs:425–431](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L425-L431)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionScatterControl.OnMouseLeftButtonDown(MouseButtonEventArgs) |
| 접근/수식자 | Protected / protected, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| e | MouseButtonEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 427 | base.OnMouseLeftButtonDown | unresolved | None |
| 427 | Focus | unresolved | None |
| 428 | TryResetOnDoubleClick | candidate | OverloadResolutionFailure |
| 429 | SelectHit | candidate | OverloadResolutionFailure |
| 429 | e.GetPosition | unresolved | None |
| 429 | Keyboard.Modifiers.HasFlag | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 427 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnMouseLeftButtonDown(e) |
| 427 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Focus() |
| 428 | assignment | 값을 대상에 대입합니다: e.Handled = true |
| 428 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryResetOnDoubleClick(e.ClickCount) |
| 428 | if | 조건에 따라 분기합니다: if (TryResetOnDoubleClick(e.ClickCount)) |
| 428 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 429 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectHit(e.GetPosition(this), Keyboard.Modifiers.HasFlag(ModifierKeys.Control)) |
| 429 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.GetPosition(this) |
| 429 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Keyboard.Modifiers.HasFlag(ModifierKeys.Control) |
| 429 | if | 조건에 따라 분기합니다: if (!SelectHit(e.GetPosition(this), Keyboard.Modifiers.HasFlag(ModifierKeys.Control))) |
| 429 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 430 | assignment | 값을 대상에 대입합니다: e.Handled = true |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnMouseLeftButtonDown"]
 N0["L428 if"]
 M -->|포함| N0
 N1["L429 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `HitGroup` · L436–452

[Drilling.UI/Views/CManualInspectionScatterControl.cs:436–452](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L436-L452)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.List<(string Key, Point Point)> Drilling.UI.Views.CManualInspectionScatterControl.HitGroup(Point) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.List<(string Key, Point Point)> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| at | Point | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:457–457](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L457-L457) | HitGroup | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 438 | _plotBounds.Contains | unresolved | None |
| 439 | new List<int> | resolved | System.Collections.Generic.List<int>.List() |
| 439 | Math.Floor | candidate | OverloadResolutionFailure |
| 439 | Math.Floor | candidate | OverloadResolutionFailure |
| 441 | _hitBuckets.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<(int X, int Y), System.Collections.Generic.List<int>>.TryGetValue((int X, int Y), out System.Collections.Generic.List<int>) |
| 441 | candidates.AddRange | resolved | void System.Collections.Generic.List<int>.AddRange(System.Collections.Generic.IEnumerable<int>) |
| 450 | candidates.Where(index => (_hits[index].Point - center).LengthSquared <= 1.5625) .Select(index => _hits[index]).OrderBy(hit => hit.Key, StringComparer.Ordinal).ToList | resolved | System.Collections.Generic.List<(string Key, Point Point)> System.Collections.Generic.IEnumerable<(string Key, Point Point)>.ToList<(string Key, Point Point)>() |
| 450 | candidates.Where(index => (_hits[index].Point - center).LengthSquared <= 1.5625) .Select(index => _hits[index]).OrderBy | resolved | System.Linq.IOrderedEnumerable<(string Key, Point Point)> System.Collections.Generic.IEnumerable<(string Key, Point Point)>.OrderBy<(string Key, Point Point), string>(System.Func<(string Key, Point Point), string>, System.Collections.Generic.IComparer<string>?) |
| 450 | candidates.Where(index => (_hits[index].Point - center).LengthSquared <= 1.5625) .Select | resolved | System.Collections.Generic.IEnumerable<(string Key, Point Point)> System.Collections.Generic.IEnumerable<int>.Select<int, (string Key, Point Point)>(System.Func<int, (string Key, Point Point)>) |
| 450 | candidates.Where | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Where<int>(System.Func<int, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 438 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _plotBounds.Contains(at) |
| 438 | if | 조건에 따라 분기합니다: if (_plotBounds.IsEmpty &#124;&#124; !_plotBounds.Contains(at)) |
| 438 | return | 호출자에게 값 또는 제어를 반환합니다: return []; |
| 439 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<int>() |
| 439 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Floor(at.X / 24) |
| 439 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Floor(at.Y / 24) |
| 439 | local-declaration | 지역 변수를 선언합니다: var candidates = new List<int>(); |
| 439 | local-declaration | 지역 변수를 선언합니다: var bx = (int)Math.Floor(at.X / 24); |
| 439 | local-declaration | 지역 변수를 선언합니다: var by = (int)Math.Floor(at.Y / 24); |
| 439 | variable-initializer | 변수의 초기값을 지정합니다: candidates = new List<int>() |
| 439 | variable-initializer | 변수의 초기값을 지정합니다: bx = (int)Math.Floor(at.X / 24) |
| 439 | variable-initializer | 변수의 초기값을 지정합니다: by = (int)Math.Floor(at.Y / 24) |
| 440 | variable-initializer | 변수의 초기값을 지정합니다: y = by - 1 |
| 440 | variable-initializer | 변수의 초기값을 지정합니다: x = bx - 1 |
| 440 | for | 초기화·조건·증감이 있는 반복입니다: for (var y = by - 1; y <= by + 1; y++) |
| 440 | for | 초기화·조건·증감이 있는 반복입니다: for (var x = bx - 1; x <= bx + 1; x++) |
| 441 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _hitBuckets.TryGetValue((x, y), out var bucket) |
| 441 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.AddRange(bucket) |
| 441 | if | 조건에 따라 분기합니다: if (_hitBuckets.TryGetValue((x, y), out var bucket)) |
| 442 | local-declaration | 지역 변수를 선언합니다: var best = -1; |
| 442 | local-declaration | 지역 변수를 선언합니다: var distance = 121d; |
| 442 | variable-initializer | 변수의 초기값을 지정합니다: best = -1 |
| 442 | variable-initializer | 변수의 초기값을 지정합니다: distance = 121d |
| 443 | foreach | 컬렉션 요소를 순회합니다: foreach (var index in candidates) |
| 445 | local-declaration | 지역 변수를 선언합니다: var squared = (_hits[index].Point - at).LengthSquared; |
| 445 | variable-initializer | 변수의 초기값을 지정합니다: squared = (_hits[index].Point - at).LengthSquared |
| 446 | assignment | 값을 대상에 대입합니다: best = index |
| 446 | assignment | 값을 대상에 대입합니다: distance = squared |
| 446 | if | 조건에 따라 분기합니다: if (squared < distance) |
| 448 | if | 조건에 따라 분기합니다: if (best < 0) |
| 448 | return | 호출자에게 값 또는 제어를 반환합니다: return []; |
| 449 | local-declaration | 지역 변수를 선언합니다: var center = _hits[best].Point; |
| 449 | variable-initializer | 변수의 초기값을 지정합니다: center = _hits[best].Point |
| 450 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(index => (_hits[index].Point - center).LengthSquared <= 1.5625) |
| 450 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(index => (_hits[index].Point - center).LengthSquared <= 1.5625) .Select(index => _hits[index]).OrderBy(hit => hit.Key, StringComparer.Ordinal).ToList() |
| 450 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(index => (_hits[index].Point - center).LengthSquared <= 1.5625) .Select(index => _hits[index]).OrderBy(hit => hit.Key, StringComparer.Ordinal) |
| 450 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Where(index => (_hits[index].Point - center).LengthSquared <= 1.5625) .Select(index => _hits[index]) |
| 450 | return | 호출자에게 값 또는 제어를 반환합니다: return candidates.Where(index => (_hits[index].Point - center).LengthSquared <= 1.5625) .Select(index => _hits[index]).OrderBy(hit => hit.Key, StringComparer.Ordinal).ToList(); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["HitGroup"]
 N0["L438 if"]
 M -->|포함| N0
 N1["L440 for"]
 M -->|포함| N1
 N2["L440 for"]
 M -->|포함| N2
 N3["L441 if"]
 N1 -->|포함| N3
 N4["L443 foreach"]
 M -->|포함| N4
 N5["L446 if"]
 N4 -->|포함| N5
 N6["L448 if"]
 M -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SelectHit` · L454–470

[Drilling.UI/Views/CManualInspectionScatterControl.cs:454–470](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L454-L470)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionScatterControl.SelectHit(Point, bool) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| at | Point | None | False /  |
| ctrl | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 457 | HitGroup | resolved | System.Collections.Generic.List<(string Key, Point Point)> Drilling.UI.Views.CManualInspectionScatterControl.HitGroup(Point) · Drilling.UI/Views/CManualInspectionScatterControl.cs:436 |
| 464 | group.All | resolved | bool System.Collections.Generic.IEnumerable<(string Key, Point Point)>.All<(string Key, Point Point)>(System.Func<(string Key, Point Point), bool>) |
| 464 | _selected.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 465 | new | resolved | Drilling.UI.Views.CManualInspectionScatterControl.ClickSelection.ClickSelection(string[], string?, string) · Drilling.UI/Views/CManualInspectionScatterControl.cs:106 |
| 465 | _selected.ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 467 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 467 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 467 | group.Select(hit => hit.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 467 | group.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<(string Key, Point Point)>.Select<(string Key, Point Point), string>(System.Func<(string Key, Point Point), string>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 456 | assignment | 값을 대상에 대입합니다: _selectionBeforeClick = null |
| 457 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HitGroup(at) |
| 457 | if | 조건에 따라 분기합니다: if (group.Count == 0) |
| 457 | local-declaration | 지역 변수를 선언합니다: var group = HitGroup(at); |
| 457 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 457 | variable-initializer | 변수의 초기값을 지정합니다: group = HitGroup(at) |
| 458 | local-declaration | 지역 변수를 선언합니다: var cluster = group[0].Key + "&#124;" + group.Count; |
| 458 | variable-initializer | 변수의 초기값을 지정합니다: cluster = group[0].Key + "&#124;" + group.Count |
| 459 | assignment | 값을 대상에 대입합니다: _cycleIndex = cluster == _cycleCluster ? (_cycleIndex + 1) % group.Count : 0 |
| 459 | conditional-expression | 조건에 따라 결과식을 선택합니다: cluster == _cycleCluster ? (_cycleIndex + 1) % group.Count : 0 |
| 460 | assignment | 값을 대상에 대입합니다: _cycleCluster = cluster |
| 461 | local-declaration | 지역 변수를 선언합니다: var focus = group[_cycleIndex].Key; |
| 461 | variable-initializer | 변수의 초기값을 지정합니다: focus = group[_cycleIndex].Key |
| 464 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.All(hit => _selected.Contains(hit.Key)) |
| 464 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Contains(hit.Key) |
| 464 | local-declaration | 지역 변수를 선언합니다: var toggle = ctrl && (group.Count == 1 &#124;&#124; group.All(hit => _selected.Contains(hit.Key))); |
| 464 | variable-initializer | 변수의 초기값을 지정합니다: toggle = ctrl && (group.Count == 1 &#124;&#124; group.All(hit => _selected.Contains(hit.Key))) |
| 465 | assignment | 값을 대상에 대입합니다: _selectionBeforeClick = new(_selected.ToArray(), _focusKey, _contextIdentity) |
| 465 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(_selected.ToArray(), _focusKey, _contextIdentity) |
| 465 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.ToArray() |
| 466 | assignment | 값을 대상에 대입합니다: _selectionDispatching = true |
| 467 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new(ctrl ? group.Select(hit => hit.Key).ToArray() : [focus], focus, ctrl, toggle)) |
| 467 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(ctrl ? group.Select(hit => hit.Key).ToArray() : [focus], focus, ctrl, toggle) |
| 467 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(hit => hit.Key).ToArray() |
| 467 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(hit => hit.Key) |
| 467 | conditional-expression | 조건에 따라 결과식을 선택합니다: ctrl ? group.Select(hit => hit.Key).ToArray() : [focus] |
| 467 | try | 예외 처리 범위입니다: try |
| 468 | assignment | 값을 대상에 대입합니다: _selectionDispatching = false |
| 468 | finally | 종료 정리 구간입니다: finally |
| 469 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SelectHit"]
 N0["L457 if"]
 M -->|포함| N0
 N1["L467 try"]
 M -->|포함| N1
 N2["L468 finally"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryResetOnDoubleClick` · L472–484

[Drilling.UI/Views/CManualInspectionScatterControl.cs:472–484](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L472-L484)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionScatterControl.TryResetOnDoubleClick(int) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| clickCount | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 477 | _selected.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 480 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Invoke(object?, Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 480 | new | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 483 | ResetView | resolved | void Drilling.UI.Views.CManualInspectionScatterControl.ResetView() · Drilling.UI/Views/CManualInspectionScatterControl.cs:203 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 474 | if | 조건에 따라 분기합니다: if (clickCount < 2) |
| 474 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 475 | conditional-expression | 조건에 따라 결과식을 선택합니다: _selectionBeforeClick?.ContextIdentity == _contextIdentity ? _selectionBeforeClick : null |
| 475 | local-declaration | 지역 변수를 선언합니다: var before = _selectionBeforeClick?.ContextIdentity == _contextIdentity ? _selectionBeforeClick : null; |
| 475 | variable-initializer | 변수의 초기값을 지정합니다: before = _selectionBeforeClick?.ContextIdentity == _contextIdentity ? _selectionBeforeClick : null |
| 476 | assignment | 값을 대상에 대입합니다: _selectionBeforeClick = null |
| 477 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.SetEquals(before.Keys) |
| 477 | if | 조건에 따라 분기합니다: if (before is not null && (!_selected.SetEquals(before.Keys) &#124;&#124; _focusKey != before.FocusKey)) |
| 479 | assignment | 값을 대상에 대입합니다: _selectionDispatching = true |
| 480 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new(before.Keys, before.FocusKey, clearFocus: before.FocusKey is null)) |
| 480 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(before.Keys, before.FocusKey, clearFocus: before.FocusKey is null) |
| 480 | try | 예외 처리 범위입니다: try |
| 481 | assignment | 값을 대상에 대입합니다: _selectionDispatching = false |
| 481 | finally | 종료 정리 구간입니다: finally |
| 483 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResetView() |
| 483 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryResetOnDoubleClick"]
 N0["L474 if"]
 M -->|포함| N0
 N1["L477 if"]
 M -->|포함| N1
 N2["L480 try"]
 N1 -->|포함| N2
 N3["L481 finally"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnMouseMove` · L486–503

[Drilling.UI/Views/CManualInspectionScatterControl.cs:486–503](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L486-L503)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionScatterControl.OnMouseMove(MouseEventArgs) |
| 접근/수식자 | Protected / protected, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| e | MouseEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 488 | base.OnMouseMove | unresolved | None |
| 488 | HitGroup | candidate | OverloadResolutionFailure |
| 488 | e.GetPosition | unresolved | None |
| 491 | group.FirstOrDefault | resolved | (string Key, Point Point) System.Collections.Generic.IEnumerable<(string Key, Point Point)>.FirstOrDefault<(string Key, Point Point)>() |
| 492 | _tip.SetResourceReference | unresolved | None |
| 493 | _tip.SetResourceReference | unresolved | None |
| 494 | InvalidateVisual | unresolved | None |
| 496 | PointDisplayIdentity | resolved | string Drilling.UI.Views.CManualInspectionScatterControl.PointDisplayIdentity(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionScatterControl.cs:510 |
| 497 | DisplayPair | resolved | string Drilling.UI.Views.CManualInspectionScatterControl.DisplayPair(double?, double?) · Drilling.UI/Views/CManualInspectionScatterControl.cs:270 |
| 498 | DisplayPair | resolved | string Drilling.UI.Views.CManualInspectionScatterControl.DisplayPair(double?, double?) · Drilling.UI/Views/CManualInspectionScatterControl.cs:270 |
| 498 | CManualInspectionDrawing.MeasurementOrigin | resolved | string Drilling.UI.Views.CManualInspectionDrawing.MeasurementOrigin(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionMapControl.cs:1856 |
| 500 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 500 | group.Take(4).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<(string Key, Point Point)>.Select<(string Key, Point Point), string>(System.Func<(string Key, Point Point), string>) |
| 500 | group.Take | resolved | System.Collections.Generic.IEnumerable<(string Key, Point Point)> System.Collections.Generic.IEnumerable<(string Key, Point Point)>.Take<(string Key, Point Point)>(int) |
| 500 | _pointByKey.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiPoint>.TryGetValue(string, out Drilling.UI.Views.CManualInspectionUiPoint) |
| 500 | PointDisplayIdentity | resolved | string Drilling.UI.Views.CManualInspectionScatterControl.PointDisplayIdentity(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionScatterControl.cs:510 |
| 502 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 488 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnMouseMove(e) |
| 488 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HitGroup(e.GetPosition(this)) |
| 488 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.GetPosition(this) |
| 488 | local-declaration | 지역 변수를 선언합니다: var group = HitGroup(e.GetPosition(this)); |
| 488 | variable-initializer | 변수의 초기값을 지정합니다: group = HitGroup(e.GetPosition(this)) |
| 489 | conditional-expression | 조건에 따라 결과식을 선택합니다: group.Count == 0 ? "" : group[0].Key + "&#124;" + group.Count |
| 489 | local-declaration | 지역 변수를 선언합니다: var signature = group.Count == 0 ? "" : group[0].Key + "&#124;" + group.Count; |
| 489 | variable-initializer | 변수의 초기값을 지정합니다: signature = group.Count == 0 ? "" : group[0].Key + "&#124;" + group.Count |
| 490 | if | 조건에 따라 분기합니다: if (signature == _hoverSignature) |
| 490 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 491 | assignment | 값을 대상에 대입합니다: _hoverSignature = signature |
| 491 | assignment | 값을 대상에 대입합니다: _hoverKey = group.FirstOrDefault().Key |
| 491 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.FirstOrDefault() |
| 492 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _tip.SetResourceReference(BackgroundProperty, "PreviewHoverTipBackgroundBrush") |
| 493 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _tip.SetResourceReference(ForegroundProperty, "PreviewHoverTipTextBrush") |
| 494 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = false |
| 494 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |
| 494 | if | 조건에 따라 분기합니다: if (group.Count == 0) |
| 494 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 495 | local-declaration | 지역 변수를 선언합니다: var point = _pointByKey[_hoverKey!]; |
| 495 | variable-initializer | 변수의 초기값을 지정합니다: point = _pointByKey[_hoverKey!] |
| 496 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PointDisplayIdentity(point) |
| 496 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsOffsetData ? $"통합 보정값 {DisplayPair(point.BaseXUm, point.BaseYUm)} {DisplayUnit}\n{(_dataKind == "OFFSETS_DRAFT" ? "미저장 작업 누적 보정량 · 실제 적용값은 아직 유지" : "모델에 저장된 누적 보정량 · 원측정 잔류 오차와 구분") }" : $"{point.MeasurementStatusText} · Δ {Disp |
| 496 | assignment | 값을 대상에 대입합니다: _tip.Content = $"{PointDisplayIdentity(point)}\n" + (IsOffsetData ? $"통합 보정값 {DisplayPair(point.BaseXUm, point.BaseYUm)} {DisplayUnit}\n{(_dataKind == "OFFSETS_DRAFT" ? "미저장 작업 누적 보정량 · 실제 적용값은 아직 유지" : "모델에 저장된 누적 보정량 · 원측정 잔류 오차 |
| 497 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayPair(point.BaseXUm, point.BaseYUm) |
| 497 | conditional-expression | 조건에 따라 결과식을 선택합니다: _dataKind == "OFFSETS_DRAFT" ? "미저장 작업 누적 보정량 · 실제 적용값은 아직 유지" : "모델에 저장된 누적 보정량 · 원측정 잔류 오차와 구분" |
| 498 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayPair(point.MeasurementXUm, point.MeasurementYUm) |
| 498 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.MeasurementOrigin(point) |
| 499 | conditional-expression | 조건에 따라 결과식을 선택합니다: group.Count > 1 ? $"\n같은 화면 위치에 {group.Count:N0}점 겹침 · 클릭: 한 점씩 순환 / Ctrl 클릭: 전체 선택·해제\n" + string.Join("\n", group.Take(4).Select(hit => _pointByKey.TryGetValue(hit.Key, out var overlap) ? PointDisplayIdentity(overlap) : "")) + ( |
| 500 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("\n", group.Take(4).Select(hit => _pointByKey.TryGetValue(hit.Key, out var overlap) ? PointDisplayIdentity(overlap) : "")) |
| 500 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Take(4).Select(hit => _pointByKey.TryGetValue(hit.Key, out var overlap) ? PointDisplayIdentity(overlap) : "") |
| 500 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Take(4) |
| 500 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _pointByKey.TryGetValue(hit.Key, out var overlap) |
| 500 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PointDisplayIdentity(overlap) |
| 500 | conditional-expression | 조건에 따라 결과식을 선택합니다: _pointByKey.TryGetValue(hit.Key, out var overlap) ? PointDisplayIdentity(overlap) : "" |
| 501 | conditional-expression | 조건에 따라 결과식을 선택합니다: group.Count > 4 ? "\n…" : "" |
| 502 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = true |
| 502 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnMouseMove"]
 N0["L490 if"]
 M -->|포함| N0
 N1["L494 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnMouseLeave` · L505–508

[Drilling.UI/Views/CManualInspectionScatterControl.cs:505–508](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L505-L508)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionScatterControl.OnMouseLeave(MouseEventArgs) |
| 접근/수식자 | Protected / protected, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| e | MouseEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 507 | base.OnMouseLeave | unresolved | None |
| 507 | InvalidateVisual | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 507 | assignment | 값을 대상에 대입합니다: _tip.IsOpen = false |
| 507 | assignment | 값을 대상에 대입합니다: _hoverKey = null |
| 507 | assignment | 값을 대상에 대입합니다: _hoverSignature = "" |
| 507 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnMouseLeave(e) |
| 507 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateVisual() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PointDisplayIdentity` · L510–515

[Drilling.UI/Views/CManualInspectionScatterControl.cs:510–515](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L510-L515)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionScatterControl.PointDisplayIdentity(Drilling.UI.Views.CManualInspectionUiPoint) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.UI.Views.CManualInspectionUiPoint | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:496–496](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L496-L496) | PointDisplayIdentity | False |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:500–500](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L500-L500) | PointDisplayIdentity | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 512 | _columnCountByCell.GetValueOrDefault | resolved | int System.Collections.Generic.IReadOnlyDictionary<int, int>.GetValueOrDefault<int, int>(int, int) |
| 513 | MatrixShotName | resolved | string Drilling.UI.Views.CManualInspectionScatterControl.MatrixShotName(int, int) · Drilling.UI/Views/CManualInspectionScatterControl.cs:517 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 512 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _columnCountByCell.GetValueOrDefault(point.CellNo, 1) |
| 512 | local-declaration | 지역 변수를 선언합니다: var columns = _columnCountByCell.GetValueOrDefault(point.CellNo, 1); |
| 512 | variable-initializer | 변수의 초기값을 지정합니다: columns = _columnCountByCell.GetValueOrDefault(point.CellNo, 1) |
| 513 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MatrixShotName(point.ShotNo, columns) |
| 513 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.ShotNo > 0 ? MatrixShotName(point.ShotNo, columns) : "-" |
| 513 | local-declaration | 지역 변수를 선언합니다: var shot = point.ShotNo > 0 ? MatrixShotName(point.ShotNo, columns) : "-"; |
| 513 | variable-initializer | 변수의 초기값을 지정합니다: shot = point.ShotNo > 0 ? MatrixShotName(point.ShotNo, columns) : "-" |
| 514 | return | 호출자에게 값 또는 제어를 반환합니다: return $"CELL {point.CellNo:00} / H{point.HeadNo:00} / {shot} / B{point.BeamNo}"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `MatrixShotName` · L517–531

[Drilling.UI/Views/CManualInspectionScatterControl.cs:517–531](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L517-L531)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionScatterControl.MatrixShotName(int, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionScatterControl.cs:3902:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| shotNo | int | None | False /  |
| columnCount | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionScatterControl.cs:513–513](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionScatterControl.cs#L513-L513) | MatrixShotName | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 519 | Math.Max | resolved | int System.Math.Max(int, int) |
| 520 | Math.Max | resolved | int System.Math.Max(int, int) |
| 530 | row.ToString | resolved | string int.ToString(System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 519 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, shotNo - 1) |
| 519 | local-declaration | 지역 변수를 선언합니다: var zeroBased = Math.Max(0, shotNo - 1); |
| 519 | variable-initializer | 변수의 초기값을 지정합니다: zeroBased = Math.Max(0, shotNo - 1) |
| 520 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, columnCount) |
| 520 | local-declaration | 지역 변수를 선언합니다: var columns = Math.Max(1, columnCount); |
| 520 | variable-initializer | 변수의 초기값을 지정합니다: columns = Math.Max(1, columnCount) |
| 521 | local-declaration | 지역 변수를 선언합니다: var column = zeroBased % columns + 1; |
| 521 | variable-initializer | 변수의 초기값을 지정합니다: column = zeroBased % columns + 1 |
| 522 | local-declaration | 지역 변수를 선언합니다: var row = zeroBased / columns + 1; |
| 522 | variable-initializer | 변수의 초기값을 지정합니다: row = zeroBased / columns + 1 |
| 523 | local-declaration | 지역 변수를 선언합니다: var letters = ""; |
| 523 | variable-initializer | 변수의 초기값을 지정합니다: letters = "" |
| 524 | while | 조건을 먼저 확인하며 반복합니다: while (column > 0) |
| 527 | assignment | 값을 대상에 대입합니다: letters = (char)('A' + column % 26) + letters |
| 528 | assignment | 값을 대상에 대입합니다: column /= 26 |
| 530 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.ToString(CultureInfo.InvariantCulture) |
| 530 | return | 호출자에게 값 또는 제어를 반환합니다: return letters + row.ToString(CultureInfo.InvariantCulture); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["MatrixShotName"]
 N0["L524 while"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.UI/Views/CManualInspectionScatterControl.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
