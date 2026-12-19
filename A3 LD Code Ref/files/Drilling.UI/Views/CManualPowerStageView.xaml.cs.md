# Drilling.UI/Views/CManualPowerStageView.xaml.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | f5126ea4caf51660a4c20e40aceaacddb32e705d |
| 원본 SHA256 | 31e64b85de218ec9343dc0b16ca00687c7c337ee88c2cf3d92e55533cabc4956 |
| 파일 분류 | code |
| 원본 크기/행 | 9,588 bytes / 189 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/6abbd63be036f658e1f1.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CManualPowerStageView | ClassDeclaration | 10–189 | CManualPowerStageView: UserControl |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| _window | FieldDeclaration | L12–12 | Window? Drilling.UI.Views.CManualPowerStageView._window |
| _heldJog | FieldDeclaration | L13–13 | Button? Drilling.UI.Views.CManualPowerStageView._heldJog |
| _heldJogPanel | FieldDeclaration | L14–14 | Drilling.UI.Menu.Menus.CManualPowerStagePanel? Drilling.UI.Views.CManualPowerStageView._heldJogPanel |
| _stepMouseButton | FieldDeclaration | L15–15 | Button? Drilling.UI.Views.CManualPowerStageView._stepMouseButton |
| _stepMousePanel | FieldDeclaration | L16–16 | Drilling.UI.Menu.Menus.CManualPowerStagePanel? Drilling.UI.Views.CManualPowerStageView._stepMousePanel |
| _stepMouseReleased | FieldDeclaration | L17–17 | bool Drilling.UI.Views.CManualPowerStageView._stepMouseReleased |
| _stepKeyButton | FieldDeclaration | L18–18 | Button? Drilling.UI.Views.CManualPowerStageView._stepKeyButton |
| _stepKeyPanel | FieldDeclaration | L19–19 | Drilling.UI.Menu.Menus.CManualPowerStagePanel? Drilling.UI.Views.CManualPowerStageView._stepKeyPanel |
| _stepKey | FieldDeclaration | L20–20 | Key? Drilling.UI.Views.CManualPowerStageView._stepKey |
| _stepInputGeneration | FieldDeclaration | L21–21 | int Drilling.UI.Views.CManualPowerStageView._stepInputGeneration |
| _stepMoveInFlight | FieldDeclaration | L22–22 | bool Drilling.UI.Views.CManualPowerStageView._stepMoveInFlight |
| Panel | PropertyDeclaration | L23–23 | Drilling.UI.Menu.Menus.CManualPowerStagePanel? Drilling.UI.Views.CManualPowerStageView.Panel |
| .ctor | ConstructorDeclaration | L24–24 | Drilling.UI.Views.CManualPowerStageView.CManualPowerStageView() |
| ViewLoaded | MethodDeclaration | L26–31 | void Drilling.UI.Views.CManualPowerStageView.ViewLoaded(object, RoutedEventArgs) |
| ViewUnloaded | MethodDeclaration | L32–38 | void Drilling.UI.Views.CManualPowerStageView.ViewUnloaded(object, RoutedEventArgs) |
| ViewVisibilityChanged | MethodDeclaration | L39–43 | void Drilling.UI.Views.CManualPowerStageView.ViewVisibilityChanged(object, DependencyPropertyChangedEventArgs) |
| ViewDataContextChanged | MethodDeclaration | L44–49 | void Drilling.UI.Views.CManualPowerStageView.ViewDataContextChanged(object, DependencyPropertyChangedEventArgs) |
| WindowDeactivated | MethodDeclaration | L50–50 | void Drilling.UI.Views.CManualPowerStageView.WindowDeactivated(object?, System.EventArgs) |
| OpenPositionInput | MethodDeclaration | L52–68 | void Drilling.UI.Views.CManualPowerStageView.OpenPositionInput(object, RoutedEventArgs) |
| JogMouseDown | MethodDeclaration | L70–91 | void Drilling.UI.Views.CManualPowerStageView.JogMouseDown(object, MouseButtonEventArgs) |
| JogMouseUp | MethodDeclaration | L92–98 | void Drilling.UI.Views.CManualPowerStageView.JogMouseUp(object, MouseButtonEventArgs) |
| JogLostCapture | MethodDeclaration | L99–104 | void Drilling.UI.Views.CManualPowerStageView.JogLostCapture(object, MouseEventArgs) |
| JogKeyDown | MethodDeclaration | L105–120 | void Drilling.UI.Views.CManualPowerStageView.JogKeyDown(object, KeyEventArgs) |
| JogKeyUp | MethodDeclaration | L121–136 | void Drilling.UI.Views.CManualPowerStageView.JogKeyUp(object, KeyEventArgs) |
| JogClick | MethodDeclaration | L137–155 | void Drilling.UI.Views.CManualPowerStageView.JogClick(object, RoutedEventArgs) |
| JogLostKeyboardFocus | MethodDeclaration | L156–157 | void Drilling.UI.Views.CManualPowerStageView.JogLostKeyboardFocus(object, KeyboardFocusChangedEventArgs) |
| JogModeChanged | MethodDeclaration | L158–159 | void Drilling.UI.Views.CManualPowerStageView.JogModeChanged(object, RoutedEventArgs) |
| OpenJogStepInput | MethodDeclaration | L160–170 | void Drilling.UI.Views.CManualPowerStageView.OpenJogStepInput(object, RoutedEventArgs) |
| ClearStepKeyInput | MethodDeclaration | L171–172 | void Drilling.UI.Views.CManualPowerStageView.ClearStepKeyInput() |
| ClearStepMouseInput | MethodDeclaration | L173–178 | void Drilling.UI.Views.CManualPowerStageView.ClearStepMouseInput(bool) |
| CancelPendingStepInput | MethodDeclaration | L179–179 | void Drilling.UI.Views.CManualPowerStageView.CancelPendingStepInput() |
| ReleaseJog | MethodDeclaration | L180–188 | void Drilling.UI.Views.CManualPowerStageView.ReleaseJog() |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `_window` · L12–12

[Drilling.UI/Views/CManualPowerStageView.xaml.cs:12–12](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L12-L12)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Window? Drilling.UI.Views.CManualPowerStageView._window |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Window? |
| 소속 타입 | source:Drilling.UI/Views/CManualPowerStageView.xaml.cs:208:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_heldJog` · L13–13

[Drilling.UI/Views/CManualPowerStageView.xaml.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L13-L13)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Button? Drilling.UI.Views.CManualPowerStageView._heldJog |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Button? |
| 소속 타입 | source:Drilling.UI/Views/CManualPowerStageView.xaml.cs:208:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_heldJogPanel` · L14–14

[Drilling.UI/Views/CManualPowerStageView.xaml.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L14-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualPowerStagePanel? Drilling.UI.Views.CManualPowerStageView._heldJogPanel |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualPowerStagePanel? |
| 소속 타입 | source:Drilling.UI/Views/CManualPowerStageView.xaml.cs:208:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_stepMouseButton` · L15–15

[Drilling.UI/Views/CManualPowerStageView.xaml.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Button? Drilling.UI.Views.CManualPowerStageView._stepMouseButton |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Button? |
| 소속 타입 | source:Drilling.UI/Views/CManualPowerStageView.xaml.cs:208:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_stepMousePanel` · L16–16

[Drilling.UI/Views/CManualPowerStageView.xaml.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualPowerStagePanel? Drilling.UI.Views.CManualPowerStageView._stepMousePanel |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualPowerStagePanel? |
| 소속 타입 | source:Drilling.UI/Views/CManualPowerStageView.xaml.cs:208:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_stepMouseReleased` · L17–17

[Drilling.UI/Views/CManualPowerStageView.xaml.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualPowerStageView._stepMouseReleased |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualPowerStageView.xaml.cs:208:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_stepKeyButton` · L18–18

[Drilling.UI/Views/CManualPowerStageView.xaml.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L18-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Button? Drilling.UI.Views.CManualPowerStageView._stepKeyButton |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Button? |
| 소속 타입 | source:Drilling.UI/Views/CManualPowerStageView.xaml.cs:208:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_stepKeyPanel` · L19–19

[Drilling.UI/Views/CManualPowerStageView.xaml.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualPowerStagePanel? Drilling.UI.Views.CManualPowerStageView._stepKeyPanel |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualPowerStagePanel? |
| 소속 타입 | source:Drilling.UI/Views/CManualPowerStageView.xaml.cs:208:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_stepKey` · L20–20

[Drilling.UI/Views/CManualPowerStageView.xaml.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L20-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Key? Drilling.UI.Views.CManualPowerStageView._stepKey |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Key? |
| 소속 타입 | source:Drilling.UI/Views/CManualPowerStageView.xaml.cs:208:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_stepInputGeneration` · L21–21

[Drilling.UI/Views/CManualPowerStageView.xaml.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L21-L21)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualPowerStageView._stepInputGeneration |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualPowerStageView.xaml.cs:208:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_stepMoveInFlight` · L22–22

[Drilling.UI/Views/CManualPowerStageView.xaml.cs:22–22](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L22-L22)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualPowerStageView._stepMoveInFlight |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualPowerStageView.xaml.cs:208:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Panel` · L23–23

[Drilling.UI/Views/CManualPowerStageView.xaml.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L23-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualPowerStagePanel? Drilling.UI.Views.CManualPowerStageView.Panel |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualPowerStagePanel? |
| 소속 타입 | source:Drilling.UI/Views/CManualPowerStageView.xaml.cs:208:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L24–24

[Drilling.UI/Views/CManualPowerStageView.xaml.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L24-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualPowerStageView.CManualPowerStageView() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualPowerStageView.xaml.cs:208:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 24 | InitializeComponent | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InitializeComponent() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ViewLoaded` · L26–31

[Drilling.UI/Views/CManualPowerStageView.xaml.cs:26–31](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L26-L31)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualPowerStageView.ViewLoaded(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualPowerStageView.xaml.cs:208:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 28 | Window.GetWindow | unresolved | None |
| 30 | .SetViewActive | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 28 | assignment | 값을 대상에 대입합니다: _window = Window.GetWindow(this) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Window.GetWindow(this) |
| 29 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: _window.Deactivated += WindowDeactivated |
| 29 | if | 조건에 따라 분기합니다: if (_window is not null) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .SetViewActive(this, IsVisible) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ViewLoaded"]
 N0["L29 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ViewUnloaded` · L32–38

[Drilling.UI/Views/CManualPowerStageView.xaml.cs:32–38](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L32-L38)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualPowerStageView.ViewUnloaded(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualPowerStageView.xaml.cs:208:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 35 | ReleaseJog | resolved | void Drilling.UI.Views.CManualPowerStageView.ReleaseJog() · Drilling.UI/Views/CManualPowerStageView.xaml.cs:180 |
| 35 | CancelPendingStepInput | resolved | void Drilling.UI.Views.CManualPowerStageView.CancelPendingStepInput() · Drilling.UI/Views/CManualPowerStageView.xaml.cs:179 |
| 35 | .SetViewActive | resolved | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.SetViewActive(object, bool) · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:170 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReleaseJog() |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelPendingStepInput() |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .SetViewActive(this, false) |
| 36 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: _window.Deactivated -= WindowDeactivated |
| 36 | if | 조건에 따라 분기합니다: if (_window is not null) |
| 37 | assignment | 값을 대상에 대입합니다: _window = null |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ViewUnloaded"]
 N0["L36 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ViewVisibilityChanged` · L39–43

[Drilling.UI/Views/CManualPowerStageView.xaml.cs:39–43](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L39-L43)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualPowerStageView.ViewVisibilityChanged(object, DependencyPropertyChangedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualPowerStageView.xaml.cs:208:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | DependencyPropertyChangedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 41 | ReleaseJog | resolved | void Drilling.UI.Views.CManualPowerStageView.ReleaseJog() · Drilling.UI/Views/CManualPowerStageView.xaml.cs:180 |
| 41 | CancelPendingStepInput | resolved | void Drilling.UI.Views.CManualPowerStageView.CancelPendingStepInput() · Drilling.UI/Views/CManualPowerStageView.xaml.cs:179 |
| 42 | .SetViewActive | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReleaseJog() |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelPendingStepInput() |
| 41 | if | 조건에 따라 분기합니다: if (!IsVisible) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .SetViewActive(this, IsLoaded && IsVisible) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ViewVisibilityChanged"]
 N0["L41 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ViewDataContextChanged` · L44–49

[Drilling.UI/Views/CManualPowerStageView.xaml.cs:44–49](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L44-L49)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualPowerStageView.ViewDataContextChanged(object, DependencyPropertyChangedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualPowerStageView.xaml.cs:208:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | DependencyPropertyChangedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 46 | ReleaseJog | resolved | void Drilling.UI.Views.CManualPowerStageView.ReleaseJog() · Drilling.UI/Views/CManualPowerStageView.xaml.cs:180 |
| 46 | CancelPendingStepInput | resolved | void Drilling.UI.Views.CManualPowerStageView.CancelPendingStepInput() · Drilling.UI/Views/CManualPowerStageView.xaml.cs:179 |
| 47 | .SetViewActive | resolved | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.SetViewActive(object, bool) · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:170 |
| 48 | .SetViewActive | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReleaseJog() |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelPendingStepInput() |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .SetViewActive(this, false) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .SetViewActive(this, IsLoaded && IsVisible) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `WindowDeactivated` · L50–50

[Drilling.UI/Views/CManualPowerStageView.xaml.cs:50–50](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L50-L50)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualPowerStageView.WindowDeactivated(object?, System.EventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualPowerStageView.xaml.cs:208:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object? | None | False /  |
| e | System.EventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 50 | ReleaseJog | resolved | void Drilling.UI.Views.CManualPowerStageView.ReleaseJog() · Drilling.UI/Views/CManualPowerStageView.xaml.cs:180 |
| 50 | CancelPendingStepInput | resolved | void Drilling.UI.Views.CManualPowerStageView.CancelPendingStepInput() · Drilling.UI/Views/CManualPowerStageView.xaml.cs:179 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReleaseJog() |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelPendingStepInput() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OpenPositionInput` · L52–68

[Drilling.UI/Views/CManualPowerStageView.xaml.cs:52–68](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L52-L68)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualPowerStageView.OpenPositionInput(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualPowerStageView.xaml.cs:208:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 55 | .ToString | unresolved | None |
| 59 | new CValueInputDialog | candidate | OverloadResolutionFailure |
| 61 | Window.GetWindow | unresolved | None |
| 62 | dialog.ShowDialog | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 54 | if | 조건에 따라 분기합니다: if (sender is not Button { DataContext: CManualPowerStageAxis axis } button &#124;&#124; Panel is not { CanEdit: true }) |
| 54 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString() |
| 55 | local-declaration | 지역 변수를 선언합니다: var tag = button.Tag?.ToString(); |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: tag = button.Tag?.ToString() |
| 56 | local-declaration | 지역 변수를 선언합니다: var relative = tag is "REL" or "REL_SPEED"; |
| 56 | variable-initializer | 변수의 초기값을 지정합니다: relative = tag is "REL" or "REL_SPEED" |
| 57 | local-declaration | 지역 변수를 선언합니다: var speed = tag is "ABS_SPEED" or "REL_SPEED"; |
| 57 | variable-initializer | 변수의 초기값을 지정합니다: speed = tag is "ABS_SPEED" or "REL_SPEED" |
| 58 | conditional-expression | 조건에 따라 결과식을 선택합니다: speed ? (relative ? axis.RelativeSpeed : axis.AbsoluteSpeed) : (relative ? axis.Relative : axis.Absolute) |
| 58 | conditional-expression | 조건에 따라 결과식을 선택합니다: relative ? axis.RelativeSpeed : axis.AbsoluteSpeed |
| 58 | conditional-expression | 조건에 따라 결과식을 선택합니다: relative ? axis.Relative : axis.Absolute |
| 58 | local-declaration | 지역 변수를 선언합니다: var current = speed ? (relative ? axis.RelativeSpeed : axis.AbsoluteSpeed) : (relative ? axis.Relative : axis.Absolute); |
| 58 | variable-initializer | 변수의 초기값을 지정합니다: current = speed ? (relative ? axis.RelativeSpeed : axis.AbsoluteSpeed) : (relative ? axis.Relative : axis.Absolute) |
| 59 | conditional-expression | 조건에 따라 결과식을 선택합니다: relative ? "REL" : "ABS" |
| 59 | conditional-expression | 조건에 따라 결과식을 선택합니다: speed ? "Speed (mm/sec)" : "(mm)" |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CValueInputDialog($"{axis.Name} {(relative ? "REL" : "ABS")} {(speed ? "Speed (mm/sec)" : "(mm)")}", current, EN_RECIPE_DATA_TYPE.Double, speed ? double.Epsilon : -double.MaxValue, double.MaxValue) { Owner = Window.G… |
| 59 | local-declaration | 지역 변수를 선언합니다: var dialog = new CValueInputDialog($"{axis.Name} {(relative ? "REL" : "ABS")} {(speed ? "Speed (mm/sec)" : "(mm)")}", current, EN_RECIPE_DATA_TYPE.Double, speed ? double.Epsilon : -double.MaxValue, double.MaxValue) { Owner = Windo |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: dialog = new CValueInputDialog($"{axis.Name} {(relative ? "REL" : "ABS")} {(speed ? "Speed (mm/sec)" : "(mm)")}", current, EN_RECIPE_DATA_TYPE.Double, speed ? double.Epsilon : -double.MaxValue, double.MaxValue) { Owner = Window.Ge |
| 60 | conditional-expression | 조건에 따라 결과식을 선택합니다: speed ? double.Epsilon : -double.MaxValue |
| 61 | assignment | 값을 대상에 대입합니다: Owner = Window.GetWindow(this) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Window.GetWindow(this) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dialog.ShowDialog() |
| 62 | if | 조건에 따라 분기합니다: if (dialog.ShowDialog() != true &#124;&#124; Panel?.CanEdit != true) |
| 62 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 63 | if | 조건에 따라 분기합니다: if (speed) |
| 65 | assignment | 값을 대상에 대입합니다: axis.RelativeSpeed = dialog.ResultValue |
| 65 | assignment | 값을 대상에 대입합니다: axis.AbsoluteSpeed = dialog.ResultValue |
| 65 | else | 앞 조건이 거짓인 경로입니다: else |
| 65 | if | 조건에 따라 분기합니다: if (relative) |
| 67 | assignment | 값을 대상에 대입합니다: axis.Relative = dialog.ResultValue |
| 67 | assignment | 값을 대상에 대입합니다: axis.Absolute = dialog.ResultValue |
| 67 | else | 앞 조건이 거짓인 경로입니다: else |
| 67 | else | 앞 조건이 거짓인 경로입니다: else |
| 67 | if | 조건에 따라 분기합니다: if (relative) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OpenPositionInput"]
 N0["L54 if"]
 M -->|포함| N0
 N1["L62 if"]
 M -->|포함| N1
 N2["L63 if"]
 M -->|포함| N2
 N3["L65 else"]
 N2 -->|포함| N3
 N4["L65 if"]
 N2 -->|포함| N4
 N5["L67 else"]
 N2 -->|포함| N5
 N6["L67 else"]
 N2 -->|포함| N6
 N7["L67 if"]
 N2 -->|포함| N7
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `JogMouseDown` · L70–91

[Drilling.UI/Views/CManualPowerStageView.xaml.cs:70–91](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L70-L91)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualPowerStageView.JogMouseDown(object, MouseButtonEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualPowerStageView.xaml.cs:208:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | MouseButtonEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 77 | button.Focus | unresolved | None |
| 78 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 80 | CancelPendingStepInput | resolved | void Drilling.UI.Views.CManualPowerStageView.CancelPendingStepInput() · Drilling.UI/Views/CManualPowerStageView.xaml.cs:179 |
| 86 | button.Focus | unresolved | None |
| 87 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 88 | button.CaptureMouse | unresolved | None |
| 90 | panel.StartJog | candidate | OverloadResolutionFailure |
| 90 | .ToString | unresolved | None |
| 90 | ReleaseJog | resolved | void Drilling.UI.Views.CManualPowerStageView.ReleaseJog() · Drilling.UI/Views/CManualPowerStageView.xaml.cs:180 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 72 | if | 조건에 따라 분기합니다: if (sender is not Button button &#124;&#124; Panel is not { CanJog: true } panel &#124;&#124; _heldJog is not null &#124;&#124; _stepMoveInFlight) |
| 73 | assignment | 값을 대상에 대입합니다: e.Handled = true |
| 73 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 74 | if | 조건에 따라 분기합니다: if (panel.IsStepJogEnabled) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: button.Focus() |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(Panel, panel) |
| 78 | if | 조건에 따라 분기합니다: if (!ReferenceEquals(Panel, panel) &#124;&#124; !panel.IsStepJogEnabled &#124;&#124; !panel.CanJog) |
| 79 | assignment | 값을 대상에 대입합니다: e.Handled = true |
| 79 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelPendingStepInput() |
| 81 | assignment | 값을 대상에 대입합니다: _stepInputGeneration = panel.JogInputGeneration |
| 82 | assignment | 값을 대상에 대입합니다: _stepMouseButton = button |
| 82 | assignment | 값을 대상에 대입합니다: _stepMousePanel = panel |
| 82 | assignment | 값을 대상에 대입합니다: _stepMouseReleased = false |
| 83 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 85 | assignment | 값을 대상에 대입합니다: e.Handled = true |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: button.Focus() |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(Panel, panel) |
| 87 | if | 조건에 따라 분기합니다: if (!ReferenceEquals(Panel, panel) &#124;&#124; panel.IsStepJogEnabled &#124;&#124; !panel.CanJog) |
| 87 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: button.CaptureMouse() |
| 88 | if | 조건에 따라 분기합니다: if (!button.CaptureMouse()) |
| 88 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 89 | assignment | 값을 대상에 대입합니다: _heldJog = button |
| 89 | assignment | 값을 대상에 대입합니다: _heldJogPanel = panel |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: panel.StartJog(button.Tag?.ToString() ?? "") |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString() |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReleaseJog() |
| 90 | if | 조건에 따라 분기합니다: if (!panel.StartJog(button.Tag?.ToString() ?? "")) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["JogMouseDown"]
 N0["L72 if"]
 M -->|포함| N0
 N1["L74 if"]
 M -->|포함| N1
 N2["L78 if"]
 N1 -->|포함| N2
 N3["L87 if"]
 M -->|포함| N3
 N4["L88 if"]
 M -->|포함| N4
 N5["L90 if"]
 M -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `JogMouseUp` · L92–98

[Drilling.UI/Views/CManualPowerStageView.xaml.cs:92–98](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L92-L98)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualPowerStageView.JogMouseUp(object, MouseButtonEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualPowerStageView.xaml.cs:208:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | MouseButtonEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 94 | ReleaseJog | resolved | void Drilling.UI.Views.CManualPowerStageView.ReleaseJog() · Drilling.UI/Views/CManualPowerStageView.xaml.cs:180 |
| 95 | ReferenceEquals | candidate | OverloadResolutionFailure |
| 95 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 94 | assignment | 값을 대상에 대입합니다: e.Handled = true |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReleaseJog() |
| 94 | if | 조건에 따라 분기합니다: if (_heldJog is not null) |
| 94 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(sender, _stepMouseButton) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(Panel, _stepMousePanel) |
| 95 | if | 조건에 따라 분기합니다: if (ReferenceEquals(sender, _stepMouseButton) && ReferenceEquals(Panel, _stepMousePanel) && Panel?.IsStepJogEnabled == true) |
| 96 | assignment | 값을 대상에 대입합니다: _stepMouseReleased = true |
| 96 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 97 | assignment | 값을 대상에 대입합니다: e.Handled = true |
| 97 | if | 조건에 따라 분기합니다: if (Panel?.IsStepJogEnabled != true) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["JogMouseUp"]
 N0["L94 if"]
 M -->|포함| N0
 N1["L95 if"]
 M -->|포함| N1
 N2["L97 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `JogLostCapture` · L99–104

[Drilling.UI/Views/CManualPowerStageView.xaml.cs:99–104](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L99-L104)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualPowerStageView.JogLostCapture(object, MouseEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualPowerStageView.xaml.cs:208:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | MouseEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 101 | ReleaseJog | resolved | void Drilling.UI.Views.CManualPowerStageView.ReleaseJog() · Drilling.UI/Views/CManualPowerStageView.xaml.cs:180 |
| 103 | ReferenceEquals | candidate | OverloadResolutionFailure |
| 103 | ClearStepMouseInput | resolved | void Drilling.UI.Views.CManualPowerStageView.ClearStepMouseInput(bool) · Drilling.UI/Views/CManualPowerStageView.xaml.cs:173 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReleaseJog() |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(sender, _stepMouseButton) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearStepMouseInput(false) |
| 103 | if | 조건에 따라 분기합니다: if (ReferenceEquals(sender, _stepMouseButton) && !_stepMouseReleased) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["JogLostCapture"]
 N0["L103 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `JogKeyDown` · L105–120

[Drilling.UI/Views/CManualPowerStageView.xaml.cs:105–120](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L105-L120)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualPowerStageView.JogKeyDown(object, KeyEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualPowerStageView.xaml.cs:208:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | KeyEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 113 | ClearStepMouseInput | resolved | void Drilling.UI.Views.CManualPowerStageView.ClearStepMouseInput(bool) · Drilling.UI/Views/CManualPowerStageView.xaml.cs:173 |
| 119 | panel.StartJog | candidate | OverloadResolutionFailure |
| 119 | .ToString | unresolved | None |
| 119 | ReleaseJog | resolved | void Drilling.UI.Views.CManualPowerStageView.ReleaseJog() · Drilling.UI/Views/CManualPowerStageView.xaml.cs:180 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 107 | if | 조건에 따라 분기합니다: if (e.Key is not (Key.Space or Key.Enter)) |
| 107 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 108 | assignment | 값을 대상에 대입합니다: e.Handled = true |
| 109 | if | 조건에 따라 분기합니다: if (e.IsRepeat &#124;&#124; _heldJog is not null &#124;&#124; _stepMoveInFlight &#124;&#124; _stepKey is not null &#124;&#124; sender is not Button button &#124;&#124; Panel is not { CanJog: true } panel) |
| 110 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 111 | if | 조건에 따라 분기합니다: if (panel.IsStepJogEnabled) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearStepMouseInput(true) |
| 114 | assignment | 값을 대상에 대입합니다: _stepInputGeneration = panel.JogInputGeneration |
| 115 | assignment | 값을 대상에 대입합니다: _stepKeyButton = button |
| 115 | assignment | 값을 대상에 대입합니다: _stepKeyPanel = panel |
| 115 | assignment | 값을 대상에 대입합니다: _stepKey = e.Key |
| 116 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 118 | assignment | 값을 대상에 대입합니다: _heldJog = button |
| 118 | assignment | 값을 대상에 대입합니다: _heldJogPanel = panel |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: panel.StartJog(button.Tag?.ToString() ?? "") |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString() |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReleaseJog() |
| 119 | if | 조건에 따라 분기합니다: if (!panel.StartJog(button.Tag?.ToString() ?? "")) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["JogKeyDown"]
 N0["L107 if"]
 M -->|포함| N0
 N1["L109 if"]
 M -->|포함| N1
 N2["L111 if"]
 M -->|포함| N2
 N3["L119 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `JogKeyUp` · L121–136

[Drilling.UI/Views/CManualPowerStageView.xaml.cs:121–136](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L121-L136)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualPowerStageView.JogKeyUp(object, KeyEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualPowerStageView.xaml.cs:208:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | KeyEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 128 | ReferenceEquals | candidate | OverloadResolutionFailure |
| 128 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 131 | ClearStepKeyInput | resolved | void Drilling.UI.Views.CManualPowerStageView.ClearStepKeyInput() · Drilling.UI/Views/CManualPowerStageView.xaml.cs:171 |
| 132 | button.RaiseEvent | unresolved | None |
| 132 | new RoutedEventArgs | unresolved | None |
| 135 | ReleaseJog | resolved | void Drilling.UI.Views.CManualPowerStageView.ReleaseJog() · Drilling.UI/Views/CManualPowerStageView.xaml.cs:180 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 123 | if | 조건에 따라 분기합니다: if (e.Key is not (Key.Space or Key.Enter)) |
| 123 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 124 | assignment | 값을 대상에 대입합니다: e.Handled = true |
| 125 | if | 조건에 따라 분기합니다: if (_stepKey is not null) |
| 127 | local-declaration | 지역 변수를 선언합니다: var button = _stepKeyButton; |
| 127 | variable-initializer | 변수의 초기값을 지정합니다: button = _stepKeyButton |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(sender, button) |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(Panel, _stepKeyPanel) |
| 128 | local-declaration | 지역 변수를 선언합니다: var activate = e.Key == _stepKey && ReferenceEquals(sender, button) && ReferenceEquals(Panel, _stepKeyPanel) && Panel is { IsStepJogEnabled: true } panel && panel.JogInputGeneration == _stepInputGeneration; |
| 128 | variable-initializer | 변수의 초기값을 지정합니다: activate = e.Key == _stepKey && ReferenceEquals(sender, button) && ReferenceEquals(Panel, _stepKeyPanel) && Panel is { IsStepJogEnabled: true } panel && panel.JogInputGeneration == _stepInputGeneration |
| 130 | if | 조건에 따라 분기합니다: if (e.Key != _stepKey) |
| 130 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearStepKeyInput() |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: button.RaiseEvent(new RoutedEventArgs(Button.ClickEvent, button)) |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(Button.ClickEvent, button) |
| 132 | if | 조건에 따라 분기합니다: if (activate && button is not null) |
| 133 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReleaseJog() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["JogKeyUp"]
 N0["L123 if"]
 M -->|포함| N0
 N1["L125 if"]
 M -->|포함| N1
 N2["L130 if"]
 N1 -->|포함| N2
 N3["L132 if"]
 N1 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `JogClick` · L137–155

[Drilling.UI/Views/CManualPowerStageView.xaml.cs:137–155](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L137-L155)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualPowerStageView.JogClick(object, RoutedEventArgs) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualPowerStageView.xaml.cs:208:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 142 | ReferenceEquals | candidate | OverloadResolutionFailure |
| 143 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 147 | ClearStepMouseInput | resolved | void Drilling.UI.Views.CManualPowerStageView.ClearStepMouseInput(bool) · Drilling.UI/Views/CManualPowerStageView.xaml.cs:173 |
| 150 | ClearStepMouseInput | resolved | void Drilling.UI.Views.CManualPowerStageView.ClearStepMouseInput(bool) · Drilling.UI/Views/CManualPowerStageView.xaml.cs:173 |
| 150 | ClearStepKeyInput | resolved | void Drilling.UI.Views.CManualPowerStageView.ClearStepKeyInput() · Drilling.UI/Views/CManualPowerStageView.xaml.cs:171 |
| 153 | panel.StepJogAsync | candidate | OverloadResolutionFailure |
| 153 | .ToString | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 139 | assignment | 값을 대상에 대입합니다: e.Handled = true |
| 140 | if | 조건에 따라 분기합니다: if (sender is not Button button &#124;&#124; _heldJog is not null &#124;&#124; _stepKey is not null &#124;&#124; _stepMoveInFlight &#124;&#124; Panel is not { IsStepJogEnabled: true, CanJog: true } panel) |
| 141 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(button, _stepMouseButton) |
| 142 | if | 조건에 따라 분기합니다: if (_stepMouseButton is not null && (!ReferenceEquals(button, _stepMouseButton) &#124;&#124; !ReferenceEquals(panel, _stepMousePanel) &#124;&#124; !_stepMouseReleased)) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(panel, _stepMousePanel) |
| 143 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 145 | if | 조건에 따라 분기합니다: if (_stepMouseButton is not null && panel.JogInputGeneration != _stepInputGeneration) |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearStepMouseInput(false) |
| 148 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearStepMouseInput(false) |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearStepKeyInput() |
| 152 | assignment | 값을 대상에 대입합니다: _stepMoveInFlight = true |
| 153 | await | 비동기 완료를 기다립니다: await panel.StepJogAsync(button.Tag?.ToString() ?? "") |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: panel.StepJogAsync(button.Tag?.ToString() ?? "") |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString() |
| 153 | try | 예외 처리 범위입니다: try |
| 154 | assignment | 값을 대상에 대입합니다: _stepMoveInFlight = false |
| 154 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["JogClick"]
 N0["L140 if"]
 M -->|포함| N0
 N1["L142 if"]
 M -->|포함| N1
 N2["L145 if"]
 M -->|포함| N2
 N3["L153 try"]
 M -->|포함| N3
 N4["L154 finally"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `JogLostKeyboardFocus` · L156–157

[Drilling.UI/Views/CManualPowerStageView.xaml.cs:156–157](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L156-L157)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualPowerStageView.JogLostKeyboardFocus(object, KeyboardFocusChangedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualPowerStageView.xaml.cs:208:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | KeyboardFocusChangedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 157 | ReleaseJog | resolved | void Drilling.UI.Views.CManualPowerStageView.ReleaseJog() · Drilling.UI/Views/CManualPowerStageView.xaml.cs:180 |
| 157 | CancelPendingStepInput | resolved | void Drilling.UI.Views.CManualPowerStageView.CancelPendingStepInput() · Drilling.UI/Views/CManualPowerStageView.xaml.cs:179 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReleaseJog() |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelPendingStepInput() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `JogModeChanged` · L158–159

[Drilling.UI/Views/CManualPowerStageView.xaml.cs:158–159](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L158-L159)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualPowerStageView.JogModeChanged(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualPowerStageView.xaml.cs:208:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 159 | ReleaseJog | resolved | void Drilling.UI.Views.CManualPowerStageView.ReleaseJog() · Drilling.UI/Views/CManualPowerStageView.xaml.cs:180 |
| 159 | CancelPendingStepInput | resolved | void Drilling.UI.Views.CManualPowerStageView.CancelPendingStepInput() · Drilling.UI/Views/CManualPowerStageView.xaml.cs:179 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReleaseJog() |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelPendingStepInput() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OpenJogStepInput` · L160–170

[Drilling.UI/Views/CManualPowerStageView.xaml.cs:160–170](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L160-L170)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualPowerStageView.OpenJogStepInput(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualPowerStageView.xaml.cs:208:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 163 | .ToString | unresolved | None |
| 164 | new CValueInputDialog | candidate | OverloadResolutionFailure |
| 166 | Window.GetWindow | unresolved | None |
| 167 | ReleaseJog | resolved | void Drilling.UI.Views.CManualPowerStageView.ReleaseJog() · Drilling.UI/Views/CManualPowerStageView.xaml.cs:180 |
| 167 | CancelPendingStepInput | resolved | void Drilling.UI.Views.CManualPowerStageView.CancelPendingStepInput() · Drilling.UI/Views/CManualPowerStageView.xaml.cs:179 |
| 168 | dialog.ShowDialog | unresolved | None |
| 168 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 162 | if | 조건에 따라 분기합니다: if (sender is not Button button &#124;&#124; Panel is not { IsStepJogEnabled: true, CanEdit: true } panel) |
| 162 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString() |
| 163 | local-declaration | 지역 변수를 선언합니다: var speed = button.Tag?.ToString() == "JOG_STEP_SPEED"; |
| 163 | variable-initializer | 변수의 초기값을 지정합니다: speed = button.Tag?.ToString() == "JOG_STEP_SPEED" |
| 164 | conditional-expression | 조건에 따라 결과식을 선택합니다: speed ? "Click Move - Speed (mm/s)" : "Click Move - Distance (mm)" |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CValueInputDialog(speed ? "Click Move - Speed (mm/s)" : "Click Move - Distance (mm)", speed ? panel.JogStepSpeed : panel.JogStepDistance, EN_RECIPE_DATA_TYPE.Double, double.Epsilon, double.MaxValue) { Owner = Window.… |
| 164 | local-declaration | 지역 변수를 선언합니다: var dialog = new CValueInputDialog(speed ? "Click Move - Speed (mm/s)" : "Click Move - Distance (mm)", speed ? panel.JogStepSpeed : panel.JogStepDistance, EN_RECIPE_DATA_TYPE.Double, double.Epsilon, double.MaxValue) { Owner = Wind |
| 164 | variable-initializer | 변수의 초기값을 지정합니다: dialog = new CValueInputDialog(speed ? "Click Move - Speed (mm/s)" : "Click Move - Distance (mm)", speed ? panel.JogStepSpeed : panel.JogStepDistance, EN_RECIPE_DATA_TYPE.Double, double.Epsilon, double.MaxValue) { Owner = Window.G |
| 165 | conditional-expression | 조건에 따라 결과식을 선택합니다: speed ? panel.JogStepSpeed : panel.JogStepDistance |
| 166 | assignment | 값을 대상에 대입합니다: Owner = Window.GetWindow(this) |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Window.GetWindow(this) |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReleaseJog() |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelPendingStepInput() |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dialog.ShowDialog() |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(Panel, panel) |
| 168 | if | 조건에 따라 분기합니다: if (dialog.ShowDialog() != true &#124;&#124; !ReferenceEquals(Panel, panel) &#124;&#124; !panel.CanEdit &#124;&#124; !panel.IsStepJogEnabled) |
| 168 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 169 | assignment | 값을 대상에 대입합니다: panel.JogStepSpeed = dialog.ResultValue |
| 169 | assignment | 값을 대상에 대입합니다: panel.JogStepDistance = dialog.ResultValue |
| 169 | else | 앞 조건이 거짓인 경로입니다: else |
| 169 | if | 조건에 따라 분기합니다: if (speed) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OpenJogStepInput"]
 N0["L162 if"]
 M -->|포함| N0
 N1["L168 if"]
 M -->|포함| N1
 N2["L169 else"]
 M -->|포함| N2
 N3["L169 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ClearStepKeyInput` · L171–172

[Drilling.UI/Views/CManualPowerStageView.xaml.cs:171–172](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L171-L172)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualPowerStageView.ClearStepKeyInput() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualPowerStageView.xaml.cs:208:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualPowerStageView.xaml.cs:131–131](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L131-L131) | ClearStepKeyInput | False |
| [Drilling.UI/Views/CManualPowerStageView.xaml.cs:150–150](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L150-L150) | ClearStepKeyInput | False |
| [Drilling.UI/Views/CManualPowerStageView.xaml.cs:179–179](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L179-L179) | ClearStepKeyInput | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 172 | assignment | 값을 대상에 대입합니다: _stepKeyButton = null |
| 172 | assignment | 값을 대상에 대입합니다: _stepKeyPanel = null |
| 172 | assignment | 값을 대상에 대입합니다: _stepKey = null |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ClearStepMouseInput` · L173–178

[Drilling.UI/Views/CManualPowerStageView.xaml.cs:173–178](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L173-L178)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualPowerStageView.ClearStepMouseInput(bool) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualPowerStageView.xaml.cs:208:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| releaseCapture | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualPowerStageView.xaml.cs:103–103](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L103-L103) | ClearStepMouseInput | False |
| [Drilling.UI/Views/CManualPowerStageView.xaml.cs:113–113](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L113-L113) | ClearStepMouseInput | False |
| [Drilling.UI/Views/CManualPowerStageView.xaml.cs:147–147](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L147-L147) | ClearStepMouseInput | False |
| [Drilling.UI/Views/CManualPowerStageView.xaml.cs:150–150](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L150-L150) | ClearStepMouseInput | False |
| [Drilling.UI/Views/CManualPowerStageView.xaml.cs:179–179](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L179-L179) | ClearStepMouseInput | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 177 | button.ReleaseMouseCapture | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 175 | local-declaration | 지역 변수를 선언합니다: var button = _stepMouseButton; |
| 175 | variable-initializer | 변수의 초기값을 지정합니다: button = _stepMouseButton |
| 176 | assignment | 값을 대상에 대입합니다: _stepMouseButton = null |
| 176 | assignment | 값을 대상에 대입합니다: _stepMousePanel = null |
| 176 | assignment | 값을 대상에 대입합니다: _stepMouseReleased = false |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: button.ReleaseMouseCapture() |
| 177 | if | 조건에 따라 분기합니다: if (releaseCapture && button?.IsMouseCaptured == true) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ClearStepMouseInput"]
 N0["L177 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CancelPendingStepInput` · L179–179

[Drilling.UI/Views/CManualPowerStageView.xaml.cs:179–179](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L179-L179)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualPowerStageView.CancelPendingStepInput() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualPowerStageView.xaml.cs:208:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualPowerStageView.xaml.cs:35–35](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L35-L35) | CancelPendingStepInput | False |
| [Drilling.UI/Views/CManualPowerStageView.xaml.cs:41–41](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L41-L41) | CancelPendingStepInput | False |
| [Drilling.UI/Views/CManualPowerStageView.xaml.cs:46–46](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L46-L46) | CancelPendingStepInput | False |
| [Drilling.UI/Views/CManualPowerStageView.xaml.cs:50–50](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L50-L50) | CancelPendingStepInput | False |
| [Drilling.UI/Views/CManualPowerStageView.xaml.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L80-L80) | CancelPendingStepInput | False |
| [Drilling.UI/Views/CManualPowerStageView.xaml.cs:157–157](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L157-L157) | CancelPendingStepInput | False |
| [Drilling.UI/Views/CManualPowerStageView.xaml.cs:159–159](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L159-L159) | CancelPendingStepInput | False |
| [Drilling.UI/Views/CManualPowerStageView.xaml.cs:167–167](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L167-L167) | CancelPendingStepInput | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 179 | ClearStepKeyInput | resolved | void Drilling.UI.Views.CManualPowerStageView.ClearStepKeyInput() · Drilling.UI/Views/CManualPowerStageView.xaml.cs:171 |
| 179 | ClearStepMouseInput | resolved | void Drilling.UI.Views.CManualPowerStageView.ClearStepMouseInput(bool) · Drilling.UI/Views/CManualPowerStageView.xaml.cs:173 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearStepKeyInput() |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClearStepMouseInput(true) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReleaseJog` · L180–188

[Drilling.UI/Views/CManualPowerStageView.xaml.cs:180–188](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L180-L188)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualPowerStageView.ReleaseJog() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualPowerStageView.xaml.cs:208:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualPowerStageView.xaml.cs:35–35](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L35-L35) | ReleaseJog | False |
| [Drilling.UI/Views/CManualPowerStageView.xaml.cs:41–41](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L41-L41) | ReleaseJog | False |
| [Drilling.UI/Views/CManualPowerStageView.xaml.cs:46–46](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L46-L46) | ReleaseJog | False |
| [Drilling.UI/Views/CManualPowerStageView.xaml.cs:50–50](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L50-L50) | ReleaseJog | False |
| [Drilling.UI/Views/CManualPowerStageView.xaml.cs:90–90](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L90-L90) | ReleaseJog | False |
| [Drilling.UI/Views/CManualPowerStageView.xaml.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L94-L94) | ReleaseJog | False |
| [Drilling.UI/Views/CManualPowerStageView.xaml.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L101-L101) | ReleaseJog | False |
| [Drilling.UI/Views/CManualPowerStageView.xaml.cs:119–119](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L119-L119) | ReleaseJog | False |
| [Drilling.UI/Views/CManualPowerStageView.xaml.cs:135–135](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L135-L135) | ReleaseJog | False |
| [Drilling.UI/Views/CManualPowerStageView.xaml.cs:157–157](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L157-L157) | ReleaseJog | False |
| [Drilling.UI/Views/CManualPowerStageView.xaml.cs:159–159](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L159-L159) | ReleaseJog | False |
| [Drilling.UI/Views/CManualPowerStageView.xaml.cs:167–167](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L167-L167) | ReleaseJog | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 186 | .StopHoldJog | resolved | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.StopHoldJog() · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:351 |
| 187 | button.ReleaseMouseCapture | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 182 | local-declaration | 지역 변수를 선언합니다: var button = _heldJog; |
| 182 | variable-initializer | 변수의 초기값을 지정합니다: button = _heldJog |
| 183 | if | 조건에 따라 분기합니다: if (button is null) |
| 183 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 184 | local-declaration | 지역 변수를 선언합니다: var panel = _heldJogPanel; |
| 184 | variable-initializer | 변수의 초기값을 지정합니다: panel = _heldJogPanel |
| 185 | assignment | 값을 대상에 대입합니다: _heldJog = null |
| 185 | assignment | 값을 대상에 대입합니다: _heldJogPanel = null |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .StopHoldJog() |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: button.ReleaseMouseCapture() |
| 187 | if | 조건에 따라 분기합니다: if (button.IsMouseCaptured) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReleaseJog"]
 N0["L183 if"]
 M -->|포함| N0
 N1["L187 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.UI/Views/CManualPowerStageView.xaml.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
