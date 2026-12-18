# Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 543678f2c0c5632cfffefca3a42214eb50f93a8c |
| 원본 SHA256 | 3cff80739fc40ccb8856d0a2bff6b94b76aca532f8d8a5c78fc171ec4a97ccfc |
| 파일 분류 | code |
| 원본 크기/행 | 5,443 bytes / 140 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../../diagrams/files/df520b916fa38eb5795a.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CMenuMonitor | ClassDeclaration | 7–140 | CMenuMonitor |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| TiltLockedMessage | FieldDeclaration | L9–9 | string Drilling.UI.Menu.Menus.CMenuMonitor.TiltLockedMessage |
| _unlockedTilt | FieldDeclaration | L10–10 | string? Drilling.UI.Menu.Menus.CMenuMonitor._unlockedTilt |
| _tiltSession | FieldDeclaration | L11–11 | int Drilling.UI.Menu.Menus.CMenuMonitor._tiltSession |
| IsXpsOperationUnlocked | PropertyDeclaration | L13–13 | bool Drilling.UI.Menu.Menus.CMenuMonitor.IsXpsOperationUnlocked |
| IsDoeOperationUnlocked | PropertyDeclaration | L14–14 | bool Drilling.UI.Menu.Menus.CMenuMonitor.IsDoeOperationUnlocked |
| TiltLockText | PropertyDeclaration | L15–15 | string Drilling.UI.Menu.Menus.CMenuMonitor.TiltLockText |
| IsXpsOperationUnlockedChanged | EventFieldDeclaration | L16–16 | System.EventHandler? Drilling.UI.Menu.Menus.CMenuMonitor.IsXpsOperationUnlockedChanged |
| IsDoeOperationUnlockedChanged | EventFieldDeclaration | L17–17 | System.EventHandler? Drilling.UI.Menu.Menus.CMenuMonitor.IsDoeOperationUnlockedChanged |
| TiltLockTextChanged | EventFieldDeclaration | L18–18 | System.EventHandler? Drilling.UI.Menu.Menus.CMenuMonitor.TiltLockTextChanged |
| NotifyTiltLock | MethodDeclaration | L20–26 | void Drilling.UI.Menu.Menus.CMenuMonitor.NotifyTiltLock() |
| ToggleTiltLock | MethodDeclaration | L28–58 | void Drilling.UI.Menu.Menus.CMenuMonitor.ToggleTiltLock(Window) |
| OnDeactivated | MethodDeclaration | L60–64 | void Drilling.UI.Menu.Menus.CMenuMonitor.OnDeactivated() |
| LockTiltOperation | MethodDeclaration | L66–74 | void Drilling.UI.Menu.Menus.CMenuMonitor.LockTiltOperation() |
| StopJogOnLock | MethodDeclaration | L76–90 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuMonitor.StopJogOnLock(string) |
| CanOperateTilt | MethodDeclaration | L92–97 | bool Drilling.UI.Menu.Menus.CMenuMonitor.CanOperateTilt(string, string) |
| XpsLimits | MethodDeclaration | L99–118 | (double Speed, double Acceleration) Drilling.UI.Menu.Menus.CMenuMonitor.XpsLimits(string) |
| XpsInputMaximum | MethodDeclaration | L120–125 | double Drilling.UI.Menu.Menus.CMenuMonitor.XpsInputMaximum(string) |
| XpsProfileLimitMessage | MethodDeclaration | L127–131 | string Drilling.UI.Menu.Menus.CMenuMonitor.XpsProfileLimitMessage(string) |
| TryReadXpsProfile | MethodDeclaration | L133–139 | bool Drilling.UI.Menu.Menus.CMenuMonitor.TryReadXpsProfile(string, out double, out double) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `TiltLockedMessage` · L9–9

[Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:9–9](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs#L9-L9)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CMenuMonitor.TiltLockedMessage |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:121:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 9 | variable-initializer | 변수의 초기값을 지정합니다: TiltLockedMessage = "조작이 잠겨 있습니다. OPERATION LOGIN 후 사용해 주세요." |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_unlockedTilt` · L10–10

[Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:10–10](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs#L10-L10)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Menu.Menus.CMenuMonitor._unlockedTilt |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:121:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_tiltSession` · L11–11

[Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:11–11](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs#L11-L11)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Menu.Menus.CMenuMonitor._tiltSession |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:121:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsXpsOperationUnlocked` · L13–13

[Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs#L13-L13)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CMenuMonitor.IsXpsOperationUnlocked |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:121:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsDoeOperationUnlocked` · L14–14

[Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs#L14-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CMenuMonitor.IsDoeOperationUnlocked |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:121:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `TiltLockText` · L15–15

[Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CMenuMonitor.TiltLockText |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:121:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 15 | conditional-expression | 조건에 따라 결과식을 선택합니다: _unlockedTilt is null ? "OPERATION LOGIN" : "OPERATION LOCK" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `IsXpsOperationUnlockedChanged` · L16–16

[Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.EventHandler? Drilling.UI.Menu.Menus.CMenuMonitor.IsXpsOperationUnlockedChanged |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.EventHandler? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:121:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `IsDoeOperationUnlockedChanged` · L17–17

[Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.EventHandler? Drilling.UI.Menu.Menus.CMenuMonitor.IsDoeOperationUnlockedChanged |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.EventHandler? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:121:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `TiltLockTextChanged` · L18–18

[Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs#L18-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.EventHandler? Drilling.UI.Menu.Menus.CMenuMonitor.TiltLockTextChanged |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.EventHandler? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:121:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NotifyTiltLock` · L20–26

[Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:20–26](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs#L20-L26)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMenuMonitor.NotifyTiltLock() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:121:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:56–56](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs#L56-L56) | NotifyTiltLock | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:72–72](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs#L72-L72) | NotifyTiltLock | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 23 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler.Invoke(object?, System.EventArgs) |
| 24 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler.Invoke(object?, System.EventArgs) |
| 25 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler.Invoke(object?, System.EventArgs) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, EventArgs.Empty) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, EventArgs.Empty) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, EventArgs.Empty) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ToggleTiltLock` · L28–58

[Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:28–58](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs#L28-L58)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMenuMonitor.ToggleTiltLock(Window) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:121:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| owner | Window | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 35 | LockTiltOperation | resolved | void Drilling.UI.Menu.Menus.CMenuMonitor.LockTiltOperation() · Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:66 |
| 41 | new CPasswordInputDialog | resolved | Drilling.UI.Popup.CPasswordInputDialog.CPasswordInputDialog(string, string) · Drilling.UI/Popup/CPasswordInputDialog.xaml.cs:13 |
| 42 | dialog.ShowDialog | unresolved | None |
| 46 | _settingManager.GetValue | candidate | OverloadResolutionFailure |
| 47 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 47 | string.Equals | resolved | bool string.Equals(string?, string?, System.StringComparison) |
| 49 | CRecipeConfirmDialog.ShowWarning | candidate | OverloadResolutionFailure |
| 49 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 56 | NotifyTiltLock | resolved | void Drilling.UI.Menu.Menus.CMenuMonitor.NotifyTiltLock() · Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:20 |
| 57 | _setStatusMessage | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 30 | local-declaration | 지역 변수를 선언합니다: var tab = SelectedTab; |
| 30 | variable-initializer | 변수의 초기값을 지정합니다: tab = SelectedTab |
| 31 | if | 조건에 따라 분기합니다: if (tab is not ("XPS" or "PICO MOTOR")) |
| 32 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 33 | if | 조건에 따라 분기합니다: if (_unlockedTilt != null) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LockTiltOperation() |
| 36 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 39 | local-declaration | 지역 변수를 선언합니다: var session = _tiltSession; |
| 39 | variable-initializer | 변수의 초기값을 지정합니다: session = _tiltSession |
| 40 | conditional-expression | 조건에 따라 결과식을 선택합니다: tab == "XPS" ? "SCANNER TILT" : "DOE TILT" |
| 40 | local-declaration | 지역 변수를 선언합니다: var heading = tab == "XPS" ? "SCANNER TILT" : "DOE TILT"; |
| 40 | variable-initializer | 변수의 초기값을 지정합니다: heading = tab == "XPS" ? "SCANNER TILT" : "DOE TILT" |
| 41 | assignment | 값을 대상에 대입합니다: Owner = owner |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CPasswordInputDialog(heading: heading + " Password") { Owner = owner } |
| 41 | local-declaration | 지역 변수를 선언합니다: var dialog = new CPasswordInputDialog(heading: heading + " Password") { Owner = owner }; |
| 41 | variable-initializer | 변수의 초기값을 지정합니다: dialog = new CPasswordInputDialog(heading: heading + " Password") { Owner = owner } |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dialog.ShowDialog() |
| 42 | if | 조건에 따라 분기합니다: if (dialog.ShowDialog() != true &#124;&#124; SelectedTab != tab &#124;&#124; session != _tiltSession) |
| 43 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 45 | conditional-expression | 조건에 따라 결과식을 선택합니다: tab == "XPS" ? CTiltOperationPassword.XpsKey : CTiltOperationPassword.DoeKey |
| 45 | local-declaration | 지역 변수를 선언합니다: var key = tab == "XPS" ? CTiltOperationPassword.XpsKey : CTiltOperationPassword.DoeKey; |
| 45 | variable-initializer | 변수의 초기값을 지정합니다: key = tab == "XPS" ? CTiltOperationPassword.XpsKey : CTiltOperationPassword.DoeKey |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _settingManager.GetValue(EN_SETTING_TAB.Option, key) |
| 46 | local-declaration | 지역 변수를 선언합니다: var expected = _settingManager.GetValue(EN_SETTING_TAB.Option, key); |
| 46 | variable-initializer | 변수의 초기값을 지정합니다: expected = _settingManager.GetValue(EN_SETTING_TAB.Option, key) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(expected) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Equals(expected, dialog.ResultPassword, StringComparison.Ordinal) |
| 47 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(expected) &#124;&#124; !string.Equals(expected, dialog.ResultPassword, StringComparison.Ordinal)) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(expected) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowWarning(heading, string.IsNullOrWhiteSpace(expected) ? "SETTING → COMMON → PM에서 조작 비밀번호를 확인해 주세요." : "비밀번호가 일치하지 않습니다.", owner) |
| 49 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(expected) ? "SETTING → COMMON → PM에서 조작 비밀번호를 확인해 주세요." : "비밀번호가 일치하지 않습니다." |
| 52 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 55 | assignment | 값을 대상에 대입합니다: _unlockedTilt = tab |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NotifyTiltLock() |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _setStatusMessage($"{heading} OPERATION unlocked.") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ToggleTiltLock"]
 N0["L31 if"]
 M -->|포함| N0
 N1["L33 if"]
 M -->|포함| N1
 N2["L42 if"]
 M -->|포함| N2
 N3["L47 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnDeactivated` · L60–64

[Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:60–64](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs#L60-L64)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMenuMonitor.OnDeactivated() |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:121:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 62 | LockTiltOperation | resolved | void Drilling.UI.Menu.Menus.CMenuMonitor.LockTiltOperation() · Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:66 |
| 63 | base.OnDeactivated | resolved · 동적 구현 선택 가능 | void Drilling.UI.Menu.Menus.CMenuBase.OnDeactivated() · Drilling.UI/Menu/Menus/CMenuBase.cs:24 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LockTiltOperation() |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnDeactivated() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LockTiltOperation` · L66–74

[Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:66–74](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs#L66-L74)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMenuMonitor.LockTiltOperation() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:121:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:35–35](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs#L35-L35) | LockTiltOperation | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs#L62-L62) | LockTiltOperation | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:1305–1305](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L1305-L1305) | LockTiltOperation | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:1849–1849](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L1849-L1849) | LockTiltOperation | False |
| [Drilling.UI/Views/CMonitorView.xaml.cs:103–103](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Views/CMonitorView.xaml.cs#L103-L103) | .LockTiltOperation | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 72 | NotifyTiltLock | resolved | void Drilling.UI.Menu.Menus.CMenuMonitor.NotifyTiltLock() · Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:20 |
| 73 | StopJogOnLock | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuMonitor.StopJogOnLock(string) · Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:76 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 68 | local-declaration | 지역 변수를 선언합니다: var previous = _unlockedTilt; |
| 68 | variable-initializer | 변수의 초기값을 지정합니다: previous = _unlockedTilt |
| 69 | if | 조건에 따라 분기합니다: if (previous is null) |
| 70 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 71 | assignment | 값을 대상에 대입합니다: _unlockedTilt = null |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NotifyTiltLock() |
| 73 | assignment | 값을 대상에 대입합니다: _ = StopJogOnLock(previous) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StopJogOnLock(previous) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["LockTiltOperation"]
 N0["L69 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `StopJogOnLock` · L76–90

[Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:76–90](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs#L76-L90)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuMonitor.StopJogOnLock(string) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:121:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| previous | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:73–73](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs#L73-L73) | StopJogOnLock | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 81 | StopXpsJog | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuMonitor.StopXpsJog() · Drilling.UI/Menu/Menus/CMenuMonitor.cs:5360 |
| 83 | StopPicoJog | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuMonitor.StopPicoJog() · Drilling.UI/Menu/Menus/CMenuMonitor.cs:5859 |
| 87 | _setStatusMessage | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |
| 88 | CRecipeConfirmDialog.ShowWarning | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 78 | try | 예외 처리 범위입니다: try |
| 80 | if | 조건에 따라 분기합니다: if (previous == "XPS") |
| 81 | await | 비동기 완료를 기다립니다: await StopXpsJog() |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StopXpsJog() |
| 82 | else | 앞 조건이 거짓인 경로입니다: else |
| 83 | await | 비동기 완료를 기다립니다: await StopPicoJog() |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StopPicoJog() |
| 85 | catch | 지정 예외를 처리합니다: catch (Exception ex) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _setStatusMessage($"{previous} JOG STOP failed. {ex.Message}") |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowWarning($"{previous} JOG STOP", ex.Message) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["StopJogOnLock"]
 N0["L78 try"]
 M -->|포함| N0
 N1["L80 if"]
 N0 -->|포함| N1
 N2["L82 else"]
 N1 -->|포함| N2
 N3["L85 catch"]
 N0 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CanOperateTilt` · L92–97

[Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:92–97](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs#L92-L97)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CMenuMonitor.CanOperateTilt(string, string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:121:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| tab | string | None | False /  |
| key | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:1416–1416](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L1416-L1416) | CanOperateTilt | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:5181–5181](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L5181-L5181) | CanOperateTilt | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:5716–5716](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L5716-L5716) | CanOperateTilt | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 92 | switch-expression | 값별 결과식을 선택합니다: tab switch { "XPS" => IsXpsOperationUnlocked &#124;&#124; key is "STOP" or "REFRESH", "PICO MOTOR" => IsDoeOperationUnlocked &#124;&#124; key is "CONNECT" or "DISCONNECT" or "MOTOR1" or "MOTOR2" or "MOTOR3" or "MOTOR4", _ => true } |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CanOperateTilt"]
 N0["L92 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `XpsLimits` · L99–118

[Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:99–118](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs#L99-L118)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (double Speed, double Acceleration) Drilling.UI.Menu.Menus.CMenuMonitor.XpsLimits(string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | (double Speed, double Acceleration) |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:121:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| profile | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:122–122](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs#L122-L122) | XpsLimits | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:129–129](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs#L129-L129) | XpsLimits | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:137–137](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs#L137-L137) | XpsLimits | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 109 | _motionManager.GetXpsProfileLimits | resolved | (double Speed, double Acceleration) Drilling.Common.Motion.CMotionManager.GetXpsProfileLimits(string) · Drilling.Common/Motion/CMotionManager.cs:175 |
| 110 | Math.Min | resolved | double System.Math.Min(double, double) |
| 111 | Math.Min | resolved | double System.Math.Min(double, double) |
| 113 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 117 | _motionManager.GetXpsProfileLimits | resolved | (double Speed, double Acceleration) Drilling.Common.Motion.CMotionManager.GetXpsProfileLimits(string) · Drilling.Common/Motion/CMotionManager.cs:175 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 101 | if | 조건에 따라 분기합니다: if (profile == "Multi") |
| 104 | local-declaration | 지역 변수를 선언합니다: var speed = double.PositiveInfinity; |
| 104 | variable-initializer | 변수의 초기값을 지정합니다: speed = double.PositiveInfinity |
| 105 | local-declaration | 지역 변수를 선언합니다: var acceleration = double.PositiveInfinity; |
| 105 | variable-initializer | 변수의 초기값을 지정합니다: acceleration = double.PositiveInfinity |
| 106 | foreach | 컬렉션 요소를 순회합니다: foreach (var row in MultiMoveAxisRows) |
| 108 | continue | 다음 반복으로 진행합니다: continue; |
| 108 | if | 조건에 따라 분기합니다: if (!row.IsSelected) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _motionManager.GetXpsProfileLimits(row.AxisId) |
| 109 | local-declaration | 지역 변수를 선언합니다: var axis = _motionManager.GetXpsProfileLimits(row.AxisId); |
| 109 | variable-initializer | 변수의 초기값을 지정합니다: axis = _motionManager.GetXpsProfileLimits(row.AxisId) |
| 110 | assignment | 값을 대상에 대입합니다: speed = Math.Min(speed, axis.Speed) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(speed, axis.Speed) |
| 111 | assignment | 값을 대상에 대입합니다: acceleration = Math.Min(acceleration, axis.Acceleration) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(acceleration, axis.Acceleration) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(speed) |
| 113 | if | 조건에 따라 분기합니다: if (double.IsFinite(speed)) |
| 114 | return | 호출자에게 값 또는 제어를 반환합니다: return (speed, acceleration); |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _motionManager.GetXpsProfileLimits(_selectedAxisId) |
| 117 | return | 호출자에게 값 또는 제어를 반환합니다: return _motionManager.GetXpsProfileLimits(_selectedAxisId); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["XpsLimits"]
 N0["L101 if"]
 M -->|포함| N0
 N1["L106 foreach"]
 N0 -->|포함| N1
 N2["L108 if"]
 N1 -->|포함| N2
 N3["L113 if"]
 N0 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `XpsInputMaximum` · L120–125

[Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:120–125](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs#L120-L125)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Menu.Menus.CMenuMonitor.XpsInputMaximum(string) |
| 접근/수식자 | Internal / internal |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:121:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameter | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:2523–2523](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L2523-L2523) | XpsInputMaximum | False |
| [Drilling.UI/Views/CMonitorView.xaml.cs:384–384](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Views/CMonitorView.xaml.cs#L384-L384) | monitor.XpsInputMaximum | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 122 | XpsLimits | resolved | (double Speed, double Acceleration) Drilling.UI.Menu.Menus.CMenuMonitor.XpsLimits(string) · Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:99 |
| 122 | parameter.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 123 | parameter.EndsWith | resolved | bool string.EndsWith(string, System.StringComparison) |
| 124 | parameter.EndsWith | resolved | bool string.EndsWith(string, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 122 | assignment | 값을 대상에 대입합니다: var (speed, acceleration) = XpsLimits(parameter.StartsWith("Multi ", StringComparison.Ordinal) ? "Multi" : "") |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: XpsLimits(parameter.StartsWith("Multi ", StringComparison.Ordinal) ? "Multi" : "") |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameter.StartsWith("Multi ", StringComparison.Ordinal) |
| 122 | conditional-expression | 조건에 따라 결과식을 선택합니다: parameter.StartsWith("Multi ", StringComparison.Ordinal) ? "Multi" : "" |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameter.EndsWith(" Speed", StringComparison.Ordinal) |
| 123 | conditional-expression | 조건에 따라 결과식을 선택합니다: parameter.EndsWith(" Speed", StringComparison.Ordinal) ? speed : parameter.EndsWith(" Acceleration", StringComparison.Ordinal) ? acceleration : 0 |
| 123 | return | 호출자에게 값 또는 제어를 반환합니다: return parameter.EndsWith(" Speed", StringComparison.Ordinal) ? speed : parameter.EndsWith(" Acceleration", StringComparison.Ordinal) ? acceleration : 0; |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameter.EndsWith(" Acceleration", StringComparison.Ordinal) |
| 124 | conditional-expression | 조건에 따라 결과식을 선택합니다: parameter.EndsWith(" Acceleration", StringComparison.Ordinal) ? acceleration : 0 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `XpsProfileLimitMessage` · L127–131

[Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:127–131](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs#L127-L131)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CMenuMonitor.XpsProfileLimitMessage(string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:121:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| profile | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:5253–5253](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L5253-L5253) | XpsProfileLimitMessage | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:5315–5315](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L5315-L5315) | XpsProfileLimitMessage | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:5408–5408](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L5408-L5408) | XpsProfileLimitMessage | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 129 | XpsLimits | resolved | (double Speed, double Acceleration) Drilling.UI.Menu.Menus.CMenuMonitor.XpsLimits(string) · Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:99 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: XpsLimits(profile) |
| 129 | local-declaration | 지역 변수를 선언합니다: var limits = XpsLimits(profile); |
| 129 | variable-initializer | 변수의 초기값을 지정합니다: limits = XpsLimits(profile) |
| 130 | return | 호출자에게 값 또는 제어를 반환합니다: return $"{profile} 속도는 0 초과 {limits.Speed} mm/s 이하, 가속도는 0 초과 {limits.Acceleration} mm/s² 이하로 입력해 주세요. (JHMI_MOTOR.csv)"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryReadXpsProfile` · L133–139

[Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:133–139](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs#L133-L139)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CMenuMonitor.TryReadXpsProfile(string, out double, out double) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:121:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| profile | string | None | False /  |
| velocity | double | Out | False /  |
| acceleration | double | Out | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:5252–5252](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L5252-L5252) | TryReadXpsProfile | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:5312–5312](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L5312-L5312) | TryReadXpsProfile | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:5407–5407](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L5407-L5407) | TryReadXpsProfile | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 135 | TryReadPositiveOperationField | resolved | bool Drilling.UI.Menu.Menus.CMenuMonitor.TryReadPositiveOperationField(string, out double) · Drilling.UI/Menu/Menus/CMenuMonitor.cs:1787 |
| 136 | TryReadPositiveOperationField | resolved | bool Drilling.UI.Menu.Menus.CMenuMonitor.TryReadPositiveOperationField(string, out double) · Drilling.UI/Menu/Menus/CMenuMonitor.cs:1787 |
| 137 | XpsLimits | resolved | (double Speed, double Acceleration) Drilling.UI.Menu.Menus.CMenuMonitor.XpsLimits(string) · Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:99 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryReadPositiveOperationField(profile + " Speed", out velocity) |
| 135 | local-declaration | 지역 변수를 선언합니다: var speedValid = TryReadPositiveOperationField(profile + " Speed", out velocity); |
| 135 | variable-initializer | 변수의 초기값을 지정합니다: speedValid = TryReadPositiveOperationField(profile + " Speed", out velocity) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryReadPositiveOperationField(profile + " Acceleration", out acceleration) |
| 136 | local-declaration | 지역 변수를 선언합니다: var accelValid = TryReadPositiveOperationField(profile + " Acceleration", out acceleration); |
| 136 | variable-initializer | 변수의 초기값을 지정합니다: accelValid = TryReadPositiveOperationField(profile + " Acceleration", out acceleration) |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: XpsLimits(profile) |
| 137 | local-declaration | 지역 변수를 선언합니다: var limits = XpsLimits(profile); |
| 137 | variable-initializer | 변수의 초기값을 지정합니다: limits = XpsLimits(profile) |
| 138 | return | 호출자에게 값 또는 제어를 반환합니다: return speedValid && accelValid && velocity <= limits.Speed && acceleration <= limits.Acceleration; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
