# Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c685e8bb1d4a6561222c2760cabffde8882a1e21 |
| 원본 SHA256 | bc6bf5515af41aeedeea9aac29c47e0339a6977906e7cc3c8e17bf83d7d191f0 |
| 파일 분류 | code |
| 원본 크기/행 | 13,005 bytes / 265 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/92ceb901ed6c4195a154.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CManualInspectionSampleView | ClassDeclaration | 7–265 | CManualInspectionSampleView |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| _offsetCalculation | FieldDeclaration | L9–9 | System.Threading.CancellationTokenSource? Drilling.UI.Views.CManualInspectionSampleView._offsetCalculation |
| _offsetPreview | FieldDeclaration | L10–10 | (Drilling.UI.Views.CSampleReviewResultFrame Frame, System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset> Values)? Drilling.UI.Views.CManualInspectionSampleView._offsetPreview |
| _liveOffsetPreview | FieldDeclaration | L12–12 | (Drilling.UI.Views.CSampleReviewResultFrame Frame, System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset> Values)? Drilling.UI.Views.CManualInspectionSampleView._liveOffsetPreview |
| _offsetWritePreview | FieldDeclaration | L13–13 | Drilling.UI.Views.CSampleOffsetApplyPreview? Drilling.UI.Views.CManualInspectionSampleView._offsetWritePreview |
| _offsetWriteBusy | FieldDeclaration | L14–14 | bool Drilling.UI.Views.CManualInspectionSampleView._offsetWriteBusy |
| _offsetCalculationAttempt | FieldDeclaration | L15–15 | (Drilling.UI.Views.CSampleReviewResultFrame Frame, Drilling.UI.Views.ENSampleOffsetMethod Method)? Drilling.UI.Views.CManualInspectionSampleView._offsetCalculationAttempt |
| _liveOffsetCalculationAttempt | FieldDeclaration | L16–16 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView._liveOffsetCalculationAttempt |
| SavedSampleOffsetPreview | MethodDeclaration | L18–21 | System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>? Drilling.UI.Views.CManualInspectionSampleView.SavedSampleOffsetPreview() |
| CurrentSampleOffsetPreview | MethodDeclaration | L23–24 | System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>? Drilling.UI.Views.CManualInspectionSampleView.CurrentSampleOffsetPreview() |
| CurrentSampleOffsetWritePreview | MethodDeclaration | L26–27 | Drilling.UI.Views.CSampleOffsetApplyPreview? Drilling.UI.Views.CManualInspectionSampleView.CurrentSampleOffsetWritePreview() |
| CurrentLiveSampleOffsetPreview | MethodDeclaration | L29–30 | System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>? Drilling.UI.Views.CManualInspectionSampleView.CurrentLiveSampleOffsetPreview() |
| UpdateSampleOffsetControls | MethodDeclaration | L32–43 | void Drilling.UI.Views.CManualInspectionSampleView.UpdateSampleOffsetControls(Drilling.UI.Views.CSampleReviewResultFrame?, bool) |
| EnsureSampleOffsetPreviewAsync | MethodDeclaration | L45–102 | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.EnsureSampleOffsetPreviewAsync() |
| ClearSampleOffsetPreview | MethodDeclaration | L104–113 | void Drilling.UI.Views.CManualInspectionSampleView.ClearSampleOffsetPreview() |
| ClearLiveSampleOffsetPreview | MethodDeclaration | L115–124 | void Drilling.UI.Views.CManualInspectionSampleView.ClearLiveSampleOffsetPreview() |
| OffsetReplacePreview_Click | MethodDeclaration | L126–127 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetReplacePreview_Click(object, RoutedEventArgs) |
| OffsetAccumulatePreview_Click | MethodDeclaration | L129–130 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetAccumulatePreview_Click(object, RoutedEventArgs) |
| ShowSampleOffsetWritePreview | MethodDeclaration | L132–162 | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.ShowSampleOffsetWritePreview(Drilling.UI.Views.ENSampleOffsetApplyMode) |
| OffsetApply_Click | MethodDeclaration | L164–203 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetApply_Click(object, RoutedEventArgs) |
| OffsetRollback_Click | MethodDeclaration | L205–205 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetRollback_Click(object, RoutedEventArgs) |
| OffsetInit_Click | MethodDeclaration | L206–206 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetInit_Click(object, RoutedEventArgs) |
| RunSampleOffsetHistoryAction | MethodDeclaration | L208–235 | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.RunSampleOffsetHistoryAction(bool) |
| OverlaySampleOffsetWritePreview | MethodDeclaration | L237–248 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.OverlaySampleOffsetWritePreview(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>, Drilling.UI.Views.CSampleOffsetApplyPreview) |
| OverlaySampleOffsetPreview | MethodDeclaration | L250–264 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.OverlaySampleOffsetPreview(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `_offsetCalculation` · L9–9

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:9–9](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L9-L9)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.CancellationTokenSource? Drilling.UI.Views.CManualInspectionSampleView._offsetCalculation |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Threading.CancellationTokenSource? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:115:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_offsetPreview` · L10–10

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:10–10](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L10-L10)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (Drilling.UI.Views.CSampleReviewResultFrame Frame, System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset> Values)? Drilling.UI.Views.CManualInspectionSampleView._offsetPreview |
| 접근/수식자 | Private / private |
| 반환/값 타입 | (Drilling.UI.Views.CSampleReviewResultFrame Frame, System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset> Values)? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:115:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_liveOffsetPreview` · L12–12

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:12–12](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L12-L12)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (Drilling.UI.Views.CSampleReviewResultFrame Frame, System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset> Values)? Drilling.UI.Views.CManualInspectionSampleView._liveOffsetPreview |
| 접근/수식자 | Private / private |
| 반환/값 타입 | (Drilling.UI.Views.CSampleReviewResultFrame Frame, System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset> Values)? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:115:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_offsetWritePreview` · L13–13

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L13-L13)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleOffsetApplyPreview? Drilling.UI.Views.CManualInspectionSampleView._offsetWritePreview |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CSampleOffsetApplyPreview? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:115:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_offsetWriteBusy` · L14–14

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L14-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._offsetWriteBusy |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:115:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_offsetCalculationAttempt` · L15–15

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (Drilling.UI.Views.CSampleReviewResultFrame Frame, Drilling.UI.Views.ENSampleOffsetMethod Method)? Drilling.UI.Views.CManualInspectionSampleView._offsetCalculationAttempt |
| 접근/수식자 | Private / private |
| 반환/값 타입 | (Drilling.UI.Views.CSampleReviewResultFrame Frame, Drilling.UI.Views.ENSampleOffsetMethod Method)? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:115:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_liveOffsetCalculationAttempt` · L16–16

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView._liveOffsetCalculationAttempt |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CSampleReviewResultFrame? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:115:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SavedSampleOffsetPreview` · L18–21

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:18–21](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L18-L21)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>? Drilling.UI.Views.CManualInspectionSampleView.SavedSampleOffsetPreview() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:115:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L24-L24) | SavedSampleOffsetPreview | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1306–1306](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1306-L1306) | SavedSampleOffsetPreview | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 20 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 20 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1190 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 19 | conditional-expression | 조건에 따라 결과식을 선택합니다: _inspectionMode == ResultEditMode && _offsetPreview is { } preview && ReferenceEquals(preview.Frame, CurrentLoadedSampleResult()) ? preview.Values : null |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(preview.Frame, CurrentLoadedSampleResult()) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CurrentSampleOffsetPreview` · L23–24

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:23–24](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L23-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>? Drilling.UI.Views.CManualInspectionSampleView.CurrentSampleOffsetPreview() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:115:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:27–27](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L27-L27) | CurrentSampleOffsetPreview | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L65-L65) | CurrentSampleOffsetPreview | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:136–136](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L136-L136) | CurrentSampleOffsetPreview | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:148–148](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L148-L148) | CurrentSampleOffsetPreview | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:214–214](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L214-L214) | CurrentSampleOffsetPreview | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1304–1304](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1304-L1304) | CurrentSampleOffsetPreview | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 24 | SavedSampleOffsetPreview | resolved | System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>? Drilling.UI.Views.CManualInspectionSampleView.SavedSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:18 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SavedSampleOffsetPreview() |
| 24 | conditional-expression | 조건에 따라 결과식을 선택합니다: _sampleResultPending ? null : SavedSampleOffsetPreview() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CurrentSampleOffsetWritePreview` · L26–27

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:26–27](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L26-L27)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleOffsetApplyPreview? Drilling.UI.Views.CManualInspectionSampleView.CurrentSampleOffsetWritePreview() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CSampleOffsetApplyPreview? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:115:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:36–36](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L36-L36) | CurrentSampleOffsetWritePreview | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:168–168](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L168-L168) | CurrentSampleOffsetWritePreview | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:176–176](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L176-L176) | CurrentSampleOffsetWritePreview | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:181–181](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L181-L181) | CurrentSampleOffsetWritePreview | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1296–1296](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1296-L1296) | CurrentSampleOffsetWritePreview | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 27 | CurrentSampleOffsetPreview | resolved | System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>? Drilling.UI.Views.CManualInspectionSampleView.CurrentSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:23 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentSampleOffsetPreview() |
| 27 | conditional-expression | 조건에 따라 결과식을 선택합니다: CurrentSampleOffsetPreview() is not null ? _offsetWritePreview : null |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CurrentLiveSampleOffsetPreview` · L29–30

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:29–30](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L29-L30)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>? Drilling.UI.Views.CManualInspectionSampleView.CurrentLiveSampleOffsetPreview() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:115:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1305–1305](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1305-L1305) | CurrentLiveSampleOffsetPreview | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 30 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 30 | CurrentLiveSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLiveSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1193 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(preview.Frame, CurrentLiveSampleResult()) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLiveSampleResult() |
| 30 | conditional-expression | 조건에 따라 결과식을 선택합니다: _liveOffsetPreview is { } preview && ReferenceEquals(preview.Frame, CurrentLiveSampleResult()) ? preview.Values : null |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateSampleOffsetControls` · L32–43

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:32–43](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L32-L43)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.UpdateSampleOffsetControls(Drilling.UI.Views.CSampleReviewResultFrame?, bool) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:115:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| frame | Drilling.UI.Views.CSampleReviewResultFrame? | None | False /  |
| showingPreview | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L65-L65) | UpdateSampleOffsetControls | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:144–144](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L144-L144) | UpdateSampleOffsetControls | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:172–172](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L172-L172) | UpdateSampleOffsetControls | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:214–214](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L214-L214) | UpdateSampleOffsetControls | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1461–1461](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1461-L1461) | UpdateSampleOffsetControls | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 36 | CurrentSampleOffsetWritePreview | resolved | Drilling.UI.Views.CSampleOffsetApplyPreview? Drilling.UI.Views.CManualInspectionSampleView.CurrentSampleOffsetWritePreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:26 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 34 | assignment | 값을 대상에 대입합니다: OffsetCalculationMethodText.Text = frame?.OffsetMethodLabel ?? "-" |
| 35 | local-declaration | 지역 변수를 선언합니다: var available = frame is not null && !_offsetWriteBusy && !_sampleResultPending; |
| 35 | variable-initializer | 변수의 초기값을 지정합니다: available = frame is not null && !_offsetWriteBusy && !_sampleResultPending |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentSampleOffsetWritePreview() |
| 36 | local-declaration | 지역 변수를 선언합니다: var previewMode = CurrentSampleOffsetWritePreview()?.Mode; |
| 36 | variable-initializer | 변수의 초기값을 지정합니다: previewMode = CurrentSampleOffsetWritePreview()?.Mode |
| 37 | assignment | 값을 대상에 대입합니다: OffsetReplacePreviewButton.IsEnabled = OffsetAccumulatePreviewButton.IsEnabled = available && showingPreview && _offsetCalculation is null |
| 37 | assignment | 값을 대상에 대입합니다: OffsetAccumulatePreviewButton.IsEnabled = available && showingPreview && _offsetCalculation is null |
| 38 | assignment | 값을 대상에 대입합니다: OffsetReplacePreviewButton.Tag = previewMode == ENSampleOffsetApplyMode.Replace ? "ActivePreview" : null |
| 38 | conditional-expression | 조건에 따라 결과식을 선택합니다: previewMode == ENSampleOffsetApplyMode.Replace ? "ActivePreview" : null |
| 39 | assignment | 값을 대상에 대입합니다: OffsetAccumulatePreviewButton.Tag = previewMode == ENSampleOffsetApplyMode.Accumulate ? "ActivePreview" : null |
| 39 | conditional-expression | 조건에 따라 결과식을 선택합니다: previewMode == ENSampleOffsetApplyMode.Accumulate ? "ActivePreview" : null |
| 40 | assignment | 값을 대상에 대입합니다: OffsetApplyButton.IsEnabled = OffsetReplacePreviewButton.IsEnabled && previewMode is not null |
| 41 | assignment | 값을 대상에 대입합니다: OffsetRollbackButton.IsEnabled = OffsetInitButton.IsEnabled = !_offsetWriteBusy && !_sampleResultPending |
| 41 | assignment | 값을 대상에 대입합니다: OffsetInitButton.IsEnabled = !_offsetWriteBusy && !_sampleResultPending |
| 42 | assignment | 값을 대상에 대입합니다: InspectionBasisMode.IsEnabled = OnlyNgBasisMode.IsEnabled = ResultLevelBasisMode.IsEnabled = ResultLevelSelector.IsEnabled = true |
| 42 | assignment | 값을 대상에 대입합니다: OnlyNgBasisMode.IsEnabled = ResultLevelBasisMode.IsEnabled = ResultLevelSelector.IsEnabled = true |
| 42 | assignment | 값을 대상에 대입합니다: ResultLevelBasisMode.IsEnabled = ResultLevelSelector.IsEnabled = true |
| 42 | assignment | 값을 대상에 대입합니다: ResultLevelSelector.IsEnabled = true |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EnsureSampleOffsetPreviewAsync` · L45–102

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:45–102](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L45-L102)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.EnsureSampleOffsetPreviewAsync() |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:115:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1165–1165](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1165-L1165) | EnsureSampleOffsetPreviewAsync | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1474–1474](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1474-L1474) | EnsureSampleOffsetPreviewAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 49 | CurrentLiveSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLiveSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1193 |
| 50 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1190 |
| 53 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 59 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 62 | new CancellationTokenSource | resolved | System.Threading.CancellationTokenSource.CancellationTokenSource() |
| 65 | UpdateSampleOffsetControls | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateSampleOffsetControls(Drilling.UI.Views.CSampleReviewResultFrame?, bool) · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:32 |
| 65 | CurrentSampleOffsetPreview | resolved | System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>? Drilling.UI.Views.CManualInspectionSampleView.CurrentSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:23 |
| 68 | provider.CalculateSampleOffsetPreviewAsync | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>> Drilling.UI.Views.ISampleInspectionPreviewProvider.CalculateSampleOffsetPreviewAsync(Drilling.UI.Views.CSampleReviewResultFrame, Drilling.UI.Views.ENSampleOffsetMethod, System.Threading.CancellationToken) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:132 |
| 70 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 73 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 73 | CurrentLiveSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLiveSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1193 |
| 78 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 78 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1190 |
| 82 | SetResultMode | resolved | void Drilling.UI.Views.CManualInspectionSampleView.SetResultMode(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:764 |
| 91 | CRecipeConfirmDialog.ShowWarning | candidate | OverloadResolutionFailure |
| 91 | Window.GetWindow | unresolved | None |
| 96 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 99 | RefreshMaps | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1287 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 47 | if | 조건에 따라 분기합니다: if (!IsLoaded &#124;&#124; _inspectionMode != ResultEditMode &#124;&#124; _offsetCalculation is not null &#124;&#124; _offsetWriteBusy &#124;&#124; InspectionPreviewProvider is not { } provider) |
| 48 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLiveSampleResult() |
| 49 | local-declaration | 지역 변수를 선언합니다: var live = CurrentLiveSampleResult(); |
| 49 | variable-initializer | 변수의 초기값을 지정합니다: live = CurrentLiveSampleResult() |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 50 | if | 조건에 따라 분기합니다: if ((live ?? CurrentLoadedSampleResult()) is not { } frame) |
| 50 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 51 | if | 조건에 따라 분기합니다: if (live is not null) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_liveOffsetCalculationAttempt, live) |
| 53 | if | 조건에 따라 분기합니다: if (ReferenceEquals(_liveOffsetCalculationAttempt, live)) |
| 53 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 54 | assignment | 값을 대상에 대입합니다: _liveOffsetCalculationAttempt = live |
| 56 | else | 앞 조건이 거짓인 경로입니다: else |
| 58 | if | 조건에 따라 분기합니다: if (_sampleResultPending &#124;&#124; provider.IsSampleReviewActive &#124;&#124; _offsetCalculationAttempt is { } attempted && ReferenceEquals(attempted.Frame, frame) && attempted.Method == frame.NativeOffsetMethod) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(attempted.Frame, frame) |
| 59 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 60 | assignment | 값을 대상에 대입합니다: _offsetCalculationAttempt = (frame, frame.NativeOffsetMethod) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CancellationTokenSource() |
| 62 | using-declaration | 정리할 자원을 선언합니다: using var cancellation = new CancellationTokenSource(); |
| 62 | variable-initializer | 변수의 초기값을 지정합니다: cancellation = new CancellationTokenSource() |
| 63 | assignment | 값을 대상에 대입합니다: _offsetCalculation = cancellation |
| 64 | assignment | 값을 대상에 대입합니다: menu.IsOpen = false |
| 64 | if | 조건에 따라 분기합니다: if (ResultMap.ContextMenu is { IsOpen: true } menu) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateSampleOffsetControls(frame, CurrentSampleOffsetPreview() is not null) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentSampleOffsetPreview() |
| 66 | try | 예외 처리 범위입니다: try |
| 68 | await | 비동기 완료를 기다립니다: await provider.CalculateSampleOffsetPreviewAsync(frame, frame.NativeOffsetMethod, cancellation.Token) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: provider.CalculateSampleOffsetPreviewAsync(frame, frame.NativeOffsetMethod, cancellation.Token) |
| 68 | local-declaration | 지역 변수를 선언합니다: var values = await provider.CalculateSampleOffsetPreviewAsync(frame, frame.NativeOffsetMethod, cancellation.Token); |
| 68 | variable-initializer | 변수의 초기값을 지정합니다: values = await provider.CalculateSampleOffsetPreviewAsync(frame, frame.NativeOffsetMethod, cancellation.Token) |
| 69 | if | 조건에 따라 분기합니다: if (cancellation.IsCancellationRequested &#124;&#124; !IsLoaded &#124;&#124; _inspectionMode != ResultEditMode &#124;&#124; !ReferenceEquals(provider, InspectionPreviewProvider)) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(provider, InspectionPreviewProvider) |
| 70 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 71 | if | 조건에 따라 분기합니다: if (live is not null) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(frame, CurrentLiveSampleResult()) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLiveSampleResult() |
| 73 | if | 조건에 따라 분기합니다: if (!ReferenceEquals(frame, CurrentLiveSampleResult())) |
| 73 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 74 | assignment | 값을 대상에 대입합니다: _liveOffsetPreview = (frame, values) |
| 76 | else | 앞 조건이 거짓인 경로입니다: else |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(frame, CurrentLoadedSampleResult()) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 78 | if | 조건에 따라 분기합니다: if (!ReferenceEquals(frame, CurrentLoadedSampleResult())) |
| 78 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 79 | assignment | 값을 대상에 대입합니다: _offsetPreview = (frame, values) |
| 80 | assignment | 값을 대상에 대입합니다: _offsetWritePreview = null |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetResultMode(false) |
| 84 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) when (cancellation.IsCancellationRequested) |
| 85 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 87 | if | 조건에 따라 분기합니다: if (live is null && !cancellation.IsCancellationRequested && IsLoaded && !_sampleResultPending) |
| 89 | assignment | 값을 대상에 대입합니다: _offsetPreview = null |
| 90 | assignment | 값을 대상에 대입합니다: _offsetWritePreview = null |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowWarning("OFFSET 계산", error.Message, Window.GetWindow(this)) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Window.GetWindow(this) |
| 94 | finally | 종료 정리 구간입니다: finally |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_offsetCalculation, cancellation) |
| 96 | if | 조건에 따라 분기합니다: if (ReferenceEquals(_offsetCalculation, cancellation)) |
| 98 | assignment | 값을 대상에 대입합니다: _offsetCalculation = null |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMaps() |
| 99 | if | 조건에 따라 분기합니다: if (IsLoaded) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["EnsureSampleOffsetPreviewAsync"]
 N0["L47 if"]
 M -->|포함| N0
 N1["L50 if"]
 M -->|포함| N1
 N2["L51 if"]
 M -->|포함| N2
 N3["L53 if"]
 N2 -->|포함| N3
 N4["L56 else"]
 N2 -->|포함| N4
 N5["L58 if"]
 N4 -->|포함| N5
 N6["L64 if"]
 M -->|포함| N6
 N7["L66 try"]
 M -->|포함| N7
 N8["L69 if"]
 N7 -->|포함| N8
 N9["L71 if"]
 N7 -->|포함| N9
 N10["L73 if"]
 N9 -->|포함| N10
 N11["L76 else"]
 N9 -->|포함| N11
 N12["L78 if"]
 N11 -->|포함| N12
 N13["L84 catch"]
 N7 -->|포함| N13
 N14["L85 catch"]
 N7 -->|포함| N14
 N15["L87 if"]
 N14 -->|포함| N15
 N16["L94 finally"]
 N7 -->|포함| N16
 N17["L96 if"]
 N16 -->|포함| N17
 N18["L99 if"]
 N17 -->|포함| N18
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ClearSampleOffsetPreview` · L104–113

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:104–113](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L104-L113)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.ClearSampleOffsetPreview() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:115:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:220–220](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L220-L220) | ClearSampleOffsetPreview | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:219–219](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L219-L219) | ClearSampleOffsetPreview | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:227–227](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L227-L227) | ClearSampleOffsetPreview | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:158–158](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L158-L158) | view.ClearSampleOffsetPreview | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:183–183](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L183-L183) | ClearSampleOffsetPreview | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:297–297](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L297-L297) | ClearSampleOffsetPreview | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:453–453](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L453-L453) | ClearSampleOffsetPreview | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1170–1170](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1170-L1170) | ClearSampleOffsetPreview | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 106 | .Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Cancel() |
| 107 | assignment | 값을 대상에 대입합니다: _offsetCalculation = null |
| 108 | assignment | 값을 대상에 대입합니다: _offsetPreview = null |
| 109 | assignment | 값을 대상에 대입합니다: _offsetWritePreview = null |
| 110 | assignment | 값을 대상에 대입합니다: _offsetCalculationAttempt = null |
| 111 | assignment | 값을 대상에 대입합니다: _liveOffsetPreview = null |
| 112 | assignment | 값을 대상에 대입합니다: _liveOffsetCalculationAttempt = null |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ClearLiveSampleOffsetPreview` · L115–124

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:115–124](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L115-L124)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.ClearLiveSampleOffsetPreview() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:115:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:240–240](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L240-L240) | ClearLiveSampleOffsetPreview | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 119 | .Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 117 | if | 조건에 따라 분기합니다: if (_liveOffsetCalculationAttempt is not null) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Cancel() |
| 120 | assignment | 값을 대상에 대입합니다: _offsetCalculation = null |
| 122 | assignment | 값을 대상에 대입합니다: _liveOffsetPreview = null |
| 123 | assignment | 값을 대상에 대입합니다: _liveOffsetCalculationAttempt = null |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ClearLiveSampleOffsetPreview"]
 N0["L117 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OffsetReplacePreview_Click` · L126–127

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:126–127](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L126-L127)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetReplacePreview_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:115:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 127 | ShowSampleOffsetWritePreview | resolved | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.ShowSampleOffsetWritePreview(Drilling.UI.Views.ENSampleOffsetApplyMode) · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:132 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 127 | await | 비동기 완료를 기다립니다: await ShowSampleOffsetWritePreview(ENSampleOffsetApplyMode.Replace) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowSampleOffsetWritePreview(ENSampleOffsetApplyMode.Replace) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OffsetAccumulatePreview_Click` · L129–130

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:129–130](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L129-L130)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetAccumulatePreview_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:115:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 130 | ShowSampleOffsetWritePreview | resolved | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.ShowSampleOffsetWritePreview(Drilling.UI.Views.ENSampleOffsetApplyMode) · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:132 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 130 | await | 비동기 완료를 기다립니다: await ShowSampleOffsetWritePreview(ENSampleOffsetApplyMode.Accumulate) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowSampleOffsetWritePreview(ENSampleOffsetApplyMode.Accumulate) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ShowSampleOffsetWritePreview` · L132–162

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:132–162](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L132-L162)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.ShowSampleOffsetWritePreview(Drilling.UI.Views.ENSampleOffsetApplyMode) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:115:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| mode | Drilling.UI.Views.ENSampleOffsetApplyMode | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:127–127](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L127-L127) | ShowSampleOffsetWritePreview | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:130–130](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L130-L130) | ShowSampleOffsetWritePreview | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 135 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1190 |
| 136 | CurrentSampleOffsetPreview | resolved | System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>? Drilling.UI.Views.CManualInspectionSampleView.CurrentSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:23 |
| 140 | RefreshMaps | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1287 |
| 144 | UpdateSampleOffsetControls | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateSampleOffsetControls(Drilling.UI.Views.CSampleReviewResultFrame?, bool) · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:32 |
| 147 | provider.BuildSampleOffsetApplyPreviewAsync | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleOffsetApplyPreview> Drilling.UI.Views.ISampleInspectionPreviewProvider.BuildSampleOffsetApplyPreviewAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>, Drilling.UI.Views.ENSampleOffsetApplyMode) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:134 |
| 148 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 148 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1190 |
| 148 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 148 | CurrentSampleOffsetPreview | resolved | System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>? Drilling.UI.Views.CManualInspectionSampleView.CurrentSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:23 |
| 150 | SetOffsetCollapsed | resolved | void Drilling.UI.Views.CManualInspectionSampleView.SetOffsetCollapsed(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:780 |
| 151 | SetOffsetMode | resolved | void Drilling.UI.Views.CManualInspectionSampleView.SetOffsetMode(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:772 |
| 155 | CRecipeConfirmDialog.ShowWarning | candidate | OverloadResolutionFailure |
| 155 | Window.GetWindow | unresolved | None |
| 160 | RefreshMaps | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1287 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 134 | if | 조건에 따라 분기합니다: if (_offsetWriteBusy &#124;&#124; _offsetCalculation is not null &#124;&#124; _sampleResultPending &#124;&#124; InspectionPreviewProvider is not { } provider &#124;&#124; CurrentLoadedSampleResult() is not { } frame &#124;&#124; CurrentSampleOffsetPreview() is not { } calcu…) |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentSampleOffsetPreview() |
| 136 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 137 | if | 조건에 따라 분기합니다: if (_offsetWritePreview?.Mode == mode) |
| 139 | assignment | 값을 대상에 대입합니다: _offsetWritePreview = null |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMaps() |
| 141 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 143 | assignment | 값을 대상에 대입합니다: _offsetWriteBusy = true |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateSampleOffsetControls(frame, showingPreview: true) |
| 145 | try | 예외 처리 범위입니다: try |
| 147 | await | 비동기 완료를 기다립니다: await provider.BuildSampleOffsetApplyPreviewAsync(frame, calculated, mode) |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: provider.BuildSampleOffsetApplyPreviewAsync(frame, calculated, mode) |
| 147 | local-declaration | 지역 변수를 선언합니다: var preview = await provider.BuildSampleOffsetApplyPreviewAsync(frame, calculated, mode); |
| 147 | variable-initializer | 변수의 초기값을 지정합니다: preview = await provider.BuildSampleOffsetApplyPreviewAsync(frame, calculated, mode) |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(frame, CurrentLoadedSampleResult()) |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(calculated, CurrentSampleOffsetPreview()) |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentSampleOffsetPreview() |
| 148 | if | 조건에 따라 분기합니다: if (!IsLoaded &#124;&#124; !ReferenceEquals(frame, CurrentLoadedSampleResult()) &#124;&#124; !ReferenceEquals(calculated, CurrentSampleOffsetPreview())) |
| 148 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 149 | assignment | 값을 대상에 대입합니다: _offsetWritePreview = preview |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetOffsetCollapsed(false) |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetOffsetMode(false) |
| 153 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowWarning("OFFSET 미리보기", error.Message, Window.GetWindow(this)) |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Window.GetWindow(this) |
| 155 | if | 조건에 따라 분기합니다: if (IsLoaded) |
| 157 | finally | 종료 정리 구간입니다: finally |
| 159 | assignment | 값을 대상에 대입합니다: _offsetWriteBusy = false |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMaps() |
| 160 | if | 조건에 따라 분기합니다: if (IsLoaded) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ShowSampleOffsetWritePreview"]
 N0["L134 if"]
 M -->|포함| N0
 N1["L137 if"]
 M -->|포함| N1
 N2["L145 try"]
 M -->|포함| N2
 N3["L148 if"]
 N2 -->|포함| N3
 N4["L153 catch"]
 N2 -->|포함| N4
 N5["L155 if"]
 N4 -->|포함| N5
 N6["L157 finally"]
 N2 -->|포함| N6
 N7["L160 if"]
 N6 -->|포함| N7
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OffsetApply_Click` · L164–203

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:164–203](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L164-L203)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetApply_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:115:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 168 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1190 |
| 168 | CurrentSampleOffsetWritePreview | resolved | Drilling.UI.Views.CSampleOffsetApplyPreview? Drilling.UI.Views.CManualInspectionSampleView.CurrentSampleOffsetWritePreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:26 |
| 172 | UpdateSampleOffsetControls | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateSampleOffsetControls(Drilling.UI.Views.CSampleReviewResultFrame?, bool) · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:32 |
| 175 | ReadyForInspectionConfirmationAsync | resolved | System.Threading.Tasks.Task<bool> Drilling.UI.Views.CManualInspectionSampleView.ReadyForInspectionConfirmationAsync() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1068 |
| 175 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 176 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 176 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1190 |
| 176 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 176 | CurrentSampleOffsetWritePreview | resolved | Drilling.UI.Views.CSampleOffsetApplyPreview? Drilling.UI.Views.CManualInspectionSampleView.CurrentSampleOffsetWritePreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:26 |
| 177 | CRecipeConfirmDialog.CreateOffsetApplyConfirmation | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 179 | Window.GetWindow | unresolved | None |
| 180 | dialog.ShowDialog | unresolved | None |
| 180 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 181 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 181 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1190 |
| 181 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 181 | CurrentSampleOffsetWritePreview | resolved | Drilling.UI.Views.CSampleOffsetApplyPreview? Drilling.UI.Views.CManualInspectionSampleView.CurrentSampleOffsetWritePreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:26 |
| 183 | COffsetApplyProgressDialog.Apply | candidate | OverloadResolutionFailure |
| 183 | Window.GetWindow | unresolved | None |
| 184 | provider.SaveSampleOffsetApplyPreviewAsync | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<string?> Drilling.UI.Views.ISampleInspectionPreviewProvider.SaveSampleOffsetApplyPreviewAsync(Drilling.UI.Views.CSampleReviewResultFrame, Drilling.UI.Views.CSampleOffsetApplyPreview) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:136 |
| 193 | CRecipeConfirmDialog.ShowWarning | candidate | OverloadResolutionFailure |
| 193 | Window.GetWindow | unresolved | None |
| 199 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:265 |
| 202 | CRecipeConfirmDialog.ShowCompletion | candidate | OverloadResolutionFailure |
| 202 | Window.GetWindow | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 166 | if | 조건에 따라 분기합니다: if (_offsetWriteBusy &#124;&#124; _offsetCalculation is not null &#124;&#124; _sampleResultPending &#124;&#124; InspectionPreviewProvider is not { IsSampleReviewActive: false } provider &#124;&#124; CurrentLoadedSampleResult() is not { } frame &#124;&#124; CurrentSampleOffs…) |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentSampleOffsetWritePreview() |
| 168 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 169 | local-declaration | 지역 변수를 선언합니다: var applied = false; |
| 169 | variable-initializer | 변수의 초기값을 지정합니다: applied = false |
| 170 | assignment | 값을 대상에 대입합니다: _offsetWriteBusy = true |
| 171 | assignment | 값을 대상에 대입합니다: InspectionModeSelector.IsEnabled = ResultEditFilesPanel.IsEnabled = false |
| 171 | assignment | 값을 대상에 대입합니다: ResultEditFilesPanel.IsEnabled = false |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateSampleOffsetControls(frame, showingPreview: true) |
| 173 | try | 예외 처리 범위입니다: try |
| 175 | await | 비동기 완료를 기다립니다: await ReadyForInspectionConfirmationAsync() |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadyForInspectionConfirmationAsync() |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(provider, InspectionPreviewProvider) |
| 175 | if | 조건에 따라 분기합니다: if (!await ReadyForInspectionConfirmationAsync() &#124;&#124; !ReferenceEquals(provider, InspectionPreviewProvider) &#124;&#124; !ReferenceEquals(frame, CurrentLoadedSampleResult()) &#124;&#124; !ReferenceEquals(preview, CurrentSampleOffsetWritePreview()…) |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(frame, CurrentLoadedSampleResult()) |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(preview, CurrentSampleOffsetWritePreview()) |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentSampleOffsetWritePreview() |
| 176 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.CreateOffsetApplyConfirmation( frame.OffsetMethodLabel, preview.Mode == ENSampleOffsetApplyMode.Accumulate) |
| 177 | local-declaration | 지역 변수를 선언합니다: var dialog = CRecipeConfirmDialog.CreateOffsetApplyConfirmation( frame.OffsetMethodLabel, preview.Mode == ENSampleOffsetApplyMode.Accumulate); |
| 177 | variable-initializer | 변수의 초기값을 지정합니다: dialog = CRecipeConfirmDialog.CreateOffsetApplyConfirmation( frame.OffsetMethodLabel, preview.Mode == ENSampleOffsetApplyMode.Accumulate) |
| 179 | assignment | 값을 대상에 대입합니다: dialog.Owner = Window.GetWindow(this) |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Window.GetWindow(this) |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dialog.ShowDialog() |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(provider, InspectionPreviewProvider) |
| 180 | if | 조건에 따라 분기합니다: if (dialog.ShowDialog() != true &#124;&#124; !IsLoaded &#124;&#124; !ReferenceEquals(provider, InspectionPreviewProvider) &#124;&#124; !ReferenceEquals(frame, CurrentLoadedSampleResult()) &#124;&#124; !ReferenceEquals(preview, CurrentSampleOffsetWritePreview())) |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(frame, CurrentLoadedSampleResult()) |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(preview, CurrentSampleOffsetWritePreview()) |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentSampleOffsetWritePreview() |
| 181 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Window.GetWindow(this) |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: COffsetApplyProgressDialog.Apply(Window.GetWindow(this), () => provider.SaveSampleOffsetApplyPreviewAsync(frame, preview)) |
| 183 | if | 조건에 따라 분기합니다: if (COffsetApplyProgressDialog.Apply(Window.GetWindow(this), () => provider.SaveSampleOffsetApplyPreviewAsync(frame, preview)) is not null) |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: provider.SaveSampleOffsetApplyPreviewAsync(frame, preview) |
| 186 | assignment | 값을 대상에 대입합니다: _offsetWritePreview = null |
| 187 | assignment | 값을 대상에 대입합니다: applied = true |
| 190 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 192 | assignment | 값을 대상에 대입합니다: _offsetWritePreview = null |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowWarning("OFFSET 적용", error.Message, Window.GetWindow(this)) |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Window.GetWindow(this) |
| 193 | if | 조건에 따라 분기합니다: if (IsLoaded) |
| 195 | finally | 종료 정리 구간입니다: finally |
| 197 | assignment | 값을 대상에 대입합니다: _offsetWriteBusy = false |
| 198 | assignment | 값을 대상에 대입합니다: InspectionModeSelector.IsEnabled = ResultEditFilesPanel.IsEnabled = true |
| 198 | assignment | 값을 대상에 대입합니다: ResultEditFilesPanel.IsEnabled = true |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 199 | if | 조건에 따라 분기합니다: if (IsLoaded) |
| 201 | if | 조건에 따라 분기합니다: if (applied && IsLoaded) |
| 202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowCompletion("OFFSET 적용 완료", "OFFSET 적용이 완료되었습니다.", Window.GetWindow(this)) |
| 202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Window.GetWindow(this) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OffsetApply_Click"]
 N0["L166 if"]
 M -->|포함| N0
 N1["L173 try"]
 M -->|포함| N1
 N2["L175 if"]
 N1 -->|포함| N2
 N3["L180 if"]
 N1 -->|포함| N3
 N4["L183 if"]
 N1 -->|포함| N4
 N5["L190 catch"]
 N1 -->|포함| N5
 N6["L193 if"]
 N5 -->|포함| N6
 N7["L195 finally"]
 N1 -->|포함| N7
 N8["L199 if"]
 N7 -->|포함| N8
 N9["L201 if"]
 M -->|포함| N9
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OffsetRollback_Click` · L205–205

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:205–205](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L205-L205)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetRollback_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:115:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 205 | RunSampleOffsetHistoryAction | resolved | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.RunSampleOffsetHistoryAction(bool) · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:208 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 205 | await | 비동기 완료를 기다립니다: await RunSampleOffsetHistoryAction(false) |
| 205 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunSampleOffsetHistoryAction(false) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OffsetInit_Click` · L206–206

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:206–206](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L206-L206)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetInit_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:115:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 206 | RunSampleOffsetHistoryAction | resolved | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.RunSampleOffsetHistoryAction(bool) · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:208 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 206 | await | 비동기 완료를 기다립니다: await RunSampleOffsetHistoryAction(true) |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunSampleOffsetHistoryAction(true) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunSampleOffsetHistoryAction` · L208–235

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:208–235](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L208-L235)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.RunSampleOffsetHistoryAction(bool) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:115:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| initialize | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:205–205](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L205-L205) | RunSampleOffsetHistoryAction | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:206–206](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L206-L206) | RunSampleOffsetHistoryAction | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 214 | UpdateSampleOffsetControls | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateSampleOffsetControls(Drilling.UI.Views.CSampleReviewResultFrame?, bool) · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:32 |
| 214 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1190 |
| 214 | CurrentSampleOffsetPreview | resolved | System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>? Drilling.UI.Views.CManualInspectionSampleView.CurrentSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:23 |
| 217 | ReadyForInspectionConfirmationAsync | resolved | System.Threading.Tasks.Task<bool> Drilling.UI.Views.CManualInspectionSampleView.ReadyForInspectionConfirmationAsync() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1068 |
| 217 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 218 | provider.RunSampleOffsetHistoryActionAsync | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<bool> Drilling.UI.Views.ISampleInspectionPreviewProvider.RunSampleOffsetHistoryActionAsync(bool) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:137 |
| 220 | ClearSampleOffsetPreview | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ClearSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:104 |
| 221 | SetOffsetCollapsed | resolved | void Drilling.UI.Views.CManualInspectionSampleView.SetOffsetCollapsed(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:780 |
| 222 | SetOffsetMode | resolved | void Drilling.UI.Views.CManualInspectionSampleView.SetOffsetMode(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:772 |
| 227 | CRecipeConfirmDialog.ShowWarning | candidate | OverloadResolutionFailure |
| 227 | Window.GetWindow | unresolved | None |
| 233 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:265 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 210 | if | 조건에 따라 분기합니다: if (_offsetWriteBusy &#124;&#124; _sampleStartClickInProgress &#124;&#124; _sampleResultPending &#124;&#124; InspectionPreviewProvider is not { IsSampleReviewActive: false } provider) |
| 211 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 212 | assignment | 값을 대상에 대입합니다: _offsetWriteBusy = true |
| 213 | assignment | 값을 대상에 대입합니다: InspectionModeSelector.IsEnabled = ResultEditFilesPanel.IsEnabled = false |
| 213 | assignment | 값을 대상에 대입합니다: ResultEditFilesPanel.IsEnabled = false |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateSampleOffsetControls(CurrentLoadedSampleResult(), CurrentSampleOffsetPreview() is not null) |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentSampleOffsetPreview() |
| 215 | try | 예외 처리 범위입니다: try |
| 217 | await | 비동기 완료를 기다립니다: await ReadyForInspectionConfirmationAsync() |
| 217 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadyForInspectionConfirmationAsync() |
| 217 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(provider, InspectionPreviewProvider) |
| 217 | if | 조건에 따라 분기합니다: if (!await ReadyForInspectionConfirmationAsync() &#124;&#124; !ReferenceEquals(provider, InspectionPreviewProvider)) |
| 217 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 218 | await | 비동기 완료를 기다립니다: await provider.RunSampleOffsetHistoryActionAsync(initialize) |
| 218 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: provider.RunSampleOffsetHistoryActionAsync(initialize) |
| 218 | if | 조건에 따라 분기합니다: if (await provider.RunSampleOffsetHistoryActionAsync(initialize)) |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearSampleOffsetPreview() |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetOffsetCollapsed(false) |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetOffsetMode(false) |
| 225 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowWarning(initialize ? "OFFSET INIT" : "OFFSET 롤백", error.Message, Window.GetWindow(this)) |
| 227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Window.GetWindow(this) |
| 227 | conditional-expression | 조건에 따라 결과식을 선택합니다: initialize ? "OFFSET INIT" : "OFFSET 롤백" |
| 227 | if | 조건에 따라 분기합니다: if (IsLoaded) |
| 229 | finally | 종료 정리 구간입니다: finally |
| 231 | assignment | 값을 대상에 대입합니다: _offsetWriteBusy = false |
| 232 | assignment | 값을 대상에 대입합니다: InspectionModeSelector.IsEnabled = ResultEditFilesPanel.IsEnabled = true |
| 232 | assignment | 값을 대상에 대입합니다: ResultEditFilesPanel.IsEnabled = true |
| 233 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 233 | if | 조건에 따라 분기합니다: if (IsLoaded) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunSampleOffsetHistoryAction"]
 N0["L210 if"]
 M -->|포함| N0
 N1["L215 try"]
 M -->|포함| N1
 N2["L217 if"]
 N1 -->|포함| N2
 N3["L218 if"]
 N1 -->|포함| N3
 N4["L225 catch"]
 N1 -->|포함| N4
 N5["L227 if"]
 N4 -->|포함| N5
 N6["L229 finally"]
 N1 -->|포함| N6
 N7["L233 if"]
 N6 -->|포함| N7
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OverlaySampleOffsetWritePreview` · L237–248

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:237–248](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L237-L248)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.OverlaySampleOffsetWritePreview(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>, Drilling.UI.Views.CSampleOffsetApplyPreview) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiPoint[] |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:115:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| points | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> | None | False /  |
| preview | Drilling.UI.Views.CSampleOffsetApplyPreview | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1297–1297](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1297-L1297) | OverlaySampleOffsetWritePreview | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 238 | points.Select(point => { var value = preview.Offsets.GetValueOrDefault(SamplePointId(point)); return point with { BaseXUm = value?.XUm ?? 0, BaseYUm = value?.YUm ?? 0, HasAppliedOffset = value is { IsInitialized: false }, IsMeasurementOffsetInitialized = value?.IsInitialized == true }; }).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 238 | points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 240 | preview.Offsets.GetValueOrDefault | resolved | Drilling.UI.Views.CSampleOffsetDisplayValue? System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleOffsetDisplayValue>.GetValueOrDefault<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleOffsetDisplayValue>(Drilling.UI.Views.CSampleReviewPointId) |
| 240 | SamplePointId | resolved | Drilling.UI.Views.CSampleReviewPointId Drilling.UI.Views.CManualInspectionSampleView.SamplePointId(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1187 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => { var value = preview.Offsets.GetValueOrDefault(SamplePointId(point)); return point with { BaseXUm = value?.XUm ?? 0, BaseYUm = value?.YUm ?? 0, HasAppliedOffset = value is { IsInitialized: false }… |
| 238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => { var value = preview.Offsets.GetValueOrDefault(SamplePointId(point)); return point with { BaseXUm = value?.XUm ?? 0, BaseYUm = value?.YUm ?? 0, HasAppliedOffset = value is { IsInitialized: false }… |
| 240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: preview.Offsets.GetValueOrDefault(SamplePointId(point)) |
| 240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SamplePointId(point) |
| 240 | local-declaration | 지역 변수를 선언합니다: var value = preview.Offsets.GetValueOrDefault(SamplePointId(point)); |
| 240 | variable-initializer | 변수의 초기값을 지정합니다: value = preview.Offsets.GetValueOrDefault(SamplePointId(point)) |
| 241 | return | 호출자에게 값 또는 제어를 반환합니다: return point with { BaseXUm = value?.XUm ?? 0, BaseYUm = value?.YUm ?? 0, HasAppliedOffset = value is { IsInitialized: false }, IsMeasurementOffsetInitialized = value?.IsInitialized == true }; |
| 243 | assignment | 값을 대상에 대입합니다: BaseXUm = value?.XUm ?? 0 |
| 244 | assignment | 값을 대상에 대입합니다: BaseYUm = value?.YUm ?? 0 |
| 245 | assignment | 값을 대상에 대입합니다: HasAppliedOffset = value is { IsInitialized: false } |
| 246 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized = value?.IsInitialized == true |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OverlaySampleOffsetPreview` · L250–264

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:250–264](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L250-L264)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.OverlaySampleOffsetPreview(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiPoint[] |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:115:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| points | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> | None | False /  |
| preview | System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1311–1311](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1311-L1311) | OverlaySampleOffsetPreview | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 251 | points.Select(point => { var value = point.IsMasked ? null : preview.GetValueOrDefault(SamplePointId(point)); if (value is null) return point; return point with { WorkingJudge = value is null ? "UNMEASURED" : "OK", WorkingXUm = value?.XUm, WorkingYUm = value?.YUm, IsMeasurementOffsetInitialized = false, IsMeasurementStateCleared = false, IsProxy = … | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 251 | points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 253 | preview.GetValueOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiOffset? System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>.GetValueOrDefault<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>(Drilling.UI.Views.CSampleReviewPointId) |
| 253 | SamplePointId | resolved | Drilling.UI.Views.CSampleReviewPointId Drilling.UI.Views.CManualInspectionSampleView.SamplePointId(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1187 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 251 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => { var value = point.IsMasked ? null : preview.GetValueOrDefault(SamplePointId(point)); if (value is null) return point; return point with { WorkingJudge = value is null ? "UNMEASURED" : "OK", Worki… |
| 251 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => { var value = point.IsMasked ? null : preview.GetValueOrDefault(SamplePointId(point)); if (value is null) return point; return point with { WorkingJudge = value is null ? "UNMEASURED" : "OK", Worki… |
| 253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: preview.GetValueOrDefault(SamplePointId(point)) |
| 253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SamplePointId(point) |
| 253 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.IsMasked ? null : preview.GetValueOrDefault(SamplePointId(point)) |
| 253 | local-declaration | 지역 변수를 선언합니다: var value = point.IsMasked ? null : preview.GetValueOrDefault(SamplePointId(point)); |
| 253 | variable-initializer | 변수의 초기값을 지정합니다: value = point.IsMasked ? null : preview.GetValueOrDefault(SamplePointId(point)) |
| 254 | if | 조건에 따라 분기합니다: if (value is null) |
| 254 | return | 호출자에게 값 또는 제어를 반환합니다: return point; |
| 255 | return | 호출자에게 값 또는 제어를 반환합니다: return point with { WorkingJudge = value is null ? "UNMEASURED" : "OK", WorkingXUm = value?.XUm, WorkingYUm = value?.YUm, IsMeasurementOffsetInitialized = false, IsMeasurementStateCleared = false, IsProxy = false }; |
| 257 | assignment | 값을 대상에 대입합니다: WorkingJudge = value is null ? "UNMEASURED" : "OK" |
| 257 | conditional-expression | 조건에 따라 결과식을 선택합니다: value is null ? "UNMEASURED" : "OK" |
| 258 | assignment | 값을 대상에 대입합니다: WorkingXUm = value?.XUm |
| 259 | assignment | 값을 대상에 대입합니다: WorkingYUm = value?.YUm |
| 260 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized = false |
| 261 | assignment | 값을 대상에 대입합니다: IsMeasurementStateCleared = false |
| 262 | assignment | 값을 대상에 대입합니다: IsProxy = false |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OverlaySampleOffsetPreview"]
 N0["L254 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
