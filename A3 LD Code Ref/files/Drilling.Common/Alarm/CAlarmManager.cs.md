# Drilling.Common/Alarm/CAlarmManager.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 543678f2c0c5632cfffefca3a42214eb50f93a8c |
| 원본 SHA256 | 40f73bbfd27b9793e35e66a18b6496228fd54fb49df82b3680dbd98cf0e0e520 |
| 파일 분류 | code |
| 원본 크기/행 | 37,499 bytes / 730 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../diagrams/files/fe56fe67a355e3b3f78b.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CAlarmManager | ClassDeclaration | 12–598 | CAlarmManager |
| ST_ALARM_RULE | RecordDeclaration | 139–139 | ST_ALARM_RULE |
| ST_ALARM_CANDIDATE | RecordDeclaration | 140–140 | ST_ALARM_CANDIDATE |
| ST_ALARM_DEFINITION | RecordDeclaration | 600–600 | ST_ALARM_DEFINITION |
| CAlarmListFileBase | ClassDeclaration | 601–604 | CAlarmListFileBase |
| ST_ALARM_DEFINITION_SNAPSHOT | RecordDeclaration | 606–606 | ST_ALARM_DEFINITION_SNAPSHOT |
| EN_ALARM_LEVEL | EnumDeclaration | 607–612 | EN_ALARM_LEVEL |
| EN_ALARM_STATE | EnumDeclaration | 614–618 | EN_ALARM_STATE |
| ST_ALARM_DATA | RecordDeclaration | 620–625 | ST_ALARM_DATA |
| ST_CURRENT_ALARM_SNAPSHOT | RecordDeclaration | 627–627 | ST_CURRENT_ALARM_SNAPSHOT |
| CScannerTemperatureAlarmMonitor | ClassDeclaration | 629–664 | CScannerTemperatureAlarmMonitor |
| CSequenceFailureException | ClassDeclaration | 667–711 | CSequenceFailureException: InvalidOperationException |
| CSequenceSignalCanceledException | ClassDeclaration | 714–719 | CSequenceSignalCanceledException: OperationCanceledException(error.Message, error, error.CancellationToken) |
| ST_ALARM_HISTORY_ENTRY | RecordDeclaration | 721–721 | ST_ALARM_HISTORY_ENTRY |
| ST_ALARM_HISTORY_RESULT | RecordDeclaration | 722–722 | ST_ALARM_HISTORY_RESULT |
| IAlarmHistoryStore | InterfaceDeclaration | 723–729 | IAlarmHistoryStore |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| AxisPositionRangeCode | FieldDeclaration | L15–15 | int Drilling.Common.Alarm.CAlarmManager.AxisPositionRangeCode |
| InterLockAlarmRules | FieldDeclaration | L16–25 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Alarm.CAlarmManager.ST_ALARM_RULE> Drilling.Common.Alarm.CAlarmManager.InterLockAlarmRules |
| _definitionLock | FieldDeclaration | L26–26 | object Drilling.Common.Alarm.CAlarmManager._definitionLock |
| _definitionsInitialized | FieldDeclaration | L27–27 | bool Drilling.Common.Alarm.CAlarmManager._definitionsInitialized |
| _definitionInitializationRequested | FieldDeclaration | L28–28 | bool Drilling.Common.Alarm.CAlarmManager._definitionInitializationRequested |
| _definitionRetryTask | FieldDeclaration | L29–29 | System.Threading.Tasks.Task? Drilling.Common.Alarm.CAlarmManager._definitionRetryTask |
| _definitionFile | FieldDeclaration | L30–30 | Drilling.Common.Alarm.CAlarmListFileBase? Drilling.Common.Alarm.CAlarmManager._definitionFile |
| _definitionRetriesRemaining | FieldDeclaration | L31–31 | int Drilling.Common.Alarm.CAlarmManager._definitionRetriesRemaining |
| _nextDefinitionRetryAt | FieldDeclaration | L32–32 | long Drilling.Common.Alarm.CAlarmManager._nextDefinitionRetryAt |
| _definitions | FieldDeclaration | L33–33 | Drilling.Common.Alarm.ST_ALARM_DEFINITION_SNAPSHOT Drilling.Common.Alarm.CAlarmManager._definitions |
| _currentLock | FieldDeclaration | L34–34 | object Drilling.Common.Alarm.CAlarmManager._currentLock |
| _curAlarm | FieldDeclaration | L35–35 | System.Collections.Generic.Dictionary<int, Drilling.Common.Alarm.ST_ALARM_DATA> Drilling.Common.Alarm.CAlarmManager._curAlarm |
| _history | FieldDeclaration | L36–36 | Drilling.Common.Alarm.IAlarmHistoryStore? Drilling.Common.Alarm.CAlarmManager._history |
| _now | FieldDeclaration | L37–37 | System.Func<System.DateTimeOffset> Drilling.Common.Alarm.CAlarmManager._now |
| _current | FieldDeclaration | L38–38 | Drilling.Common.Alarm.ST_CURRENT_ALARM_SNAPSHOT Drilling.Common.Alarm.CAlarmManager._current |
| _notificationError | FieldDeclaration | L39–39 | string Drilling.Common.Alarm.CAlarmManager._notificationError |
| CurrentChanged | EventFieldDeclaration | L48–48 | System.Action? Drilling.Common.Alarm.CAlarmManager.CurrentChanged |
| HistoryQueueCapacity | FieldDeclaration | L49–49 | int Drilling.Common.Alarm.CAlarmManager.HistoryQueueCapacity |
| _historyQueueLock | FieldDeclaration | L50–50 | object Drilling.Common.Alarm.CAlarmManager._historyQueueLock |
| _historyQueue | FieldDeclaration | L51–51 | System.Collections.Generic.Queue<Drilling.Common.Alarm.ST_ALARM_DATA> Drilling.Common.Alarm.CAlarmManager._historyQueue |
| _historyTask | FieldDeclaration | L52–52 | System.Threading.Tasks.Task? Drilling.Common.Alarm.CAlarmManager._historyTask |
| _historyError | FieldDeclaration | L53–53 | string Drilling.Common.Alarm.CAlarmManager._historyError |
| _historyWriteStartedAt | FieldDeclaration | L54–54 | long Drilling.Common.Alarm.CAlarmManager._historyWriteStartedAt |
| _monitoringLock | FieldDeclaration | L55–55 | object Drilling.Common.Alarm.CAlarmManager._monitoringLock |
| _monitoringStop | FieldDeclaration | L56–56 | System.Threading.CancellationTokenSource? Drilling.Common.Alarm.CAlarmManager._monitoringStop |
| _monitoringTask | FieldDeclaration | L57–57 | System.Threading.Tasks.Task? Drilling.Common.Alarm.CAlarmManager._monitoringTask |
| _monitoringError | FieldDeclaration | L58–58 | string Drilling.Common.Alarm.CAlarmManager._monitoringError |
| .ctor | ConstructorDeclaration | L61–65 | Drilling.Common.Alarm.CAlarmManager.CAlarmManager(Drilling.Common.Alarm.IAlarmHistoryStore?, System.Func<System.DateTimeOffset>?) |
| Build | MethodDeclaration | L69–94 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Alarm.ST_ALARM_DATA> Drilling.Common.Alarm.CAlarmManager.Build(Drilling.Common.Managers.ST_DEVICE_STATUS, Drilling.Common.InterLock.ST_INTERLOCK_SUMMARY) |
| IsAlarmOn | LocalFunctionStatement | L73–76 | bool IsAlarmOn(Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS) |
| AddInterLockAlarms | MethodDeclaration | L96–125 | void Drilling.Common.Alarm.CAlarmManager.AddInterLockAlarms(System.Collections.Generic.ICollection<Drilling.Common.Alarm.CAlarmManager.ST_ALARM_CANDIDATE>, Drilling.Common.InterLock.ST_INTERLOCK_SUMMARY) |
| ShouldIncludeItem | LocalFunctionStatement | L98–101 | bool ShouldIncludeItem(Drilling.Common.InterLock.ST_INTERLOCK_ITEM) |
| GetStationNameFromAxis | MethodDeclaration | L127–137 | string Drilling.Common.Alarm.CAlarmManager.GetStationNameFromAxis(string) |
| GetDefinitionsSnapshot | MethodDeclaration | L141–141 | Drilling.Common.Alarm.ST_ALARM_DEFINITION_SNAPSHOT Drilling.Common.Alarm.CAlarmManager.GetDefinitionsSnapshot() |
| InitializeDefinitions | MethodDeclaration | L142–155 | Drilling.Common.Alarm.ST_ALARM_DEFINITION_SNAPSHOT Drilling.Common.Alarm.CAlarmManager.InitializeDefinitions(Drilling.Common.Alarm.CAlarmListFileBase) |
| LoadDefinitionsLocked | MethodDeclaration | L157–190 | void Drilling.Common.Alarm.CAlarmManager.LoadDefinitionsLocked(Drilling.Common.Alarm.CAlarmListFileBase) |
| RetryDefinitionInitialization | MethodDeclaration | L192–228 | string Drilling.Common.Alarm.CAlarmManager.RetryDefinitionInitialization() |
| EnsureDefinitionsRequested | MethodDeclaration | L230–234 | void Drilling.Common.Alarm.CAlarmManager.EnsureDefinitionsRequested() |
| NotificationError | PropertyDeclaration | L236–236 | string Drilling.Common.Alarm.CAlarmManager.NotificationError |
| CurAlarm | PropertyDeclaration | L237–237 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Alarm.ST_ALARM_DATA> Drilling.Common.Alarm.CAlarmManager.CurAlarm |
| GetCurrentSnapshot | MethodDeclaration | L239–239 | Drilling.Common.Alarm.ST_CURRENT_ALARM_SNAPSHOT Drilling.Common.Alarm.CAlarmManager.GetCurrentSnapshot() |
| SetSequenceFailure | MethodDeclaration | L240–247 | void Drilling.Common.Alarm.CAlarmManager.SetSequenceFailure(Drilling.Common.Alarm.CSequenceFailureException) |
| SetAlarm | MethodDeclaration | L249–253 | bool Drilling.Common.Alarm.CAlarmManager.SetAlarm(int) |
| SetAlarm | MethodDeclaration | L255–259 | bool Drilling.Common.Alarm.CAlarmManager.SetAlarm(string) |
| SetAlarm | MethodDeclaration | L261–261 | bool Drilling.Common.Alarm.CAlarmManager.SetAlarm(Drilling.Common.Alarm.ST_ALARM_DEFINITION) |
| AddCurrent | MethodDeclaration | L262–291 | bool Drilling.Common.Alarm.CAlarmManager.AddCurrent(Drilling.Common.Alarm.ST_ALARM_DATA) |
| Reset | MethodDeclaration | L293–304 | void Drilling.Common.Alarm.CAlarmManager.Reset() |
| NotifyCurrentChanged | MethodDeclaration | L306–328 | void Drilling.Common.Alarm.CAlarmManager.NotifyCurrentChanged() |
| PublishCurrent | MethodDeclaration | L330–334 | void Drilling.Common.Alarm.CAlarmManager.PublishCurrent(long, string) |
| ReadHistory | MethodDeclaration | L336–336 | Drilling.Common.Alarm.ST_ALARM_HISTORY_RESULT Drilling.Common.Alarm.CAlarmManager.ReadHistory(System.DateTime, System.DateTime, System.Threading.CancellationToken) |
| HistoryStorageError | PropertyDeclaration | L337–347 | string Drilling.Common.Alarm.CAlarmManager.HistoryStorageError |
| get_HistoryStorageError | GetAccessorDeclaration | L339–346 | string Drilling.Common.Alarm.CAlarmManager.HistoryStorageError.get |
| QueueHistory | MethodDeclaration | L350–363 | bool Drilling.Common.Alarm.CAlarmManager.QueueHistory(Drilling.Common.Alarm.ST_ALARM_DATA) |
| WriteQueuedHistory | MethodDeclaration | L365–402 | void Drilling.Common.Alarm.CAlarmManager.WriteQueuedHistory() |
| FlushHistoryAsync | MethodDeclaration | L405–411 | System.Threading.Tasks.Task Drilling.Common.Alarm.CAlarmManager.FlushHistoryAsync(System.Threading.CancellationToken) |
| MonitoringError | PropertyDeclaration | L415–423 | string Drilling.Common.Alarm.CAlarmManager.MonitoringError |
| get_MonitoringError | GetAccessorDeclaration | L417–422 | string Drilling.Common.Alarm.CAlarmManager.MonitoringError.get |
| StartMonitoring | MethodDeclaration | L432–466 | void Drilling.Common.Alarm.CAlarmManager.StartMonitoring(Drilling.Common.Managers.CSettingManager, Drilling.Common.Automation.CAutomationManager, System.Func<Drilling.Common.Managers.ST_DEVICE_STATUS>, Drilling.Common.InterLock.CInterLockManager, System.Action<System.Exception>?) |
| StartMonitoring | MethodDeclaration | L469–477 | void Drilling.Common.Alarm.CAlarmManager.StartMonitoring(System.Action<System.Threading.CancellationToken>[], System.Action<System.Exception>?, System.TimeSpan) |
| StartMonitoringChecks | MethodDeclaration | L479–493 | void Drilling.Common.Alarm.CAlarmManager.StartMonitoringChecks(System.Func<System.Threading.CancellationToken, string?>[], System.Action<System.Exception>?, System.TimeSpan) |
| StopMonitoringAsync | MethodDeclaration | L495–517 | System.Threading.Tasks.Task Drilling.Common.Alarm.CAlarmManager.StopMonitoringAsync() |
| Monitor | MethodDeclaration | L519–596 | System.Threading.Tasks.Task Drilling.Common.Alarm.CAlarmManager.Monitor(System.Func<System.Threading.CancellationToken, string?>[], System.Action<System.Exception>?, System.TimeSpan, System.Threading.CancellationToken) |
| Load | MethodDeclaration | L603–603 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Alarm.ST_ALARM_DEFINITION> Drilling.Common.Alarm.CAlarmListFileBase.Load() |
| Info | EnumMemberDeclaration | L609–609 | Drilling.Common.Alarm.EN_ALARM_LEVEL.Info |
| Warning | EnumMemberDeclaration | L610–610 | Drilling.Common.Alarm.EN_ALARM_LEVEL.Warning |
| Critical | EnumMemberDeclaration | L611–611 | Drilling.Common.Alarm.EN_ALARM_LEVEL.Critical |
| Clear | EnumMemberDeclaration | L616–616 | Drilling.Common.Alarm.EN_ALARM_STATE.Clear |
| Occur | EnumMemberDeclaration | L617–617 | Drilling.Common.Alarm.EN_ALARM_STATE.Occur |
| Id | PropertyDeclaration | L622–622 | string Drilling.Common.Alarm.ST_ALARM_DATA.Id |
| get_Id | GetAccessorDeclaration | L622–622 | string Drilling.Common.Alarm.ST_ALARM_DATA.Id.get |
| set_Id | InitAccessorDeclaration | L622–622 | void Drilling.Common.Alarm.ST_ALARM_DATA.Id.init |
| Group | PropertyDeclaration | L623–623 | string Drilling.Common.Alarm.ST_ALARM_DATA.Group |
| get_Group | GetAccessorDeclaration | L623–623 | string Drilling.Common.Alarm.ST_ALARM_DATA.Group.get |
| set_Group | InitAccessorDeclaration | L623–623 | void Drilling.Common.Alarm.ST_ALARM_DATA.Group.init |
| CimAddress | PropertyDeclaration | L624–624 | string Drilling.Common.Alarm.ST_ALARM_DATA.CimAddress |
| get_CimAddress | GetAccessorDeclaration | L624–624 | string Drilling.Common.Alarm.ST_ALARM_DATA.CimAddress.get |
| set_CimAddress | InitAccessorDeclaration | L624–624 | void Drilling.Common.Alarm.ST_ALARM_DATA.CimAddress.init |
| Check | MethodDeclaration | L631–663 | void Drilling.Common.Alarm.CScannerTemperatureAlarmMonitor.Check() |
| _reported | FieldDeclaration | L669–669 | int Drilling.Common.Alarm.CSequenceFailureException._reported |
| .ctor | ConstructorDeclaration | L670–672 | Drilling.Common.Alarm.CSequenceFailureException.CSequenceFailureException(string, string, string, System.Exception) |
| Scenario | PropertyDeclaration | L673–673 | string Drilling.Common.Alarm.CSequenceFailureException.Scenario |
| get_Scenario | GetAccessorDeclaration | L673–673 | string Drilling.Common.Alarm.CSequenceFailureException.Scenario.get |
| Subject | PropertyDeclaration | L674–674 | string Drilling.Common.Alarm.CSequenceFailureException.Subject |
| get_Subject | GetAccessorDeclaration | L674–674 | string Drilling.Common.Alarm.CSequenceFailureException.Subject.get |
| Kind | PropertyDeclaration | L675–675 | string Drilling.Common.Alarm.CSequenceFailureException.Kind |
| get_Kind | GetAccessorDeclaration | L675–675 | string Drilling.Common.Alarm.CSequenceFailureException.Kind.get |
| AlarmId | PropertyDeclaration | L676–676 | string Drilling.Common.Alarm.CSequenceFailureException.AlarmId |
| ActionScenario | MethodDeclaration | L677–683 | string Drilling.Common.Alarm.CSequenceFailureException.ActionScenario(string) |
| SignalScenario | MethodDeclaration | L684–695 | string Drilling.Common.Alarm.CSequenceFailureException.SignalScenario(string, string) |
| Existing | MethodDeclaration | L696–698 | Drilling.Common.Alarm.CSequenceFailureException? Drilling.Common.Alarm.CSequenceFailureException.Existing(System.Exception) |
| Action | MethodDeclaration | L699–700 | Drilling.Common.Alarm.CSequenceFailureException Drilling.Common.Alarm.CSequenceFailureException.Action(string, System.Exception) |
| Signal | MethodDeclaration | L701–702 | Drilling.Common.Alarm.CSequenceFailureException Drilling.Common.Alarm.CSequenceFailureException.Signal(string, string, bool, System.Exception) |
| ScenarioFailure | MethodDeclaration | L703–703 | Drilling.Common.Alarm.CSequenceFailureException Drilling.Common.Alarm.CSequenceFailureException.ScenarioFailure(string, System.Exception) |
| Publish | MethodDeclaration | L704–710 | void Drilling.Common.Alarm.CSequenceFailureException.Publish(System.Action<Drilling.Common.Alarm.CSequenceFailureException>?) |
| Scenario | PropertyDeclaration | L717–717 | string Drilling.Common.Alarm.CSequenceSignalCanceledException.Scenario |
| get_Scenario | GetAccessorDeclaration | L717–717 | string Drilling.Common.Alarm.CSequenceSignalCanceledException.Scenario.get |
| Signal | PropertyDeclaration | L718–718 | string Drilling.Common.Alarm.CSequenceSignalCanceledException.Signal |
| get_Signal | GetAccessorDeclaration | L718–718 | string Drilling.Common.Alarm.CSequenceSignalCanceledException.Signal.get |
| Append | MethodDeclaration | L727–727 | void Drilling.Common.Alarm.IAlarmHistoryStore.Append(Drilling.Common.Alarm.ST_ALARM_DATA) |
| Read | MethodDeclaration | L728–728 | Drilling.Common.Alarm.ST_ALARM_HISTORY_RESULT Drilling.Common.Alarm.IAlarmHistoryStore.Read(System.DateTime, System.DateTime, System.Threading.CancellationToken) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `AxisPositionRangeCode` · L15–15

[Drilling.Common/Alarm/CAlarmManager.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Alarm.CAlarmManager.AxisPositionRangeCode |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: AxisPositionRangeCode = 28001 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `InterLockAlarmRules` · L16–25

[Drilling.Common/Alarm/CAlarmManager.cs:16–25](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L16-L25)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Alarm.CAlarmManager.ST_ALARM_RULE> Drilling.Common.Alarm.CAlarmManager.InterLockAlarmRules |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Alarm.CAlarmManager.ST_ALARM_RULE> |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 16 | new Dictionary<string, ST_ALARM_RULE> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Alarm.CAlarmManager.ST_ALARM_RULE>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 18 | new | resolved | Drilling.Common.Alarm.CAlarmManager.ST_ALARM_RULE.ST_ALARM_RULE(int, Drilling.Common.Alarm.EN_ALARM_LEVEL, string, string, string) · Drilling.Common/Alarm/CAlarmManager.cs:139 |
| 19 | new | resolved | Drilling.Common.Alarm.CAlarmManager.ST_ALARM_RULE.ST_ALARM_RULE(int, Drilling.Common.Alarm.EN_ALARM_LEVEL, string, string, string) · Drilling.Common/Alarm/CAlarmManager.cs:139 |
| 20 | new | resolved | Drilling.Common.Alarm.CAlarmManager.ST_ALARM_RULE.ST_ALARM_RULE(int, Drilling.Common.Alarm.EN_ALARM_LEVEL, string, string, string) · Drilling.Common/Alarm/CAlarmManager.cs:139 |
| 21 | new | resolved | Drilling.Common.Alarm.CAlarmManager.ST_ALARM_RULE.ST_ALARM_RULE(int, Drilling.Common.Alarm.EN_ALARM_LEVEL, string, string, string) · Drilling.Common/Alarm/CAlarmManager.cs:139 |
| 22 | new | resolved | Drilling.Common.Alarm.CAlarmManager.ST_ALARM_RULE.ST_ALARM_RULE(int, Drilling.Common.Alarm.EN_ALARM_LEVEL, string, string, string) · Drilling.Common/Alarm/CAlarmManager.cs:139 |
| 23 | new | resolved | Drilling.Common.Alarm.CAlarmManager.ST_ALARM_RULE.ST_ALARM_RULE(int, Drilling.Common.Alarm.EN_ALARM_LEVEL, string, string, string) · Drilling.Common/Alarm/CAlarmManager.cs:139 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, ST_ALARM_RULE>(StringComparer.OrdinalIgnoreCase) { ["EMS"] = new(21001, EN_ALARM_LEVEL.Critical, "INTERLOCK", "COMMON", "Release EMS and check emergency circuit"), ["Door"] = new(21002, EN_ALARM_LE… |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: InterLockAlarmRules = new Dictionary<string, ST_ALARM_RULE>(StringComparer.OrdinalIgnoreCase) { ["EMS"] = new(21001, EN_ALARM_LEVEL.Critical, "INTERLOCK", "COMMON", "Release EMS and check emergency circuit"), ["Door"] = new(21002, |
| 18 | assignment | 값을 대상에 대입합니다: ["EMS"] = new(21001, EN_ALARM_LEVEL.Critical, "INTERLOCK", "COMMON", "Release EMS and check emergency circuit") |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(21001, EN_ALARM_LEVEL.Critical, "INTERLOCK", "COMMON", "Release EMS and check emergency circuit") |
| 19 | assignment | 값을 대상에 대입합니다: ["Door"] = new(21002, EN_ALARM_LEVEL.Warning, "INTERLOCK", "COMMON", "Close door and check door lock sensor") |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(21002, EN_ALARM_LEVEL.Warning, "INTERLOCK", "COMMON", "Close door and check door lock sensor") |
| 20 | assignment | 값을 대상에 대입합니다: ["Leak Sensor"] = new(26001, EN_ALARM_LEVEL.Critical, "INTERLOCK", "COMMON", "Check leak sensor and fluid line") |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(26001, EN_ALARM_LEVEL.Critical, "INTERLOCK", "COMMON", "Check leak sensor and fluid line") |
| 21 | assignment | 값을 대상에 대입합니다: ["Smoke Temp"] = new(26002, EN_ALARM_LEVEL.Critical, "INTERLOCK", "COMMON", "Check smoke and temperature sensor") |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(26002, EN_ALARM_LEVEL.Critical, "INTERLOCK", "COMMON", "Check smoke and temperature sensor") |
| 22 | assignment | 값을 대상에 대입합니다: ["PM Lock"] = new(27001, EN_ALARM_LEVEL.Critical, "INTERLOCK", "COMMON", "Release PM lock before operation") |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(27001, EN_ALARM_LEVEL.Critical, "INTERLOCK", "COMMON", "Release PM lock before operation") |
| 23 | assignment | 값을 대상에 대입합니다: [CInterLockManager.AxisPositionRangeSignal] = new(AxisPositionRangeCode, EN_ALARM_LEVEL.Warning, "INTERLOCK", "COMMON", "축 현재 위치와 SETTING > MOTOR > AXIS의 기준 위치 및 허용 편차를 확인하세요.") |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(AxisPositionRangeCode, EN_ALARM_LEVEL.Warning, "INTERLOCK", "COMMON", "축 현재 위치와 SETTING > MOTOR > AXIS의 기준 위치 및 허용 편차를 확인하세요.") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_definitionLock` · L26–26

[Drilling.Common/Alarm/CAlarmManager.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L26-L26)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | object Drilling.Common.Alarm.CAlarmManager._definitionLock |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | object |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 26 | new | resolved | object.Object() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 26 | variable-initializer | 변수의 초기값을 지정합니다: _definitionLock = new() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_definitionsInitialized` · L27–27

[Drilling.Common/Alarm/CAlarmManager.cs:27–27](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L27-L27)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Alarm.CAlarmManager._definitionsInitialized |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_definitionInitializationRequested` · L28–28

[Drilling.Common/Alarm/CAlarmManager.cs:28–28](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L28-L28)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Alarm.CAlarmManager._definitionInitializationRequested |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_definitionRetryTask` · L29–29

[Drilling.Common/Alarm/CAlarmManager.cs:29–29](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L29-L29)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task? Drilling.Common.Alarm.CAlarmManager._definitionRetryTask |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Threading.Tasks.Task? |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_definitionFile` · L30–30

[Drilling.Common/Alarm/CAlarmManager.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L30-L30)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Alarm.CAlarmListFileBase? Drilling.Common.Alarm.CAlarmManager._definitionFile |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Alarm.CAlarmListFileBase? |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_definitionRetriesRemaining` · L31–31

[Drilling.Common/Alarm/CAlarmManager.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L31-L31)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Alarm.CAlarmManager._definitionRetriesRemaining |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_nextDefinitionRetryAt` · L32–32

[Drilling.Common/Alarm/CAlarmManager.cs:32–32](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L32-L32)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.Common.Alarm.CAlarmManager._nextDefinitionRetryAt |
| 접근/수식자 | Private / private |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_definitions` · L33–33

[Drilling.Common/Alarm/CAlarmManager.cs:33–33](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L33-L33)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Alarm.ST_ALARM_DEFINITION_SNAPSHOT Drilling.Common.Alarm.CAlarmManager._definitions |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Alarm.ST_ALARM_DEFINITION_SNAPSHOT |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 33 | new | resolved | Drilling.Common.Alarm.ST_ALARM_DEFINITION_SNAPSHOT.ST_ALARM_DEFINITION_SNAPSHOT(System.Collections.Generic.IReadOnlyList<Drilling.Common.Alarm.ST_ALARM_DEFINITION>, string) · Drilling.Common/Alarm/CAlarmManager.cs:606 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new([], "알람 목록이 로드되지 않았습니다.") |
| 33 | variable-initializer | 변수의 초기값을 지정합니다: _definitions = new([], "알람 목록이 로드되지 않았습니다.") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_currentLock` · L34–34

[Drilling.Common/Alarm/CAlarmManager.cs:34–34](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L34-L34)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | object Drilling.Common.Alarm.CAlarmManager._currentLock |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | object |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 34 | new | resolved | object.Object() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 34 | variable-initializer | 변수의 초기값을 지정합니다: _currentLock = new() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_curAlarm` · L35–35

[Drilling.Common/Alarm/CAlarmManager.cs:35–35](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L35-L35)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<int, Drilling.Common.Alarm.ST_ALARM_DATA> Drilling.Common.Alarm.CAlarmManager._curAlarm |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.Dictionary<int, Drilling.Common.Alarm.ST_ALARM_DATA> |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 35 | variable-initializer | 변수의 초기값을 지정합니다: _curAlarm = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_history` · L36–36

[Drilling.Common/Alarm/CAlarmManager.cs:36–36](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L36-L36)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Alarm.IAlarmHistoryStore? Drilling.Common.Alarm.CAlarmManager._history |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | Drilling.Common.Alarm.IAlarmHistoryStore? |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_now` · L37–37

[Drilling.Common/Alarm/CAlarmManager.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L37-L37)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<System.DateTimeOffset> Drilling.Common.Alarm.CAlarmManager._now |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Func<System.DateTimeOffset> |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_current` · L38–38

[Drilling.Common/Alarm/CAlarmManager.cs:38–38](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L38-L38)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Alarm.ST_CURRENT_ALARM_SNAPSHOT Drilling.Common.Alarm.CAlarmManager._current |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Alarm.ST_CURRENT_ALARM_SNAPSHOT |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 38 | new | resolved | Drilling.Common.Alarm.ST_CURRENT_ALARM_SNAPSHOT.ST_CURRENT_ALARM_SNAPSHOT(long, long, System.Collections.Generic.IReadOnlyList<Drilling.Common.Alarm.ST_ALARM_DATA>, string) · Drilling.Common/Alarm/CAlarmManager.cs:627 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(0, 0, [], "") |
| 38 | variable-initializer | 변수의 초기값을 지정합니다: _current = new(0, 0, [], "") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_notificationError` · L39–39

[Drilling.Common/Alarm/CAlarmManager.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L39-L39)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Alarm.CAlarmManager._notificationError |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 39 | variable-initializer | 변수의 초기값을 지정합니다: _notificationError = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `CurrentChanged` · L48–48

[Drilling.Common/Alarm/CAlarmManager.cs:48–48](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L48-L48)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Action? Drilling.Common.Alarm.CAlarmManager.CurrentChanged |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.Action? |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

원본 XML 주석:

````xml
/// <summary>현재 알람 스냅샷 변경을 상태를 변경한 스레드에서 동기적으로 통지합니다.</summary>
        /// <remarks>
        /// 등록/RESET 호출자, 감시 작업자 또는 이력 저장 작업자에서 호출될 수 있습니다.
        /// UI 구독자는 WPF Dispatcher.BeginInvoke, WinForms BeginInvoke 또는
        /// SynchronizationContext.Post를 사용해 자신의 UI 스레드로 전달해야 합니다.
        /// reportError 콜백에도 같은 UI 전달 규칙이 적용되며, 관리자는 UI 컨텍스트를 자동 전환하지 않습니다.
        /// 구독자는 오래 걸리는 작업을 직접 수행하지 않아야 합니다.
        /// </remarks>
````

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `HistoryQueueCapacity` · L49–49

[Drilling.Common/Alarm/CAlarmManager.cs:49–49](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L49-L49)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Alarm.CAlarmManager.HistoryQueueCapacity |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 49 | variable-initializer | 변수의 초기값을 지정합니다: HistoryQueueCapacity = 1024 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_historyQueueLock` · L50–50

[Drilling.Common/Alarm/CAlarmManager.cs:50–50](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L50-L50)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | object Drilling.Common.Alarm.CAlarmManager._historyQueueLock |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | object |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 50 | new | resolved | object.Object() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 50 | variable-initializer | 변수의 초기값을 지정합니다: _historyQueueLock = new() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_historyQueue` · L51–51

[Drilling.Common/Alarm/CAlarmManager.cs:51–51](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L51-L51)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Queue<Drilling.Common.Alarm.ST_ALARM_DATA> Drilling.Common.Alarm.CAlarmManager._historyQueue |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.Queue<Drilling.Common.Alarm.ST_ALARM_DATA> |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 51 | variable-initializer | 변수의 초기값을 지정합니다: _historyQueue = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_historyTask` · L52–52

[Drilling.Common/Alarm/CAlarmManager.cs:52–52](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L52-L52)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task? Drilling.Common.Alarm.CAlarmManager._historyTask |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Threading.Tasks.Task? |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_historyError` · L53–53

[Drilling.Common/Alarm/CAlarmManager.cs:53–53](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L53-L53)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Alarm.CAlarmManager._historyError |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: _historyError = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_historyWriteStartedAt` · L54–54

[Drilling.Common/Alarm/CAlarmManager.cs:54–54](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L54-L54)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.Common.Alarm.CAlarmManager._historyWriteStartedAt |
| 접근/수식자 | Private / private |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_monitoringLock` · L55–55

[Drilling.Common/Alarm/CAlarmManager.cs:55–55](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L55-L55)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | object Drilling.Common.Alarm.CAlarmManager._monitoringLock |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | object |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 55 | new | resolved | object.Object() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: _monitoringLock = new() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_monitoringStop` · L56–56

[Drilling.Common/Alarm/CAlarmManager.cs:56–56](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L56-L56)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.CancellationTokenSource? Drilling.Common.Alarm.CAlarmManager._monitoringStop |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Threading.CancellationTokenSource? |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_monitoringTask` · L57–57

[Drilling.Common/Alarm/CAlarmManager.cs:57–57](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L57-L57)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task? Drilling.Common.Alarm.CAlarmManager._monitoringTask |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Threading.Tasks.Task? |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_monitoringError` · L58–58

[Drilling.Common/Alarm/CAlarmManager.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L58-L58)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Alarm.CAlarmManager._monitoringError |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 58 | variable-initializer | 변수의 초기값을 지정합니다: _monitoringError = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L61–65

[Drilling.Common/Alarm/CAlarmManager.cs:61–65](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L61-L65)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Alarm.CAlarmManager.CAlarmManager(Drilling.Common.Alarm.IAlarmHistoryStore?, System.Func<System.DateTimeOffset>?) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| history | Drilling.Common.Alarm.IAlarmHistoryStore? | None | True / null |
| now | System.Func<System.DateTimeOffset>? | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Managers/CManager.cs:81–81](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Managers/CManager.cs#L81-L81) | new CAlarmManager | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 63 | assignment | 값을 대상에 대입합니다: _history = history |
| 64 | assignment | 값을 대상에 대입합니다: _now = now ?? (() => DateTimeOffset.Now) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Build` · L69–94

[Drilling.Common/Alarm/CAlarmManager.cs:69–94](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L69-L94)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Alarm.ST_ALARM_DATA> Drilling.Common.Alarm.CAlarmManager.Build(Drilling.Common.Managers.ST_DEVICE_STATUS, Drilling.Common.InterLock.ST_INTERLOCK_SUMMARY) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Alarm.ST_ALARM_DATA> |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| status | Drilling.Common.Managers.ST_DEVICE_STATUS | None | False /  |
| interLock | Drilling.Common.InterLock.ST_INTERLOCK_SUMMARY | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Alarm/CAlarmManager.cs:460–460](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L460-L460) | Build | False |
| [Drilling.Common/Alarm/CAlarmManager.cs:463–463](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L463-L463) | Build | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 71 | new List<ST_ALARM_CANDIDATE> | resolved | System.Collections.Generic.List<Drilling.Common.Alarm.CAlarmManager.ST_ALARM_CANDIDATE>.List() |
| 72 | AddInterLockAlarms | resolved | void Drilling.Common.Alarm.CAlarmManager.AddInterLockAlarms(System.Collections.Generic.ICollection<Drilling.Common.Alarm.CAlarmManager.ST_ALARM_CANDIDATE>, Drilling.Common.InterLock.ST_INTERLOCK_SUMMARY) · Drilling.Common/Alarm/CAlarmManager.cs:96 |
| 78 | status.Motors.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS>.Where<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS>(System.Func<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS, bool>) |
| 80 | candidates.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Alarm.CAlarmManager.ST_ALARM_CANDIDATE>.Add(Drilling.Common.Alarm.CAlarmManager.ST_ALARM_CANDIDATE) |
| 80 | new ST_ALARM_CANDIDATE | resolved | Drilling.Common.Alarm.CAlarmManager.ST_ALARM_CANDIDATE.ST_ALARM_CANDIDATE(int, Drilling.Common.Alarm.EN_ALARM_LEVEL, string, string, string, string) · Drilling.Common/Alarm/CAlarmManager.cs:140 |
| 80 | GetStationNameFromAxis | resolved | string Drilling.Common.Alarm.CAlarmManager.GetStationNameFromAxis(string) · Drilling.Common/Alarm/CAlarmManager.cs:127 |
| 85 | candidates.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Alarm.CAlarmManager.ST_ALARM_CANDIDATE>.Add(Drilling.Common.Alarm.CAlarmManager.ST_ALARM_CANDIDATE) |
| 85 | new ST_ALARM_CANDIDATE | resolved | Drilling.Common.Alarm.CAlarmManager.ST_ALARM_CANDIDATE.ST_ALARM_CANDIDATE(int, Drilling.Common.Alarm.EN_ALARM_LEVEL, string, string, string, string) · Drilling.Common/Alarm/CAlarmManager.cs:140 |
| 90 | AddCurrent | resolved | bool Drilling.Common.Alarm.CAlarmManager.AddCurrent(Drilling.Common.Alarm.ST_ALARM_DATA) · Drilling.Common/Alarm/CAlarmManager.cs:262 |
| 90 | new | resolved | Drilling.Common.Alarm.ST_ALARM_DATA.ST_ALARM_DATA(int, Drilling.Common.Alarm.EN_ALARM_LEVEL, string, string, System.DateTimeOffset, string, string) · Drilling.Common/Alarm/CAlarmManager.cs:620 |
| 90 | _now | resolved · 동적 구현 선택 가능 | System.DateTimeOffset System.Func<System.DateTimeOffset>.Invoke() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<ST_ALARM_CANDIDATE>() |
| 71 | local-declaration | 지역 변수를 선언합니다: var candidates = new List<ST_ALARM_CANDIDATE>(); |
| 71 | variable-initializer | 변수의 초기값을 지정합니다: candidates = new List<ST_ALARM_CANDIDATE>() |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddInterLockAlarms(candidates, interLock) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: status.Motors.Where(IsAlarmOn) |
| 78 | foreach | 컬렉션 요소를 순회합니다: foreach (var axis in status.Motors.Where(IsAlarmOn)) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Add(new ST_ALARM_CANDIDATE(24001, EN_ALARM_LEVEL.Warning, $"{axis.AxisId} axis alarm", "Reset axis alarm and confirm servo state", "MOTION", GetStationNameFromAxis(axis.AxisId))) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_ALARM_CANDIDATE(24001, EN_ALARM_LEVEL.Warning, $"{axis.AxisId} axis alarm", "Reset axis alarm and confirm servo state", "MOTION", GetStationNameFromAxis(axis.AxisId)) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetStationNameFromAxis(axis.AxisId) |
| 83 | if | 조건에 따라 분기합니다: if (status.Bet.AlarmOn) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Add(new ST_ALARM_CANDIDATE(25001, EN_ALARM_LEVEL.Warning, "BET alarm is active", "Check beam expander controller and reset alarm", "BET", "COMMON")) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_ALARM_CANDIDATE(25001, EN_ALARM_LEVEL.Warning, "BET alarm is active", "Check beam expander controller and reset alarm", "BET", "COMMON") |
| 88 | foreach | 컬렉션 요소를 순회합니다: foreach (var alarm in candidates) |
| 90 | assignment | 값을 대상에 대입합니다: Group = alarm.Device |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddCurrent(new(alarm.Code, alarm.Severity, alarm.Message, alarm.RecoveryAction, _now(), alarm.Device, alarm.StationName) { Group = alarm.Device }) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(alarm.Code, alarm.Severity, alarm.Message, alarm.RecoveryAction, _now(), alarm.Device, alarm.StationName) { Group = alarm.Device } |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _now() |
| 93 | return | 호출자에게 값 또는 제어를 반환합니다: return CurAlarm; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Build"]
 N0["L78 foreach"]
 M -->|포함| N0
 N1["L83 if"]
 M -->|포함| N1
 N2["L88 foreach"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `IsAlarmOn` · L73–76

[Drilling.Common/Alarm/CAlarmManager.cs:73–76](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L73-L76)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool IsAlarmOn(Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 75 | return | 호출자에게 값 또는 제어를 반환합니다: return axis.AlarmOn; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AddInterLockAlarms` · L96–125

[Drilling.Common/Alarm/CAlarmManager.cs:96–125](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L96-L125)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Alarm.CAlarmManager.AddInterLockAlarms(System.Collections.Generic.ICollection<Drilling.Common.Alarm.CAlarmManager.ST_ALARM_CANDIDATE>, Drilling.Common.InterLock.ST_INTERLOCK_SUMMARY) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| alarms | System.Collections.Generic.ICollection<Drilling.Common.Alarm.CAlarmManager.ST_ALARM_CANDIDATE> | None | False /  |
| interLock | Drilling.Common.InterLock.ST_INTERLOCK_SUMMARY | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Alarm/CAlarmManager.cs:72–72](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L72-L72) | AddInterLockAlarms | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 104 | interLock.Items.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.InterLock.ST_INTERLOCK_ITEM> System.Collections.Generic.IEnumerable<Drilling.Common.InterLock.ST_INTERLOCK_ITEM>.Where<Drilling.Common.InterLock.ST_INTERLOCK_ITEM>(System.Func<Drilling.Common.InterLock.ST_INTERLOCK_ITEM, bool>) |
| 106 | InterLockAlarmRules.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Alarm.CAlarmManager.ST_ALARM_RULE>.TryGetValue(string, out Drilling.Common.Alarm.CAlarmManager.ST_ALARM_RULE) |
| 113 | (axisMessages ??= []).Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 116 | alarms.Add | resolved · 동적 구현 선택 가능 | void System.Collections.Generic.ICollection<Drilling.Common.Alarm.CAlarmManager.ST_ALARM_CANDIDATE>.Add(Drilling.Common.Alarm.CAlarmManager.ST_ALARM_CANDIDATE) |
| 116 | new ST_ALARM_CANDIDATE | resolved | Drilling.Common.Alarm.CAlarmManager.ST_ALARM_CANDIDATE.ST_ALARM_CANDIDATE(int, Drilling.Common.Alarm.EN_ALARM_LEVEL, string, string, string, string) · Drilling.Common/Alarm/CAlarmManager.cs:140 |
| 122 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 123 | alarms.Add | resolved · 동적 구현 선택 가능 | void System.Collections.Generic.ICollection<Drilling.Common.Alarm.CAlarmManager.ST_ALARM_CANDIDATE>.Add(Drilling.Common.Alarm.CAlarmManager.ST_ALARM_CANDIDATE) |
| 123 | new ST_ALARM_CANDIDATE | resolved | Drilling.Common.Alarm.CAlarmManager.ST_ALARM_CANDIDATE.ST_ALARM_CANDIDATE(int, Drilling.Common.Alarm.EN_ALARM_LEVEL, string, string, string, string) · Drilling.Common/Alarm/CAlarmManager.cs:140 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 103 | local-declaration | 지역 변수를 선언합니다: List<string>? axisMessages = null; |
| 103 | variable-initializer | 변수의 초기값을 지정합니다: axisMessages = null |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: interLock.Items.Where(ShouldIncludeItem) |
| 104 | foreach | 컬렉션 요소를 순회합니다: foreach (var item in interLock.Items.Where(ShouldIncludeItem)) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InterLockAlarmRules.TryGetValue(item.Signal, out var rule) |
| 106 | if | 조건에 따라 분기합니다: if (!InterLockAlarmRules.TryGetValue(item.Signal, out var rule)) |
| 108 | continue | 다음 반복으로 진행합니다: continue; |
| 111 | if | 조건에 따라 분기합니다: if (rule.Code == AxisPositionRangeCode) |
| 113 | assignment | 값을 대상에 대입합니다: axisMessages ??= [] |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (axisMessages ??= []).Add(item.Detail) |
| 114 | continue | 다음 반복으로 진행합니다: continue; |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: alarms.Add(new ST_ALARM_CANDIDATE(rule.Code, rule.Severity, item.Detail, rule.RecoveryAction, rule.Device, rule.StationName)) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_ALARM_CANDIDATE(rule.Code, rule.Severity, item.Detail, rule.RecoveryAction, rule.Device, rule.StationName) |
| 119 | if | 조건에 따라 분기합니다: if (axisMessages is not null) |
| 121 | local-declaration | 지역 변수를 선언합니다: var rule = InterLockAlarmRules[CInterLockManager.AxisPositionRangeSignal]; |
| 121 | variable-initializer | 변수의 초기값을 지정합니다: rule = InterLockAlarmRules[CInterLockManager.AxisPositionRangeSignal] |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("\n", axisMessages) |
| 122 | local-declaration | 지역 변수를 선언합니다: var message = $"축 위치 허용 범위 초과 ({axisMessages.Count}축)\n" + string.Join("\n", axisMessages); |
| 122 | variable-initializer | 변수의 초기값을 지정합니다: message = $"축 위치 허용 범위 초과 ({axisMessages.Count}축)\n" + string.Join("\n", axisMessages) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: alarms.Add(new ST_ALARM_CANDIDATE(rule.Code, rule.Severity, message, rule.RecoveryAction, rule.Device, rule.StationName)) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_ALARM_CANDIDATE(rule.Code, rule.Severity, message, rule.RecoveryAction, rule.Device, rule.StationName) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AddInterLockAlarms"]
 N0["L104 foreach"]
 M -->|포함| N0
 N1["L106 if"]
 N0 -->|포함| N1
 N2["L111 if"]
 N0 -->|포함| N2
 N3["L119 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ShouldIncludeItem` · L98–101

[Drilling.Common/Alarm/CAlarmManager.cs:98–101](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L98-L101)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool ShouldIncludeItem(Drilling.Common.InterLock.ST_INTERLOCK_ITEM) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| item | Drilling.Common.InterLock.ST_INTERLOCK_ITEM | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 100 | return | 호출자에게 값 또는 제어를 반환합니다: return item.Level != EN_INTERLOCK_LEVEL.Ok; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetStationNameFromAxis` · L127–137

[Drilling.Common/Alarm/CAlarmManager.cs:127–137](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L127-L137)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Alarm.CAlarmManager.GetStationNameFromAxis(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axisId | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Alarm/CAlarmManager.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L80-L80) | GetStationNameFromAxis | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 129 | axisId.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 129 | axisId.Trim | resolved | string string.Trim() |
| 130 | normalized.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 132 | normalized.Split | resolved | string[] string.Split(char, System.StringSplitOptions) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: axisId.Trim().ToUpperInvariant() |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: axisId.Trim() |
| 129 | local-declaration | 지역 변수를 선언합니다: var normalized = axisId.Trim().ToUpperInvariant(); |
| 129 | variable-initializer | 변수의 초기값을 지정합니다: normalized = axisId.Trim().ToUpperInvariant() |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: normalized.StartsWith("SCANNER_", StringComparison.OrdinalIgnoreCase) |
| 130 | if | 조건에 따라 분기합니다: if (normalized.StartsWith("SCANNER_", StringComparison.OrdinalIgnoreCase)) |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: normalized.Split('_', StringSplitOptions.RemoveEmptyEntries) |
| 132 | local-declaration | 지역 변수를 선언합니다: var parts = normalized.Split('_', StringSplitOptions.RemoveEmptyEntries); |
| 132 | variable-initializer | 변수의 초기값을 지정합니다: parts = normalized.Split('_', StringSplitOptions.RemoveEmptyEntries) |
| 133 | conditional-expression | 조건에 따라 결과식을 선택합니다: parts.Length >= 2 ? $"SCANNER_{parts[1]}" : "DRILLING" |
| 133 | return | 호출자에게 값 또는 제어를 반환합니다: return parts.Length >= 2 ? $"SCANNER_{parts[1]}" : "DRILLING"; |
| 136 | return | 호출자에게 값 또는 제어를 반환합니다: return "DRILLING"; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetStationNameFromAxis"]
 N0["L130 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetDefinitionsSnapshot` · L141–141

[Drilling.Common/Alarm/CAlarmManager.cs:141–141](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L141-L141)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Alarm.ST_ALARM_DEFINITION_SNAPSHOT Drilling.Common.Alarm.CAlarmManager.GetDefinitionsSnapshot() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.Common.Alarm.ST_ALARM_DEFINITION_SNAPSHOT |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Alarm/CAlarmManager.cs:194–194](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L194-L194) | GetDefinitionsSnapshot | False |
| [Drilling.Common/Alarm/CAlarmManager.cs:243–243](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L243-L243) | GetDefinitionsSnapshot | False |
| [Drilling.Common/Alarm/CAlarmManager.cs:251–251](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L251-L251) | GetDefinitionsSnapshot | False |
| [Drilling.Common/Alarm/CAlarmManager.cs:257–257](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L257-L257) | GetDefinitionsSnapshot | False |
| [Drilling.UI/Menu/Menus/CMenuAlarm.cs:166–166](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuAlarm.cs#L166-L166) | alarmManager.GetDefinitionsSnapshot | False |
| [Drilling.UI/Menu/Menus/CMenuAlarm.cs:534–534](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuAlarm.cs#L534-L534) | _alarms.GetDefinitionsSnapshot | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 141 | Volatile.Read | resolved | Drilling.Common.Alarm.ST_ALARM_DEFINITION_SNAPSHOT System.Threading.Volatile.Read<Drilling.Common.Alarm.ST_ALARM_DEFINITION_SNAPSHOT>(ref readonly Drilling.Common.Alarm.ST_ALARM_DEFINITION_SNAPSHOT) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Read(ref _definitions) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InitializeDefinitions` · L142–155

[Drilling.Common/Alarm/CAlarmManager.cs:142–155](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L142-L155)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Alarm.ST_ALARM_DEFINITION_SNAPSHOT Drilling.Common.Alarm.CAlarmManager.InitializeDefinitions(Drilling.Common.Alarm.CAlarmListFileBase) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.Common.Alarm.ST_ALARM_DEFINITION_SNAPSHOT |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| file | Drilling.Common.Alarm.CAlarmListFileBase | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Managers/CManager.cs:87–87](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Managers/CManager.cs#L87-L87) | _alarmManager.InitializeDefinitions | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 144 | ArgumentNullException.ThrowIfNull | resolved | void System.ArgumentNullException.ThrowIfNull(object?, string?) |
| 145 | Volatile.Write | resolved | void System.Threading.Volatile.Write(ref bool, bool) |
| 152 | LoadDefinitionsLocked | resolved | void Drilling.Common.Alarm.CAlarmManager.LoadDefinitionsLocked(Drilling.Common.Alarm.CAlarmListFileBase) · Drilling.Common/Alarm/CAlarmManager.cs:157 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ArgumentNullException.ThrowIfNull(file) |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Write(ref _definitionInitializationRequested, true) |
| 146 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_definitionLock) |
| 148 | if | 조건에 따라 분기합니다: if (_definitionsInitialized) |
| 149 | return | 호출자에게 값 또는 제어를 반환합니다: return _definitions; |
| 150 | assignment | 값을 대상에 대입합니다: _definitionFile = file |
| 151 | assignment | 값을 대상에 대입합니다: _definitionRetriesRemaining = 2 |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadDefinitionsLocked(file) |
| 153 | return | 호출자에게 값 또는 제어를 반환합니다: return _definitions; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["InitializeDefinitions"]
 N0["L146 lock"]
 M -->|포함| N0
 N1["L148 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LoadDefinitionsLocked` · L157–190

[Drilling.Common/Alarm/CAlarmManager.cs:157–190](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L157-L190)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Alarm.CAlarmManager.LoadDefinitionsLocked(Drilling.Common.Alarm.CAlarmListFileBase) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| file | Drilling.Common.Alarm.CAlarmListFileBase | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Alarm/CAlarmManager.cs:152–152](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L152-L152) | LoadDefinitionsLocked | False |
| [Drilling.Common/Alarm/CAlarmManager.cs:217–217](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L217-L217) | LoadDefinitionsLocked | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 161 | new HashSet<int> | resolved | System.Collections.Generic.HashSet<int>.HashSet() |
| 162 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 163 | file.Load().Select(row => { var level = row.Level?.Trim().ToUpperInvariant(); var id = row.Id?.Trim(); if (level is not ("HEAVY" or "LIGHT")) throw new InvalidDataException($"알람 {row.Code}: LEVEL은 HEAVY 또는 LIGHT여야 합니다."); if (string.IsNullOrEmpty(id) &#124;&#124; !codes.Add(row.Code) &#124;&#124; !ids.Add(id)) throw new InvalidDataException($"알람 {row.Code}: CODE/ID가 중… | resolved | Drilling.Common.Alarm.ST_ALARM_DEFINITION[] System.Collections.Generic.IEnumerable<Drilling.Common.Alarm.ST_ALARM_DEFINITION>.ToArray<Drilling.Common.Alarm.ST_ALARM_DEFINITION>() |
| 163 | file.Load().Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Alarm.ST_ALARM_DEFINITION> System.Collections.Generic.IEnumerable<Drilling.Common.Alarm.ST_ALARM_DEFINITION>.Select<Drilling.Common.Alarm.ST_ALARM_DEFINITION, Drilling.Common.Alarm.ST_ALARM_DEFINITION>(System.Func<Drilling.Common.Alarm.ST_ALARM_DEFINITION, Drilling.Common.Alarm.ST_ALARM_DEFINITION>) |
| 163 | file.Load | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Alarm.ST_ALARM_DEFINITION> Drilling.Common.Alarm.CAlarmListFileBase.Load() · Drilling.Common/Alarm/CAlarmManager.cs:603 |
| 165 | .Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 165 | .Trim | resolved | string string.Trim() |
| 166 | .Trim | resolved | string string.Trim() |
| 168 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 169 | string.IsNullOrEmpty | resolved | bool string.IsNullOrEmpty(string?) |
| 169 | codes.Add | resolved | bool System.Collections.Generic.HashSet<int>.Add(int) |
| 169 | ids.Add | resolved | bool System.Collections.Generic.HashSet<string>.Add(string) |
| 170 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 178 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 179 | Volatile.Write | resolved | void System.Threading.Volatile.Write<Drilling.Common.Alarm.ST_ALARM_DEFINITION_SNAPSHOT>(ref Drilling.Common.Alarm.ST_ALARM_DEFINITION_SNAPSHOT, Drilling.Common.Alarm.ST_ALARM_DEFINITION_SNAPSHOT) |
| 179 | new | resolved | Drilling.Common.Alarm.ST_ALARM_DEFINITION_SNAPSHOT.ST_ALARM_DEFINITION_SNAPSHOT(System.Collections.Generic.IReadOnlyList<Drilling.Common.Alarm.ST_ALARM_DEFINITION>, string) · Drilling.Common/Alarm/CAlarmManager.cs:606 |
| 179 | Array.AsReadOnly | resolved | System.Collections.ObjectModel.ReadOnlyCollection<Drilling.Common.Alarm.ST_ALARM_DEFINITION> System.Array.AsReadOnly<Drilling.Common.Alarm.ST_ALARM_DEFINITION>(Drilling.Common.Alarm.ST_ALARM_DEFINITION[]) |
| 187 | Volatile.Write | resolved | void System.Threading.Volatile.Write<Drilling.Common.Alarm.ST_ALARM_DEFINITION_SNAPSHOT>(ref Drilling.Common.Alarm.ST_ALARM_DEFINITION_SNAPSHOT, Drilling.Common.Alarm.ST_ALARM_DEFINITION_SNAPSHOT) |
| 187 | new | resolved | Drilling.Common.Alarm.ST_ALARM_DEFINITION_SNAPSHOT.ST_ALARM_DEFINITION_SNAPSHOT(System.Collections.Generic.IReadOnlyList<Drilling.Common.Alarm.ST_ALARM_DEFINITION>, string) · Drilling.Common/Alarm/CAlarmManager.cs:606 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 159 | try | 예외 처리 범위입니다: try |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<int>() |
| 161 | local-declaration | 지역 변수를 선언합니다: var codes = new HashSet<int>(); |
| 161 | variable-initializer | 변수의 초기값을 지정합니다: codes = new HashSet<int>() |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.OrdinalIgnoreCase) |
| 162 | local-declaration | 지역 변수를 선언합니다: var ids = new HashSet<string>(StringComparer.OrdinalIgnoreCase); |
| 162 | variable-initializer | 변수의 초기값을 지정합니다: ids = new HashSet<string>(StringComparer.OrdinalIgnoreCase) |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: file.Load() |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: file.Load().Select(row => { var level = row.Level?.Trim().ToUpperInvariant(); var id = row.Id?.Trim(); if (level is not ("HEAVY" or "LIGHT")) throw new InvalidDataException($"알람 {row.Code}: LEVEL은 HEAVY 또는 LIGHT여야 합니다.")… |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: file.Load().Select(row => { var level = row.Level?.Trim().ToUpperInvariant(); var id = row.Id?.Trim(); if (level is not ("HEAVY" or "LIGHT")) throw new InvalidDataException($"알람 {row.Code}: LEVEL은 HEAVY 또는 LIGHT여야 합니다.")… |
| 163 | local-declaration | 지역 변수를 선언합니다: var rows = file.Load().Select(row => { var level = row.Level?.Trim().ToUpperInvariant(); var id = row.Id?.Trim(); if (level is not ("HEAVY" or "LIGHT")) throw new InvalidDataException($"알람 {row.Code}: LEVEL은 HEAVY 또는 LIGHT여야 합니다." |
| 163 | variable-initializer | 변수의 초기값을 지정합니다: rows = file.Load().Select(row => { var level = row.Level?.Trim().ToUpperInvariant(); var id = row.Id?.Trim(); if (level is not ("HEAVY" or "LIGHT")) throw new InvalidDataException($"알람 {row.Code}: LEVEL은 HEAVY 또는 LIGHT여야 합니다."); i |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Trim().ToUpperInvariant() |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Trim() |
| 165 | local-declaration | 지역 변수를 선언합니다: var level = row.Level?.Trim().ToUpperInvariant(); |
| 165 | variable-initializer | 변수의 초기값을 지정합니다: level = row.Level?.Trim().ToUpperInvariant() |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Trim() |
| 166 | local-declaration | 지역 변수를 선언합니다: var id = row.Id?.Trim(); |
| 166 | variable-initializer | 변수의 초기값을 지정합니다: id = row.Id?.Trim() |
| 167 | if | 조건에 따라 분기합니다: if (level is not ("HEAVY" or "LIGHT")) |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"알람 {row.Code}: LEVEL은 HEAVY 또는 LIGHT여야 합니다.") |
| 168 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"알람 {row.Code}: LEVEL은 HEAVY 또는 LIGHT여야 합니다."); |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrEmpty(id) |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: codes.Add(row.Code) |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ids.Add(id) |
| 169 | if | 조건에 따라 분기합니다: if (string.IsNullOrEmpty(id) &#124;&#124; !codes.Add(row.Code) &#124;&#124; !ids.Add(id)) |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"알람 {row.Code}: CODE/ID가 중복되었거나 ID가 비어 있습니다.") |
| 170 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"알람 {row.Code}: CODE/ID가 중복되었거나 ID가 비어 있습니다."); |
| 171 | return | 호출자에게 값 또는 제어를 반환합니다: return row with { Id = id, Level = level }; |
| 173 | assignment | 값을 대상에 대입합니다: Id = id |
| 174 | assignment | 값을 대상에 대입합니다: Level = level |
| 177 | if | 조건에 따라 분기합니다: if (rows.Length == 0) |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("알람 정의 목록이 비어 있습니다.") |
| 178 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("알람 정의 목록이 비어 있습니다."); |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Write(ref _definitions, new(Array.AsReadOnly(rows), "")) |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(Array.AsReadOnly(rows), "") |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Array.AsReadOnly(rows) |
| 181 | assignment | 값을 대상에 대입합니다: _definitionsInitialized = true |
| 182 | assignment | 값을 대상에 대입합니다: _definitionFile = null |
| 183 | assignment | 값을 대상에 대입합니다: _definitionRetriesRemaining = 0 |
| 185 | catch | 지정 예외를 처리합니다: catch (Exception exception) |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Write(ref _definitions, new(_definitions.Rows, exception.Message)) |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(_definitions.Rows, exception.Message) |
| 188 | assignment | 값을 대상에 대입합니다: _nextDefinitionRetryAt = Environment.TickCount64 + 1000 |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["LoadDefinitionsLocked"]
 N0["L159 try"]
 M -->|포함| N0
 N1["L167 if"]
 N0 -->|포함| N1
 N2["L169 if"]
 N0 -->|포함| N2
 N3["L177 if"]
 N0 -->|포함| N3
 N4["L185 catch"]
 N0 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RetryDefinitionInitialization` · L192–228

[Drilling.Common/Alarm/CAlarmManager.cs:192–228](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L192-L228)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Alarm.CAlarmManager.RetryDefinitionInitialization() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Alarm/CAlarmManager.cs:529–529](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L529-L529) | RetryDefinitionInitialization | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 194 | GetDefinitionsSnapshot | resolved | Drilling.Common.Alarm.ST_ALARM_DEFINITION_SNAPSHOT Drilling.Common.Alarm.CAlarmManager.GetDefinitionsSnapshot() · Drilling.Common/Alarm/CAlarmManager.cs:141 |
| 198 | global::System.Threading.Monitor.TryEnter | resolved | bool System.Threading.Monitor.TryEnter(object) |
| 212 | Task.Run | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Run(System.Action) |
| 217 | LoadDefinitionsLocked | resolved | void Drilling.Common.Alarm.CAlarmManager.LoadDefinitionsLocked(Drilling.Common.Alarm.CAlarmListFileBase) · Drilling.Common/Alarm/CAlarmManager.cs:157 |
| 226 | global::System.Threading.Monitor.Exit | resolved | void System.Threading.Monitor.Exit(object) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetDefinitionsSnapshot() |
| 194 | local-declaration | 지역 변수를 선언합니다: var snapshot = GetDefinitionsSnapshot(); |
| 194 | variable-initializer | 변수의 초기값을 지정합니다: snapshot = GetDefinitionsSnapshot() |
| 195 | if | 조건에 따라 분기합니다: if (snapshot.Error == "" && snapshot.Rows.Count > 0) |
| 196 | return | 호출자에게 값 또는 제어를 반환합니다: return ""; |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: global::System.Threading.Monitor.TryEnter(_definitionLock) |
| 198 | if | 조건에 따라 분기합니다: if (!global::System.Threading.Monitor.TryEnter(_definitionLock)) |
| 199 | return | 호출자에게 값 또는 제어를 반환합니다: return snapshot.Error; |
| 200 | try | 예외 처리 범위입니다: try |
| 202 | if | 조건에 따라 분기합니다: if (_definitionsInitialized) |
| 203 | return | 호출자에게 값 또는 제어를 반환합니다: return ""; |
| 204 | local-declaration | 지역 변수를 선언합니다: var file = _definitionFile; |
| 204 | variable-initializer | 변수의 초기값을 지정합니다: file = _definitionFile |
| 205 | if | 조건에 따라 분기합니다: if (file is null) |
| 206 | return | 호출자에게 값 또는 제어를 반환합니다: return _definitions.Error; |
| 209 | if | 조건에 따라 분기합니다: if (_definitionRetriesRemaining > 0 && _definitionRetryTask?.IsCompleted != false && Environment.TickCount64 >= _nextDefinitionRetryAt) |
| 212 | assignment | 값을 대상에 대입합니다: _definitionRetryTask = Task.Run(() => { lock (_definitionLock) { if (!_definitionsInitialized) LoadDefinitionsLocked(file); } }) |
| 212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => { lock (_definitionLock) { if (!_definitionsInitialized) LoadDefinitionsLocked(file); } }) |
| 214 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_definitionLock) |
| 216 | if | 조건에 따라 분기합니다: if (!_definitionsInitialized) |
| 217 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadDefinitionsLocked(file) |
| 222 | return | 호출자에게 값 또는 제어를 반환합니다: return _definitions.Error; |
| 224 | finally | 종료 정리 구간입니다: finally |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: global::System.Threading.Monitor.Exit(_definitionLock) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RetryDefinitionInitialization"]
 N0["L195 if"]
 M -->|포함| N0
 N1["L198 if"]
 M -->|포함| N1
 N2["L200 try"]
 M -->|포함| N2
 N3["L202 if"]
 N2 -->|포함| N3
 N4["L205 if"]
 N2 -->|포함| N4
 N5["L209 if"]
 N2 -->|포함| N5
 N6["L214 lock"]
 N5 -->|포함| N6
 N7["L216 if"]
 N6 -->|포함| N7
 N8["L224 finally"]
 N2 -->|포함| N8
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EnsureDefinitionsRequested` · L230–234

[Drilling.Common/Alarm/CAlarmManager.cs:230–234](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L230-L234)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Alarm.CAlarmManager.EnsureDefinitionsRequested() |
| 접근/수식자 | Internal / internal |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Alarm/CAlarmManager.cs:440–440](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L440-L440) | EnsureDefinitionsRequested | False |
| [Drilling.Common/Alarm/CAlarmManager.cs:481–481](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L481-L481) | EnsureDefinitionsRequested | False |
| [Drilling.Common/Managers/CManager.cs:269–269](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Managers/CManager.cs#L269-L269) | _alarmManager.EnsureDefinitionsRequested | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 232 | Volatile.Read | resolved | bool System.Threading.Volatile.Read(ref readonly bool) |
| 233 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 232 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Read(ref _definitionInitializationRequested) |
| 232 | if | 조건에 따라 분기합니다: if (!Volatile.Read(ref _definitionInitializationRequested)) |
| 233 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("알람 정의 초기화가 필요합니다. InitializeDefinitions 호출 후 감시를 시작해 주세요.") |
| 233 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("알람 정의 초기화가 필요합니다. InitializeDefinitions 호출 후 감시를 시작해 주세요."); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["EnsureDefinitionsRequested"]
 N0["L232 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `NotificationError` · L236–236

[Drilling.Common/Alarm/CAlarmManager.cs:236–236](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L236-L236)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Alarm.CAlarmManager.NotificationError |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 236 | Volatile.Read | resolved | string System.Threading.Volatile.Read<string>(ref readonly string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Read(ref _notificationError) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CurAlarm` · L237–237

[Drilling.Common/Alarm/CAlarmManager.cs:237–237](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L237-L237)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Alarm.ST_ALARM_DATA> Drilling.Common.Alarm.CAlarmManager.CurAlarm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Alarm.ST_ALARM_DATA> |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 237 | GetCurrentSnapshot | resolved | Drilling.Common.Alarm.ST_CURRENT_ALARM_SNAPSHOT Drilling.Common.Alarm.CAlarmManager.GetCurrentSnapshot() · Drilling.Common/Alarm/CAlarmManager.cs:239 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetCurrentSnapshot() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetCurrentSnapshot` · L239–239

[Drilling.Common/Alarm/CAlarmManager.cs:239–239](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L239-L239)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Alarm.ST_CURRENT_ALARM_SNAPSHOT Drilling.Common.Alarm.CAlarmManager.GetCurrentSnapshot() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.Common.Alarm.ST_CURRENT_ALARM_SNAPSHOT |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Alarm/CAlarmManager.cs:237–237](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L237-L237) | GetCurrentSnapshot | False |
| [Drilling.UI/CRootView.cs:3256–3256](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/CRootView.cs#L3256-L3256) | _alarmManager.GetCurrentSnapshot | False |
| [Drilling.UI/Menu/Menus/CMenuAlarm.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuAlarm.cs#L39-L39) | alarmManager.GetCurrentSnapshot | False |
| [Drilling.UI/Popup/CAlarmPopupDialog.xaml.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Popup/CAlarmPopupDialog.xaml.cs#L93-L93) | alarms.GetCurrentSnapshot | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 239 | Volatile.Read | resolved | Drilling.Common.Alarm.ST_CURRENT_ALARM_SNAPSHOT System.Threading.Volatile.Read<Drilling.Common.Alarm.ST_CURRENT_ALARM_SNAPSHOT>(ref readonly Drilling.Common.Alarm.ST_CURRENT_ALARM_SNAPSHOT) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Read(ref _current) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetSequenceFailure` · L240–247

[Drilling.Common/Alarm/CAlarmManager.cs:240–247](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L240-L247)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Alarm.CAlarmManager.SetSequenceFailure(Drilling.Common.Alarm.CSequenceFailureException) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| failure | Drilling.Common.Alarm.CSequenceFailureException | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 243 | GetDefinitionsSnapshot | resolved | Drilling.Common.Alarm.ST_ALARM_DEFINITION_SNAPSHOT Drilling.Common.Alarm.CAlarmManager.GetDefinitionsSnapshot() · Drilling.Common/Alarm/CAlarmManager.cs:141 |
| 244 | rows.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Alarm.ST_ALARM_DEFINITION>.Any<Drilling.Common.Alarm.ST_ALARM_DEFINITION>(System.Func<Drilling.Common.Alarm.ST_ALARM_DEFINITION, bool>) |
| 245 | rows.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Alarm.ST_ALARM_DEFINITION>.Any<Drilling.Common.Alarm.ST_ALARM_DEFINITION>(System.Func<Drilling.Common.Alarm.ST_ALARM_DEFINITION, bool>) |
| 246 | SetAlarm | resolved | bool Drilling.Common.Alarm.CAlarmManager.SetAlarm(string) · Drilling.Common/Alarm/CAlarmManager.cs:255 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 243 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetDefinitionsSnapshot() |
| 243 | local-declaration | 지역 변수를 선언합니다: var rows = GetDefinitionsSnapshot().Rows; |
| 243 | variable-initializer | 변수의 초기값을 지정합니다: rows = GetDefinitionsSnapshot().Rows |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Any(row => row.Id == failure.AlarmId) |
| 244 | conditional-expression | 조건에 따라 결과식을 선택합니다: rows.Any(row => row.Id == failure.AlarmId) ? failure.AlarmId : rows.Any(row => row.Id == $"SEQ_{failure.Scenario}_NG") ? $"SEQ_{failure.Scenario}_NG" : "SEQ_AUTO_NG" |
| 244 | local-declaration | 지역 변수를 선언합니다: var id = rows.Any(row => row.Id == failure.AlarmId) ? failure.AlarmId : rows.Any(row => row.Id == $"SEQ_{failure.Scenario}_NG") ? $"SEQ_{failure.Scenario}_NG" : "SEQ_AUTO_NG"; |
| 244 | variable-initializer | 변수의 초기값을 지정합니다: id = rows.Any(row => row.Id == failure.AlarmId) ? failure.AlarmId : rows.Any(row => row.Id == $"SEQ_{failure.Scenario}_NG") ? $"SEQ_{failure.Scenario}_NG" : "SEQ_AUTO_NG" |
| 245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Any(row => row.Id == $"SEQ_{failure.Scenario}_NG") |
| 245 | conditional-expression | 조건에 따라 결과식을 선택합니다: rows.Any(row => row.Id == $"SEQ_{failure.Scenario}_NG") ? $"SEQ_{failure.Scenario}_NG" : "SEQ_AUTO_NG" |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetAlarm(id) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetAlarm` · L249–253

[Drilling.Common/Alarm/CAlarmManager.cs:249–253](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L249-L253)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Alarm.CAlarmManager.SetAlarm(int) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| code | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Alarm/CAlarmManager.cs:661–661](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L661-L661) | alarms.SetAlarm | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 251 | GetDefinitionsSnapshot().Rows.FirstOrDefault | resolved | Drilling.Common.Alarm.ST_ALARM_DEFINITION? System.Collections.Generic.IEnumerable<Drilling.Common.Alarm.ST_ALARM_DEFINITION>.FirstOrDefault<Drilling.Common.Alarm.ST_ALARM_DEFINITION>(System.Func<Drilling.Common.Alarm.ST_ALARM_DEFINITION, bool>) |
| 251 | GetDefinitionsSnapshot | resolved | Drilling.Common.Alarm.ST_ALARM_DEFINITION_SNAPSHOT Drilling.Common.Alarm.CAlarmManager.GetDefinitionsSnapshot() · Drilling.Common/Alarm/CAlarmManager.cs:141 |
| 251 | new ArgumentException | resolved | System.ArgumentException.ArgumentException(string?, string?) |
| 251 | nameof | unresolved | None |
| 252 | SetAlarm | resolved | bool Drilling.Common.Alarm.CAlarmManager.SetAlarm(Drilling.Common.Alarm.ST_ALARM_DEFINITION) · Drilling.Common/Alarm/CAlarmManager.cs:261 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 251 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetDefinitionsSnapshot().Rows.FirstOrDefault(row => row.Code == code) |
| 251 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetDefinitionsSnapshot() |
| 251 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentException($"등록되지 않은 알람 CODE: {code}", nameof(code)) |
| 251 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(code) |
| 251 | local-declaration | 지역 변수를 선언합니다: var definition = GetDefinitionsSnapshot().Rows.FirstOrDefault(row => row.Code == code) ?? throw new ArgumentException($"등록되지 않은 알람 CODE: {code}", nameof(code)); |
| 251 | throw | 예외를 발생/전달합니다: throw new ArgumentException($"등록되지 않은 알람 CODE: {code}", nameof(code)) |
| 251 | variable-initializer | 변수의 초기값을 지정합니다: definition = GetDefinitionsSnapshot().Rows.FirstOrDefault(row => row.Code == code) ?? throw new ArgumentException($"등록되지 않은 알람 CODE: {code}", nameof(code)) |
| 252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetAlarm(definition) |
| 252 | return | 호출자에게 값 또는 제어를 반환합니다: return SetAlarm(definition); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetAlarm` · L255–259

[Drilling.Common/Alarm/CAlarmManager.cs:255–259](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L255-L259)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Alarm.CAlarmManager.SetAlarm(string) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| id | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Alarm/CAlarmManager.cs:246–246](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L246-L246) | SetAlarm | False |
| [Drilling.Common/Managers/CManager.cs:102–102](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Managers/CManager.cs#L102-L102) | _alarmManager.SetAlarm | False |
| [Drilling.Common/Managers/CManager.cs:148–148](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Managers/CManager.cs#L148-L148) | _alarmManager.SetAlarm | False |
| [Drilling.UI/CRootView.cs:3309–3309](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/CRootView.cs#L3309-L3309) | _alarmManager.SetAlarm | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 257 | GetDefinitionsSnapshot().Rows.FirstOrDefault | resolved | Drilling.Common.Alarm.ST_ALARM_DEFINITION? System.Collections.Generic.IEnumerable<Drilling.Common.Alarm.ST_ALARM_DEFINITION>.FirstOrDefault<Drilling.Common.Alarm.ST_ALARM_DEFINITION>(System.Func<Drilling.Common.Alarm.ST_ALARM_DEFINITION, bool>) |
| 257 | GetDefinitionsSnapshot | resolved | Drilling.Common.Alarm.ST_ALARM_DEFINITION_SNAPSHOT Drilling.Common.Alarm.CAlarmManager.GetDefinitionsSnapshot() · Drilling.Common/Alarm/CAlarmManager.cs:141 |
| 257 | row.Id.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 257 | new ArgumentException | resolved | System.ArgumentException.ArgumentException(string?, string?) |
| 257 | nameof | unresolved | None |
| 258 | SetAlarm | resolved | bool Drilling.Common.Alarm.CAlarmManager.SetAlarm(Drilling.Common.Alarm.ST_ALARM_DEFINITION) · Drilling.Common/Alarm/CAlarmManager.cs:261 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetDefinitionsSnapshot().Rows.FirstOrDefault(row => row.Id.Equals(id, StringComparison.OrdinalIgnoreCase)) |
| 257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetDefinitionsSnapshot() |
| 257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.Id.Equals(id, StringComparison.OrdinalIgnoreCase) |
| 257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentException($"등록되지 않은 알람 ID: {id}", nameof(id)) |
| 257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(id) |
| 257 | local-declaration | 지역 변수를 선언합니다: var definition = GetDefinitionsSnapshot().Rows.FirstOrDefault(row => row.Id.Equals(id, StringComparison.OrdinalIgnoreCase)) ?? throw new ArgumentException($"등록되지 않은 알람 ID: {id}", nameof(id)); |
| 257 | throw | 예외를 발생/전달합니다: throw new ArgumentException($"등록되지 않은 알람 ID: {id}", nameof(id)) |
| 257 | variable-initializer | 변수의 초기값을 지정합니다: definition = GetDefinitionsSnapshot().Rows.FirstOrDefault(row => row.Id.Equals(id, StringComparison.OrdinalIgnoreCase)) ?? throw new ArgumentException($"등록되지 않은 알람 ID: {id}", nameof(id)) |
| 258 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetAlarm(definition) |
| 258 | return | 호출자에게 값 또는 제어를 반환합니다: return SetAlarm(definition); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetAlarm` · L261–261

[Drilling.Common/Alarm/CAlarmManager.cs:261–261](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L261-L261)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Alarm.CAlarmManager.SetAlarm(Drilling.Common.Alarm.ST_ALARM_DEFINITION) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| definition | Drilling.Common.Alarm.ST_ALARM_DEFINITION | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Alarm/CAlarmManager.cs:252–252](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L252-L252) | SetAlarm | False |
| [Drilling.Common/Alarm/CAlarmManager.cs:258–258](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L258-L258) | SetAlarm | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 261 | AddCurrent | resolved | bool Drilling.Common.Alarm.CAlarmManager.AddCurrent(Drilling.Common.Alarm.ST_ALARM_DATA) · Drilling.Common/Alarm/CAlarmManager.cs:262 |
| 261 | new | resolved | Drilling.Common.Alarm.ST_ALARM_DATA.ST_ALARM_DATA(int, Drilling.Common.Alarm.EN_ALARM_LEVEL, string, string, System.DateTimeOffset, string, string) · Drilling.Common/Alarm/CAlarmManager.cs:620 |
| 261 | _now | resolved · 동적 구현 선택 가능 | System.DateTimeOffset System.Func<System.DateTimeOffset>.Invoke() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 261 | assignment | 값을 대상에 대입합니다: Id = definition.Id |
| 261 | assignment | 값을 대상에 대입합니다: Group = definition.Group |
| 261 | assignment | 값을 대상에 대입합니다: CimAddress = definition.CimAddress |
| 261 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddCurrent(new(definition.Code, definition.Level == "LIGHT" ? EN_ALARM_LEVEL.Warning : EN_ALARM_LEVEL.Critical, definition.Cause, definition.Solution, _now(), definition.Group) { Id = definition.Id, Group = definition.Gr… |
| 261 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(definition.Code, definition.Level == "LIGHT" ? EN_ALARM_LEVEL.Warning : EN_ALARM_LEVEL.Critical, definition.Cause, definition.Solution, _now(), definition.Group) { Id = definition.Id, Group = definition.Group, CimAdd… |
| 261 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _now() |
| 261 | conditional-expression | 조건에 따라 결과식을 선택합니다: definition.Level == "LIGHT" ? EN_ALARM_LEVEL.Warning : EN_ALARM_LEVEL.Critical |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AddCurrent` · L262–291

[Drilling.Common/Alarm/CAlarmManager.cs:262–291](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L262-L291)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Alarm.CAlarmManager.AddCurrent(Drilling.Common.Alarm.ST_ALARM_DATA) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| alarm | Drilling.Common.Alarm.ST_ALARM_DATA | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Alarm/CAlarmManager.cs:90–90](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L90-L90) | AddCurrent | False |
| [Drilling.Common/Alarm/CAlarmManager.cs:261–261](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L261-L261) | AddCurrent | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 267 | _curAlarm.TryAdd | resolved | bool System.Collections.Generic.Dictionary<int, Drilling.Common.Alarm.ST_ALARM_DATA>.TryAdd(int, Drilling.Common.Alarm.ST_ALARM_DATA) |
| 269 | PublishCurrent | resolved | void Drilling.Common.Alarm.CAlarmManager.PublishCurrent(long, string) · Drilling.Common/Alarm/CAlarmManager.cs:330 |
| 271 | QueueHistory | resolved | bool Drilling.Common.Alarm.CAlarmManager.QueueHistory(Drilling.Common.Alarm.ST_ALARM_DATA) · Drilling.Common/Alarm/CAlarmManager.cs:350 |
| 274 | Volatile.Write | resolved | void System.Threading.Volatile.Write<string>(ref string, string) |
| 275 | PublishCurrent | resolved | void Drilling.Common.Alarm.CAlarmManager.PublishCurrent(long, string) · Drilling.Common/Alarm/CAlarmManager.cs:330 |
| 285 | PublishCurrent | resolved | void Drilling.Common.Alarm.CAlarmManager.PublishCurrent(long, string) · Drilling.Common/Alarm/CAlarmManager.cs:330 |
| 289 | NotifyCurrentChanged | resolved | void Drilling.Common.Alarm.CAlarmManager.NotifyCurrentChanged() · Drilling.Common/Alarm/CAlarmManager.cs:306 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 265 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_currentLock) |
| 267 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _curAlarm.TryAdd(alarm.Code, alarm) |
| 267 | if | 조건에 따라 분기합니다: if (_curAlarm.TryAdd(alarm.Code, alarm)) |
| 269 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PublishCurrent(_current.OccurrenceVersion + 1, _current.LogError) |
| 271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: QueueHistory(alarm) |
| 271 | if | 조건에 따라 분기합니다: if (!QueueHistory(alarm)) |
| 273 | local-declaration | 지역 변수를 선언합니다: var error = $"알람 {alarm.Code} 로그 저장 대기열 포화: {HistoryQueueCapacity}건. 해당 이력은 저장되지 않았습니다."; |
| 273 | variable-initializer | 변수의 초기값을 지정합니다: error = $"알람 {alarm.Code} 로그 저장 대기열 포화: {HistoryQueueCapacity}건. 해당 이력은 저장되지 않았습니다." |
| 274 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Write(ref _historyError, error) |
| 275 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PublishCurrent(_current.OccurrenceVersion, error) |
| 278 | else | 앞 조건이 거짓인 경로입니다: else |
| 281 | local-declaration | 지역 변수를 선언합니다: var current = _curAlarm[alarm.Code]; |
| 281 | variable-initializer | 변수의 초기값을 지정합니다: current = _curAlarm[alarm.Code] |
| 282 | if | 조건에 따라 분기합니다: if (alarm.Code != AxisPositionRangeCode &#124;&#124; current.Id != alarm.Id &#124;&#124; current.Message == alarm.Message) |
| 283 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 284 | assignment | 값을 대상에 대입합니다: _curAlarm[alarm.Code] = current with { Message = alarm.Message } |
| 284 | assignment | 값을 대상에 대입합니다: Message = alarm.Message |
| 285 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PublishCurrent(_current.OccurrenceVersion, _current.LogError) |
| 289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NotifyCurrentChanged() |
| 290 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AddCurrent"]
 N0["L265 lock"]
 M -->|포함| N0
 N1["L267 if"]
 N0 -->|포함| N1
 N2["L271 if"]
 N1 -->|포함| N2
 N3["L278 else"]
 N1 -->|포함| N3
 N4["L282 if"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Reset` · L293–304

[Drilling.Common/Alarm/CAlarmManager.cs:293–304](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L293-L304)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Alarm.CAlarmManager.Reset() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuAlarm.cs:133–133](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuAlarm.cs#L133-L133) | alarmManager.Reset | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 299 | _curAlarm.Clear | resolved | void System.Collections.Generic.Dictionary<int, Drilling.Common.Alarm.ST_ALARM_DATA>.Clear() |
| 300 | PublishCurrent | resolved | void Drilling.Common.Alarm.CAlarmManager.PublishCurrent(long, string) · Drilling.Common/Alarm/CAlarmManager.cs:330 |
| 303 | NotifyCurrentChanged | resolved | void Drilling.Common.Alarm.CAlarmManager.NotifyCurrentChanged() · Drilling.Common/Alarm/CAlarmManager.cs:306 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 295 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_currentLock) |
| 297 | if | 조건에 따라 분기합니다: if (_curAlarm.Count == 0) |
| 298 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 299 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _curAlarm.Clear() |
| 300 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PublishCurrent(_current.OccurrenceVersion, _current.LogError) |
| 303 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NotifyCurrentChanged() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Reset"]
 N0["L295 lock"]
 M -->|포함| N0
 N1["L297 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NotifyCurrentChanged` · L306–328

[Drilling.Common/Alarm/CAlarmManager.cs:306–328](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L306-L328)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Alarm.CAlarmManager.NotifyCurrentChanged() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Alarm/CAlarmManager.cs:289–289](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L289-L289) | NotifyCurrentChanged | False |
| [Drilling.Common/Alarm/CAlarmManager.cs:303–303](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L303-L303) | NotifyCurrentChanged | False |
| [Drilling.Common/Alarm/CAlarmManager.cs:394–394](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L394-L394) | NotifyCurrentChanged | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 309 | new List<string> | resolved | System.Collections.Generic.List<string>.List() |
| 312 | handlers.GetInvocationList | resolved · 동적 구현 선택 가능 | System.Delegate[] System.MulticastDelegate.GetInvocationList() |
| 316 | handler | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |
| 322 | errors.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 327 | Volatile.Write | resolved | void System.Threading.Volatile.Write<string>(ref string, string) |
| 327 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 308 | local-declaration | 지역 변수를 선언합니다: var handlers = CurrentChanged; |
| 308 | variable-initializer | 변수의 초기값을 지정합니다: handlers = CurrentChanged |
| 309 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<string>() |
| 309 | local-declaration | 지역 변수를 선언합니다: var errors = new List<string>(); |
| 309 | variable-initializer | 변수의 초기값을 지정합니다: errors = new List<string>() |
| 310 | if | 조건에 따라 분기합니다: if (handlers is not null) |
| 312 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: handlers.GetInvocationList() |
| 312 | foreach | 컬렉션 요소를 순회합니다: foreach (Action handler in handlers.GetInvocationList()) |
| 314 | try | 예외 처리 범위입니다: try |
| 316 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: handler() |
| 318 | catch | 지정 예외를 처리합니다: catch (Exception exception) |
| 322 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: errors.Add($"{handler.Method.Name}: {exception.Message}") |
| 327 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Write(ref _notificationError, string.Join(Environment.NewLine, errors)) |
| 327 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(Environment.NewLine, errors) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["NotifyCurrentChanged"]
 N0["L310 if"]
 M -->|포함| N0
 N1["L312 foreach"]
 N0 -->|포함| N1
 N2["L314 try"]
 N1 -->|포함| N2
 N3["L318 catch"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PublishCurrent` · L330–334

[Drilling.Common/Alarm/CAlarmManager.cs:330–334](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L330-L334)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Alarm.CAlarmManager.PublishCurrent(long, string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| occurrenceVersion | long | None | False /  |
| error | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Alarm/CAlarmManager.cs:269–269](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L269-L269) | PublishCurrent | False |
| [Drilling.Common/Alarm/CAlarmManager.cs:275–275](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L275-L275) | PublishCurrent | False |
| [Drilling.Common/Alarm/CAlarmManager.cs:285–285](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L285-L285) | PublishCurrent | False |
| [Drilling.Common/Alarm/CAlarmManager.cs:300–300](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L300-L300) | PublishCurrent | False |
| [Drilling.Common/Alarm/CAlarmManager.cs:391–391](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L391-L391) | PublishCurrent | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 332 | Array.AsReadOnly | resolved | System.Collections.ObjectModel.ReadOnlyCollection<Drilling.Common.Alarm.ST_ALARM_DATA> System.Array.AsReadOnly<Drilling.Common.Alarm.ST_ALARM_DATA>(Drilling.Common.Alarm.ST_ALARM_DATA[]) |
| 332 | _curAlarm.Values.OrderByDescending(row => row.Severity).ThenBy(row => row.OccurredAt).ThenBy(row => row.Code).ToArray | resolved | Drilling.Common.Alarm.ST_ALARM_DATA[] System.Collections.Generic.IEnumerable<Drilling.Common.Alarm.ST_ALARM_DATA>.ToArray<Drilling.Common.Alarm.ST_ALARM_DATA>() |
| 332 | _curAlarm.Values.OrderByDescending(row => row.Severity).ThenBy(row => row.OccurredAt).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Alarm.ST_ALARM_DATA> System.Linq.IOrderedEnumerable<Drilling.Common.Alarm.ST_ALARM_DATA>.ThenBy<Drilling.Common.Alarm.ST_ALARM_DATA, int>(System.Func<Drilling.Common.Alarm.ST_ALARM_DATA, int>) |
| 332 | _curAlarm.Values.OrderByDescending(row => row.Severity).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Alarm.ST_ALARM_DATA> System.Linq.IOrderedEnumerable<Drilling.Common.Alarm.ST_ALARM_DATA>.ThenBy<Drilling.Common.Alarm.ST_ALARM_DATA, System.DateTimeOffset>(System.Func<Drilling.Common.Alarm.ST_ALARM_DATA, System.DateTimeOffset>) |
| 332 | _curAlarm.Values.OrderByDescending | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Alarm.ST_ALARM_DATA> System.Collections.Generic.IEnumerable<Drilling.Common.Alarm.ST_ALARM_DATA>.OrderByDescending<Drilling.Common.Alarm.ST_ALARM_DATA, Drilling.Common.Alarm.EN_ALARM_LEVEL>(System.Func<Drilling.Common.Alarm.ST_ALARM_DATA, Drilling.Common.Alarm.EN_ALARM_LEVEL>) |
| 333 | Volatile.Write | resolved | void System.Threading.Volatile.Write<Drilling.Common.Alarm.ST_CURRENT_ALARM_SNAPSHOT>(ref Drilling.Common.Alarm.ST_CURRENT_ALARM_SNAPSHOT, Drilling.Common.Alarm.ST_CURRENT_ALARM_SNAPSHOT) |
| 333 | new | resolved | Drilling.Common.Alarm.ST_CURRENT_ALARM_SNAPSHOT.ST_CURRENT_ALARM_SNAPSHOT(long, long, System.Collections.Generic.IReadOnlyList<Drilling.Common.Alarm.ST_ALARM_DATA>, string) · Drilling.Common/Alarm/CAlarmManager.cs:627 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Array.AsReadOnly(_curAlarm.Values.OrderByDescending(row => row.Severity).ThenBy(row => row.OccurredAt).ThenBy(row => row.Code).ToArray()) |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _curAlarm.Values.OrderByDescending(row => row.Severity).ThenBy(row => row.OccurredAt).ThenBy(row => row.Code).ToArray() |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _curAlarm.Values.OrderByDescending(row => row.Severity).ThenBy(row => row.OccurredAt).ThenBy(row => row.Code) |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _curAlarm.Values.OrderByDescending(row => row.Severity).ThenBy(row => row.OccurredAt) |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _curAlarm.Values.OrderByDescending(row => row.Severity) |
| 332 | local-declaration | 지역 변수를 선언합니다: var rows = Array.AsReadOnly(_curAlarm.Values.OrderByDescending(row => row.Severity).ThenBy(row => row.OccurredAt).ThenBy(row => row.Code).ToArray()); |
| 332 | variable-initializer | 변수의 초기값을 지정합니다: rows = Array.AsReadOnly(_curAlarm.Values.OrderByDescending(row => row.Severity).ThenBy(row => row.OccurredAt).ThenBy(row => row.Code).ToArray()) |
| 333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Write(ref _current, new(_current.Revision + 1, occurrenceVersion, rows, error)) |
| 333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(_current.Revision + 1, occurrenceVersion, rows, error) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadHistory` · L336–336

[Drilling.Common/Alarm/CAlarmManager.cs:336–336](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L336-L336)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Alarm.ST_ALARM_HISTORY_RESULT Drilling.Common.Alarm.CAlarmManager.ReadHistory(System.DateTime, System.DateTime, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.Common.Alarm.ST_ALARM_HISTORY_RESULT |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| from | System.DateTime | None | False /  |
| through | System.DateTime | None | False /  |
| token | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 336 | .Read | resolved · 동적 구현 선택 가능 | Drilling.Common.Alarm.ST_ALARM_HISTORY_RESULT Drilling.Common.Alarm.IAlarmHistoryStore.Read(System.DateTime, System.DateTime, System.Threading.CancellationToken) · Drilling.Common/Alarm/CAlarmManager.cs:728 |
| 336 | new | resolved | Drilling.Common.Alarm.ST_ALARM_HISTORY_RESULT.ST_ALARM_HISTORY_RESULT(System.Collections.Generic.IReadOnlyList<Drilling.Common.Alarm.ST_ALARM_HISTORY_ENTRY>, string) · Drilling.Common/Alarm/CAlarmManager.cs:722 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 336 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Read(from, through, token) |
| 336 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new([], "알람 로그 저장소가 연결되지 않았습니다.") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `HistoryStorageError` · L337–347

[Drilling.Common/Alarm/CAlarmManager.cs:337–347](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L337-L347)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Alarm.CAlarmManager.HistoryStorageError |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_HistoryStorageError` · L339–346

[Drilling.Common/Alarm/CAlarmManager.cs:339–346](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L339-L346)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Alarm.CAlarmManager.HistoryStorageError.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 341 | Volatile.Read | resolved | string System.Threading.Volatile.Read<string>(ref readonly string) |
| 342 | Volatile.Read | resolved | long System.Threading.Volatile.Read(ref readonly long) |
| 344 | string.IsNullOrEmpty | resolved | bool string.IsNullOrEmpty(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 341 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Read(ref _historyError) |
| 341 | local-declaration | 지역 변수를 선언합니다: var error = Volatile.Read(ref _historyError); |
| 341 | variable-initializer | 변수의 초기값을 지정합니다: error = Volatile.Read(ref _historyError) |
| 342 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Read(ref _historyWriteStartedAt) |
| 342 | local-declaration | 지역 변수를 선언합니다: var startedAt = Volatile.Read(ref _historyWriteStartedAt); |
| 342 | variable-initializer | 변수의 초기값을 지정합니다: startedAt = Volatile.Read(ref _historyWriteStartedAt) |
| 343 | if | 조건에 따라 분기합니다: if (startedAt > 0 && Environment.TickCount64 - startedAt >= 5000) |
| 344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrEmpty(error) |
| 344 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrEmpty(error) ? "알람 이력 저장이 5초 이상 지연되고 있습니다." : error + Environment.NewLine + "알람 이력 저장이 5초 이상 지연되고 있습니다." |
| 344 | return | 호출자에게 값 또는 제어를 반환합니다: return string.IsNullOrEmpty(error) ? "알람 이력 저장이 5초 이상 지연되고 있습니다." : error + Environment.NewLine + "알람 이력 저장이 5초 이상 지연되고 있습니다."; |
| 345 | return | 호출자에게 값 또는 제어를 반환합니다: return error; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["get_HistoryStorageError"]
 N0["L343 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `QueueHistory` · L350–363

[Drilling.Common/Alarm/CAlarmManager.cs:350–363](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L350-L363)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Alarm.CAlarmManager.QueueHistory(Drilling.Common.Alarm.ST_ALARM_DATA) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| alarm | Drilling.Common.Alarm.ST_ALARM_DATA | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Alarm/CAlarmManager.cs:271–271](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L271-L271) | QueueHistory | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 359 | _historyQueue.Enqueue | resolved | void System.Collections.Generic.Queue<Drilling.Common.Alarm.ST_ALARM_DATA>.Enqueue(Drilling.Common.Alarm.ST_ALARM_DATA) |
| 360 | Task.Run | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Run(System.Action) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 353 | if | 조건에 따라 분기합니다: if (_history is null) |
| 354 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 355 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_historyQueueLock) |
| 357 | if | 조건에 따라 분기합니다: if (_historyQueue.Count >= HistoryQueueCapacity) |
| 358 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _historyQueue.Enqueue(alarm) |
| 360 | assignment | 값을 대상에 대입합니다: _historyTask ??= Task.Run(WriteQueuedHistory) |
| 360 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(WriteQueuedHistory) |
| 361 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["QueueHistory"]
 N0["L353 if"]
 M -->|포함| N0
 N1["L355 lock"]
 M -->|포함| N1
 N2["L357 if"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `WriteQueuedHistory` · L365–402

[Drilling.Common/Alarm/CAlarmManager.cs:365–402](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L365-L402)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Alarm.CAlarmManager.WriteQueuedHistory() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 372 | _historyQueue.TryDequeue | resolved | bool System.Collections.Generic.Queue<Drilling.Common.Alarm.ST_ALARM_DATA>.TryDequeue(out Drilling.Common.Alarm.ST_ALARM_DATA) |
| 379 | Volatile.Write | resolved | void System.Threading.Volatile.Write(ref long, long) |
| 382 | _history!.Append | resolved · 동적 구현 선택 가능 | void Drilling.Common.Alarm.IAlarmHistoryStore.Append(Drilling.Common.Alarm.ST_ALARM_DATA) · Drilling.Common/Alarm/CAlarmManager.cs:727 |
| 387 | Volatile.Write | resolved | void System.Threading.Volatile.Write<string>(ref string, string) |
| 391 | PublishCurrent | resolved | void Drilling.Common.Alarm.CAlarmManager.PublishCurrent(long, string) · Drilling.Common/Alarm/CAlarmManager.cs:330 |
| 394 | NotifyCurrentChanged | resolved | void Drilling.Common.Alarm.CAlarmManager.NotifyCurrentChanged() · Drilling.Common/Alarm/CAlarmManager.cs:306 |
| 398 | Volatile.Write | resolved | void System.Threading.Volatile.Write(ref long, long) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 367 | while | 조건을 먼저 확인하며 반복합니다: while (true) |
| 369 | local-declaration | 지역 변수를 선언합니다: ST_ALARM_DATA alarm; |
| 370 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_historyQueueLock) |
| 372 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _historyQueue.TryDequeue(out alarm!) |
| 372 | if | 조건에 따라 분기합니다: if (!_historyQueue.TryDequeue(out alarm!)) |
| 374 | assignment | 값을 대상에 대입합니다: _historyTask = null |
| 375 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 379 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Write(ref _historyWriteStartedAt, Environment.TickCount64) |
| 380 | try | 예외 처리 범위입니다: try |
| 382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _history!.Append(alarm) |
| 384 | catch | 지정 예외를 처리합니다: catch (Exception exception) |
| 386 | local-declaration | 지역 변수를 선언합니다: var error = $"알람 {alarm.Code} 로그 저장 실패: {exception.Message}"; |
| 386 | variable-initializer | 변수의 초기값을 지정합니다: error = $"알람 {alarm.Code} 로그 저장 실패: {exception.Message}" |
| 387 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Write(ref _historyError, error) |
| 388 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_currentLock) |
| 391 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PublishCurrent(_current.OccurrenceVersion, error) |
| 394 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NotifyCurrentChanged() |
| 396 | finally | 종료 정리 구간입니다: finally |
| 398 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Write(ref _historyWriteStartedAt, 0) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["WriteQueuedHistory"]
 N0["L367 while"]
 M -->|포함| N0
 N1["L370 lock"]
 N0 -->|포함| N1
 N2["L372 if"]
 N1 -->|포함| N2
 N3["L380 try"]
 N0 -->|포함| N3
 N4["L384 catch"]
 N3 -->|포함| N4
 N5["L388 lock"]
 N4 -->|포함| N5
 N6["L396 finally"]
 N3 -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FlushHistoryAsync` · L405–411

[Drilling.Common/Alarm/CAlarmManager.cs:405–411](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L405-L411)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Alarm.CAlarmManager.FlushHistoryAsync(System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

원본 XML 주석:

````xml
/// <summary>현재 저장 대기열의 처리를 비동기로 기다립니다. 일반 감시 처리에서는 호출하지 않습니다.</summary>
````

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Managers/CManager.cs:233–233](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Managers/CManager.cs#L233-L233) | _alarmManager.FlushHistoryAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 410 | pending.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.Threading.CancellationToken) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 407 | local-declaration | 지역 변수를 선언합니다: Task pending; |
| 408 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_historyQueueLock) |
| 409 | assignment | 값을 대상에 대입합니다: pending = _historyTask ?? Task.CompletedTask |
| 410 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: pending.WaitAsync(cancellationToken) |
| 410 | return | 호출자에게 값 또는 제어를 반환합니다: return pending.WaitAsync(cancellationToken); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FlushHistoryAsync"]
 N0["L408 lock"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `MonitoringError` · L415–423

[Drilling.Common/Alarm/CAlarmManager.cs:415–423](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L415-L423)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Alarm.CAlarmManager.MonitoringError |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_MonitoringError` · L417–422

[Drilling.Common/Alarm/CAlarmManager.cs:417–422](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L417-L422)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Alarm.CAlarmManager.MonitoringError.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 419 | Volatile.Read | resolved | string System.Threading.Volatile.Read<string>(ref readonly string) |
| 421 | string.IsNullOrEmpty | resolved | bool string.IsNullOrEmpty(string?) |
| 421 | string.IsNullOrEmpty | resolved | bool string.IsNullOrEmpty(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 419 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Read(ref _monitoringError) |
| 419 | local-declaration | 지역 변수를 선언합니다: var checks = Volatile.Read(ref _monitoringError); |
| 419 | variable-initializer | 변수의 초기값을 지정합니다: checks = Volatile.Read(ref _monitoringError) |
| 420 | local-declaration | 지역 변수를 선언합니다: var history = HistoryStorageError; |
| 420 | variable-initializer | 변수의 초기값을 지정합니다: history = HistoryStorageError |
| 421 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrEmpty(history) |
| 421 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrEmpty(checks) |
| 421 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrEmpty(history) ? checks : string.IsNullOrEmpty(checks) ? history : checks + Environment.NewLine + history |
| 421 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrEmpty(checks) ? history : checks + Environment.NewLine + history |
| 421 | return | 호출자에게 값 또는 제어를 반환합니다: return string.IsNullOrEmpty(history) ? checks : string.IsNullOrEmpty(checks) ? history : checks + Environment.NewLine + history; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `StartMonitoring` · L432–466

[Drilling.Common/Alarm/CAlarmManager.cs:432–466](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L432-L466)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Alarm.CAlarmManager.StartMonitoring(Drilling.Common.Managers.CSettingManager, Drilling.Common.Automation.CAutomationManager, System.Func<Drilling.Common.Managers.ST_DEVICE_STATUS>, Drilling.Common.InterLock.CInterLockManager, System.Action<System.Exception>?) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

원본 XML 주석:

````xml
/// <summary>단일 백그라운드 작업자에서 알람 조건을 감시합니다.</summary>
        /// <remarks>
        /// reportError는 감시 작업자 스레드에서 동기적으로 호출되며 동일 오류는 반복 보고하지 않습니다.
        /// CurrentChanged와 마찬가지로 UI를 갱신하는 콜백은 Dispatcher/BeginInvoke 또는
        /// SynchronizationContext.Post로 UI 스레드에 전달해야 합니다. 로그 전용 콜백은 저장소의 스레드 안전성을 보장해야 합니다.
        /// readDeviceSnapshot은 메모리에 공개된 스냅샷만 반환해야 하며 장치 통신을 수행하면 안 됩니다.
        /// </remarks>
````

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| settings | Drilling.Common.Managers.CSettingManager | None | False /  |
| automation | Drilling.Common.Automation.CAutomationManager | None | False /  |
| readDeviceSnapshot | System.Func<Drilling.Common.Managers.ST_DEVICE_STATUS> | None | False /  |
| interLocks | Drilling.Common.InterLock.CInterLockManager | None | False /  |
| reportError | System.Action<System.Exception>? | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Managers/CManager.cs:271–271](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Managers/CManager.cs#L271-L271) | _alarmManager.StartMonitoring | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 440 | EnsureDefinitionsRequested | resolved | void Drilling.Common.Alarm.CAlarmManager.EnsureDefinitionsRequested() · Drilling.Common/Alarm/CAlarmManager.cs:230 |
| 441 | ArgumentNullException.ThrowIfNull | resolved | void System.ArgumentNullException.ThrowIfNull(object?, string?) |
| 442 | new CScannerTemperatureAlarmMonitor | resolved | Drilling.Common.Alarm.CScannerTemperatureAlarmMonitor.CScannerTemperatureAlarmMonitor(Drilling.Common.Alarm.CAlarmManager, Drilling.Common.Managers.CSettingManager, Drilling.Common.Automation.CAutomationManager) · Drilling.Common/Alarm/CAlarmManager.cs:629 |
| 443 | StartMonitoringChecks | resolved | void Drilling.Common.Alarm.CAlarmManager.StartMonitoringChecks(System.Func<System.Threading.CancellationToken, string?>[], System.Action<System.Exception>?, System.TimeSpan) · Drilling.Common/Alarm/CAlarmManager.cs:479 |
| 445 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 446 | temperatures.Check | resolved | void Drilling.Common.Alarm.CScannerTemperatureAlarmMonitor.Check() · Drilling.Common/Alarm/CAlarmManager.cs:631 |
| 450 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 451 | readDeviceSnapshot | resolved · 동적 구현 선택 가능 | Drilling.Common.Managers.ST_DEVICE_STATUS System.Func<Drilling.Common.Managers.ST_DEVICE_STATUS>.Invoke() |
| 455 | CInterLockManager.ReadAxisPositionLimits | resolved | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.InterLock.ST_AXIS_POSITION_LIMIT> Drilling.Common.InterLock.CInterLockManager.ReadAxisPositionLimits(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>) · Drilling.Common/InterLock/CInterLockManager.cs:139 |
| 455 | settings.LoadSection | candidate | OverloadResolutionFailure |
| 460 | Build | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Alarm.ST_ALARM_DATA> Drilling.Common.Alarm.CAlarmManager.Build(Drilling.Common.Managers.ST_DEVICE_STATUS, Drilling.Common.InterLock.ST_INTERLOCK_SUMMARY) · Drilling.Common/Alarm/CAlarmManager.cs:69 |
| 460 | interLocks.Evaluate | resolved | Drilling.Common.InterLock.ST_INTERLOCK_SUMMARY Drilling.Common.InterLock.CInterLockManager.Evaluate(Drilling.Common.Managers.ST_DEVICE_STATUS) · Drilling.Common/InterLock/CInterLockManager.cs:28 |
| 463 | Build | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Alarm.ST_ALARM_DATA> Drilling.Common.Alarm.CAlarmManager.Build(Drilling.Common.Managers.ST_DEVICE_STATUS, Drilling.Common.InterLock.ST_INTERLOCK_SUMMARY) · Drilling.Common/Alarm/CAlarmManager.cs:69 |
| 463 | interLocks.Evaluate | resolved | Drilling.Common.InterLock.ST_INTERLOCK_SUMMARY Drilling.Common.InterLock.CInterLockManager.Evaluate(Drilling.Common.Managers.ST_DEVICE_STATUS, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.InterLock.ST_AXIS_POSITION_LIMIT>?) · Drilling.Common/InterLock/CInterLockManager.cs:31 |
| 465 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 440 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnsureDefinitionsRequested() |
| 441 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ArgumentNullException.ThrowIfNull(readDeviceSnapshot) |
| 442 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CScannerTemperatureAlarmMonitor(this, settings, automation) |
| 442 | local-declaration | 지역 변수를 선언합니다: var temperatures = new CScannerTemperatureAlarmMonitor(this, settings, automation); |
| 442 | variable-initializer | 변수의 초기값을 지정합니다: temperatures = new CScannerTemperatureAlarmMonitor(this, settings, automation) |
| 443 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StartMonitoringChecks([token => { token.ThrowIfCancellationRequested(); temperatures.Check(); return null; }, token => { token.ThrowIfCancellationRequested(); var status = readDeviceSnapshot(); IReadOnlyDictionary<string… |
| 445 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 446 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: temperatures.Check() |
| 447 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 450 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 451 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: readDeviceSnapshot() |
| 451 | local-declaration | 지역 변수를 선언합니다: var status = readDeviceSnapshot(); |
| 451 | variable-initializer | 변수의 초기값을 지정합니다: status = readDeviceSnapshot() |
| 452 | local-declaration | 지역 변수를 선언합니다: IReadOnlyDictionary<string, ST_AXIS_POSITION_LIMIT> limits; |
| 453 | try | 예외 처리 범위입니다: try |
| 455 | assignment | 값을 대상에 대입합니다: limits = CInterLockManager.ReadAxisPositionLimits(settings.LoadSection(EN_SETTING_TAB.Motor, token)) |
| 455 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CInterLockManager.ReadAxisPositionLimits(settings.LoadSection(EN_SETTING_TAB.Motor, token)) |
| 455 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: settings.LoadSection(EN_SETTING_TAB.Motor, token) |
| 457 | catch | 지정 예외를 처리합니다: catch (Exception) when (!token.IsCancellationRequested) |
| 460 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Build(status, interLocks.Evaluate(status)) |
| 460 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: interLocks.Evaluate(status) |
| 461 | throw | 예외를 발생/전달합니다: throw; |
| 463 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Build(status, interLocks.Evaluate(status, limits)) |
| 463 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: interLocks.Evaluate(status, limits) |
| 464 | return | 호출자에게 값 또는 제어를 반환합니다: return status.SnapshotError; |
| 465 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(1) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["StartMonitoring"]
 N0["L453 try"]
 M -->|포함| N0
 N1["L457 catch"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `StartMonitoring` · L469–477

[Drilling.Common/Alarm/CAlarmManager.cs:469–477](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L469-L477)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Alarm.CAlarmManager.StartMonitoring(System.Action<System.Threading.CancellationToken>[], System.Action<System.Exception>?, System.TimeSpan) |
| 접근/수식자 | Internal / internal |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| checks | System.Action<System.Threading.CancellationToken>[] | None | False /  |
| reportError | System.Action<System.Exception>? | None | False /  |
| interval | System.TimeSpan | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 471 | ArgumentNullException.ThrowIfNull | resolved | void System.ArgumentNullException.ThrowIfNull(object?, string?) |
| 472 | StartMonitoringChecks | resolved | void Drilling.Common.Alarm.CAlarmManager.StartMonitoringChecks(System.Func<System.Threading.CancellationToken, string?>[], System.Action<System.Exception>?, System.TimeSpan) · Drilling.Common/Alarm/CAlarmManager.cs:479 |
| 472 | checks.Select<Action<CancellationToken>, Func<CancellationToken, string?>>(check => token => { check(token); return null; }).ToArray | resolved | System.Func<System.Threading.CancellationToken, string?>[] System.Collections.Generic.IEnumerable<System.Func<System.Threading.CancellationToken, string?>>.ToArray<System.Func<System.Threading.CancellationToken, string?>>() |
| 472 | checks.Select<Action<CancellationToken>, Func<CancellationToken, string?>> | resolved | System.Collections.Generic.IEnumerable<System.Func<System.Threading.CancellationToken, string?>> System.Collections.Generic.IEnumerable<System.Action<System.Threading.CancellationToken>>.Select<System.Action<System.Threading.CancellationToken>, System.Func<System.Threading.CancellationToken, string?>>(System.Func<System.Action<System.Threading.CancellationToken>, System.Func<System.Threading.CancellationToken, string?>>) |
| 474 | check | resolved · 동적 구현 선택 가능 | void System.Action<System.Threading.CancellationToken>.Invoke(System.Threading.CancellationToken) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 471 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ArgumentNullException.ThrowIfNull(checks) |
| 472 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StartMonitoringChecks(checks.Select<Action<CancellationToken>, Func<CancellationToken, string?>>(check => token => { check(token); return null; }).ToArray(), reportError, interval) |
| 472 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: checks.Select<Action<CancellationToken>, Func<CancellationToken, string?>>(check => token => { check(token); return null; }).ToArray() |
| 472 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: checks.Select<Action<CancellationToken>, Func<CancellationToken, string?>>(check => token => { check(token); return null; }) |
| 474 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: check(token) |
| 475 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `StartMonitoringChecks` · L479–493

[Drilling.Common/Alarm/CAlarmManager.cs:479–493](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L479-L493)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Alarm.CAlarmManager.StartMonitoringChecks(System.Func<System.Threading.CancellationToken, string?>[], System.Action<System.Exception>?, System.TimeSpan) |
| 접근/수식자 | Internal / internal |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| checks | System.Func<System.Threading.CancellationToken, string?>[] | None | False /  |
| reportError | System.Action<System.Exception>? | None | False /  |
| interval | System.TimeSpan | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Alarm/CAlarmManager.cs:443–465](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L443-L465) | StartMonitoringChecks | False |
| [Drilling.Common/Alarm/CAlarmManager.cs:472–476](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L472-L476) | StartMonitoringChecks | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 481 | EnsureDefinitionsRequested | resolved | void Drilling.Common.Alarm.CAlarmManager.EnsureDefinitionsRequested() · Drilling.Common/Alarm/CAlarmManager.cs:230 |
| 483 | new ArgumentOutOfRangeException | resolved | System.ArgumentOutOfRangeException.ArgumentOutOfRangeException(string?) |
| 483 | nameof | unresolved | None |
| 484 | checks.ToArray | resolved | System.Func<System.Threading.CancellationToken, string?>[] System.Collections.Generic.IEnumerable<System.Func<System.Threading.CancellationToken, string?>>.ToArray<System.Func<System.Threading.CancellationToken, string?>>() |
| 489 | new CancellationTokenSource | resolved | System.Threading.CancellationTokenSource.CancellationTokenSource() |
| 491 | Task.Run | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Run(System.Func<System.Threading.Tasks.Task?>) |
| 491 | Monitor | resolved | System.Threading.Tasks.Task Drilling.Common.Alarm.CAlarmManager.Monitor(System.Func<System.Threading.CancellationToken, string?>[], System.Action<System.Exception>?, System.TimeSpan, System.Threading.CancellationToken) · Drilling.Common/Alarm/CAlarmManager.cs:519 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 481 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnsureDefinitionsRequested() |
| 482 | if | 조건에 따라 분기합니다: if (interval <= TimeSpan.Zero) |
| 483 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentOutOfRangeException(nameof(interval)) |
| 483 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(interval) |
| 483 | throw | 예외를 발생/전달합니다: throw new ArgumentOutOfRangeException(nameof(interval)); |
| 484 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: checks.ToArray() |
| 484 | local-declaration | 지역 변수를 선언합니다: var registeredChecks = checks.ToArray(); |
| 484 | variable-initializer | 변수의 초기값을 지정합니다: registeredChecks = checks.ToArray() |
| 485 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_monitoringLock) |
| 487 | if | 조건에 따라 분기합니다: if (_monitoringTask is not null) |
| 488 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 489 | assignment | 값을 대상에 대입합니다: _monitoringStop = new CancellationTokenSource() |
| 489 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CancellationTokenSource() |
| 490 | local-declaration | 지역 변수를 선언합니다: var token = _monitoringStop.Token; |
| 490 | variable-initializer | 변수의 초기값을 지정합니다: token = _monitoringStop.Token |
| 491 | assignment | 값을 대상에 대입합니다: _monitoringTask = Task.Run(() => Monitor(registeredChecks, reportError, interval, token)) |
| 491 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => Monitor(registeredChecks, reportError, interval, token)) |
| 491 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Monitor(registeredChecks, reportError, interval, token) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["StartMonitoringChecks"]
 N0["L482 if"]
 M -->|포함| N0
 N1["L485 lock"]
 M -->|포함| N1
 N2["L487 if"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `StopMonitoringAsync` · L495–517

[Drilling.Common/Alarm/CAlarmManager.cs:495–517](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L495-L517)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Alarm.CAlarmManager.StopMonitoringAsync() |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Managers/CManager.cs:279–279](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Managers/CManager.cs#L279-L279) | _alarmManager.StopMonitoringAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 505 | stop.Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |
| 508 | task.ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 511 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 515 | stop.Dispose | resolved | void System.Threading.CancellationTokenSource.Dispose() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 497 | local-declaration | 지역 변수를 선언합니다: Task task; |
| 498 | local-declaration | 지역 변수를 선언합니다: CancellationTokenSource stop; |
| 499 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_monitoringLock) |
| 501 | if | 조건에 따라 분기합니다: if (_monitoringTask is null &#124;&#124; _monitoringStop is null) |
| 502 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 503 | assignment | 값을 대상에 대입합니다: task = _monitoringTask |
| 504 | assignment | 값을 대상에 대입합니다: stop = _monitoringStop |
| 505 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stop.Cancel() |
| 508 | await | 비동기 완료를 기다립니다: await task.ConfigureAwait(false) |
| 508 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: task.ConfigureAwait(false) |
| 509 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_monitoringLock) |
| 511 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_monitoringTask, task) |
| 511 | if | 조건에 따라 분기합니다: if (!ReferenceEquals(_monitoringTask, task)) |
| 512 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 513 | assignment | 값을 대상에 대입합니다: _monitoringTask = null |
| 514 | assignment | 값을 대상에 대입합니다: _monitoringStop = null |
| 515 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stop.Dispose() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["StopMonitoringAsync"]
 N0["L499 lock"]
 M -->|포함| N0
 N1["L501 if"]
 N0 -->|포함| N1
 N2["L509 lock"]
 M -->|포함| N2
 N3["L511 if"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Monitor` · L519–596

[Drilling.Common/Alarm/CAlarmManager.cs:519–596](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L519-L596)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Alarm.CAlarmManager.Monitor(System.Func<System.Threading.CancellationToken, string?>[], System.Action<System.Exception>?, System.TimeSpan, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:332:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| checks | System.Func<System.Threading.CancellationToken, string?>[] | None | False /  |
| reportError | System.Action<System.Exception>? | None | False /  |
| interval | System.TimeSpan | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Alarm/CAlarmManager.cs:491–491](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L491-L491) | Monitor | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 521 | new PeriodicTimer | resolved | System.Threading.PeriodicTimer.PeriodicTimer(System.TimeSpan) |
| 528 | new List<string> | resolved | System.Collections.Generic.List<string>.List() |
| 529 | RetryDefinitionInitialization | resolved | string Drilling.Common.Alarm.CAlarmManager.RetryDefinitionInitialization() · Drilling.Common/Alarm/CAlarmManager.cs:192 |
| 530 | string.IsNullOrEmpty | resolved | bool string.IsNullOrEmpty(string?) |
| 532 | Volatile.Write | resolved | void System.Threading.Volatile.Write<string>(ref string, string) |
| 538 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action<System.Exception>.Invoke(System.Exception) |
| 538 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 542 | System.Diagnostics.Debug.WriteLine | resolved | void System.Diagnostics.Debug.WriteLine(object?) |
| 552 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 557 | checks[index] | resolved · 동적 구현 선택 가능 | string? System.Func<System.Threading.CancellationToken, string?>.Invoke(System.Threading.CancellationToken) |
| 569 | string.IsNullOrEmpty | resolved | bool string.IsNullOrEmpty(string?) |
| 576 | errors.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 581 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action<System.Exception>.Invoke(System.Exception) |
| 581 | new IOException | resolved | System.IO.IOException.IOException(string?) |
| 585 | System.Diagnostics.Debug.WriteLine | resolved | void System.Diagnostics.Debug.WriteLine(object?) |
| 589 | Volatile.Write | resolved | void System.Threading.Volatile.Write<string>(ref string, string) |
| 589 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 591 | timer.WaitForNextTickAsync(token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredValueTaskAwaitable<bool> System.Threading.Tasks.ValueTask<bool>.ConfigureAwait(bool) |
| 591 | timer.WaitForNextTickAsync | resolved | System.Threading.Tasks.ValueTask<bool> System.Threading.PeriodicTimer.WaitForNextTickAsync(System.Threading.CancellationToken) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 521 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new PeriodicTimer(interval) |
| 521 | using-declaration | 정리할 자원을 선언합니다: using var timer = new PeriodicTimer(interval); |
| 521 | variable-initializer | 변수의 초기값을 지정합니다: timer = new PeriodicTimer(interval) |
| 522 | local-declaration | 지역 변수를 선언합니다: var previousErrors = new string[checks.Length]; |
| 522 | variable-initializer | 변수의 초기값을 지정합니다: previousErrors = new string[checks.Length] |
| 523 | local-declaration | 지역 변수를 선언합니다: var previousDefinitionError = ""; |
| 523 | variable-initializer | 변수의 초기값을 지정합니다: previousDefinitionError = "" |
| 524 | try | 예외 처리 범위입니다: try |
| 526 | do | 본문 실행 후 반복 조건을 확인합니다: do ... while (await timer.WaitForNextTickAsync(token).ConfigureAwait(false)) |
| 528 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<string>() |
| 528 | local-declaration | 지역 변수를 선언합니다: var errors = new List<string>(); |
| 528 | variable-initializer | 변수의 초기값을 지정합니다: errors = new List<string>() |
| 529 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RetryDefinitionInitialization() |
| 529 | local-declaration | 지역 변수를 선언합니다: var definitionError = RetryDefinitionInitialization(); |
| 529 | variable-initializer | 변수의 초기값을 지정합니다: definitionError = RetryDefinitionInitialization() |
| 530 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrEmpty(definitionError) |
| 530 | if | 조건에 따라 분기합니다: if (!string.IsNullOrEmpty(definitionError)) |
| 532 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Write(ref _monitoringError, $"Alarm definitions: {definitionError}") |
| 533 | if | 조건에 따라 분기합니다: if (previousDefinitionError != definitionError) |
| 535 | assignment | 값을 대상에 대입합니다: previousDefinitionError = definitionError |
| 536 | try | 예외 처리 범위입니다: try |
| 538 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(new InvalidOperationException($"알람 정의 초기화 대기: {definitionError}")) |
| 538 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"알람 정의 초기화 대기: {definitionError}") |
| 540 | catch | 지정 예외를 처리합니다: catch (Exception reportException) |
| 542 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.Diagnostics.Debug.WriteLine(reportException) |
| 546 | continue | 다음 반복으로 진행합니다: continue; |
| 549 | assignment | 값을 대상에 대입합니다: previousDefinitionError = "" |
| 550 | variable-initializer | 변수의 초기값을 지정합니다: index = 0 |
| 550 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 0; index < checks.Length; index++) |
| 552 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 553 | local-declaration | 지역 변수를 선언합니다: string? detail; |
| 554 | local-declaration | 지역 변수를 선언합니다: Exception? checkError = null; |
| 554 | variable-initializer | 변수의 초기값을 지정합니다: checkError = null |
| 555 | try | 예외 처리 범위입니다: try |
| 557 | assignment | 값을 대상에 대입합니다: detail = checks[index]&#40;token) |
| 557 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: checks[index]&#40;token) |
| 559 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) when (token.IsCancellationRequested) |
| 561 | throw | 예외를 발생/전달합니다: throw; |
| 563 | catch | 지정 예외를 처리합니다: catch (Exception exception) |
| 565 | assignment | 값을 대상에 대입합니다: detail = exception.Message |
| 566 | assignment | 값을 대상에 대입합니다: checkError = exception |
| 569 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrEmpty(detail) |
| 569 | if | 조건에 따라 분기합니다: if (string.IsNullOrEmpty(detail) && checkError is null) |
| 571 | assignment | 값을 대상에 대입합니다: previousErrors[index] = "" |
| 572 | continue | 다음 반복으로 진행합니다: continue; |
| 575 | local-declaration | 지역 변수를 선언합니다: var message = $"Alarm check {index + 1}: {detail}"; |
| 575 | variable-initializer | 변수의 초기값을 지정합니다: message = $"Alarm check {index + 1}: {detail}" |
| 576 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: errors.Add(message) |
| 577 | continue | 다음 반복으로 진행합니다: continue; |
| 577 | if | 조건에 따라 분기합니다: if (previousErrors[index] == message) |
| 578 | assignment | 값을 대상에 대입합니다: previousErrors[index] = message |
| 579 | try | 예외 처리 범위입니다: try |
| 581 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(checkError ?? new IOException(detail)) |
| 581 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException(detail) |
| 583 | catch | 지정 예외를 처리합니다: catch (Exception reportException) |
| 585 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.Diagnostics.Debug.WriteLine(reportException) |
| 589 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Write(ref _monitoringError, string.Join(Environment.NewLine, errors)) |
| 589 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(Environment.NewLine, errors) |
| 591 | await | 비동기 완료를 기다립니다: await timer.WaitForNextTickAsync(token).ConfigureAwait(false) |
| 591 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: timer.WaitForNextTickAsync(token).ConfigureAwait(false) |
| 591 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: timer.WaitForNextTickAsync(token) |
| 593 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) when (token.IsCancellationRequested) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Monitor"]
 N0["L524 try"]
 M -->|포함| N0
 N1["L526 do"]
 N0 -->|포함| N1
 N2["L530 if"]
 N1 -->|포함| N2
 N3["L533 if"]
 N2 -->|포함| N3
 N4["L536 try"]
 N3 -->|포함| N4
 N5["L540 catch"]
 N4 -->|포함| N5
 N6["L550 for"]
 N1 -->|포함| N6
 N7["L555 try"]
 N6 -->|포함| N7
 N8["L559 catch"]
 N7 -->|포함| N8
 N9["L563 catch"]
 N7 -->|포함| N9
 N10["L569 if"]
 N6 -->|포함| N10
 N11["L577 if"]
 N6 -->|포함| N11
 N12["L579 try"]
 N6 -->|포함| N12
 N13["L583 catch"]
 N12 -->|포함| N13
 N14["L593 catch"]
 N0 -->|포함| N14
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Load` · L603–603

[Drilling.Common/Alarm/CAlarmManager.cs:603–603](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L603-L603)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Alarm.ST_ALARM_DEFINITION> Drilling.Common.Alarm.CAlarmListFileBase.Load() |
| 접근/수식자 | Public / public, abstract |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Alarm.ST_ALARM_DEFINITION> |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:27274:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Alarm/CAlarmManager.cs:163–163](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L163-L163) | file.Load | False |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Info` · L609–609

[Drilling.Common/Alarm/CAlarmManager.cs:609–609](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L609-L609)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Alarm.EN_ALARM_LEVEL.Info |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Alarm.EN_ALARM_LEVEL |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:27515:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Warning` · L610–610

[Drilling.Common/Alarm/CAlarmManager.cs:610–610](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L610-L610)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Alarm.EN_ALARM_LEVEL.Warning |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Alarm.EN_ALARM_LEVEL |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:27515:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Critical` · L611–611

[Drilling.Common/Alarm/CAlarmManager.cs:611–611](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L611-L611)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Alarm.EN_ALARM_LEVEL.Critical |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Alarm.EN_ALARM_LEVEL |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:27515:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Clear` · L616–616

[Drilling.Common/Alarm/CAlarmManager.cs:616–616](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L616-L616)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Alarm.EN_ALARM_STATE.Clear |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Alarm.EN_ALARM_STATE |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:27614:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Occur` · L617–617

[Drilling.Common/Alarm/CAlarmManager.cs:617–617](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L617-L617)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Alarm.EN_ALARM_STATE.Occur |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Alarm.EN_ALARM_STATE |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:27614:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Id` · L622–622

[Drilling.Common/Alarm/CAlarmManager.cs:622–622](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L622-L622)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Alarm.ST_ALARM_DATA.Id |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:27693:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Id` · L622–622

[Drilling.Common/Alarm/CAlarmManager.cs:622–622](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L622-L622)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Alarm.ST_ALARM_DATA.Id.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:27693:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Id` · L622–622

[Drilling.Common/Alarm/CAlarmManager.cs:622–622](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L622-L622)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Alarm.ST_ALARM_DATA.Id.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:27693:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Group` · L623–623

[Drilling.Common/Alarm/CAlarmManager.cs:623–623](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L623-L623)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Alarm.ST_ALARM_DATA.Group |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:27693:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Group` · L623–623

[Drilling.Common/Alarm/CAlarmManager.cs:623–623](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L623-L623)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Alarm.ST_ALARM_DATA.Group.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:27693:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Group` · L623–623

[Drilling.Common/Alarm/CAlarmManager.cs:623–623](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L623-L623)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Alarm.ST_ALARM_DATA.Group.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:27693:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CimAddress` · L624–624

[Drilling.Common/Alarm/CAlarmManager.cs:624–624](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L624-L624)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Alarm.ST_ALARM_DATA.CimAddress |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:27693:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CimAddress` · L624–624

[Drilling.Common/Alarm/CAlarmManager.cs:624–624](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L624-L624)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Alarm.ST_ALARM_DATA.CimAddress.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:27693:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_CimAddress` · L624–624

[Drilling.Common/Alarm/CAlarmManager.cs:624–624](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L624-L624)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Alarm.ST_ALARM_DATA.CimAddress.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:27693:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Check` · L631–663

[Drilling.Common/Alarm/CAlarmManager.cs:631–663](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L631-L663)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Alarm.CScannerTemperatureAlarmMonitor.Check() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:28306:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Alarm/CAlarmManager.cs:446–446](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L446-L446) | temperatures.Check | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 633 | settings.LoadSection | candidate | OverloadResolutionFailure |
| 634 | options.FirstOrDefault | resolved | Drilling.Common.Managers.ST_SYSTEM_PARAMETER? System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>.FirstOrDefault<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>(System.Func<Drilling.Common.Managers.ST_SYSTEM_PARAMETER, bool>) |
| 634 | option.Key.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 634 | option.Name.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 635 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 635 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 635 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 637 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 640 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 646 | CScannerAxisConfiguration.BuildAxisDefinitions | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING> Drilling.Common.Automation.CScannerAxisConfiguration.BuildAxisDefinitions(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, int) · Drilling.Common/Automation/CScannerAxisConfiguration.cs:31 |
| 648 | string.IsNullOrEmpty | resolved | bool string.IsNullOrEmpty(string?) |
| 650 | automation.IsSimul | resolved | bool Drilling.Common.Automation.CAutomationManager.IsSimul(int) · Drilling.Common/Automation/CAutomationManager.cs:63 |
| 650 | automation.IsConnect | resolved | bool Drilling.Common.Automation.CAutomationManager.IsConnect(int) · Drilling.Common/Automation/CAutomationManager.cs:58 |
| 653 | automation.StatusSnapshots.GetAxis | resolved | Drilling.Common.Automation.ST_AUTOMATION_STATUS_SNAPSHOT<Drilling.Common.Automation.ST_AUTOMATION_AXIS_STATUS> Drilling.Common.Automation.CAutomationStatusSnapshotService.GetAxis(string, int, int, bool) · Drilling.Common/Automation/CAutomationStatusSnapshotService.cs:23 |
| 656 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 661 | alarms.SetAlarm | resolved | bool Drilling.Common.Alarm.CAlarmManager.SetAlarm(int) · Drilling.Common/Alarm/CAlarmManager.cs:249 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 633 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: settings.LoadSection(EN_SETTING_TAB.Option) |
| 633 | local-declaration | 지역 변수를 선언합니다: var options = settings.LoadSection(EN_SETTING_TAB.Option); |
| 633 | variable-initializer | 변수의 초기값을 지정합니다: options = settings.LoadSection(EN_SETTING_TAB.Option) |
| 634 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: options.FirstOrDefault(option => option.Key.Equals("SCANNER_TEMP_LIMIT", StringComparison.OrdinalIgnoreCase) &#124;&#124; option.Name.Equals("SCANNER_TEMP_LIMIT", StringComparison.OrdinalIgnoreCase)) |
| 634 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: option.Key.Equals("SCANNER_TEMP_LIMIT", StringComparison.OrdinalIgnoreCase) |
| 634 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: option.Name.Equals("SCANNER_TEMP_LIMIT", StringComparison.OrdinalIgnoreCase) |
| 634 | local-declaration | 지역 변수를 선언합니다: var limitText = options.FirstOrDefault(option => option.Key.Equals("SCANNER_TEMP_LIMIT", StringComparison.OrdinalIgnoreCase) &#124;&#124; option.Name.Equals("SCANNER_TEMP_LIMIT", StringComparison.OrdinalIgnoreCase))?.Value; |
| 634 | variable-initializer | 변수의 초기값을 지정합니다: limitText = options.FirstOrDefault(option => option.Key.Equals("SCANNER_TEMP_LIMIT", StringComparison.OrdinalIgnoreCase) &#124;&#124; option.Name.Equals("SCANNER_TEMP_LIMIT", StringComparison.OrdinalIgnoreCase))?.Value |
| 635 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(limitText, NumberStyles.Float, CultureInfo.InvariantCulture, out var limit) |
| 635 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(limitText, NumberStyles.Float, CultureInfo.CurrentCulture, out limit) |
| 635 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(limit) |
| 635 | if | 조건에 따라 분기합니다: if ((!double.TryParse(limitText, NumberStyles.Float, CultureInfo.InvariantCulture, out var limit) && !double.TryParse(limitText, NumberStyles.Float, CultureInfo.CurrentCulture, out limit)) &#124;&#124; !double.IsFinite(limit) &#124;&#124; limit…) |
| 637 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(limitText) |
| 637 | conditional-expression | 조건에 따라 결과식을 선택합니다: limitText is null ? "<누락>" : string.IsNullOrWhiteSpace(limitText) ? "<빈 값>" : limitText |
| 637 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(limitText) ? "<빈 값>" : limitText |
| 637 | local-declaration | 지역 변수를 선언합니다: var displayedValue = limitText is null ? "<누락>" : string.IsNullOrWhiteSpace(limitText) ? "<빈 값>" : limitText; |
| 637 | variable-initializer | 변수의 초기값을 지정합니다: displayedValue = limitText is null ? "<누락>" : string.IsNullOrWhiteSpace(limitText) ? "<빈 값>" : limitText |
| 640 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"Scanner Temp Limit (SCANNER_TEMP_LIMIT) 설정 오류: " + $"0 이상의 유한한 온도(°C)가 필요합니다. 현재 값: {displayedValue}. " + "Setting > OPTION > INTERLOCK에서 확인해 주세요.") |
| 640 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"Scanner Temp Limit (SCANNER_TEMP_LIMIT) 설정 오류: " + $"0 이상의 유한한 온도(°C)가 필요합니다. 현재 값: {displayedValue}. " + "Setting > OPTION > INTERLOCK에서 확인해 주세요."); |
| 643 | variable-initializer | 변수의 초기값을 지정합니다: headNo = 1 |
| 643 | for | 초기화·조건·증감이 있는 반복입니다: for (var headNo = 1; headNo <= 8; headNo++) |
| 645 | local-declaration | 지역 변수를 선언합니다: var overLimit = false; |
| 645 | variable-initializer | 변수의 초기값을 지정합니다: overLimit = false |
| 646 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CScannerAxisConfiguration.BuildAxisDefinitions(options, headNo) |
| 646 | foreach | 컬렉션 요소를 순회합니다: foreach (var axis in CScannerAxisConfiguration.BuildAxisDefinitions(options, headNo)) |
| 648 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrEmpty(axis.ConfigurationError) |
| 648 | if | 조건에 따라 분기합니다: if (!axis.IsUsed &#124;&#124; !axis.ReadExtendedStatus &#124;&#124; !string.IsNullOrEmpty(axis.ConfigurationError)) |
| 649 | continue | 다음 반복으로 진행합니다: continue; |
| 650 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: automation.IsSimul(axis.AutomationNo) |
| 650 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: automation.IsConnect(axis.AutomationNo) |
| 650 | if | 조건에 따라 분기합니다: if (!automation.IsSimul(axis.AutomationNo) && !automation.IsConnect(axis.AutomationNo)) |
| 651 | continue | 다음 반복으로 진행합니다: continue; |
| 653 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: automation.StatusSnapshots.GetAxis(axis.AxisReference, axis.AutomationNo, axis.AioNo, axis.ReadExtendedStatus) |
| 653 | local-declaration | 지역 변수를 선언합니다: var snapshot = automation.StatusSnapshots.GetAxis(axis.AxisReference, axis.AutomationNo, axis.AioNo, axis.ReadExtendedStatus); |
| 653 | variable-initializer | 변수의 초기값을 지정합니다: snapshot = automation.StatusSnapshots.GetAxis(axis.AxisReference, axis.AutomationNo, axis.AioNo, axis.ReadExtendedStatus) |
| 654 | if | 조건에 따라 분기합니다: if (snapshot.State != "OK" &#124;&#124; snapshot.Value is not { } status) |
| 655 | continue | 다음 반복으로 진행합니다: continue; |
| 656 | assignment | 값을 대상에 대입합니다: overLimit &#124;= double.IsFinite(status.MotorTemperature) && status.MotorTemperature > limit |
| 656 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(status.MotorTemperature) |
| 660 | if | 조건에 따라 분기합니다: if (overLimit) |
| 661 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: alarms.SetAlarm(1047 + headNo) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Check"]
 N0["L635 if"]
 M -->|포함| N0
 N1["L643 for"]
 M -->|포함| N1
 N2["L646 foreach"]
 N1 -->|포함| N2
 N3["L648 if"]
 N2 -->|포함| N3
 N4["L650 if"]
 N2 -->|포함| N4
 N5["L654 if"]
 N2 -->|포함| N5
 N6["L660 if"]
 N1 -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_reported` · L669–669

[Drilling.Common/Alarm/CAlarmManager.cs:669–669](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L669-L669)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Alarm.CSequenceFailureException._reported |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:30960:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L670–672

[Drilling.Common/Alarm/CAlarmManager.cs:670–672](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L670-L672)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Alarm.CSequenceFailureException.CSequenceFailureException(string, string, string, System.Exception) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:30960:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| scenario | string | None | False /  |
| subject | string | None | False /  |
| kind | string | None | False /  |
| error | System.Exception | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Alarm/CAlarmManager.cs:700–700](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L700-L700) | new | False |
| [Drilling.Common/Alarm/CAlarmManager.cs:702–702](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L702-L702) | new | False |
| [Drilling.Common/Alarm/CAlarmManager.cs:703–703](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L703-L703) | new | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 672 | assignment | 값을 대상에 대입합니다: Scenario = scenario |
| 672 | assignment | 값을 대상에 대입합니다: Subject = subject |
| 672 | assignment | 값을 대상에 대입합니다: Kind = kind |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Scenario` · L673–673

[Drilling.Common/Alarm/CAlarmManager.cs:673–673](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L673-L673)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Alarm.CSequenceFailureException.Scenario |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:30960:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Scenario` · L673–673

[Drilling.Common/Alarm/CAlarmManager.cs:673–673](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L673-L673)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Alarm.CSequenceFailureException.Scenario.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:30960:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Subject` · L674–674

[Drilling.Common/Alarm/CAlarmManager.cs:674–674](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L674-L674)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Alarm.CSequenceFailureException.Subject |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:30960:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Subject` · L674–674

[Drilling.Common/Alarm/CAlarmManager.cs:674–674](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L674-L674)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Alarm.CSequenceFailureException.Subject.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:30960:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Kind` · L675–675

[Drilling.Common/Alarm/CAlarmManager.cs:675–675](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L675-L675)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Alarm.CSequenceFailureException.Kind |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:30960:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Kind` · L675–675

[Drilling.Common/Alarm/CAlarmManager.cs:675–675](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L675-L675)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Alarm.CSequenceFailureException.Kind.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:30960:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `AlarmId` · L676–676

[Drilling.Common/Alarm/CAlarmManager.cs:676–676](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L676-L676)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Alarm.CSequenceFailureException.AlarmId |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:30960:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 676 | conditional-expression | 조건에 따라 결과식을 선택합니다: Subject.Length == 0 ? $"SEQ_{Scenario}_NG" : $"SEQ_{Scenario}_{Subject}_{Kind}" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ActionScenario` · L677–683

[Drilling.Common/Alarm/CAlarmManager.cs:677–683](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L677-L683)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Alarm.CSequenceFailureException.ActionScenario(string) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:30960:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| id | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Alarm/CAlarmManager.cs:700–700](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L700-L700) | ActionScenario | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 677 | id.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 678 | id.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 679 | id.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 680 | id.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 681 | id.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 682 | id.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 683 | id.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 677 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: id.StartsWith("MOVE_", StringComparison.Ordinal) |
| 677 | conditional-expression | 조건에 따라 결과식을 선택합니다: id.StartsWith("MOVE_", StringComparison.Ordinal) ? "PROCESS_MOVE" : id.StartsWith("DISTORTION_", StringComparison.Ordinal) ? "DISTORTION" : id.StartsWith("IOF_", StringComparison.Ordinal) ? "IOF" : id.StartsWith("DOREADY_", String |
| 678 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: id.StartsWith("DISTORTION_", StringComparison.Ordinal) |
| 678 | conditional-expression | 조건에 따라 결과식을 선택합니다: id.StartsWith("DISTORTION_", StringComparison.Ordinal) ? "DISTORTION" : id.StartsWith("IOF_", StringComparison.Ordinal) ? "IOF" : id.StartsWith("DOREADY_", StringComparison.Ordinal) ? "DOREADY" : id.StartsWith("PROCESS_", StringCo |
| 679 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: id.StartsWith("IOF_", StringComparison.Ordinal) |
| 679 | conditional-expression | 조건에 따라 결과식을 선택합니다: id.StartsWith("IOF_", StringComparison.Ordinal) ? "IOF" : id.StartsWith("DOREADY_", StringComparison.Ordinal) ? "DOREADY" : id.StartsWith("PROCESS_", StringComparison.Ordinal) ? "PROCESS" : id.StartsWith("REVIEW_", StringCompariso |
| 680 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: id.StartsWith("DOREADY_", StringComparison.Ordinal) |
| 680 | conditional-expression | 조건에 따라 결과식을 선택합니다: id.StartsWith("DOREADY_", StringComparison.Ordinal) ? "DOREADY" : id.StartsWith("PROCESS_", StringComparison.Ordinal) ? "PROCESS" : id.StartsWith("REVIEW_", StringComparison.Ordinal) ? "REVIEW" : id.StartsWith("TPM_", StringCompar |
| 681 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: id.StartsWith("PROCESS_", StringComparison.Ordinal) |
| 681 | conditional-expression | 조건에 따라 결과식을 선택합니다: id.StartsWith("PROCESS_", StringComparison.Ordinal) ? "PROCESS" : id.StartsWith("REVIEW_", StringComparison.Ordinal) ? "REVIEW" : id.StartsWith("TPM_", StringComparison.Ordinal) ? "TPM" : "AUTO" |
| 682 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: id.StartsWith("REVIEW_", StringComparison.Ordinal) |
| 682 | conditional-expression | 조건에 따라 결과식을 선택합니다: id.StartsWith("REVIEW_", StringComparison.Ordinal) ? "REVIEW" : id.StartsWith("TPM_", StringComparison.Ordinal) ? "TPM" : "AUTO" |
| 683 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: id.StartsWith("TPM_", StringComparison.Ordinal) |
| 683 | conditional-expression | 조건에 따라 결과식을 선택합니다: id.StartsWith("TPM_", StringComparison.Ordinal) ? "TPM" : "AUTO" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SignalScenario` · L684–695

[Drilling.Common/Alarm/CAlarmManager.cs:684–695](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L684-L695)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Alarm.CSequenceFailureException.SignalScenario(string, string) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:30960:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| id | string | None | False /  |
| fallback | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Alarm/CAlarmManager.cs:702–702](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L702-L702) | SignalScenario | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 686 | id.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 687 | id.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 688 | id.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 689 | id.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 690 | id.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 691 | id.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 691 | id.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 691 | id.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 691 | id.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 692 | id.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 692 | id.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 693 | id.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 693 | id.Contains | resolved | bool string.Contains(string, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 686 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: id.Contains("DISTORTION", StringComparison.Ordinal) |
| 686 | if | 조건에 따라 분기합니다: if (id.Contains("DISTORTION", StringComparison.Ordinal)) |
| 686 | return | 호출자에게 값 또는 제어를 반환합니다: return "DISTORTION"; |
| 687 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: id.Contains("TOP_POWERMETER", StringComparison.Ordinal) |
| 687 | if | 조건에 따라 분기합니다: if (id.Contains("TOP_POWERMETER", StringComparison.Ordinal) &#124;&#124; id == "PROCESS_SEQUENCE_TPM_LASER_ON") |
| 687 | return | 호출자에게 값 또는 제어를 반환합니다: return "TPM"; |
| 688 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: id.Contains("DOREADY", StringComparison.Ordinal) |
| 688 | if | 조건에 따라 분기합니다: if (id.Contains("DOREADY", StringComparison.Ordinal)) |
| 688 | return | 호출자에게 값 또는 제어를 반환합니다: return "DOREADY"; |
| 689 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: id.Contains("DO_ALIGN", StringComparison.Ordinal) |
| 689 | if | 조건에 따라 분기합니다: if (id.Contains("DO_ALIGN", StringComparison.Ordinal) &#124;&#124; id == "STAGE_MCC_BUSY_FLAGS") |
| 689 | return | 호출자에게 값 또는 제어를 반환합니다: return "DO_ALIGN"; |
| 690 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: id.Contains("IOF", StringComparison.Ordinal) |
| 690 | if | 조건에 따라 분기합니다: if (id.Contains("IOF", StringComparison.Ordinal)) |
| 690 | return | 호출자에게 값 또는 제어를 반환합니다: return "IOF"; |
| 691 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: id.Contains("_SDC", StringComparison.Ordinal) |
| 691 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: id.Contains("REVIEW_MOVE_START", StringComparison.Ordinal) |
| 691 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: id.Contains("REVIEW_GENERAL_RUNNING", StringComparison.Ordinal) |
| 691 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: id.StartsWith("PROCESS_REVIEW_", StringComparison.Ordinal) |
| 691 | if | 조건에 따라 분기합니다: if (id.Contains("_SDC", StringComparison.Ordinal) &#124;&#124; id.Contains("REVIEW_MOVE_START", StringComparison.Ordinal) &#124;&#124; id.Contains("REVIEW_GENERAL_RUNNING", StringComparison.Ordinal) &#124;&#124; id.StartsWith("PROCESS_REVIEW_", StringCom…) |
| 691 | return | 호출자에게 값 또는 제어를 반환합니다: return "PROCESS_MOVE"; |
| 692 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: id.Contains("HANDSHAKE_", StringComparison.Ordinal) |
| 692 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: id.Contains("_PROCESS_", StringComparison.Ordinal) |
| 692 | if | 조건에 따라 분기합니다: if (id.Contains("HANDSHAKE_", StringComparison.Ordinal) && id.Contains("_PROCESS_", StringComparison.Ordinal)) |
| 692 | return | 호출자에게 값 또는 제어를 반환합니다: return "PROCESS"; |
| 693 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: id.Contains("HANDSHAKE_", StringComparison.Ordinal) |
| 693 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: id.Contains("_REVIEW_", StringComparison.Ordinal) |
| 693 | if | 조건에 따라 분기합니다: if (id.Contains("HANDSHAKE_", StringComparison.Ordinal) && id.Contains("_REVIEW_", StringComparison.Ordinal)) |
| 693 | return | 호출자에게 값 또는 제어를 반환합니다: return "REVIEW"; |
| 694 | return | 호출자에게 값 또는 제어를 반환합니다: return fallback; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SignalScenario"]
 N0["L686 if"]
 M -->|포함| N0
 N1["L687 if"]
 M -->|포함| N1
 N2["L688 if"]
 M -->|포함| N2
 N3["L689 if"]
 M -->|포함| N3
 N4["L690 if"]
 M -->|포함| N4
 N5["L691 if"]
 M -->|포함| N5
 N6["L692 if"]
 M -->|포함| N6
 N7["L693 if"]
 M -->|포함| N7
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Existing` · L696–698

[Drilling.Common/Alarm/CAlarmManager.cs:696–698](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L696-L698)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Alarm.CSequenceFailureException? Drilling.Common.Alarm.CSequenceFailureException.Existing(System.Exception) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.Common.Alarm.CSequenceFailureException? |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:30960:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| error | System.Exception | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Alarm/CAlarmManager.cs:698–698](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L698-L698) | Existing | False |
| [Drilling.Common/Alarm/CAlarmManager.cs:699–699](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L699-L699) | Existing | False |
| [Drilling.Common/Alarm/CAlarmManager.cs:701–701](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L701-L701) | Existing | False |
| [Drilling.Common/Alarm/CAlarmManager.cs:703–703](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L703-L703) | Existing | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 697 | group.InnerExceptions.Select(Existing).FirstOrDefault | resolved | Drilling.Common.Alarm.CSequenceFailureException? System.Collections.Generic.IEnumerable<Drilling.Common.Alarm.CSequenceFailureException?>.FirstOrDefault<Drilling.Common.Alarm.CSequenceFailureException?>(System.Func<Drilling.Common.Alarm.CSequenceFailureException?, bool>) |
| 697 | group.InnerExceptions.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Alarm.CSequenceFailureException?> System.Collections.Generic.IEnumerable<System.Exception>.Select<System.Exception, Drilling.Common.Alarm.CSequenceFailureException?>(System.Func<System.Exception, Drilling.Common.Alarm.CSequenceFailureException?>) |
| 698 | Existing | resolved | Drilling.Common.Alarm.CSequenceFailureException? Drilling.Common.Alarm.CSequenceFailureException.Existing(System.Exception) · Drilling.Common/Alarm/CAlarmManager.cs:696 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 696 | conditional-expression | 조건에 따라 결과식을 선택합니다: error is CSequenceFailureException found ? found : error is AggregateException group ? group.InnerExceptions.Select(Existing).FirstOrDefault(item => item is not null) : error.InnerException is { } inner ? Existing(inner) : null |
| 697 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.InnerExceptions.Select(Existing).FirstOrDefault(item => item is not null) |
| 697 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.InnerExceptions.Select(Existing) |
| 697 | conditional-expression | 조건에 따라 결과식을 선택합니다: error is AggregateException group ? group.InnerExceptions.Select(Existing).FirstOrDefault(item => item is not null) : error.InnerException is { } inner ? Existing(inner) : null |
| 698 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Existing(inner) |
| 698 | conditional-expression | 조건에 따라 결과식을 선택합니다: error.InnerException is { } inner ? Existing(inner) : null |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Action` · L699–700

[Drilling.Common/Alarm/CAlarmManager.cs:699–700](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L699-L700)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Alarm.CSequenceFailureException Drilling.Common.Alarm.CSequenceFailureException.Action(string, System.Exception) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.Common.Alarm.CSequenceFailureException |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:30960:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| id | string | None | False /  |
| error | System.Exception | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Station/CStageReviewSequences.cs:470–470](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStageReviewSequences.cs#L470-L470) | CSequenceFailureException.Action | False |
| [Drilling.Common/Station/CStageReviewSequences.cs:619–619](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStageReviewSequences.cs#L619-L619) | CSequenceFailureException.Action | False |
| [Drilling.Common/Station/CStageReviewSequences.cs:725–725](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStageReviewSequences.cs#L725-L725) | CSequenceFailureException.Action | False |
| [Drilling.Common/Station/CStageReviewSequences.cs:828–828](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStageReviewSequences.cs#L828-L828) | CSequenceFailureException.Action | False |
| [Drilling.Common/Station/CStationProcess.cs:5442–5442](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStationProcess.cs#L5442-L5442) | CSequenceFailureException.Action | False |
| [Drilling.Common/Station/CStationProcess.cs:5457–5457](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStationProcess.cs#L5457-L5457) | CSequenceFailureException.Action | False |
| [Drilling.Common/Station/CStationProcess.cs:5518–5518](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStationProcess.cs#L5518-L5518) | CSequenceFailureException.Action | False |
| [Drilling.Common/Station/CStationProcess.cs:5600–5600](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStationProcess.cs#L5600-L5600) | CSequenceFailureException.Action | False |
| [Drilling.Common/Station/CStationProcess.cs:6451–6451](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStationProcess.cs#L6451-L6451) | CSequenceFailureException.Action | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 699 | Existing | resolved | Drilling.Common.Alarm.CSequenceFailureException? Drilling.Common.Alarm.CSequenceFailureException.Existing(System.Exception) · Drilling.Common/Alarm/CAlarmManager.cs:696 |
| 700 | Signal | resolved | Drilling.Common.Alarm.CSequenceFailureException Drilling.Common.Alarm.CSequenceFailureException.Signal(string, string, bool, System.Exception) · Drilling.Common/Alarm/CAlarmManager.cs:701 |
| 700 | new | resolved | Drilling.Common.Alarm.CSequenceFailureException.CSequenceFailureException(string, string, string, System.Exception) · Drilling.Common/Alarm/CAlarmManager.cs:670 |
| 700 | ActionScenario | resolved | string Drilling.Common.Alarm.CSequenceFailureException.ActionScenario(string) · Drilling.Common/Alarm/CAlarmManager.cs:677 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 699 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Existing(error) |
| 700 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Signal(wait.Scenario, wait.Signal, true, error) |
| 700 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(ActionScenario(id), id, "NG", error) |
| 700 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ActionScenario(id) |
| 700 | conditional-expression | 조건에 따라 결과식을 선택합니다: error is CSequenceSignalCanceledException wait ? Signal(wait.Scenario, wait.Signal, true, error) : new(ActionScenario(id), id, "NG", error) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Signal` · L701–702

[Drilling.Common/Alarm/CAlarmManager.cs:701–702](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L701-L702)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Alarm.CSequenceFailureException Drilling.Common.Alarm.CSequenceFailureException.Signal(string, string, bool, System.Exception) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.Common.Alarm.CSequenceFailureException |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:30960:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| scenario | string | None | False /  |
| id | string | None | False /  |
| timeout | bool | None | False /  |
| error | System.Exception | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Alarm/CAlarmManager.cs:700–700](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L700-L700) | Signal | False |
| [Drilling.Common/Station/CStageReviewSequences.cs:358–358](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStageReviewSequences.cs#L358-L358) | CSequenceFailureException.Signal | False |
| [Drilling.Common/Station/CStageReviewSequences.cs:365–365](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStageReviewSequences.cs#L365-L365) | CSequenceFailureException.Signal | False |
| [Drilling.Common/Station/CStageReviewSequences.cs:453–453](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStageReviewSequences.cs#L453-L453) | CSequenceFailureException.Signal | False |
| [Drilling.Common/Station/CStationProcess.cs:5477–5477](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStationProcess.cs#L5477-L5477) | CSequenceFailureException.Signal | False |
| [Drilling.Common/Station/CStationProcess.cs:5507–5507](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStationProcess.cs#L5507-L5507) | CSequenceFailureException.Signal | False |
| [Drilling.Common/Station/CStationProcess.cs:5539–5539](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStationProcess.cs#L5539-L5539) | CSequenceFailureException.Signal | False |
| [Drilling.Common/Station/CStationProcess.cs:5592–5592](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStationProcess.cs#L5592-L5592) | CSequenceFailureException.Signal | False |
| [Drilling.UI/Menu/Menus/CMenuManual.cs:7013–7013](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.cs#L7013-L7013) | Drilling.Common.Alarm.CSequenceFailureException.Signal | False |
| [Drilling.UI/Menu/Menus/CMenuManual.cs:7038–7038](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.cs#L7038-L7038) | Drilling.Common.Alarm.CSequenceFailureException.Signal | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 701 | Existing | resolved | Drilling.Common.Alarm.CSequenceFailureException? Drilling.Common.Alarm.CSequenceFailureException.Existing(System.Exception) · Drilling.Common/Alarm/CAlarmManager.cs:696 |
| 702 | new | resolved | Drilling.Common.Alarm.CSequenceFailureException.CSequenceFailureException(string, string, string, System.Exception) · Drilling.Common/Alarm/CAlarmManager.cs:670 |
| 702 | SignalScenario | resolved | string Drilling.Common.Alarm.CSequenceFailureException.SignalScenario(string, string) · Drilling.Common/Alarm/CAlarmManager.cs:684 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 701 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Existing(error) |
| 702 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(SignalScenario(id, scenario), id, timeout ? "TIMEOUT" : "NG", error) |
| 702 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SignalScenario(id, scenario) |
| 702 | conditional-expression | 조건에 따라 결과식을 선택합니다: timeout ? "TIMEOUT" : "NG" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ScenarioFailure` · L703–703

[Drilling.Common/Alarm/CAlarmManager.cs:703–703](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L703-L703)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Alarm.CSequenceFailureException Drilling.Common.Alarm.CSequenceFailureException.ScenarioFailure(string, System.Exception) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.Common.Alarm.CSequenceFailureException |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:30960:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| scenario | string | None | False /  |
| error | System.Exception | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Station/CStationProcess.cs:5414–5414](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStationProcess.cs#L5414-L5414) | CSequenceFailureException.ScenarioFailure | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 703 | Existing | resolved | Drilling.Common.Alarm.CSequenceFailureException? Drilling.Common.Alarm.CSequenceFailureException.Existing(System.Exception) · Drilling.Common/Alarm/CAlarmManager.cs:696 |
| 703 | new | resolved | Drilling.Common.Alarm.CSequenceFailureException.CSequenceFailureException(string, string, string, System.Exception) · Drilling.Common/Alarm/CAlarmManager.cs:670 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 703 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Existing(error) |
| 703 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(scenario, "", "NG", error) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Publish` · L704–710

[Drilling.Common/Alarm/CAlarmManager.cs:704–710](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L704-L710)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Alarm.CSequenceFailureException.Publish(System.Action<Drilling.Common.Alarm.CSequenceFailureException>?) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:30960:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| subscribers | System.Action<Drilling.Common.Alarm.CSequenceFailureException>? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Station/CStageReviewSequences.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStageReviewSequences.cs#L23-L23) | failure.Publish | False |
| [Drilling.Common/Station/CStationProcess.cs:5142–5142](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Station/CStationProcess.cs#L5142-L5142) | failure.Publish | False |
| [Drilling.UI/Menu/Menus/CMenuManual.cs:7013–7013](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.cs#L7013-L7013) | Drilling.Common.Alarm.CSequenceFailureException.Signal("DO_ALIGN", RequestId, exception is TimeoutException or OperationCanceledException, exception).Publish | False |
| [Drilling.UI/Menu/Menus/CMenuManual.cs:7038–7038](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.cs#L7038-L7038) | Drilling.Common.Alarm.CSequenceFailureException.Signal("DO_ALIGN", RequestId, exception is TimeoutException or OperationCanceledException, exception).Publish | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 706 | Interlocked.Exchange | resolved | int System.Threading.Interlocked.Exchange(ref int, int) |
| 707 | subscribers.GetInvocationList | resolved · 동적 구현 선택 가능 | System.Delegate[] System.MulticastDelegate.GetInvocationList() |
| 708 | ((Action<CSequenceFailureException>)subscriber) | resolved · 동적 구현 선택 가능 | void System.Action<Drilling.Common.Alarm.CSequenceFailureException>.Invoke(Drilling.Common.Alarm.CSequenceFailureException) |
| 709 | System.Diagnostics.Trace.TraceError | resolved | void System.Diagnostics.Trace.TraceError(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 706 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.Exchange(ref _reported, 1) |
| 706 | if | 조건에 따라 분기합니다: if (subscribers is null &#124;&#124; Interlocked.Exchange(ref _reported, 1) != 0) |
| 706 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 707 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: subscribers.GetInvocationList() |
| 707 | foreach | 컬렉션 요소를 순회합니다: foreach (var subscriber in subscribers.GetInvocationList()) |
| 708 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Action<CSequenceFailureException>)subscriber)(this) |
| 708 | try | 예외 처리 범위입니다: try |
| 709 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.Diagnostics.Trace.TraceError($"Sequence alarm publish failed: {AlarmId}: {error}") |
| 709 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 709 | catch | 지정 예외를 처리합니다: catch  |
| 709 | try | 예외 처리 범위입니다: try |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Publish"]
 N0["L706 if"]
 M -->|포함| N0
 N1["L707 foreach"]
 M -->|포함| N1
 N2["L708 try"]
 N1 -->|포함| N2
 N3["L709 catch"]
 N2 -->|포함| N3
 N4["L709 catch"]
 N2 -->|포함| N4
 N5["L709 try"]
 N2 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Scenario` · L717–717

[Drilling.Common/Alarm/CAlarmManager.cs:717–717](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L717-L717)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Alarm.CSequenceSignalCanceledException.Scenario |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:34969:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Scenario` · L717–717

[Drilling.Common/Alarm/CAlarmManager.cs:717–717](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L717-L717)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Alarm.CSequenceSignalCanceledException.Scenario.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:34969:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Signal` · L718–718

[Drilling.Common/Alarm/CAlarmManager.cs:718–718](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L718-L718)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Alarm.CSequenceSignalCanceledException.Signal |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:34969:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Signal` · L718–718

[Drilling.Common/Alarm/CAlarmManager.cs:718–718](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L718-L718)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Alarm.CSequenceSignalCanceledException.Signal.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:34969:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Append` · L727–727

[Drilling.Common/Alarm/CAlarmManager.cs:727–727](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L727-L727)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Alarm.IAlarmHistoryStore.Append(Drilling.Common.Alarm.ST_ALARM_DATA) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:35583:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| alarm | Drilling.Common.Alarm.ST_ALARM_DATA | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Alarm/CAlarmManager.cs:382–382](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L382-L382) | _history!.Append | True |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Read` · L728–728

[Drilling.Common/Alarm/CAlarmManager.cs:728–728](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L728-L728)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Alarm.ST_ALARM_HISTORY_RESULT Drilling.Common.Alarm.IAlarmHistoryStore.Read(System.DateTime, System.DateTime, System.Threading.CancellationToken) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Alarm.ST_ALARM_HISTORY_RESULT |
| 소속 타입 | source:Drilling.Common/Alarm/CAlarmManager.cs:35583:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| from | System.DateTime | None | False /  |
| through | System.DateTime | None | False /  |
| token | System.Threading.CancellationToken | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Alarm/CAlarmManager.cs:336–336](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Alarm/CAlarmManager.cs#L336-L336) | .Read | True |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.Common/Alarm/CAlarmManager.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
