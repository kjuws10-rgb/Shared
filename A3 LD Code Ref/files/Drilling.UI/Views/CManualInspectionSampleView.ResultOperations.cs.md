# Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9 |
| 원본 SHA256 | de0fd0342db865573caf5bc39715404dba8e667a95d769961a9fb279dfd39d5b |
| 파일 분류 | code |
| 원본 크기/행 | 8,036 bytes / 152 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/19c155e6cc7bcce62aed.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CManualInspectionSampleView | ClassDeclaration | 8–152 | CManualInspectionSampleView |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| _sampleCopyReference | FieldDeclaration | L10–10 | Drilling.UI.Views.CManualInspectionUiPoint? Drilling.UI.Views.CManualInspectionSampleView._sampleCopyReference |
| BuildSampleResultOperationMenu | MethodDeclaration | L12–99 | ContextMenu? Drilling.UI.Views.CManualInspectionSampleView.BuildSampleResultOperationMenu(System.Collections.Generic.IReadOnlyList<string>, string?) |
| Add | LocalFunctionStatement | L61–70 | void Add(string, bool, System.Func<System.Threading.Tasks.Task>) |
| AddCopy | LocalFunctionStatement | L72–84 | void AddCopy(string, Drilling.UI.Views.ENSampleResultCopyAxes) |
| AddJudge | LocalFunctionStatement | L86–98 | void AddJudge(string) |
| SampleResultShotLabel | MethodDeclaration | L101–102 | string Drilling.UI.Views.CManualInspectionSampleView.SampleResultShotLabel(Drilling.UI.Views.CManualInspectionUiPoint) |
| HasSampleCopyValue | MethodDeclaration | L104–105 | bool Drilling.UI.Views.CManualInspectionSampleView.HasSampleCopyValue(Drilling.UI.Views.CSampleReviewMeasurement?) |
| EnterSampleResultAsync | MethodDeclaration | L107–123 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?> Drilling.UI.Views.CManualInspectionSampleView.EnterSampleResultAsync(Drilling.UI.Views.ISampleInspectionPreviewProvider, Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>, Drilling.UI.Views.CManualInspectionUiPoint) |
| FormatValue | LocalFunctionStatement | L121–122 | string FormatValue(double?) |
| RunSampleResultActionAsync | MethodDeclaration | L125–151 | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.RunSampleResultActionAsync(Drilling.UI.Views.ISampleInspectionPreviewProvider, Drilling.UI.Views.CSampleReviewResultFrame, System.Func<System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?>>) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `_sampleCopyReference` · L10–10

[Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:10–10](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L10-L10)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiPoint? Drilling.UI.Views.CManualInspectionSampleView._sampleCopyReference |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiPoint? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:144:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildSampleResultOperationMenu` · L12–99

[Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:12–99](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L12-L99)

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
| 14 | CurrentSampleOffsetPreview | resolved | System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>? Drilling.UI.Views.CManualInspectionSampleView.CurrentSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:20 |
| 16 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1065 |
| 18 | keys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 19 | _snapshot.Points.Where(point => selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 19 | _snapshot.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 19 | selected.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 20 | frame.Shots.ContainsKey | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.ContainsKey(Drilling.UI.Views.CSampleReviewPointId) |
| 20 | SamplePointId | resolved | Drilling.UI.Views.CSampleReviewPointId Drilling.UI.Views.CManualInspectionSampleView.SamplePointId(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1062 |
| 22 | points.Select(SamplePointId).Distinct().ToArray | resolved | Drilling.UI.Views.CSampleReviewPointId[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId>.ToArray<Drilling.UI.Views.CSampleReviewPointId>() |
| 22 | points.Select(SamplePointId).Distinct | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId>.Distinct<Drilling.UI.Views.CSampleReviewPointId>() |
| 22 | points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CSampleReviewPointId>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CSampleReviewPointId>) |
| 23 | points.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiPoint? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.FirstOrDefault<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 26 | _snapshot.Points.FirstOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiPoint? System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.FirstOrDefault<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 27 | HasSampleCopyValue | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.HasSampleCopyValue(Drilling.UI.Views.CSampleReviewMeasurement?) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:104 |
| 27 | frame.Shots.GetValueOrDefault | resolved | Drilling.UI.Views.CSampleReviewMeasurement? System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.GetValueOrDefault<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>(Drilling.UI.Views.CSampleReviewPointId) |
| 27 | SamplePointId | resolved | Drilling.UI.Views.CSampleReviewPointId Drilling.UI.Views.CManualInspectionSampleView.SamplePointId(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1062 |
| 28 | points.Where(point => point.Key != reference?.Key).Select(SamplePointId).Distinct().ToArray | resolved | Drilling.UI.Views.CSampleReviewPointId[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId>.ToArray<Drilling.UI.Views.CSampleReviewPointId>() |
| 28 | points.Where(point => point.Key != reference?.Key).Select(SamplePointId).Distinct | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId>.Distinct<Drilling.UI.Views.CSampleReviewPointId>() |
| 28 | points.Where(point => point.Key != reference?.Key).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CSampleReviewPointId>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CSampleReviewPointId>) |
| 28 | points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 29 | CManualInspectionDrawing.CreateContextMenu | candidate | OverloadResolutionFailure |
| 30 | SampleResultShotLabel | resolved | string Drilling.UI.Views.CManualInspectionSampleView.SampleResultShotLabel(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:101 |
| 32 | SampleResultShotLabel | resolved | string Drilling.UI.Views.CManualInspectionSampleView.SampleResultShotLabel(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:101 |
| 33 | menu.Items.Add | unresolved | None |
| 33 | new MenuItem | unresolved | None |
| 34 | menu.Items.Add | unresolved | None |
| 34 | new Separator | unresolved | None |
| 35 | Add | resolved | void Add(string, bool, System.Func<System.Threading.Tasks.Task>) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:61 |
| 35 | RunSampleResultActionAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.RunSampleResultActionAsync(Drilling.UI.Views.ISampleInspectionPreviewProvider, Drilling.UI.Views.CSampleReviewResultFrame, System.Func<System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?>>) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:125 |
| 37 | provider.MoveSampleResultShotAsync | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task Drilling.UI.Views.ISampleInspectionPreviewProvider.MoveSampleResultShotAsync(Drilling.UI.Views.CSampleReviewResultFrame, Drilling.UI.Views.CSampleReviewPointId) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:128 |
| 37 | SamplePointId | resolved | Drilling.UI.Views.CSampleReviewPointId Drilling.UI.Views.CManualInspectionSampleView.SamplePointId(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1062 |
| 40 | Add | resolved | void Add(string, bool, System.Func<System.Threading.Tasks.Task>) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:61 |
| 40 | RunSampleResultActionAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.RunSampleResultActionAsync(Drilling.UI.Views.ISampleInspectionPreviewProvider, Drilling.UI.Views.CSampleReviewResultFrame, System.Func<System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?>>) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:125 |
| 41 | provider.ReinspectSampleResultAsync | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?> Drilling.UI.Views.ISampleInspectionPreviewProvider.ReinspectSampleResultAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:129 |
| 42 | Add | resolved | void Add(string, bool, System.Func<System.Threading.Tasks.Task>) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:61 |
| 42 | RunSampleResultActionAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.RunSampleResultActionAsync(Drilling.UI.Views.ISampleInspectionPreviewProvider, Drilling.UI.Views.CSampleReviewResultFrame, System.Func<System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?>>) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:125 |
| 43 | EnterSampleResultAsync | resolved | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?> Drilling.UI.Views.CManualInspectionSampleView.EnterSampleResultAsync(Drilling.UI.Views.ISampleInspectionPreviewProvider, Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>, Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:107 |
| 44 | AddJudge | resolved | void AddJudge(string) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:86 |
| 45 | AddJudge | resolved | void AddJudge(string) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:86 |
| 46 | menu.Items.Add | unresolved | None |
| 46 | new Separator | unresolved | None |
| 47 | Add | resolved | void Add(string, bool, System.Func<System.Threading.Tasks.Task>) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:61 |
| 47 | HasSampleCopyValue | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.HasSampleCopyValue(Drilling.UI.Views.CSampleReviewMeasurement?) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:104 |
| 47 | frame.Shots.GetValueOrDefault | resolved | Drilling.UI.Views.CSampleReviewMeasurement? System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.GetValueOrDefault<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>(Drilling.UI.Views.CSampleReviewPointId) |
| 47 | SamplePointId | resolved | Drilling.UI.Views.CSampleReviewPointId Drilling.UI.Views.CManualInspectionSampleView.SamplePointId(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1062 |
| 49 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 49 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1065 |
| 52 | RefreshMaps | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1148 |
| 56 | AddCopy | resolved | void AddCopy(string, Drilling.UI.Views.ENSampleResultCopyAxes) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:72 |
| 57 | AddCopy | resolved | void AddCopy(string, Drilling.UI.Views.ENSampleResultCopyAxes) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:72 |
| 58 | AddCopy | resolved | void AddCopy(string, Drilling.UI.Views.ENSampleResultCopyAxes) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:72 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentSampleOffsetPreview() |
| 14 | if | 조건에 따라 분기합니다: if (_inspectionMode != ResultEditMode &#124;&#124; _sampleResultPending &#124;&#124; _offsetCalculation is not null &#124;&#124; CurrentSampleOffsetPreview() is not null &#124;&#124; InspectionPreviewProvider is not { IsSampleReviewActive: false } provider &#124;&#124; Curr…) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 16 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.ToHashSet(StringComparer.Ordinal) |
| 18 | local-declaration | 지역 변수를 선언합니다: var selected = keys.ToHashSet(StringComparer.Ordinal); |
| 18 | variable-initializer | 변수의 초기값을 지정합니다: selected = keys.ToHashSet(StringComparer.Ordinal) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.Contains(point.Key) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(point => selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))).ToArray() |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.Where(point => selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))) |
| 19 | local-declaration | 지역 변수를 선언합니다: var points = _snapshot.Points.Where(point => selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))).ToArray(); |
| 19 | variable-initializer | 변수의 초기값을 지정합니다: points = _snapshot.Points.Where(point => selected.Contains(point.Key) && !point.IsMasked && frame.Shots.ContainsKey(SamplePointId(point))).ToArray() |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.Shots.ContainsKey(SamplePointId(point)) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SamplePointId(point) |
| 21 | if | 조건에 따라 분기합니다: if (points.Length == 0) |
| 21 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(SamplePointId).Distinct().ToArray() |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(SamplePointId).Distinct() |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(SamplePointId) |
| 22 | local-declaration | 지역 변수를 선언합니다: var targets = points.Select(SamplePointId).Distinct().ToArray(); |
| 22 | variable-initializer | 변수의 초기값을 지정합니다: targets = points.Select(SamplePointId).Distinct().ToArray() |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.FirstOrDefault(point => point.Key == focusKey) |
| 23 | local-declaration | 지역 변수를 선언합니다: var focus = points.FirstOrDefault(point => point.Key == focusKey) ?? points[0]; |
| 23 | variable-initializer | 변수의 초기값을 지정합니다: focus = points.FirstOrDefault(point => point.Key == focusKey) ?? points[0] |
| 24 | local-declaration | 지역 변수를 선언합니다: var referenceKey = _sampleCopyReference?.Key; |
| 24 | variable-initializer | 변수의 초기값을 지정합니다: referenceKey = _sampleCopyReference?.Key |
| 25 | conditional-expression | 조건에 따라 결과식을 선택합니다: referenceKey is null ? null : _snapshot.Points.FirstOrDefault(point => point.Key == referenceKey && !point.IsMasked && HasSampleCopyValue(frame.Shots.GetValueOrDefault(SamplePointId(point)))) |
| 25 | local-declaration | 지역 변수를 선언합니다: var reference = referenceKey is null ? null : _snapshot.Points.FirstOrDefault(point => point.Key == referenceKey && !point.IsMasked && HasSampleCopyValue(frame.Shots.GetValueOrDefault(SamplePointId(point)))); |
| 25 | variable-initializer | 변수의 초기값을 지정합니다: reference = referenceKey is null ? null : _snapshot.Points.FirstOrDefault(point => point.Key == referenceKey && !point.IsMasked && HasSampleCopyValue(frame.Shots.GetValueOrDefault(SamplePointId(point)))) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _snapshot.Points.FirstOrDefault(point => point.Key == referenceKey && !point.IsMasked && HasSampleCopyValue(frame.Shots.GetValueOrDefault(SamplePointId(point)))) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HasSampleCopyValue(frame.Shots.GetValueOrDefault(SamplePointId(point))) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.Shots.GetValueOrDefault(SamplePointId(point)) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SamplePointId(point) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Where(point => point.Key != reference?.Key).Select(SamplePointId).Distinct().ToArray() |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Where(point => point.Key != reference?.Key).Select(SamplePointId).Distinct() |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Where(point => point.Key != reference?.Key).Select(SamplePointId) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Where(point => point.Key != reference?.Key) |
| 28 | local-declaration | 지역 변수를 선언합니다: var copyTargets = points.Where(point => point.Key != reference?.Key).Select(SamplePointId).Distinct().ToArray(); |
| 28 | variable-initializer | 변수의 초기값을 지정합니다: copyTargets = points.Where(point => point.Key != reference?.Key).Select(SamplePointId).Distinct().ToArray() |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.CreateContextMenu(ResultMap) |
| 29 | local-declaration | 지역 변수를 선언합니다: var menu = CManualInspectionDrawing.CreateContextMenu(ResultMap); |
| 29 | variable-initializer | 변수의 초기값을 지정합니다: menu = CManualInspectionDrawing.CreateContextMenu(ResultMap) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SampleResultShotLabel(focus) |
| 30 | local-declaration | 지역 변수를 선언합니다: var heading = $"선택 {points.Length}점 · {SampleResultShotLabel(focus)}"; |
| 30 | variable-initializer | 변수의 초기값을 지정합니다: heading = $"선택 {points.Length}점 · {SampleResultShotLabel(focus)}" |
| 31 | if | 조건에 따라 분기합니다: if (reference is not null) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SampleResultShotLabel(reference) |
| 32 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: heading += $"\n복사 기준 · {SampleResultShotLabel(reference)}" |
| 33 | assignment | 값을 대상에 대입합니다: Header = heading |
| 33 | assignment | 값을 대상에 대입합니다: IsEnabled = false |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.Add(new MenuItem { Header = heading, IsEnabled = false }) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new MenuItem { Header = heading, IsEnabled = false } |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.Add(new Separator()) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Separator() |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Add("이동만", points.Length == 1, () => RunSampleResultActionAsync(provider, frame, async () => { await provider.MoveSampleResultShotAsync(frame, SamplePointId(focus)); return null; })) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunSampleResultActionAsync(provider, frame, async () => { await provider.MoveSampleResultShotAsync(frame, SamplePointId(focus)); return null; }) |
| 37 | await | 비동기 완료를 기다립니다: await provider.MoveSampleResultShotAsync(frame, SamplePointId(focus)) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: provider.MoveSampleResultShotAsync(frame, SamplePointId(focus)) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SamplePointId(focus) |
| 38 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Add("이동 후 검사", true, () => RunSampleResultActionAsync(provider, frame, () => provider.ReinspectSampleResultAsync(frame, targets))) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunSampleResultActionAsync(provider, frame, () => provider.ReinspectSampleResultAsync(frame, targets)) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: provider.ReinspectSampleResultAsync(frame, targets) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Add("결과값 수기 입력", true, () => RunSampleResultActionAsync(provider, frame, () => EnterSampleResultAsync(provider, frame, targets, focus))) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunSampleResultActionAsync(provider, frame, () => EnterSampleResultAsync(provider, frame, targets, focus)) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnterSampleResultAsync(provider, frame, targets, focus) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddJudge("NG") |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddJudge("OK") |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.Add(new Separator()) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Separator() |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HasSampleCopyValue(frame.Shots.GetValueOrDefault(SamplePointId(focus))) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.Shots.GetValueOrDefault(SamplePointId(focus)) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SamplePointId(focus) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Add("복사 기준 SHOT 지정", HasSampleCopyValue(frame.Shots.GetValueOrDefault(SamplePointId(focus))), () => { if (ReferenceEquals(frame, CurrentLoadedSampleResult()) && !_sampleResultPending) { _sampleCopyReference = focus; Refr… |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(frame, CurrentLoadedSampleResult()) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 49 | if | 조건에 따라 분기합니다: if (ReferenceEquals(frame, CurrentLoadedSampleResult()) && !_sampleResultPending) |
| 51 | assignment | 값을 대상에 대입합니다: _sampleCopyReference = focus |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMaps() |
| 54 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddCopy("기준 SHOT X값 복사", ENSampleResultCopyAxes.X) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddCopy("기준 SHOT Y값 복사", ENSampleResultCopyAxes.Y) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddCopy("기준 SHOT X/Y값 복사", ENSampleResultCopyAxes.XY) |
| 59 | return | 호출자에게 값 또는 제어를 반환합니다: return menu; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildSampleResultOperationMenu"]
 N0["L14 if"]
 M -->|포함| N0
 N1["L21 if"]
 M -->|포함| N1
 N2["L31 if"]
 M -->|포함| N2
 N3["L49 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Add` · L61–70

[Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:61–70](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L61-L70)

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
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:35–39](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L35-L39) | Add | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:40–41](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L40-L41) | Add | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:42–43](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L42-L43) | Add | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:47–55](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L47-L55) | Add | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:77–83](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L77-L83) | Add | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:91–97](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L91-L97) | Add | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 63 | new MenuItem | unresolved | None |
| 64 | item.SetResourceReference | unresolved | None |
| 67 | command | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task System.Func<System.Threading.Tasks.Task>.Invoke() |
| 69 | menu.Items.Add | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 63 | assignment | 값을 대상에 대입합니다: Header = title |
| 63 | assignment | 값을 대상에 대입합니다: IsEnabled = enabled |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new MenuItem { Header = title, IsEnabled = enabled } |
| 63 | local-declaration | 지역 변수를 선언합니다: var item = new MenuItem { Header = title, IsEnabled = enabled }; |
| 63 | variable-initializer | 변수의 초기값을 지정합니다: item = new MenuItem { Header = title, IsEnabled = enabled } |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.SetResourceReference(ForegroundProperty, "TextPrimaryBrush") |
| 65 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: item.Click += async (_, _) => { if (item.IsEnabled) await command(); } |
| 67 | await | 비동기 완료를 기다립니다: await command() |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command() |
| 67 | if | 조건에 따라 분기합니다: if (item.IsEnabled) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.Add(item) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Add"]
 N0["L67 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `AddCopy` · L72–84

[Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:72–84](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L72-L84)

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
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:56–56](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L56-L56) | AddCopy | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:57–57](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L57-L57) | AddCopy | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L58-L58) | AddCopy | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 74 | copyTargets.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId>.All<Drilling.UI.Views.CSampleReviewPointId>(System.Func<Drilling.UI.Views.CSampleReviewPointId, bool>) |
| 75 | CManualInspectionUiPoint.Finite | resolved | bool Drilling.UI.Views.CManualInspectionUiPoint.Finite(double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:123 |
| 77 | Add | resolved | void Add(string, bool, System.Func<System.Threading.Tasks.Task>) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:61 |
| 77 | RunSampleResultActionAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.RunSampleResultActionAsync(Drilling.UI.Views.ISampleInspectionPreviewProvider, Drilling.UI.Views.CSampleReviewResultFrame, System.Func<System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?>>) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:125 |
| 79 | CRecipeConfirmDialog.ShowConfirmation | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | SampleResultShotLabel | resolved | string Drilling.UI.Views.CManualInspectionSampleView.SampleResultShotLabel(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:101 |
| 82 | provider.CopySampleResultAsync | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> Drilling.UI.Views.ISampleInspectionPreviewProvider.CopySampleResultAsync(Drilling.UI.Views.CSampleReviewResultFrame, Drilling.UI.Views.CSampleReviewPointId, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>, Drilling.UI.Views.ENSampleResultCopyAxes) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:126 |
| 82 | SamplePointId | resolved | Drilling.UI.Views.CSampleReviewPointId Drilling.UI.Views.CManualInspectionSampleView.SamplePointId(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1062 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: copyTargets.All(target => axes == ENSampleResultCopyAxes.XY &#124;&#124; CManualInspectionUiPoint.Finite(axes == ENSampleResultCopyAxes.X ? frame.Shots[target]?.YUm : frame.Shots[target]?.XUm)) |
| 74 | local-declaration | 지역 변수를 선언합니다: var enabled = reference is not null && copyTargets.Length > 0 && copyTargets.All(target => axes == ENSampleResultCopyAxes.XY &#124;&#124; CManualInspectionUiPoint.Finite(axes == ENSampleResultCopyAxes.X ? frame.Shots[target]?.YUm : frame.Sh |
| 74 | variable-initializer | 변수의 초기값을 지정합니다: enabled = reference is not null && copyTargets.Length > 0 && copyTargets.All(target => axes == ENSampleResultCopyAxes.XY &#124;&#124; CManualInspectionUiPoint.Finite(axes == ENSampleResultCopyAxes.X ? frame.Shots[target]?.YUm : frame.Shots[ |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionUiPoint.Finite(axes == ENSampleResultCopyAxes.X ? frame.Shots[target]?.YUm : frame.Shots[target]?.XUm) |
| 75 | conditional-expression | 조건에 따라 결과식을 선택합니다: axes == ENSampleResultCopyAxes.X ? frame.Shots[target]?.YUm : frame.Shots[target]?.XUm |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Add(title, enabled, () => RunSampleResultActionAsync(provider, frame, async () => { if (reference is null &#124;&#124; !CRecipeConfirmDialog.ShowConfirmation(title, $"{SampleResultShotLabel(reference)}의 값을 선택 SHOT {copyTargets.Len… |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunSampleResultActionAsync(provider, frame, async () => { if (reference is null &#124;&#124; !CRecipeConfirmDialog.ShowConfirmation(title, $"{SampleResultShotLabel(reference)}의 값을 선택 SHOT {copyTargets.Length}개에 복사합니다.\n원본 파일과 대상 판… |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowConfirmation(title, $"{SampleResultShotLabel(reference)}의 값을 선택 SHOT {copyTargets.Length}개에 복사합니다.\n원본 파일과 대상 판정은 유지합니다.", "복사") |
| 79 | if | 조건에 따라 분기합니다: if (reference is null &#124;&#124; !CRecipeConfirmDialog.ShowConfirmation(title, $"{SampleResultShotLabel(reference)}의 값을 선택 SHOT {copyTargets.Length}개에 복사합니다.\n원본 파일과 대상 판정은 유지합니다.", "복사")) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SampleResultShotLabel(reference) |
| 81 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 82 | await | 비동기 완료를 기다립니다: await provider.CopySampleResultAsync(frame, SamplePointId(reference), copyTargets, axes) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: provider.CopySampleResultAsync(frame, SamplePointId(reference), copyTargets, axes) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SamplePointId(reference) |
| 82 | return | 호출자에게 값 또는 제어를 반환합니다: return await provider.CopySampleResultAsync(frame, SamplePointId(reference), copyTargets, axes); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AddCopy"]
 N0["L79 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `AddJudge` · L86–98

[Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:86–98](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L86-L98)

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
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L44-L44) | AddJudge | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:45–45](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L45-L45) | AddJudge | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 88 | targets.Where(id => frame.Shots[id]?.Judge != judge).ToArray | resolved | Drilling.UI.Views.CSampleReviewPointId[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId>.ToArray<Drilling.UI.Views.CSampleReviewPointId>() |
| 88 | targets.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId>.Where<Drilling.UI.Views.CSampleReviewPointId>(System.Func<Drilling.UI.Views.CSampleReviewPointId, bool>) |
| 89 | judgeTargets.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleReviewPointId>.All<Drilling.UI.Views.CSampleReviewPointId>(System.Func<Drilling.UI.Views.CSampleReviewPointId, bool>) |
| 89 | HasSampleCopyValue | resolved | bool Drilling.UI.Views.CManualInspectionSampleView.HasSampleCopyValue(Drilling.UI.Views.CSampleReviewMeasurement?) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:104 |
| 91 | Add | resolved | void Add(string, bool, System.Func<System.Threading.Tasks.Task>) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:61 |
| 91 | RunSampleResultActionAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.RunSampleResultActionAsync(Drilling.UI.Views.ISampleInspectionPreviewProvider, Drilling.UI.Views.CSampleReviewResultFrame, System.Func<System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?>>) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:125 |
| 93 | CRecipeConfirmDialog.ShowConfirmation | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | provider.SetSampleResultJudgeAsync | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> Drilling.UI.Views.ISampleInspectionPreviewProvider.SetSampleResultJudgeAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>, string) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:124 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Where(id => frame.Shots[id]?.Judge != judge).ToArray() |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Where(id => frame.Shots[id]?.Judge != judge) |
| 88 | local-declaration | 지역 변수를 선언합니다: var judgeTargets = targets.Where(id => frame.Shots[id]?.Judge != judge).ToArray(); |
| 88 | variable-initializer | 변수의 초기값을 지정합니다: judgeTargets = targets.Where(id => frame.Shots[id]?.Judge != judge).ToArray() |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: judgeTargets.All(id => HasSampleCopyValue(frame.Shots[id])) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HasSampleCopyValue(frame.Shots[id]) |
| 89 | local-declaration | 지역 변수를 선언합니다: var enabled = judgeTargets.Length > 0 && (judge == "NG" &#124;&#124; judgeTargets.All(id => HasSampleCopyValue(frame.Shots[id]))); |
| 89 | variable-initializer | 변수의 초기값을 지정합니다: enabled = judgeTargets.Length > 0 && (judge == "NG" &#124;&#124; judgeTargets.All(id => HasSampleCopyValue(frame.Shots[id]))) |
| 90 | local-declaration | 지역 변수를 선언합니다: var title = $"결과 상태 {judge}로 변경"; |
| 90 | variable-initializer | 변수의 초기값을 지정합니다: title = $"결과 상태 {judge}로 변경" |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Add(title, enabled, () => RunSampleResultActionAsync(provider, frame, async () => { if (!CRecipeConfirmDialog.ShowConfirmation(title, $"선택 SHOT {judgeTargets.Length}개의 판정을 {judge}로 변경합니다. X/Y 값은 유지합니다.", "변경")) return nu… |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunSampleResultActionAsync(provider, frame, async () => { if (!CRecipeConfirmDialog.ShowConfirmation(title, $"선택 SHOT {judgeTargets.Length}개의 판정을 {judge}로 변경합니다. X/Y 값은 유지합니다.", "변경")) return null; return await provider.… |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowConfirmation(title, $"선택 SHOT {judgeTargets.Length}개의 판정을 {judge}로 변경합니다. X/Y 값은 유지합니다.", "변경") |
| 93 | if | 조건에 따라 분기합니다: if (!CRecipeConfirmDialog.ShowConfirmation(title, $"선택 SHOT {judgeTargets.Length}개의 판정을 {judge}로 변경합니다. X/Y 값은 유지합니다.", "변경")) |
| 95 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 96 | await | 비동기 완료를 기다립니다: await provider.SetSampleResultJudgeAsync(frame, judgeTargets, judge) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: provider.SetSampleResultJudgeAsync(frame, judgeTargets, judge) |
| 96 | return | 호출자에게 값 또는 제어를 반환합니다: return await provider.SetSampleResultJudgeAsync(frame, judgeTargets, judge); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AddJudge"]
 N0["L93 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SampleResultShotLabel` · L101–102

[Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:101–102](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L101-L102)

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
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L30-L30) | SampleResultShotLabel | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:32–32](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L32-L32) | SampleResultShotLabel | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L80-L80) | SampleResultShotLabel | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:112–112](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L112-L112) | SampleResultShotLabel | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1312–1312](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1312-L1312) | SampleResultShotLabel | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 102 | CManualInspectionMapControl.MatrixShotName | resolved | string Drilling.UI.Views.CManualInspectionMapControl.MatrixShotName(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionMapControl.cs:1077 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionMapControl.MatrixShotName(point) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `HasSampleCopyValue` · L104–105

[Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:104–105](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L104-L105)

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
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:27–27](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L27-L27) | HasSampleCopyValue | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:47–47](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L47-L47) | HasSampleCopyValue | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:89–89](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L89-L89) | HasSampleCopyValue | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 105 | CManualInspectionUiPoint.Finite | resolved | bool Drilling.UI.Views.CManualInspectionUiPoint.Finite(double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:123 |
| 105 | CManualInspectionUiPoint.Finite | resolved | bool Drilling.UI.Views.CManualInspectionUiPoint.Finite(double?) · Drilling.UI/Views/CManualInspectionUiContract.cs:123 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionUiPoint.Finite(measurement?.XUm) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionUiPoint.Finite(measurement?.YUm) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EnterSampleResultAsync` · L107–123

[Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:107–123](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L107-L123)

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
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:43–43](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L43-L43) | EnterSampleResultAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 111 | frame.Shots.GetValueOrDefault | resolved | Drilling.UI.Views.CSampleReviewMeasurement? System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>.GetValueOrDefault<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>(Drilling.UI.Views.CSampleReviewPointId) |
| 111 | SamplePointId | resolved | Drilling.UI.Views.CSampleReviewPointId Drilling.UI.Views.CManualInspectionSampleView.SamplePointId(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1062 |
| 112 | SampleResultShotLabel | resolved | string Drilling.UI.Views.CManualInspectionSampleView.SampleResultShotLabel(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:101 |
| 113 | new CValueInputDialog | resolved | Drilling.UI.Popup.CValueInputDialog.CValueInputDialog(string, string, string) · Drilling.UI/Popup/CValueInputDialog.xaml.cs:36 |
| 113 | FormatValue | resolved | string FormatValue(double?) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:121 |
| 113 | FormatValue | resolved | string FormatValue(double?) · Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:121 |
| 115 | Window.GetWindow | unresolved | None |
| 117 | dialog.ShowDialog | unresolved | None |
| 117 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 117 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1065 |
| 118 | provider.EditSampleResultAsync | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame> Drilling.UI.Views.ISampleInspectionPreviewProvider.EditSampleResultAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyCollection<Drilling.UI.Views.CSampleReviewPointId>, double, double) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:122 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.Shots.GetValueOrDefault(SamplePointId(focus)) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SamplePointId(focus) |
| 111 | conditional-expression | 조건에 따라 결과식을 선택합니다: targets.Count == 1 ? frame.Shots.GetValueOrDefault(SamplePointId(focus)) : null |
| 111 | local-declaration | 지역 변수를 선언합니다: var previous = targets.Count == 1 ? frame.Shots.GetValueOrDefault(SamplePointId(focus)) : null; |
| 111 | variable-initializer | 변수의 초기값을 지정합니다: previous = targets.Count == 1 ? frame.Shots.GetValueOrDefault(SamplePointId(focus)) : null |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SampleResultShotLabel(focus) |
| 112 | conditional-expression | 조건에 따라 결과식을 선택합니다: targets.Count == 1 ? SampleResultShotLabel(focus) : $"선택 SHOT {targets.Count:N0}개" |
| 112 | local-declaration | 지역 변수를 선언합니다: var prompt = targets.Count == 1 ? SampleResultShotLabel(focus) : $"선택 SHOT {targets.Count:N0}개"; |
| 112 | variable-initializer | 변수의 초기값을 지정합니다: prompt = targets.Count == 1 ? SampleResultShotLabel(focus) : $"선택 SHOT {targets.Count:N0}개" |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatValue(previous?.XUm) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatValue(previous?.YUm) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CValueInputDialog(prompt, FormatValue(previous?.XUm), FormatValue(previous?.YUm)) { Owner = Window.GetWindow(this) } |
| 113 | local-declaration | 지역 변수를 선언합니다: var dialog = new CValueInputDialog(prompt, FormatValue(previous?.XUm), FormatValue(previous?.YUm)) { Owner = Window.GetWindow(this) }; |
| 113 | variable-initializer | 변수의 초기값을 지정합니다: dialog = new CValueInputDialog(prompt, FormatValue(previous?.XUm), FormatValue(previous?.YUm)) { Owner = Window.GetWindow(this) } |
| 115 | assignment | 값을 대상에 대입합니다: Owner = Window.GetWindow(this) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Window.GetWindow(this) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dialog.ShowDialog() |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(frame, CurrentLoadedSampleResult()) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 117 | conditional-expression | 조건에 따라 결과식을 선택합니다: dialog.ShowDialog() == true && ReferenceEquals(frame, CurrentLoadedSampleResult()) ? await provider.EditSampleResultAsync(frame, targets, dialog.XResultMm, dialog.YResultMm) : null |
| 117 | return | 호출자에게 값 또는 제어를 반환합니다: return dialog.ShowDialog() == true && ReferenceEquals(frame, CurrentLoadedSampleResult()) ? await provider.EditSampleResultAsync(frame, targets, dialog.XResultMm, dialog.YResultMm) : null; |
| 118 | await | 비동기 완료를 기다립니다: await provider.EditSampleResultAsync(frame, targets, dialog.XResultMm, dialog.YResultMm) |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: provider.EditSampleResultAsync(frame, targets, dialog.XResultMm, dialog.YResultMm) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `FormatValue` · L121–122

[Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:121–122](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L121-L122)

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
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:113–113](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L113-L113) | FormatValue | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:113–113](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L113-L113) | FormatValue | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 122 | .ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString("0.######", CultureInfo.InvariantCulture) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunSampleResultActionAsync` · L125–151

[Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:125–151](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L125-L151)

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
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:35–39](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L35-L39) | RunSampleResultActionAsync | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:40–41](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L40-L41) | RunSampleResultActionAsync | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:42–43](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L42-L43) | RunSampleResultActionAsync | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:77–83](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L77-L83) | RunSampleResultActionAsync | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:91–97](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L91-L97) | RunSampleResultActionAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 129 | CurrentSampleOffsetPreview | resolved | System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>? Drilling.UI.Views.CManualInspectionSampleView.CurrentSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:20 |
| 130 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 130 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 130 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1065 |
| 135 | action | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?> System.Func<System.Threading.Tasks.Task<Drilling.UI.Views.CSampleReviewResultFrame?>>.Invoke() |
| 136 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 136 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1065 |
| 139 | RefreshMaps | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1148 |
| 144 | CRecipeConfirmDialog.ShowWarning | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 128 | if | 조건에 따라 분기합니다: if (_sampleResultPending &#124;&#124; _inspectionMode != ResultEditMode &#124;&#124; provider.IsSampleReviewActive &#124;&#124; _offsetCalculation is not null &#124;&#124; CurrentSampleOffsetPreview() is not null &#124;&#124; !ReferenceEquals(provider, InspectionPreviewProv…) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentSampleOffsetPreview() |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(provider, InspectionPreviewProvider) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(frame, CurrentLoadedSampleResult()) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 130 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 131 | assignment | 값을 대상에 대입합니다: _sampleResultPending = true |
| 132 | assignment | 값을 대상에 대입합니다: InspectionModeSelector.IsEnabled = false |
| 133 | try | 예외 처리 범위입니다: try |
| 135 | await | 비동기 완료를 기다립니다: await action() |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: action() |
| 135 | local-declaration | 지역 변수를 선언합니다: var revised = await action(); |
| 135 | variable-initializer | 변수의 초기값을 지정합니다: revised = await action() |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(frame, CurrentLoadedSampleResult()) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 136 | if | 조건에 따라 분기합니다: if (revised is not null && IsLoaded && ReferenceEquals(frame, CurrentLoadedSampleResult())) |
| 138 | assignment | 값을 대상에 대입합니다: _loadedSampleResult = revised |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMaps() |
| 142 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowWarning("검사 결과 작업", error.Message) |
| 146 | finally | 종료 정리 구간입니다: finally |
| 148 | assignment | 값을 대상에 대입합니다: InspectionModeSelector.IsEnabled = true |
| 149 | assignment | 값을 대상에 대입합니다: _sampleResultPending = false |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunSampleResultActionAsync"]
 N0["L128 if"]
 M -->|포함| N0
 N1["L133 try"]
 M -->|포함| N1
 N2["L136 if"]
 N1 -->|포함| N2
 N3["L142 catch"]
 N1 -->|포함| N3
 N4["L146 finally"]
 N1 -->|포함| N4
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
