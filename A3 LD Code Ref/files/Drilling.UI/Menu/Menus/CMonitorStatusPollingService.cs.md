# Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | f5126ea4caf51660a4c20e40aceaacddb32e705d |
| 원본 SHA256 | 5fa0692fb51059ebacf3e6e3de987ad3e33232dc2fc96e81a269ba0bd2e3e77a |
| 파일 분류 | code |
| 원본 크기/행 | 18,931 bytes / 491 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../../diagrams/files/5d56a3eab67f2b82eab4.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CMonitorStatusPollingService | ClassDeclaration | 9–460 | CMonitorStatusPollingService: CtrlThread |
| ST_MONITOR_POLLING_CONTEXT | RecordDeclaration | 462–465 | ST_MONITOR_POLLING_CONTEXT |
| ST_MONITOR_STATUS_SNAPSHOT | RecordDeclaration | 467–489 | ST_MONITOR_STATUS_SNAPSHOT |
| ST_MONITOR_MELSEC_VALUE | RecordDeclaration | 491–491 | ST_MONITOR_MELSEC_VALUE |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| HeadCount | FieldDeclaration | L11–11 | int Drilling.UI.Menu.Menus.CMonitorStatusPollingService.HeadCount |
| LoopInterval | FieldDeclaration | L12–12 | System.TimeSpan Drilling.UI.Menu.Menus.CMonitorStatusPollingService.LoopInterval |
| ActiveInterval | FieldDeclaration | L13–13 | System.TimeSpan Drilling.UI.Menu.Menus.CMonitorStatusPollingService.ActiveInterval |
| ActivePowerMeterMeasureInterval | FieldDeclaration | L14–14 | System.TimeSpan Drilling.UI.Menu.Menus.CMonitorStatusPollingService.ActivePowerMeterMeasureInterval |
| SlowSafetyInterval | FieldDeclaration | L15–15 | System.TimeSpan Drilling.UI.Menu.Menus.CMonitorStatusPollingService.SlowSafetyInterval |
| CommunicationInterval | FieldDeclaration | L16–16 | System.TimeSpan Drilling.UI.Menu.Menus.CMonitorStatusPollingService.CommunicationInterval |
| _contextLock | FieldDeclaration | L17–17 | object Drilling.UI.Menu.Menus.CMonitorStatusPollingService._contextLock |
| _snapshotLock | FieldDeclaration | L18–18 | object Drilling.UI.Menu.Menus.CMonitorStatusPollingService._snapshotLock |
| _melsecSnapshotLock | FieldDeclaration | L19–19 | object Drilling.UI.Menu.Menus.CMonitorStatusPollingService._melsecSnapshotLock |
| _isActive | FieldDeclaration | L20–20 | bool Drilling.UI.Menu.Menus.CMonitorStatusPollingService._isActive |
| _motorPollLock | FieldDeclaration | L21–21 | System.Threading.SemaphoreSlim Drilling.UI.Menu.Menus.CMonitorStatusPollingService._motorPollLock |
| _context | FieldDeclaration | L22–22 | Drilling.UI.Menu.Menus.ST_MONITOR_POLLING_CONTEXT Drilling.UI.Menu.Menus.CMonitorStatusPollingService._context |
| _snapshot | FieldDeclaration | L23–23 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT Drilling.UI.Menu.Menus.CMonitorStatusPollingService._snapshot |
| _lastCommunicationPoll | FieldDeclaration | L24–24 | System.DateTimeOffset Drilling.UI.Menu.Menus.CMonitorStatusPollingService._lastCommunicationPoll |
| _lastSuccessfulMotorPollTimestamp | FieldDeclaration | L25–25 | long? Drilling.UI.Menu.Menus.CMonitorStatusPollingService._lastSuccessfulMotorPollTimestamp |
| _lastAttenuatorPoll | FieldDeclaration | L26–26 | System.DateTimeOffset Drilling.UI.Menu.Menus.CMonitorStatusPollingService._lastAttenuatorPoll |
| _lastBetPoll | FieldDeclaration | L27–27 | System.DateTimeOffset Drilling.UI.Menu.Menus.CMonitorStatusPollingService._lastBetPoll |
| _lastPowerMeterPoll | FieldDeclaration | L28–28 | System.DateTimeOffset Drilling.UI.Menu.Menus.CMonitorStatusPollingService._lastPowerMeterPoll |
| _lastPicoMotorPoll | FieldDeclaration | L29–29 | System.DateTimeOffset Drilling.UI.Menu.Menus.CMonitorStatusPollingService._lastPicoMotorPoll |
| _communicationPollRunning | FieldDeclaration | L30–30 | int Drilling.UI.Menu.Menus.CMonitorStatusPollingService._communicationPollRunning |
| _activeDevicePollRunning | FieldDeclaration | L31–31 | int Drilling.UI.Menu.Menus.CMonitorStatusPollingService._activeDevicePollRunning |
| Start | MethodDeclaration | L32–35 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.Start() |
| UpdateContext | MethodDeclaration | L37–44 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.UpdateContext(string, int, int, int, string) |
| SetActive | MethodDeclaration | L46–52 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.SetActive(bool) |
| GetSnapshot | MethodDeclaration | L54–89 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT Drilling.UI.Menu.Menus.CMonitorStatusPollingService.GetSnapshot() |
| RefreshMelsecNow | MethodDeclaration | L91–91 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.RefreshMelsecNow() |
| RefreshMotorNowAsync | MethodDeclaration | L93–94 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMonitorStatusPollingService.RefreshMotorNowAsync(System.Threading.CancellationToken) |
| Run | MethodDeclaration | L96–99 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.Run() |
| PollDue | MethodDeclaration | L101–152 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollDue(System.Threading.CancellationToken) |
| PollAttenuatorCallback | LocalFunctionStatement | L110–113 | void PollAttenuatorCallback(System.Threading.CancellationToken) |
| PollBetCallback | LocalFunctionStatement | L115–118 | void PollBetCallback(System.Threading.CancellationToken) |
| TryPoll | MethodDeclaration | L154–163 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.TryPoll(System.Action<System.Threading.CancellationToken>, System.Threading.CancellationToken) |
| PollCommunication | MethodDeclaration | L165–177 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollCommunication(System.Threading.CancellationToken) |
| SelectValue | LocalFunctionStatement | L168–174 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT SelectValue(Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT) |
| PollMotorWhenDue | MethodDeclaration | L179–182 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollMotorWhenDue(System.Threading.CancellationToken) |
| PollMotorSerialized | MethodDeclaration | L184–201 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollMotorSerialized(bool, System.Threading.CancellationToken) |
| PollMotorCore | MethodDeclaration | L203–218 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollMotorCore(System.Threading.CancellationToken) |
| SelectValue | LocalFunctionStatement | L206–215 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT SelectValue(Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT) |
| PollAttenuator | MethodDeclaration | L220–235 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollAttenuator(int, System.Threading.CancellationToken) |
| SelectValue | LocalFunctionStatement | L223–232 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT SelectValue(Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT) |
| PollBet | MethodDeclaration | L237–254 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollBet(int, System.Threading.CancellationToken) |
| SelectValue | LocalFunctionStatement | L242–251 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT SelectValue(Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT) |
| PollPowerMeter | MethodDeclaration | L256–271 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollPowerMeter(System.Threading.CancellationToken) |
| SelectValue | LocalFunctionStatement | L259–268 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT SelectValue(Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT) |
| PollPicoMotor | MethodDeclaration | L273–285 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollPicoMotor(System.Threading.CancellationToken) |
| SelectValue | LocalFunctionStatement | L276–282 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT SelectValue(Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT) |
| PollMelsec | MethodDeclaration | L287–292 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollMelsec(System.Threading.CancellationToken) |
| PublishMelsecSnapshot | MethodDeclaration | L294–326 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PublishMelsecSnapshot(string, System.Threading.CancellationToken) |
| CreateMelsecPollingRows | MethodDeclaration | L328–351 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_MELSEC_MAP_DATA> Drilling.UI.Menu.Menus.CMonitorStatusPollingService.CreateMelsecPollingRows(System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_MELSEC_MAP_DATA>, string) |
| FormatMelsecValue | MethodDeclaration | L353–364 | string Drilling.UI.Menu.Menus.CMonitorStatusPollingService.FormatMelsecValue(Drilling.Common.Interface.ST_MELSEC_MAP_DATA, object?) |
| GetContext | MethodDeclaration | L366–372 | Drilling.UI.Menu.Menus.ST_MONITOR_POLLING_CONTEXT Drilling.UI.Menu.Menus.CMonitorStatusPollingService.GetContext() |
| SchedulePoll | MethodDeclaration | L374–401 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.SchedulePoll(System.Action<System.Threading.CancellationToken>, bool) |
| IsActive | MethodDeclaration | L403–409 | bool Drilling.UI.Menu.Menus.CMonitorStatusPollingService.IsActive() |
| GetMotorInterval | MethodDeclaration | L411–414 | System.TimeSpan Drilling.UI.Menu.Menus.CMonitorStatusPollingService.GetMotorInterval() |
| GetPowerMeterInterval | MethodDeclaration | L416–420 | System.TimeSpan Drilling.UI.Menu.Menus.CMonitorStatusPollingService.GetPowerMeterInterval() |
| UpdateSnapshot | MethodDeclaration | L422–428 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.UpdateSnapshot(System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT, Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT>) |
| IsDue | MethodDeclaration | L430–439 | bool Drilling.UI.Menu.Menus.CMonitorStatusPollingService.IsDue(ref System.DateTimeOffset, System.DateTimeOffset, System.TimeSpan) |
| NormalizeTab | MethodDeclaration | L441–454 | string Drilling.UI.Menu.Menus.CMonitorStatusPollingService.NormalizeTab(string) |
| NormalizeMelsecGroup | MethodDeclaration | L456–459 | string Drilling.UI.Menu.Menus.CMonitorStatusPollingService.NormalizeMelsecGroup(string) |
| Default | PropertyDeclaration | L464–464 | Drilling.UI.Menu.Menus.ST_MONITOR_POLLING_CONTEXT Drilling.UI.Menu.Menus.ST_MONITOR_POLLING_CONTEXT.Default |
| get_Default | GetAccessorDeclaration | L464–464 | Drilling.UI.Menu.Menus.ST_MONITOR_POLLING_CONTEXT Drilling.UI.Menu.Menus.ST_MONITOR_POLLING_CONTEXT.Default.get |
| Empty | PropertyDeclaration | L475–488 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT.Empty |
| get_Empty | GetAccessorDeclaration | L475–475 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT.Empty.get |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `HeadCount` · L11–11

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:11–11](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L11-L11)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Menu.Menus.CMonitorStatusPollingService.HeadCount |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 11 | variable-initializer | 변수의 초기값을 지정합니다: HeadCount = 8 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `LoopInterval` · L12–12

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:12–12](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L12-L12)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.TimeSpan Drilling.UI.Menu.Menus.CMonitorStatusPollingService.LoopInterval |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | System.TimeSpan |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 12 | TimeSpan.FromMilliseconds | resolved | System.TimeSpan System.TimeSpan.FromMilliseconds(long) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromMilliseconds(250) |
| 12 | variable-initializer | 변수의 초기값을 지정합니다: LoopInterval = TimeSpan.FromMilliseconds(250) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `ActiveInterval` · L13–13

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L13-L13)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.TimeSpan Drilling.UI.Menu.Menus.CMonitorStatusPollingService.ActiveInterval |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | System.TimeSpan |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 13 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(0.5) |
| 13 | variable-initializer | 변수의 초기값을 지정합니다: ActiveInterval = TimeSpan.FromSeconds(0.5) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `ActivePowerMeterMeasureInterval` · L14–14

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L14-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.TimeSpan Drilling.UI.Menu.Menus.CMonitorStatusPollingService.ActivePowerMeterMeasureInterval |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | System.TimeSpan |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 14 | TimeSpan.FromMilliseconds | resolved | System.TimeSpan System.TimeSpan.FromMilliseconds(long) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromMilliseconds(500) |
| 14 | variable-initializer | 변수의 초기값을 지정합니다: ActivePowerMeterMeasureInterval = TimeSpan.FromMilliseconds(500) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `SlowSafetyInterval` · L15–15

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.TimeSpan Drilling.UI.Menu.Menus.CMonitorStatusPollingService.SlowSafetyInterval |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | System.TimeSpan |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 15 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(5) |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: SlowSafetyInterval = TimeSpan.FromSeconds(5) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `CommunicationInterval` · L16–16

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.TimeSpan Drilling.UI.Menu.Menus.CMonitorStatusPollingService.CommunicationInterval |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | System.TimeSpan |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 16 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(1) |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: CommunicationInterval = TimeSpan.FromSeconds(1) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_contextLock` · L17–17

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | object Drilling.UI.Menu.Menus.CMonitorStatusPollingService._contextLock |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | object |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 17 | new | resolved | object.Object() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 17 | variable-initializer | 변수의 초기값을 지정합니다: _contextLock = new() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_snapshotLock` · L18–18

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L18-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | object Drilling.UI.Menu.Menus.CMonitorStatusPollingService._snapshotLock |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | object |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 18 | new | resolved | object.Object() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 18 | variable-initializer | 변수의 초기값을 지정합니다: _snapshotLock = new() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_melsecSnapshotLock` · L19–19

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | object Drilling.UI.Menu.Menus.CMonitorStatusPollingService._melsecSnapshotLock |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | object |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 19 | new | resolved | object.Object() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 19 | variable-initializer | 변수의 초기값을 지정합니다: _melsecSnapshotLock = new() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_isActive` · L20–20

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L20-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CMonitorStatusPollingService._isActive |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_motorPollLock` · L21–21

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L21-L21)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.SemaphoreSlim Drilling.UI.Menu.Menus.CMonitorStatusPollingService._motorPollLock |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Threading.SemaphoreSlim |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 21 | new | resolved | System.Threading.SemaphoreSlim.SemaphoreSlim(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1, 1) |
| 21 | variable-initializer | 변수의 초기값을 지정합니다: _motorPollLock = new(1, 1) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_context` · L22–22

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:22–22](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L22-L22)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.ST_MONITOR_POLLING_CONTEXT Drilling.UI.Menu.Menus.CMonitorStatusPollingService._context |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Menu.Menus.ST_MONITOR_POLLING_CONTEXT |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 22 | variable-initializer | 변수의 초기값을 지정합니다: _context = ST_MONITOR_POLLING_CONTEXT.Default |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_snapshot` · L23–23

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L23-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT Drilling.UI.Menu.Menus.CMonitorStatusPollingService._snapshot |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 23 | variable-initializer | 변수의 초기값을 지정합니다: _snapshot = ST_MONITOR_STATUS_SNAPSHOT.Empty |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lastCommunicationPoll` · L24–24

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L24-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.DateTimeOffset Drilling.UI.Menu.Menus.CMonitorStatusPollingService._lastCommunicationPoll |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.DateTimeOffset |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 24 | variable-initializer | 변수의 초기값을 지정합니다: _lastCommunicationPoll = DateTimeOffset.MinValue |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lastSuccessfulMotorPollTimestamp` · L25–25

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L25-L25)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long? Drilling.UI.Menu.Menus.CMonitorStatusPollingService._lastSuccessfulMotorPollTimestamp |
| 접근/수식자 | Private / private |
| 반환/값 타입 | long? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lastAttenuatorPoll` · L26–26

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L26-L26)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.DateTimeOffset Drilling.UI.Menu.Menus.CMonitorStatusPollingService._lastAttenuatorPoll |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.DateTimeOffset |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 26 | variable-initializer | 변수의 초기값을 지정합니다: _lastAttenuatorPoll = DateTimeOffset.MinValue |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lastBetPoll` · L27–27

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:27–27](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L27-L27)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.DateTimeOffset Drilling.UI.Menu.Menus.CMonitorStatusPollingService._lastBetPoll |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.DateTimeOffset |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 27 | variable-initializer | 변수의 초기값을 지정합니다: _lastBetPoll = DateTimeOffset.MinValue |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lastPowerMeterPoll` · L28–28

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:28–28](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L28-L28)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.DateTimeOffset Drilling.UI.Menu.Menus.CMonitorStatusPollingService._lastPowerMeterPoll |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.DateTimeOffset |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 28 | variable-initializer | 변수의 초기값을 지정합니다: _lastPowerMeterPoll = DateTimeOffset.MinValue |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lastPicoMotorPoll` · L29–29

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:29–29](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L29-L29)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.DateTimeOffset Drilling.UI.Menu.Menus.CMonitorStatusPollingService._lastPicoMotorPoll |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.DateTimeOffset |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 29 | variable-initializer | 변수의 초기값을 지정합니다: _lastPicoMotorPoll = DateTimeOffset.MinValue |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_communicationPollRunning` · L30–30

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L30-L30)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Menu.Menus.CMonitorStatusPollingService._communicationPollRunning |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_activeDevicePollRunning` · L31–31

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L31-L31)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Menu.Menus.CMonitorStatusPollingService._activeDevicePollRunning |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Start` · L32–35

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:32–35](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L32-L35)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.Start() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:817–817](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L817-L817) | _statusPollingService.Start | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:991–991](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L991-L991) | _statusPollingService.Start | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 34 | base.Start | resolved | void Drilling.Common.Threading.CtrlThread.Start(int, string) · Drilling.Common/Threading/CtrlThread.cs:60 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.Start((int)LoopInterval.TotalMilliseconds, "MonitorStatusPolling") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateContext` · L37–44

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:37–44](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L37-L44)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.UpdateContext(string, int, int, int, string) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| selectedTab | string | None | False /  |
| laserNumber | int | None | False /  |
| attenuatorNumber | int | None | False /  |
| betNumber | int | None | False /  |
| melsecGroup | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:1258–1258](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L1258-L1258) | _statusPollingService.UpdateContext | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 39 | new ST_MONITOR_POLLING_CONTEXT | resolved | Drilling.UI.Menu.Menus.ST_MONITOR_POLLING_CONTEXT.ST_MONITOR_POLLING_CONTEXT(string, int, int, int, string) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:462 |
| 39 | NormalizeTab | resolved | string Drilling.UI.Menu.Menus.CMonitorStatusPollingService.NormalizeTab(string) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:441 |
| 39 | Math.Clamp | resolved | int System.Math.Clamp(int, int, int) |
| 39 | Math.Clamp | resolved | int System.Math.Clamp(int, int, int) |
| 39 | Math.Clamp | resolved | int System.Math.Clamp(int, int, int) |
| 39 | NormalizeMelsecGroup | resolved | string Drilling.UI.Menu.Menus.CMonitorStatusPollingService.NormalizeMelsecGroup(string) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:456 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MONITOR_POLLING_CONTEXT(NormalizeTab(selectedTab), Math.Clamp(laserNumber, 0, HeadCount - 1), Math.Clamp(attenuatorNumber, 0, HeadCount - 1), Math.Clamp(betNumber, 0, HeadCount - 1), NormalizeMelsecGroup(melsecGro… |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeTab(selectedTab) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(laserNumber, 0, HeadCount - 1) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(attenuatorNumber, 0, HeadCount - 1) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(betNumber, 0, HeadCount - 1) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeMelsecGroup(melsecGroup) |
| 39 | local-declaration | 지역 변수를 선언합니다: var nextContext = new ST_MONITOR_POLLING_CONTEXT(NormalizeTab(selectedTab), Math.Clamp(laserNumber, 0, HeadCount - 1), Math.Clamp(attenuatorNumber, 0, HeadCount - 1), Math.Clamp(betNumber, 0, HeadCount - 1), NormalizeMelsecGroup(m |
| 39 | variable-initializer | 변수의 초기값을 지정합니다: nextContext = new ST_MONITOR_POLLING_CONTEXT(NormalizeTab(selectedTab), Math.Clamp(laserNumber, 0, HeadCount - 1), Math.Clamp(attenuatorNumber, 0, HeadCount - 1), Math.Clamp(betNumber, 0, HeadCount - 1), NormalizeMelsecGroup(melse |
| 40 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_contextLock) |
| 42 | assignment | 값을 대상에 대입합니다: _context = nextContext |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateContext"]
 N0["L40 lock"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetActive` · L46–52

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:46–52](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L46-L52)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.SetActive(bool) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| active | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:781–781](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L781-L781) | _statusPollingService.SetActive | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:796–796](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L796-L796) | _statusPollingService.SetActive | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 48 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_contextLock) |
| 50 | assignment | 값을 대상에 대입합니다: _isActive = active |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetActive"]
 N0["L48 lock"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetSnapshot` · L54–89

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:54–89](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L54-L89)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT Drilling.UI.Menu.Menus.CMonitorStatusPollingService.GetSnapshot() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:818–818](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L818-L818) | _statusPollingService.GetSnapshot | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:992–992](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L992-L992) | _statusPollingService.GetSnapshot | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:3394–3394](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L3394-L3394) | _statusPollingService.GetSnapshot | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:6284–6284](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L6284-L6284) | _statusPollingService.GetSnapshot | False |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:418–418](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L418-L418) | GetSnapshot | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 60 | GetContext | resolved | Drilling.UI.Menu.Menus.ST_MONITOR_POLLING_CONTEXT Drilling.UI.Menu.Menus.CMonitorStatusPollingService.GetContext() · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:366 |
| 67 | interfaceManager.IsSimul | resolved | bool Drilling.Common.Interface.CInterfaceManager.IsSimul(Drilling.Common.Interface.EN_EQP_MODULE, int) · Drilling.Common/Interface/CInterfaceManager.cs:397 |
| 68 | interfaceManager.GetCachedTalonStatus | resolved | Drilling.Common.Interface.ST_TALON_STATUS Drilling.Common.Interface.CInterfaceManager.GetCachedTalonStatus(int) · Drilling.Common/Interface/CInterfaceManager.cs:2159 |
| 71 | interfaceManager.OpticSnapshots.GetLaser | resolved | Drilling.Common.Interface.ST_SHARED_DEVICE_SNAPSHOT<Drilling.Common.Interface.ST_LASER_STATUS> Drilling.Common.Interface.COpticStatusSnapshotService.GetLaser(int) · Drilling.Common/Interface/CInterfaceManager.cs:3517 |
| 86 | new | resolved | Drilling.Common.Interface.ST_LASER_STATUS.ST_LASER_STATUS(bool, bool, bool, double) · Drilling.Common/Interface/Serial/CTalonLaser.cs:402 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 56 | local-declaration | 지역 변수를 선언합니다: ST_MONITOR_STATUS_SNAPSHOT snapshot; |
| 57 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_snapshotLock) |
| 58 | assignment | 값을 대상에 대입합니다: snapshot = _snapshot |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetContext() |
| 60 | local-declaration | 지역 변수를 선언합니다: var context = GetContext(); |
| 60 | variable-initializer | 변수의 초기값을 지정합니다: context = GetContext() |
| 61 | if | 조건에 따라 분기합니다: if (context.SelectedTab != "LASER") |
| 62 | return | 호출자에게 값 또는 제어를 반환합니다: return snapshot; |
| 65 | local-declaration | 지역 변수를 선언합니다: var number = context.LaserNumber; |
| 65 | variable-initializer | 변수의 초기값을 지정합니다: number = context.LaserNumber |
| 66 | local-declaration | 지역 변수를 선언합니다: ST_TALON_STATUS talon; |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: interfaceManager.IsSimul(EN_EQP_MODULE.TalonLaser, number) |
| 67 | if | 조건에 따라 분기합니다: if (interfaceManager.IsSimul(EN_EQP_MODULE.TalonLaser, number)) |
| 68 | assignment | 값을 대상에 대입합니다: talon = interfaceManager.GetCachedTalonStatus(number) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: interfaceManager.GetCachedTalonStatus(number) |
| 69 | else | 앞 조건이 거짓인 경로입니다: else |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: interfaceManager.OpticSnapshots.GetLaser(number) |
| 71 | local-declaration | 지역 변수를 선언합니다: var shared = interfaceManager.OpticSnapshots.GetLaser(number); |
| 71 | variable-initializer | 변수의 초기값을 지정합니다: shared = interfaceManager.OpticSnapshots.GetLaser(number) |
| 72 | assignment | 값을 대상에 대입합니다: talon = shared.State == "OK" && shared.Value?.Talon is { } measured ? measured : ST_TALON_STATUS.Empty with { LastError = EN_TALON_ERROR.Error, StatusMessage = shared.State == "LOADING" ? "조회 대기" : $"{shared.State} · {shared.Detai |
| 72 | conditional-expression | 조건에 따라 결과식을 선택합니다: shared.State == "OK" && shared.Value?.Talon is { } measured ? measured : ST_TALON_STATUS.Empty with { LastError = EN_TALON_ERROR.Error, StatusMessage = shared.State == "LOADING" ? "조회 대기" : $"{shared.State} · {shared.Detail}" } |
| 76 | assignment | 값을 대상에 대입합니다: LastError = EN_TALON_ERROR.Error |
| 77 | assignment | 값을 대상에 대입합니다: StatusMessage = shared.State == "LOADING" ? "조회 대기" : $"{shared.State} · {shared.Detail}" |
| 77 | conditional-expression | 조건에 따라 결과식을 선택합니다: shared.State == "LOADING" ? "조회 대기" : $"{shared.State} · {shared.Detail}" |
| 81 | return | 호출자에게 값 또는 제어를 반환합니다: return snapshot with { TalonStatus = talon, DeviceStatus = snapshot.DeviceStatus with { Laser = new(talon.LaserOn, talon.ShutterOpen, talon.GateOpen, talon.OutputPower) { Talon = talon } } }; |
| 83 | assignment | 값을 대상에 대입합니다: TalonStatus = talon |
| 84 | assignment | 값을 대상에 대입합니다: DeviceStatus = snapshot.DeviceStatus with { Laser = new(talon.LaserOn, talon.ShutterOpen, talon.GateOpen, talon.OutputPower) { Talon = talon } } |
| 86 | assignment | 값을 대상에 대입합니다: Laser = new(talon.LaserOn, talon.ShutterOpen, talon.GateOpen, talon.OutputPower) { Talon = talon } |
| 86 | assignment | 값을 대상에 대입합니다: Talon = talon |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(talon.LaserOn, talon.ShutterOpen, talon.GateOpen, talon.OutputPower) { Talon = talon } |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetSnapshot"]
 N0["L57 lock"]
 M -->|포함| N0
 N1["L61 if"]
 M -->|포함| N1
 N2["L67 if"]
 M -->|포함| N2
 N3["L69 else"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshMelsecNow` · L91–91

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L91-L91)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.RefreshMelsecNow() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:3183–3183](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L3183-L3183) | _statusPollingService.RefreshMelsecNow | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:3393–3393](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L3393-L3393) | _statusPollingService.RefreshMelsecNow | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 91 | PollMelsec | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollMelsec(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:287 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PollMelsec(CancellationToken.None) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshMotorNowAsync` · L93–94

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:93–94](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L93-L94)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMonitorStatusPollingService.RefreshMotorNowAsync(System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:1500–1500](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L1500-L1500) | _statusPollingService.RefreshMotorNowAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 94 | Task.Run | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Run(System.Action, System.Threading.CancellationToken) |
| 94 | PollMotorSerialized | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollMotorSerialized(bool, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:184 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => PollMotorSerialized(true, cancellationToken), cancellationToken) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PollMotorSerialized(true, cancellationToken) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Run` · L96–99

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:96–99](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L96-L99)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.Run() |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 98 | PollDue | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollDue(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:101 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PollDue(CancellationToken.None) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PollDue` · L101–152

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:101–152](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L101-L152)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollDue(System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:98–98](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L98-L98) | PollDue | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 103 | IsActive | resolved | bool Drilling.UI.Menu.Menus.CMonitorStatusPollingService.IsActive() · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:403 |
| 108 | GetContext | resolved | Drilling.UI.Menu.Menus.ST_MONITOR_POLLING_CONTEXT Drilling.UI.Menu.Menus.CMonitorStatusPollingService.GetContext() · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:366 |
| 121 | IsDue | resolved | bool Drilling.UI.Menu.Menus.CMonitorStatusPollingService.IsDue(ref System.DateTimeOffset, System.DateTimeOffset, System.TimeSpan) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:430 |
| 123 | SchedulePoll | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.SchedulePoll(System.Action<System.Threading.CancellationToken>, bool) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:374 |
| 129 | SchedulePoll | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.SchedulePoll(System.Action<System.Threading.CancellationToken>, bool) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:374 |
| 131 | IsDue | resolved | bool Drilling.UI.Menu.Menus.CMonitorStatusPollingService.IsDue(ref System.DateTimeOffset, System.DateTimeOffset, System.TimeSpan) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:430 |
| 132 | SchedulePoll | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.SchedulePoll(System.Action<System.Threading.CancellationToken>, bool) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:374 |
| 134 | IsDue | resolved | bool Drilling.UI.Menu.Menus.CMonitorStatusPollingService.IsDue(ref System.DateTimeOffset, System.DateTimeOffset, System.TimeSpan) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:430 |
| 135 | SchedulePoll | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.SchedulePoll(System.Action<System.Threading.CancellationToken>, bool) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:374 |
| 137 | IsDue | resolved | bool Drilling.UI.Menu.Menus.CMonitorStatusPollingService.IsDue(ref System.DateTimeOffset, System.DateTimeOffset, System.TimeSpan) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:430 |
| 137 | GetPowerMeterInterval | resolved | System.TimeSpan Drilling.UI.Menu.Menus.CMonitorStatusPollingService.GetPowerMeterInterval() · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:416 |
| 140 | IsDue | resolved | bool Drilling.UI.Menu.Menus.CMonitorStatusPollingService.IsDue(ref System.DateTimeOffset, System.DateTimeOffset, System.TimeSpan) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:430 |
| 141 | SchedulePoll | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.SchedulePoll(System.Action<System.Threading.CancellationToken>, bool) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:374 |
| 144 | SchedulePoll | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.SchedulePoll(System.Action<System.Threading.CancellationToken>, bool) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:374 |
| 148 | IsDue | resolved | bool Drilling.UI.Menu.Menus.CMonitorStatusPollingService.IsDue(ref System.DateTimeOffset, System.DateTimeOffset, System.TimeSpan) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:430 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsActive() |
| 103 | if | 조건에 따라 분기합니다: if (!IsActive()) |
| 105 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetContext() |
| 108 | local-declaration | 지역 변수를 선언합니다: var context = GetContext(); |
| 108 | variable-initializer | 변수의 초기값을 지정합니다: context = GetContext() |
| 109 | local-declaration | 지역 변수를 선언합니다: var now = DateTimeOffset.Now; |
| 109 | variable-initializer | 변수의 초기값을 지정합니다: now = DateTimeOffset.Now |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsDue(ref _lastCommunicationPoll, now, CommunicationInterval) |
| 121 | if | 조건에 따라 분기합니다: if (IsDue(ref _lastCommunicationPoll, now, CommunicationInterval)) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SchedulePoll(PollCommunication, communicationPoll: true) |
| 126 | switch | 값에 따라 분기합니다: switch (context.SelectedTab) |
| 128 | case | 분기값/패턴의 구간입니다: case "XPS": |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SchedulePoll(PollMotorWhenDue, communicationPoll: false) |
| 130 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsDue(ref _lastAttenuatorPoll, now, ActiveInterval) |
| 131 | case | 분기값/패턴의 구간입니다: case "ATTENUATOR" when IsDue(ref _lastAttenuatorPoll, now, ActiveInterval): |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SchedulePoll(PollAttenuatorCallback, communicationPoll: false) |
| 133 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsDue(ref _lastBetPoll, now, ActiveInterval) |
| 134 | case | 분기값/패턴의 구간입니다: case "BET" when IsDue(ref _lastBetPoll, now, ActiveInterval): |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SchedulePoll(PollBetCallback, communicationPoll: false) |
| 136 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsDue(ref _lastPowerMeterPoll, now, GetPowerMeterInterval()) |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetPowerMeterInterval() |
| 137 | case | 분기값/패턴의 구간입니다: case "POWER METER" when IsDue(ref _lastPowerMeterPoll, now, GetPowerMeterInterval()): |
| 139 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsDue(ref _lastPicoMotorPoll, now, ActiveInterval) |
| 140 | case | 분기값/패턴의 구간입니다: case "PICO MOTOR" when IsDue(ref _lastPicoMotorPoll, now, ActiveInterval): |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SchedulePoll(PollPicoMotor, communicationPoll: false) |
| 142 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 143 | case | 분기값/패턴의 구간입니다: case "MELSEC": |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SchedulePoll(PollMelsec, communicationPoll: false) |
| 145 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsDue(ref _lastPowerMeterPoll, now, SlowSafetyInterval) |
| 148 | if | 조건에 따라 분기합니다: if (context.SelectedTab != "POWER METER" && IsDue(ref _lastPowerMeterPoll, now, SlowSafetyInterval)) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["PollDue"]
 N0["L103 if"]
 M -->|포함| N0
 N1["L121 if"]
 M -->|포함| N1
 N2["L126 switch"]
 M -->|포함| N2
 N3["L148 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `PollAttenuatorCallback` · L110–113

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:110–113](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L110-L113)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void PollAttenuatorCallback(System.Threading.CancellationToken) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 112 | PollAttenuator | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollAttenuator(int, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:220 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PollAttenuator(context.AttenuatorNumber, token) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `PollBetCallback` · L115–118

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:115–118](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L115-L118)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void PollBetCallback(System.Threading.CancellationToken) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 117 | PollBet | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollBet(int, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:237 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PollBet(context.BetNumber, token) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryPoll` · L154–163

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:154–163](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L154-L163)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.TryPoll(System.Action<System.Threading.CancellationToken>, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| poll | System.Action<System.Threading.CancellationToken> | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:387–387](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L387-L387) | TryPoll | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 158 | poll | resolved · 동적 구현 선택 가능 | void System.Action<System.Threading.CancellationToken>.Invoke(System.Threading.CancellationToken) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 156 | try | 예외 처리 범위입니다: try |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: poll(cancellationToken) |
| 160 | catch | 지정 예외를 처리합니다: catch (Exception exception) when (exception is not OperationCanceledException) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryPoll"]
 N0["L156 try"]
 M -->|포함| N0
 N1["L160 catch"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PollCommunication` · L165–177

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:165–177](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L165-L177)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollCommunication(System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 167 | interfaceManager.GetCommunicationStatus | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_DEVICE_COMM_STATUS> Drilling.Common.Interface.CInterfaceManager.GetCommunicationStatus(System.Threading.CancellationToken) · Drilling.Common/Interface/CInterfaceManager.cs:556 |
| 176 | UpdateSnapshot | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.UpdateSnapshot(System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT, Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT>) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:422 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: interfaceManager.GetCommunicationStatus(cancellationToken) |
| 167 | local-declaration | 지역 변수를 선언합니다: var communication = interfaceManager.GetCommunicationStatus(cancellationToken); |
| 167 | variable-initializer | 변수의 초기값을 지정합니다: communication = interfaceManager.GetCommunicationStatus(cancellationToken) |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateSnapshot(SelectValue) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectValue` · L168–174

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:168–174](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L168-L174)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT SelectValue(Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| snapshot | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 170 | return | 호출자에게 값 또는 제어를 반환합니다: return snapshot with { Communication = communication }; |
| 172 | assignment | 값을 대상에 대입합니다: Communication = communication |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PollMotorWhenDue` · L179–182

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:179–182](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L179-L182)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollMotorWhenDue(System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 181 | PollMotorSerialized | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollMotorSerialized(bool, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:184 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PollMotorSerialized(false, cancellationToken) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PollMotorSerialized` · L184–201

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:184–201](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L184-L201)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollMotorSerialized(bool, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| force | bool | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L94-L94) | PollMotorSerialized | False |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:181–181](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L181-L181) | PollMotorSerialized | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 186 | _motorPollLock.Wait | resolved | void System.Threading.SemaphoreSlim.Wait(System.Threading.CancellationToken) |
| 189 | Stopwatch.GetElapsedTime | resolved | System.TimeSpan System.Diagnostics.Stopwatch.GetElapsedTime(long) |
| 189 | GetMotorInterval | resolved | System.TimeSpan Drilling.UI.Menu.Menus.CMonitorStatusPollingService.GetMotorInterval() · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:411 |
| 194 | PollMotorCore | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollMotorCore(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:203 |
| 195 | Stopwatch.GetTimestamp | resolved | long System.Diagnostics.Stopwatch.GetTimestamp() |
| 199 | _motorPollLock.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _motorPollLock.Wait(cancellationToken) |
| 187 | try | 예외 처리 범위입니다: try |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetElapsedTime(lastSuccessfulPollTimestamp) |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetMotorInterval() |
| 189 | if | 조건에 따라 분기합니다: if (!force && _lastSuccessfulMotorPollTimestamp is long lastSuccessfulPollTimestamp && Stopwatch.GetElapsedTime(lastSuccessfulPollTimestamp) < GetMotorInterval()) |
| 191 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PollMotorCore(cancellationToken) |
| 195 | assignment | 값을 대상에 대입합니다: _lastSuccessfulMotorPollTimestamp = Stopwatch.GetTimestamp() |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetTimestamp() |
| 197 | finally | 종료 정리 구간입니다: finally |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _motorPollLock.Release() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["PollMotorSerialized"]
 N0["L187 try"]
 M -->|포함| N0
 N1["L189 if"]
 N0 -->|포함| N1
 N2["L197 finally"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PollMotorCore` · L203–218

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:203–218](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L203-L218)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollMotorCore(System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:194–194](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L194-L194) | PollMotorCore | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 205 | motionManager.GetAxisStatus | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS> Drilling.Common.Motion.CMotionManager.GetAxisStatus(System.Threading.CancellationToken) · Drilling.Common/Motion/CMotionManager.cs:146 |
| 217 | UpdateSnapshot | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.UpdateSnapshot(System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT, Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT>) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:422 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 205 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: motionManager.GetAxisStatus(cancellationToken) |
| 205 | local-declaration | 지역 변수를 선언합니다: var motors = motionManager.GetAxisStatus(cancellationToken); |
| 205 | variable-initializer | 변수의 초기값을 지정합니다: motors = motionManager.GetAxisStatus(cancellationToken) |
| 217 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateSnapshot(SelectValue) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectValue` · L206–215

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:206–215](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L206-L215)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT SelectValue(Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| snapshot | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 208 | return | 호출자에게 값 또는 제어를 반환합니다: return snapshot with { DeviceStatus = snapshot.DeviceStatus with { Motors = motors } }; |
| 210 | assignment | 값을 대상에 대입합니다: DeviceStatus = snapshot.DeviceStatus with { Motors = motors } |
| 212 | assignment | 값을 대상에 대입합니다: Motors = motors |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PollAttenuator` · L220–235

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:220–235](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L220-L235)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollAttenuator(int, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| attenuatorNumber | int | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:112–112](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L112-L112) | PollAttenuator | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 222 | interfaceManager.GetAttenuatorStatus | resolved | Drilling.Common.Interface.ST_ATTENUATOR_STATUS Drilling.Common.Interface.CInterfaceManager.GetAttenuatorStatus(int, System.Threading.CancellationToken) · Drilling.Common/Interface/CInterfaceManager.cs:1122 |
| 234 | UpdateSnapshot | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.UpdateSnapshot(System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT, Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT>) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:422 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: interfaceManager.GetAttenuatorStatus(attenuatorNumber, cancellationToken) |
| 222 | local-declaration | 지역 변수를 선언합니다: var attenuator = interfaceManager.GetAttenuatorStatus(attenuatorNumber, cancellationToken); |
| 222 | variable-initializer | 변수의 초기값을 지정합니다: attenuator = interfaceManager.GetAttenuatorStatus(attenuatorNumber, cancellationToken) |
| 234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateSnapshot(SelectValue) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectValue` · L223–232

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:223–232](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L223-L232)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT SelectValue(Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| snapshot | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 225 | return | 호출자에게 값 또는 제어를 반환합니다: return snapshot with { DeviceStatus = snapshot.DeviceStatus with { Attenuator = attenuator } }; |
| 227 | assignment | 값을 대상에 대입합니다: DeviceStatus = snapshot.DeviceStatus with { Attenuator = attenuator } |
| 229 | assignment | 값을 대상에 대입합니다: Attenuator = attenuator |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PollBet` · L237–254

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:237–254](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L237-L254)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollBet(int, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| betNumber | int | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:117–117](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L117-L117) | PollBet | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 239 | interfaceManager.IsConnect | resolved | bool Drilling.Common.Interface.CInterfaceManager.IsConnect(Drilling.Common.Interface.EN_EQP_MODULE, int) · Drilling.Common/Interface/CInterfaceManager.cs:392 |
| 240 | interfaceManager.RefreshBETStatus | resolved | Drilling.Common.Interface.ST_BET_STATUS Drilling.Common.Interface.CInterfaceManager.RefreshBETStatus(int, System.Threading.CancellationToken, bool) · Drilling.Common/Interface/CInterfaceManager.cs:1471 |
| 241 | interfaceManager.GetCachedBetStatus | resolved | Drilling.Common.Interface.ST_BET_STATUS Drilling.Common.Interface.CInterfaceManager.GetCachedBetStatus(int) · Drilling.Common/Interface/CInterfaceManager.cs:2161 |
| 253 | UpdateSnapshot | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.UpdateSnapshot(System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT, Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT>) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:422 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: interfaceManager.IsConnect(EN_EQP_MODULE.Bet, betNumber) |
| 239 | conditional-expression | 조건에 따라 결과식을 선택합니다: interfaceManager.IsConnect(EN_EQP_MODULE.Bet, betNumber) ? interfaceManager.RefreshBETStatus(betNumber, cancellationToken, suppressCommandLog: true) : interfaceManager.GetCachedBetStatus(betNumber) with { CommOk = false, MagHomeCo |
| 239 | local-declaration | 지역 변수를 선언합니다: var bet = interfaceManager.IsConnect(EN_EQP_MODULE.Bet, betNumber) ? interfaceManager.RefreshBETStatus(betNumber, cancellationToken, suppressCommandLog: true) : interfaceManager.GetCachedBetStatus(betNumber) with { CommOk = false, |
| 239 | variable-initializer | 변수의 초기값을 지정합니다: bet = interfaceManager.IsConnect(EN_EQP_MODULE.Bet, betNumber) ? interfaceManager.RefreshBETStatus(betNumber, cancellationToken, suppressCommandLog: true) : interfaceManager.GetCachedBetStatus(betNumber) with { CommOk = false, Mag |
| 240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: interfaceManager.RefreshBETStatus(betNumber, cancellationToken, suppressCommandLog: true) |
| 241 | assignment | 값을 대상에 대입합니다: CommOk = false |
| 241 | assignment | 값을 대상에 대입합니다: MagHomeCompleted = false |
| 241 | assignment | 값을 대상에 대입합니다: DivHomeCompleted = false |
| 241 | assignment | 값을 대상에 대입합니다: LastError = EN_BET_ERROR.Timeout |
| 241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: interfaceManager.GetCachedBetStatus(betNumber) |
| 253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateSnapshot(SelectValue) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectValue` · L242–251

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:242–251](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L242-L251)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT SelectValue(Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| snapshot | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 244 | return | 호출자에게 값 또는 제어를 반환합니다: return snapshot with { DeviceStatus = snapshot.DeviceStatus with { Bet = bet } }; |
| 246 | assignment | 값을 대상에 대입합니다: DeviceStatus = snapshot.DeviceStatus with { Bet = bet } |
| 248 | assignment | 값을 대상에 대입합니다: Bet = bet |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PollPowerMeter` · L256–271

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:256–271](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L256-L271)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollPowerMeter(System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 258 | interfaceManager.GetPowerMeterStatus | resolved | Drilling.Common.Managers.ST_POWER_METER_STATUS Drilling.Common.Interface.CInterfaceManager.GetPowerMeterStatus(System.Threading.CancellationToken) · Drilling.Common/Interface/CInterfaceManager.cs:1503 |
| 270 | UpdateSnapshot | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.UpdateSnapshot(System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT, Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT>) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:422 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 258 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: interfaceManager.GetPowerMeterStatus(cancellationToken) |
| 258 | local-declaration | 지역 변수를 선언합니다: var powerMeter = interfaceManager.GetPowerMeterStatus(cancellationToken); |
| 258 | variable-initializer | 변수의 초기값을 지정합니다: powerMeter = interfaceManager.GetPowerMeterStatus(cancellationToken) |
| 270 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateSnapshot(SelectValue) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectValue` · L259–268

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:259–268](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L259-L268)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT SelectValue(Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| snapshot | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 261 | return | 호출자에게 값 또는 제어를 반환합니다: return snapshot with { DeviceStatus = snapshot.DeviceStatus with { PowerMeter = powerMeter } }; |
| 263 | assignment | 값을 대상에 대입합니다: DeviceStatus = snapshot.DeviceStatus with { PowerMeter = powerMeter } |
| 265 | assignment | 값을 대상에 대입합니다: PowerMeter = powerMeter |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PollPicoMotor` · L273–285

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:273–285](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L273-L285)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollPicoMotor(System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 275 | interfaceManager.GetPicoMotorStatus | resolved | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS Drilling.Common.Interface.CInterfaceManager.GetPicoMotorStatus(System.Threading.CancellationToken) · Drilling.Common/Interface/CInterfaceManager.cs:1597 |
| 284 | UpdateSnapshot | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.UpdateSnapshot(System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT, Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT>) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:422 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 275 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: interfaceManager.GetPicoMotorStatus(cancellationToken) |
| 275 | local-declaration | 지역 변수를 선언합니다: var picoMotor = interfaceManager.GetPicoMotorStatus(cancellationToken); |
| 275 | variable-initializer | 변수의 초기값을 지정합니다: picoMotor = interfaceManager.GetPicoMotorStatus(cancellationToken) |
| 284 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateSnapshot(SelectValue) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectValue` · L276–282

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:276–282](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L276-L282)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT SelectValue(Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| snapshot | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 278 | return | 호출자에게 값 또는 제어를 반환합니다: return snapshot with { PicoMotorStatus = picoMotor }; |
| 280 | assignment | 값을 대상에 대입합니다: PicoMotorStatus = picoMotor |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PollMelsec` · L287–292

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:287–292](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L287-L292)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollMelsec(System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L91-L91) | PollMelsec | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 291 | PublishMelsecSnapshot | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PublishMelsecSnapshot(string, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:294 |
| 291 | GetContext | resolved | Drilling.UI.Menu.Menus.ST_MONITOR_POLLING_CONTEXT Drilling.UI.Menu.Menus.CMonitorStatusPollingService.GetContext() · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:366 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 290 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_melsecSnapshotLock) |
| 291 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PublishMelsecSnapshot(GetContext().MelsecGroup, cancellationToken) |
| 291 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetContext() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["PollMelsec"]
 N0["L290 lock"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PublishMelsecSnapshot` · L294–326

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:294–326](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L294-L326)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PublishMelsecSnapshot(string, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| selectedGroup | string | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:291–291](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L291-L291) | PublishMelsecSnapshot | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 296 | interfaceManager.Melsec.GetCachedSnapshot | resolved | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Interface.ST_MELSEC_CACHED_VALUE> Drilling.Common.Interface.CMelsec.GetCachedSnapshot(out System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_MELSEC_MAP_DATA>) · Drilling.Common/Interface/Melsec/CMelsec.cs:2582 |
| 297 | new Dictionary<string, ST_MONITOR_MELSEC_VALUE> | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.ST_MONITOR_MELSEC_VALUE>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 298 | CreateMelsecPollingRows | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_MELSEC_MAP_DATA> Drilling.UI.Menu.Menus.CMonitorStatusPollingService.CreateMelsecPollingRows(System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_MELSEC_MAP_DATA>, string) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:328 |
| 300 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 306 | cachedValues.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Interface.ST_MELSEC_CACHED_VALUE>.TryGetValue(string, out Drilling.Common.Interface.ST_MELSEC_CACHED_VALUE) |
| 308 | new ST_MONITOR_MELSEC_VALUE | resolved | Drilling.UI.Menu.Menus.ST_MONITOR_MELSEC_VALUE.ST_MONITOR_MELSEC_VALUE(string, string, string, string, System.DateTimeOffset?) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:491 |
| 312 | cached.State.ToString().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 312 | cached.State.ToString | resolved · 동적 구현 선택 가능 | string System.Enum.ToString() |
| 313 | FormatMelsecValue | resolved | string Drilling.UI.Menu.Menus.CMonitorStatusPollingService.FormatMelsecValue(Drilling.Common.Interface.ST_MELSEC_MAP_DATA, object?) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:353 |
| 315 | CMelsecCachePresentation.Describe | resolved | string Drilling.UI.Menu.Menus.CMelsecCachePresentation.Describe(Drilling.Common.Interface.ST_MELSEC_CACHED_VALUE) · Drilling.UI/Menu/Menus/CMenuMonitor.cs:7252 |
| 322 | new ST_MONITOR_MELSEC_VALUE | resolved | Drilling.UI.Menu.Menus.ST_MONITOR_MELSEC_VALUE.ST_MONITOR_MELSEC_VALUE(string, string, string, string, System.DateTimeOffset?) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:491 |
| 325 | UpdateSnapshot | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.UpdateSnapshot(System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT, Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT>) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:422 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 296 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: interfaceManager.Melsec.GetCachedSnapshot(out var mapRows) |
| 296 | local-declaration | 지역 변수를 선언합니다: var cachedValues = interfaceManager.Melsec.GetCachedSnapshot(out var mapRows); |
| 296 | variable-initializer | 변수의 초기값을 지정합니다: cachedValues = interfaceManager.Melsec.GetCachedSnapshot(out var mapRows) |
| 297 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, ST_MONITOR_MELSEC_VALUE>(StringComparer.OrdinalIgnoreCase) |
| 297 | local-declaration | 지역 변수를 선언합니다: var values = new Dictionary<string, ST_MONITOR_MELSEC_VALUE>(StringComparer.OrdinalIgnoreCase); |
| 297 | variable-initializer | 변수의 초기값을 지정합니다: values = new Dictionary<string, ST_MONITOR_MELSEC_VALUE>(StringComparer.OrdinalIgnoreCase) |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateMelsecPollingRows(mapRows, selectedGroup) |
| 298 | foreach | 컬렉션 요소를 순회합니다: foreach (var row in CreateMelsecPollingRows(mapRows, selectedGroup)) |
| 300 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 301 | if | 조건에 따라 분기합니다: if (row.Access == EN_MELSEC_ACCESS.Write) |
| 303 | continue | 다음 반복으로 진행합니다: continue; |
| 306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cachedValues.TryGetValue(row.Id, out var cached) |
| 306 | if | 조건에 따라 분기합니다: if (!row.Use &#124;&#124; !cachedValues.TryGetValue(row.Id, out var cached)) |
| 308 | assignment | 값을 대상에 대입합니다: values[row.Id] = new ST_MONITOR_MELSEC_VALUE(row.Id, "-", row.Use ? "WAIT" : "DISABLED", row.Description, null) |
| 308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MONITOR_MELSEC_VALUE(row.Id, "-", row.Use ? "WAIT" : "DISABLED", row.Description, null) |
| 308 | conditional-expression | 조건에 따라 결과식을 선택합니다: row.Use ? "WAIT" : "DISABLED" |
| 309 | continue | 다음 반복으로 진행합니다: continue; |
| 312 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cached.State.ToString().ToUpperInvariant() |
| 312 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cached.State.ToString() |
| 312 | conditional-expression | 조건에 따라 결과식을 선택합니다: cached.IsValid ? "OK" : cached.State.ToString().ToUpperInvariant() |
| 312 | local-declaration | 지역 변수를 선언합니다: var state = cached.IsValid ? "OK" : cached.State.ToString().ToUpperInvariant(); |
| 312 | variable-initializer | 변수의 초기값을 지정합니다: state = cached.IsValid ? "OK" : cached.State.ToString().ToUpperInvariant() |
| 313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatMelsecValue(row, cached.Value) |
| 313 | conditional-expression | 조건에 따라 결과식을 선택합니다: cached.IsValid ? FormatMelsecValue(row, cached.Value) : cached.State == EN_MELSEC_CACHE_STATE.Pending ? "-" : "ERR" |
| 313 | local-declaration | 지역 변수를 선언합니다: var value = cached.IsValid ? FormatMelsecValue(row, cached.Value) : cached.State == EN_MELSEC_CACHE_STATE.Pending ? "-" : "ERR"; |
| 313 | variable-initializer | 변수의 초기값을 지정합니다: value = cached.IsValid ? FormatMelsecValue(row, cached.Value) : cached.State == EN_MELSEC_CACHE_STATE.Pending ? "-" : "ERR" |
| 314 | conditional-expression | 조건에 따라 결과식을 선택합니다: cached.State == EN_MELSEC_CACHE_STATE.Pending ? "-" : "ERR" |
| 315 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CMelsecCachePresentation.Describe(cached) |
| 315 | local-declaration | 지역 변수를 선언합니다: var message = CMelsecCachePresentation.Describe(cached); |
| 315 | variable-initializer | 변수의 초기값을 지정합니다: message = CMelsecCachePresentation.Describe(cached) |
| 316 | if | 조건에 따라 분기합니다: if (cached.IsValid && value == "ERR" && row.DataType != EN_MELSEC_DATA_TYPE.String) |
| 318 | assignment | 값을 대상에 대입합니다: state = "ERROR" |
| 319 | assignment | 값을 대상에 대입합니다: message = $"{row.Id} has invalid {row.DataType} feedback. {message}" |
| 322 | assignment | 값을 대상에 대입합니다: values[row.Id] = new ST_MONITOR_MELSEC_VALUE(row.Id, value, state, message, cached.UpdatedAt) |
| 322 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MONITOR_MELSEC_VALUE(row.Id, value, state, message, cached.UpdatedAt) |
| 325 | assignment | 값을 대상에 대입합니다: MelsecValues = values |
| 325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateSnapshot(snapshot => snapshot with { MelsecValues = values }) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["PublishMelsecSnapshot"]
 N0["L298 foreach"]
 M -->|포함| N0
 N1["L301 if"]
 N0 -->|포함| N1
 N2["L306 if"]
 N0 -->|포함| N2
 N3["L316 if"]
 N0 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateMelsecPollingRows` · L328–351

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:328–351](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L328-L351)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_MELSEC_MAP_DATA> Drilling.UI.Menu.Menus.CMonitorStatusPollingService.CreateMelsecPollingRows(System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_MELSEC_MAP_DATA>, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_MELSEC_MAP_DATA> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| mapRows | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_MELSEC_MAP_DATA> | None | False /  |
| selectedGroup | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:298–298](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L298-L298) | CreateMelsecPollingRows | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 330 | selectedGroup.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 335 | new Dictionary<string, ST_MELSEC_MAP_DATA> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Interface.ST_MELSEC_MAP_DATA>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 336 | mapRows.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_MELSEC_MAP_DATA> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_MELSEC_MAP_DATA>.Where<Drilling.Common.Interface.ST_MELSEC_MAP_DATA>(System.Func<Drilling.Common.Interface.ST_MELSEC_MAP_DATA, bool>) |
| 336 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 336 | row.Group.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 343 | row.Id.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 344 | row.Id.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 346 | rows.TryAdd | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Interface.ST_MELSEC_MAP_DATA>.TryAdd(string, Drilling.Common.Interface.ST_MELSEC_MAP_DATA) |
| 350 | rows.Values.ToArray | resolved | Drilling.Common.Interface.ST_MELSEC_MAP_DATA[] System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_MELSEC_MAP_DATA>.ToArray<Drilling.Common.Interface.ST_MELSEC_MAP_DATA>() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 330 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedGroup.Equals("ALL", StringComparison.OrdinalIgnoreCase) |
| 330 | if | 조건에 따라 분기합니다: if (selectedGroup.Equals("ALL", StringComparison.OrdinalIgnoreCase)) |
| 332 | return | 호출자에게 값 또는 제어를 반환합니다: return mapRows; |
| 335 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, ST_MELSEC_MAP_DATA>(StringComparer.OrdinalIgnoreCase) |
| 335 | local-declaration | 지역 변수를 선언합니다: var rows = new Dictionary<string, ST_MELSEC_MAP_DATA>(StringComparer.OrdinalIgnoreCase); |
| 335 | variable-initializer | 변수의 초기값을 지정합니다: rows = new Dictionary<string, ST_MELSEC_MAP_DATA>(StringComparer.OrdinalIgnoreCase) |
| 336 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: mapRows.Where(row => string.IsNullOrWhiteSpace(selectedGroup) &#124;&#124; row.Group.Equals(selectedGroup, StringComparison.OrdinalIgnoreCase)) |
| 336 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(selectedGroup) |
| 336 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.Group.Equals(selectedGroup, StringComparison.OrdinalIgnoreCase) |
| 336 | foreach | 컬렉션 요소를 순회합니다: foreach (var row in mapRows.Where(row => string.IsNullOrWhiteSpace(selectedGroup) &#124;&#124; row.Group.Equals(selectedGroup, StringComparison.OrdinalIgnoreCase))) |
| 338 | assignment | 값을 대상에 대입합니다: rows[row.Id] = row |
| 341 | foreach | 컬렉션 요소를 순회합니다: foreach (var row in mapRows) |
| 343 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.Id.StartsWith("IF_", StringComparison.OrdinalIgnoreCase) |
| 343 | if | 조건에 따라 분기합니다: if (row.Id.StartsWith("IF_", StringComparison.OrdinalIgnoreCase) &#124;&#124; row.Id.StartsWith("HANDSHAKE_", StringComparison.OrdinalIgnoreCase)) |
| 344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.Id.StartsWith("HANDSHAKE_", StringComparison.OrdinalIgnoreCase) |
| 346 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.TryAdd(row.Id, row) |
| 350 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Values.ToArray() |
| 350 | return | 호출자에게 값 또는 제어를 반환합니다: return rows.Values.ToArray(); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CreateMelsecPollingRows"]
 N0["L330 if"]
 M -->|포함| N0
 N1["L336 foreach"]
 M -->|포함| N1
 N2["L341 foreach"]
 M -->|포함| N2
 N3["L343 if"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FormatMelsecValue` · L353–364

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:353–364](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L353-L364)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CMonitorStatusPollingService.FormatMelsecValue(Drilling.Common.Interface.ST_MELSEC_MAP_DATA, object?) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| row | Drilling.Common.Interface.ST_MELSEC_MAP_DATA | None | False /  |
| value | object? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:313–313](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L313-L313) | FormatMelsecValue | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 358 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 358 | CMelsecCachePresentation.NumericValue | resolved | double Drilling.UI.Menu.Menus.CMelsecCachePresentation.NumericValue(object?) · Drilling.UI/Menu/Menus/CMenuMonitor.cs:7241 |
| 359 | CMelsecCachePresentation.NumericValue(value).ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 359 | CMelsecCachePresentation.NumericValue | resolved | double Drilling.UI.Menu.Menus.CMelsecCachePresentation.NumericValue(object?) · Drilling.UI/Menu/Menus/CMenuMonitor.cs:7241 |
| 360 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 360 | number.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 355 | return | 호출자에게 값 또는 제어를 반환합니다: return row.DataType switch { EN_MELSEC_DATA_TYPE.Bit when value is bool bit => bit ? "ON" : "OFF", EN_MELSEC_DATA_TYPE.Word or EN_MELSEC_DATA_TYPE.DWord when double.IsFinite(CMelsecCachePresentation.NumericValue(value)) => CMelsec |
| 355 | switch-expression | 값별 결과식을 선택합니다: row.DataType switch { EN_MELSEC_DATA_TYPE.Bit when value is bool bit => bit ? "ON" : "OFF", EN_MELSEC_DATA_TYPE.Word or EN_MELSEC_DATA_TYPE.DWord when double.IsFinite(CMelsecCachePresentation.NumericValue(value)) => CMelsecCachePr |
| 357 | conditional-expression | 조건에 따라 결과식을 선택합니다: bit ? "ON" : "OFF" |
| 358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(CMelsecCachePresentation.NumericValue(value)) |
| 358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CMelsecCachePresentation.NumericValue(value) |
| 359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CMelsecCachePresentation.NumericValue(value).ToString("0.########", CultureInfo.InvariantCulture) |
| 359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CMelsecCachePresentation.NumericValue(value) |
| 360 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(number) |
| 360 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: number.ToString("F3", CultureInfo.InvariantCulture) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FormatMelsecValue"]
 N0["L355 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetContext` · L366–372

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:366–372](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L366-L372)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.ST_MONITOR_POLLING_CONTEXT Drilling.UI.Menu.Menus.CMonitorStatusPollingService.GetContext() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Menu.Menus.ST_MONITOR_POLLING_CONTEXT |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L60-L60) | GetContext | False |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:108–108](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L108-L108) | GetContext | False |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:291–291](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L291-L291) | GetContext | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 368 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_contextLock) |
| 370 | return | 호출자에게 값 또는 제어를 반환합니다: return _context; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetContext"]
 N0["L368 lock"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SchedulePoll` · L374–401

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:374–401](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L374-L401)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.SchedulePoll(System.Action<System.Threading.CancellationToken>, bool) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| poll | System.Action<System.Threading.CancellationToken> | None | False /  |
| communicationPoll | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:123–123](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L123-L123) | SchedulePoll | False |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:129–129](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L129-L129) | SchedulePoll | False |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:132–132](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L132-L132) | SchedulePoll | False |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:135–135](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L135-L135) | SchedulePoll | False |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:141–141](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L141-L141) | SchedulePoll | False |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:144–144](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L144-L144) | SchedulePoll | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 377 | Interlocked.CompareExchange | resolved | int System.Threading.Interlocked.CompareExchange(ref int, int, int) |
| 378 | Interlocked.CompareExchange | resolved | int System.Threading.Interlocked.CompareExchange(ref int, int, int) |
| 383 | Task.Run | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Run(System.Action) |
| 387 | TryPoll | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.TryPoll(System.Action<System.Threading.CancellationToken>, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:154 |
| 393 | Interlocked.Exchange | resolved | int System.Threading.Interlocked.Exchange(ref int, int) |
| 397 | Interlocked.Exchange | resolved | int System.Threading.Interlocked.Exchange(ref int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 376 | conditional-expression | 조건에 따라 결과식을 선택합니다: communicationPoll ? Interlocked.CompareExchange(ref _communicationPollRunning, 1, 0) != 0 : Interlocked.CompareExchange(ref _activeDevicePollRunning, 1, 0) != 0 |
| 376 | if | 조건에 따라 분기합니다: if (communicationPoll ? Interlocked.CompareExchange(ref _communicationPollRunning, 1, 0) != 0 : Interlocked.CompareExchange(ref _activeDevicePollRunning, 1, 0) != 0) |
| 377 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.CompareExchange(ref _communicationPollRunning, 1, 0) |
| 378 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.CompareExchange(ref _activeDevicePollRunning, 1, 0) |
| 380 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 383 | assignment | 값을 대상에 대입합니다: _ = Task.Run(() => { try { TryPoll(poll, CancellationToken.None); } finally { if (communicationPoll) { Interlocked.Exchange(ref _communicationPollRunning, 0); } else { Interlocked.Exchange(ref _activeDevicePollRunning, 0); } } }) |
| 383 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => { try { TryPoll(poll, CancellationToken.None); } finally { if (communicationPoll) { Interlocked.Exchange(ref _communicationPollRunning, 0); } else { Interlocked.Exchange(ref _activeDevicePollRunning, 0); }… |
| 385 | try | 예외 처리 범위입니다: try |
| 387 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryPoll(poll, CancellationToken.None) |
| 389 | finally | 종료 정리 구간입니다: finally |
| 391 | if | 조건에 따라 분기합니다: if (communicationPoll) |
| 393 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.Exchange(ref _communicationPollRunning, 0) |
| 395 | else | 앞 조건이 거짓인 경로입니다: else |
| 397 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.Exchange(ref _activeDevicePollRunning, 0) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SchedulePoll"]
 N0["L376 if"]
 M -->|포함| N0
 N1["L385 try"]
 M -->|포함| N1
 N2["L389 finally"]
 N1 -->|포함| N2
 N3["L391 if"]
 N2 -->|포함| N3
 N4["L395 else"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsActive` · L403–409

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:403–409](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L403-L409)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CMonitorStatusPollingService.IsActive() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:103–103](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L103-L103) | IsActive | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 405 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_contextLock) |
| 407 | return | 호출자에게 값 또는 제어를 반환합니다: return _isActive; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["IsActive"]
 N0["L405 lock"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetMotorInterval` · L411–414

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:411–414](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L411-L414)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.TimeSpan Drilling.UI.Menu.Menus.CMonitorStatusPollingService.GetMotorInterval() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.TimeSpan |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:189–189](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L189-L189) | GetMotorInterval | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 413 | conditional-expression | 조건에 따라 결과식을 선택합니다: motionManager.IsSimulation ? LoopInterval : ActiveInterval |
| 413 | return | 호출자에게 값 또는 제어를 반환합니다: return motionManager.IsSimulation ? LoopInterval : ActiveInterval; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetPowerMeterInterval` · L416–420

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:416–420](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L416-L420)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.TimeSpan Drilling.UI.Menu.Menus.CMonitorStatusPollingService.GetPowerMeterInterval() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.TimeSpan |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:137–137](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L137-L137) | GetPowerMeterInterval | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 418 | GetSnapshot | resolved | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT Drilling.UI.Menu.Menus.CMonitorStatusPollingService.GetSnapshot() · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:54 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 418 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetSnapshot() |
| 418 | local-declaration | 지역 변수를 선언합니다: var snapshot = GetSnapshot(); |
| 418 | variable-initializer | 변수의 초기값을 지정합니다: snapshot = GetSnapshot() |
| 419 | conditional-expression | 조건에 따라 결과식을 선택합니다: snapshot.DeviceStatus.PowerMeter.IsMeasuring ? ActivePowerMeterMeasureInterval : ActiveInterval |
| 419 | return | 호출자에게 값 또는 제어를 반환합니다: return snapshot.DeviceStatus.PowerMeter.IsMeasuring ? ActivePowerMeterMeasureInterval : ActiveInterval; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateSnapshot` · L422–428

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:422–428](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L422-L428)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.UpdateSnapshot(System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT, Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT>) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| update | System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT, Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:176–176](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L176-L176) | UpdateSnapshot | False |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:217–217](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L217-L217) | UpdateSnapshot | False |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:234–234](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L234-L234) | UpdateSnapshot | False |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:253–253](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L253-L253) | UpdateSnapshot | False |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:270–270](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L270-L270) | UpdateSnapshot | False |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:284–284](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L284-L284) | UpdateSnapshot | False |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:325–325](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L325-L325) | UpdateSnapshot | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 426 | update | resolved · 동적 구현 선택 가능 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT, Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT>.Invoke(Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 424 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_snapshotLock) |
| 426 | assignment | 값을 대상에 대입합니다: _snapshot = update(_snapshot) |
| 426 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: update(_snapshot) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateSnapshot"]
 N0["L424 lock"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsDue` · L430–439

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:430–439](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L430-L439)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CMonitorStatusPollingService.IsDue(ref System.DateTimeOffset, System.DateTimeOffset, System.TimeSpan) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| lastPoll | System.DateTimeOffset | Ref | False /  |
| now | System.DateTimeOffset | None | False /  |
| interval | System.TimeSpan | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:121–121](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L121-L121) | IsDue | False |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:131–131](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L131-L131) | IsDue | False |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:134–134](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L134-L134) | IsDue | False |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:137–137](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L137-L137) | IsDue | False |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:140–140](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L140-L140) | IsDue | False |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:148–148](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L148-L148) | IsDue | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 432 | if | 조건에 따라 분기합니다: if (now - lastPoll < interval) |
| 434 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 437 | assignment | 값을 대상에 대입합니다: lastPoll = now |
| 438 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["IsDue"]
 N0["L432 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NormalizeTab` · L441–454

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:441–454](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L441-L454)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CMonitorStatusPollingService.NormalizeTab(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| tab | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L39-L39) | NormalizeTab | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 443 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 443 | tab.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 443 | tab.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 443 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(tab) |
| 443 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tab.Trim().ToUpperInvariant() |
| 443 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tab.Trim() |
| 443 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(tab) ? "PRODUCT" : tab.Trim().ToUpperInvariant() |
| 443 | local-declaration | 지역 변수를 선언합니다: var normalized = string.IsNullOrWhiteSpace(tab) ? "PRODUCT" : tab.Trim().ToUpperInvariant(); |
| 443 | variable-initializer | 변수의 초기값을 지정합니다: normalized = string.IsNullOrWhiteSpace(tab) ? "PRODUCT" : tab.Trim().ToUpperInvariant() |
| 444 | return | 호출자에게 값 또는 제어를 반환합니다: return normalized switch { "ATT" => "ATTENUATOR", "POWER" or "POWERMETER" or "POWER_METER" => "POWER METER", "MOTOR" or "XPS" or "SCANNERTILT" or "SCANNER TILT" or "SCANNER_TILT" => "XPS", "PICO" or "PICOMOTOR" or "PICO_MOTOR" or  |
| 444 | switch-expression | 값별 결과식을 선택합니다: normalized switch { "ATT" => "ATTENUATOR", "POWER" or "POWERMETER" or "POWER_METER" => "POWER METER", "MOTOR" or "XPS" or "SCANNERTILT" or "SCANNER TILT" or "SCANNER_TILT" => "XPS", "PICO" or "PICOMOTOR" or "PICO_MOTOR" or "DOETIL |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["NormalizeTab"]
 N0["L444 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NormalizeMelsecGroup` · L456–459

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:456–459](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L456-L459)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CMonitorStatusPollingService.NormalizeMelsecGroup(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| group | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L39-L39) | NormalizeMelsecGroup | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 458 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 458 | group.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 458 | group.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 458 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(group) |
| 458 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Trim().ToUpperInvariant() |
| 458 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Trim() |
| 458 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(group) ? "ALL" : group.Trim().ToUpperInvariant() |
| 458 | return | 호출자에게 값 또는 제어를 반환합니다: return string.IsNullOrWhiteSpace(group) ? "ALL" : group.Trim().ToUpperInvariant(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Default` · L464–464

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:464–464](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L464-L464)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.ST_MONITOR_POLLING_CONTEXT Drilling.UI.Menu.Menus.ST_MONITOR_POLLING_CONTEXT.Default |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.UI.Menu.Menus.ST_MONITOR_POLLING_CONTEXT |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:17512:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 464 | new | resolved | Drilling.UI.Menu.Menus.ST_MONITOR_POLLING_CONTEXT.ST_MONITOR_POLLING_CONTEXT(string, int, int, int, string) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:462 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 464 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("PRODUCT", 0, 0, 0, "ALL") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Default` · L464–464

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:464–464](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L464-L464)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.ST_MONITOR_POLLING_CONTEXT Drilling.UI.Menu.Menus.ST_MONITOR_POLLING_CONTEXT.Default.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.UI.Menu.Menus.ST_MONITOR_POLLING_CONTEXT |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:17512:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Empty` · L475–488

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:475–488](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L475-L488)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT.Empty |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:17762:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 475 | new | resolved | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT.ST_MONITOR_STATUS_SNAPSHOT(Drilling.Common.Managers.ST_DEVICE_STATUS, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_DEVICE_COMM_STATUS>, Drilling.Common.Interface.ST_TALON_STATUS, Drilling.Common.Interface.ST_PICO_MOTOR_STATUS, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Menu.Menus.ST_MONITOR_MELSEC_VALUE>) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:467 |
| 476 | new ST_DEVICE_STATUS | resolved | Drilling.Common.Managers.ST_DEVICE_STATUS.ST_DEVICE_STATUS(System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_IO_STATUS>, System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS>, Drilling.Common.Interface.ST_LASER_STATUS, Drilling.Common.Interface.ST_ATTENUATOR_STATUS, Drilling.Common.Interface.ST_BET_STATUS, Drilling.Common.Managers.ST_POWER_METER_STATUS) · Drilling.Common/Managers/CManager.cs:730 |
| 479 | new ST_LASER_STATUS | resolved | Drilling.Common.Interface.ST_LASER_STATUS.ST_LASER_STATUS(bool, bool, bool, double) · Drilling.Common/Interface/Serial/CTalonLaser.cs:402 |
| 480 | new ST_ATTENUATOR_STATUS | resolved | Drilling.Common.Interface.ST_ATTENUATOR_STATUS.ST_ATTENUATOR_STATUS(double, double, string, bool, Drilling.Common.Interface.EN_CONEX_AGP_ERROR, System.DateTimeOffset?, int?, double?, double?, double?, double?, double?) · Drilling.Common/Interface/Serial/CConex_AGP.cs:549 |
| 481 | new ST_BET_STATUS | resolved | Drilling.Common.Interface.ST_BET_STATUS.ST_BET_STATUS(double, double, double, double, double, double, bool, bool, bool, bool, bool, Drilling.Common.Interface.EN_BET_ERROR, System.DateTimeOffset?, string) · Drilling.Common/Interface/Serial/CBeamExpander.cs:493 |
| 487 | new Dictionary<string, ST_MONITOR_MELSEC_VALUE> | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.ST_MONITOR_MELSEC_VALUE>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 475 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new( new ST_DEVICE_STATUS( [], [], new ST_LASER_STATUS(false, false, false, 0.0), new ST_ATTENUATOR_STATUS(0.0, 0.0, "IDLE", false), new ST_BET_STATUS(0.0, 0.0, 0.0, 0.0, 0.0, 0.0, false, false, false, false, false), ST_… |
| 476 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_DEVICE_STATUS( [], [], new ST_LASER_STATUS(false, false, false, 0.0), new ST_ATTENUATOR_STATUS(0.0, 0.0, "IDLE", false), new ST_BET_STATUS(0.0, 0.0, 0.0, 0.0, 0.0, 0.0, false, false, false, false, false), ST_POWER… |
| 479 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_LASER_STATUS(false, false, false, 0.0) |
| 480 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_ATTENUATOR_STATUS(0.0, 0.0, "IDLE", false) |
| 481 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_BET_STATUS(0.0, 0.0, 0.0, 0.0, 0.0, 0.0, false, false, false, false, false) |
| 485 | assignment | 값을 대상에 대입합니다: LastError = EN_TALON_ERROR.Error |
| 485 | assignment | 값을 대상에 대입합니다: StatusMessage = "사용 헤드 없음" |
| 487 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, ST_MONITOR_MELSEC_VALUE>(StringComparer.OrdinalIgnoreCase) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Empty` · L475–475

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:475–475](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L475-L475)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT.Empty.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:17762:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
