# Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c685e8bb1d4a6561222c2760cabffde8882a1e21 |
| 원본 SHA256 | 7b5e20ae094e0da9f018cae3bfe88241cb0d90fbbeca137fec849d4fa60d6e3f |
| 파일 분류 | code |
| 원본 크기/행 | 13,262 bytes / 246 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/19c155e6cc7bcce62aed.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CManualInspectionSampleView | ClassDeclaration | 8–246 | CManualInspectionSampleView |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| _sampleCopyReference | FieldDeclaration | L10–10 | Drilling.UI.Views.CManualInspectionUiPoint? Drilling.UI.Views.CManualInspectionSampleView._sampleCopyReference |
| GetFindMarkSelection | MethodDeclaration | L12–13 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.GetFindMarkSelection() |
| FindMarkButton_Click | MethodDeclaration | L15–62 | void Drilling.UI.Views.CManualInspectionSampleView.FindMarkButton_Click(object, RoutedEventArgs) |
| BuildSampleSelectedShotRows | MethodDeclaration | L64–69 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Popup.ST_REVIEW_SELECTED_SHOT_ROW> Drilling.UI.Views.CManualInspectionSampleView.BuildSampleSelectedShotRows() |
| SampleSelectedShotList_Click | MethodDeclaration | L71–81 | void Drilling.UI.Views.CManualInspectionSampleView.SampleSelectedShotList_Click(object, RoutedEventArgs) |
| BuildSampleResultOperationMenu | MethodDeclaration | L83–175 | ContextMenu? Drilling.UI.Views.CManualInspectionSampleView.BuildSampleResultOperationMenu(System.Collections.Generic.IReadOnlyList<string>, string?) |
| Add | LocalFunctionStatement | L134–143 | void Add(string, bool, System.Func<System.Threading.Tasks.Task>) |
| AddCopy | LocalFunctionStatement | L145–160 | void AddCopy(string, Drilling.UI.Views.ENSampleResultCopyAxes) |
| AddJudge | LocalFunctionStatement | L162–174 | void AddJudge(string) |
| SampleResultShotLabel | MethodDeclaration | L177–178 | string Drilling.UI.Views.CManualInspectionSampleView.SampleResultShotLabel(Drilling.UI.Views.CManualInspectionUiPoint) |
| HasSampleCopyValue | MethodDeclaration | L180–181 | bool Drilling.UI.Views.CManualInspectionSampleView.HasSampleCopyValue(Drilling.UI.Views.CSampleReviewMeasurement?) |
| EnterSampleResultAsync | MethodDeclaration | L183–199 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?> Drilling.UI.Views.CManualInspectionSampleView.EnterSampleResultAsync(Drilling.UI.Views.ISampleInspectionPreviewProvider, Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>, Drilling.UI.Views.CManualInspectionUiPoint) |
| FormatValue | LocalFunctionStatement | L197–198 | string FormatValue(double?) |
| RunSampleResultActionAsync | MethodDeclaration | L201–245 | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.RunSampleResultActionAsync(Drilling.UI.Views.ISampleInspectionPreviewProvider, Drilling.UI.Views.CSampleReviewResultFrame, System.Func<System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?>>) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `_sampleCopyReference` · L10–10

[Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:10–10](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L10-L10)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiPoint? Drilling.UI.Views.CManualInspectionSampleView._sampleCopyReference |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiPoint? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:144:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetFindMarkSelection` · L12–13

[Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:12–13](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L12-L13)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.GetFindMarkSelection() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiPoint[] |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:144:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L19-L19) | GetFindMarkSelection | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L58-L58) | GetFindMarkSelection | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 13 | _snapshot.Points.Where(point => _selected.Contains(point.Key)).DistinctBy(SamplePointId).Take(2).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 13 | _snapshot.Points.Where(point => _selected.Contains(point.Key)).DistinctBy(SamplePointId).Take | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Take<Drilling.UI.Views.CManualInspectionUiPoint>(int) |
| 13 | _snapshot.Points.Where(point => _selected.Contains(point.Key)).DistinctBy | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.DistinctBy<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CSampleReviewPointId>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CSampleReviewPointId>) |
| 13 | _snapshot.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 13 | _selected.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(point => _selected.Contains(point.Key)).DistinctBy(SamplePointId).Take(2).ToArray() |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(point => _selected.Contains(point.Key)).DistinctBy(SamplePointId).Take(2) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(point => _selected.Contains(point.Key)).DistinctBy(SamplePointId) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(point => _selected.Contains(point.Key)) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Contains(point.Key) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FindMarkButton_Click` · L15–62

[Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:15–62](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L15-L62)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.FindMarkButton_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:144:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 19 | GetFindMarkSelection | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.GetFindMarkSelection() · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:12 |
| 20 | Window.GetWindow | unresolved | None |
| 23 | CRecipeConfirmDialog.ShowWarning | candidate | OverloadResolutionFailure |
| 28 | CRecipeConfirmDialog.ShowWarning | candidate | OverloadResolutionFailure |
| 32 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1190 |
| 34 | CRecipeConfirmDialog.ShowWarning | candidate | OverloadResolutionFailure |
| 38 | IsDirectlyInspectedResultShot | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.IsDirectlyInspectedResultShot(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1205 |
| 40 | CRecipeConfirmDialog.ShowWarning | candidate | OverloadResolutionFailure |
| 45 | CRecipeConfirmDialog.ShowWarning | candidate | OverloadResolutionFailure |
| 49 | SamplePointId | resolved | Drilling.UI.Views.CSampleReviewPointId Drilling.UI.Views.CManualInspectionSampleView.SamplePointId(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1187 |
| 50 | RunSampleResultActionAsync | candidate | OverloadResolutionFailure |
| 52 | CManualInspectionMapControl.MatrixShotName | resolved | string Drilling.UI.Views.CManualInspectionMapControl.MatrixShotName(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionMapControl.cs:1129 |
| 52 | frame.GetShotBeam | resolved | int Drilling.UI.Views.CSampleReviewResultFrame.GetShotBeam(Drilling.UI.Views.CSampleReviewPointId) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:63 |
| 55 | new CRecipeConfirmDialog | candidate | NotCreatable |
| 56 | dialog.ShowDialog | unresolved | None |
| 56 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 56 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1190 |
| 57 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 58 | GetFindMarkSelection | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.GetFindMarkSelection() · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:12 |
| 58 | SamplePointId | resolved | Drilling.UI.Views.CSampleReviewPointId Drilling.UI.Views.CManualInspectionSampleView.SamplePointId(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1187 |
| 60 | provider.FindSampleResultMarkAsync | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?> Drilling.UI.Views.ISampleInspectionPreviewProvider.FindSampleResultMarkAsync(Drilling.UI.Views.CSampleReviewResultFrame, Drilling.UI.Views.CSampleReviewPointId) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:145 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 17 | if | 조건에 따라 분기합니다: if (_sampleResultPending &#124;&#124; _sampleStartClickInProgress &#124;&#124; _offsetWriteBusy &#124;&#124; InspectionPreviewProvider?.IsSampleReviewActive == true) |
| 18 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetFindMarkSelection() |
| 19 | local-declaration | 지역 변수를 선언합니다: var selected = GetFindMarkSelection(); |
| 19 | variable-initializer | 변수의 초기값을 지정합니다: selected = GetFindMarkSelection() |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Window.GetWindow(this) |
| 20 | local-declaration | 지역 변수를 선언합니다: var owner = Window.GetWindow(this); |
| 20 | variable-initializer | 변수의 초기값을 지정합니다: owner = Window.GetWindow(this) |
| 21 | if | 조건에 따라 분기합니다: if (selected.Length == 0) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowWarning("Find Mark", "선택된 SHOT이 없습니다.", owner) |
| 24 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 26 | if | 조건에 따라 분기합니다: if (selected.Length != 1) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowWarning("Find Mark", "선택된 SHOT이 여러 개입니다. SHOT을 하나만 선택해 주세요.", owner) |
| 29 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 31 | if | 조건에 따라 분기합니다: if (_inspectionMode != ResultEditMode &#124;&#124; InspectionPreviewProvider is not { } provider &#124;&#124; CurrentLoadedSampleResult() is not { } frame) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowWarning("Find Mark", "결과를 반영할 수 있도록 RESULT EDIT에서 검사 결과 파일을 열어 주세요.", owner) |
| 35 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 37 | local-declaration | 지역 변수를 선언합니다: var point = selected[0]; |
| 37 | variable-initializer | 변수의 초기값을 지정합니다: point = selected[0] |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsDirectlyInspectedResultShot(point) |
| 38 | if | 조건에 따라 분기합니다: if (!IsDirectlyInspectedResultShot(point)) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowWarning("Find Mark", "직접 검사한 SHOT만 다시 측정할 수 있습니다.", owner) |
| 41 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 43 | if | 조건에 따라 분기합니다: if (_offsetCalculation is not null) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowWarning("Find Mark", "OFFSET 계산이 끝난 후 다시 시도해 주세요.", owner) |
| 46 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SamplePointId(point) |
| 49 | local-declaration | 지역 변수를 선언합니다: var id = SamplePointId(point); |
| 49 | variable-initializer | 변수의 초기값을 지정합니다: id = SamplePointId(point) |
| 50 | await | 비동기 완료를 기다립니다: await RunSampleResultActionAsync(provider, frame, async () => { var message = $"CELL {point.CellNo:00} / H{point.HeadNo:00} / {CManualInspectionMapControl.MatrixShotName(point)} / BEAM {frame.GetShotBeam(id):00}\n\n" + "이동 없이 현재 R |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunSampleResultActionAsync(provider, frame, async () => { var message = $"CELL {point.CellNo:00} / H{point.HeadNo:00} / {CManualInspectionMapControl.MatrixShotName(point)} / BEAM {frame.GetShotBeam(id):00}\n\n" + "이동 없이 … |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionMapControl.MatrixShotName(point) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.GetShotBeam(id) |
| 52 | local-declaration | 지역 변수를 선언합니다: var message = $"CELL {point.CellNo:00} / H{point.HeadNo:00} / {CManualInspectionMapControl.MatrixShotName(point)} / BEAM {frame.GetShotBeam(id):00}\n\n" + "이동 없이 현재 REVIEW 카메라 위치에서 Find Mark Single을 실행합니다.\n" + "측정 결과는 선택한 SHOT에 바 |
| 52 | variable-initializer | 변수의 초기값을 지정합니다: message = $"CELL {point.CellNo:00} / H{point.HeadNo:00} / {CManualInspectionMapControl.MatrixShotName(point)} / BEAM {frame.GetShotBeam(id):00}\n\n" + "이동 없이 현재 REVIEW 카메라 위치에서 Find Mark Single을 실행합니다.\n" + "측정 결과는 선택한 SHOT에 바로 반영 |
| 55 | assignment | 값을 대상에 대입합니다: Owner = owner |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CRecipeConfirmDialog("Find Mark", message, "확인") { Owner = owner } |
| 55 | local-declaration | 지역 변수를 선언합니다: var dialog = new CRecipeConfirmDialog("Find Mark", message, "확인") { Owner = owner }; |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: dialog = new CRecipeConfirmDialog("Find Mark", message, "확인") { Owner = owner } |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dialog.ShowDialog() |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(frame, CurrentLoadedSampleResult()) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 56 | if | 조건에 따라 분기합니다: if (dialog.ShowDialog() != true &#124;&#124; !ReferenceEquals(frame, CurrentLoadedSampleResult()) &#124;&#124; !ReferenceEquals(provider, InspectionPreviewProvider) &#124;&#124; GetFindMarkSelection() is not [var confirmed] &#124;&#124; SamplePointId(confirmed) !=…) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(provider, InspectionPreviewProvider) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetFindMarkSelection() |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SamplePointId(confirmed) |
| 59 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 60 | await | 비동기 완료를 기다립니다: await provider.FindSampleResultMarkAsync(frame, id) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: provider.FindSampleResultMarkAsync(frame, id) |
| 60 | return | 호출자에게 값 또는 제어를 반환합니다: return await provider.FindSampleResultMarkAsync(frame, id); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FindMarkButton_Click"]
 N0["L17 if"]
 M -->|포함| N0
 N1["L21 if"]
 M -->|포함| N1
 N2["L26 if"]
 M -->|포함| N2
 N3["L31 if"]
 M -->|포함| N3
 N4["L38 if"]
 M -->|포함| N4
 N5["L43 if"]
 M -->|포함| N5
 N6["L56 if"]
 M -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildSampleSelectedShotRows` · L64–69

[Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:64–69](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L64-L69)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Popup.ST_REVIEW_SELECTED_SHOT_ROW> Drilling.UI.Views.CManualInspectionSampleView.BuildSampleSelectedShotRows() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Popup.ST_REVIEW_SELECTED_SHOT_ROW> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:144:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:74–74](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L74-L74) | BuildSampleSelectedShotRows | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1471–1471](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1471-L1471) | BuildSampleSelectedShotRows | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 65 | _snapshot.Points.Where(point => _selected.Contains(point.Key) && IsDirectlyInspectedResultShot(point)) .DistinctBy(SamplePointId) .OrderBy(point => point.CellNo).ThenBy(point => point.HeadNo).ThenBy(point => point.ShotNo) .Select(point => new ST_REVIEW_SELECTED_SHOT_ROW(point.HeadNo, point.CellNo, point.ShotNo, CManualInspectionMapControl.MatrixSho… | resolved | Drilling.UI.Popup.ST_REVIEW_SELECTED_SHOT_ROW[] System.Collections.Generic.IEnumerable<Drilling.UI.Popup.ST_REVIEW_SELECTED_SHOT_ROW>.ToArray<Drilling.UI.Popup.ST_REVIEW_SELECTED_SHOT_ROW>() |
| 65 | _snapshot.Points.Where(point => _selected.Contains(point.Key) && IsDirectlyInspectedResultShot(point)) .DistinctBy(SamplePointId) .OrderBy(point => point.CellNo).ThenBy(point => point.HeadNo).ThenBy(point => point.ShotNo) .Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Popup.ST_REVIEW_SELECTED_SHOT_ROW> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Popup.ST_REVIEW_SELECTED_SHOT_ROW>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Popup.ST_REVIEW_SELECTED_SHOT_ROW>) |
| 65 | _snapshot.Points.Where(point => _selected.Contains(point.Key) && IsDirectlyInspectedResultShot(point)) .DistinctBy(SamplePointId) .OrderBy(point => point.CellNo).ThenBy(point => point.HeadNo).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ThenBy<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 65 | _snapshot.Points.Where(point => _selected.Contains(point.Key) && IsDirectlyInspectedResultShot(point)) .DistinctBy(SamplePointId) .OrderBy(point => point.CellNo).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ThenBy<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 65 | _snapshot.Points.Where(point => _selected.Contains(point.Key) && IsDirectlyInspectedResultShot(point)) .DistinctBy(SamplePointId) .OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.OrderBy<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 65 | _snapshot.Points.Where(point => _selected.Contains(point.Key) && IsDirectlyInspectedResultShot(point)) .DistinctBy | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.DistinctBy<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CSampleReviewPointId>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CSampleReviewPointId>) |
| 65 | _snapshot.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 65 | _selected.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 65 | IsDirectlyInspectedResultShot | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.IsDirectlyInspectedResultShot(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1205 |
| 68 | new ST_REVIEW_SELECTED_SHOT_ROW | resolved | Drilling.UI.Popup.ST_REVIEW_SELECTED_SHOT_ROW.ST_REVIEW_SELECTED_SHOT_ROW(int, int, int, string) · Drilling.UI/Popup/CSelectedReviewShotsDialog.xaml.cs:33 |
| 69 | CManualInspectionMapControl.MatrixShotName | resolved | string Drilling.UI.Views.CManualInspectionMapControl.MatrixShotName(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionMapControl.cs:1129 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(point => _selected.Contains(point.Key) && IsDirectlyInspectedResultShot(point)) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selected.Contains(point.Key) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsDirectlyInspectedResultShot(point) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(point => _selected.Contains(point.Key) && IsDirectlyInspectedResultShot(point)) .DistinctBy(SamplePointId) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(point => _selected.Contains(point.Key) && IsDirectlyInspectedResultShot(point)) .DistinctBy(SamplePointId) .OrderBy(point => point.CellNo).ThenBy(point => point.HeadNo).ThenBy(point => point.ShotNo… |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(point => _selected.Contains(point.Key) && IsDirectlyInspectedResultShot(point)) .DistinctBy(SamplePointId) .OrderBy(point => point.CellNo).ThenBy(point => point.HeadNo) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(point => _selected.Contains(point.Key) && IsDirectlyInspectedResultShot(point)) .DistinctBy(SamplePointId) .OrderBy(point => point.CellNo) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(point => _selected.Contains(point.Key) && IsDirectlyInspectedResultShot(point)) .DistinctBy(SamplePointId) .OrderBy(point => point.CellNo).ThenBy(point => point.HeadNo).ThenBy(point => point.ShotNo… |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(point => _selected.Contains(point.Key) && IsDirectlyInspectedResultShot(point)) .DistinctBy(SamplePointId) .OrderBy(point => point.CellNo).ThenBy(point => point.HeadNo).ThenBy(point => point.ShotNo… |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_REVIEW_SELECTED_SHOT_ROW(point.HeadNo, point.CellNo, point.ShotNo, CManualInspectionMapControl.MatrixShotName(point)) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionMapControl.MatrixShotName(point) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SampleSelectedShotList_Click` · L71–81

[Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:71–81](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L71-L81)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.SampleSelectedShotList_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:144:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 74 | BuildSampleSelectedShotRows | resolved | System.Collections.Generic.IReadOnlyList<Drilling.UI.Popup.ST_REVIEW_SELECTED_SHOT_ROW> Drilling.UI.Views.CManualInspectionSampleView.BuildSampleSelectedShotRows() · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:64 |
| 76 | new CSelectedReviewShotsDialog(rows, 0, groupByCell: true) { Owner = Window.GetWindow(this), Title = "현재 선택 SHOT 목록" }.ShowDialog | unresolved | None |
| 76 | new CSelectedReviewShotsDialog | resolved | Drilling.UI.Popup.CSelectedReviewShotsDialog.CSelectedReviewShotsDialog(System.Collections.Generic.IReadOnlyList<Drilling.UI.Popup.ST_REVIEW_SELECTED_SHOT_ROW>, int, bool) · Drilling.UI/Popup/CSelectedReviewShotsDialog.xaml.cs:8 |
| 78 | Window.GetWindow | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 73 | if | 조건에 따라 분기합니다: if (_inspectionMode != ResultEditMode) |
| 73 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildSampleSelectedShotRows() |
| 74 | local-declaration | 지역 변수를 선언합니다: var rows = BuildSampleSelectedShotRows(); |
| 74 | variable-initializer | 변수의 초기값을 지정합니다: rows = BuildSampleSelectedShotRows() |
| 75 | if | 조건에 따라 분기합니다: if (rows.Count == 0) |
| 75 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CSelectedReviewShotsDialog(rows, 0, groupByCell: true) { Owner = Window.GetWindow(this), Title = "현재 선택 SHOT 목록" }.ShowDialog() |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CSelectedReviewShotsDialog(rows, 0, groupByCell: true) { Owner = Window.GetWindow(this), Title = "현재 선택 SHOT 목록" } |
| 78 | assignment | 값을 대상에 대입합니다: Owner = Window.GetWindow(this) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Window.GetWindow(this) |
| 79 | assignment | 값을 대상에 대입합니다: Title = "현재 선택 SHOT 목록" |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SampleSelectedShotList_Click"]
 N0["L73 if"]
 M -->|포함| N0
 N1["L75 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildSampleResultOperationMenu` · L83–175

[Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:83–175](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L83-L175)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | ContextMenu? Drilling.UI.Views.CManualInspectionSampleView.BuildSampleResultOperationMenu(System.Collections.Generic.IReadOnlyList<string>, string?) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | ContextMenu? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:144:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| keys | System.Collections.Generic.IReadOnlyList<string> | None | False /  |
| focusKey | string? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 87 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1190 |
| 89 | keys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 90 | _snapshot.Points.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Any<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 90 | IsDirectlyInspectedResultShot | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.IsDirectlyInspectedResultShot(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1205 |
| 92 | _snapshot.Points.Where(point => selected.Contains(point.Key) && !point.IsMasked && IsDirectlyInspectedResultShot(point)).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 92 | _snapshot.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 92 | selected.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 93 | IsDirectlyInspectedResultShot | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.IsDirectlyInspectedResultShot(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1205 |
| 95 | points.Select(SamplePointId).Distinct().ToArray | resolved | Drilling.UI.Views.CSampleReviewPointId[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId>.ToArray<Drilling.UI.Views.CSampleReviewPointId>() |
| 95 | points.Select(SamplePointId).Distinct | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId>.Distinct<Drilling.UI.Views.CSampleReviewPointId>() |
| 95 | points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CSampleReviewPointId>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CSampleReviewPointId>) |
| 96 | points.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiPoint? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.FirstOrDefault<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 99 | _snapshot.Points.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiPoint? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.FirstOrDefault<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 100 | IsDirectlyInspectedResultShot | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.IsDirectlyInspectedResultShot(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1205 |
| 101 | HasSampleCopyValue | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.HasSampleCopyValue(Drilling.UI.Views.CSampleReviewMeasurement?) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:180 |
| 101 | frame.Shots.GetValueOrDefault | resolved | Drilling.UI.Views.CSampleReviewMeasurement? System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.GetValueOrDefault<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>(Drilling.UI.Views.CSampleReviewPointId) |
| 101 | SamplePointId | resolved | Drilling.UI.Views.CSampleReviewPointId Drilling.UI.Views.CManualInspectionSampleView.SamplePointId(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1187 |
| 102 | points.Where(point => point.Key != reference?.Key).Select(SamplePointId).Distinct().ToArray | resolved | Drilling.UI.Views.CSampleReviewPointId[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId>.ToArray<Drilling.UI.Views.CSampleReviewPointId>() |
| 102 | points.Where(point => point.Key != reference?.Key).Select(SamplePointId).Distinct | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId>.Distinct<Drilling.UI.Views.CSampleReviewPointId>() |
| 102 | points.Where(point => point.Key != reference?.Key).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CSampleReviewPointId>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CSampleReviewPointId>) |
| 102 | points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 103 | CManualInspectionDrawing.CreateContextMenu | candidate | OverloadResolutionFailure |
| 104 | SampleResultShotLabel | resolved | string Drilling.UI.Views.CManualInspectionSampleView.SampleResultShotLabel(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:177 |
| 106 | SampleResultShotLabel | resolved | string Drilling.UI.Views.CManualInspectionSampleView.SampleResultShotLabel(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:177 |
| 107 | menu.Items.Add | unresolved | None |
| 107 | new MenuItem | unresolved | None |
| 108 | menu.Items.Add | unresolved | None |
| 108 | new Separator | unresolved | None |
| 109 | Add | resolved | void Add(string, bool, System.Func<System.Threading.Tasks.Task>) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:134 |
| 109 | RunSampleResultActionAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.RunSampleResultActionAsync(Drilling.UI.Views.ISampleInspectionPreviewProvider, Drilling.UI.Views.CSampleReviewResultFrame, System.Func<System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?>>) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:201 |
| 111 | provider.MoveSampleResultShotAsync | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task Drilling.UI.Views.ISampleInspectionPreviewProvider.MoveSampleResultShotAsync(Drilling.UI.Views.CSampleReviewResultFrame, Drilling.UI.Views.CSampleReviewPointId) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:144 |
| 111 | SamplePointId | resolved | Drilling.UI.Views.CSampleReviewPointId Drilling.UI.Views.CManualInspectionSampleView.SamplePointId(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1187 |
| 114 | Add | resolved | void Add(string, bool, System.Func<System.Threading.Tasks.Task>) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:134 |
| 114 | RunSampleResultActionAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.RunSampleResultActionAsync(Drilling.UI.Views.ISampleInspectionPreviewProvider, Drilling.UI.Views.CSampleReviewResultFrame, System.Func<System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?>>) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:201 |
| 115 | provider.ReinspectSampleResultAsync | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?> Drilling.UI.Views.ISampleInspectionPreviewProvider.ReinspectSampleResultAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:146 |
| 116 | Add | resolved | void Add(string, bool, System.Func<System.Threading.Tasks.Task>) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:134 |
| 116 | RunSampleResultActionAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.RunSampleResultActionAsync(Drilling.UI.Views.ISampleInspectionPreviewProvider, Drilling.UI.Views.CSampleReviewResultFrame, System.Func<System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?>>) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:201 |
| 117 | EnterSampleResultAsync | resolved | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?> Drilling.UI.Views.CManualInspectionSampleView.EnterSampleResultAsync(Drilling.UI.Views.ISampleInspectionPreviewProvider, Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>, Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:183 |
| 118 | AddJudge | resolved | void AddJudge(string) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:162 |
| 119 | menu.Items.Add | unresolved | None |
| 119 | new Separator | unresolved | None |
| 120 | Add | resolved | void Add(string, bool, System.Func<System.Threading.Tasks.Task>) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:134 |
| 120 | HasSampleCopyValue | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.HasSampleCopyValue(Drilling.UI.Views.CSampleReviewMeasurement?) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:180 |
| 120 | frame.Shots.GetValueOrDefault | resolved | Drilling.UI.Views.CSampleReviewMeasurement? System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.GetValueOrDefault<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>(Drilling.UI.Views.CSampleReviewPointId) |
| 120 | SamplePointId | resolved | Drilling.UI.Views.CSampleReviewPointId Drilling.UI.Views.CManualInspectionSampleView.SamplePointId(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1187 |
| 122 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 122 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1190 |
| 125 | RefreshMaps | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1287 |
| 129 | AddCopy | resolved | void AddCopy(string, Drilling.UI.Views.ENSampleResultCopyAxes) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:145 |
| 130 | AddCopy | resolved | void AddCopy(string, Drilling.UI.Views.ENSampleResultCopyAxes) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:145 |
| 131 | AddCopy | resolved | void AddCopy(string, Drilling.UI.Views.ENSampleResultCopyAxes) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:145 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 85 | if | 조건에 따라 분기합니다: if (_inspectionMode != ResultEditMode &#124;&#124; _sampleResultPending &#124;&#124; _offsetCalculation is not null &#124;&#124; _offsetWriteBusy &#124;&#124; InspectionPreviewProvider is not { IsSampleReviewActive: false } provider &#124;&#124; CurrentLoadedSampleResult() …) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 87 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.ToHashSet(StringComparer.Ordinal) |
| 89 | local-declaration | 지역 변수를 선언합니다: var selected = keys.ToHashSet(StringComparer.Ordinal); |
| 89 | variable-initializer | 변수의 초기값을 지정합니다: selected = keys.ToHashSet(StringComparer.Ordinal) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Any(point => point.Key == focusKey && IsDirectlyInspectedResultShot(point)) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsDirectlyInspectedResultShot(point) |
| 90 | if | 조건에 따라 분기합니다: if (focusKey is not null && !_snapshot.Points.Any(point => point.Key == focusKey && IsDirectlyInspectedResultShot(point))) |
| 91 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.Contains(point.Key) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(point => selected.Contains(point.Key) && !point.IsMasked && IsDirectlyInspectedResultShot(point)).ToArray() |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(point => selected.Contains(point.Key) && !point.IsMasked && IsDirectlyInspectedResultShot(point)) |
| 92 | local-declaration | 지역 변수를 선언합니다: var points = _snapshot.Points.Where(point => selected.Contains(point.Key) && !point.IsMasked && IsDirectlyInspectedResultShot(point)).ToArray(); |
| 92 | variable-initializer | 변수의 초기값을 지정합니다: points = _snapshot.Points.Where(point => selected.Contains(point.Key) && !point.IsMasked && IsDirectlyInspectedResultShot(point)).ToArray() |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsDirectlyInspectedResultShot(point) |
| 94 | if | 조건에 따라 분기합니다: if (points.Length == 0) |
| 94 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(SamplePointId).Distinct().ToArray() |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(SamplePointId).Distinct() |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(SamplePointId) |
| 95 | local-declaration | 지역 변수를 선언합니다: var targets = points.Select(SamplePointId).Distinct().ToArray(); |
| 95 | variable-initializer | 변수의 초기값을 지정합니다: targets = points.Select(SamplePointId).Distinct().ToArray() |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.FirstOrDefault(point => point.Key == focusKey) |
| 96 | local-declaration | 지역 변수를 선언합니다: var focus = points.FirstOrDefault(point => point.Key == focusKey) ?? points[0]; |
| 96 | variable-initializer | 변수의 초기값을 지정합니다: focus = points.FirstOrDefault(point => point.Key == focusKey) ?? points[0] |
| 97 | local-declaration | 지역 변수를 선언합니다: var referenceKey = _sampleCopyReference?.Key; |
| 97 | variable-initializer | 변수의 초기값을 지정합니다: referenceKey = _sampleCopyReference?.Key |
| 98 | conditional-expression | 조건에 따라 결과식을 선택합니다: referenceKey is null ? null : _snapshot.Points.FirstOrDefault(point => point.Key == referenceKey && !point.IsMasked && IsDirectlyInspectedResultShot(point) && HasSampleCopyValue(frame.Shots.GetValueOrDefault(SamplePointId(point))) |
| 98 | local-declaration | 지역 변수를 선언합니다: var reference = referenceKey is null ? null : _snapshot.Points.FirstOrDefault(point => point.Key == referenceKey && !point.IsMasked && IsDirectlyInspectedResultShot(point) && HasSampleCopyValue(frame.Shots.GetValueOrDefault(Sample |
| 98 | variable-initializer | 변수의 초기값을 지정합니다: reference = referenceKey is null ? null : _snapshot.Points.FirstOrDefault(point => point.Key == referenceKey && !point.IsMasked && IsDirectlyInspectedResultShot(point) && HasSampleCopyValue(frame.Shots.GetValueOrDefault(SamplePoin |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.FirstOrDefault(point => point.Key == referenceKey && !point.IsMasked && IsDirectlyInspectedResultShot(point) && HasSampleCopyValue(frame.Shots.GetValueOrDefault(SamplePointId(point)))) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsDirectlyInspectedResultShot(point) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HasSampleCopyValue(frame.Shots.GetValueOrDefault(SamplePointId(point))) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.Shots.GetValueOrDefault(SamplePointId(point)) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SamplePointId(point) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Where(point => point.Key != reference?.Key).Select(SamplePointId).Distinct().ToArray() |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Where(point => point.Key != reference?.Key).Select(SamplePointId).Distinct() |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Where(point => point.Key != reference?.Key).Select(SamplePointId) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Where(point => point.Key != reference?.Key) |
| 102 | local-declaration | 지역 변수를 선언합니다: var copyTargets = points.Where(point => point.Key != reference?.Key).Select(SamplePointId).Distinct().ToArray(); |
| 102 | variable-initializer | 변수의 초기값을 지정합니다: copyTargets = points.Where(point => point.Key != reference?.Key).Select(SamplePointId).Distinct().ToArray() |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.CreateContextMenu(ResultMap) |
| 103 | local-declaration | 지역 변수를 선언합니다: var menu = CManualInspectionDrawing.CreateContextMenu(ResultMap); |
| 103 | variable-initializer | 변수의 초기값을 지정합니다: menu = CManualInspectionDrawing.CreateContextMenu(ResultMap) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SampleResultShotLabel(focus) |
| 104 | local-declaration | 지역 변수를 선언합니다: var heading = $"선택 {points.Length}점 · {SampleResultShotLabel(focus)}"; |
| 104 | variable-initializer | 변수의 초기값을 지정합니다: heading = $"선택 {points.Length}점 · {SampleResultShotLabel(focus)}" |
| 105 | if | 조건에 따라 분기합니다: if (reference is not null) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SampleResultShotLabel(reference) |
| 106 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: heading += $"\n복사 기준 · {SampleResultShotLabel(reference)}" |
| 107 | assignment | 값을 대상에 대입합니다: Header = heading |
| 107 | assignment | 값을 대상에 대입합니다: IsEnabled = false |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.Add(new MenuItem { Header = heading, IsEnabled = false }) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new MenuItem { Header = heading, IsEnabled = false } |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.Add(new Separator()) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Separator() |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Add("이동만", points.Length == 1, () => RunSampleResultActionAsync(provider, frame, async () => { await provider.MoveSampleResultShotAsync(frame, SamplePointId(focus)); return null; })) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunSampleResultActionAsync(provider, frame, async () => { await provider.MoveSampleResultShotAsync(frame, SamplePointId(focus)); return null; }) |
| 111 | await | 비동기 완료를 기다립니다: await provider.MoveSampleResultShotAsync(frame, SamplePointId(focus)) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: provider.MoveSampleResultShotAsync(frame, SamplePointId(focus)) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SamplePointId(focus) |
| 112 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Add("이동 후 검사", true, () => RunSampleResultActionAsync(provider, frame, () => provider.ReinspectSampleResultAsync(frame, targets))) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunSampleResultActionAsync(provider, frame, () => provider.ReinspectSampleResultAsync(frame, targets)) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: provider.ReinspectSampleResultAsync(frame, targets) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Add("결과값 수기 입력", true, () => RunSampleResultActionAsync(provider, frame, () => EnterSampleResultAsync(provider, frame, targets, focus))) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunSampleResultActionAsync(provider, frame, () => EnterSampleResultAsync(provider, frame, targets, focus)) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnterSampleResultAsync(provider, frame, targets, focus) |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddJudge("OK") |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.Add(new Separator()) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Separator() |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HasSampleCopyValue(frame.Shots.GetValueOrDefault(SamplePointId(focus))) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.Shots.GetValueOrDefault(SamplePointId(focus)) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SamplePointId(focus) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Add("복사 기준 SHOT 지정", HasSampleCopyValue(frame.Shots.GetValueOrDefault(SamplePointId(focus))), () => { if (ReferenceEquals(frame, CurrentLoadedSampleResult()) && !_sampleResultPending) { _sampleCopyReference = focus; Refr… |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(frame, CurrentLoadedSampleResult()) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 122 | if | 조건에 따라 분기합니다: if (ReferenceEquals(frame, CurrentLoadedSampleResult()) && !_sampleResultPending) |
| 124 | assignment | 값을 대상에 대입합니다: _sampleCopyReference = focus |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMaps() |
| 127 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddCopy("기준 SHOT X값 복사", ENSampleResultCopyAxes.X) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddCopy("기준 SHOT Y값 복사", ENSampleResultCopyAxes.Y) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddCopy("기준 SHOT X/Y/결과값 복사", ENSampleResultCopyAxes.XY) |
| 132 | return | 호출자에게 값 또는 제어를 반환합니다: return menu; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildSampleResultOperationMenu"]
 N0["L85 if"]
 M -->|포함| N0
 N1["L90 if"]
 M -->|포함| N1
 N2["L94 if"]
 M -->|포함| N2
 N3["L105 if"]
 M -->|포함| N3
 N4["L122 if"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Add` · L134–143

[Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:134–143](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L134-L143)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Add(string, bool, System.Func<System.Threading.Tasks.Task>) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:144:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| title | string | None | False /  |
| enabled | bool | None | False /  |
| command | System.Func<System.Threading.Tasks.Task> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:109–113](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L109-L113) | Add | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:114–115](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L114-L115) | Add | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:116–117](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L116-L117) | Add | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:120–128](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L120-L128) | Add | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:150–159](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L150-L159) | Add | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:167–173](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L167-L173) | Add | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 136 | new MenuItem | unresolved | None |
| 137 | item.SetResourceReference | unresolved | None |
| 140 | command | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task System.Func<System.Threading.Tasks.Task>.Invoke() |
| 142 | menu.Items.Add | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 136 | assignment | 값을 대상에 대입합니다: Header = title |
| 136 | assignment | 값을 대상에 대입합니다: IsEnabled = enabled |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new MenuItem { Header = title, IsEnabled = enabled } |
| 136 | local-declaration | 지역 변수를 선언합니다: var item = new MenuItem { Header = title, IsEnabled = enabled }; |
| 136 | variable-initializer | 변수의 초기값을 지정합니다: item = new MenuItem { Header = title, IsEnabled = enabled } |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.SetResourceReference(ForegroundProperty, "TextPrimaryBrush") |
| 138 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: item.Click += async (_, _) => { if (item.IsEnabled) await command(); } |
| 140 | await | 비동기 완료를 기다립니다: await command() |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command() |
| 140 | if | 조건에 따라 분기합니다: if (item.IsEnabled) |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.Add(item) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Add"]
 N0["L140 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `AddCopy` · L145–160

[Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:145–160](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L145-L160)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void AddCopy(string, Drilling.UI.Views.ENSampleResultCopyAxes) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:144:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| title | string | None | False /  |
| axes | Drilling.UI.Views.ENSampleResultCopyAxes | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:129–129](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L129-L129) | AddCopy | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:130–130](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L130-L130) | AddCopy | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:131–131](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L131-L131) | AddCopy | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 147 | copyTargets.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId>.All<Drilling.UI.Views.CSampleReviewPointId>(System.Func<Drilling.UI.Views.CSampleReviewPointId, bool>) |
| 148 | CManualInspectionUiPoint.Finite | resolved | bool Drilling.UI.Views.CManualInspectionUiPoint.Finite(double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:125 |
| 150 | Add | resolved | void Add(string, bool, System.Func<System.Threading.Tasks.Task>) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:134 |
| 150 | RunSampleResultActionAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.RunSampleResultActionAsync(Drilling.UI.Views.ISampleInspectionPreviewProvider, Drilling.UI.Views.CSampleReviewResultFrame, System.Func<System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?>>) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:201 |
| 155 | CRecipeConfirmDialog.ShowConfirmation | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 156 | SampleResultShotLabel | resolved | string Drilling.UI.Views.CManualInspectionSampleView.SampleResultShotLabel(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:177 |
| 158 | provider.CopySampleResultAsync | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> Drilling.UI.Views.ISampleInspectionPreviewProvider.CopySampleResultAsync(Drilling.UI.Views.CSampleReviewResultFrame, Drilling.UI.Views.CSampleReviewPointId, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>, Drilling.UI.Views.ENSampleResultCopyAxes) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:142 |
| 158 | SamplePointId | resolved | Drilling.UI.Views.CSampleReviewPointId Drilling.UI.Views.CManualInspectionSampleView.SamplePointId(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1187 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: copyTargets.All(target => axes == ENSampleResultCopyAxes.XY &#124;&#124; CManualInspectionUiPoint.Finite(axes == ENSampleResultCopyAxes.X ? frame.Shots[target]?.YUm : frame.Shots[target]?.XUm)) |
| 147 | local-declaration | 지역 변수를 선언합니다: var enabled = reference is not null && copyTargets.Length > 0 && copyTargets.All(target => axes == ENSampleResultCopyAxes.XY &#124;&#124; CManualInspectionUiPoint.Finite(axes == ENSampleResultCopyAxes.X ? frame.Shots[target]?.YUm : frame.Sh |
| 147 | variable-initializer | 변수의 초기값을 지정합니다: enabled = reference is not null && copyTargets.Length > 0 && copyTargets.All(target => axes == ENSampleResultCopyAxes.XY &#124;&#124; CManualInspectionUiPoint.Finite(axes == ENSampleResultCopyAxes.X ? frame.Shots[target]?.YUm : frame.Shots[ |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionUiPoint.Finite(axes == ENSampleResultCopyAxes.X ? frame.Shots[target]?.YUm : frame.Shots[target]?.XUm) |
| 148 | conditional-expression | 조건에 따라 결과식을 선택합니다: axes == ENSampleResultCopyAxes.X ? frame.Shots[target]?.YUm : frame.Shots[target]?.XUm |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Add(title, enabled, () => RunSampleResultActionAsync(provider, frame, async () => { var copyDescription = axes == ENSampleResultCopyAxes.XY ? "X/Y 값과 판정(OK/NG)을 함께 복사합니다.\n원본 파일은 유지합니다." : "선택한 축의 값을 복사합니다.\n원본 파일과 대상 판정… |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunSampleResultActionAsync(provider, frame, async () => { var copyDescription = axes == ENSampleResultCopyAxes.XY ? "X/Y 값과 판정(OK/NG)을 함께 복사합니다.\n원본 파일은 유지합니다." : "선택한 축의 값을 복사합니다.\n원본 파일과 대상 판정은 유지합니다."; if (reference i… |
| 152 | conditional-expression | 조건에 따라 결과식을 선택합니다: axes == ENSampleResultCopyAxes.XY ? "X/Y 값과 판정(OK/NG)을 함께 복사합니다.\n원본 파일은 유지합니다." : "선택한 축의 값을 복사합니다.\n원본 파일과 대상 판정은 유지합니다." |
| 152 | local-declaration | 지역 변수를 선언합니다: var copyDescription = axes == ENSampleResultCopyAxes.XY ? "X/Y 값과 판정(OK/NG)을 함께 복사합니다.\n원본 파일은 유지합니다." : "선택한 축의 값을 복사합니다.\n원본 파일과 대상 판정은 유지합니다."; |
| 152 | variable-initializer | 변수의 초기값을 지정합니다: copyDescription = axes == ENSampleResultCopyAxes.XY ? "X/Y 값과 판정(OK/NG)을 함께 복사합니다.\n원본 파일은 유지합니다." : "선택한 축의 값을 복사합니다.\n원본 파일과 대상 판정은 유지합니다." |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowConfirmation(title, $"{SampleResultShotLabel(reference)} → 선택 SHOT {copyTargets.Length}개\n{copyDescription}", "복사") |
| 155 | if | 조건에 따라 분기합니다: if (reference is null &#124;&#124; !CRecipeConfirmDialog.ShowConfirmation(title, $"{SampleResultShotLabel(reference)} → 선택 SHOT {copyTargets.Length}개\n{copyDescription}", "복사")) |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SampleResultShotLabel(reference) |
| 157 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 158 | await | 비동기 완료를 기다립니다: await provider.CopySampleResultAsync(frame, SamplePointId(reference), copyTargets, axes) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: provider.CopySampleResultAsync(frame, SamplePointId(reference), copyTargets, axes) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SamplePointId(reference) |
| 158 | return | 호출자에게 값 또는 제어를 반환합니다: return await provider.CopySampleResultAsync(frame, SamplePointId(reference), copyTargets, axes); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AddCopy"]
 N0["L155 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `AddJudge` · L162–174

[Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:162–174](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L162-L174)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void AddJudge(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:144:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| judge | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:118–118](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L118-L118) | AddJudge | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 164 | targets.Where(id => frame.Shots[id]?.Judge != judge).ToArray | resolved | Drilling.UI.Views.CSampleReviewPointId[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId>.ToArray<Drilling.UI.Views.CSampleReviewPointId>() |
| 164 | targets.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId>.Where<Drilling.UI.Views.CSampleReviewPointId>(System.Func<Drilling.UI.Views.CSampleReviewPointId, bool>) |
| 165 | judgeTargets.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId>.All<Drilling.UI.Views.CSampleReviewPointId>(System.Func<Drilling.UI.Views.CSampleReviewPointId, bool>) |
| 165 | HasSampleCopyValue | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.HasSampleCopyValue(Drilling.UI.Views.CSampleReviewMeasurement?) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:180 |
| 167 | Add | resolved | void Add(string, bool, System.Func<System.Threading.Tasks.Task>) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:134 |
| 167 | RunSampleResultActionAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.RunSampleResultActionAsync(Drilling.UI.Views.ISampleInspectionPreviewProvider, Drilling.UI.Views.CSampleReviewResultFrame, System.Func<System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?>>) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:201 |
| 169 | CRecipeConfirmDialog.ShowConfirmation | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 172 | provider.SetSampleResultJudgeAsync | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> Drilling.UI.Views.ISampleInspectionPreviewProvider.SetSampleResultJudgeAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>, string) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:140 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Where(id => frame.Shots[id]?.Judge != judge).ToArray() |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Where(id => frame.Shots[id]?.Judge != judge) |
| 164 | local-declaration | 지역 변수를 선언합니다: var judgeTargets = targets.Where(id => frame.Shots[id]?.Judge != judge).ToArray(); |
| 164 | variable-initializer | 변수의 초기값을 지정합니다: judgeTargets = targets.Where(id => frame.Shots[id]?.Judge != judge).ToArray() |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: judgeTargets.All(id => HasSampleCopyValue(frame.Shots[id])) |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HasSampleCopyValue(frame.Shots[id]) |
| 165 | local-declaration | 지역 변수를 선언합니다: var enabled = judgeTargets.Length > 0 && (judge == "NG" &#124;&#124; judgeTargets.All(id => HasSampleCopyValue(frame.Shots[id]))); |
| 165 | variable-initializer | 변수의 초기값을 지정합니다: enabled = judgeTargets.Length > 0 && (judge == "NG" &#124;&#124; judgeTargets.All(id => HasSampleCopyValue(frame.Shots[id]))) |
| 166 | local-declaration | 지역 변수를 선언합니다: var title = $"결과 상태 {judge}로 변경"; |
| 166 | variable-initializer | 변수의 초기값을 지정합니다: title = $"결과 상태 {judge}로 변경" |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Add(title, enabled, () => RunSampleResultActionAsync(provider, frame, async () => { if (!CRecipeConfirmDialog.ShowConfirmation(title, $"선택 SHOT {judgeTargets.Length}개의 판정을 {judge}로 변경합니다. X/Y 값은 유지합니다.", "변경")) return nu… |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunSampleResultActionAsync(provider, frame, async () => { if (!CRecipeConfirmDialog.ShowConfirmation(title, $"선택 SHOT {judgeTargets.Length}개의 판정을 {judge}로 변경합니다. X/Y 값은 유지합니다.", "변경")) return null; return await provider.… |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowConfirmation(title, $"선택 SHOT {judgeTargets.Length}개의 판정을 {judge}로 변경합니다. X/Y 값은 유지합니다.", "변경") |
| 169 | if | 조건에 따라 분기합니다: if (!CRecipeConfirmDialog.ShowConfirmation(title, $"선택 SHOT {judgeTargets.Length}개의 판정을 {judge}로 변경합니다. X/Y 값은 유지합니다.", "변경")) |
| 171 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 172 | await | 비동기 완료를 기다립니다: await provider.SetSampleResultJudgeAsync(frame, judgeTargets, judge) |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: provider.SetSampleResultJudgeAsync(frame, judgeTargets, judge) |
| 172 | return | 호출자에게 값 또는 제어를 반환합니다: return await provider.SetSampleResultJudgeAsync(frame, judgeTargets, judge); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AddJudge"]
 N0["L169 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SampleResultShotLabel` · L177–178

[Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:177–178](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L177-L178)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionSampleView.SampleResultShotLabel(Drilling.UI.Views.CManualInspectionUiPoint) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:144:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.UI.Views.CManualInspectionUiPoint | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:104–104](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L104-L104) | SampleResultShotLabel | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:106–106](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L106-L106) | SampleResultShotLabel | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:156–156](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L156-L156) | SampleResultShotLabel | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:188–188](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L188-L188) | SampleResultShotLabel | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1468–1468](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1468-L1468) | SampleResultShotLabel | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 178 | CManualInspectionMapControl.MatrixShotName | resolved | string Drilling.UI.Views.CManualInspectionMapControl.MatrixShotName(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionMapControl.cs:1129 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionMapControl.MatrixShotName(point) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `HasSampleCopyValue` · L180–181

[Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:180–181](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L180-L181)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView.HasSampleCopyValue(Drilling.UI.Views.CSampleReviewMeasurement?) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:144:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| measurement | Drilling.UI.Views.CSampleReviewMeasurement? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L101-L101) | HasSampleCopyValue | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:120–120](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L120-L120) | HasSampleCopyValue | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:165–165](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L165-L165) | HasSampleCopyValue | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 181 | CManualInspectionUiPoint.Finite | resolved | bool Drilling.UI.Views.CManualInspectionUiPoint.Finite(double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:125 |
| 181 | CManualInspectionUiPoint.Finite | resolved | bool Drilling.UI.Views.CManualInspectionUiPoint.Finite(double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:125 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionUiPoint.Finite(measurement?.XUm) |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionUiPoint.Finite(measurement?.YUm) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EnterSampleResultAsync` · L183–199

[Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:183–199](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L183-L199)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?> Drilling.UI.Views.CManualInspectionSampleView.EnterSampleResultAsync(Drilling.UI.Views.ISampleInspectionPreviewProvider, Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>, Drilling.UI.Views.CManualInspectionUiPoint) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:144:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| provider | Drilling.UI.Views.ISampleInspectionPreviewProvider | None | False /  |
| frame | Drilling.UI.Views.CSampleReviewResultFrame | None | False /  |
| targets | System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId> | None | False /  |
| focus | Drilling.UI.Views.CManualInspectionUiPoint | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:117–117](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L117-L117) | EnterSampleResultAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 187 | frame.Shots.GetValueOrDefault | resolved | Drilling.UI.Views.CSampleReviewMeasurement? System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.GetValueOrDefault<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>(Drilling.UI.Views.CSampleReviewPointId) |
| 187 | SamplePointId | resolved | Drilling.UI.Views.CSampleReviewPointId Drilling.UI.Views.CManualInspectionSampleView.SamplePointId(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1187 |
| 188 | SampleResultShotLabel | resolved | string Drilling.UI.Views.CManualInspectionSampleView.SampleResultShotLabel(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:177 |
| 189 | new CValueInputDialog | resolved | Drilling.UI.Popup.CValueInputDialog.CValueInputDialog(string, string, string) · Drilling.UI/Popup/CValueInputDialog.xaml.cs:42 |
| 189 | FormatValue | resolved | string FormatValue(double?) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:197 |
| 189 | FormatValue | resolved | string FormatValue(double?) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:197 |
| 191 | Window.GetWindow | unresolved | None |
| 193 | dialog.ShowDialog | unresolved | None |
| 193 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 193 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1190 |
| 194 | provider.EditSampleResultAsync | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> Drilling.UI.Views.ISampleInspectionPreviewProvider.EditSampleResultAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>, double, double) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:138 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.Shots.GetValueOrDefault(SamplePointId(focus)) |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SamplePointId(focus) |
| 187 | conditional-expression | 조건에 따라 결과식을 선택합니다: targets.Count == 1 ? frame.Shots.GetValueOrDefault(SamplePointId(focus)) : null |
| 187 | local-declaration | 지역 변수를 선언합니다: var previous = targets.Count == 1 ? frame.Shots.GetValueOrDefault(SamplePointId(focus)) : null; |
| 187 | variable-initializer | 변수의 초기값을 지정합니다: previous = targets.Count == 1 ? frame.Shots.GetValueOrDefault(SamplePointId(focus)) : null |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SampleResultShotLabel(focus) |
| 188 | conditional-expression | 조건에 따라 결과식을 선택합니다: targets.Count == 1 ? SampleResultShotLabel(focus) : $"선택 SHOT {targets.Count:N0}개" |
| 188 | local-declaration | 지역 변수를 선언합니다: var prompt = targets.Count == 1 ? SampleResultShotLabel(focus) : $"선택 SHOT {targets.Count:N0}개"; |
| 188 | variable-initializer | 변수의 초기값을 지정합니다: prompt = targets.Count == 1 ? SampleResultShotLabel(focus) : $"선택 SHOT {targets.Count:N0}개" |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatValue(previous?.XUm) |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatValue(previous?.YUm) |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CValueInputDialog(prompt, FormatValue(previous?.XUm), FormatValue(previous?.YUm)) { Owner = Window.GetWindow(this) } |
| 189 | local-declaration | 지역 변수를 선언합니다: var dialog = new CValueInputDialog(prompt, FormatValue(previous?.XUm), FormatValue(previous?.YUm)) { Owner = Window.GetWindow(this) }; |
| 189 | variable-initializer | 변수의 초기값을 지정합니다: dialog = new CValueInputDialog(prompt, FormatValue(previous?.XUm), FormatValue(previous?.YUm)) { Owner = Window.GetWindow(this) } |
| 191 | assignment | 값을 대상에 대입합니다: Owner = Window.GetWindow(this) |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Window.GetWindow(this) |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dialog.ShowDialog() |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(frame, CurrentLoadedSampleResult()) |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 193 | conditional-expression | 조건에 따라 결과식을 선택합니다: dialog.ShowDialog() == true && ReferenceEquals(frame, CurrentLoadedSampleResult()) ? await provider.EditSampleResultAsync(frame, targets, dialog.XResultMm, dialog.YResultMm) : null |
| 193 | return | 호출자에게 값 또는 제어를 반환합니다: return dialog.ShowDialog() == true && ReferenceEquals(frame, CurrentLoadedSampleResult()) ? await provider.EditSampleResultAsync(frame, targets, dialog.XResultMm, dialog.YResultMm) : null; |
| 194 | await | 비동기 완료를 기다립니다: await provider.EditSampleResultAsync(frame, targets, dialog.XResultMm, dialog.YResultMm) |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: provider.EditSampleResultAsync(frame, targets, dialog.XResultMm, dialog.YResultMm) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `FormatValue` · L197–198

[Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:197–198](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L197-L198)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string FormatValue(double?) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:144:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| valueUm | double? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:189–189](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L189-L189) | FormatValue | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:189–189](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L189-L189) | FormatValue | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 198 | .ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString("0.######", CultureInfo.InvariantCulture) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunSampleResultActionAsync` · L201–245

[Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:201–245](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L201-L245)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.RunSampleResultActionAsync(Drilling.UI.Views.ISampleInspectionPreviewProvider, Drilling.UI.Views.CSampleReviewResultFrame, System.Func<System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?>>) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:144:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| provider | Drilling.UI.Views.ISampleInspectionPreviewProvider | None | False /  |
| frame | Drilling.UI.Views.CSampleReviewResultFrame | None | False /  |
| action | System.Func<System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?>> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:109–113](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L109-L113) | RunSampleResultActionAsync | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:114–115](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L114-L115) | RunSampleResultActionAsync | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:116–117](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L116-L117) | RunSampleResultActionAsync | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:150–159](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L150-L159) | RunSampleResultActionAsync | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:167–173](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L167-L173) | RunSampleResultActionAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 206 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 206 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 206 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1190 |
| 212 | ReadyForInspectionConfirmationAsync | resolved | System.Threading.Tasks.Task<bool> Drilling.UI.Views.CManualInspectionSampleView.ReadyForInspectionConfirmationAsync() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1068 |
| 212 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 213 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 213 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1190 |
| 214 | RefreshMapsCore | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMapsCore(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1289 |
| 215 | action | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?> System.Func<System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?>>.Invoke() |
| 216 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 217 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 217 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1190 |
| 219 | ClearSampleOffsetPreview | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ClearSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:104 |
| 225 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 225 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 225 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1190 |
| 227 | ClearSampleOffsetPreview | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ClearSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:104 |
| 230 | RefreshMapsCore | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMapsCore(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1289 |
| 232 | CRecipeConfirmDialog.ShowWarning | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 236 | CRecipeConfirmDialog.ShowWarning | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 240 | ClearLiveSampleOffsetPreview | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ClearLiveSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:115 |
| 243 | RefreshMaps | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1287 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 204 | if | 조건에 따라 분기합니다: if (_sampleResultPending &#124;&#124; _inspectionMode != ResultEditMode &#124;&#124; provider.IsSampleReviewActive &#124;&#124; _offsetCalculation is not null &#124;&#124; _offsetWriteBusy &#124;&#124; !ReferenceEquals(provider, InspectionPreviewProvider) &#124;&#124; !ReferenceEqual…) |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(provider, InspectionPreviewProvider) |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(frame, CurrentLoadedSampleResult()) |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 206 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 207 | assignment | 값을 대상에 대입합니다: _sampleResultPending = true |
| 208 | assignment | 값을 대상에 대입합니다: _offsetWritePreview = null |
| 209 | assignment | 값을 대상에 대입합니다: InspectionModeSelector.IsEnabled = false |
| 210 | try | 예외 처리 범위입니다: try |
| 212 | await | 비동기 완료를 기다립니다: await ReadyForInspectionConfirmationAsync() |
| 212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadyForInspectionConfirmationAsync() |
| 212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(provider, InspectionPreviewProvider) |
| 212 | if | 조건에 따라 분기합니다: if (!await ReadyForInspectionConfirmationAsync() &#124;&#124; !ReferenceEquals(provider, InspectionPreviewProvider) &#124;&#124; !ReferenceEquals(frame, CurrentLoadedSampleResult())) |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(frame, CurrentLoadedSampleResult()) |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 213 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMapsCore(resultOnly: true) |
| 215 | await | 비동기 완료를 기다립니다: await action() |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: action() |
| 215 | local-declaration | 지역 변수를 선언합니다: var revised = await action(); |
| 215 | variable-initializer | 변수의 초기값을 지정합니다: revised = await action() |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(provider, InspectionPreviewProvider) |
| 216 | if | 조건에 따라 분기합니다: if (revised is not null && IsLoaded && ReferenceEquals(provider, InspectionPreviewProvider) && ReferenceEquals(frame, CurrentLoadedSampleResult())) |
| 217 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(frame, CurrentLoadedSampleResult()) |
| 217 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearSampleOffsetPreview() |
| 220 | assignment | 값을 대상에 대입합니다: _loadedSampleResult = revised |
| 223 | catch | 지정 예외를 처리합니다: catch (CSampleReinspectionReloadException error) |
| 225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(provider, InspectionPreviewProvider) |
| 225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(frame, CurrentLoadedSampleResult()) |
| 225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 225 | if | 조건에 따라 분기합니다: if (ReferenceEquals(provider, InspectionPreviewProvider) && ReferenceEquals(frame, CurrentLoadedSampleResult())) |
| 227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearSampleOffsetPreview() |
| 228 | assignment | 값을 대상에 대입합니다: _loadedSampleResult = null |
| 229 | assignment | 값을 대상에 대입합니다: _sampleCopyReference = null |
| 230 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMapsCore(resultOnly: true) |
| 230 | if | 조건에 따라 분기합니다: if (IsLoaded) |
| 232 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowWarning("재검사 결과 다시 열기 실패", error.Message) |
| 232 | if | 조건에 따라 분기합니다: if (IsLoaded) |
| 234 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowWarning("검사 결과 작업", error.Message) |
| 238 | finally | 종료 정리 구간입니다: finally |
| 240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearLiveSampleOffsetPreview() |
| 241 | assignment | 값을 대상에 대입합니다: InspectionModeSelector.IsEnabled = true |
| 242 | assignment | 값을 대상에 대입합니다: _sampleResultPending = false |
| 243 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMaps() |
| 243 | if | 조건에 따라 분기합니다: if (IsLoaded) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunSampleResultActionAsync"]
 N0["L204 if"]
 M -->|포함| N0
 N1["L210 try"]
 M -->|포함| N1
 N2["L212 if"]
 N1 -->|포함| N2
 N3["L216 if"]
 N1 -->|포함| N3
 N4["L223 catch"]
 N1 -->|포함| N4
 N5["L225 if"]
 N4 -->|포함| N5
 N6["L230 if"]
 N5 -->|포함| N6
 N7["L232 if"]
 N4 -->|포함| N7
 N8["L234 catch"]
 N1 -->|포함| N8
 N9["L238 finally"]
 N1 -->|포함| N9
 N10["L243 if"]
 N9 -->|포함| N10
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
