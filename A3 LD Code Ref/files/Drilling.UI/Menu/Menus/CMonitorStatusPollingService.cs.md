# Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 9864b096b93ac57652014d5b64393d6f3bd50097 |
| 원본 SHA256 | df2f56699fefbfcb893d0658024a8ba05def8db9c2051e06bc7b5b724e6bc8f0 |
| 파일 분류 | code |
| 원본 크기/행 | 18,824 bytes / 488 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../../diagrams/files/5d56a3eab67f2b82eab4.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CMonitorStatusPollingService | ClassDeclaration | 9–457 | CMonitorStatusPollingService: CtrlThread |
| ST_MONITOR_POLLING_CONTEXT | RecordDeclaration | 459–462 | ST_MONITOR_POLLING_CONTEXT |
| ST_MONITOR_STATUS_SNAPSHOT | RecordDeclaration | 464–486 | ST_MONITOR_STATUS_SNAPSHOT |
| ST_MONITOR_MELSEC_VALUE | RecordDeclaration | 488–488 | ST_MONITOR_MELSEC_VALUE |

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
| _isActive | FieldDeclaration | L19–19 | bool Drilling.UI.Menu.Menus.CMonitorStatusPollingService._isActive |
| _motorPollLock | FieldDeclaration | L20–20 | System.Threading.SemaphoreSlim Drilling.UI.Menu.Menus.CMonitorStatusPollingService._motorPollLock |
| _context | FieldDeclaration | L21–21 | Drilling.UI.Menu.Menus.ST_MONITOR_POLLING_CONTEXT Drilling.UI.Menu.Menus.CMonitorStatusPollingService._context |
| _snapshot | FieldDeclaration | L22–22 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT Drilling.UI.Menu.Menus.CMonitorStatusPollingService._snapshot |
| _lastCommunicationPoll | FieldDeclaration | L23–23 | System.DateTimeOffset Drilling.UI.Menu.Menus.CMonitorStatusPollingService._lastCommunicationPoll |
| _lastSuccessfulMotorPollTimestamp | FieldDeclaration | L24–24 | long? Drilling.UI.Menu.Menus.CMonitorStatusPollingService._lastSuccessfulMotorPollTimestamp |
| _lastLaserPoll | FieldDeclaration | L25–25 | System.DateTimeOffset Drilling.UI.Menu.Menus.CMonitorStatusPollingService._lastLaserPoll |
| _lastAttenuatorPoll | FieldDeclaration | L26–26 | System.DateTimeOffset Drilling.UI.Menu.Menus.CMonitorStatusPollingService._lastAttenuatorPoll |
| _lastBetPoll | FieldDeclaration | L27–27 | System.DateTimeOffset Drilling.UI.Menu.Menus.CMonitorStatusPollingService._lastBetPoll |
| _lastPowerMeterPoll | FieldDeclaration | L28–28 | System.DateTimeOffset Drilling.UI.Menu.Menus.CMonitorStatusPollingService._lastPowerMeterPoll |
| _lastPicoMotorPoll | FieldDeclaration | L29–29 | System.DateTimeOffset Drilling.UI.Menu.Menus.CMonitorStatusPollingService._lastPicoMotorPoll |
| _communicationPollRunning | FieldDeclaration | L30–30 | int Drilling.UI.Menu.Menus.CMonitorStatusPollingService._communicationPollRunning |
| _activeDevicePollRunning | FieldDeclaration | L31–31 | int Drilling.UI.Menu.Menus.CMonitorStatusPollingService._activeDevicePollRunning |
| Start | MethodDeclaration | L32–35 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.Start() |
| UpdateContext | MethodDeclaration | L37–44 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.UpdateContext(string, int, int, int, string) |
| SetActive | MethodDeclaration | L46–52 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.SetActive(bool) |
| GetSnapshot | MethodDeclaration | L54–60 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT Drilling.UI.Menu.Menus.CMonitorStatusPollingService.GetSnapshot() |
| RefreshMelsecNow | MethodDeclaration | L62–62 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.RefreshMelsecNow() |
| RefreshMotorNowAsync | MethodDeclaration | L64–65 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMonitorStatusPollingService.RefreshMotorNowAsync(System.Threading.CancellationToken) |
| Run | MethodDeclaration | L67–70 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.Run() |
| PollDue | MethodDeclaration | L72–135 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollDue(System.Threading.CancellationToken) |
| PollLaserCallback | LocalFunctionStatement | L81–84 | void PollLaserCallback(System.Threading.CancellationToken) |
| PollAttenuatorCallback | LocalFunctionStatement | L86–89 | void PollAttenuatorCallback(System.Threading.CancellationToken) |
| PollBetCallback | LocalFunctionStatement | L91–94 | void PollBetCallback(System.Threading.CancellationToken) |
| PollMelsecCallback | LocalFunctionStatement | L96–99 | void PollMelsecCallback(System.Threading.CancellationToken) |
| TryPoll | MethodDeclaration | L137–146 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.TryPoll(System.Action<System.Threading.CancellationToken>, System.Threading.CancellationToken) |
| PollCommunication | MethodDeclaration | L148–160 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollCommunication(System.Threading.CancellationToken) |
| SelectValue | LocalFunctionStatement | L151–157 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT SelectValue(Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT) |
| PollMotorWhenDue | MethodDeclaration | L162–165 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollMotorWhenDue(System.Threading.CancellationToken) |
| PollMotorSerialized | MethodDeclaration | L167–184 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollMotorSerialized(bool, System.Threading.CancellationToken) |
| PollMotorCore | MethodDeclaration | L186–201 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollMotorCore(System.Threading.CancellationToken) |
| SelectValue | LocalFunctionStatement | L189–198 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT SelectValue(Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT) |
| PollLaser | MethodDeclaration | L203–222 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollLaser(int, System.Threading.CancellationToken) |
| SelectValue | LocalFunctionStatement | L209–219 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT SelectValue(Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT) |
| PollAttenuator | MethodDeclaration | L224–239 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollAttenuator(int, System.Threading.CancellationToken) |
| SelectValue | LocalFunctionStatement | L227–236 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT SelectValue(Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT) |
| PollBet | MethodDeclaration | L241–258 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollBet(int, System.Threading.CancellationToken) |
| SelectValue | LocalFunctionStatement | L246–255 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT SelectValue(Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT) |
| PollPowerMeter | MethodDeclaration | L260–275 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollPowerMeter(System.Threading.CancellationToken) |
| SelectValue | LocalFunctionStatement | L263–272 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT SelectValue(Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT) |
| PollPicoMotor | MethodDeclaration | L277–289 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollPicoMotor(System.Threading.CancellationToken) |
| SelectValue | LocalFunctionStatement | L280–286 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT SelectValue(Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT) |
| PollMelsec | MethodDeclaration | L291–323 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollMelsec(string, System.Threading.CancellationToken) |
| CreateMelsecPollingRows | MethodDeclaration | L325–348 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_MELSEC_MAP_DATA> Drilling.UI.Menu.Menus.CMonitorStatusPollingService.CreateMelsecPollingRows(System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_MELSEC_MAP_DATA>, string) |
| FormatMelsecValue | MethodDeclaration | L350–361 | string Drilling.UI.Menu.Menus.CMonitorStatusPollingService.FormatMelsecValue(Drilling.Common.Interface.ST_MELSEC_MAP_DATA, object?) |
| GetContext | MethodDeclaration | L363–369 | Drilling.UI.Menu.Menus.ST_MONITOR_POLLING_CONTEXT Drilling.UI.Menu.Menus.CMonitorStatusPollingService.GetContext() |
| SchedulePoll | MethodDeclaration | L371–398 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.SchedulePoll(System.Action<System.Threading.CancellationToken>, bool) |
| IsActive | MethodDeclaration | L400–406 | bool Drilling.UI.Menu.Menus.CMonitorStatusPollingService.IsActive() |
| GetMotorInterval | MethodDeclaration | L408–411 | System.TimeSpan Drilling.UI.Menu.Menus.CMonitorStatusPollingService.GetMotorInterval() |
| GetPowerMeterInterval | MethodDeclaration | L413–417 | System.TimeSpan Drilling.UI.Menu.Menus.CMonitorStatusPollingService.GetPowerMeterInterval() |
| UpdateSnapshot | MethodDeclaration | L419–425 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.UpdateSnapshot(System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT, Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT>) |
| IsDue | MethodDeclaration | L427–436 | bool Drilling.UI.Menu.Menus.CMonitorStatusPollingService.IsDue(ref System.DateTimeOffset, System.DateTimeOffset, System.TimeSpan) |
| NormalizeTab | MethodDeclaration | L438–451 | string Drilling.UI.Menu.Menus.CMonitorStatusPollingService.NormalizeTab(string) |
| NormalizeMelsecGroup | MethodDeclaration | L453–456 | string Drilling.UI.Menu.Menus.CMonitorStatusPollingService.NormalizeMelsecGroup(string) |
| Default | PropertyDeclaration | L461–461 | Drilling.UI.Menu.Menus.ST_MONITOR_POLLING_CONTEXT Drilling.UI.Menu.Menus.ST_MONITOR_POLLING_CONTEXT.Default |
| get_Default | GetAccessorDeclaration | L461–461 | Drilling.UI.Menu.Menus.ST_MONITOR_POLLING_CONTEXT Drilling.UI.Menu.Menus.ST_MONITOR_POLLING_CONTEXT.Default.get |
| Empty | PropertyDeclaration | L472–485 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT.Empty |
| get_Empty | GetAccessorDeclaration | L472–472 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT.Empty.get |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `HeadCount` · L11–11

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:11–11](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L11-L11)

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

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:12–12](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L12-L12)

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

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L13-L13)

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

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L14-L14)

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

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L15-L15)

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

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L16-L16)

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

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L17-L17)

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

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L18-L18)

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

### FieldDeclaration `_isActive` · L19–19

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CMonitorStatusPollingService._isActive |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_motorPollLock` · L20–20

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L20-L20)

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
| 20 | new | resolved | System.Threading.SemaphoreSlim.SemaphoreSlim(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1, 1) |
| 20 | variable-initializer | 변수의 초기값을 지정합니다: _motorPollLock = new(1, 1) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_context` · L21–21

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L21-L21)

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
| 21 | variable-initializer | 변수의 초기값을 지정합니다: _context = ST_MONITOR_POLLING_CONTEXT.Default |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_snapshot` · L22–22

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:22–22](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L22-L22)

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
| 22 | variable-initializer | 변수의 초기값을 지정합니다: _snapshot = ST_MONITOR_STATUS_SNAPSHOT.Empty |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lastCommunicationPoll` · L23–23

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L23-L23)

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
| 23 | variable-initializer | 변수의 초기값을 지정합니다: _lastCommunicationPoll = DateTimeOffset.MinValue |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lastSuccessfulMotorPollTimestamp` · L24–24

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L24-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long? Drilling.UI.Menu.Menus.CMonitorStatusPollingService._lastSuccessfulMotorPollTimestamp |
| 접근/수식자 | Private / private |
| 반환/값 타입 | long? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lastLaserPoll` · L25–25

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L25-L25)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.DateTimeOffset Drilling.UI.Menu.Menus.CMonitorStatusPollingService._lastLaserPoll |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.DateTimeOffset |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 25 | variable-initializer | 변수의 초기값을 지정합니다: _lastLaserPoll = DateTimeOffset.MinValue |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lastAttenuatorPoll` · L26–26

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L26-L26)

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

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:27–27](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L27-L27)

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

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:28–28](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L28-L28)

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

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:29–29](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L29-L29)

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

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L30-L30)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Menu.Menus.CMonitorStatusPollingService._communicationPollRunning |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_activeDevicePollRunning` · L31–31

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L31-L31)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Menu.Menus.CMonitorStatusPollingService._activeDevicePollRunning |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Start` · L32–35

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:32–35](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L32-L35)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.Start() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:792–792](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L792-L792) | _statusPollingService.Start | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:960–960](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L960-L960) | _statusPollingService.Start | False |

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

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:37–44](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L37-L44)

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
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:1228–1228](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L1228-L1228) | _statusPollingService.UpdateContext | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 39 | new ST_MONITOR_POLLING_CONTEXT | resolved | Drilling.UI.Menu.Menus.ST_MONITOR_POLLING_CONTEXT.ST_MONITOR_POLLING_CONTEXT(string, int, int, int, string) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:459 |
| 39 | NormalizeTab | resolved | string Drilling.UI.Menu.Menus.CMonitorStatusPollingService.NormalizeTab(string) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:438 |
| 39 | Math.Clamp | resolved | int System.Math.Clamp(int, int, int) |
| 39 | Math.Clamp | resolved | int System.Math.Clamp(int, int, int) |
| 39 | Math.Clamp | resolved | int System.Math.Clamp(int, int, int) |
| 39 | NormalizeMelsecGroup | resolved | string Drilling.UI.Menu.Menus.CMonitorStatusPollingService.NormalizeMelsecGroup(string) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:453 |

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

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:46–52](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L46-L52)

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
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:766–766](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L766-L766) | _statusPollingService.SetActive | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:2737–2737](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L2737-L2737) | _statusPollingService.SetActive | False |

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

### MethodDeclaration `GetSnapshot` · L54–60

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:54–60](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L54-L60)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT Drilling.UI.Menu.Menus.CMonitorStatusPollingService.GetSnapshot() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:793–793](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L793-L793) | _statusPollingService.GetSnapshot | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:961–961](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L961-L961) | _statusPollingService.GetSnapshot | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:3225–3225](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L3225-L3225) | _statusPollingService.GetSnapshot | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:6033–6033](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L6033-L6033) | _statusPollingService.GetSnapshot | False |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:415–415](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L415-L415) | GetSnapshot | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 56 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_snapshotLock) |
| 58 | return | 호출자에게 값 또는 제어를 반환합니다: return _snapshot; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetSnapshot"]
 N0["L56 lock"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshMelsecNow` · L62–62

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L62-L62)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.RefreshMelsecNow() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:3062–3062](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L3062-L3062) | _statusPollingService.RefreshMelsecNow | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:3224–3224](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L3224-L3224) | _statusPollingService.RefreshMelsecNow | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 62 | PollMelsec | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollMelsec(string, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:291 |
| 62 | GetContext | resolved | Drilling.UI.Menu.Menus.ST_MONITOR_POLLING_CONTEXT Drilling.UI.Menu.Menus.CMonitorStatusPollingService.GetContext() · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:363 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PollMelsec(GetContext().MelsecGroup, CancellationToken.None) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetContext() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshMotorNowAsync` · L64–65

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:64–65](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L64-L65)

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
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:1427–1427](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L1427-L1427) | _statusPollingService.RefreshMotorNowAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 65 | Task.Run | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Run(System.Action, System.Threading.CancellationToken) |
| 65 | PollMotorSerialized | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollMotorSerialized(bool, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:167 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => PollMotorSerialized(true, cancellationToken), cancellationToken) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PollMotorSerialized(true, cancellationToken) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Run` · L67–70

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:67–70](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L67-L70)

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
| 69 | PollDue | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollDue(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:72 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PollDue(CancellationToken.None) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PollDue` · L72–135

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:72–135](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L72-L135)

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
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:69–69](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L69-L69) | PollDue | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 74 | IsActive | resolved | bool Drilling.UI.Menu.Menus.CMonitorStatusPollingService.IsActive() · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:400 |
| 79 | GetContext | resolved | Drilling.UI.Menu.Menus.ST_MONITOR_POLLING_CONTEXT Drilling.UI.Menu.Menus.CMonitorStatusPollingService.GetContext() · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:363 |
| 101 | IsDue | resolved | bool Drilling.UI.Menu.Menus.CMonitorStatusPollingService.IsDue(ref System.DateTimeOffset, System.DateTimeOffset, System.TimeSpan) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:427 |
| 103 | SchedulePoll | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.SchedulePoll(System.Action<System.Threading.CancellationToken>, bool) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:371 |
| 109 | SchedulePoll | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.SchedulePoll(System.Action<System.Threading.CancellationToken>, bool) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:371 |
| 111 | IsDue | resolved | bool Drilling.UI.Menu.Menus.CMonitorStatusPollingService.IsDue(ref System.DateTimeOffset, System.DateTimeOffset, System.TimeSpan) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:427 |
| 112 | SchedulePoll | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.SchedulePoll(System.Action<System.Threading.CancellationToken>, bool) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:371 |
| 114 | IsDue | resolved | bool Drilling.UI.Menu.Menus.CMonitorStatusPollingService.IsDue(ref System.DateTimeOffset, System.DateTimeOffset, System.TimeSpan) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:427 |
| 115 | SchedulePoll | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.SchedulePoll(System.Action<System.Threading.CancellationToken>, bool) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:371 |
| 117 | IsDue | resolved | bool Drilling.UI.Menu.Menus.CMonitorStatusPollingService.IsDue(ref System.DateTimeOffset, System.DateTimeOffset, System.TimeSpan) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:427 |
| 118 | SchedulePoll | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.SchedulePoll(System.Action<System.Threading.CancellationToken>, bool) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:371 |
| 120 | IsDue | resolved | bool Drilling.UI.Menu.Menus.CMonitorStatusPollingService.IsDue(ref System.DateTimeOffset, System.DateTimeOffset, System.TimeSpan) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:427 |
| 120 | GetPowerMeterInterval | resolved | System.TimeSpan Drilling.UI.Menu.Menus.CMonitorStatusPollingService.GetPowerMeterInterval() · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:413 |
| 123 | IsDue | resolved | bool Drilling.UI.Menu.Menus.CMonitorStatusPollingService.IsDue(ref System.DateTimeOffset, System.DateTimeOffset, System.TimeSpan) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:427 |
| 124 | SchedulePoll | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.SchedulePoll(System.Action<System.Threading.CancellationToken>, bool) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:371 |
| 127 | SchedulePoll | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.SchedulePoll(System.Action<System.Threading.CancellationToken>, bool) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:371 |
| 131 | IsDue | resolved | bool Drilling.UI.Menu.Menus.CMonitorStatusPollingService.IsDue(ref System.DateTimeOffset, System.DateTimeOffset, System.TimeSpan) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:427 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsActive() |
| 74 | if | 조건에 따라 분기합니다: if (!IsActive()) |
| 76 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetContext() |
| 79 | local-declaration | 지역 변수를 선언합니다: var context = GetContext(); |
| 79 | variable-initializer | 변수의 초기값을 지정합니다: context = GetContext() |
| 80 | local-declaration | 지역 변수를 선언합니다: var now = DateTimeOffset.Now; |
| 80 | variable-initializer | 변수의 초기값을 지정합니다: now = DateTimeOffset.Now |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsDue(ref _lastCommunicationPoll, now, CommunicationInterval) |
| 101 | if | 조건에 따라 분기합니다: if (IsDue(ref _lastCommunicationPoll, now, CommunicationInterval)) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SchedulePoll(PollCommunication, communicationPoll: true) |
| 106 | switch | 값에 따라 분기합니다: switch (context.SelectedTab) |
| 108 | case | 분기값/패턴의 구간입니다: case "XPS": |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SchedulePoll(PollMotorWhenDue, communicationPoll: false) |
| 110 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsDue(ref _lastLaserPoll, now, ActiveInterval) |
| 111 | case | 분기값/패턴의 구간입니다: case "LASER" when IsDue(ref _lastLaserPoll, now, ActiveInterval): |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SchedulePoll(PollLaserCallback, communicationPoll: false) |
| 113 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsDue(ref _lastAttenuatorPoll, now, ActiveInterval) |
| 114 | case | 분기값/패턴의 구간입니다: case "ATTENUATOR" when IsDue(ref _lastAttenuatorPoll, now, ActiveInterval): |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SchedulePoll(PollAttenuatorCallback, communicationPoll: false) |
| 116 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsDue(ref _lastBetPoll, now, ActiveInterval) |
| 117 | case | 분기값/패턴의 구간입니다: case "BET" when IsDue(ref _lastBetPoll, now, ActiveInterval): |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SchedulePoll(PollBetCallback, communicationPoll: false) |
| 119 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsDue(ref _lastPowerMeterPoll, now, GetPowerMeterInterval()) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetPowerMeterInterval() |
| 120 | case | 분기값/패턴의 구간입니다: case "POWER METER" when IsDue(ref _lastPowerMeterPoll, now, GetPowerMeterInterval()): |
| 122 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsDue(ref _lastPicoMotorPoll, now, ActiveInterval) |
| 123 | case | 분기값/패턴의 구간입니다: case "PICO MOTOR" when IsDue(ref _lastPicoMotorPoll, now, ActiveInterval): |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SchedulePoll(PollPicoMotor, communicationPoll: false) |
| 125 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 126 | case | 분기값/패턴의 구간입니다: case "MELSEC": |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SchedulePoll(PollMelsecCallback, communicationPoll: false) |
| 128 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsDue(ref _lastPowerMeterPoll, now, SlowSafetyInterval) |
| 131 | if | 조건에 따라 분기합니다: if (context.SelectedTab != "POWER METER" && IsDue(ref _lastPowerMeterPoll, now, SlowSafetyInterval)) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["PollDue"]
 N0["L74 if"]
 M -->|포함| N0
 N1["L101 if"]
 M -->|포함| N1
 N2["L106 switch"]
 M -->|포함| N2
 N3["L131 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `PollLaserCallback` · L81–84

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:81–84](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L81-L84)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void PollLaserCallback(System.Threading.CancellationToken) |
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
| 83 | PollLaser | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollLaser(int, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:203 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PollLaser(context.LaserNumber, token) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `PollAttenuatorCallback` · L86–89

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:86–89](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L86-L89)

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
| 88 | PollAttenuator | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollAttenuator(int, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:224 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PollAttenuator(context.AttenuatorNumber, token) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `PollBetCallback` · L91–94

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:91–94](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L91-L94)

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
| 93 | PollBet | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollBet(int, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:241 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PollBet(context.BetNumber, token) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `PollMelsecCallback` · L96–99

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:96–99](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L96-L99)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void PollMelsecCallback(System.Threading.CancellationToken) |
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
| 98 | PollMelsec | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollMelsec(string, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:291 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PollMelsec(context.MelsecGroup, token) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryPoll` · L137–146

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:137–146](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L137-L146)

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
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:384–384](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L384-L384) | TryPoll | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 141 | poll | resolved · 동적 구현 선택 가능 | void System.Action<System.Threading.CancellationToken>.Invoke(System.Threading.CancellationToken) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 139 | try | 예외 처리 범위입니다: try |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: poll(cancellationToken) |
| 143 | catch | 지정 예외를 처리합니다: catch (Exception exception) when (exception is not OperationCanceledException) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryPoll"]
 N0["L139 try"]
 M -->|포함| N0
 N1["L143 catch"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PollCommunication` · L148–160

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:148–160](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L148-L160)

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
| 150 | interfaceManager.GetCommunicationStatus | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_DEVICE_COMM_STATUS> Drilling.Common.Interface.CInterfaceManager.GetCommunicationStatus(System.Threading.CancellationToken) · Drilling.Common/Interface/CInterfaceManager.cs:567 |
| 159 | UpdateSnapshot | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.UpdateSnapshot(System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT, Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT>) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:419 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: interfaceManager.GetCommunicationStatus(cancellationToken) |
| 150 | local-declaration | 지역 변수를 선언합니다: var communication = interfaceManager.GetCommunicationStatus(cancellationToken); |
| 150 | variable-initializer | 변수의 초기값을 지정합니다: communication = interfaceManager.GetCommunicationStatus(cancellationToken) |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateSnapshot(SelectValue) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectValue` · L151–157

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:151–157](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L151-L157)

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
| 153 | return | 호출자에게 값 또는 제어를 반환합니다: return snapshot with { Communication = communication }; |
| 155 | assignment | 값을 대상에 대입합니다: Communication = communication |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PollMotorWhenDue` · L162–165

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:162–165](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L162-L165)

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
| 164 | PollMotorSerialized | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollMotorSerialized(bool, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:167 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PollMotorSerialized(false, cancellationToken) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PollMotorSerialized` · L167–184

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:167–184](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L167-L184)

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
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L65-L65) | PollMotorSerialized | False |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:164–164](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L164-L164) | PollMotorSerialized | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 169 | _motorPollLock.Wait | resolved | void System.Threading.SemaphoreSlim.Wait(System.Threading.CancellationToken) |
| 172 | Stopwatch.GetElapsedTime | resolved | System.TimeSpan System.Diagnostics.Stopwatch.GetElapsedTime(long) |
| 172 | GetMotorInterval | resolved | System.TimeSpan Drilling.UI.Menu.Menus.CMonitorStatusPollingService.GetMotorInterval() · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:408 |
| 177 | PollMotorCore | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollMotorCore(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:186 |
| 178 | Stopwatch.GetTimestamp | resolved | long System.Diagnostics.Stopwatch.GetTimestamp() |
| 182 | _motorPollLock.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _motorPollLock.Wait(cancellationToken) |
| 170 | try | 예외 처리 범위입니다: try |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetElapsedTime(lastSuccessfulPollTimestamp) |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetMotorInterval() |
| 172 | if | 조건에 따라 분기합니다: if (!force && _lastSuccessfulMotorPollTimestamp is long lastSuccessfulPollTimestamp && Stopwatch.GetElapsedTime(lastSuccessfulPollTimestamp) < GetMotorInterval()) |
| 174 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PollMotorCore(cancellationToken) |
| 178 | assignment | 값을 대상에 대입합니다: _lastSuccessfulMotorPollTimestamp = Stopwatch.GetTimestamp() |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetTimestamp() |
| 180 | finally | 종료 정리 구간입니다: finally |
| 182 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _motorPollLock.Release() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["PollMotorSerialized"]
 N0["L170 try"]
 M -->|포함| N0
 N1["L172 if"]
 N0 -->|포함| N1
 N2["L180 finally"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PollMotorCore` · L186–201

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:186–201](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L186-L201)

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
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:177–177](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L177-L177) | PollMotorCore | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 188 | motionManager.GetAxisStatus | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS> Drilling.Common.Motion.CMotionManager.GetAxisStatus(System.Threading.CancellationToken) · Drilling.Common/Motion/CMotionManager.cs:146 |
| 200 | UpdateSnapshot | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.UpdateSnapshot(System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT, Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT>) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:419 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: motionManager.GetAxisStatus(cancellationToken) |
| 188 | local-declaration | 지역 변수를 선언합니다: var motors = motionManager.GetAxisStatus(cancellationToken); |
| 188 | variable-initializer | 변수의 초기값을 지정합니다: motors = motionManager.GetAxisStatus(cancellationToken) |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateSnapshot(SelectValue) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectValue` · L189–198

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:189–198](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L189-L198)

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
| 191 | return | 호출자에게 값 또는 제어를 반환합니다: return snapshot with { DeviceStatus = snapshot.DeviceStatus with { Motors = motors } }; |
| 193 | assignment | 값을 대상에 대입합니다: DeviceStatus = snapshot.DeviceStatus with { Motors = motors } |
| 195 | assignment | 값을 대상에 대입합니다: Motors = motors |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PollLaser` · L203–222

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:203–222](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L203-L222)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollLaser(int, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| laserNumber | int | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:83–83](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L83-L83) | PollLaser | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 205 | interfaceManager.IsConnect | resolved | bool Drilling.Common.Interface.CInterfaceManager.IsConnect(Drilling.Common.Interface.EN_EQP_MODULE, int) · Drilling.Common/Interface/CInterfaceManager.cs:403 |
| 206 | interfaceManager.RefreshTalonLaserStatus | resolved | Drilling.Common.Interface.ST_TALON_STATUS Drilling.Common.Interface.CInterfaceManager.RefreshTalonLaserStatus(int, System.Threading.CancellationToken, bool) · Drilling.Common/Interface/CInterfaceManager.cs:1038 |
| 208 | new ST_LASER_STATUS | resolved | Drilling.Common.Interface.ST_LASER_STATUS.ST_LASER_STATUS(bool, bool, bool, double) · Drilling.Common/Interface/Serial/CTalonLaser.cs:367 |
| 221 | UpdateSnapshot | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.UpdateSnapshot(System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT, Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT>) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:419 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 205 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: interfaceManager.IsConnect(EN_EQP_MODULE.TalonLaser, laserNumber) |
| 205 | conditional-expression | 조건에 따라 결과식을 선택합니다: interfaceManager.IsConnect(EN_EQP_MODULE.TalonLaser, laserNumber) ? interfaceManager.RefreshTalonLaserStatus(laserNumber, cancellationToken, suppressCommandLog: true) : ST_TALON_STATUS.Empty with { StatusMessage = "OFFLINE", LastE |
| 205 | local-declaration | 지역 변수를 선언합니다: var talonStatus = interfaceManager.IsConnect(EN_EQP_MODULE.TalonLaser, laserNumber) ? interfaceManager.RefreshTalonLaserStatus(laserNumber, cancellationToken, suppressCommandLog: true) : ST_TALON_STATUS.Empty with { StatusMessage  |
| 205 | variable-initializer | 변수의 초기값을 지정합니다: talonStatus = interfaceManager.IsConnect(EN_EQP_MODULE.TalonLaser, laserNumber) ? interfaceManager.RefreshTalonLaserStatus(laserNumber, cancellationToken, suppressCommandLog: true) : ST_TALON_STATUS.Empty with { StatusMessage = "O |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: interfaceManager.RefreshTalonLaserStatus(laserNumber, cancellationToken, suppressCommandLog: true) |
| 207 | assignment | 값을 대상에 대입합니다: StatusMessage = "OFFLINE" |
| 207 | assignment | 값을 대상에 대입합니다: LastError = EN_TALON_ERROR.Timeout |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_LASER_STATUS(talonStatus.LaserOn, talonStatus.ShutterOpen, talonStatus.GateOpen, talonStatus.OutputPower) |
| 208 | local-declaration | 지역 변수를 선언합니다: var laserStatus = new ST_LASER_STATUS(talonStatus.LaserOn, talonStatus.ShutterOpen, talonStatus.GateOpen, talonStatus.OutputPower); |
| 208 | variable-initializer | 변수의 초기값을 지정합니다: laserStatus = new ST_LASER_STATUS(talonStatus.LaserOn, talonStatus.ShutterOpen, talonStatus.GateOpen, talonStatus.OutputPower) |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateSnapshot(SelectValue) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectValue` · L209–219

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:209–219](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L209-L219)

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
| 211 | return | 호출자에게 값 또는 제어를 반환합니다: return snapshot with { DeviceStatus = snapshot.DeviceStatus with { Laser = laserStatus }, TalonStatus = talonStatus }; |
| 213 | assignment | 값을 대상에 대입합니다: DeviceStatus = snapshot.DeviceStatus with { Laser = laserStatus } |
| 215 | assignment | 값을 대상에 대입합니다: Laser = laserStatus |
| 217 | assignment | 값을 대상에 대입합니다: TalonStatus = talonStatus |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PollAttenuator` · L224–239

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:224–239](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L224-L239)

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
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:88–88](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L88-L88) | PollAttenuator | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 226 | interfaceManager.GetAttenuatorStatus | resolved | Drilling.Common.Interface.ST_ATTENUATOR_STATUS Drilling.Common.Interface.CInterfaceManager.GetAttenuatorStatus(int, System.Threading.CancellationToken) · Drilling.Common/Interface/CInterfaceManager.cs:1079 |
| 238 | UpdateSnapshot | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.UpdateSnapshot(System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT, Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT>) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:419 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: interfaceManager.GetAttenuatorStatus(attenuatorNumber, cancellationToken) |
| 226 | local-declaration | 지역 변수를 선언합니다: var attenuator = interfaceManager.GetAttenuatorStatus(attenuatorNumber, cancellationToken); |
| 226 | variable-initializer | 변수의 초기값을 지정합니다: attenuator = interfaceManager.GetAttenuatorStatus(attenuatorNumber, cancellationToken) |
| 238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateSnapshot(SelectValue) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectValue` · L227–236

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:227–236](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L227-L236)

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
| 229 | return | 호출자에게 값 또는 제어를 반환합니다: return snapshot with { DeviceStatus = snapshot.DeviceStatus with { Attenuator = attenuator } }; |
| 231 | assignment | 값을 대상에 대입합니다: DeviceStatus = snapshot.DeviceStatus with { Attenuator = attenuator } |
| 233 | assignment | 값을 대상에 대입합니다: Attenuator = attenuator |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PollBet` · L241–258

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:241–258](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L241-L258)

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
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L93-L93) | PollBet | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 243 | interfaceManager.IsConnect | resolved | bool Drilling.Common.Interface.CInterfaceManager.IsConnect(Drilling.Common.Interface.EN_EQP_MODULE, int) · Drilling.Common/Interface/CInterfaceManager.cs:403 |
| 244 | interfaceManager.RefreshBETStatus | resolved | Drilling.Common.Interface.ST_BET_STATUS Drilling.Common.Interface.CInterfaceManager.RefreshBETStatus(int, System.Threading.CancellationToken, bool) · Drilling.Common/Interface/CInterfaceManager.cs:1428 |
| 245 | interfaceManager.GetCachedBetStatus | resolved | Drilling.Common.Interface.ST_BET_STATUS Drilling.Common.Interface.CInterfaceManager.GetCachedBetStatus(int) · Drilling.Common/Interface/CInterfaceManager.cs:2118 |
| 257 | UpdateSnapshot | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.UpdateSnapshot(System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT, Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT>) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:419 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 243 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: interfaceManager.IsConnect(EN_EQP_MODULE.Bet, betNumber) |
| 243 | conditional-expression | 조건에 따라 결과식을 선택합니다: interfaceManager.IsConnect(EN_EQP_MODULE.Bet, betNumber) ? interfaceManager.RefreshBETStatus(betNumber, cancellationToken, suppressCommandLog: true) : interfaceManager.GetCachedBetStatus(betNumber) with { CommOk = false, MagHomeCo |
| 243 | local-declaration | 지역 변수를 선언합니다: var bet = interfaceManager.IsConnect(EN_EQP_MODULE.Bet, betNumber) ? interfaceManager.RefreshBETStatus(betNumber, cancellationToken, suppressCommandLog: true) : interfaceManager.GetCachedBetStatus(betNumber) with { CommOk = false, |
| 243 | variable-initializer | 변수의 초기값을 지정합니다: bet = interfaceManager.IsConnect(EN_EQP_MODULE.Bet, betNumber) ? interfaceManager.RefreshBETStatus(betNumber, cancellationToken, suppressCommandLog: true) : interfaceManager.GetCachedBetStatus(betNumber) with { CommOk = false, Mag |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: interfaceManager.RefreshBETStatus(betNumber, cancellationToken, suppressCommandLog: true) |
| 245 | assignment | 값을 대상에 대입합니다: CommOk = false |
| 245 | assignment | 값을 대상에 대입합니다: MagHomeCompleted = false |
| 245 | assignment | 값을 대상에 대입합니다: DivHomeCompleted = false |
| 245 | assignment | 값을 대상에 대입합니다: LastError = EN_BET_ERROR.Timeout |
| 245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: interfaceManager.GetCachedBetStatus(betNumber) |
| 257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateSnapshot(SelectValue) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectValue` · L246–255

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:246–255](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L246-L255)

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
| 248 | return | 호출자에게 값 또는 제어를 반환합니다: return snapshot with { DeviceStatus = snapshot.DeviceStatus with { Bet = bet } }; |
| 250 | assignment | 값을 대상에 대입합니다: DeviceStatus = snapshot.DeviceStatus with { Bet = bet } |
| 252 | assignment | 값을 대상에 대입합니다: Bet = bet |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PollPowerMeter` · L260–275

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:260–275](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L260-L275)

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
| 262 | interfaceManager.GetPowerMeterStatus | resolved | Drilling.Common.Managers.ST_POWER_METER_STATUS Drilling.Common.Interface.CInterfaceManager.GetPowerMeterStatus(System.Threading.CancellationToken) · Drilling.Common/Interface/CInterfaceManager.cs:1460 |
| 274 | UpdateSnapshot | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.UpdateSnapshot(System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT, Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT>) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:419 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 262 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: interfaceManager.GetPowerMeterStatus(cancellationToken) |
| 262 | local-declaration | 지역 변수를 선언합니다: var powerMeter = interfaceManager.GetPowerMeterStatus(cancellationToken); |
| 262 | variable-initializer | 변수의 초기값을 지정합니다: powerMeter = interfaceManager.GetPowerMeterStatus(cancellationToken) |
| 274 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateSnapshot(SelectValue) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectValue` · L263–272

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:263–272](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L263-L272)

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
| 265 | return | 호출자에게 값 또는 제어를 반환합니다: return snapshot with { DeviceStatus = snapshot.DeviceStatus with { PowerMeter = powerMeter } }; |
| 267 | assignment | 값을 대상에 대입합니다: DeviceStatus = snapshot.DeviceStatus with { PowerMeter = powerMeter } |
| 269 | assignment | 값을 대상에 대입합니다: PowerMeter = powerMeter |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PollPicoMotor` · L277–289

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:277–289](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L277-L289)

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
| 279 | interfaceManager.GetPicoMotorStatus | resolved | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS Drilling.Common.Interface.CInterfaceManager.GetPicoMotorStatus(System.Threading.CancellationToken) · Drilling.Common/Interface/CInterfaceManager.cs:1554 |
| 288 | UpdateSnapshot | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.UpdateSnapshot(System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT, Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT>) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:419 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 279 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: interfaceManager.GetPicoMotorStatus(cancellationToken) |
| 279 | local-declaration | 지역 변수를 선언합니다: var picoMotor = interfaceManager.GetPicoMotorStatus(cancellationToken); |
| 279 | variable-initializer | 변수의 초기값을 지정합니다: picoMotor = interfaceManager.GetPicoMotorStatus(cancellationToken) |
| 288 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateSnapshot(SelectValue) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectValue` · L280–286

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:280–286](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L280-L286)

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
| 282 | return | 호출자에게 값 또는 제어를 반환합니다: return snapshot with { PicoMotorStatus = picoMotor }; |
| 284 | assignment | 값을 대상에 대입합니다: PicoMotorStatus = picoMotor |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PollMelsec` · L291–323

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:291–323](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L291-L323)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.PollMelsec(string, System.Threading.CancellationToken) |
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
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L62-L62) | PollMelsec | False |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:98–98](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L98-L98) | PollMelsec | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 293 | interfaceManager.Melsec.GetCachedSnapshot | resolved | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Interface.ST_MELSEC_CACHED_VALUE> Drilling.Common.Interface.CMelsec.GetCachedSnapshot(out System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_MELSEC_MAP_DATA>) · Drilling.Common/Interface/Melsec/CMelsec.cs:2539 |
| 294 | new Dictionary<string, ST_MONITOR_MELSEC_VALUE> | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.ST_MONITOR_MELSEC_VALUE>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 295 | CreateMelsecPollingRows | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_MELSEC_MAP_DATA> Drilling.UI.Menu.Menus.CMonitorStatusPollingService.CreateMelsecPollingRows(System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_MELSEC_MAP_DATA>, string) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:325 |
| 297 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 303 | cachedValues.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Interface.ST_MELSEC_CACHED_VALUE>.TryGetValue(string, out Drilling.Common.Interface.ST_MELSEC_CACHED_VALUE) |
| 305 | new ST_MONITOR_MELSEC_VALUE | resolved | Drilling.UI.Menu.Menus.ST_MONITOR_MELSEC_VALUE.ST_MONITOR_MELSEC_VALUE(string, string, string, string, System.DateTimeOffset?) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:488 |
| 309 | cached.State.ToString().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 309 | cached.State.ToString | resolved · 동적 구현 선택 가능 | string System.Enum.ToString() |
| 310 | FormatMelsecValue | resolved | string Drilling.UI.Menu.Menus.CMonitorStatusPollingService.FormatMelsecValue(Drilling.Common.Interface.ST_MELSEC_MAP_DATA, object?) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:350 |
| 312 | CMelsecCachePresentation.Describe | resolved | string Drilling.UI.Menu.Menus.CMelsecCachePresentation.Describe(Drilling.Common.Interface.ST_MELSEC_CACHED_VALUE) · Drilling.UI/Menu/Menus/CMenuMonitor.cs:6988 |
| 319 | new ST_MONITOR_MELSEC_VALUE | resolved | Drilling.UI.Menu.Menus.ST_MONITOR_MELSEC_VALUE.ST_MONITOR_MELSEC_VALUE(string, string, string, string, System.DateTimeOffset?) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:488 |
| 322 | UpdateSnapshot | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.UpdateSnapshot(System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT, Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT>) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:419 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: interfaceManager.Melsec.GetCachedSnapshot(out var mapRows) |
| 293 | local-declaration | 지역 변수를 선언합니다: var cachedValues = interfaceManager.Melsec.GetCachedSnapshot(out var mapRows); |
| 293 | variable-initializer | 변수의 초기값을 지정합니다: cachedValues = interfaceManager.Melsec.GetCachedSnapshot(out var mapRows) |
| 294 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, ST_MONITOR_MELSEC_VALUE>(StringComparer.OrdinalIgnoreCase) |
| 294 | local-declaration | 지역 변수를 선언합니다: var values = new Dictionary<string, ST_MONITOR_MELSEC_VALUE>(StringComparer.OrdinalIgnoreCase); |
| 294 | variable-initializer | 변수의 초기값을 지정합니다: values = new Dictionary<string, ST_MONITOR_MELSEC_VALUE>(StringComparer.OrdinalIgnoreCase) |
| 295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateMelsecPollingRows(mapRows, selectedGroup) |
| 295 | foreach | 컬렉션 요소를 순회합니다: foreach (var row in CreateMelsecPollingRows(mapRows, selectedGroup)) |
| 297 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 298 | if | 조건에 따라 분기합니다: if (row.Access == EN_MELSEC_ACCESS.Write) |
| 300 | continue | 다음 반복으로 진행합니다: continue; |
| 303 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cachedValues.TryGetValue(row.Id, out var cached) |
| 303 | if | 조건에 따라 분기합니다: if (!row.Use &#124;&#124; !cachedValues.TryGetValue(row.Id, out var cached)) |
| 305 | assignment | 값을 대상에 대입합니다: values[row.Id] = new ST_MONITOR_MELSEC_VALUE(row.Id, "-", row.Use ? "WAIT" : "DISABLED", row.Description, null) |
| 305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MONITOR_MELSEC_VALUE(row.Id, "-", row.Use ? "WAIT" : "DISABLED", row.Description, null) |
| 305 | conditional-expression | 조건에 따라 결과식을 선택합니다: row.Use ? "WAIT" : "DISABLED" |
| 306 | continue | 다음 반복으로 진행합니다: continue; |
| 309 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cached.State.ToString().ToUpperInvariant() |
| 309 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cached.State.ToString() |
| 309 | conditional-expression | 조건에 따라 결과식을 선택합니다: cached.IsValid ? "OK" : cached.State.ToString().ToUpperInvariant() |
| 309 | local-declaration | 지역 변수를 선언합니다: var state = cached.IsValid ? "OK" : cached.State.ToString().ToUpperInvariant(); |
| 309 | variable-initializer | 변수의 초기값을 지정합니다: state = cached.IsValid ? "OK" : cached.State.ToString().ToUpperInvariant() |
| 310 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatMelsecValue(row, cached.Value) |
| 310 | conditional-expression | 조건에 따라 결과식을 선택합니다: cached.IsValid ? FormatMelsecValue(row, cached.Value) : cached.State == EN_MELSEC_CACHE_STATE.Pending ? "-" : "ERR" |
| 310 | local-declaration | 지역 변수를 선언합니다: var value = cached.IsValid ? FormatMelsecValue(row, cached.Value) : cached.State == EN_MELSEC_CACHE_STATE.Pending ? "-" : "ERR"; |
| 310 | variable-initializer | 변수의 초기값을 지정합니다: value = cached.IsValid ? FormatMelsecValue(row, cached.Value) : cached.State == EN_MELSEC_CACHE_STATE.Pending ? "-" : "ERR" |
| 311 | conditional-expression | 조건에 따라 결과식을 선택합니다: cached.State == EN_MELSEC_CACHE_STATE.Pending ? "-" : "ERR" |
| 312 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CMelsecCachePresentation.Describe(cached) |
| 312 | local-declaration | 지역 변수를 선언합니다: var message = CMelsecCachePresentation.Describe(cached); |
| 312 | variable-initializer | 변수의 초기값을 지정합니다: message = CMelsecCachePresentation.Describe(cached) |
| 313 | if | 조건에 따라 분기합니다: if (cached.IsValid && value == "ERR" && row.DataType != EN_MELSEC_DATA_TYPE.String) |
| 315 | assignment | 값을 대상에 대입합니다: state = "ERROR" |
| 316 | assignment | 값을 대상에 대입합니다: message = $"{row.Id} has invalid {row.DataType} feedback. {message}" |
| 319 | assignment | 값을 대상에 대입합니다: values[row.Id] = new ST_MONITOR_MELSEC_VALUE(row.Id, value, state, message, cached.UpdatedAt) |
| 319 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MONITOR_MELSEC_VALUE(row.Id, value, state, message, cached.UpdatedAt) |
| 322 | assignment | 값을 대상에 대입합니다: MelsecValues = values |
| 322 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateSnapshot(snapshot => snapshot with { MelsecValues = values }) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["PollMelsec"]
 N0["L295 foreach"]
 M -->|포함| N0
 N1["L298 if"]
 N0 -->|포함| N1
 N2["L303 if"]
 N0 -->|포함| N2
 N3["L313 if"]
 N0 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateMelsecPollingRows` · L325–348

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:325–348](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L325-L348)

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
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:295–295](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L295-L295) | CreateMelsecPollingRows | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 327 | selectedGroup.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 332 | new Dictionary<string, ST_MELSEC_MAP_DATA> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Interface.ST_MELSEC_MAP_DATA>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 333 | mapRows.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_MELSEC_MAP_DATA> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_MELSEC_MAP_DATA>.Where<Drilling.Common.Interface.ST_MELSEC_MAP_DATA>(System.Func<Drilling.Common.Interface.ST_MELSEC_MAP_DATA, bool>) |
| 333 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 333 | row.Group.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 340 | row.Id.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 341 | row.Id.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 343 | rows.TryAdd | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Interface.ST_MELSEC_MAP_DATA>.TryAdd(string, Drilling.Common.Interface.ST_MELSEC_MAP_DATA) |
| 347 | rows.Values.ToArray | resolved | Drilling.Common.Interface.ST_MELSEC_MAP_DATA[] System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_MELSEC_MAP_DATA>.ToArray<Drilling.Common.Interface.ST_MELSEC_MAP_DATA>() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 327 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedGroup.Equals("ALL", StringComparison.OrdinalIgnoreCase) |
| 327 | if | 조건에 따라 분기합니다: if (selectedGroup.Equals("ALL", StringComparison.OrdinalIgnoreCase)) |
| 329 | return | 호출자에게 값 또는 제어를 반환합니다: return mapRows; |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, ST_MELSEC_MAP_DATA>(StringComparer.OrdinalIgnoreCase) |
| 332 | local-declaration | 지역 변수를 선언합니다: var rows = new Dictionary<string, ST_MELSEC_MAP_DATA>(StringComparer.OrdinalIgnoreCase); |
| 332 | variable-initializer | 변수의 초기값을 지정합니다: rows = new Dictionary<string, ST_MELSEC_MAP_DATA>(StringComparer.OrdinalIgnoreCase) |
| 333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: mapRows.Where(row => string.IsNullOrWhiteSpace(selectedGroup) &#124;&#124; row.Group.Equals(selectedGroup, StringComparison.OrdinalIgnoreCase)) |
| 333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(selectedGroup) |
| 333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.Group.Equals(selectedGroup, StringComparison.OrdinalIgnoreCase) |
| 333 | foreach | 컬렉션 요소를 순회합니다: foreach (var row in mapRows.Where(row => string.IsNullOrWhiteSpace(selectedGroup) &#124;&#124; row.Group.Equals(selectedGroup, StringComparison.OrdinalIgnoreCase))) |
| 335 | assignment | 값을 대상에 대입합니다: rows[row.Id] = row |
| 338 | foreach | 컬렉션 요소를 순회합니다: foreach (var row in mapRows) |
| 340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.Id.StartsWith("IF_", StringComparison.OrdinalIgnoreCase) |
| 340 | if | 조건에 따라 분기합니다: if (row.Id.StartsWith("IF_", StringComparison.OrdinalIgnoreCase) &#124;&#124; row.Id.StartsWith("HANDSHAKE_", StringComparison.OrdinalIgnoreCase)) |
| 341 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.Id.StartsWith("HANDSHAKE_", StringComparison.OrdinalIgnoreCase) |
| 343 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.TryAdd(row.Id, row) |
| 347 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Values.ToArray() |
| 347 | return | 호출자에게 값 또는 제어를 반환합니다: return rows.Values.ToArray(); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CreateMelsecPollingRows"]
 N0["L327 if"]
 M -->|포함| N0
 N1["L333 foreach"]
 M -->|포함| N1
 N2["L338 foreach"]
 M -->|포함| N2
 N3["L340 if"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FormatMelsecValue` · L350–361

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:350–361](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L350-L361)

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
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:310–310](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L310-L310) | FormatMelsecValue | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 355 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 355 | CMelsecCachePresentation.NumericValue | resolved | double Drilling.UI.Menu.Menus.CMelsecCachePresentation.NumericValue(object?) · Drilling.UI/Menu/Menus/CMenuMonitor.cs:6977 |
| 356 | CMelsecCachePresentation.NumericValue(value).ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 356 | CMelsecCachePresentation.NumericValue | resolved | double Drilling.UI.Menu.Menus.CMelsecCachePresentation.NumericValue(object?) · Drilling.UI/Menu/Menus/CMenuMonitor.cs:6977 |
| 357 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 357 | number.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 352 | return | 호출자에게 값 또는 제어를 반환합니다: return row.DataType switch { EN_MELSEC_DATA_TYPE.Bit when value is bool bit => bit ? "ON" : "OFF", EN_MELSEC_DATA_TYPE.Word or EN_MELSEC_DATA_TYPE.DWord when double.IsFinite(CMelsecCachePresentation.NumericValue(value)) => CMelsec |
| 352 | switch-expression | 값별 결과식을 선택합니다: row.DataType switch { EN_MELSEC_DATA_TYPE.Bit when value is bool bit => bit ? "ON" : "OFF", EN_MELSEC_DATA_TYPE.Word or EN_MELSEC_DATA_TYPE.DWord when double.IsFinite(CMelsecCachePresentation.NumericValue(value)) => CMelsecCachePr |
| 354 | conditional-expression | 조건에 따라 결과식을 선택합니다: bit ? "ON" : "OFF" |
| 355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(CMelsecCachePresentation.NumericValue(value)) |
| 355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CMelsecCachePresentation.NumericValue(value) |
| 356 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CMelsecCachePresentation.NumericValue(value).ToString("0.########", CultureInfo.InvariantCulture) |
| 356 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CMelsecCachePresentation.NumericValue(value) |
| 357 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(number) |
| 357 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: number.ToString("F3", CultureInfo.InvariantCulture) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FormatMelsecValue"]
 N0["L352 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetContext` · L363–369

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:363–369](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L363-L369)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.ST_MONITOR_POLLING_CONTEXT Drilling.UI.Menu.Menus.CMonitorStatusPollingService.GetContext() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Menu.Menus.ST_MONITOR_POLLING_CONTEXT |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L62-L62) | GetContext | False |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:79–79](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L79-L79) | GetContext | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 365 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_contextLock) |
| 367 | return | 호출자에게 값 또는 제어를 반환합니다: return _context; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetContext"]
 N0["L365 lock"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SchedulePoll` · L371–398

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:371–398](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L371-L398)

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
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:103–103](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L103-L103) | SchedulePoll | False |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:109–109](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L109-L109) | SchedulePoll | False |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:112–112](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L112-L112) | SchedulePoll | False |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:115–115](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L115-L115) | SchedulePoll | False |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:118–118](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L118-L118) | SchedulePoll | False |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:124–124](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L124-L124) | SchedulePoll | False |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:127–127](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L127-L127) | SchedulePoll | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 374 | Interlocked.CompareExchange | resolved | int System.Threading.Interlocked.CompareExchange(ref int, int, int) |
| 375 | Interlocked.CompareExchange | resolved | int System.Threading.Interlocked.CompareExchange(ref int, int, int) |
| 380 | Task.Run | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Run(System.Action) |
| 384 | TryPoll | resolved | void Drilling.UI.Menu.Menus.CMonitorStatusPollingService.TryPoll(System.Action<System.Threading.CancellationToken>, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:137 |
| 390 | Interlocked.Exchange | resolved | int System.Threading.Interlocked.Exchange(ref int, int) |
| 394 | Interlocked.Exchange | resolved | int System.Threading.Interlocked.Exchange(ref int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 373 | conditional-expression | 조건에 따라 결과식을 선택합니다: communicationPoll ? Interlocked.CompareExchange(ref _communicationPollRunning, 1, 0) != 0 : Interlocked.CompareExchange(ref _activeDevicePollRunning, 1, 0) != 0 |
| 373 | if | 조건에 따라 분기합니다: if (communicationPoll ? Interlocked.CompareExchange(ref _communicationPollRunning, 1, 0) != 0 : Interlocked.CompareExchange(ref _activeDevicePollRunning, 1, 0) != 0) |
| 374 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.CompareExchange(ref _communicationPollRunning, 1, 0) |
| 375 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.CompareExchange(ref _activeDevicePollRunning, 1, 0) |
| 377 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 380 | assignment | 값을 대상에 대입합니다: _ = Task.Run(() => { try { TryPoll(poll, CancellationToken.None); } finally { if (communicationPoll) { Interlocked.Exchange(ref _communicationPollRunning, 0); } else { Interlocked.Exchange(ref _activeDevicePollRunning, 0); } } }) |
| 380 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => { try { TryPoll(poll, CancellationToken.None); } finally { if (communicationPoll) { Interlocked.Exchange(ref _communicationPollRunning, 0); } else { Interlocked.Exchange(ref _activeDevicePollRunning, 0); }… |
| 382 | try | 예외 처리 범위입니다: try |
| 384 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryPoll(poll, CancellationToken.None) |
| 386 | finally | 종료 정리 구간입니다: finally |
| 388 | if | 조건에 따라 분기합니다: if (communicationPoll) |
| 390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.Exchange(ref _communicationPollRunning, 0) |
| 392 | else | 앞 조건이 거짓인 경로입니다: else |
| 394 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.Exchange(ref _activeDevicePollRunning, 0) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SchedulePoll"]
 N0["L373 if"]
 M -->|포함| N0
 N1["L382 try"]
 M -->|포함| N1
 N2["L386 finally"]
 N1 -->|포함| N2
 N3["L388 if"]
 N2 -->|포함| N3
 N4["L392 else"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsActive` · L400–406

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:400–406](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L400-L406)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CMonitorStatusPollingService.IsActive() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:74–74](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L74-L74) | IsActive | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 402 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_contextLock) |
| 404 | return | 호출자에게 값 또는 제어를 반환합니다: return _isActive; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["IsActive"]
 N0["L402 lock"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetMotorInterval` · L408–411

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:408–411](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L408-L411)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.TimeSpan Drilling.UI.Menu.Menus.CMonitorStatusPollingService.GetMotorInterval() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.TimeSpan |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:172–172](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L172-L172) | GetMotorInterval | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 410 | conditional-expression | 조건에 따라 결과식을 선택합니다: motionManager.IsSimulation ? LoopInterval : ActiveInterval |
| 410 | return | 호출자에게 값 또는 제어를 반환합니다: return motionManager.IsSimulation ? LoopInterval : ActiveInterval; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetPowerMeterInterval` · L413–417

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:413–417](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L413-L417)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.TimeSpan Drilling.UI.Menu.Menus.CMonitorStatusPollingService.GetPowerMeterInterval() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.TimeSpan |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:225:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:120–120](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L120-L120) | GetPowerMeterInterval | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 415 | GetSnapshot | resolved | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT Drilling.UI.Menu.Menus.CMonitorStatusPollingService.GetSnapshot() · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:54 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 415 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetSnapshot() |
| 415 | local-declaration | 지역 변수를 선언합니다: var snapshot = GetSnapshot(); |
| 415 | variable-initializer | 변수의 초기값을 지정합니다: snapshot = GetSnapshot() |
| 416 | conditional-expression | 조건에 따라 결과식을 선택합니다: snapshot.DeviceStatus.PowerMeter.IsMeasuring ? ActivePowerMeterMeasureInterval : ActiveInterval |
| 416 | return | 호출자에게 값 또는 제어를 반환합니다: return snapshot.DeviceStatus.PowerMeter.IsMeasuring ? ActivePowerMeterMeasureInterval : ActiveInterval; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateSnapshot` · L419–425

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:419–425](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L419-L425)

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
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:159–159](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L159-L159) | UpdateSnapshot | False |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:200–200](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L200-L200) | UpdateSnapshot | False |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:221–221](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L221-L221) | UpdateSnapshot | False |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:238–238](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L238-L238) | UpdateSnapshot | False |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:257–257](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L257-L257) | UpdateSnapshot | False |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:274–274](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L274-L274) | UpdateSnapshot | False |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:288–288](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L288-L288) | UpdateSnapshot | False |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:322–322](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L322-L322) | UpdateSnapshot | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 423 | update | resolved · 동적 구현 선택 가능 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT, Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT>.Invoke(Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 421 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_snapshotLock) |
| 423 | assignment | 값을 대상에 대입합니다: _snapshot = update(_snapshot) |
| 423 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: update(_snapshot) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateSnapshot"]
 N0["L421 lock"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsDue` · L427–436

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:427–436](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L427-L436)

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
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L101-L101) | IsDue | False |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:111–111](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L111-L111) | IsDue | False |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:114–114](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L114-L114) | IsDue | False |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:117–117](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L117-L117) | IsDue | False |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:120–120](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L120-L120) | IsDue | False |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:123–123](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L123-L123) | IsDue | False |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:131–131](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L131-L131) | IsDue | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 429 | if | 조건에 따라 분기합니다: if (now - lastPoll < interval) |
| 431 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 434 | assignment | 값을 대상에 대입합니다: lastPoll = now |
| 435 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["IsDue"]
 N0["L429 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NormalizeTab` · L438–451

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:438–451](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L438-L451)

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
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L39-L39) | NormalizeTab | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 440 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 440 | tab.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 440 | tab.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 440 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(tab) |
| 440 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tab.Trim().ToUpperInvariant() |
| 440 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tab.Trim() |
| 440 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(tab) ? "PRODUCT" : tab.Trim().ToUpperInvariant() |
| 440 | local-declaration | 지역 변수를 선언합니다: var normalized = string.IsNullOrWhiteSpace(tab) ? "PRODUCT" : tab.Trim().ToUpperInvariant(); |
| 440 | variable-initializer | 변수의 초기값을 지정합니다: normalized = string.IsNullOrWhiteSpace(tab) ? "PRODUCT" : tab.Trim().ToUpperInvariant() |
| 441 | return | 호출자에게 값 또는 제어를 반환합니다: return normalized switch { "ATT" => "ATTENUATOR", "POWER" or "POWERMETER" or "POWER_METER" => "POWER METER", "MOTOR" or "XPS" or "SCANNERTILT" or "SCANNER TILT" or "SCANNER_TILT" => "XPS", "PICO" or "PICOMOTOR" or "PICO_MOTOR" or  |
| 441 | switch-expression | 값별 결과식을 선택합니다: normalized switch { "ATT" => "ATTENUATOR", "POWER" or "POWERMETER" or "POWER_METER" => "POWER METER", "MOTOR" or "XPS" or "SCANNERTILT" or "SCANNER TILT" or "SCANNER_TILT" => "XPS", "PICO" or "PICOMOTOR" or "PICO_MOTOR" or "DOETIL |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["NormalizeTab"]
 N0["L441 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NormalizeMelsecGroup` · L453–456

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:453–456](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L453-L456)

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
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L39-L39) | NormalizeMelsecGroup | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 455 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 455 | group.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 455 | group.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 455 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(group) |
| 455 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Trim().ToUpperInvariant() |
| 455 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Trim() |
| 455 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(group) ? "ALL" : group.Trim().ToUpperInvariant() |
| 455 | return | 호출자에게 값 또는 제어를 반환합니다: return string.IsNullOrWhiteSpace(group) ? "ALL" : group.Trim().ToUpperInvariant(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Default` · L461–461

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:461–461](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L461-L461)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.ST_MONITOR_POLLING_CONTEXT Drilling.UI.Menu.Menus.ST_MONITOR_POLLING_CONTEXT.Default |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.UI.Menu.Menus.ST_MONITOR_POLLING_CONTEXT |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:17563:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 461 | new | resolved | Drilling.UI.Menu.Menus.ST_MONITOR_POLLING_CONTEXT.ST_MONITOR_POLLING_CONTEXT(string, int, int, int, string) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:459 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 461 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("PRODUCT", 0, 0, 0, "ALL") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Default` · L461–461

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:461–461](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L461-L461)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.ST_MONITOR_POLLING_CONTEXT Drilling.UI.Menu.Menus.ST_MONITOR_POLLING_CONTEXT.Default.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.UI.Menu.Menus.ST_MONITOR_POLLING_CONTEXT |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:17563:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Empty` · L472–485

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:472–485](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L472-L485)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT.Empty |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:17813:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 472 | new | resolved | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT.ST_MONITOR_STATUS_SNAPSHOT(Drilling.Common.Managers.ST_DEVICE_STATUS, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_DEVICE_COMM_STATUS>, Drilling.Common.Interface.ST_TALON_STATUS, Drilling.Common.Interface.ST_PICO_MOTOR_STATUS, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.UI.Menu.Menus.ST_MONITOR_MELSEC_VALUE>) · Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:464 |
| 473 | new ST_DEVICE_STATUS | resolved | Drilling.Common.Managers.ST_DEVICE_STATUS.ST_DEVICE_STATUS(System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_IO_STATUS>, System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS>, Drilling.Common.Interface.ST_LASER_STATUS, Drilling.Common.Interface.ST_ATTENUATOR_STATUS, Drilling.Common.Interface.ST_BET_STATUS, Drilling.Common.Managers.ST_POWER_METER_STATUS) · Drilling.Common/Managers/CManager.cs:730 |
| 476 | new ST_LASER_STATUS | resolved | Drilling.Common.Interface.ST_LASER_STATUS.ST_LASER_STATUS(bool, bool, bool, double) · Drilling.Common/Interface/Serial/CTalonLaser.cs:367 |
| 477 | new ST_ATTENUATOR_STATUS | resolved | Drilling.Common.Interface.ST_ATTENUATOR_STATUS.ST_ATTENUATOR_STATUS(double, double, string, bool, Drilling.Common.Interface.EN_CONEX_AGP_ERROR, System.DateTimeOffset?, int?, double?, double?, double?, double?, double?) · Drilling.Common/Interface/Serial/CConex_AGP.cs:549 |
| 478 | new ST_BET_STATUS | resolved | Drilling.Common.Interface.ST_BET_STATUS.ST_BET_STATUS(double, double, double, double, double, double, bool, bool, bool, bool, bool, Drilling.Common.Interface.EN_BET_ERROR, System.DateTimeOffset?, string) · Drilling.Common/Interface/Serial/CBeamExpander.cs:449 |
| 484 | new Dictionary<string, ST_MONITOR_MELSEC_VALUE> | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Menu.Menus.ST_MONITOR_MELSEC_VALUE>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 472 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new( new ST_DEVICE_STATUS( [], [], new ST_LASER_STATUS(false, false, false, 0.0), new ST_ATTENUATOR_STATUS(0.0, 0.0, "IDLE", false), new ST_BET_STATUS(0.0, 0.0, 0.0, 0.0, 0.0, 0.0, false, false, false, false, false), ST_… |
| 473 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_DEVICE_STATUS( [], [], new ST_LASER_STATUS(false, false, false, 0.0), new ST_ATTENUATOR_STATUS(0.0, 0.0, "IDLE", false), new ST_BET_STATUS(0.0, 0.0, 0.0, 0.0, 0.0, 0.0, false, false, false, false, false), ST_POWER… |
| 476 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_LASER_STATUS(false, false, false, 0.0) |
| 477 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_ATTENUATOR_STATUS(0.0, 0.0, "IDLE", false) |
| 478 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_BET_STATUS(0.0, 0.0, 0.0, 0.0, 0.0, 0.0, false, false, false, false, false) |
| 484 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, ST_MONITOR_MELSEC_VALUE>(StringComparer.OrdinalIgnoreCase) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Empty` · L472–472

[Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:472–472](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L472-L472)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT.Empty.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.UI.Menu.Menus.ST_MONITOR_STATUS_SNAPSHOT |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:17813:RecordDeclaration |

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
