# Drilling.UI/Popup/COffsetApplyProgressDialog.xaml.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 9864b096b93ac57652014d5b64393d6f3bd50097 |
| 원본 SHA256 | 26bd607097350d547d11848cf0e6ae606e5fc92f1b5562384740896eb3be9092 |
| 파일 분류 | code |
| 원본 크기/행 | 1,474 bytes / 53 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Popup/COffsetApplyProgressDialog.xaml.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/3726597da53728cba6c1.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| COffsetApplyProgressDialog | ClassDeclaration | 7–53 | COffsetApplyProgressDialog: Window |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| _apply | FieldDeclaration | L9–9 | System.Func<System.Threading.Tasks.Task<string?>> Drilling.UI.Popup.COffsetApplyProgressDialog._apply |
| _running | FieldDeclaration | L10–10 | bool Drilling.UI.Popup.COffsetApplyProgressDialog._running |
| _savedFileName | FieldDeclaration | L11–11 | string? Drilling.UI.Popup.COffsetApplyProgressDialog._savedFileName |
| _error | FieldDeclaration | L12–12 | System.Runtime.ExceptionServices.ExceptionDispatchInfo? Drilling.UI.Popup.COffsetApplyProgressDialog._error |
| .ctor | ConstructorDeclaration | L14–19 | Drilling.UI.Popup.COffsetApplyProgressDialog.COffsetApplyProgressDialog(System.Func<System.Threading.Tasks.Task<string?>>) |
| Apply | MethodDeclaration | L21–27 | string? Drilling.UI.Popup.COffsetApplyProgressDialog.Apply(Window?, System.Func<System.Threading.Tasks.Task<string?>>) |
| ApplyAfterRender | MethodDeclaration | L29–46 | void Drilling.UI.Popup.COffsetApplyProgressDialog.ApplyAfterRender(object?, System.EventArgs) |
| OnClosing | MethodDeclaration | L48–52 | void Drilling.UI.Popup.COffsetApplyProgressDialog.OnClosing(System.ComponentModel.CancelEventArgs) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `_apply` · L9–9

[Drilling.UI/Popup/COffsetApplyProgressDialog.xaml.cs:9–9](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Popup/COffsetApplyProgressDialog.xaml.cs#L9-L9)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<System.Threading.Tasks.Task<string?>> Drilling.UI.Popup.COffsetApplyProgressDialog._apply |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Func<System.Threading.Tasks.Task<string?>> |
| 소속 타입 | source:Drilling.UI/Popup/COffsetApplyProgressDialog.xaml.cs:128:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_running` · L10–10

[Drilling.UI/Popup/COffsetApplyProgressDialog.xaml.cs:10–10](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Popup/COffsetApplyProgressDialog.xaml.cs#L10-L10)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Popup.COffsetApplyProgressDialog._running |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Popup/COffsetApplyProgressDialog.xaml.cs:128:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 10 | variable-initializer | 변수의 초기값을 지정합니다: _running = true |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_savedFileName` · L11–11

[Drilling.UI/Popup/COffsetApplyProgressDialog.xaml.cs:11–11](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Popup/COffsetApplyProgressDialog.xaml.cs#L11-L11)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Popup.COffsetApplyProgressDialog._savedFileName |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Popup/COffsetApplyProgressDialog.xaml.cs:128:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_error` · L12–12

[Drilling.UI/Popup/COffsetApplyProgressDialog.xaml.cs:12–12](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Popup/COffsetApplyProgressDialog.xaml.cs#L12-L12)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Runtime.ExceptionServices.ExceptionDispatchInfo? Drilling.UI.Popup.COffsetApplyProgressDialog._error |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Runtime.ExceptionServices.ExceptionDispatchInfo? |
| 소속 타입 | source:Drilling.UI/Popup/COffsetApplyProgressDialog.xaml.cs:128:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L14–19

[Drilling.UI/Popup/COffsetApplyProgressDialog.xaml.cs:14–19](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Popup/COffsetApplyProgressDialog.xaml.cs#L14-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Popup.COffsetApplyProgressDialog.COffsetApplyProgressDialog(System.Func<System.Threading.Tasks.Task<string?>>) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/COffsetApplyProgressDialog.xaml.cs:128:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| apply | System.Func<System.Threading.Tasks.Task<string?>> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Popup/COffsetApplyProgressDialog.xaml.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Popup/COffsetApplyProgressDialog.xaml.cs#L23-L23) | new COffsetApplyProgressDialog | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 16 | InitializeComponent | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InitializeComponent() |
| 17 | assignment | 값을 대상에 대입합니다: _apply = apply |
| 18 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: ContentRendered += ApplyAfterRender |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Apply` · L21–27

[Drilling.UI/Popup/COffsetApplyProgressDialog.xaml.cs:21–27](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Popup/COffsetApplyProgressDialog.xaml.cs#L21-L27)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Popup.COffsetApplyProgressDialog.Apply(Window?, System.Func<System.Threading.Tasks.Task<string?>>) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Popup/COffsetApplyProgressDialog.xaml.cs:128:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| owner | Window? | None | False /  |
| apply | System.Func<System.Threading.Tasks.Task<string?>> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 23 | new COffsetApplyProgressDialog | resolved | Drilling.UI.Popup.COffsetApplyProgressDialog.COffsetApplyProgressDialog(System.Func<System.Threading.Tasks.Task<string?>>) · Drilling.UI/Popup/COffsetApplyProgressDialog.xaml.cs:14 |
| 24 | dialog.ShowDialog | unresolved | None |
| 25 | .Throw | resolved | void System.Runtime.ExceptionServices.ExceptionDispatchInfo.Throw() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 23 | assignment | 값을 대상에 대입합니다: Owner = owner |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new COffsetApplyProgressDialog(apply) { Owner = owner } |
| 23 | local-declaration | 지역 변수를 선언합니다: var dialog = new COffsetApplyProgressDialog(apply) { Owner = owner }; |
| 23 | variable-initializer | 변수의 초기값을 지정합니다: dialog = new COffsetApplyProgressDialog(apply) { Owner = owner } |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dialog.ShowDialog() |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Throw() |
| 26 | return | 호출자에게 값 또는 제어를 반환합니다: return dialog._savedFileName; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ApplyAfterRender` · L29–46

[Drilling.UI/Popup/COffsetApplyProgressDialog.xaml.cs:29–46](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Popup/COffsetApplyProgressDialog.xaml.cs#L29-L46)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.COffsetApplyProgressDialog.ApplyAfterRender(object?, System.EventArgs) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/COffsetApplyProgressDialog.xaml.cs:128:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object? | None | False /  |
| e | System.EventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 35 | _apply | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<string?> System.Func<System.Threading.Tasks.Task<string?>>.Invoke() |
| 39 | ExceptionDispatchInfo.Capture | resolved | System.Runtime.ExceptionServices.ExceptionDispatchInfo System.Runtime.ExceptionServices.ExceptionDispatchInfo.Capture(System.Exception) |
| 44 | Close | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 31 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: ContentRendered -= ApplyAfterRender |
| 32 | try | 예외 처리 범위입니다: try |
| 35 | assignment | 값을 대상에 대입합니다: _savedFileName = await _apply() |
| 35 | await | 비동기 완료를 기다립니다: await _apply() |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _apply() |
| 37 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 39 | assignment | 값을 대상에 대입합니다: _error = ExceptionDispatchInfo.Capture(error) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExceptionDispatchInfo.Capture(error) |
| 41 | finally | 종료 정리 구간입니다: finally |
| 43 | assignment | 값을 대상에 대입합니다: _running = false |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Close() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ApplyAfterRender"]
 N0["L32 try"]
 M -->|포함| N0
 N1["L37 catch"]
 N0 -->|포함| N1
 N2["L41 finally"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnClosing` · L48–52

[Drilling.UI/Popup/COffsetApplyProgressDialog.xaml.cs:48–52](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Popup/COffsetApplyProgressDialog.xaml.cs#L48-L52)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.COffsetApplyProgressDialog.OnClosing(System.ComponentModel.CancelEventArgs) |
| 접근/수식자 | Protected / protected, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/COffsetApplyProgressDialog.xaml.cs:128:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| e | System.ComponentModel.CancelEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 50 | base.OnClosing | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnClosing(e) |
| 51 | assignment | 값을 대상에 대입합니다: e.Cancel = true |
| 51 | if | 조건에 따라 분기합니다: if (_running) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnClosing"]
 N0["L51 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.UI/Popup/COffsetApplyProgressDialog.xaml.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
