# Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 20f78e62955134bfb69f97bca39bf93ccfaaa30f |
| 원본 SHA256 | 9be342a4cabded390f606296f3d04efbd0c733e9e8e951af115c9ff43f647e33 |
| 파일 분류 | code |
| 원본 크기/행 | 11,884 bytes / 237 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/92ceb901ed6c4195a154.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CManualInspectionSampleView | ClassDeclaration | 7–237 | CManualInspectionSampleView |
| OffsetMethodChoice | RecordDeclaration | 9–12 | OffsetMethodChoice |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| ToString | MethodDeclaration | L11–11 | string Drilling.UI.Views.CManualInspectionSampleView.OffsetMethodChoice.ToString() |
| DirectOffsetMethod | FieldDeclaration | L13–13 | Drilling.UI.Views.CManualInspectionSampleView.OffsetMethodChoice Drilling.UI.Views.CManualInspectionSampleView.DirectOffsetMethod |
| _offsetDropdownMethod | FieldDeclaration | L14–14 | Drilling.UI.Views.ENSampleOffsetMethod? Drilling.UI.Views.CManualInspectionSampleView._offsetDropdownMethod |
| _offsetCalculation | FieldDeclaration | L15–15 | System.Threading.CancellationTokenSource? Drilling.UI.Views.CManualInspectionSampleView._offsetCalculation |
| _offsetPreview | FieldDeclaration | L16–16 | (Drilling.UI.Views.CSampleReviewResultFrame Frame, System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset> Values)? Drilling.UI.Views.CManualInspectionSampleView._offsetPreview |
| _offsetWritePreview | FieldDeclaration | L17–17 | Drilling.UI.Views.CSampleOffsetApplyPreview? Drilling.UI.Views.CManualInspectionSampleView._offsetWritePreview |
| _offsetWriteBusy | FieldDeclaration | L18–18 | bool Drilling.UI.Views.CManualInspectionSampleView._offsetWriteBusy |
| CurrentSampleOffsetPreview | MethodDeclaration | L20–22 | System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>? Drilling.UI.Views.CManualInspectionSampleView.CurrentSampleOffsetPreview() |
| CurrentSampleOffsetWritePreview | MethodDeclaration | L24–25 | Drilling.UI.Views.CSampleOffsetApplyPreview? Drilling.UI.Views.CManualInspectionSampleView.CurrentSampleOffsetWritePreview() |
| UpdateSampleOffsetControls | MethodDeclaration | L27–53 | void Drilling.UI.Views.CManualInspectionSampleView.UpdateSampleOffsetControls(Drilling.UI.Views.CSampleReviewResultFrame?, bool) |
| OffsetCalculate_Click | MethodDeclaration | L55–88 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetCalculate_Click(object, RoutedEventArgs) |
| OffsetCalculateCancel_Click | MethodDeclaration | L90–90 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetCalculateCancel_Click(object, RoutedEventArgs) |
| OffsetCalculationMethod_SelectionChanged | MethodDeclaration | L91–91 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetCalculationMethod_SelectionChanged(object, SelectionChangedEventArgs) |
| CancelSampleOffsetPreview | MethodDeclaration | L93–98 | void Drilling.UI.Views.CManualInspectionSampleView.CancelSampleOffsetPreview() |
| ClearSampleOffsetPreview | MethodDeclaration | L100–106 | void Drilling.UI.Views.CManualInspectionSampleView.ClearSampleOffsetPreview() |
| OffsetReplacePreview_Click | MethodDeclaration | L108–109 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetReplacePreview_Click(object, RoutedEventArgs) |
| OffsetAccumulatePreview_Click | MethodDeclaration | L111–112 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetAccumulatePreview_Click(object, RoutedEventArgs) |
| ShowSampleOffsetWritePreview | MethodDeclaration | L114–144 | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.ShowSampleOffsetWritePreview(Drilling.UI.Views.ENSampleOffsetApplyMode) |
| OffsetApply_Click | MethodDeclaration | L146–178 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetApply_Click(object, RoutedEventArgs) |
| OffsetRollback_Click | MethodDeclaration | L180–180 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetRollback_Click(object, RoutedEventArgs) |
| OffsetInit_Click | MethodDeclaration | L181–181 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetInit_Click(object, RoutedEventArgs) |
| RunSampleOffsetHistoryAction | MethodDeclaration | L183–208 | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.RunSampleOffsetHistoryAction(bool) |
| OverlaySampleOffsetWritePreview | MethodDeclaration | L210–221 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.OverlaySampleOffsetWritePreview(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>, Drilling.UI.Views.CSampleOffsetApplyPreview) |
| OverlaySampleOffsetPreview | MethodDeclaration | L223–236 | Drilling.UI.Views.CManualInspectionUiPoint[] Drilling.UI.Views.CManualInspectionSampleView.OverlaySampleOffsetPreview(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `ToString` · L11–11

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:11–11](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L11-L11)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionSampleView.OffsetMethodChoice.ToString() |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:172:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `DirectOffsetMethod` · L13–13

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L13-L13)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionSampleView.OffsetMethodChoice Drilling.UI.Views.CManualInspectionSampleView.DirectOffsetMethod |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionSampleView.OffsetMethodChoice |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:115:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 13 | new | resolved | Drilling.UI.Views.CManualInspectionSampleView.OffsetMethodChoice.OffsetMethodChoice(Drilling.UI.Views.ENSampleOffsetMethod, string) · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:9 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(ENSampleOffsetMethod.Direct, "1:1") |
| 13 | variable-initializer | 변수의 초기값을 지정합니다: DirectOffsetMethod = new(ENSampleOffsetMethod.Direct, "1:1") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_offsetDropdownMethod` · L14–14

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L14-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.ENSampleOffsetMethod? Drilling.UI.Views.CManualInspectionSampleView._offsetDropdownMethod |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.ENSampleOffsetMethod? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:115:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_offsetCalculation` · L15–15

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.CancellationTokenSource? Drilling.UI.Views.CManualInspectionSampleView._offsetCalculation |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Threading.CancellationTokenSource? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:115:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_offsetPreview` · L16–16

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (Drilling.UI.Views.CSampleReviewResultFrame Frame, System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset> Values)? Drilling.UI.Views.CManualInspectionSampleView._offsetPreview |
| 접근/수식자 | Private / private |
| 반환/값 타입 | (Drilling.UI.Views.CSampleReviewResultFrame Frame, System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset> Values)? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:115:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_offsetWritePreview` · L17–17

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleOffsetApplyPreview? Drilling.UI.Views.CManualInspectionSampleView._offsetWritePreview |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CSampleOffsetApplyPreview? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:115:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_offsetWriteBusy` · L18–18

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L18-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionSampleView._offsetWriteBusy |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:115:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CurrentSampleOffsetPreview` · L20–22

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:20–22](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L20-L22)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>? Drilling.UI.Views.CManualInspectionSampleView.CurrentSampleOffsetPreview() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:115:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L25-L25) | CurrentSampleOffsetPreview | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:64–64](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L64-L64) | CurrentSampleOffsetPreview | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:118–118](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L118-L118) | CurrentSampleOffsetPreview | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:130–130](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L130-L130) | CurrentSampleOffsetPreview | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:188–188](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L188-L188) | CurrentSampleOffsetPreview | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L14-L14) | CurrentSampleOffsetPreview | False |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:129–129](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L129-L129) | CurrentSampleOffsetPreview | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:351–351](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L351-L351) | CurrentSampleOffsetPreview | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1155–1155](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1155-L1155) | CurrentSampleOffsetPreview | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 21 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 21 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1055 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(preview.Frame, CurrentLoadedSampleResult()) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 21 | conditional-expression | 조건에 따라 결과식을 선택합니다: _inspectionMode == ResultEditMode && _offsetPreview is { } preview && ReferenceEquals(preview.Frame, CurrentLoadedSampleResult()) ? preview.Values : null |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CurrentSampleOffsetWritePreview` · L24–25

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:24–25](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L24-L25)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleOffsetApplyPreview? Drilling.UI.Views.CManualInspectionSampleView.CurrentSampleOffsetWritePreview() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CSampleOffsetApplyPreview? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:115:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:46–46](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L46-L46) | CurrentSampleOffsetWritePreview | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:150–150](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L150-L150) | CurrentSampleOffsetWritePreview | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:162–162](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L162-L162) | CurrentSampleOffsetWritePreview | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1147–1147](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1147-L1147) | CurrentSampleOffsetWritePreview | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 25 | CurrentSampleOffsetPreview | resolved | System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>? Drilling.UI.Views.CManualInspectionSampleView.CurrentSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:20 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentSampleOffsetPreview() |
| 25 | conditional-expression | 조건에 따라 결과식을 선택합니다: CurrentSampleOffsetPreview() is not null ? _offsetWritePreview : null |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateSampleOffsetControls` · L27–53

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:27–53](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L27-L53)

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
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:64–64](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L64-L64) | UpdateSampleOffsetControls | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:126–126](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L126-L126) | UpdateSampleOffsetControls | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:154–154](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L154-L154) | UpdateSampleOffsetControls | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:188–188](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L188-L188) | UpdateSampleOffsetControls | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1284–1284](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1284-L1284) | UpdateSampleOffsetControls | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 35 | new OffsetMethodChoice | resolved | Drilling.UI.Views.CManualInspectionSampleView.OffsetMethodChoice.OffsetMethodChoice(Drilling.UI.Views.ENSampleOffsetMethod, string) · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:9 |
| 36 | new OffsetMethodChoice | resolved | Drilling.UI.Views.CManualInspectionSampleView.OffsetMethodChoice.OffsetMethodChoice(Drilling.UI.Views.ENSampleOffsetMethod, string) · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:9 |
| 46 | CurrentSampleOffsetWritePreview | resolved | Drilling.UI.Views.CSampleOffsetApplyPreview? Drilling.UI.Views.CManualInspectionSampleView.CurrentSampleOffsetWritePreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:24 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 29 | local-declaration | 지역 변수를 선언합니다: var method = frame?.NativeOffsetMethod; |
| 29 | variable-initializer | 변수의 초기값을 지정합니다: method = frame?.NativeOffsetMethod |
| 30 | if | 조건에 따라 분기합니다: if (method != _offsetDropdownMethod) |
| 32 | assignment | 값을 대상에 대입합니다: _offsetDropdownMethod = method |
| 33 | assignment | 값을 대상에 대입합니다: OffsetCalculationMethodSelector.ItemsSource = method switch { ENSampleOffsetMethod.Rough => new[] { new OffsetMethodChoice(method.Value, "ROUGH"), DirectOffsetMethod }, ENSampleOffsetMethod.Fine => new[] { new OffsetMethodChoice(m |
| 33 | switch-expression | 값별 결과식을 선택합니다: method switch { ENSampleOffsetMethod.Rough => new[] { new OffsetMethodChoice(method.Value, "ROUGH"), DirectOffsetMethod }, ENSampleOffsetMethod.Fine => new[] { new OffsetMethodChoice(method.Value, "FINE"), DirectOffsetMethod }, EN |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new OffsetMethodChoice(method.Value, "ROUGH") |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new OffsetMethodChoice(method.Value, "FINE") |
| 40 | assignment | 값을 대상에 대입합니다: OffsetCalculationMethodSelector.SelectedIndex = frame is null ? -1 : 0 |
| 40 | conditional-expression | 조건에 따라 결과식을 선택합니다: frame is null ? -1 : 0 |
| 42 | local-declaration | 지역 변수를 선언합니다: var available = frame is not null && !_offsetWriteBusy; |
| 42 | variable-initializer | 변수의 초기값을 지정합니다: available = frame is not null && !_offsetWriteBusy |
| 43 | assignment | 값을 대상에 대입합니다: OffsetCalculationMethodSelector.IsEnabled = OffsetCalculateButton.IsEnabled = available && _offsetCalculation is null |
| 43 | assignment | 값을 대상에 대입합니다: OffsetCalculateButton.IsEnabled = available && _offsetCalculation is null |
| 44 | assignment | 값을 대상에 대입합니다: OffsetCalculateCancelButton.IsEnabled = available |
| 45 | assignment | 값을 대상에 대입합니다: OffsetCalculateButton.Tag = showingPreview ? "ActivePreview" : null |
| 45 | conditional-expression | 조건에 따라 결과식을 선택합니다: showingPreview ? "ActivePreview" : null |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentSampleOffsetWritePreview() |
| 46 | local-declaration | 지역 변수를 선언합니다: var previewMode = CurrentSampleOffsetWritePreview()?.Mode; |
| 46 | variable-initializer | 변수의 초기값을 지정합니다: previewMode = CurrentSampleOffsetWritePreview()?.Mode |
| 47 | assignment | 값을 대상에 대입합니다: OffsetReplacePreviewButton.IsEnabled = OffsetAccumulatePreviewButton.IsEnabled = available && showingPreview && _offsetCalculation is null |
| 47 | assignment | 값을 대상에 대입합니다: OffsetAccumulatePreviewButton.IsEnabled = available && showingPreview && _offsetCalculation is null |
| 48 | assignment | 값을 대상에 대입합니다: OffsetReplacePreviewButton.Tag = previewMode == ENSampleOffsetApplyMode.Replace ? "ActivePreview" : null |
| 48 | conditional-expression | 조건에 따라 결과식을 선택합니다: previewMode == ENSampleOffsetApplyMode.Replace ? "ActivePreview" : null |
| 49 | assignment | 값을 대상에 대입합니다: OffsetAccumulatePreviewButton.Tag = previewMode == ENSampleOffsetApplyMode.Accumulate ? "ActivePreview" : null |
| 49 | conditional-expression | 조건에 따라 결과식을 선택합니다: previewMode == ENSampleOffsetApplyMode.Accumulate ? "ActivePreview" : null |
| 50 | assignment | 값을 대상에 대입합니다: OffsetApplyButton.IsEnabled = OffsetReplacePreviewButton.IsEnabled && previewMode is not null |
| 51 | assignment | 값을 대상에 대입합니다: OffsetRollbackButton.IsEnabled = OffsetInitButton.IsEnabled = !_offsetWriteBusy |
| 51 | assignment | 값을 대상에 대입합니다: OffsetInitButton.IsEnabled = !_offsetWriteBusy |
| 52 | assignment | 값을 대상에 대입합니다: InspectionBasisMode.IsEnabled = OnlyNgBasisMode.IsEnabled = ResultLevelBasisMode.IsEnabled = ResultLevelSelector.IsEnabled = !showingPreview |
| 52 | assignment | 값을 대상에 대입합니다: OnlyNgBasisMode.IsEnabled = ResultLevelBasisMode.IsEnabled = ResultLevelSelector.IsEnabled = !showingPreview |
| 52 | assignment | 값을 대상에 대입합니다: ResultLevelBasisMode.IsEnabled = ResultLevelSelector.IsEnabled = !showingPreview |
| 52 | assignment | 값을 대상에 대입합니다: ResultLevelSelector.IsEnabled = !showingPreview |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateSampleOffsetControls"]
 N0["L30 if"]
 M -->|포함| N0
 N1["L33 switch-expression"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OffsetCalculate_Click` · L55–88

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:55–88](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L55-L88)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetCalculate_Click(object, RoutedEventArgs) |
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
| 59 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1055 |
| 61 | new CancellationTokenSource | resolved | System.Threading.CancellationTokenSource.CancellationTokenSource() |
| 64 | UpdateSampleOffsetControls | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateSampleOffsetControls(Drilling.UI.Views.CSampleReviewResultFrame?, bool) · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:27 |
| 64 | CurrentSampleOffsetPreview | resolved | System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>? Drilling.UI.Views.CManualInspectionSampleView.CurrentSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:20 |
| 67 | provider.CalculateSampleOffsetPreviewAsync | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>> Drilling.UI.Views.ISampleInspectionPreviewProvider.CalculateSampleOffsetPreviewAsync(Drilling.UI.Views.CSampleReviewResultFrame, Drilling.UI.Views.ENSampleOffsetMethod, System.Threading.CancellationToken) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:115 |
| 69 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 69 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 69 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1055 |
| 72 | SetResultMode | resolved | void Drilling.UI.Views.CManualInspectionSampleView.SetResultMode(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:694 |
| 78 | CRecipeConfirmDialog.ShowWarning | candidate | OverloadResolutionFailure |
| 78 | Window.GetWindow | unresolved | None |
| 82 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 85 | RefreshMaps | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1138 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 57 | if | 조건에 따라 분기합니다: if (_inspectionMode != ResultEditMode &#124;&#124; _offsetCalculation is not null &#124;&#124; _sampleResultPending &#124;&#124; _offsetWriteBusy &#124;&#124; InspectionPreviewProvider is not { IsSampleReviewActive: false } provider &#124;&#124; CurrentLoadedSampleResult() …) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 60 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CancellationTokenSource() |
| 61 | using-declaration | 정리할 자원을 선언합니다: using var cancellation = new CancellationTokenSource(); |
| 61 | variable-initializer | 변수의 초기값을 지정합니다: cancellation = new CancellationTokenSource() |
| 62 | assignment | 값을 대상에 대입합니다: _offsetCalculation = cancellation |
| 63 | assignment | 값을 대상에 대입합니다: menu.IsOpen = false |
| 63 | if | 조건에 따라 분기합니다: if (ResultMap.ContextMenu is { IsOpen: true } menu) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateSampleOffsetControls(frame, CurrentSampleOffsetPreview() is not null) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentSampleOffsetPreview() |
| 65 | try | 예외 처리 범위입니다: try |
| 67 | await | 비동기 완료를 기다립니다: await provider.CalculateSampleOffsetPreviewAsync(frame, choice.Method, cancellation.Token) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: provider.CalculateSampleOffsetPreviewAsync(frame, choice.Method, cancellation.Token) |
| 67 | local-declaration | 지역 변수를 선언합니다: var values = await provider.CalculateSampleOffsetPreviewAsync(frame, choice.Method, cancellation.Token); |
| 67 | variable-initializer | 변수의 초기값을 지정합니다: values = await provider.CalculateSampleOffsetPreviewAsync(frame, choice.Method, cancellation.Token) |
| 68 | if | 조건에 따라 분기합니다: if (cancellation.IsCancellationRequested &#124;&#124; !IsLoaded &#124;&#124; _inspectionMode != ResultEditMode &#124;&#124; !ReferenceEquals(provider, InspectionPreviewProvider) &#124;&#124; !ReferenceEquals(frame, CurrentLoadedSampleResult())) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(provider, InspectionPreviewProvider) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(frame, CurrentLoadedSampleResult()) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 69 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 70 | assignment | 값을 대상에 대입합니다: _offsetPreview = (frame, values) |
| 71 | assignment | 값을 대상에 대입합니다: _offsetWritePreview = null |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetResultMode(false) |
| 74 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) when (cancellation.IsCancellationRequested) |
| 75 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 77 | if | 조건에 따라 분기합니다: if (!cancellation.IsCancellationRequested && IsLoaded) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowWarning("OFFSET 계산", error.Message, Window.GetWindow(this)) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Window.GetWindow(this) |
| 80 | finally | 종료 정리 구간입니다: finally |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_offsetCalculation, cancellation) |
| 82 | if | 조건에 따라 분기합니다: if (ReferenceEquals(_offsetCalculation, cancellation)) |
| 84 | assignment | 값을 대상에 대입합니다: _offsetCalculation = null |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMaps() |
| 85 | if | 조건에 따라 분기합니다: if (IsLoaded) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OffsetCalculate_Click"]
 N0["L57 if"]
 M -->|포함| N0
 N1["L63 if"]
 M -->|포함| N1
 N2["L65 try"]
 M -->|포함| N2
 N3["L68 if"]
 N2 -->|포함| N3
 N4["L74 catch"]
 N2 -->|포함| N4
 N5["L75 catch"]
 N2 -->|포함| N5
 N6["L77 if"]
 N5 -->|포함| N6
 N7["L80 finally"]
 N2 -->|포함| N7
 N8["L82 if"]
 N7 -->|포함| N8
 N9["L85 if"]
 N8 -->|포함| N9
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OffsetCalculateCancel_Click` · L90–90

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:90–90](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L90-L90)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetCalculateCancel_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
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
| 90 | CancelSampleOffsetPreview | resolved | void Drilling.UI.Views.CManualInspectionSampleView.CancelSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:93 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelSampleOffsetPreview() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OffsetCalculationMethod_SelectionChanged` · L91–91

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L91-L91)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.OffsetCalculationMethod_SelectionChanged(object, SelectionChangedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:115:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | SelectionChangedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 91 | CancelSampleOffsetPreview | resolved | void Drilling.UI.Views.CManualInspectionSampleView.CancelSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:93 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelSampleOffsetPreview() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CancelSampleOffsetPreview` · L93–98

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:93–98](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L93-L98)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.CancelSampleOffsetPreview() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:115:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:90–90](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L90-L90) | CancelSampleOffsetPreview | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L91-L91) | CancelSampleOffsetPreview | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 96 | ClearSampleOffsetPreview | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ClearSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:100 |
| 97 | RefreshMaps | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1138 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 95 | if | 조건에 따라 분기합니다: if (_offsetWriteBusy &#124;&#124; (_offsetPreview is null && _offsetCalculation is null)) |
| 95 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearSampleOffsetPreview() |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMaps() |
| 97 | if | 조건에 따라 분기합니다: if (IsLoaded) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CancelSampleOffsetPreview"]
 N0["L95 if"]
 M -->|포함| N0
 N1["L97 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ClearSampleOffsetPreview` · L100–106

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:100–106](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L100-L106)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionSampleView.ClearSampleOffsetPreview() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:115:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:96–96](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L96-L96) | ClearSampleOffsetPreview | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:193–193](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L193-L193) | ClearSampleOffsetPreview | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:161–161](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L161-L161) | ClearSampleOffsetPreview | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:248–248](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L248-L248) | ClearSampleOffsetPreview | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:394–394](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L394-L394) | ClearSampleOffsetPreview | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1035–1035](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1035-L1035) | ClearSampleOffsetPreview | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 102 | .Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Cancel() |
| 103 | assignment | 값을 대상에 대입합니다: _offsetCalculation = null |
| 104 | assignment | 값을 대상에 대입합니다: _offsetPreview = null |
| 105 | assignment | 값을 대상에 대입합니다: _offsetWritePreview = null |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OffsetReplacePreview_Click` · L108–109

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:108–109](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L108-L109)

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
| 109 | ShowSampleOffsetWritePreview | resolved | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.ShowSampleOffsetWritePreview(Drilling.UI.Views.ENSampleOffsetApplyMode) · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:114 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 109 | await | 비동기 완료를 기다립니다: await ShowSampleOffsetWritePreview(ENSampleOffsetApplyMode.Replace) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowSampleOffsetWritePreview(ENSampleOffsetApplyMode.Replace) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OffsetAccumulatePreview_Click` · L111–112

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:111–112](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L111-L112)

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
| 112 | ShowSampleOffsetWritePreview | resolved | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.ShowSampleOffsetWritePreview(Drilling.UI.Views.ENSampleOffsetApplyMode) · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:114 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 112 | await | 비동기 완료를 기다립니다: await ShowSampleOffsetWritePreview(ENSampleOffsetApplyMode.Accumulate) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowSampleOffsetWritePreview(ENSampleOffsetApplyMode.Accumulate) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ShowSampleOffsetWritePreview` · L114–144

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:114–144](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L114-L144)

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
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:109–109](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L109-L109) | ShowSampleOffsetWritePreview | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:112–112](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L112-L112) | ShowSampleOffsetWritePreview | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 117 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1055 |
| 118 | CurrentSampleOffsetPreview | resolved | System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>? Drilling.UI.Views.CManualInspectionSampleView.CurrentSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:20 |
| 122 | RefreshMaps | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1138 |
| 126 | UpdateSampleOffsetControls | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateSampleOffsetControls(Drilling.UI.Views.CSampleReviewResultFrame?, bool) · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:27 |
| 129 | provider.BuildSampleOffsetApplyPreviewAsync | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.UI.Views.CSampleOffsetApplyPreview> Drilling.UI.Views.ISampleInspectionPreviewProvider.BuildSampleOffsetApplyPreviewAsync(Drilling.UI.Views.CSampleReviewResultFrame, System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>, Drilling.UI.Views.ENSampleOffsetApplyMode) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:117 |
| 130 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 130 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1055 |
| 130 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 130 | CurrentSampleOffsetPreview | resolved | System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>? Drilling.UI.Views.CManualInspectionSampleView.CurrentSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:20 |
| 132 | SetOffsetCollapsed | resolved | void Drilling.UI.Views.CManualInspectionSampleView.SetOffsetCollapsed(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:706 |
| 133 | SetOffsetMode | resolved | void Drilling.UI.Views.CManualInspectionSampleView.SetOffsetMode(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:700 |
| 137 | CRecipeConfirmDialog.ShowWarning | candidate | OverloadResolutionFailure |
| 137 | Window.GetWindow | unresolved | None |
| 142 | RefreshMaps | resolved | void Drilling.UI.Views.CManualInspectionSampleView.RefreshMaps() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1138 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 116 | if | 조건에 따라 분기합니다: if (_offsetWriteBusy &#124;&#124; _offsetCalculation is not null &#124;&#124; _sampleResultPending &#124;&#124; InspectionPreviewProvider is not { } provider &#124;&#124; CurrentLoadedSampleResult() is not { } frame &#124;&#124; CurrentSampleOffsetPreview() is not { } calcu…) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentSampleOffsetPreview() |
| 118 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 119 | if | 조건에 따라 분기합니다: if (_offsetWritePreview?.Mode == mode) |
| 121 | assignment | 값을 대상에 대입합니다: _offsetWritePreview = null |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMaps() |
| 123 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 125 | assignment | 값을 대상에 대입합니다: _offsetWriteBusy = true |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateSampleOffsetControls(frame, showingPreview: true) |
| 127 | try | 예외 처리 범위입니다: try |
| 129 | await | 비동기 완료를 기다립니다: await provider.BuildSampleOffsetApplyPreviewAsync(frame, calculated, mode) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: provider.BuildSampleOffsetApplyPreviewAsync(frame, calculated, mode) |
| 129 | local-declaration | 지역 변수를 선언합니다: var preview = await provider.BuildSampleOffsetApplyPreviewAsync(frame, calculated, mode); |
| 129 | variable-initializer | 변수의 초기값을 지정합니다: preview = await provider.BuildSampleOffsetApplyPreviewAsync(frame, calculated, mode) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(frame, CurrentLoadedSampleResult()) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(calculated, CurrentSampleOffsetPreview()) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentSampleOffsetPreview() |
| 130 | if | 조건에 따라 분기합니다: if (!IsLoaded &#124;&#124; !ReferenceEquals(frame, CurrentLoadedSampleResult()) &#124;&#124; !ReferenceEquals(calculated, CurrentSampleOffsetPreview())) |
| 130 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 131 | assignment | 값을 대상에 대입합니다: _offsetWritePreview = preview |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetOffsetCollapsed(false) |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetOffsetMode(false) |
| 135 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowWarning("OFFSET 미리보기", error.Message, Window.GetWindow(this)) |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Window.GetWindow(this) |
| 137 | if | 조건에 따라 분기합니다: if (IsLoaded) |
| 139 | finally | 종료 정리 구간입니다: finally |
| 141 | assignment | 값을 대상에 대입합니다: _offsetWriteBusy = false |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMaps() |
| 142 | if | 조건에 따라 분기합니다: if (IsLoaded) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ShowSampleOffsetWritePreview"]
 N0["L116 if"]
 M -->|포함| N0
 N1["L119 if"]
 M -->|포함| N1
 N2["L127 try"]
 M -->|포함| N2
 N3["L130 if"]
 N2 -->|포함| N3
 N4["L135 catch"]
 N2 -->|포함| N4
 N5["L137 if"]
 N4 -->|포함| N5
 N6["L139 finally"]
 N2 -->|포함| N6
 N7["L142 if"]
 N6 -->|포함| N7
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OffsetApply_Click` · L146–178

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:146–178](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L146-L178)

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
| 150 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1055 |
| 150 | CurrentSampleOffsetWritePreview | resolved | Drilling.UI.Views.CSampleOffsetApplyPreview? Drilling.UI.Views.CManualInspectionSampleView.CurrentSampleOffsetWritePreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:24 |
| 154 | UpdateSampleOffsetControls | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateSampleOffsetControls(Drilling.UI.Views.CSampleReviewResultFrame?, bool) · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:27 |
| 158 | new CRecipeConfirmDialog | candidate | NotCreatable |
| 160 | Window.GetWindow | unresolved | None |
| 161 | dialog.ShowDialog | unresolved | None |
| 161 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 162 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 162 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1055 |
| 162 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 162 | CurrentSampleOffsetWritePreview | resolved | Drilling.UI.Views.CSampleOffsetApplyPreview? Drilling.UI.Views.CManualInspectionSampleView.CurrentSampleOffsetWritePreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:24 |
| 164 | provider.SaveSampleOffsetApplyPreviewAsync | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<string?> Drilling.UI.Views.ISampleInspectionPreviewProvider.SaveSampleOffsetApplyPreviewAsync(Drilling.UI.Views.CSampleReviewResultFrame, Drilling.UI.Views.CSampleOffsetApplyPreview) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:119 |
| 170 | CRecipeConfirmDialog.ShowWarning | candidate | OverloadResolutionFailure |
| 170 | Window.GetWindow | unresolved | None |
| 176 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:233 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 148 | if | 조건에 따라 분기합니다: if (_offsetWriteBusy &#124;&#124; _offsetCalculation is not null &#124;&#124; _sampleResultPending &#124;&#124; InspectionPreviewProvider is not { IsSampleReviewActive: false } provider &#124;&#124; CurrentLoadedSampleResult() is not { } frame &#124;&#124; CurrentSampleOffs…) |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentSampleOffsetWritePreview() |
| 151 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 152 | assignment | 값을 대상에 대입합니다: _offsetWriteBusy = true |
| 153 | assignment | 값을 대상에 대입합니다: InspectionModeSelector.IsEnabled = ResultEditFilesPanel.IsEnabled = false |
| 153 | assignment | 값을 대상에 대입합니다: ResultEditFilesPanel.IsEnabled = false |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateSampleOffsetControls(frame, showingPreview: true) |
| 155 | try | 예외 처리 범위입니다: try |
| 157 | conditional-expression | 조건에 따라 결과식을 선택합니다: preview.Mode == ENSampleOffsetApplyMode.Replace ? "갱신" : "누적" |
| 157 | local-declaration | 지역 변수를 선언합니다: var mode = preview.Mode == ENSampleOffsetApplyMode.Replace ? "갱신" : "누적"; |
| 157 | variable-initializer | 변수의 초기값을 지정합니다: mode = preview.Mode == ENSampleOffsetApplyMode.Replace ? "갱신" : "누적" |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CRecipeConfirmDialog("OFFSET 적용", $"계산 방식: {choice.Label}\n적용 방식: {mode}\n\n현재 미리보기 값을 새 Review Offset으로 적용하시겠습니까?", "적용", useDangerStyle: false) { Owner = Window.GetWindow(this) } |
| 158 | local-declaration | 지역 변수를 선언합니다: var dialog = new CRecipeConfirmDialog("OFFSET 적용", $"계산 방식: {choice.Label}\n적용 방식: {mode}\n\n현재 미리보기 값을 새 Review Offset으로 적용하시겠습니까?", "적용", useDangerStyle: false) { Owner = Window.GetWindow(this) }; |
| 158 | variable-initializer | 변수의 초기값을 지정합니다: dialog = new CRecipeConfirmDialog("OFFSET 적용", $"계산 방식: {choice.Label}\n적용 방식: {mode}\n\n현재 미리보기 값을 새 Review Offset으로 적용하시겠습니까?", "적용", useDangerStyle: false) { Owner = Window.GetWindow(this) } |
| 160 | assignment | 값을 대상에 대입합니다: Owner = Window.GetWindow(this) |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Window.GetWindow(this) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dialog.ShowDialog() |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(provider, InspectionPreviewProvider) |
| 161 | if | 조건에 따라 분기합니다: if (dialog.ShowDialog() != true &#124;&#124; !IsLoaded &#124;&#124; !ReferenceEquals(provider, InspectionPreviewProvider) &#124;&#124; !ReferenceEquals(frame, CurrentLoadedSampleResult()) &#124;&#124; !ReferenceEquals(preview, CurrentSampleOffsetWritePreview())) |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(frame, CurrentLoadedSampleResult()) |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(preview, CurrentSampleOffsetWritePreview()) |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentSampleOffsetWritePreview() |
| 162 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 164 | await | 비동기 완료를 기다립니다: await provider.SaveSampleOffsetApplyPreviewAsync(frame, preview) |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: provider.SaveSampleOffsetApplyPreviewAsync(frame, preview) |
| 164 | if | 조건에 따라 분기합니다: if (await provider.SaveSampleOffsetApplyPreviewAsync(frame, preview) is not null) |
| 165 | assignment | 값을 대상에 대입합니다: _offsetWritePreview = null |
| 167 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 169 | assignment | 값을 대상에 대입합니다: _offsetWritePreview = null |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowWarning("OFFSET 적용", error.Message, Window.GetWindow(this)) |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Window.GetWindow(this) |
| 170 | if | 조건에 따라 분기합니다: if (IsLoaded) |
| 172 | finally | 종료 정리 구간입니다: finally |
| 174 | assignment | 값을 대상에 대입합니다: _offsetWriteBusy = false |
| 175 | assignment | 값을 대상에 대입합니다: InspectionModeSelector.IsEnabled = ResultEditFilesPanel.IsEnabled = true |
| 175 | assignment | 값을 대상에 대입합니다: ResultEditFilesPanel.IsEnabled = true |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 176 | if | 조건에 따라 분기합니다: if (IsLoaded) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OffsetApply_Click"]
 N0["L148 if"]
 M -->|포함| N0
 N1["L155 try"]
 M -->|포함| N1
 N2["L161 if"]
 N1 -->|포함| N2
 N3["L164 if"]
 N1 -->|포함| N3
 N4["L167 catch"]
 N1 -->|포함| N4
 N5["L170 if"]
 N4 -->|포함| N5
 N6["L172 finally"]
 N1 -->|포함| N6
 N7["L176 if"]
 N6 -->|포함| N7
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OffsetRollback_Click` · L180–180

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:180–180](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L180-L180)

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
| 180 | RunSampleOffsetHistoryAction | resolved | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.RunSampleOffsetHistoryAction(bool) · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:183 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 180 | await | 비동기 완료를 기다립니다: await RunSampleOffsetHistoryAction(false) |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunSampleOffsetHistoryAction(false) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OffsetInit_Click` · L181–181

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:181–181](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L181-L181)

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
| 181 | RunSampleOffsetHistoryAction | resolved | System.Threading.Tasks.Task Drilling.UI.Views.CManualInspectionSampleView.RunSampleOffsetHistoryAction(bool) · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:183 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 181 | await | 비동기 완료를 기다립니다: await RunSampleOffsetHistoryAction(true) |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunSampleOffsetHistoryAction(true) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunSampleOffsetHistoryAction` · L183–208

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:183–208](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L183-L208)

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
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:180–180](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L180-L180) | RunSampleOffsetHistoryAction | False |
| [Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:181–181](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L181-L181) | RunSampleOffsetHistoryAction | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 188 | UpdateSampleOffsetControls | resolved | void Drilling.UI.Views.CManualInspectionSampleView.UpdateSampleOffsetControls(Drilling.UI.Views.CSampleReviewResultFrame?, bool) · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:27 |
| 188 | CurrentLoadedSampleResult | resolved | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Views.CManualInspectionSampleView.CurrentLoadedSampleResult() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1055 |
| 188 | CurrentSampleOffsetPreview | resolved | System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>? Drilling.UI.Views.CManualInspectionSampleView.CurrentSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:20 |
| 191 | provider.RunSampleOffsetHistoryActionAsync | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<bool> Drilling.UI.Views.ISampleInspectionPreviewProvider.RunSampleOffsetHistoryActionAsync(bool) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:120 |
| 193 | ClearSampleOffsetPreview | resolved | void Drilling.UI.Views.CManualInspectionSampleView.ClearSampleOffsetPreview() · Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:100 |
| 194 | SetOffsetCollapsed | resolved | void Drilling.UI.Views.CManualInspectionSampleView.SetOffsetCollapsed(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:706 |
| 195 | SetOffsetMode | resolved | void Drilling.UI.Views.CManualInspectionSampleView.SetOffsetMode(bool) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:700 |
| 200 | CRecipeConfirmDialog.ShowWarning | candidate | OverloadResolutionFailure |
| 200 | Window.GetWindow | unresolved | None |
| 206 | Refresh | resolved | void Drilling.UI.Views.CManualInspectionSampleView.Refresh() · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:233 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 185 | if | 조건에 따라 분기합니다: if (_offsetWriteBusy &#124;&#124; InspectionPreviewProvider is not { } provider) |
| 185 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 186 | assignment | 값을 대상에 대입합니다: _offsetWriteBusy = true |
| 187 | assignment | 값을 대상에 대입합니다: InspectionModeSelector.IsEnabled = ResultEditFilesPanel.IsEnabled = false |
| 187 | assignment | 값을 대상에 대입합니다: ResultEditFilesPanel.IsEnabled = false |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateSampleOffsetControls(CurrentLoadedSampleResult(), CurrentSampleOffsetPreview() is not null) |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentLoadedSampleResult() |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CurrentSampleOffsetPreview() |
| 189 | try | 예외 처리 범위입니다: try |
| 191 | await | 비동기 완료를 기다립니다: await provider.RunSampleOffsetHistoryActionAsync(initialize) |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: provider.RunSampleOffsetHistoryActionAsync(initialize) |
| 191 | if | 조건에 따라 분기합니다: if (await provider.RunSampleOffsetHistoryActionAsync(initialize)) |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearSampleOffsetPreview() |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetOffsetCollapsed(false) |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetOffsetMode(false) |
| 198 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowWarning(initialize ? "OFFSET INIT" : "OFFSET 롤백", error.Message, Window.GetWindow(this)) |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Window.GetWindow(this) |
| 200 | conditional-expression | 조건에 따라 결과식을 선택합니다: initialize ? "OFFSET INIT" : "OFFSET 롤백" |
| 200 | if | 조건에 따라 분기합니다: if (IsLoaded) |
| 202 | finally | 종료 정리 구간입니다: finally |
| 204 | assignment | 값을 대상에 대입합니다: _offsetWriteBusy = false |
| 205 | assignment | 값을 대상에 대입합니다: InspectionModeSelector.IsEnabled = ResultEditFilesPanel.IsEnabled = true |
| 205 | assignment | 값을 대상에 대입합니다: ResultEditFilesPanel.IsEnabled = true |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 206 | if | 조건에 따라 분기합니다: if (IsLoaded) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunSampleOffsetHistoryAction"]
 N0["L185 if"]
 M -->|포함| N0
 N1["L189 try"]
 M -->|포함| N1
 N2["L191 if"]
 N1 -->|포함| N2
 N3["L198 catch"]
 N1 -->|포함| N3
 N4["L200 if"]
 N3 -->|포함| N4
 N5["L202 finally"]
 N1 -->|포함| N5
 N6["L206 if"]
 N5 -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OverlaySampleOffsetWritePreview` · L210–221

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:210–221](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L210-L221)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1148–1148](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1148-L1148) | OverlaySampleOffsetWritePreview | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 211 | points.Select(point => { var value = preview.Offsets.GetValueOrDefault(SamplePointId(point)); return point with { BaseXUm = value?.XUm ?? 0, BaseYUm = value?.YUm ?? 0, HasAppliedOffset = value is { IsInitialized: false }, IsMeasurementOffsetInitialized = value?.IsInitialized == true }; }).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 211 | points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 213 | preview.Offsets.GetValueOrDefault | resolved | Drilling.UI.Views.CSampleOffsetDisplayValue? System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleOffsetDisplayValue>.GetValueOrDefault<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleOffsetDisplayValue>(Drilling.UI.Views.CSampleReviewPointId) |
| 213 | SamplePointId | resolved | Drilling.UI.Views.CSampleReviewPointId Drilling.UI.Views.CManualInspectionSampleView.SamplePointId(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1052 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => { var value = preview.Offsets.GetValueOrDefault(SamplePointId(point)); return point with { BaseXUm = value?.XUm ?? 0, BaseYUm = value?.YUm ?? 0, HasAppliedOffset = value is { IsInitialized: false }… |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => { var value = preview.Offsets.GetValueOrDefault(SamplePointId(point)); return point with { BaseXUm = value?.XUm ?? 0, BaseYUm = value?.YUm ?? 0, HasAppliedOffset = value is { IsInitialized: false }… |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: preview.Offsets.GetValueOrDefault(SamplePointId(point)) |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SamplePointId(point) |
| 213 | local-declaration | 지역 변수를 선언합니다: var value = preview.Offsets.GetValueOrDefault(SamplePointId(point)); |
| 213 | variable-initializer | 변수의 초기값을 지정합니다: value = preview.Offsets.GetValueOrDefault(SamplePointId(point)) |
| 214 | return | 호출자에게 값 또는 제어를 반환합니다: return point with { BaseXUm = value?.XUm ?? 0, BaseYUm = value?.YUm ?? 0, HasAppliedOffset = value is { IsInitialized: false }, IsMeasurementOffsetInitialized = value?.IsInitialized == true }; |
| 216 | assignment | 값을 대상에 대입합니다: BaseXUm = value?.XUm ?? 0 |
| 217 | assignment | 값을 대상에 대입합니다: BaseYUm = value?.YUm ?? 0 |
| 218 | assignment | 값을 대상에 대입합니다: HasAppliedOffset = value is { IsInitialized: false } |
| 219 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized = value?.IsInitialized == true |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OverlaySampleOffsetPreview` · L223–236

[Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs:223–236](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.OffsetPreview.cs#L223-L236)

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
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1159–1159](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1159-L1159) | OverlaySampleOffsetPreview | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 224 | points.Select(point => { var value = point.IsMasked ? null : preview.GetValueOrDefault(SamplePointId(point)); return point with { WorkingJudge = value is null ? "UNMEASURED" : "OK", WorkingXUm = value?.XUm, WorkingYUm = value?.YUm, IsMeasurementOffsetInitialized = false, IsMeasurementStateCleared = false, IsProxy = false }; }).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 224 | points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 226 | preview.GetValueOrDefault | resolved | Drilling.UI.Views.CManualInspectionUiOffset? System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>.GetValueOrDefault<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CManualInspectionUiOffset>(Drilling.UI.Views.CSampleReviewPointId) |
| 226 | SamplePointId | resolved | Drilling.UI.Views.CSampleReviewPointId Drilling.UI.Views.CManualInspectionSampleView.SamplePointId(Drilling.UI.Views.CManualInspectionUiPoint) · Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1052 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => { var value = point.IsMasked ? null : preview.GetValueOrDefault(SamplePointId(point)); return point with { WorkingJudge = value is null ? "UNMEASURED" : "OK", WorkingXUm = value?.XUm, WorkingYUm = … |
| 224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => { var value = point.IsMasked ? null : preview.GetValueOrDefault(SamplePointId(point)); return point with { WorkingJudge = value is null ? "UNMEASURED" : "OK", WorkingXUm = value?.XUm, WorkingYUm = … |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: preview.GetValueOrDefault(SamplePointId(point)) |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SamplePointId(point) |
| 226 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.IsMasked ? null : preview.GetValueOrDefault(SamplePointId(point)) |
| 226 | local-declaration | 지역 변수를 선언합니다: var value = point.IsMasked ? null : preview.GetValueOrDefault(SamplePointId(point)); |
| 226 | variable-initializer | 변수의 초기값을 지정합니다: value = point.IsMasked ? null : preview.GetValueOrDefault(SamplePointId(point)) |
| 227 | return | 호출자에게 값 또는 제어를 반환합니다: return point with { WorkingJudge = value is null ? "UNMEASURED" : "OK", WorkingXUm = value?.XUm, WorkingYUm = value?.YUm, IsMeasurementOffsetInitialized = false, IsMeasurementStateCleared = false, IsProxy = false }; |
| 229 | assignment | 값을 대상에 대입합니다: WorkingJudge = value is null ? "UNMEASURED" : "OK" |
| 229 | conditional-expression | 조건에 따라 결과식을 선택합니다: value is null ? "UNMEASURED" : "OK" |
| 230 | assignment | 값을 대상에 대입합니다: WorkingXUm = value?.XUm |
| 231 | assignment | 값을 대상에 대입합니다: WorkingYUm = value?.YUm |
| 232 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized = false |
| 233 | assignment | 값을 대상에 대입합니다: IsMeasurementStateCleared = false |
| 234 | assignment | 값을 대상에 대입합니다: IsProxy = false |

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
