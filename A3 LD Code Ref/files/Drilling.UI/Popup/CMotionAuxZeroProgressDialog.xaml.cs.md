# Drilling.UI/Popup/CMotionAuxZeroProgressDialog.xaml.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 543678f2c0c5632cfffefca3a42214eb50f93a8c |
| 원본 SHA256 | 04ce4b97bdae71dd5bffa1781e7121522caef4b8986431b62851b05e640c38f1 |
| 파일 분류 | code |
| 원본 크기/행 | 1,484 bytes / 46 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Popup/CMotionAuxZeroProgressDialog.xaml.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/668ceb112395258e67ef.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CMotionAuxZeroProgressDialog | ClassDeclaration | 7–46 | CMotionAuxZeroProgressDialog: Window |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| _running | FieldDeclaration | L9–9 | bool Drilling.UI.Popup.CMotionAuxZeroProgressDialog._running |
| .ctor | ConstructorDeclaration | L11–16 | Drilling.UI.Popup.CMotionAuxZeroProgressDialog.CMotionAuxZeroProgressDialog(string, int) |
| UpdateProgress | MethodDeclaration | L18–33 | void Drilling.UI.Popup.CMotionAuxZeroProgressDialog.UpdateProgress(Drilling.Common.Automation.ST_MOF_ZERO_PROGRESS, string) |
| Finish | MethodDeclaration | L35–39 | void Drilling.UI.Popup.CMotionAuxZeroProgressDialog.Finish() |
| OnClosing | MethodDeclaration | L41–45 | void Drilling.UI.Popup.CMotionAuxZeroProgressDialog.OnClosing(System.ComponentModel.CancelEventArgs) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `_running` · L9–9

[Drilling.UI/Popup/CMotionAuxZeroProgressDialog.xaml.cs:9–9](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Popup/CMotionAuxZeroProgressDialog.xaml.cs#L9-L9)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Popup.CMotionAuxZeroProgressDialog._running |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Popup/CMotionAuxZeroProgressDialog.xaml.cs:122:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 9 | variable-initializer | 변수의 초기값을 지정합니다: _running = true |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L11–16

[Drilling.UI/Popup/CMotionAuxZeroProgressDialog.xaml.cs:11–16](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Popup/CMotionAuxZeroProgressDialog.xaml.cs#L11-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Popup.CMotionAuxZeroProgressDialog.CMotionAuxZeroProgressDialog(string, int) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CMotionAuxZeroProgressDialog.xaml.cs:122:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| firstTarget | string | None | False /  |
| total | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:147–150](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs#L147-L150) | new CMotionAuxZeroProgressDialog | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 13 | InitializeComponent | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InitializeComponent() |
| 14 | assignment | 값을 대상에 대입합니다: TargetText.Text = firstTarget |
| 15 | assignment | 값을 대상에 대입합니다: CountText.Text = $"0 / {total}축 확인" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateProgress` · L18–33

[Drilling.UI/Popup/CMotionAuxZeroProgressDialog.xaml.cs:18–33](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Popup/CMotionAuxZeroProgressDialog.xaml.cs#L18-L33)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CMotionAuxZeroProgressDialog.UpdateProgress(Drilling.Common.Automation.ST_MOF_ZERO_PROGRESS, string) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CMotionAuxZeroProgressDialog.xaml.cs:122:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| state | Drilling.Common.Automation.ST_MOF_ZERO_PROGRESS | None | False /  |
| target | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs#L23-L23) | dialog.UpdateProgress | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 20 | if | 조건에 따라 분기합니다: if (!_running) |
| 20 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 21 | assignment | 값을 대상에 대입합니다: TargetText.Text = target |
| 22 | assignment | 값을 대상에 대입합니다: CountText.Text = $"{state.Completed} / {state.Total}축 확인" |
| 23 | assignment | 값을 대상에 대입합니다: AxisProgress.Maximum = state.Total |
| 24 | assignment | 값을 대상에 대입합니다: AxisProgress.IsIndeterminate = state.Completed == 0 |
| 25 | assignment | 값을 대상에 대입합니다: AxisProgress.Value = state.Completed |
| 26 | assignment | 값을 대상에 대입합니다: PhaseText.Text = state.Phase switch { EN_MOF_ZERO_PHASE.Setting => "AUX 피드백을 0으로 설정하고 있습니다.", EN_MOF_ZERO_PHASE.Verifying => "설정 후 AUX 피드백이 0인지 확인하고 있습니다.", EN_MOF_ZERO_PHASE.Verified => "AUX 피드백이 0임을 확인했습니다.", _ => "현재 AUX 피드백을 읽 |
| 26 | switch-expression | 값별 결과식을 선택합니다: state.Phase switch { EN_MOF_ZERO_PHASE.Setting => "AUX 피드백을 0으로 설정하고 있습니다.", EN_MOF_ZERO_PHASE.Verifying => "설정 후 AUX 피드백이 0인지 확인하고 있습니다.", EN_MOF_ZERO_PHASE.Verified => "AUX 피드백이 0임을 확인했습니다.", _ => "현재 AUX 피드백을 읽고 있습니다." } |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateProgress"]
 N0["L20 if"]
 M -->|포함| N0
 N1["L26 switch-expression"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Finish` · L35–39

[Drilling.UI/Popup/CMotionAuxZeroProgressDialog.xaml.cs:35–39](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Popup/CMotionAuxZeroProgressDialog.xaml.cs#L35-L39)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CMotionAuxZeroProgressDialog.Finish() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CMotionAuxZeroProgressDialog.xaml.cs:122:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:170–170](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs#L170-L170) | dialog.Finish | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 38 | Close | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 37 | assignment | 값을 대상에 대입합니다: _running = false |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Close() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnClosing` · L41–45

[Drilling.UI/Popup/CMotionAuxZeroProgressDialog.xaml.cs:41–45](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Popup/CMotionAuxZeroProgressDialog.xaml.cs#L41-L45)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CMotionAuxZeroProgressDialog.OnClosing(System.ComponentModel.CancelEventArgs) |
| 접근/수식자 | Protected / protected, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CMotionAuxZeroProgressDialog.xaml.cs:122:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| e | System.ComponentModel.CancelEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 43 | base.OnClosing | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnClosing(e) |
| 44 | assignment | 값을 대상에 대입합니다: e.Cancel = true |
| 44 | if | 조건에 따라 분기합니다: if (_running) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnClosing"]
 N0["L44 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.UI/Popup/CMotionAuxZeroProgressDialog.xaml.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
