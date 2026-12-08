# Drilling.UI/Views/CFineGlassPreviewView.xaml.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9 |
| 원본 SHA256 | 82308283f0f7fbab5bd9ac3c5aa54f0b4ce2966a9655eeaf85bc87dbf4805a41 |
| 파일 분류 | code |
| 원본 크기/행 | 1,163 bytes / 27 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CFineGlassPreviewView.xaml.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/e117e67ccdf339c9fc8e.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CFineGlassPreviewView | ClassDeclaration | 8–27 | CFineGlassPreviewView: UserControl |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| .ctor | ConstructorDeclaration | L10–15 | Drilling.UI.Views.CFineGlassPreviewView.CFineGlassPreviewView() |
| PreviewSizeChanged | MethodDeclaration | L16–16 | void Drilling.UI.Views.CFineGlassPreviewView.PreviewSizeChanged(object, SizeChangedEventArgs) |
| PreviewScrollChanged | MethodDeclaration | L17–20 | void Drilling.UI.Views.CFineGlassPreviewView.PreviewScrollChanged(object, ScrollChangedEventArgs) |
| ResizePreview | MethodDeclaration | L21–26 | void Drilling.UI.Views.CFineGlassPreviewView.ResizePreview() |

## 멤버별 상세 계약·호출·처리 해설

### ConstructorDeclaration `.ctor` · L10–15

[Drilling.UI/Views/CFineGlassPreviewView.xaml.cs:10–15](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CFineGlassPreviewView.xaml.cs#L10-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CFineGlassPreviewView.CFineGlassPreviewView() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CFineGlassPreviewView.xaml.cs:237:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 12 | InitializeComponent | unresolved | None |
| 13 | ResizePreview | resolved | void Drilling.UI.Views.CFineGlassPreviewView.ResizePreview() · Drilling.UI/Views/CFineGlassPreviewView.xaml.cs:21 |
| 14 | ResizePreview | resolved | void Drilling.UI.Views.CFineGlassPreviewView.ResizePreview() · Drilling.UI/Views/CFineGlassPreviewView.xaml.cs:21 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InitializeComponent() |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResizePreview() |
| 13 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: DataContextChanged += (_, _) => ResizePreview() |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResizePreview() |
| 14 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: Loaded += (_, _) => ResizePreview() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PreviewSizeChanged` · L16–16

[Drilling.UI/Views/CFineGlassPreviewView.xaml.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CFineGlassPreviewView.xaml.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CFineGlassPreviewView.PreviewSizeChanged(object, SizeChangedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CFineGlassPreviewView.xaml.cs:237:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | SizeChangedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 16 | ResizePreview | resolved | void Drilling.UI.Views.CFineGlassPreviewView.ResizePreview() · Drilling.UI/Views/CFineGlassPreviewView.xaml.cs:21 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResizePreview() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PreviewScrollChanged` · L17–20

[Drilling.UI/Views/CFineGlassPreviewView.xaml.cs:17–20](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CFineGlassPreviewView.xaml.cs#L17-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CFineGlassPreviewView.PreviewScrollChanged(object, ScrollChangedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CFineGlassPreviewView.xaml.cs:237:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | ScrollChangedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 19 | ResizePreview | resolved | void Drilling.UI.Views.CFineGlassPreviewView.ResizePreview() · Drilling.UI/Views/CFineGlassPreviewView.xaml.cs:21 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResizePreview() |
| 19 | if | 조건에 따라 분기합니다: if (e.ViewportHeightChange != 0 &#124;&#124; e.ViewportWidthChange != 0) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["PreviewScrollChanged"]
 N0["L19 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResizePreview` · L21–26

[Drilling.UI/Views/CFineGlassPreviewView.xaml.cs:21–26](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CFineGlassPreviewView.xaml.cs#L21-L26)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CFineGlassPreviewView.ResizePreview() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CFineGlassPreviewView.xaml.cs:237:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CFineGlassPreviewView.xaml.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CFineGlassPreviewView.xaml.cs#L13-L13) | ResizePreview | False |
| [Drilling.UI/Views/CFineGlassPreviewView.xaml.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CFineGlassPreviewView.xaml.cs#L14-L14) | ResizePreview | False |
| [Drilling.UI/Views/CFineGlassPreviewView.xaml.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CFineGlassPreviewView.xaml.cs#L16-L16) | ResizePreview | False |
| [Drilling.UI/Views/CFineGlassPreviewView.xaml.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Views/CFineGlassPreviewView.xaml.cs#L19-L19) | ResizePreview | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 24 | panel.ResizePreview | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 23 | if | 조건에 따라 분기합니다: if (DataContext is CFineCorrectionPanel panel && FinePreviewScroll is not null) |
| 24 | conditional-expression | 조건에 따라 결과식을 선택합니다: FinePreviewScroll.ViewportWidth > 0 ? FinePreviewScroll.ViewportWidth : FinePreviewScroll.ActualWidth |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: panel.ResizePreview(FinePreviewScroll.ViewportWidth > 0 ? FinePreviewScroll.ViewportWidth : FinePreviewScroll.ActualWidth, FinePreviewScroll.ViewportHeight > 0 ? FinePreviewScroll.ViewportHeight : FinePreviewScroll.Actua… |
| 25 | conditional-expression | 조건에 따라 결과식을 선택합니다: FinePreviewScroll.ViewportHeight > 0 ? FinePreviewScroll.ViewportHeight : FinePreviewScroll.ActualHeight |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ResizePreview"]
 N0["L23 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.UI/Views/CFineGlassPreviewView.xaml.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
