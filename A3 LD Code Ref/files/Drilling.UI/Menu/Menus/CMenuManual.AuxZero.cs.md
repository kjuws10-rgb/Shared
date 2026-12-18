# Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 543678f2c0c5632cfffefca3a42214eb50f93a8c |
| 원본 SHA256 | 769968efc80fc2e2e449cdf6d2e1eac5f32fec01a46b31b79d573613a4022d56 |
| 파일 분류 | code |
| 원본 크기/행 | 9,808 bytes / 187 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../../diagrams/files/fbf48a7a6f4a43e6994b.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CMenuManual | ClassDeclaration | 10–187 | CMenuManual |
| AuxTarget | RecordDeclaration | 12–15 | AuxTarget |
| AuxProgress | ClassDeclaration | 17–25 | AuxProgress: IProgress<ST_MOF_ZERO_PROGRESS> |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| Label | PropertyDeclaration | L14–14 | string Drilling.UI.Menu.Menus.CMenuManual.AuxTarget.Label |
| Report | MethodDeclaration | L19–24 | void Drilling.UI.Menu.Menus.CMenuManual.AuxProgress.Report(Drilling.Common.Automation.ST_MOF_ZERO_PROGRESS) |
| _motionAuxZeroCommand | FieldDeclaration | L27–27 | Drilling.UI.Menu.CButtonCommand? Drilling.UI.Menu.Menus.CMenuManual._motionAuxZeroCommand |
| _motionAuxZeroRun | FieldDeclaration | L28–28 | System.Threading.CancellationTokenSource? Drilling.UI.Menu.Menus.CMenuManual._motionAuxZeroRun |
| _motionAuxEnabled | FieldDeclaration | L29–29 | bool Drilling.UI.Menu.Menus.CMenuManual._motionAuxEnabled |
| IsMotionAuxZeroBusy | PropertyDeclaration | L30–30 | bool Drilling.UI.Menu.Menus.CMenuManual.IsMotionAuxZeroBusy |
| MotionAuxZeroAllowed | PropertyDeclaration | L31–31 | System.Func<bool>? Drilling.UI.Menu.Menus.CMenuManual.MotionAuxZeroAllowed |
| get_MotionAuxZeroAllowed | GetAccessorDeclaration | L31–31 | System.Func<bool>? Drilling.UI.Menu.Menus.CMenuManual.MotionAuxZeroAllowed.get |
| set_MotionAuxZeroAllowed | SetAccessorDeclaration | L31–31 | void Drilling.UI.Menu.Menus.CMenuManual.MotionAuxZeroAllowed.set |
| MotionAuxZeroCommand | PropertyDeclaration | L32–35 | Drilling.UI.Menu.CButtonCommand Drilling.UI.Menu.Menus.CMenuManual.MotionAuxZeroCommand |
| MotionEncoderAxis | MethodDeclaration | L37–38 | string Drilling.UI.Menu.Menus.CMenuManual.MotionEncoderAxis(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, int) |
| CanStartMotionAuxZero | MethodDeclaration | L40–44 | bool Drilling.UI.Menu.Menus.CMenuManual.CanStartMotionAuxZero() |
| RefreshMotionAux | MethodDeclaration | L46–73 | void Drilling.UI.Menu.Menus.CMenuManual.RefreshMotionAux(Drilling.UI.Menu.Menus.CMenuManual.AuxTarget[]?) |
| GetMotionAuxTargets | MethodDeclaration | L75–98 | Drilling.UI.Menu.Menus.CMenuManual.AuxTarget[] Drilling.UI.Menu.Menus.CMenuManual.GetMotionAuxTargets(object?, System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>) |
| RefreshMotionAuxCommands | MethodDeclaration | L100–107 | void Drilling.UI.Menu.Menus.CMenuManual.RefreshMotionAuxCommands(Drilling.UI.Menu.Menus.CMenuManual.AuxTarget[]?) |
| RunMotionAuxZero | MethodDeclaration | L109–186 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuManual.RunMotionAuxZero(object?) |

## 멤버별 상세 계약·호출·처리 해설

### PropertyDeclaration `Label` · L14–14

[Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs#L14-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CMenuManual.AuxTarget.Label |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:282:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Report` · L19–24

[Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:19–24](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs#L19-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMenuManual.AuxProgress.Report(Drilling.Common.Automation.ST_MOF_ZERO_PROGRESS) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:443:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | Drilling.Common.Automation.ST_MOF_ZERO_PROGRESS | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 22 | dialog.Dispatcher.InvokeAsync | unresolved | None |
| 23 | dialog.UpdateProgress | resolved | void Drilling.UI.Popup.CMotionAuxZeroProgressDialog.UpdateProgress(Drilling.Common.Automation.ST_MOF_ZERO_PROGRESS, string) · Drilling.UI/Popup/CMotionAuxZeroProgressDialog.xaml.cs:18 |
| 23 | axes.First | resolved | Drilling.UI.Menu.Menus.CMenuManual.AuxTarget System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.CMenuManual.AuxTarget>.First<Drilling.UI.Menu.Menus.CMenuManual.AuxTarget>(System.Func<Drilling.UI.Menu.Menus.CMenuManual.AuxTarget, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 22 | assignment | 값을 대상에 대입합니다: _ = dialog.Dispatcher.InvokeAsync(() => dialog.UpdateProgress(value, axes.First(t => t.Encoder == value.Target).Label), DispatcherPriority.Normal) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dialog.Dispatcher.InvokeAsync(() => dialog.UpdateProgress(value, axes.First(t => t.Encoder == value.Target).Label), DispatcherPriority.Normal) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dialog.UpdateProgress(value, axes.First(t => t.Encoder == value.Target).Label) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: axes.First(t => t.Encoder == value.Target) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_motionAuxZeroCommand` · L27–27

[Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:27–27](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs#L27-L27)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.CButtonCommand? Drilling.UI.Menu.Menus.CMenuManual._motionAuxZeroCommand |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Menu.CButtonCommand? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:234:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_motionAuxZeroRun` · L28–28

[Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:28–28](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs#L28-L28)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.CancellationTokenSource? Drilling.UI.Menu.Menus.CMenuManual._motionAuxZeroRun |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Threading.CancellationTokenSource? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:234:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_motionAuxEnabled` · L29–29

[Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:29–29](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs#L29-L29)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CMenuManual._motionAuxEnabled |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:234:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsMotionAuxZeroBusy` · L30–30

[Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs#L30-L30)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CMenuManual.IsMotionAuxZeroBusy |
| 접근/수식자 | Internal / internal |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:234:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `MotionAuxZeroAllowed` · L31–31

[Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs#L31-L31)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<bool>? Drilling.UI.Menu.Menus.CMenuManual.MotionAuxZeroAllowed |
| 접근/수식자 | Internal / internal |
| 반환/값 타입 | System.Func<bool>? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:234:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_MotionAuxZeroAllowed` · L31–31

[Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs#L31-L31)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<bool>? Drilling.UI.Menu.Menus.CMenuManual.MotionAuxZeroAllowed.get |
| 접근/수식자 | Internal / get |
| 반환/값 타입 | System.Func<bool>? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:234:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_MotionAuxZeroAllowed` · L31–31

[Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs#L31-L31)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMenuManual.MotionAuxZeroAllowed.set |
| 접근/수식자 | Internal / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:234:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Func<bool>? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `MotionAuxZeroCommand` · L32–35

[Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:32–35](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs#L32-L35)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.CButtonCommand Drilling.UI.Menu.Menus.CMenuManual.MotionAuxZeroCommand |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.UI.Menu.CButtonCommand |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:234:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 32 | new | resolved | Drilling.UI.Menu.CButtonCommand.CButtonCommand(System.Action<object?>, System.Predicate<object?>?) · Drilling.UI/Menu/CButtonCommand.cs:9 |
| 33 | RunMotionAuxZero | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuManual.RunMotionAuxZero(object?) · Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:109 |
| 35 | ManualControllerHeads.Contains | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_MANUAL_CONTROLLER_HEAD>.Contains<Drilling.UI.Menu.Menus.ST_MANUAL_CONTROLLER_HEAD>(Drilling.UI.Menu.Menus.ST_MANUAL_CONTROLLER_HEAD) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 32 | assignment | 값을 대상에 대입합니다: _motionAuxZeroCommand ??= new( async parameter => await RunMotionAuxZero(parameter), parameter => _motionAuxEnabled && (parameter is "ALL" &#124;&#124; parameter is ST_MANUAL_CONTROLLER_HEAD row && ManualControllerHeads.Contains(row))) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new( async parameter => await RunMotionAuxZero(parameter), parameter => _motionAuxEnabled && (parameter is "ALL" &#124;&#124; parameter is ST_MANUAL_CONTROLLER_HEAD row && ManualControllerHeads.Contains(row))) |
| 33 | await | 비동기 완료를 기다립니다: await RunMotionAuxZero(parameter) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunMotionAuxZero(parameter) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ManualControllerHeads.Contains(row) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `MotionEncoderAxis` · L37–38

[Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:37–38](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs#L37-L38)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CMenuManual.MotionEncoderAxis(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:234:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| options | System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER> | None | False /  |
| head | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:52–52](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs#L52-L52) | MotionEncoderAxis | False |
| [Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:88–88](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs#L88-L88) | MotionEncoderAxis | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 38 | ReadHeadSettingText | resolved | string Drilling.UI.Menu.Menus.CMenuManual.ReadHeadSettingText(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, string, int, params string[]) · Drilling.UI/Menu/Menus/CMenuManual.cs:1277 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadHeadSettingText(options, "", head, "ENCODER_AXIS", "X_AXIS") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CanStartMotionAuxZero` · L40–44

[Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:40–44](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs#L40-L44)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CMenuManual.CanStartMotionAuxZero() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:234:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:68–68](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs#L68-L68) | CanStartMotionAuxZero | False |
| [Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:114–114](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs#L114-L114) | CanStartMotionAuxZero | False |
| [Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:134–134](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs#L134-L134) | CanStartMotionAuxZero | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 43 | ManualControllerHeads.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_MANUAL_CONTROLLER_HEAD>.Any<Drilling.UI.Menu.Menus.ST_MANUAL_CONTROLLER_HEAD>(System.Func<Drilling.UI.Menu.Menus.ST_MANUAL_CONTROLLER_HEAD, bool>) |
| 44 | .Invoke | resolved · 동적 구현 선택 가능 | bool System.Func<bool>.Invoke() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ManualControllerHeads.Any(row => row.IsDioBusy) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshMotionAux` · L46–73

[Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:46–73](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs#L46-L73)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMenuManual.RefreshMotionAux(Drilling.UI.Menu.Menus.CMenuManual.AuxTarget[]?) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:234:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| verified | Drilling.UI.Menu.Menus.CMenuManual.AuxTarget[]? | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:106–106](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs#L106-L106) | RefreshMotionAux | False |
| [Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:131–131](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs#L131-L131) | RefreshMotionAux | False |
| [Drilling.UI/Menu/Menus/CMenuManual.cs:1757–1757](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.cs#L1757-L1757) | RefreshMotionAux | False |
| [Drilling.UI/Menu/Menus/CMenuManual.cs:6260–6260](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.cs#L6260-L6260) | RefreshMotionAux | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 52 | MotionEncoderAxis | resolved | string Drilling.UI.Menu.Menus.CMenuManual.MotionEncoderAxis(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, int) · Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:37 |
| 54 | row.Axes.FirstOrDefault | resolved | Drilling.UI.Menu.Menus.ST_MANUAL_SCANNER_AXIS? System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_MANUAL_SCANNER_AXIS>.FirstOrDefault<Drilling.UI.Menu.Menus.ST_MANUAL_SCANNER_AXIS>(System.Func<Drilling.UI.Menu.Menus.ST_MANUAL_SCANNER_AXIS, bool>) |
| 55 | axis.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 58 | .Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.CMenuManual.AuxTarget>.Any<Drilling.UI.Menu.Menus.CMenuManual.AuxTarget>(System.Func<Drilling.UI.Menu.Menus.CMenuManual.AuxTarget, bool>) |
| 60 | _manager.automation.StatusSnapshots.GetAuxiliaryFeedback | resolved | Drilling.Common.Automation.ST_AUTOMATION_STATUS_SNAPSHOT<Drilling.Common.Automation.ST_AUXILIARY_FEEDBACK> Drilling.Common.Automation.CAutomationStatusSnapshotService.GetAuxiliaryFeedback(string, int) · Drilling.Common/Automation/CAutomationStatusSnapshotService.cs:354 |
| 61 | sample.IsFresh | resolved | bool Drilling.Common.Automation.ST_AUTOMATION_STATUS_SNAPSHOT<Drilling.Common.Automation.ST_AUXILIARY_FEEDBACK>.IsFresh(System.TimeSpan) · Drilling.Common/Automation/CAutomationStatusSnapshotService.cs:399 |
| 61 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 62 | feedback.Position.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 64 | row.SetMotionAux | resolved | void Drilling.UI.Menu.Menus.ST_MANUAL_CONTROLLER_HEAD.SetMotionAux(string, string) · Drilling.UI/Menu/Menus/CMenuManual.cs:7956 |
| 68 | CanStartMotionAuxZero | resolved | bool Drilling.UI.Menu.Menus.CMenuManual.CanStartMotionAuxZero() · Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:40 |
| 72 | .NotifyCanExecuteChanged | resolved | void Drilling.UI.Menu.CButtonCommand.NotifyCanExecuteChanged() · Drilling.UI/Menu/CButtonCommand.cs:24 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 48 | if | 조건에 따라 분기합니다: if (IsScannerWorkspace && IsManualMotionTab) |
| 50 | foreach | 컬렉션 요소를 순회합니다: foreach (var row in ManualControllerHeads) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MotionEncoderAxis(_manualScannerOptionSettings, row.HeadNo) |
| 52 | local-declaration | 지역 변수를 선언합니다: var axis = MotionEncoderAxis(_manualScannerOptionSettings, row.HeadNo); |
| 52 | variable-initializer | 변수의 초기값을 지정합니다: axis = MotionEncoderAxis(_manualScannerOptionSettings, row.HeadNo) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.Axes.FirstOrDefault(a => a.AxisRole is "X" or "Y" && axis.Equals(a.AxisReference, StringComparison.OrdinalIgnoreCase)) |
| 54 | local-declaration | 지역 변수를 선언합니다: var scanner = row.Axes.FirstOrDefault(a => a.AxisRole is "X" or "Y" && axis.Equals(a.AxisReference, StringComparison.OrdinalIgnoreCase)); |
| 54 | variable-initializer | 변수의 초기값을 지정합니다: scanner = row.Axes.FirstOrDefault(a => a.AxisRole is "X" or "Y" && axis.Equals(a.AxisReference, StringComparison.OrdinalIgnoreCase)) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: axis.Equals(a.AxisReference, StringComparison.OrdinalIgnoreCase) |
| 56 | local-declaration | 지역 변수를 선언합니다: var value = scanner?.AuxFeedback ?? "-"; |
| 56 | variable-initializer | 변수의 초기값을 지정합니다: value = scanner?.AuxFeedback ?? "-" |
| 57 | if | 조건에 따라 분기합니다: if (axis.Length > 0 && row.XAxis is { } x && (scanner is null &#124;&#124; verified?.Any(t => t.Head == row.HeadNo) == true)) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Any(t => t.Head == row.HeadNo) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _manager.automation.StatusSnapshots.GetAuxiliaryFeedback(axis, x.AutomationNo) |
| 60 | local-declaration | 지역 변수를 선언합니다: var sample = _manager.automation.StatusSnapshots.GetAuxiliaryFeedback(axis, x.AutomationNo); |
| 60 | variable-initializer | 변수의 초기값을 지정합니다: sample = _manager.automation.StatusSnapshots.GetAuxiliaryFeedback(axis, x.AutomationNo) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: sample.IsFresh(TimeSpan.FromSeconds(5)) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(5) |
| 61 | if | 조건에 따라 분기합니다: if (sample.IsFresh(TimeSpan.FromSeconds(5)) && sample.Value is { } feedback) |
| 62 | assignment | 값을 대상에 대입합니다: value = feedback.Position.ToString("F3", CultureInfo.InvariantCulture) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: feedback.Position.ToString("F3", CultureInfo.InvariantCulture) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.SetMotionAux(axis, value) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CanStartMotionAuxZero() |
| 68 | local-declaration | 지역 변수를 선언합니다: var enabled = CanStartMotionAuxZero(); |
| 68 | variable-initializer | 변수의 초기값을 지정합니다: enabled = CanStartMotionAuxZero() |
| 69 | if | 조건에 따라 분기합니다: if (_motionAuxEnabled == enabled) |
| 70 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 71 | assignment | 값을 대상에 대입합니다: _motionAuxEnabled = enabled |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .NotifyCanExecuteChanged() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RefreshMotionAux"]
 N0["L48 if"]
 M -->|포함| N0
 N1["L50 foreach"]
 N0 -->|포함| N1
 N2["L57 if"]
 N1 -->|포함| N2
 N3["L61 if"]
 N2 -->|포함| N3
 N4["L69 if"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetMotionAuxTargets` · L75–98

[Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:75–98](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs#L75-L98)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CMenuManual.AuxTarget[] Drilling.UI.Menu.Menus.CMenuManual.GetMotionAuxTargets(object?, System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CMenuManual.AuxTarget[] |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:234:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameter | object? | None | False /  |
| options | System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:118–118](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs#L118-L118) | GetMotionAuxTargets | False |
| [Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:140–140](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs#L140-L140) | GetMotionAuxTargets | False |
| [Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:141–141](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs#L141-L141) | GetMotionAuxTargets | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 80 | ManualControllerHeads.Contains | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_MANUAL_CONTROLLER_HEAD>.Contains<Drilling.UI.Menu.Menus.ST_MANUAL_CONTROLLER_HEAD>(Drilling.UI.Menu.Menus.ST_MANUAL_CONTROLLER_HEAD) |
| 81 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 84 | CScannerStatusSnapshotReader.BuildEnabledHeadNumbers | resolved | System.Collections.Generic.IReadOnlyList<int> Drilling.UI.Menu.Menus.CScannerStatusSnapshotReader.BuildEnabledHeadNumbers(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, int) · Drilling.UI/Menu/Menus/CScannerStatusSnapshotReader.cs:126 |
| 85 | rows.Select(row => { var head = row.HeadNo; var axis = MotionEncoderAxis(options, head); var controller = ReadManualHeadAutomationNo(options, head); var task = ReadManualHeadAutomationTaskNo(options, head); if (!_selectedManualHeadNos.Contains(head) &#124;&#124; !enabled.Contains(head) &#124;&#124; !Regex.IsMatch(axis, @"\A[A-Za-z][A-Za-z0-9_]*\z") &#124;&#124; controller < 0) … | resolved | Drilling.UI.Menu.Menus.CMenuManual.AuxTarget[] System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.CMenuManual.AuxTarget>.ToArray<Drilling.UI.Menu.Menus.CMenuManual.AuxTarget>() |
| 85 | rows.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.CMenuManual.AuxTarget> System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_MANUAL_CONTROLLER_HEAD>.Select<Drilling.UI.Menu.Menus.ST_MANUAL_CONTROLLER_HEAD, Drilling.UI.Menu.Menus.CMenuManual.AuxTarget>(System.Func<Drilling.UI.Menu.Menus.ST_MANUAL_CONTROLLER_HEAD, Drilling.UI.Menu.Menus.CMenuManual.AuxTarget>) |
| 88 | MotionEncoderAxis | resolved | string Drilling.UI.Menu.Menus.CMenuManual.MotionEncoderAxis(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, int) · Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:37 |
| 89 | ReadManualHeadAutomationNo | resolved | int Drilling.UI.Menu.Menus.CMenuManual.ReadManualHeadAutomationNo(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, int) · Drilling.UI/Menu/Menus/CMenuManual.cs:1484 |
| 90 | ReadManualHeadAutomationTaskNo | resolved | int Drilling.UI.Menu.Menus.CMenuManual.ReadManualHeadAutomationTaskNo(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, int) · Drilling.UI/Menu/Menus/CMenuManual.cs:1489 |
| 91 | _selectedManualHeadNos.Contains | resolved | bool System.Collections.Generic.HashSet<int>.Contains(int) |
| 91 | enabled.Contains | resolved | bool System.Collections.Generic.IEnumerable<int>.Contains<int>(int) |
| 92 | Regex.IsMatch | resolved | bool System.Text.RegularExpressions.Regex.IsMatch(string, string) |
| 93 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 94 | _manager.automation.IsSimul | resolved | bool Drilling.Common.Automation.CAutomationManager.IsSimul(int) · Drilling.Common/Automation/CAutomationManager.cs:63 |
| 94 | _manager.automation.IsConnect | resolved | bool Drilling.Common.Automation.CAutomationManager.IsConnect(int) · Drilling.Common/Automation/CAutomationManager.cs:58 |
| 95 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 96 | new AuxTarget | resolved | Drilling.UI.Menu.Menus.CMenuManual.AuxTarget.AuxTarget(int, Drilling.Common.Automation.ST_MOF_ZERO_TARGET) · Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:12 |
| 96 | new | resolved | Drilling.Common.Automation.ST_MOF_ZERO_TARGET.ST_MOF_ZERO_TARGET(int, int, string) · Drilling.Common/Automation/CAutomationManager.cs:1478 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 77 | local-declaration | 지역 변수를 선언합니다: IReadOnlyList<ST_MANUAL_CONTROLLER_HEAD> rows = parameter switch { "ALL" => ManualControllerHeads, ST_MANUAL_CONTROLLER_HEAD row when ManualControllerHeads.Contains(row) => [row], _ => throw new InvalidOperationException("표에서 대상 H |
| 77 | switch-expression | 값별 결과식을 선택합니다: parameter switch { "ALL" => ManualControllerHeads, ST_MANUAL_CONTROLLER_HEAD row when ManualControllerHeads.Contains(row) => [row], _ => throw new InvalidOperationException("표에서 대상 HEAD를 다시 선택해 주세요.") } |
| 77 | variable-initializer | 변수의 초기값을 지정합니다: rows = parameter switch { "ALL" => ManualControllerHeads, ST_MANUAL_CONTROLLER_HEAD row when ManualControllerHeads.Contains(row) => [row], _ => throw new InvalidOperationException("표에서 대상 HEAD를 다시 선택해 주세요.") } |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ManualControllerHeads.Contains(row) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("표에서 대상 HEAD를 다시 선택해 주세요.") |
| 81 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("표에서 대상 HEAD를 다시 선택해 주세요.") |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CScannerStatusSnapshotReader.BuildEnabledHeadNumbers(options) |
| 84 | local-declaration | 지역 변수를 선언합니다: var enabled = CScannerStatusSnapshotReader.BuildEnabledHeadNumbers(options); |
| 84 | variable-initializer | 변수의 초기값을 지정합니다: enabled = CScannerStatusSnapshotReader.BuildEnabledHeadNumbers(options) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Select(row => { var head = row.HeadNo; var axis = MotionEncoderAxis(options, head); var controller = ReadManualHeadAutomationNo(options, head); var task = ReadManualHeadAutomationTaskNo(options, head); if (!_selecte… |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Select(row => { var head = row.HeadNo; var axis = MotionEncoderAxis(options, head); var controller = ReadManualHeadAutomationNo(options, head); var task = ReadManualHeadAutomationTaskNo(options, head); if (!_selecte… |
| 85 | return | 호출자에게 값 또는 제어를 반환합니다: return rows.Select(row => { var head = row.HeadNo; var axis = MotionEncoderAxis(options, head); var controller = ReadManualHeadAutomationNo(options, head); var task = ReadManualHeadAutomationTaskNo(options, head); if (!_selectedMa |
| 87 | local-declaration | 지역 변수를 선언합니다: var head = row.HeadNo; |
| 87 | variable-initializer | 변수의 초기값을 지정합니다: head = row.HeadNo |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MotionEncoderAxis(options, head) |
| 88 | local-declaration | 지역 변수를 선언합니다: var axis = MotionEncoderAxis(options, head); |
| 88 | variable-initializer | 변수의 초기값을 지정합니다: axis = MotionEncoderAxis(options, head) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadManualHeadAutomationNo(options, head) |
| 89 | local-declaration | 지역 변수를 선언합니다: var controller = ReadManualHeadAutomationNo(options, head); |
| 89 | variable-initializer | 변수의 초기값을 지정합니다: controller = ReadManualHeadAutomationNo(options, head) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadManualHeadAutomationTaskNo(options, head) |
| 90 | local-declaration | 지역 변수를 선언합니다: var task = ReadManualHeadAutomationTaskNo(options, head); |
| 90 | variable-initializer | 변수의 초기값을 지정합니다: task = ReadManualHeadAutomationTaskNo(options, head) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selectedManualHeadNos.Contains(head) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: enabled.Contains(head) |
| 91 | if | 조건에 따라 분기합니다: if (!_selectedManualHeadNos.Contains(head) &#124;&#124; !enabled.Contains(head) &#124;&#124; !Regex.IsMatch(axis, @"\A[A-Za-z][A-Za-z0-9_]*\z") &#124;&#124; controller < 0) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Regex.IsMatch(axis, @"\A[A-Za-z][A-Za-z0-9_]*\z") |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"HEAD {head:00}의 사용 여부와 엔코더 축 설정을 확인해 주세요.") |
| 93 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"HEAD {head:00}의 사용 여부와 엔코더 축 설정을 확인해 주세요."); |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _manager.automation.IsSimul(controller) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _manager.automation.IsConnect(controller) |
| 94 | if | 조건에 따라 분기합니다: if (!_manager.automation.IsSimul(controller) && !_manager.automation.IsConnect(controller)) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"HEAD {head:00} · {axis} Automation {controller + 1} OFFLINE") |
| 95 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"HEAD {head:00} · {axis} Automation {controller + 1} OFFLINE"); |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new AuxTarget(head, new(controller, task, axis)) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(controller, task, axis) |
| 96 | return | 호출자에게 값 또는 제어를 반환합니다: return new AuxTarget(head, new(controller, task, axis)); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetMotionAuxTargets"]
 N0["L77 switch-expression"]
 M -->|포함| N0
 N1["L91 if"]
 M -->|포함| N1
 N2["L94 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshMotionAuxCommands` · L100–107

[Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:100–107](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs#L100-L107)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMenuManual.RefreshMotionAuxCommands(Drilling.UI.Menu.Menus.CMenuManual.AuxTarget[]?) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:234:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| verified | Drilling.UI.Menu.Menus.CMenuManual.AuxTarget[]? | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:156–156](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs#L156-L156) | RefreshMotionAuxCommands | False |
| [Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:171–171](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs#L171-L171) | RefreshMotionAuxCommands | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 102 | SelectHeadCommand.NotifyCanExecuteChanged | resolved | void Drilling.UI.Menu.CButtonCommand.NotifyCanExecuteChanged() · Drilling.UI/Menu/CButtonCommand.cs:24 |
| 103 | SelectManualHeadsCommand.NotifyCanExecuteChanged | resolved | void Drilling.UI.Menu.CButtonCommand.NotifyCanExecuteChanged() · Drilling.UI/Menu/CButtonCommand.cs:24 |
| 104 | SelectManualControlTabCommand.NotifyCanExecuteChanged | resolved | void Drilling.UI.Menu.CButtonCommand.NotifyCanExecuteChanged() · Drilling.UI/Menu/CButtonCommand.cs:24 |
| 105 | SelectManualWorkspaceCommand.NotifyCanExecuteChanged | resolved | void Drilling.UI.Menu.CButtonCommand.NotifyCanExecuteChanged() · Drilling.UI/Menu/CButtonCommand.cs:24 |
| 106 | RefreshMotionAux | resolved | void Drilling.UI.Menu.Menus.CMenuManual.RefreshMotionAux(Drilling.UI.Menu.Menus.CMenuManual.AuxTarget[]?) · Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:46 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectHeadCommand.NotifyCanExecuteChanged() |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectManualHeadsCommand.NotifyCanExecuteChanged() |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectManualControlTabCommand.NotifyCanExecuteChanged() |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectManualWorkspaceCommand.NotifyCanExecuteChanged() |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMotionAux(verified) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunMotionAuxZero` · L109–186

[Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:109–186](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs#L109-L186)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuManual.RunMotionAuxZero(object?) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:234:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameter | object? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:33–33](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs#L33-L33) | RunMotionAuxZero | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 114 | CanStartMotionAuxZero | resolved | bool Drilling.UI.Menu.Menus.CMenuManual.CanStartMotionAuxZero() · Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:40 |
| 114 | TryBlockManualAutomationCommand | resolved | bool Drilling.UI.Menu.Menus.CMenuManual.TryBlockManualAutomationCommand(string) · Drilling.UI/Menu/Menus/CMenuManual.cs:1298 |
| 118 | GetMotionAuxTargets | resolved | Drilling.UI.Menu.Menus.CMenuManual.AuxTarget[] Drilling.UI.Menu.Menus.CMenuManual.GetMotionAuxTargets(object?, System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>) · Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:75 |
| 119 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 119 | requested.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.CMenuManual.AuxTarget>.Select<Drilling.UI.Menu.Menus.CMenuManual.AuxTarget, string>(System.Func<Drilling.UI.Menu.Menus.CMenuManual.AuxTarget, string>) |
| 124 | CRecipeConfirmDialog.ShowConfirmation | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 131 | RefreshMotionAux | resolved | void Drilling.UI.Menu.Menus.CMenuManual.RefreshMotionAux(Drilling.UI.Menu.Menus.CMenuManual.AuxTarget[]?) · Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:46 |
| 134 | CanStartMotionAuxZero | resolved | bool Drilling.UI.Menu.Menus.CMenuManual.CanStartMotionAuxZero() · Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:40 |
| 135 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 136 | TryBlockManualAutomationCommand | resolved | bool Drilling.UI.Menu.Menus.CMenuManual.TryBlockManualAutomationCommand(string) · Drilling.UI/Menu/Menus/CMenuManual.cs:1298 |
| 139 | _manager.Setting | resolved | Drilling.Common.Managers.CSettingManager Drilling.Common.Managers.CManager.Setting() · Drilling.Common/Managers/CManager.cs:336 |
| 140 | GetMotionAuxTargets | resolved | Drilling.UI.Menu.Menus.CMenuManual.AuxTarget[] Drilling.UI.Menu.Menus.CMenuManual.GetMotionAuxTargets(object?, System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>) · Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:75 |
| 140 | settings.LoadSection | candidate | OverloadResolutionFailure |
| 141 | GetMotionAuxTargets | resolved | Drilling.UI.Menu.Menus.CMenuManual.AuxTarget[] Drilling.UI.Menu.Menus.CMenuManual.GetMotionAuxTargets(object?, System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>) · Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:75 |
| 141 | settings.ReadPersistedSection | candidate | OverloadResolutionFailure |
| 142 | requested.SequenceEqual | resolved | bool System.ReadOnlySpan<Drilling.UI.Menu.Menus.CMenuManual.AuxTarget>.SequenceEqual<Drilling.UI.Menu.Menus.CMenuManual.AuxTarget>(System.ReadOnlySpan<Drilling.UI.Menu.Menus.CMenuManual.AuxTarget>) |
| 142 | requested.SequenceEqual | resolved | bool System.ReadOnlySpan<Drilling.UI.Menu.Menus.CMenuManual.AuxTarget>.SequenceEqual<Drilling.UI.Menu.Menus.CMenuManual.AuxTarget>(System.ReadOnlySpan<Drilling.UI.Menu.Menus.CMenuManual.AuxTarget>) |
| 143 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 145 | CancellationTokenSource.CreateLinkedTokenSource | resolved | System.Threading.CancellationTokenSource System.Threading.CancellationTokenSource.CreateLinkedTokenSource(System.Threading.CancellationToken) |
| 146 | requested.DistinctBy(t => (t.Encoder.Controller, t.Encoder.Axis.ToUpperInvariant())).ToArray | resolved | Drilling.UI.Menu.Menus.CMenuManual.AuxTarget[] System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.CMenuManual.AuxTarget>.ToArray<Drilling.UI.Menu.Menus.CMenuManual.AuxTarget>() |
| 146 | requested.DistinctBy | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.CMenuManual.AuxTarget> System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.CMenuManual.AuxTarget>.DistinctBy<Drilling.UI.Menu.Menus.CMenuManual.AuxTarget, (int Controller, string)>(System.Func<Drilling.UI.Menu.Menus.CMenuManual.AuxTarget, (int Controller, string)>) |
| 146 | t.Encoder.Axis.ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 147 | new CMotionAuxZeroProgressDialog | resolved | Drilling.UI.Popup.CMotionAuxZeroProgressDialog.CMotionAuxZeroProgressDialog(string, int) · Drilling.UI/Popup/CMotionAuxZeroProgressDialog.xaml.cs:11 |
| 151 | new AuxProgress | resolved | Drilling.UI.Menu.Menus.CMenuManual.AuxProgress.AuxProgress(Drilling.UI.Popup.CMotionAuxZeroProgressDialog, Drilling.UI.Menu.Menus.CMenuManual.AuxTarget[]) · Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:17 |
| 156 | RefreshMotionAuxCommands | resolved | void Drilling.UI.Menu.Menus.CMenuManual.RefreshMotionAuxCommands(Drilling.UI.Menu.Menus.CMenuManual.AuxTarget[]?) · Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:100 |
| 157 | _setStatusMessage | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |
| 159 | dialog.Show | unresolved | None |
| 160 | Dispatcher.Yield | unresolved | None |
| 161 | _manager.automation.ZeroMofFeedbackIfNeeded | resolved | System.Threading.Tasks.Task Drilling.Common.Automation.CAutomationManager.ZeroMofFeedbackIfNeeded(System.Collections.Generic.IEnumerable<Drilling.Common.Automation.ST_MOF_ZERO_TARGET>, System.Threading.CancellationToken, System.IProgress<Drilling.Common.Automation.ST_MOF_ZERO_PROGRESS>?) · Drilling.Common/Automation/CAutomationManager.cs:1163 |
| 161 | axes.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Automation.ST_MOF_ZERO_TARGET> System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.CMenuManual.AuxTarget>.Select<Drilling.UI.Menu.Menus.CMenuManual.AuxTarget, Drilling.Common.Automation.ST_MOF_ZERO_TARGET>(System.Func<Drilling.UI.Menu.Menus.CMenuManual.AuxTarget, Drilling.Common.Automation.ST_MOF_ZERO_TARGET>) |
| 163 | Dispatcher.Yield | unresolved | None |
| 164 | run.Token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 170 | dialog.Finish | resolved | void Drilling.UI.Popup.CMotionAuxZeroProgressDialog.Finish() · Drilling.UI/Popup/CMotionAuxZeroProgressDialog.xaml.cs:35 |
| 171 | RefreshMotionAuxCommands | resolved | void Drilling.UI.Menu.Menus.CMenuManual.RefreshMotionAuxCommands(Drilling.UI.Menu.Menus.CMenuManual.AuxTarget[]?) · Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs:100 |
| 174 | _setStatusMessage | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |
| 175 | CRecipeConfirmDialog.ShowCompletion | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 179 | _setStatusMessage | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |
| 183 | _setStatusMessage | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |
| 184 | CRecipeConfirmDialog.ShowWarning | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 184 | $"{error.Message}\n\n{targets}".Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 111 | local-declaration | 지역 변수를 선언합니다: string targets = ""; |
| 111 | variable-initializer | 변수의 초기값을 지정합니다: targets = "" |
| 112 | try | 예외 처리 범위입니다: try |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CanStartMotionAuxZero() |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryBlockManualAutomationCommand("AUX_ZERO_SET") |
| 114 | if | 조건에 따라 분기합니다: if (!CanStartMotionAuxZero() &#124;&#124; TryBlockManualAutomationCommand("AUX_ZERO_SET")) |
| 115 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetMotionAuxTargets(parameter, _manualScannerOptionSettings) |
| 118 | local-declaration | 지역 변수를 선언합니다: var requested = GetMotionAuxTargets(parameter, _manualScannerOptionSettings); |
| 118 | variable-initializer | 변수의 초기값을 지정합니다: requested = GetMotionAuxTargets(parameter, _manualScannerOptionSettings) |
| 119 | assignment | 값을 대상에 대입합니다: targets = string.Join("\n", requested.Select(item => item.Label)) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("\n", requested.Select(item => item.Label)) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requested.Select(item => item.Label) |
| 120 | local-declaration | 지역 변수를 선언합니다: var generation = MotionSession.Generation; |
| 120 | variable-initializer | 변수의 초기값을 지정합니다: generation = MotionSession.Generation |
| 121 | assignment | 값을 대상에 대입합니다: IsMotionConfirmationOpen = true |
| 122 | try | 예외 처리 범위입니다: try |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowConfirmation("AUX ZERO SET", $"{targets}\n\n위 {requested.Length}개 HEAD의 AUX 피드백을 0으로 설정하시겠습니까?", "확인") |
| 124 | if | 조건에 따라 분기합니다: if (!CRecipeConfirmDialog.ShowConfirmation("AUX ZERO SET", $"{targets}\n\n위 {requested.Length}개 HEAD의 AUX 피드백을 0으로 설정하시겠습니까?", "확인")) |
| 126 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 128 | finally | 종료 정리 구간입니다: finally |
| 130 | assignment | 값을 대상에 대입합니다: IsMotionConfirmationOpen = false |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMotionAux() |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CanStartMotionAuxZero() |
| 134 | if | 조건에 따라 분기합니다: if (!CanStartMotionAuxZero() &#124;&#124; generation != MotionSession.Generation) |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("동작 상태가 변경되었습니다. 대상을 다시 확인해 주세요.") |
| 135 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("동작 상태가 변경되었습니다. 대상을 다시 확인해 주세요."); |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryBlockManualAutomationCommand("AUX_ZERO_SET") |
| 136 | if | 조건에 따라 분기합니다: if (TryBlockManualAutomationCommand("AUX_ZERO_SET")) |
| 137 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _manager.Setting() |
| 139 | local-declaration | 지역 변수를 선언합니다: var settings = _manager.Setting(); |
| 139 | variable-initializer | 변수의 초기값을 지정합니다: settings = _manager.Setting() |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetMotionAuxTargets(parameter, settings.LoadSection(EN_SETTING_TAB.Option)) |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: settings.LoadSection(EN_SETTING_TAB.Option) |
| 140 | local-declaration | 지역 변수를 선언합니다: var current = GetMotionAuxTargets(parameter, settings.LoadSection(EN_SETTING_TAB.Option)); |
| 140 | variable-initializer | 변수의 초기값을 지정합니다: current = GetMotionAuxTargets(parameter, settings.LoadSection(EN_SETTING_TAB.Option)) |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetMotionAuxTargets(parameter, settings.ReadPersistedSection(EN_SETTING_TAB.Option)) |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: settings.ReadPersistedSection(EN_SETTING_TAB.Option) |
| 141 | local-declaration | 지역 변수를 선언합니다: var saved = GetMotionAuxTargets(parameter, settings.ReadPersistedSection(EN_SETTING_TAB.Option)); |
| 141 | variable-initializer | 변수의 초기값을 지정합니다: saved = GetMotionAuxTargets(parameter, settings.ReadPersistedSection(EN_SETTING_TAB.Option)) |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requested.SequenceEqual(current) |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requested.SequenceEqual(saved) |
| 142 | if | 조건에 따라 분기합니다: if (!requested.SequenceEqual(current) &#124;&#124; !requested.SequenceEqual(saved)) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("확인한 HEAD 또는 축 설정이 변경되었습니다. 화면을 다시 확인해 주세요.") |
| 143 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("확인한 HEAD 또는 축 설정이 변경되었습니다. 화면을 다시 확인해 주세요."); |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancellationTokenSource.CreateLinkedTokenSource(_menuLifetimeCancellation.Token) |
| 145 | using-declaration | 정리할 자원을 선언합니다: using var run = CancellationTokenSource.CreateLinkedTokenSource(_menuLifetimeCancellation.Token); |
| 145 | variable-initializer | 변수의 초기값을 지정합니다: run = CancellationTokenSource.CreateLinkedTokenSource(_menuLifetimeCancellation.Token) |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requested.DistinctBy(t => (t.Encoder.Controller, t.Encoder.Axis.ToUpperInvariant())).ToArray() |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requested.DistinctBy(t => (t.Encoder.Controller, t.Encoder.Axis.ToUpperInvariant())) |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: t.Encoder.Axis.ToUpperInvariant() |
| 146 | local-declaration | 지역 변수를 선언합니다: var axes = requested.DistinctBy(t => (t.Encoder.Controller, t.Encoder.Axis.ToUpperInvariant())).ToArray(); |
| 146 | variable-initializer | 변수의 초기값을 지정합니다: axes = requested.DistinctBy(t => (t.Encoder.Controller, t.Encoder.Axis.ToUpperInvariant())).ToArray() |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CMotionAuxZeroProgressDialog(axes[0].Label, axes.Length) { Owner = System.Windows.Application.Current.MainWindow } |
| 147 | local-declaration | 지역 변수를 선언합니다: var dialog = new CMotionAuxZeroProgressDialog(axes[0].Label, axes.Length) { Owner = System.Windows.Application.Current.MainWindow }; |
| 147 | variable-initializer | 변수의 초기값을 지정합니다: dialog = new CMotionAuxZeroProgressDialog(axes[0].Label, axes.Length) { Owner = System.Windows.Application.Current.MainWindow } |
| 149 | assignment | 값을 대상에 대입합니다: Owner = System.Windows.Application.Current.MainWindow |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new AuxProgress(dialog, axes) |
| 151 | local-declaration | 지역 변수를 선언합니다: var progress = new AuxProgress(dialog, axes); |
| 151 | variable-initializer | 변수의 초기값을 지정합니다: progress = new AuxProgress(dialog, axes) |
| 152 | local-declaration | 지역 변수를 선언합니다: AuxTarget[]? verified = null; |
| 152 | variable-initializer | 변수의 초기값을 지정합니다: verified = null |
| 153 | assignment | 값을 대상에 대입합니다: _motionAuxZeroRun = run |
| 154 | try | 예외 처리 범위입니다: try |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMotionAuxCommands() |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _setStatusMessage($"AUX ZERO SET 진행 중 · {requested.Length} HEAD") |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dialog.Show() |
| 160 | await | 비동기 완료를 기다립니다: await Dispatcher.Yield(DispatcherPriority.Loaded) |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatcher.Yield(DispatcherPriority.Loaded) |
| 161 | await | 비동기 완료를 기다립니다: await _manager.automation.ZeroMofFeedbackIfNeeded(axes.Select(item => item.Encoder), run.Token, progress) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _manager.automation.ZeroMofFeedbackIfNeeded(axes.Select(item => item.Encoder), run.Token, progress) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: axes.Select(item => item.Encoder) |
| 163 | await | 비동기 완료를 기다립니다: await Dispatcher.Yield(DispatcherPriority.Background) |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatcher.Yield(DispatcherPriority.Background) |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: run.Token.ThrowIfCancellationRequested() |
| 165 | assignment | 값을 대상에 대입합니다: verified = requested |
| 167 | finally | 종료 정리 구간입니다: finally |
| 169 | assignment | 값을 대상에 대입합니다: _motionAuxZeroRun = null |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dialog.Finish() |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshMotionAuxCommands(verified) |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _setStatusMessage($"AUX ZERO SET 완료 · {requested.Length} HEAD") |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowCompletion("AUX ZERO SET 완료", $"{targets}\n\nAUX 피드백이 0임을 확인했습니다.") |
| 177 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _setStatusMessage("AUX ZERO SET이 중지되었습니다. 각 HEAD의 AUX 값을 확인해 주세요.") |
| 181 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _setStatusMessage($"AUX ZERO SET 실패 · {error.Message}") |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowWarning("AUX ZERO SET 실패", $"{error.Message}\n\n{targets}".Trim()) |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: $"{error.Message}\n\n{targets}".Trim() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunMotionAuxZero"]
 N0["L112 try"]
 M -->|포함| N0
 N1["L114 if"]
 N0 -->|포함| N1
 N2["L122 try"]
 N0 -->|포함| N2
 N3["L124 if"]
 N2 -->|포함| N3
 N4["L128 finally"]
 N2 -->|포함| N4
 N5["L134 if"]
 N0 -->|포함| N5
 N6["L136 if"]
 N0 -->|포함| N6
 N7["L142 if"]
 N0 -->|포함| N7
 N8["L154 try"]
 N0 -->|포함| N8
 N9["L167 finally"]
 N8 -->|포함| N9
 N10["L177 catch"]
 N0 -->|포함| N10
 N11["L181 catch"]
 N0 -->|포함| N11
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/Drilling.UI/Menu/Menus/CMenuManual.AuxZero.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
