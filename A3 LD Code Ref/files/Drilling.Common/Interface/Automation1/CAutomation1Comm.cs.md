# Drilling.Common/Interface/Automation1/CAutomation1Comm.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c685e8bb1d4a6561222c2760cabffde8882a1e21 |
| 원본 SHA256 | 75f312f33eea5174ad41a1548be6ddeeb44090ec7ade416158e475c5756b4738 |
| 파일 분류 | code |
| 원본 크기/행 | 89,863 bytes / 1,950 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs) |

## 파일의 역할과 읽는 순서

외부 통신과 장치 인터페이스를 연결합니다. 요청 생성·전송·수신·장치 실행을 같은 의미로 합치지 않습니다.

![파일 관계도](../../../../diagrams/files/eeac03ce4c71b2868950.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CAutomation1Comm | ClassDeclaration | 9–1949 | CAutomation1Comm: CCommBase(data, option) |
| CAutoAxis | RecordDeclaration | 1824–1833 | CAutoAxis |
| CBufferedRunRequest | RecordDeclaration | 1835–1835 | CBufferedRunRequest |
| CBufferedRunQueue | RecordDeclaration | 1836–1836 | CBufferedRunQueue |
| CBufferedRunTaskState | RecordDeclaration | 1837–1850 | CBufferedRunTaskState |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| DefaultTaskIndex | FieldDeclaration | L13–13 | int Drilling.Common.Interface.CAutomation1Comm.DefaultTaskIndex |
| CommandQueuePollIntervalMs | FieldDeclaration | L14–14 | int Drilling.Common.Interface.CAutomation1Comm.CommandQueuePollIntervalMs |
| CommandQueueCleanupTimeoutMs | FieldDeclaration | L15–15 | int Drilling.Common.Interface.CAutomation1Comm.CommandQueueCleanupTimeoutMs |
| _commLock | FieldDeclaration | L16–16 | System.Threading.SemaphoreSlim Drilling.Common.Interface.CAutomation1Comm._commLock |
| _statusReadLock | FieldDeclaration | L19–19 | System.Threading.SemaphoreSlim Drilling.Common.Interface.CAutomation1Comm._statusReadLock |
| _activeBufferedRunLock | FieldDeclaration | L20–20 | object Drilling.Common.Interface.CAutomation1Comm._activeBufferedRunLock |
| _controller | FieldDeclaration | L21–21 | Controller? Drilling.Common.Interface.CAutomation1Comm._controller |
| _activeBufferedRunCancellation | FieldDeclaration | L22–22 | System.Threading.CancellationTokenSource? Drilling.Common.Interface.CAutomation1Comm._activeBufferedRunCancellation |
| _bufferedRunChanged | FieldDeclaration | L23–23 | System.Threading.Tasks.TaskCompletionSource Drilling.Common.Interface.CAutomation1Comm._bufferedRunChanged |
| _activeBufferedRunTaskStates | FieldDeclaration | L24–24 | System.Collections.Generic.IReadOnlyDictionary<int, Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState> Drilling.Common.Interface.CAutomation1Comm._activeBufferedRunTaskStates |
| _activeBufferedRunRequestedTasks | FieldDeclaration | L25–25 | System.Collections.Generic.IReadOnlySet<int> Drilling.Common.Interface.CAutomation1Comm._activeBufferedRunRequestedTasks |
| _lastTaskStatusResponses | FieldDeclaration | L26–26 | System.Collections.Generic.Dictionary<int, string> Drilling.Common.Interface.CAutomation1Comm._lastTaskStatusResponses |
| AxisValidator | PropertyDeclaration | L27–27 | System.Func<int, System.Collections.Generic.IReadOnlyList<string>, string?>? Drilling.Common.Interface.CAutomation1Comm.AxisValidator |
| get_AxisValidator | GetAccessorDeclaration | L27–27 | System.Func<int, System.Collections.Generic.IReadOnlyList<string>, string?>? Drilling.Common.Interface.CAutomation1Comm.AxisValidator.get |
| set_AxisValidator | SetAccessorDeclaration | L27–27 | void Drilling.Common.Interface.CAutomation1Comm.AxisValidator.set |
| Connect | MethodDeclaration | L30–55 | System.Threading.Tasks.Task Drilling.Common.Interface.CAutomation1Comm.Connect(System.Threading.CancellationToken) |
| Disconnect | MethodDeclaration | L57–75 | System.Threading.Tasks.Task Drilling.Common.Interface.CAutomation1Comm.Disconnect(System.Threading.CancellationToken) |
| Execute | MethodDeclaration | L77–163 | System.Threading.Tasks.Task<string> Drilling.Common.Interface.CAutomation1Comm.Execute(string, System.Threading.CancellationToken) |
| SelectValue | LocalFunctionStatement | L114–117 | string SelectValue() |
| AcquireCommandLockOrReadBufferedStatus | MethodDeclaration | L165–201 | System.Threading.Tasks.Task<string?> Drilling.Common.Interface.CAutomation1Comm.AcquireCommandLockOrReadBufferedStatus(string, System.Threading.CancellationToken) |
| FinishBufferedRunAfterStatusReads | MethodDeclaration | L203–216 | System.Threading.Tasks.Task Drilling.Common.Interface.CAutomation1Comm.FinishBufferedRunAfterStatusReads(System.Threading.CancellationTokenSource) |
| RegisterActiveBufferedRun | MethodDeclaration | L218–237 | void Drilling.Common.Interface.CAutomation1Comm.RegisterActiveBufferedRun(System.Threading.CancellationTokenSource, string) |
| UnregisterActiveBufferedRun | MethodDeclaration | L239–251 | void Drilling.Common.Interface.CAutomation1Comm.UnregisterActiveBufferedRun(System.Threading.CancellationTokenSource) |
| SignalBufferedRunChanged | MethodDeclaration | L254–259 | void Drilling.Common.Interface.CAutomation1Comm.SignalBufferedRunChanged() |
| TryReadActiveBufferedRunTaskStatus | MethodDeclaration | L261–298 | bool Drilling.Common.Interface.CAutomation1Comm.TryReadActiveBufferedRunTaskStatus(string, out string) |
| TryExecuteActiveBufferedRunStatusRead | MethodDeclaration | L300–358 | System.Threading.Tasks.Task<string?> Drilling.Common.Interface.CAutomation1Comm.TryExecuteActiveBufferedRunStatusRead(string, System.Threading.CancellationToken) |
| ReadBufferedRunStatus | LocalFunctionStatement | L320–323 | string ReadBufferedRunStatus() |
| TryGetActiveBufferedRunController | MethodDeclaration | L360–373 | bool Drilling.Common.Interface.CAutomation1Comm.TryGetActiveBufferedRunController(out Controller) |
| IsBufferedRunReadOnlyStatusRequest | MethodDeclaration | L375–425 | bool Drilling.Common.Interface.CAutomation1Comm.IsBufferedRunReadOnlyStatusRequest(string) |
| RememberTaskStatusResponse | MethodDeclaration | L427–445 | void Drilling.Common.Interface.CAutomation1Comm.RememberTaskStatusResponse(string, string) |
| InvalidateTaskStatusForScriptRun | MethodDeclaration | L447–454 | void Drilling.Common.Interface.CAutomation1Comm.InvalidateTaskStatusForScriptRun(string) |
| TryReadScriptRunTaskRequest | MethodDeclaration | L456–465 | bool Drilling.Common.Interface.CAutomation1Comm.TryReadScriptRunTaskRequest(string, out int) |
| CancelActiveBufferedRunIfStopCommand | MethodDeclaration | L467–473 | void Drilling.Common.Interface.CAutomation1Comm.CancelActiveBufferedRunIfStopCommand(string) |
| CancelActiveBufferedRun | MethodDeclaration | L475–481 | void Drilling.Common.Interface.CAutomation1Comm.CancelActiveBufferedRun() |
| IsBufferedRunCommand | MethodDeclaration | L483–498 | bool Drilling.Common.Interface.CAutomation1Comm.IsBufferedRunCommand(string) |
| IsBufferedRunStopCommand | MethodDeclaration | L500–526 | bool Drilling.Common.Interface.CAutomation1Comm.IsBufferedRunStopCommand(string) |
| IsTaskStopCommand | MethodDeclaration | L528–538 | bool Drilling.Common.Interface.CAutomation1Comm.IsTaskStopCommand(string) |
| TryReadTaskStatusRequest | MethodDeclaration | L540–589 | bool Drilling.Common.Interface.CAutomation1Comm.TryReadTaskStatusRequest(string, out int) |
| TryGetAutomationBody | MethodDeclaration | L591–613 | bool Drilling.Common.Interface.CAutomation1Comm.TryGetAutomationBody(string, out string) |
| ReadAutomationSection | MethodDeclaration | L615–619 | string Drilling.Common.Interface.CAutomation1Comm.ReadAutomationSection(string) |
| ConnectLocked | MethodDeclaration | L621–657 | bool Drilling.Common.Interface.CAutomation1Comm.ConnectLocked() |
| ConnectController | MethodDeclaration | L659–672 | Controller Drilling.Common.Interface.CAutomation1Comm.ConnectController() |
| ExecuteAutomation1Function | MethodDeclaration | L674–709 | string Drilling.Common.Interface.CAutomation1Comm.ExecuteAutomation1Function(Controller, string, System.Threading.CancellationToken) |
| ExecuteFeedbackFunction | MethodDeclaration | L711–729 | string Drilling.Common.Interface.CAutomation1Comm.ExecuteFeedbackFunction(Controller, string[]) |
| ExecuteScriptFunction | MethodDeclaration | L731–751 | string Drilling.Common.Interface.CAutomation1Comm.ExecuteScriptFunction(Controller, string, System.Threading.CancellationToken) |
| ExecuteTaskFunction | MethodDeclaration | L753–787 | string Drilling.Common.Interface.CAutomation1Comm.ExecuteTaskFunction(Controller, string) |
| ExecuteCommandFunction | MethodDeclaration | L789–802 | string Drilling.Common.Interface.CAutomation1Comm.ExecuteCommandFunction(Controller, string) |
| UploadScript | MethodDeclaration | L804–815 | string Drilling.Common.Interface.CAutomation1Comm.UploadScript(Controller, System.Collections.Generic.IReadOnlyList<string>) |
| RunControllerScript | MethodDeclaration | L817–838 | string Drilling.Common.Interface.CAutomation1Comm.RunControllerScript(Controller, System.Collections.Generic.IReadOnlyList<string>, bool) |
| RunLocalScript | MethodDeclaration | L840–855 | string Drilling.Common.Interface.CAutomation1Comm.RunLocalScript(Controller, System.Collections.Generic.IReadOnlyList<string>) |
| RunBufferedScript | MethodDeclaration | L857–871 | string Drilling.Common.Interface.CAutomation1Comm.RunBufferedScript(Controller, System.Collections.Generic.IReadOnlyList<string>, System.Threading.CancellationToken) |
| RunBufferedScriptGroup | MethodDeclaration | L873–899 | string Drilling.Common.Interface.CAutomation1Comm.RunBufferedScriptGroup(Controller, System.Collections.Generic.IReadOnlyList<string>, System.Threading.CancellationToken) |
| RunBufferedControllerFiles | MethodDeclaration | L901–953 | string Drilling.Common.Interface.CAutomation1Comm.RunBufferedControllerFiles(Controller, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunRequest>, int, int, int, System.Threading.CancellationToken) |
| WaitForBufferedRunTasksComplete | MethodDeclaration | L955–979 | void Drilling.Common.Interface.CAutomation1Comm.WaitForBufferedRunTasksComplete(Controller, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue>, int, System.Threading.CancellationToken) |
| ReadBufferedRunTaskState | MethodDeclaration | L981–998 | Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState Drilling.Common.Interface.CAutomation1Comm.ReadBufferedRunTaskState(Controller, Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue) |
| ReadBufferedRunTaskStates | MethodDeclaration | L1000–1009 | Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState[] Drilling.Common.Interface.CAutomation1Comm.ReadBufferedRunTaskStates(Controller, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue>) |
| FindBufferedRunErrorState | MethodDeclaration | L1011–1022 | Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState? Drilling.Common.Interface.CAutomation1Comm.FindBufferedRunErrorState(System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState>) |
| AreBufferedRunQueuesComplete | MethodDeclaration | L1024–1035 | bool Drilling.Common.Interface.CAutomation1Comm.AreBufferedRunQueuesComplete(System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState>) |
| ThrowIfBufferedRunTimeout | MethodDeclaration | L1037–1049 | void Drilling.Common.Interface.CAutomation1Comm.ThrowIfBufferedRunTimeout(long, int, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState>) |
| WaitBufferedRunPollInterval | MethodDeclaration | L1051–1072 | void Drilling.Common.Interface.CAutomation1Comm.WaitBufferedRunPollInterval(long, int, System.Threading.CancellationToken) |
| ReadBufferedRunRequests | MethodDeclaration | L1074–1083 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunRequest> Drilling.Common.Interface.CAutomation1Comm.ReadBufferedRunRequests(System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue>) |
| UpdateActiveBufferedRunTaskStates | MethodDeclaration | L1085–1094 | void Drilling.Common.Interface.CAutomation1Comm.UpdateActiveBufferedRunTaskStates(Controller, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue>) |
| SetActiveBufferedRunTaskStates | MethodDeclaration | L1096–1111 | void Drilling.Common.Interface.CAutomation1Comm.SetActiveBufferedRunTaskStates(System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState>) |
| FormatActiveBufferedRunTaskStatus | MethodDeclaration | L1113–1118 | string Drilling.Common.Interface.CAutomation1Comm.FormatActiveBufferedRunTaskStatus(Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState) |
| FormatBufferedRunTaskStatusStarting | MethodDeclaration | L1120–1123 | string Drilling.Common.Interface.CAutomation1Comm.FormatBufferedRunTaskStatusStarting(int) |
| FormatActiveBufferedRunTaskState | MethodDeclaration | L1125–1147 | string Drilling.Common.Interface.CAutomation1Comm.FormatActiveBufferedRunTaskState(Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState) |
| HasBufferedRunQueueActivity | MethodDeclaration | L1149–1152 | bool Drilling.Common.Interface.CAutomation1Comm.HasBufferedRunQueueActivity(Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState) |
| IsBufferedRunQueueComplete | MethodDeclaration | L1154–1163 | bool Drilling.Common.Interface.CAutomation1Comm.IsBufferedRunQueueComplete(Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState) |
| FormatBufferedRunTaskStates | MethodDeclaration | L1165–1174 | string Drilling.Common.Interface.CAutomation1Comm.FormatBufferedRunTaskStates(System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState>) |
| StopBufferedRunTasks | MethodDeclaration | L1176–1194 | void Drilling.Common.Interface.CAutomation1Comm.StopBufferedRunTasks(Controller, System.Collections.Generic.IEnumerable<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunRequest>, System.Collections.Generic.ICollection<System.Exception>) |
| SelectTaskIndex | LocalFunctionStatement | L1178–1181 | int SelectTaskIndex(Drilling.Common.Interface.CAutomation1Comm.CBufferedRunRequest) |
| EndBufferedCommandQueues | MethodDeclaration | L1196–1216 | void Drilling.Common.Interface.CAutomation1Comm.EndBufferedCommandQueues(Controller, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue>, int, System.Collections.Generic.ICollection<System.Exception>) |
| ReadCommandQueueCleanupTimeoutMs | MethodDeclaration | L1218–1231 | int Drilling.Common.Interface.CAutomation1Comm.ReadCommandQueueCleanupTimeoutMs(System.Exception?, int) |
| AddCleanupExceptions | MethodDeclaration | L1233–1246 | void Drilling.Common.Interface.CAutomation1Comm.AddCleanupExceptions(System.Exception, System.Collections.Generic.IReadOnlyCollection<System.Exception>) |
| SelectMessage | LocalFunctionStatement | L1240–1243 | string SelectMessage(System.Exception) |
| StopTask | MethodDeclaration | L1248–1253 | string Drilling.Common.Interface.CAutomation1Comm.StopTask(Controller, int) |
| ReadTaskStatus | MethodDeclaration | L1255–1261 | string Drilling.Common.Interface.CAutomation1Comm.ReadTaskStatus(Controller, int) |
| ReadTaskLineStatus | MethodDeclaration | L1263–1271 | string Drilling.Common.Interface.CAutomation1Comm.ReadTaskLineStatus(Controller, int) |
| ExecuteAxisFunction | MethodDeclaration | L1273–1417 | string Drilling.Common.Interface.CAutomation1Comm.ExecuteAxisFunction(Controller, System.Collections.Generic.IReadOnlyList<string>) |
| ExecuteIntCallback | LocalFunctionStatement | L1286–1289 | void ExecuteIntCallback(int) |
| ExecuteStringCallback | LocalFunctionStatement | L1291–1294 | void ExecuteStringCallback(string) |
| ExecuteIntCallback2 | LocalFunctionStatement | L1296–1299 | void ExecuteIntCallback2(int) |
| ExecuteStringCallback2 | LocalFunctionStatement | L1301–1304 | void ExecuteStringCallback2(string) |
| ExecuteIntCallback3 | LocalFunctionStatement | L1306–1309 | void ExecuteIntCallback3(int) |
| ExecuteStringCallback3 | LocalFunctionStatement | L1311–1314 | void ExecuteStringCallback3(string) |
| ExecuteIntCallback4 | LocalFunctionStatement | L1316–1319 | void ExecuteIntCallback4(int) |
| ExecuteStringCallback4 | LocalFunctionStatement | L1321–1324 | void ExecuteStringCallback4(string) |
| ExecuteIntCallback5 | LocalFunctionStatement | L1326–1329 | void ExecuteIntCallback5(int, double, double) |
| ExecuteStringCallback5 | LocalFunctionStatement | L1331–1334 | void ExecuteStringCallback5(string, double, double) |
| ExecuteIntCallback6 | LocalFunctionStatement | L1336–1339 | void ExecuteIntCallback6(int, double, double) |
| ExecuteStringCallback6 | LocalFunctionStatement | L1341–1344 | void ExecuteStringCallback6(string, double, double) |
| ExecuteIntCallback7 | LocalFunctionStatement | L1346–1349 | void ExecuteIntCallback7(int) |
| ExecuteStringCallback7 | LocalFunctionStatement | L1351–1354 | void ExecuteStringCallback7(string) |
| ReadAxisStatus | MethodDeclaration | L1419–1505 | string Drilling.Common.Interface.CAutomation1Comm.ReadAxisStatus(Controller, Drilling.Common.Interface.CAutomation1Comm.CAutoAxis, string, int, bool) |
| ReadStatusFlag | MethodDeclaration | L1507–1516 | string Drilling.Common.Interface.CAutomation1Comm.ReadStatusFlag(string, long) |
| ReadMotorTemperatureFromAnalogInput | MethodDeclaration | L1518–1521 | double Drilling.Common.Interface.CAutomation1Comm.ReadMotorTemperatureFromAnalogInput(StatusItemResults, AxisStatusItem, Drilling.Common.Interface.CAutomation1Comm.CAutoAxis) |
| ReadAxisStatusAnalogInputNo | MethodDeclaration | L1523–1536 | int Drilling.Common.Interface.CAutomation1Comm.ReadAxisStatusAnalogInputNo(System.Collections.Generic.IReadOnlyList<string>, int) |
| ReadAxisStatusExtendedFlag | MethodDeclaration | L1538–1551 | bool Drilling.Common.Interface.CAutomation1Comm.ReadAxisStatusExtendedFlag(System.Collections.Generic.IReadOnlyList<string>, int) |
| ReadAnalogInputNo | MethodDeclaration | L1553–1562 | int Drilling.Common.Interface.CAutomation1Comm.ReadAnalogInputNo(string) |
| ToAnalogInputStatusItem | MethodDeclaration | L1564–1579 | AxisStatusItem Drilling.Common.Interface.CAutomation1Comm.ToAnalogInputStatusItem(int) |
| CreateAxisReference | MethodDeclaration | L1581–1595 | Drilling.Common.Interface.CAutomation1Comm.CAutoAxis Drilling.Common.Interface.CAutomation1Comm.CreateAxisReference(string) |
| ExecuteAxis | MethodDeclaration | L1597–1606 | void Drilling.Common.Interface.CAutomation1Comm.ExecuteAxis(Drilling.Common.Interface.CAutomation1Comm.CAutoAxis, System.Action<int>, System.Action<string>) |
| ExecuteAxis | MethodDeclaration | L1608–1617 | void Drilling.Common.Interface.CAutomation1Comm.ExecuteAxis(Drilling.Common.Interface.CAutomation1Comm.CAutoAxis, System.Action<int, double, double>, System.Action<string, double, double>, double, double) |
| GetAxisStatusValue | MethodDeclaration | L1619–1622 | object Drilling.Common.Interface.CAutomation1Comm.GetAxisStatusValue(StatusItemResults, AxisStatusItem, Drilling.Common.Interface.CAutomation1Comm.CAutoAxis) |
| ExecuteIoFunction | MethodDeclaration | L1624–1651 | string Drilling.Common.Interface.CAutomation1Comm.ExecuteIoFunction(Controller, System.Collections.Generic.IReadOnlyList<string>) |
| ReadIo | MethodDeclaration | L1653–1662 | string Drilling.Common.Interface.CAutomation1Comm.ReadIo(Controller, string, int, int, bool) |
| ExecuteSystemFunction | MethodDeclaration | L1664–1683 | string Drilling.Common.Interface.CAutomation1Comm.ExecuteSystemFunction(Controller, System.Collections.Generic.IReadOnlyList<string>) |
| ResetController | MethodDeclaration | L1685–1689 | string Drilling.Common.Interface.CAutomation1Comm.ResetController(Controller) |
| ReadProcessorUsage | MethodDeclaration | L1691–1698 | string Drilling.Common.Interface.CAutomation1Comm.ReadProcessorUsage(Controller) |
| ExecuteStatus | MethodDeclaration | L1700–1707 | string Drilling.Common.Interface.CAutomation1Comm.ExecuteStatus(Controller) |
| EnsureController | MethodDeclaration | L1709–1722 | Controller Drilling.Common.Interface.CAutomation1Comm.EnsureController() |
| CloseController | MethodDeclaration | L1724–1743 | void Drilling.Common.Interface.CAutomation1Comm.CloseController() |
| ValidateTask | MethodDeclaration | L1745–1752 | void Drilling.Common.Interface.CAutomation1Comm.ValidateTask(Controller, int) |
| SplitColon | MethodDeclaration | L1754–1757 | string[] Drilling.Common.Interface.CAutomation1Comm.SplitColon(string) |
| SplitPipe | MethodDeclaration | L1759–1762 | string[] Drilling.Common.Interface.CAutomation1Comm.SplitPipe(string) |
| ReadInt | MethodDeclaration | L1764–1767 | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(string, string) |
| ReadInt | MethodDeclaration | L1769–1772 | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(System.Collections.Generic.IReadOnlyList<string>, int, int, string) |
| ReadDouble | MethodDeclaration | L1774–1782 | double Drilling.Common.Interface.CAutomation1Comm.ReadDouble(System.Collections.Generic.IReadOnlyList<string>, int, string) |
| ReadDouble | MethodDeclaration | L1784–1787 | double Drilling.Common.Interface.CAutomation1Comm.ReadDouble(System.Collections.Generic.IReadOnlyList<string>, int, double, string) |
| ParseIoAddress | MethodDeclaration | L1789–1801 | (int AxisNo, int BitNo, bool IsOutput) Drilling.Common.Interface.CAutomation1Comm.ParseIoAddress(string) |
| Sanitize | MethodDeclaration | L1803–1806 | string Drilling.Common.Interface.CAutomation1Comm.Sanitize(string) |
| CreateErrorResponse | MethodDeclaration | L1808–1811 | string Drilling.Common.Interface.CAutomation1Comm.CreateErrorResponse(System.Exception) |
| CreateErrorMessage | MethodDeclaration | L1813–1822 | string Drilling.Common.Interface.CAutomation1Comm.CreateErrorMessage(System.Exception) |
| CommandText | PropertyDeclaration | L1826–1832 | string Drilling.Common.Interface.CAutomation1Comm.CAutoAxis.CommandText |
| get_CommandText | GetAccessorDeclaration | L1828–1831 | string Drilling.Common.Interface.CAutomation1Comm.CAutoAxis.CommandText.get |
| FeedComplete | PropertyDeclaration | L1849–1849 | bool Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState.FeedComplete |
| get_FeedComplete | GetAccessorDeclaration | L1849–1849 | bool Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState.FeedComplete.get |
| set_FeedComplete | InitAccessorDeclaration | L1849–1849 | void Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState.FeedComplete.init |
| ExecuteConfiguredHomeSpeedFunction | MethodDeclaration | L1856–1893 | string Drilling.Common.Interface.CAutomation1Comm.ExecuteConfiguredHomeSpeedFunction(Controller, System.Collections.Generic.IReadOnlyList<string>) |
| ConfiguredHomeSpeedAxis | MethodDeclaration | L1895–1895 | AxisParameterCategory Drilling.Common.Interface.CAutomation1Comm.ConfiguredHomeSpeedAxis(ConfiguredParameters, string) |
| ValidateConfiguredHomeSpeedAxis | MethodDeclaration | L1896–1904 | string Drilling.Common.Interface.CAutomation1Comm.ValidateConfiguredHomeSpeedAxis(string) |
| IsMofReadinessReadRequest | MethodDeclaration | L1908–1914 | bool Drilling.Common.Interface.CAutomation1Comm.IsMofReadinessReadRequest(string) |
| ExecuteVariableFunction | MethodDeclaration | L1916–1932 | string Drilling.Common.Interface.CAutomation1Comm.ExecuteVariableFunction(Controller, string[]) |
| ExecuteMofReadinessFunction | MethodDeclaration | L1934–1947 | string Drilling.Common.Interface.CAutomation1Comm.ExecuteMofReadinessFunction(string[], int, System.Func<int, long>, System.Action<int, long>) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `DefaultTaskIndex` · L13–13

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L13-L13)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Interface.CAutomation1Comm.DefaultTaskIndex |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 13 | variable-initializer | 변수의 초기값을 지정합니다: DefaultTaskIndex = 1 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `CommandQueuePollIntervalMs` · L14–14

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L14-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Interface.CAutomation1Comm.CommandQueuePollIntervalMs |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 14 | variable-initializer | 변수의 초기값을 지정합니다: CommandQueuePollIntervalMs = 100 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `CommandQueueCleanupTimeoutMs` · L15–15

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Interface.CAutomation1Comm.CommandQueueCleanupTimeoutMs |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: CommandQueueCleanupTimeoutMs = 5000 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_commLock` · L16–16

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.SemaphoreSlim Drilling.Common.Interface.CAutomation1Comm._commLock |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Threading.SemaphoreSlim |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 16 | new | resolved | System.Threading.SemaphoreSlim.SemaphoreSlim(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1, 1) |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: _commLock = new(1, 1) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_statusReadLock` · L19–19

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.SemaphoreSlim Drilling.Common.Interface.CAutomation1Comm._statusReadLock |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Threading.SemaphoreSlim |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 19 | new | resolved | System.Threading.SemaphoreSlim.SemaphoreSlim(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1, 1) |
| 19 | variable-initializer | 변수의 초기값을 지정합니다: _statusReadLock = new(1, 1) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_activeBufferedRunLock` · L20–20

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L20-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | object Drilling.Common.Interface.CAutomation1Comm._activeBufferedRunLock |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | object |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 20 | new | resolved | object.Object() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 20 | variable-initializer | 변수의 초기값을 지정합니다: _activeBufferedRunLock = new() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_controller` · L21–21

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L21-L21)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Controller? Drilling.Common.Interface.CAutomation1Comm._controller |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Controller? |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_activeBufferedRunCancellation` · L22–22

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:22–22](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L22-L22)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.CancellationTokenSource? Drilling.Common.Interface.CAutomation1Comm._activeBufferedRunCancellation |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Threading.CancellationTokenSource? |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_bufferedRunChanged` · L23–23

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L23-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.TaskCompletionSource Drilling.Common.Interface.CAutomation1Comm._bufferedRunChanged |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Threading.Tasks.TaskCompletionSource |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 23 | new | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(TaskCreationOptions.RunContinuationsAsynchronously) |
| 23 | variable-initializer | 변수의 초기값을 지정합니다: _bufferedRunChanged = new(TaskCreationOptions.RunContinuationsAsynchronously) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_activeBufferedRunTaskStates` · L24–24

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L24-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<int, Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState> Drilling.Common.Interface.CAutomation1Comm._activeBufferedRunTaskStates |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<int, Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState> |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 24 | new Dictionary<int, CBufferedRunTaskState> | resolved | System.Collections.Generic.Dictionary<int, Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState>.Dictionary() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int, CBufferedRunTaskState>() |
| 24 | variable-initializer | 변수의 초기값을 지정합니다: _activeBufferedRunTaskStates = new Dictionary<int, CBufferedRunTaskState>() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_activeBufferedRunRequestedTasks` · L25–25

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L25-L25)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlySet<int> Drilling.Common.Interface.CAutomation1Comm._activeBufferedRunRequestedTasks |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlySet<int> |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 25 | new HashSet<int> | resolved | System.Collections.Generic.HashSet<int>.HashSet() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<int>() |
| 25 | variable-initializer | 변수의 초기값을 지정합니다: _activeBufferedRunRequestedTasks = new HashSet<int>() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lastTaskStatusResponses` · L26–26

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L26-L26)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<int, string> Drilling.Common.Interface.CAutomation1Comm._lastTaskStatusResponses |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.Dictionary<int, string> |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 26 | new | resolved | System.Collections.Generic.Dictionary<int, string>.Dictionary() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 26 | variable-initializer | 변수의 초기값을 지정합니다: _lastTaskStatusResponses = new() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `AxisValidator` · L27–27

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:27–27](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L27-L27)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<int, System.Collections.Generic.IReadOnlyList<string>, string?>? Drilling.Common.Interface.CAutomation1Comm.AxisValidator |
| 접근/수식자 | Internal / internal |
| 반환/값 타입 | System.Func<int, System.Collections.Generic.IReadOnlyList<string>, string?>? |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_AxisValidator` · L27–27

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:27–27](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L27-L27)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<int, System.Collections.Generic.IReadOnlyList<string>, string?>? Drilling.Common.Interface.CAutomation1Comm.AxisValidator.get |
| 접근/수식자 | Internal / get |
| 반환/값 타입 | System.Func<int, System.Collections.Generic.IReadOnlyList<string>, string?>? |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_AxisValidator` · L27–27

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:27–27](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L27-L27)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CAutomation1Comm.AxisValidator.set |
| 접근/수식자 | Internal / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Func<int, System.Collections.Generic.IReadOnlyList<string>, string?>? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Connect` · L30–55

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:30–55](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L30-L55)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Interface.CAutomation1Comm.Connect(System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 32 | _commLock.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 36 | _statusReadLock.WaitAsync(cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 36 | _statusReadLock.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 38 | Task.Run(ConnectLocked, cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<bool> System.Threading.Tasks.Task<bool>.ConfigureAwait(bool) |
| 38 | Task.Run | resolved | System.Threading.Tasks.Task<bool> System.Threading.Tasks.Task.Run<bool>(System.Func<bool>, System.Threading.CancellationToken) |
| 46 | CloseController | resolved | void Drilling.Common.Interface.CAutomation1Comm.CloseController() · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1724 |
| 47 | SetError | resolved | void Drilling.Common.Interface.CCommBase.SetError(System.Exception) · Drilling.Common/Interface/CComm.cs:120 |
| 52 | _statusReadLock.Release | resolved | int System.Threading.SemaphoreSlim.Release() |
| 53 | _commLock.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 32 | await | 비동기 완료를 기다립니다: await _commLock.WaitAsync(cancellationToken) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _commLock.WaitAsync(cancellationToken) |
| 33 | local-declaration | 지역 변수를 선언합니다: var statusReadLocked = false; |
| 33 | variable-initializer | 변수의 초기값을 지정합니다: statusReadLocked = false |
| 34 | try | 예외 처리 범위입니다: try |
| 36 | await | 비동기 완료를 기다립니다: await _statusReadLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _statusReadLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _statusReadLock.WaitAsync(cancellationToken) |
| 37 | assignment | 값을 대상에 대입합니다: statusReadLocked = true |
| 38 | await | 비동기 완료를 기다립니다: await Task.Run(ConnectLocked, cancellationToken).ConfigureAwait(false) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(ConnectLocked, cancellationToken).ConfigureAwait(false) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(ConnectLocked, cancellationToken) |
| 40 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) when (cancellationToken.IsCancellationRequested) |
| 42 | throw | 예외를 발생/전달합니다: throw; |
| 44 | catch | 지정 예외를 처리합니다: catch (Exception ex) when (statusReadLocked) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CloseController() |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetError(ex) |
| 49 | finally | 종료 정리 구간입니다: finally |
| 51 | if | 조건에 따라 분기합니다: if (statusReadLocked) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _statusReadLock.Release() |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _commLock.Release() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Connect"]
 N0["L34 try"]
 M -->|포함| N0
 N1["L40 catch"]
 N0 -->|포함| N1
 N2["L44 catch"]
 N0 -->|포함| N2
 N3["L49 finally"]
 N0 -->|포함| N3
 N4["L51 if"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Disconnect` · L57–75

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:57–75](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L57-L75)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Interface.CAutomation1Comm.Disconnect(System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 59 | CancelActiveBufferedRun | resolved | void Drilling.Common.Interface.CAutomation1Comm.CancelActiveBufferedRun() · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:475 |
| 60 | _commLock.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 64 | _statusReadLock.WaitAsync(cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 64 | _statusReadLock.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 66 | CloseController | resolved | void Drilling.Common.Interface.CAutomation1Comm.CloseController() · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1724 |
| 67 | SetState | resolved | void Drilling.Common.Interface.CCommBase.SetState(Drilling.Common.Interface.EN_COMM_STATE) · Drilling.Common/Interface/CComm.cs:114 |
| 72 | _statusReadLock.Release | resolved | int System.Threading.SemaphoreSlim.Release() |
| 73 | _commLock.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelActiveBufferedRun() |
| 60 | await | 비동기 완료를 기다립니다: await _commLock.WaitAsync(cancellationToken) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _commLock.WaitAsync(cancellationToken) |
| 61 | local-declaration | 지역 변수를 선언합니다: var statusReadLocked = false; |
| 61 | variable-initializer | 변수의 초기값을 지정합니다: statusReadLocked = false |
| 62 | try | 예외 처리 범위입니다: try |
| 64 | await | 비동기 완료를 기다립니다: await _statusReadLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _statusReadLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _statusReadLock.WaitAsync(cancellationToken) |
| 65 | assignment | 값을 대상에 대입합니다: statusReadLocked = true |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CloseController() |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetState(EN_COMM_STATE.Offline) |
| 69 | finally | 종료 정리 구간입니다: finally |
| 71 | if | 조건에 따라 분기합니다: if (statusReadLocked) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _statusReadLock.Release() |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _commLock.Release() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Disconnect"]
 N0["L62 try"]
 M -->|포함| N0
 N1["L69 finally"]
 N0 -->|포함| N1
 N2["L71 if"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Execute` · L77–163

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:77–163](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L77-L163)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<string> Drilling.Common.Interface.CAutomation1Comm.Execute(string, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override, async |
| 반환/값 타입 | System.Threading.Tasks.Task<string> |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| function | string | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 79 | CancelActiveBufferedRunIfStopCommand | resolved | void Drilling.Common.Interface.CAutomation1Comm.CancelActiveBufferedRunIfStopCommand(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:467 |
| 80 | AcquireCommandLockOrReadBufferedStatus(function, cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<string?> System.Threading.Tasks.Task<string?>.ConfigureAwait(bool) |
| 80 | AcquireCommandLockOrReadBufferedStatus | resolved | System.Threading.Tasks.Task<string?> Drilling.Common.Interface.CAutomation1Comm.AcquireCommandLockOrReadBufferedStatus(string, System.Threading.CancellationToken) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:165 |
| 92 | _statusReadLock.WaitAsync(cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 92 | _statusReadLock.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 94 | ConnectLocked | resolved | bool Drilling.Common.Interface.CAutomation1Comm.ConnectLocked() · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:621 |
| 97 | Sanitize | resolved | string Drilling.Common.Interface.CAutomation1Comm.Sanitize(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1803 |
| 101 | EnsureController | resolved | Controller Drilling.Common.Interface.CAutomation1Comm.EnsureController() · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1709 |
| 102 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 103 | InvalidateTaskStatusForScriptRun | resolved | void Drilling.Common.Interface.CAutomation1Comm.InvalidateTaskStatusForScriptRun(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:447 |
| 104 | IsBufferedRunCommand | resolved | bool Drilling.Common.Interface.CAutomation1Comm.IsBufferedRunCommand(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:483 |
| 106 | CancellationTokenSource.CreateLinkedTokenSource | resolved | System.Threading.CancellationTokenSource System.Threading.CancellationTokenSource.CreateLinkedTokenSource(System.Threading.CancellationToken) |
| 108 | RegisterActiveBufferedRun | resolved | void Drilling.Common.Interface.CAutomation1Comm.RegisterActiveBufferedRun(System.Threading.CancellationTokenSource, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:218 |
| 110 | _statusReadLock.Release | resolved | int System.Threading.SemaphoreSlim.Release() |
| 119 | Task.Run | resolved | System.Threading.Tasks.Task<string> System.Threading.Tasks.Task.Run<string>(System.Func<string>, System.Threading.CancellationToken) |
| 120 | RememberTaskStatusResponse | resolved | void Drilling.Common.Interface.CAutomation1Comm.RememberTaskStatusResponse(string, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:427 |
| 124 | SetState | resolved | void Drilling.Common.Interface.CCommBase.SetState(Drilling.Common.Interface.EN_COMM_STATE) · Drilling.Common/Interface/CComm.cs:114 |
| 134 | CreateErrorResponse | candidate | OverloadResolutionFailure |
| 137 | SetCommandError | resolved | void Drilling.Common.Interface.CCommBase.SetCommandError(string) · Drilling.Common/Interface/CComm.cs:132 |
| 137 | CreateErrorMessage | candidate | OverloadResolutionFailure |
| 138 | SetState | resolved | void Drilling.Common.Interface.CCommBase.SetState(Drilling.Common.Interface.EN_COMM_STATE) · Drilling.Common/Interface/CComm.cs:114 |
| 143 | CreateErrorResponse | resolved | string Drilling.Common.Interface.CAutomation1Comm.CreateErrorResponse(System.Exception) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1808 |
| 146 | SetError | resolved | void Drilling.Common.Interface.CCommBase.SetError(System.Exception) · Drilling.Common/Interface/CComm.cs:120 |
| 154 | _statusReadLock.Release | resolved | int System.Threading.SemaphoreSlim.Release() |
| 156 | FinishBufferedRunAfterStatusReads(bufferedRunCancellation).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 156 | FinishBufferedRunAfterStatusReads | resolved | System.Threading.Tasks.Task Drilling.Common.Interface.CAutomation1Comm.FinishBufferedRunAfterStatusReads(System.Threading.CancellationTokenSource) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:203 |
| 160 | _commLock.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelActiveBufferedRunIfStopCommand(function) |
| 80 | await | 비동기 완료를 기다립니다: await AcquireCommandLockOrReadBufferedStatus(function, cancellationToken).ConfigureAwait(false) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AcquireCommandLockOrReadBufferedStatus(function, cancellationToken).ConfigureAwait(false) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AcquireCommandLockOrReadBufferedStatus(function, cancellationToken) |
| 80 | local-declaration | 지역 변수를 선언합니다: var activeBufferedRunStatusRead = await AcquireCommandLockOrReadBufferedStatus(function, cancellationToken).ConfigureAwait(false); |
| 80 | variable-initializer | 변수의 초기값을 지정합니다: activeBufferedRunStatusRead = await AcquireCommandLockOrReadBufferedStatus(function, cancellationToken).ConfigureAwait(false) |
| 81 | if | 조건에 따라 분기합니다: if (activeBufferedRunStatusRead is not null) |
| 83 | return | 호출자에게 값 또는 제어를 반환합니다: return activeBufferedRunStatusRead; |
| 86 | local-declaration | 지역 변수를 선언합니다: CancellationTokenSource? bufferedRunCancellation = null; |
| 86 | variable-initializer | 변수의 초기값을 지정합니다: bufferedRunCancellation = null |
| 87 | local-declaration | 지역 변수를 선언합니다: var statusReadLocked = false; |
| 87 | variable-initializer | 변수의 초기값을 지정합니다: statusReadLocked = false |
| 88 | local-declaration | 지역 변수를 선언합니다: var executeCancellationToken = cancellationToken; |
| 88 | variable-initializer | 변수의 초기값을 지정합니다: executeCancellationToken = cancellationToken |
| 89 | try | 예외 처리 범위입니다: try |
| 92 | await | 비동기 완료를 기다립니다: await _statusReadLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _statusReadLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _statusReadLock.WaitAsync(cancellationToken) |
| 93 | assignment | 값을 대상에 대입합니다: statusReadLocked = true |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ConnectLocked() |
| 94 | if | 조건에 따라 분기합니다: if ((_controller is null &#124;&#124; ConnectionState != EN_COMM_STATE.Online) && !ConnectLocked()) |
| 96 | assignment | 값을 대상에 대입합니다: LastSent = function |
| 97 | assignment | 값을 대상에 대입합니다: LastReceived = $"ERROR:AUTOMATION1:AXIS_CONFIGURATION:{Sanitize(LastError)}" |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(LastError) |
| 98 | return | 호출자에게 값 또는 제어를 반환합니다: return LastReceived; |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnsureController() |
| 101 | local-declaration | 지역 변수를 선언합니다: var controller = EnsureController(); |
| 101 | variable-initializer | 변수의 초기값을 지정합니다: controller = EnsureController() |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InvalidateTaskStatusForScriptRun(function) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsBufferedRunCommand(function) |
| 104 | if | 조건에 따라 분기합니다: if (IsBufferedRunCommand(function)) |
| 106 | assignment | 값을 대상에 대입합니다: bufferedRunCancellation = CancellationTokenSource.CreateLinkedTokenSource(cancellationToken) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancellationTokenSource.CreateLinkedTokenSource(cancellationToken) |
| 107 | assignment | 값을 대상에 대입합니다: executeCancellationToken = bufferedRunCancellation.Token |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RegisterActiveBufferedRun(bufferedRunCancellation, function) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _statusReadLock.Release() |
| 111 | assignment | 값을 대상에 대입합니다: statusReadLocked = false |
| 119 | await | 비동기 완료를 기다립니다: await Task.Run(SelectValue, executeCancellationToken) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(SelectValue, executeCancellationToken) |
| 119 | local-declaration | 지역 변수를 선언합니다: var response = await Task.Run(SelectValue, executeCancellationToken); |
| 119 | variable-initializer | 변수의 초기값을 지정합니다: response = await Task.Run(SelectValue, executeCancellationToken) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RememberTaskStatusResponse(function, response) |
| 121 | assignment | 값을 대상에 대입합니다: LastSent = function |
| 122 | assignment | 값을 대상에 대입합니다: LastReceived = response |
| 123 | assignment | 값을 대상에 대입합니다: LastError = "" |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetState(EN_COMM_STATE.Online) |
| 125 | return | 호출자에게 값 또는 제어를 반환합니다: return LastReceived; |
| 127 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) when (executeCancellationToken.IsCancellationRequested) |
| 129 | assignment | 값을 대상에 대입합니다: LastReceived = "" |
| 130 | throw | 예외를 발생/전달합니다: throw; |
| 132 | catch | 지정 예외를 처리합니다: catch (Aerotech.Automation1.ControllerOperationException ex) |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateErrorResponse(ex) |
| 134 | local-declaration | 지역 변수를 선언합니다: var response = CreateErrorResponse(ex); |
| 134 | variable-initializer | 변수의 초기값을 지정합니다: response = CreateErrorResponse(ex) |
| 135 | assignment | 값을 대상에 대입합니다: LastSent = function |
| 136 | assignment | 값을 대상에 대입합니다: LastReceived = response |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetCommandError(CreateErrorMessage(ex)) |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateErrorMessage(ex) |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetState(EN_COMM_STATE.Online) |
| 139 | return | 호출자에게 값 또는 제어를 반환합니다: return response; |
| 141 | catch | 지정 예외를 처리합니다: catch (Exception ex) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateErrorResponse(ex) |
| 143 | local-declaration | 지역 변수를 선언합니다: var response = CreateErrorResponse(ex); |
| 143 | variable-initializer | 변수의 초기값을 지정합니다: response = CreateErrorResponse(ex) |
| 144 | assignment | 값을 대상에 대입합니다: LastSent = function |
| 145 | assignment | 값을 대상에 대입합니다: LastReceived = response |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetError(ex) |
| 147 | return | 호출자에게 값 또는 제어를 반환합니다: return response; |
| 149 | finally | 종료 정리 구간입니다: finally |
| 151 | try | 예외 처리 범위입니다: try |
| 153 | if | 조건에 따라 분기합니다: if (statusReadLocked) |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _statusReadLock.Release() |
| 155 | if | 조건에 따라 분기합니다: if (bufferedRunCancellation is not null) |
| 156 | await | 비동기 완료를 기다립니다: await FinishBufferedRunAfterStatusReads(bufferedRunCancellation).ConfigureAwait(false) |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FinishBufferedRunAfterStatusReads(bufferedRunCancellation).ConfigureAwait(false) |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FinishBufferedRunAfterStatusReads(bufferedRunCancellation) |
| 158 | finally | 종료 정리 구간입니다: finally |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _commLock.Release() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Execute"]
 N0["L81 if"]
 M -->|포함| N0
 N1["L89 try"]
 M -->|포함| N1
 N2["L94 if"]
 N1 -->|포함| N2
 N3["L104 if"]
 N1 -->|포함| N3
 N4["L127 catch"]
 N1 -->|포함| N4
 N5["L132 catch"]
 N1 -->|포함| N5
 N6["L141 catch"]
 N1 -->|포함| N6
 N7["L149 finally"]
 N1 -->|포함| N7
 N8["L151 try"]
 N7 -->|포함| N8
 N9["L153 if"]
 N8 -->|포함| N9
 N10["L155 if"]
 N8 -->|포함| N10
 N11["L158 finally"]
 N8 -->|포함| N11
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectValue` · L114–117

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:114–117](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L114-L117)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectValue() |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 116 | ExecuteAutomation1Function | resolved | string Drilling.Common.Interface.CAutomation1Comm.ExecuteAutomation1Function(Controller, string, System.Threading.CancellationToken) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:674 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAutomation1Function(controller, function, executeCancellationToken) |
| 116 | return | 호출자에게 값 또는 제어를 반환합니다: return ExecuteAutomation1Function(controller, function, executeCancellationToken); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AcquireCommandLockOrReadBufferedStatus` · L165–201

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:165–201](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L165-L201)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<string?> Drilling.Common.Interface.CAutomation1Comm.AcquireCommandLockOrReadBufferedStatus(string, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task<string?> |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| function | string | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L80-L80) | AcquireCommandLockOrReadBufferedStatus | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 167 | IsBufferedRunReadOnlyStatusRequest | resolved | bool Drilling.Common.Interface.CAutomation1Comm.IsBufferedRunReadOnlyStatusRequest(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:375 |
| 167 | TryReadTaskStatusRequest | resolved | bool Drilling.Common.Interface.CAutomation1Comm.TryReadTaskStatusRequest(string, out int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:540 |
| 169 | _commLock.WaitAsync(token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 169 | _commLock.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 175 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 179 | TryReadActiveBufferedRunTaskStatus | resolved | bool Drilling.Common.Interface.CAutomation1Comm.TryReadActiveBufferedRunTaskStatus(string, out string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:261 |
| 181 | TryExecuteActiveBufferedRunStatusRead(function, token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<string?> System.Threading.Tasks.Task<string?>.ConfigureAwait(bool) |
| 181 | TryExecuteActiveBufferedRunStatusRead | resolved | System.Threading.Tasks.Task<string?> Drilling.Common.Interface.CAutomation1Comm.TryExecuteActiveBufferedRunStatusRead(string, System.Threading.CancellationToken) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:300 |
| 187 | CancellationTokenSource.CreateLinkedTokenSource | resolved | System.Threading.CancellationTokenSource System.Threading.CancellationTokenSource.CreateLinkedTokenSource(System.Threading.CancellationToken) |
| 188 | _commLock.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 190 | Task.WhenAny(acquired, changed.WaitAsync(wait.Token)).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<System.Threading.Tasks.Task> System.Threading.Tasks.Task<System.Threading.Tasks.Task>.ConfigureAwait(bool) |
| 190 | Task.WhenAny | resolved | System.Threading.Tasks.Task<System.Threading.Tasks.Task> System.Threading.Tasks.Task.WhenAny(System.Threading.Tasks.Task, System.Threading.Tasks.Task) |
| 190 | changed.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.Threading.CancellationToken) |
| 191 | wait.Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |
| 194 | acquired.ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsBufferedRunReadOnlyStatusRequest(function) |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryReadTaskStatusRequest(function, out _) |
| 167 | if | 조건에 따라 분기합니다: if (!IsBufferedRunReadOnlyStatusRequest(function) && !TryReadTaskStatusRequest(function, out _)) |
| 169 | await | 비동기 완료를 기다립니다: await _commLock.WaitAsync(token).ConfigureAwait(false) |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _commLock.WaitAsync(token).ConfigureAwait(false) |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _commLock.WaitAsync(token) |
| 170 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 173 | while | 조건을 먼저 확인하며 반복합니다: while (true) |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 176 | local-declaration | 지역 변수를 선언합니다: Task changed; |
| 177 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_activeBufferedRunLock) |
| 178 | assignment | 값을 대상에 대입합니다: changed = _bufferedRunChanged.Task |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryReadActiveBufferedRunTaskStatus(function, out var taskStatus) |
| 179 | if | 조건에 따라 분기합니다: if (TryReadActiveBufferedRunTaskStatus(function, out var taskStatus)) |
| 180 | return | 호출자에게 값 또는 제어를 반환합니다: return taskStatus; |
| 181 | await | 비동기 완료를 기다립니다: await TryExecuteActiveBufferedRunStatusRead(function, token).ConfigureAwait(false) |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryExecuteActiveBufferedRunStatusRead(function, token).ConfigureAwait(false) |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryExecuteActiveBufferedRunStatusRead(function, token) |
| 181 | local-declaration | 지역 변수를 선언합니다: var status = await TryExecuteActiveBufferedRunStatusRead(function, token).ConfigureAwait(false); |
| 181 | variable-initializer | 변수의 초기값을 지정합니다: status = await TryExecuteActiveBufferedRunStatusRead(function, token).ConfigureAwait(false) |
| 182 | if | 조건에 따라 분기합니다: if (status is not null) |
| 183 | return | 호출자에게 값 또는 제어를 반환합니다: return status; |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancellationTokenSource.CreateLinkedTokenSource(token) |
| 187 | using-declaration | 정리할 자원을 선언합니다: using var wait = CancellationTokenSource.CreateLinkedTokenSource(token); |
| 187 | variable-initializer | 변수의 초기값을 지정합니다: wait = CancellationTokenSource.CreateLinkedTokenSource(token) |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _commLock.WaitAsync(wait.Token) |
| 188 | local-declaration | 지역 변수를 선언합니다: var acquired = _commLock.WaitAsync(wait.Token); |
| 188 | variable-initializer | 변수의 초기값을 지정합니다: acquired = _commLock.WaitAsync(wait.Token) |
| 189 | if | 조건에 따라 분기합니다: if (!acquired.IsCompleted) |
| 190 | await | 비동기 완료를 기다립니다: await Task.WhenAny(acquired, changed.WaitAsync(wait.Token)).ConfigureAwait(false) |
| 190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.WhenAny(acquired, changed.WaitAsync(wait.Token)).ConfigureAwait(false) |
| 190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.WhenAny(acquired, changed.WaitAsync(wait.Token)) |
| 190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: changed.WaitAsync(wait.Token) |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: wait.Cancel() |
| 192 | try | 예외 처리 범위입니다: try |
| 194 | await | 비동기 완료를 기다립니다: await acquired.ConfigureAwait(false) |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: acquired.ConfigureAwait(false) |
| 195 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 197 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) when (!token.IsCancellationRequested) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AcquireCommandLockOrReadBufferedStatus"]
 N0["L167 if"]
 M -->|포함| N0
 N1["L173 while"]
 M -->|포함| N1
 N2["L177 lock"]
 N1 -->|포함| N2
 N3["L179 if"]
 N1 -->|포함| N3
 N4["L182 if"]
 N1 -->|포함| N4
 N5["L189 if"]
 N1 -->|포함| N5
 N6["L192 try"]
 N1 -->|포함| N6
 N7["L197 catch"]
 N6 -->|포함| N7
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FinishBufferedRunAfterStatusReads` · L203–216

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:203–216](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L203-L216)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Interface.CAutomation1Comm.FinishBufferedRunAfterStatusReads(System.Threading.CancellationTokenSource) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cancellation | System.Threading.CancellationTokenSource | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:156–156](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L156-L156) | FinishBufferedRunAfterStatusReads | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 206 | _statusReadLock.WaitAsync().ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 206 | _statusReadLock.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync() |
| 209 | UnregisterActiveBufferedRun | resolved | void Drilling.Common.Interface.CAutomation1Comm.UnregisterActiveBufferedRun(System.Threading.CancellationTokenSource) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:239 |
| 210 | cancellation.Dispose | resolved | void System.Threading.CancellationTokenSource.Dispose() |
| 214 | _statusReadLock.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 206 | await | 비동기 완료를 기다립니다: await _statusReadLock.WaitAsync().ConfigureAwait(false) |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _statusReadLock.WaitAsync().ConfigureAwait(false) |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _statusReadLock.WaitAsync() |
| 207 | try | 예외 처리 범위입니다: try |
| 209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UnregisterActiveBufferedRun(cancellation) |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellation.Dispose() |
| 212 | finally | 종료 정리 구간입니다: finally |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _statusReadLock.Release() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FinishBufferedRunAfterStatusReads"]
 N0["L207 try"]
 M -->|포함| N0
 N1["L212 finally"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RegisterActiveBufferedRun` · L218–237

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:218–237](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L218-L237)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CAutomation1Comm.RegisterActiveBufferedRun(System.Threading.CancellationTokenSource, string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cancellation | System.Threading.CancellationTokenSource | None | False /  |
| function | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:108–108](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L108-L108) | RegisterActiveBufferedRun | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 220 | TryGetAutomationBody | resolved | bool Drilling.Common.Interface.CAutomation1Comm.TryGetAutomationBody(string, out string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:591 |
| 221 | SplitPipe | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitPipe(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1759 |
| 222 | new HashSet<int> | resolved | System.Collections.Generic.HashSet<int>.HashSet() |
| 223 | fields[1].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 226 | tasks.Add | resolved | bool System.Collections.Generic.HashSet<int>.Add(int) |
| 226 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(string, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1764 |
| 229 | tasks.Add | resolved | bool System.Collections.Generic.HashSet<int>.Add(int) |
| 229 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(System.Collections.Generic.IReadOnlyList<string>, int, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1769 |
| 233 | new Dictionary<int, CBufferedRunTaskState> | resolved | System.Collections.Generic.Dictionary<int, Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState>.Dictionary() |
| 235 | SignalBufferedRunChanged | resolved | void Drilling.Common.Interface.CAutomation1Comm.SignalBufferedRunChanged() · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:254 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetAutomationBody(function, out var body) |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitPipe(body) |
| 221 | local-declaration | 지역 변수를 선언합니다: var fields = SplitPipe(body); |
| 221 | variable-initializer | 변수의 초기값을 지정합니다: fields = SplitPipe(body) |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<int>() |
| 222 | local-declaration | 지역 변수를 선언합니다: var tasks = new HashSet<int>(); |
| 222 | variable-initializer | 변수의 초기값을 지정합니다: tasks = new HashSet<int>() |
| 223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields[1].Equals("BUFFERED_RUN_GROUP", StringComparison.OrdinalIgnoreCase) |
| 223 | if | 조건에 따라 분기합니다: if (fields.Length > 1 && fields[1].Equals("BUFFERED_RUN_GROUP", StringComparison.OrdinalIgnoreCase)) |
| 225 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: index += 2 |
| 225 | variable-initializer | 변수의 초기값을 지정합니다: index = 5 |
| 225 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 5; index + 1 < fields.Length; index += 2) |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tasks.Add(ReadInt(fields[index], "TASK")) |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(fields[index], "TASK") |
| 228 | else | 앞 조건이 거짓인 경로입니다: else |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tasks.Add(ReadInt(fields, 2, DefaultTaskIndex, "TASK")) |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(fields, 2, DefaultTaskIndex, "TASK") |
| 230 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_activeBufferedRunLock) |
| 232 | assignment | 값을 대상에 대입합니다: _activeBufferedRunCancellation = cancellation |
| 233 | assignment | 값을 대상에 대입합니다: _activeBufferedRunTaskStates = new Dictionary<int, CBufferedRunTaskState>() |
| 233 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int, CBufferedRunTaskState>() |
| 234 | assignment | 값을 대상에 대입합니다: _activeBufferedRunRequestedTasks = tasks |
| 235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SignalBufferedRunChanged() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RegisterActiveBufferedRun"]
 N0["L223 if"]
 M -->|포함| N0
 N1["L225 for"]
 N0 -->|포함| N1
 N2["L228 else"]
 N0 -->|포함| N2
 N3["L230 lock"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UnregisterActiveBufferedRun` · L239–251

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:239–251](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L239-L251)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CAutomation1Comm.UnregisterActiveBufferedRun(System.Threading.CancellationTokenSource) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cancellation | System.Threading.CancellationTokenSource | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:209–209](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L209-L209) | UnregisterActiveBufferedRun | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 243 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 246 | new Dictionary<int, CBufferedRunTaskState> | resolved | System.Collections.Generic.Dictionary<int, Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState>.Dictionary() |
| 247 | new HashSet<int> | resolved | System.Collections.Generic.HashSet<int>.HashSet() |
| 248 | SignalBufferedRunChanged | resolved | void Drilling.Common.Interface.CAutomation1Comm.SignalBufferedRunChanged() · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:254 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 241 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_activeBufferedRunLock) |
| 243 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_activeBufferedRunCancellation, cancellation) |
| 243 | if | 조건에 따라 분기합니다: if (ReferenceEquals(_activeBufferedRunCancellation, cancellation)) |
| 245 | assignment | 값을 대상에 대입합니다: _activeBufferedRunCancellation = null |
| 246 | assignment | 값을 대상에 대입합니다: _activeBufferedRunTaskStates = new Dictionary<int, CBufferedRunTaskState>() |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int, CBufferedRunTaskState>() |
| 247 | assignment | 값을 대상에 대입합니다: _activeBufferedRunRequestedTasks = new HashSet<int>() |
| 247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<int>() |
| 248 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SignalBufferedRunChanged() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UnregisterActiveBufferedRun"]
 N0["L241 lock"]
 M -->|포함| N0
 N1["L243 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SignalBufferedRunChanged` · L254–259

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:254–259](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L254-L259)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CAutomation1Comm.SignalBufferedRunChanged() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:235–235](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L235-L235) | SignalBufferedRunChanged | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:248–248](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L248-L248) | SignalBufferedRunChanged | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 257 | new | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 258 | previous.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 256 | local-declaration | 지역 변수를 선언합니다: var previous = _bufferedRunChanged; |
| 256 | variable-initializer | 변수의 초기값을 지정합니다: previous = _bufferedRunChanged |
| 257 | assignment | 값을 대상에 대입합니다: _bufferedRunChanged = new(TaskCreationOptions.RunContinuationsAsynchronously) |
| 257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(TaskCreationOptions.RunContinuationsAsynchronously) |
| 258 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: previous.TrySetResult() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryReadActiveBufferedRunTaskStatus` · L261–298

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:261–298](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L261-L298)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CAutomation1Comm.TryReadActiveBufferedRunTaskStatus(string, out string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| function | string | None | False /  |
| response | string | Out | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:179–179](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L179-L179) | TryReadActiveBufferedRunTaskStatus | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 264 | TryReadTaskStatusRequest | resolved | bool Drilling.Common.Interface.CAutomation1Comm.TryReadTaskStatusRequest(string, out int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:540 |
| 276 | _activeBufferedRunTaskStates.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<int, Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState>.TryGetValue(int, out Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState) |
| 278 | _activeBufferedRunRequestedTasks.Contains | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlySet<int>.Contains(int) |
| 278 | _lastTaskStatusResponses.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<int, string>.TryGetValue(int, out string) |
| 284 | FormatBufferedRunTaskStatusStarting | resolved | string Drilling.Common.Interface.CAutomation1Comm.FormatBufferedRunTaskStatusStarting(int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1120 |
| 289 | FormatActiveBufferedRunTaskStatus | resolved | string Drilling.Common.Interface.CAutomation1Comm.FormatActiveBufferedRunTaskStatus(Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1113 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 263 | assignment | 값을 대상에 대입합니다: response = "" |
| 264 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryReadTaskStatusRequest(function, out var taskIndex) |
| 264 | if | 조건에 따라 분기합니다: if (!TryReadTaskStatusRequest(function, out var taskIndex)) |
| 266 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 269 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_activeBufferedRunLock) |
| 271 | if | 조건에 따라 분기합니다: if (_activeBufferedRunCancellation is null) |
| 273 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _activeBufferedRunTaskStates.TryGetValue(taskIndex, out var state) |
| 276 | if | 조건에 따라 분기합니다: if (!_activeBufferedRunTaskStates.TryGetValue(taskIndex, out var state)) |
| 278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _activeBufferedRunRequestedTasks.Contains(taskIndex) |
| 278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lastTaskStatusResponses.TryGetValue(taskIndex, out var lastResponse) |
| 278 | if | 조건에 따라 분기합니다: if (!_activeBufferedRunRequestedTasks.Contains(taskIndex) && _lastTaskStatusResponses.TryGetValue(taskIndex, out var lastResponse)) |
| 280 | assignment | 값을 대상에 대입합니다: response = lastResponse |
| 282 | else | 앞 조건이 거짓인 경로입니다: else |
| 284 | assignment | 값을 대상에 대입합니다: response = FormatBufferedRunTaskStatusStarting(taskIndex) |
| 284 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatBufferedRunTaskStatusStarting(taskIndex) |
| 287 | else | 앞 조건이 거짓인 경로입니다: else |
| 289 | assignment | 값을 대상에 대입합니다: response = FormatActiveBufferedRunTaskStatus(state) |
| 289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatActiveBufferedRunTaskStatus(state) |
| 290 | assignment | 값을 대상에 대입합니다: _lastTaskStatusResponses[taskIndex] = response |
| 293 | assignment | 값을 대상에 대입합니다: LastSent = function |
| 294 | assignment | 값을 대상에 대입합니다: LastReceived = response |
| 295 | assignment | 값을 대상에 대입합니다: LastError = "" |
| 296 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryReadActiveBufferedRunTaskStatus"]
 N0["L264 if"]
 M -->|포함| N0
 N1["L269 lock"]
 M -->|포함| N1
 N2["L271 if"]
 N1 -->|포함| N2
 N3["L276 if"]
 N1 -->|포함| N3
 N4["L278 if"]
 N3 -->|포함| N4
 N5["L282 else"]
 N4 -->|포함| N5
 N6["L287 else"]
 N3 -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryExecuteActiveBufferedRunStatusRead` · L300–358

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:300–358](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L300-L358)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<string?> Drilling.Common.Interface.CAutomation1Comm.TryExecuteActiveBufferedRunStatusRead(string, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task<string?> |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| function | string | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:181–181](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L181-L181) | TryExecuteActiveBufferedRunStatusRead | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 302 | IsBufferedRunReadOnlyStatusRequest | resolved | bool Drilling.Common.Interface.CAutomation1Comm.IsBufferedRunReadOnlyStatusRequest(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:375 |
| 313 | _statusReadLock.WaitAsync(cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 313 | _statusReadLock.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 318 | TryGetActiveBufferedRunController | resolved | bool Drilling.Common.Interface.CAutomation1Comm.TryGetActiveBufferedRunController(out Controller) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:360 |
| 325 | Task.Run(ReadBufferedRunStatus, cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<string> System.Threading.Tasks.Task<string>.ConfigureAwait(bool) |
| 325 | Task.Run | resolved | System.Threading.Tasks.Task<string> System.Threading.Tasks.Task.Run<string>(System.Func<string>, System.Threading.CancellationToken) |
| 326 | RememberTaskStatusResponse | resolved | void Drilling.Common.Interface.CAutomation1Comm.RememberTaskStatusResponse(string, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:427 |
| 330 | SetState | resolved | void Drilling.Common.Interface.CCommBase.SetState(Drilling.Common.Interface.EN_COMM_STATE) · Drilling.Common/Interface/CComm.cs:114 |
| 339 | CreateErrorResponse | candidate | OverloadResolutionFailure |
| 342 | SetCommandError | resolved | void Drilling.Common.Interface.CCommBase.SetCommandError(string) · Drilling.Common/Interface/CComm.cs:132 |
| 342 | CreateErrorMessage | candidate | OverloadResolutionFailure |
| 343 | SetState | resolved | void Drilling.Common.Interface.CCommBase.SetState(Drilling.Common.Interface.EN_COMM_STATE) · Drilling.Common/Interface/CComm.cs:114 |
| 348 | CreateErrorResponse | resolved | string Drilling.Common.Interface.CAutomation1Comm.CreateErrorResponse(System.Exception) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1808 |
| 351 | SetError | resolved | void Drilling.Common.Interface.CCommBase.SetError(System.Exception) · Drilling.Common/Interface/CComm.cs:120 |
| 356 | _statusReadLock.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsBufferedRunReadOnlyStatusRequest(function) |
| 302 | if | 조건에 따라 분기합니다: if (!IsBufferedRunReadOnlyStatusRequest(function)) |
| 304 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 307 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_activeBufferedRunLock) |
| 309 | if | 조건에 따라 분기합니다: if (_activeBufferedRunCancellation is null) |
| 310 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 313 | await | 비동기 완료를 기다립니다: await _statusReadLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _statusReadLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _statusReadLock.WaitAsync(cancellationToken) |
| 314 | try | 예외 처리 범위입니다: try |
| 318 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetActiveBufferedRunController(out var controller) |
| 318 | if | 조건에 따라 분기합니다: if (!TryGetActiveBufferedRunController(out var controller)) |
| 319 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 325 | await | 비동기 완료를 기다립니다: await Task.Run(ReadBufferedRunStatus, cancellationToken).ConfigureAwait(false) |
| 325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(ReadBufferedRunStatus, cancellationToken).ConfigureAwait(false) |
| 325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(ReadBufferedRunStatus, cancellationToken) |
| 325 | local-declaration | 지역 변수를 선언합니다: var response = await Task.Run(ReadBufferedRunStatus, cancellationToken).ConfigureAwait(false); |
| 325 | variable-initializer | 변수의 초기값을 지정합니다: response = await Task.Run(ReadBufferedRunStatus, cancellationToken).ConfigureAwait(false) |
| 326 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RememberTaskStatusResponse(function, response) |
| 327 | assignment | 값을 대상에 대입합니다: LastSent = function |
| 328 | assignment | 값을 대상에 대입합니다: LastReceived = response |
| 329 | assignment | 값을 대상에 대입합니다: LastError = "" |
| 330 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetState(EN_COMM_STATE.Online) |
| 331 | return | 호출자에게 값 또는 제어를 반환합니다: return response; |
| 333 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) when (cancellationToken.IsCancellationRequested) |
| 335 | throw | 예외를 발생/전달합니다: throw; |
| 337 | catch | 지정 예외를 처리합니다: catch (Aerotech.Automation1.ControllerOperationException ex) |
| 339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateErrorResponse(ex) |
| 339 | local-declaration | 지역 변수를 선언합니다: var response = CreateErrorResponse(ex); |
| 339 | variable-initializer | 변수의 초기값을 지정합니다: response = CreateErrorResponse(ex) |
| 340 | assignment | 값을 대상에 대입합니다: LastSent = function |
| 341 | assignment | 값을 대상에 대입합니다: LastReceived = response |
| 342 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetCommandError(CreateErrorMessage(ex)) |
| 342 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateErrorMessage(ex) |
| 343 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetState(EN_COMM_STATE.Online) |
| 344 | return | 호출자에게 값 또는 제어를 반환합니다: return response; |
| 346 | catch | 지정 예외를 처리합니다: catch (Exception ex) |
| 348 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateErrorResponse(ex) |
| 348 | local-declaration | 지역 변수를 선언합니다: var response = CreateErrorResponse(ex); |
| 348 | variable-initializer | 변수의 초기값을 지정합니다: response = CreateErrorResponse(ex) |
| 349 | assignment | 값을 대상에 대입합니다: LastSent = function |
| 350 | assignment | 값을 대상에 대입합니다: LastReceived = response |
| 351 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetError(ex) |
| 352 | return | 호출자에게 값 또는 제어를 반환합니다: return response; |
| 354 | finally | 종료 정리 구간입니다: finally |
| 356 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _statusReadLock.Release() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryExecuteActiveBufferedRunStatusRead"]
 N0["L302 if"]
 M -->|포함| N0
 N1["L307 lock"]
 M -->|포함| N1
 N2["L309 if"]
 N1 -->|포함| N2
 N3["L314 try"]
 M -->|포함| N3
 N4["L318 if"]
 N3 -->|포함| N4
 N5["L333 catch"]
 N3 -->|포함| N5
 N6["L337 catch"]
 N3 -->|포함| N6
 N7["L346 catch"]
 N3 -->|포함| N7
 N8["L354 finally"]
 N3 -->|포함| N8
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ReadBufferedRunStatus` · L320–323

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:320–323](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L320-L323)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string ReadBufferedRunStatus() |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 322 | ExecuteAutomation1Function | resolved | string Drilling.Common.Interface.CAutomation1Comm.ExecuteAutomation1Function(Controller, string, System.Threading.CancellationToken) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:674 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 322 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAutomation1Function(controller, function, cancellationToken) |
| 322 | return | 호출자에게 값 또는 제어를 반환합니다: return ExecuteAutomation1Function(controller, function, cancellationToken); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryGetActiveBufferedRunController` · L360–373

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:360–373](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L360-L373)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CAutomation1Comm.TryGetActiveBufferedRunController(out Controller) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| controller | Controller | Out | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:318–318](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L318-L318) | TryGetActiveBufferedRunController | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 362 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_activeBufferedRunLock) |
| 364 | if | 조건에 따라 분기합니다: if (_activeBufferedRunCancellation is null &#124;&#124; _controller is null &#124;&#124; ConnectionState != EN_COMM_STATE.Online) |
| 366 | assignment | 값을 대상에 대입합니다: controller = null ! |
| 367 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 370 | assignment | 값을 대상에 대입합니다: controller = _controller |
| 371 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryGetActiveBufferedRunController"]
 N0["L362 lock"]
 M -->|포함| N0
 N1["L364 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsBufferedRunReadOnlyStatusRequest` · L375–425

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:375–425](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L375-L425)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CAutomation1Comm.IsBufferedRunReadOnlyStatusRequest(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| function | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:167–167](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L167-L167) | IsBufferedRunReadOnlyStatusRequest | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:302–302](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L302-L302) | IsBufferedRunReadOnlyStatusRequest | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 377 | TryGetAutomationBody | resolved | bool Drilling.Common.Interface.CAutomation1Comm.TryGetAutomationBody(string, out string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:591 |
| 382 | ReadAutomationSection | resolved | string Drilling.Common.Interface.CAutomation1Comm.ReadAutomationSection(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:615 |
| 383 | section.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 385 | IsMofReadinessReadRequest | resolved | bool Drilling.Common.Interface.CAutomation1Comm.IsMofReadinessReadRequest(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1908 |
| 388 | section.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 390 | SplitPipe | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitPipe(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1759 |
| 391 | fields[1].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 394 | section.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 396 | SplitColon | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitColon(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1754 |
| 397 | tokens[2].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 400 | section.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 402 | SplitColon | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitColon(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1754 |
| 403 | tokens[2].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 406 | section.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 408 | body.Contains | resolved | bool string.Contains(char, System.StringComparison) |
| 410 | SplitPipe | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitPipe(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1759 |
| 411 | fields[1].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 414 | SplitColon | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitColon(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1754 |
| 415 | tokens[2].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 418 | section.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 420 | SplitColon | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitColon(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1754 |
| 421 | tokens[1].Equals | resolved | bool string.Equals(string?, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 377 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetAutomationBody(function, out var body) |
| 377 | if | 조건에 따라 분기합니다: if (!TryGetAutomationBody(function, out var body)) |
| 379 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadAutomationSection(body) |
| 382 | local-declaration | 지역 변수를 선언합니다: var section = ReadAutomationSection(body); |
| 382 | variable-initializer | 변수의 초기값을 지정합니다: section = ReadAutomationSection(body) |
| 383 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: section.Equals("VARIABLE", StringComparison.OrdinalIgnoreCase) |
| 383 | if | 조건에 따라 분기합니다: if (section.Equals("VARIABLE", StringComparison.OrdinalIgnoreCase)) |
| 385 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsMofReadinessReadRequest(function) |
| 385 | return | 호출자에게 값 또는 제어를 반환합니다: return IsMofReadinessReadRequest(function); |
| 388 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: section.Equals("FEEDBACK", StringComparison.OrdinalIgnoreCase) |
| 388 | if | 조건에 따라 분기합니다: if (section.Equals("FEEDBACK", StringComparison.OrdinalIgnoreCase)) |
| 390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitPipe(body) |
| 390 | local-declaration | 지역 변수를 선언합니다: var fields = SplitPipe(body); |
| 390 | variable-initializer | 변수의 초기값을 지정합니다: fields = SplitPipe(body) |
| 391 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields[1].Equals("READ_AUX", StringComparison.OrdinalIgnoreCase) |
| 391 | return | 호출자에게 값 또는 제어를 반환합니다: return fields.Length >= 2 && fields[1].Equals("READ_AUX", StringComparison.OrdinalIgnoreCase); |
| 394 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: section.Equals("AXIS", StringComparison.OrdinalIgnoreCase) |
| 394 | if | 조건에 따라 분기합니다: if (section.Equals("AXIS", StringComparison.OrdinalIgnoreCase)) |
| 396 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitColon(body) |
| 396 | local-declaration | 지역 변수를 선언합니다: var tokens = SplitColon(body); |
| 396 | variable-initializer | 변수의 초기값을 지정합니다: tokens = SplitColon(body) |
| 397 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[2].Equals("READ", StringComparison.OrdinalIgnoreCase) |
| 397 | return | 호출자에게 값 또는 제어를 반환합니다: return tokens.Length >= 3 && tokens[2].Equals("READ", StringComparison.OrdinalIgnoreCase); |
| 400 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: section.Equals("IO", StringComparison.OrdinalIgnoreCase) |
| 400 | if | 조건에 따라 분기합니다: if (section.Equals("IO", StringComparison.OrdinalIgnoreCase)) |
| 402 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitColon(body) |
| 402 | local-declaration | 지역 변수를 선언합니다: var tokens = SplitColon(body); |
| 402 | variable-initializer | 변수의 초기값을 지정합니다: tokens = SplitColon(body) |
| 403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[2].Equals("READ", StringComparison.OrdinalIgnoreCase) |
| 403 | return | 호출자에게 값 또는 제어를 반환합니다: return tokens.Length >= 3 && tokens[2].Equals("READ", StringComparison.OrdinalIgnoreCase); |
| 406 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: section.Equals("TASK", StringComparison.OrdinalIgnoreCase) |
| 406 | if | 조건에 따라 분기합니다: if (section.Equals("TASK", StringComparison.OrdinalIgnoreCase)) |
| 408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: body.Contains('&#124;', StringComparison.Ordinal) |
| 408 | if | 조건에 따라 분기합니다: if (body.Contains('&#124;', StringComparison.Ordinal)) |
| 410 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitPipe(body) |
| 410 | local-declaration | 지역 변수를 선언합니다: var fields = SplitPipe(body); |
| 410 | variable-initializer | 변수의 초기값을 지정합니다: fields = SplitPipe(body) |
| 411 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields[1].Equals("LINE_STATUS", StringComparison.OrdinalIgnoreCase) |
| 411 | return | 호출자에게 값 또는 제어를 반환합니다: return fields.Length >= 2 && fields[1].Equals("LINE_STATUS", StringComparison.OrdinalIgnoreCase); |
| 414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitColon(body) |
| 414 | local-declaration | 지역 변수를 선언합니다: var tokens = SplitColon(body); |
| 414 | variable-initializer | 변수의 초기값을 지정합니다: tokens = SplitColon(body) |
| 415 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[2].Equals("LINE_STATUS", StringComparison.OrdinalIgnoreCase) |
| 415 | return | 호출자에게 값 또는 제어를 반환합니다: return tokens.Length >= 3 && tokens[2].Equals("LINE_STATUS", StringComparison.OrdinalIgnoreCase); |
| 418 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: section.Equals("SYSTEM", StringComparison.OrdinalIgnoreCase) |
| 418 | if | 조건에 따라 분기합니다: if (section.Equals("SYSTEM", StringComparison.OrdinalIgnoreCase)) |
| 420 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitColon(body) |
| 420 | local-declaration | 지역 변수를 선언합니다: var tokens = SplitColon(body); |
| 420 | variable-initializer | 변수의 초기값을 지정합니다: tokens = SplitColon(body) |
| 421 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[1].Equals("PROCESSOR_USAGE", StringComparison.OrdinalIgnoreCase) |
| 421 | return | 호출자에게 값 또는 제어를 반환합니다: return tokens.Length >= 2 && tokens[1].Equals("PROCESSOR_USAGE", StringComparison.OrdinalIgnoreCase); |
| 424 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["IsBufferedRunReadOnlyStatusRequest"]
 N0["L377 if"]
 M -->|포함| N0
 N1["L383 if"]
 M -->|포함| N1
 N2["L388 if"]
 M -->|포함| N2
 N3["L394 if"]
 M -->|포함| N3
 N4["L400 if"]
 M -->|포함| N4
 N5["L406 if"]
 M -->|포함| N5
 N6["L408 if"]
 N5 -->|포함| N6
 N7["L418 if"]
 M -->|포함| N7
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RememberTaskStatusResponse` · L427–445

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:427–445](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L427-L445)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CAutomation1Comm.RememberTaskStatusResponse(string, string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| function | string | None | False /  |
| response | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:120–120](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L120-L120) | RememberTaskStatusResponse | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:326–326](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L326-L326) | RememberTaskStatusResponse | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 429 | TryReadTaskStatusRequest | resolved | bool Drilling.Common.Interface.CAutomation1Comm.TryReadTaskStatusRequest(string, out int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:540 |
| 429 | TryReadScriptRunTaskRequest | resolved | bool Drilling.Common.Interface.CAutomation1Comm.TryReadScriptRunTaskRequest(string, out int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:456 |
| 434 | response.Split | resolved | string[] string.Split(char, System.StringSplitOptions) |
| 435 | fields[0].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 435 | fields[1].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 436 | int.TryParse | resolved | bool int.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 429 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryReadTaskStatusRequest(function, out var taskIndex) |
| 429 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryReadScriptRunTaskRequest(function, out taskIndex) |
| 429 | if | 조건에 따라 분기합니다: if (!TryReadTaskStatusRequest(function, out var taskIndex) && !TryReadScriptRunTaskRequest(function, out taskIndex)) |
| 431 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 434 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: response.Split(':') |
| 434 | local-declaration | 지역 변수를 선언합니다: var fields = response.Split(':'); |
| 434 | variable-initializer | 변수의 초기값을 지정합니다: fields = response.Split(':') |
| 435 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields[0].Equals("OK", StringComparison.OrdinalIgnoreCase) |
| 435 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields[1].Equals("TASK", StringComparison.OrdinalIgnoreCase) |
| 435 | if | 조건에 따라 분기합니다: if (fields.Length < 4 &#124;&#124; !fields[0].Equals("OK", StringComparison.OrdinalIgnoreCase) &#124;&#124; !fields[1].Equals("TASK", StringComparison.OrdinalIgnoreCase) &#124;&#124; !int.TryParse(fields[2], NumberStyles.Integer, CultureInfo.InvariantCul…) |
| 436 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(fields[2], NumberStyles.Integer, CultureInfo.InvariantCulture, out var receivedTask) |
| 438 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 441 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_activeBufferedRunLock) |
| 443 | assignment | 값을 대상에 대입합니다: _lastTaskStatusResponses[taskIndex] = response |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RememberTaskStatusResponse"]
 N0["L429 if"]
 M -->|포함| N0
 N1["L435 if"]
 M -->|포함| N1
 N2["L441 lock"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InvalidateTaskStatusForScriptRun` · L447–454

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:447–454](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L447-L454)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CAutomation1Comm.InvalidateTaskStatusForScriptRun(string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| function | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:103–103](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L103-L103) | InvalidateTaskStatusForScriptRun | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 449 | TryReadScriptRunTaskRequest | resolved | bool Drilling.Common.Interface.CAutomation1Comm.TryReadScriptRunTaskRequest(string, out int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:456 |
| 453 | _lastTaskStatusResponses.Remove | resolved | bool System.Collections.Generic.Dictionary<int, string>.Remove(int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 449 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryReadScriptRunTaskRequest(function, out var taskIndex) |
| 449 | if | 조건에 따라 분기합니다: if (!TryReadScriptRunTaskRequest(function, out var taskIndex)) |
| 450 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 452 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_activeBufferedRunLock) |
| 453 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lastTaskStatusResponses.Remove(taskIndex) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["InvalidateTaskStatusForScriptRun"]
 N0["L449 if"]
 M -->|포함| N0
 N1["L452 lock"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryReadScriptRunTaskRequest` · L456–465

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:456–465](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L456-L465)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CAutomation1Comm.TryReadScriptRunTaskRequest(string, out int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| function | string | None | False /  |
| taskIndex | int | Out | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:429–429](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L429-L429) | TryReadScriptRunTaskRequest | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:449–449](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L449-L449) | TryReadScriptRunTaskRequest | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 459 | TryGetAutomationBody | resolved | bool Drilling.Common.Interface.CAutomation1Comm.TryGetAutomationBody(string, out string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:591 |
| 461 | SplitPipe | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitPipe(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1759 |
| 462 | fields[0].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 463 | fields[1].ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 464 | int.TryParse | resolved | bool int.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 458 | assignment | 값을 대상에 대입합니다: taskIndex = 0 |
| 459 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetAutomationBody(function, out var body) |
| 459 | if | 조건에 따라 분기합니다: if (!TryGetAutomationBody(function, out var body)) |
| 460 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 461 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitPipe(body) |
| 461 | local-declaration | 지역 변수를 선언합니다: var fields = SplitPipe(body); |
| 461 | variable-initializer | 변수의 초기값을 지정합니다: fields = SplitPipe(body) |
| 462 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields[0].Equals("SCRIPT", StringComparison.OrdinalIgnoreCase) |
| 462 | return | 호출자에게 값 또는 제어를 반환합니다: return fields.Length >= 4 && fields[0].Equals("SCRIPT", StringComparison.OrdinalIgnoreCase) && fields[1].ToUpperInvariant() is "RUN" or "RUN_IF_IDLE" or "RUN_LOCAL" && int.TryParse(fields[2], NumberStyles.Integer, CultureInfo.Inva |
| 463 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields[1].ToUpperInvariant() |
| 464 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(fields[2], NumberStyles.Integer, CultureInfo.InvariantCulture, out taskIndex) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryReadScriptRunTaskRequest"]
 N0["L459 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CancelActiveBufferedRunIfStopCommand` · L467–473

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:467–473](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L467-L473)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CAutomation1Comm.CancelActiveBufferedRunIfStopCommand(string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| function | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:79–79](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L79-L79) | CancelActiveBufferedRunIfStopCommand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 469 | IsBufferedRunStopCommand | resolved | bool Drilling.Common.Interface.CAutomation1Comm.IsBufferedRunStopCommand(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:500 |
| 471 | CancelActiveBufferedRun | resolved | void Drilling.Common.Interface.CAutomation1Comm.CancelActiveBufferedRun() · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:475 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 469 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsBufferedRunStopCommand(function) |
| 469 | if | 조건에 따라 분기합니다: if (IsBufferedRunStopCommand(function)) |
| 471 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelActiveBufferedRun() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CancelActiveBufferedRunIfStopCommand"]
 N0["L469 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CancelActiveBufferedRun` · L475–481

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:475–481](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L475-L481)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CAutomation1Comm.CancelActiveBufferedRun() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:59–59](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L59-L59) | CancelActiveBufferedRun | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:471–471](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L471-L471) | CancelActiveBufferedRun | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 479 | .Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 477 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_activeBufferedRunLock) |
| 479 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Cancel() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CancelActiveBufferedRun"]
 N0["L477 lock"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsBufferedRunCommand` · L483–498

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:483–498](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L483-L498)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CAutomation1Comm.IsBufferedRunCommand(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| function | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:104–104](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L104-L104) | IsBufferedRunCommand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 485 | TryGetAutomationBody | resolved | bool Drilling.Common.Interface.CAutomation1Comm.TryGetAutomationBody(string, out string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:591 |
| 490 | ReadAutomationSection | resolved | string Drilling.Common.Interface.CAutomation1Comm.ReadAutomationSection(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:615 |
| 491 | section.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 496 | SplitPipe | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitPipe(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1759 |
| 497 | fields[1].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 497 | fields[1].Equals | resolved | bool string.Equals(string?, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 485 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetAutomationBody(function, out var body) |
| 485 | if | 조건에 따라 분기합니다: if (!TryGetAutomationBody(function, out var body)) |
| 487 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 490 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadAutomationSection(body) |
| 490 | local-declaration | 지역 변수를 선언합니다: var section = ReadAutomationSection(body); |
| 490 | variable-initializer | 변수의 초기값을 지정합니다: section = ReadAutomationSection(body) |
| 491 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: section.Equals("SCRIPT", StringComparison.OrdinalIgnoreCase) |
| 491 | if | 조건에 따라 분기합니다: if (!section.Equals("SCRIPT", StringComparison.OrdinalIgnoreCase)) |
| 493 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 496 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitPipe(body) |
| 496 | local-declaration | 지역 변수를 선언합니다: var fields = SplitPipe(body); |
| 496 | variable-initializer | 변수의 초기값을 지정합니다: fields = SplitPipe(body) |
| 497 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields[1].Equals("BUFFERED_RUN", StringComparison.OrdinalIgnoreCase) |
| 497 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields[1].Equals("BUFFERED_RUN_GROUP", StringComparison.OrdinalIgnoreCase) |
| 497 | return | 호출자에게 값 또는 제어를 반환합니다: return fields.Length >= 2 && (fields[1].Equals("BUFFERED_RUN", StringComparison.OrdinalIgnoreCase) &#124;&#124; fields[1].Equals("BUFFERED_RUN_GROUP", StringComparison.OrdinalIgnoreCase)); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["IsBufferedRunCommand"]
 N0["L485 if"]
 M -->|포함| N0
 N1["L491 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsBufferedRunStopCommand` · L500–526

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:500–526](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L500-L526)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CAutomation1Comm.IsBufferedRunStopCommand(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| function | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:469–469](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L469-L469) | IsBufferedRunStopCommand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 502 | TryGetAutomationBody | resolved | bool Drilling.Common.Interface.CAutomation1Comm.TryGetAutomationBody(string, out string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:591 |
| 507 | ReadAutomationSection | resolved | string Drilling.Common.Interface.CAutomation1Comm.ReadAutomationSection(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:615 |
| 508 | section.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 510 | SplitPipe | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitPipe(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1759 |
| 511 | fields[1].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 514 | section.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 516 | IsTaskStopCommand | resolved | bool Drilling.Common.Interface.CAutomation1Comm.IsTaskStopCommand(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:528 |
| 519 | section.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 521 | SplitColon | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitColon(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1754 |
| 522 | tokens[2].Equals | resolved | bool string.Equals(string?, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 502 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetAutomationBody(function, out var body) |
| 502 | if | 조건에 따라 분기합니다: if (!TryGetAutomationBody(function, out var body)) |
| 504 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 507 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadAutomationSection(body) |
| 507 | local-declaration | 지역 변수를 선언합니다: var section = ReadAutomationSection(body); |
| 507 | variable-initializer | 변수의 초기값을 지정합니다: section = ReadAutomationSection(body) |
| 508 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: section.Equals("SCRIPT", StringComparison.OrdinalIgnoreCase) |
| 508 | if | 조건에 따라 분기합니다: if (section.Equals("SCRIPT", StringComparison.OrdinalIgnoreCase)) |
| 510 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitPipe(body) |
| 510 | local-declaration | 지역 변수를 선언합니다: var fields = SplitPipe(body); |
| 510 | variable-initializer | 변수의 초기값을 지정합니다: fields = SplitPipe(body) |
| 511 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields[1].Equals("STOP", StringComparison.OrdinalIgnoreCase) |
| 511 | return | 호출자에게 값 또는 제어를 반환합니다: return fields.Length >= 2 && fields[1].Equals("STOP", StringComparison.OrdinalIgnoreCase); |
| 514 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: section.Equals("TASK", StringComparison.OrdinalIgnoreCase) |
| 514 | if | 조건에 따라 분기합니다: if (section.Equals("TASK", StringComparison.OrdinalIgnoreCase)) |
| 516 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsTaskStopCommand(body) |
| 516 | return | 호출자에게 값 또는 제어를 반환합니다: return IsTaskStopCommand(body); |
| 519 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: section.Equals("AXIS", StringComparison.OrdinalIgnoreCase) |
| 519 | if | 조건에 따라 분기합니다: if (section.Equals("AXIS", StringComparison.OrdinalIgnoreCase)) |
| 521 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitColon(body) |
| 521 | local-declaration | 지역 변수를 선언합니다: var tokens = SplitColon(body); |
| 521 | variable-initializer | 변수의 초기값을 지정합니다: tokens = SplitColon(body) |
| 522 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[2].Equals("STOP", StringComparison.OrdinalIgnoreCase) |
| 522 | return | 호출자에게 값 또는 제어를 반환합니다: return tokens.Length >= 3 && tokens[2].Equals("STOP", StringComparison.OrdinalIgnoreCase); |
| 525 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["IsBufferedRunStopCommand"]
 N0["L502 if"]
 M -->|포함| N0
 N1["L508 if"]
 M -->|포함| N1
 N2["L514 if"]
 M -->|포함| N2
 N3["L519 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsTaskStopCommand` · L528–538

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:528–538](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L528-L538)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CAutomation1Comm.IsTaskStopCommand(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| body | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:516–516](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L516-L516) | IsTaskStopCommand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 530 | body.Contains | resolved | bool string.Contains(char, System.StringComparison) |
| 532 | SplitPipe | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitPipe(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1759 |
| 533 | fields[1].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 536 | SplitColon | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitColon(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1754 |
| 537 | tokens[2].Equals | resolved | bool string.Equals(string?, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 530 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: body.Contains('&#124;', StringComparison.Ordinal) |
| 530 | if | 조건에 따라 분기합니다: if (body.Contains('&#124;', StringComparison.Ordinal)) |
| 532 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitPipe(body) |
| 532 | local-declaration | 지역 변수를 선언합니다: var fields = SplitPipe(body); |
| 532 | variable-initializer | 변수의 초기값을 지정합니다: fields = SplitPipe(body) |
| 533 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields[1].Equals("STOP", StringComparison.OrdinalIgnoreCase) |
| 533 | return | 호출자에게 값 또는 제어를 반환합니다: return fields.Length >= 2 && fields[1].Equals("STOP", StringComparison.OrdinalIgnoreCase); |
| 536 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitColon(body) |
| 536 | local-declaration | 지역 변수를 선언합니다: var tokens = SplitColon(body); |
| 536 | variable-initializer | 변수의 초기값을 지정합니다: tokens = SplitColon(body) |
| 537 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[2].Equals("STOP", StringComparison.OrdinalIgnoreCase) |
| 537 | return | 호출자에게 값 또는 제어를 반환합니다: return tokens.Length >= 3 && tokens[2].Equals("STOP", StringComparison.OrdinalIgnoreCase); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["IsTaskStopCommand"]
 N0["L530 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryReadTaskStatusRequest` · L540–589

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:540–589](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L540-L589)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CAutomation1Comm.TryReadTaskStatusRequest(string, out int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| function | string | None | False /  |
| taskIndex | int | Out | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:167–167](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L167-L167) | TryReadTaskStatusRequest | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:264–264](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L264-L264) | TryReadTaskStatusRequest | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:429–429](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L429-L429) | TryReadTaskStatusRequest | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 543 | TryGetAutomationBody | resolved | bool Drilling.Common.Interface.CAutomation1Comm.TryGetAutomationBody(string, out string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:591 |
| 550 | ReadAutomationSection | resolved | string Drilling.Common.Interface.CAutomation1Comm.ReadAutomationSection(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:615 |
| 551 | section.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 553 | SplitPipe | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitPipe(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1759 |
| 554 | fields[1].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 556 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(System.Collections.Generic.IReadOnlyList<string>, int, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1769 |
| 561 | section.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 563 | body.Contains | resolved | bool string.Contains(char, System.StringComparison) |
| 565 | SplitPipe | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitPipe(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1759 |
| 566 | fields[1].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 568 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(System.Collections.Generic.IReadOnlyList<string>, int, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1769 |
| 574 | SplitColon | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitColon(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1754 |
| 575 | tokens[2].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 577 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(string, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1764 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 542 | assignment | 값을 대상에 대입합니다: taskIndex = DefaultTaskIndex |
| 543 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetAutomationBody(function, out var body) |
| 543 | if | 조건에 따라 분기합니다: if (!TryGetAutomationBody(function, out var body)) |
| 545 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 548 | try | 예외 처리 범위입니다: try |
| 550 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadAutomationSection(body) |
| 550 | local-declaration | 지역 변수를 선언합니다: var section = ReadAutomationSection(body); |
| 550 | variable-initializer | 변수의 초기값을 지정합니다: section = ReadAutomationSection(body) |
| 551 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: section.Equals("SCRIPT", StringComparison.OrdinalIgnoreCase) |
| 551 | if | 조건에 따라 분기합니다: if (section.Equals("SCRIPT", StringComparison.OrdinalIgnoreCase)) |
| 553 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitPipe(body) |
| 553 | local-declaration | 지역 변수를 선언합니다: var fields = SplitPipe(body); |
| 553 | variable-initializer | 변수의 초기값을 지정합니다: fields = SplitPipe(body) |
| 554 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields[1].Equals("STATUS", StringComparison.OrdinalIgnoreCase) |
| 554 | if | 조건에 따라 분기합니다: if (fields.Length >= 2 && fields[1].Equals("STATUS", StringComparison.OrdinalIgnoreCase)) |
| 556 | assignment | 값을 대상에 대입합니다: taskIndex = ReadInt(fields, 2, DefaultTaskIndex, "TASK") |
| 556 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(fields, 2, DefaultTaskIndex, "TASK") |
| 557 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 561 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: section.Equals("TASK", StringComparison.OrdinalIgnoreCase) |
| 561 | if | 조건에 따라 분기합니다: if (section.Equals("TASK", StringComparison.OrdinalIgnoreCase)) |
| 563 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: body.Contains('&#124;', StringComparison.Ordinal) |
| 563 | if | 조건에 따라 분기합니다: if (body.Contains('&#124;', StringComparison.Ordinal)) |
| 565 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitPipe(body) |
| 565 | local-declaration | 지역 변수를 선언합니다: var fields = SplitPipe(body); |
| 565 | variable-initializer | 변수의 초기값을 지정합니다: fields = SplitPipe(body) |
| 566 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields[1].Equals("STATUS", StringComparison.OrdinalIgnoreCase) |
| 566 | if | 조건에 따라 분기합니다: if (fields.Length >= 2 && fields[1].Equals("STATUS", StringComparison.OrdinalIgnoreCase)) |
| 568 | assignment | 값을 대상에 대입합니다: taskIndex = ReadInt(fields, 2, DefaultTaskIndex, "TASK") |
| 568 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(fields, 2, DefaultTaskIndex, "TASK") |
| 569 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 572 | else | 앞 조건이 거짓인 경로입니다: else |
| 574 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitColon(body) |
| 574 | local-declaration | 지역 변수를 선언합니다: var tokens = SplitColon(body); |
| 574 | variable-initializer | 변수의 초기값을 지정합니다: tokens = SplitColon(body) |
| 575 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[2].Equals("STATUS", StringComparison.OrdinalIgnoreCase) |
| 575 | if | 조건에 따라 분기합니다: if (tokens.Length >= 3 && tokens[2].Equals("STATUS", StringComparison.OrdinalIgnoreCase)) |
| 577 | assignment | 값을 대상에 대입합니다: taskIndex = ReadInt(tokens[1], "TASK") |
| 577 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(tokens[1], "TASK") |
| 578 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 583 | catch | 지정 예외를 처리합니다: catch (InvalidOperationException) |
| 585 | assignment | 값을 대상에 대입합니다: taskIndex = DefaultTaskIndex |
| 588 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryReadTaskStatusRequest"]
 N0["L543 if"]
 M -->|포함| N0
 N1["L548 try"]
 M -->|포함| N1
 N2["L551 if"]
 N1 -->|포함| N2
 N3["L554 if"]
 N2 -->|포함| N3
 N4["L561 if"]
 N1 -->|포함| N4
 N5["L563 if"]
 N4 -->|포함| N5
 N6["L566 if"]
 N5 -->|포함| N6
 N7["L572 else"]
 N5 -->|포함| N7
 N8["L575 if"]
 N7 -->|포함| N8
 N9["L583 catch"]
 N1 -->|포함| N9
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryGetAutomationBody` · L591–613

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:591–613](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L591-L613)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CAutomation1Comm.TryGetAutomationBody(string, out string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| function | string | None | False /  |
| body | string | Out | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:220–220](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L220-L220) | TryGetAutomationBody | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:377–377](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L377-L377) | TryGetAutomationBody | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:459–459](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L459-L459) | TryGetAutomationBody | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:485–485](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L485-L485) | TryGetAutomationBody | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:502–502](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L502-L502) | TryGetAutomationBody | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:543–543](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L543-L543) | TryGetAutomationBody | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1910–1910](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1910-L1910) | TryGetAutomationBody | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 594 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 599 | function.Trim | resolved | string string.Trim() |
| 600 | command.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 600 | command.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 605 | command.IndexOf | resolved | int string.IndexOf(char, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 593 | assignment | 값을 대상에 대입합니다: body = "" |
| 594 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(function) |
| 594 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(function)) |
| 596 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 599 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: function.Trim() |
| 599 | local-declaration | 지역 변수를 선언합니다: var command = function.Trim(); |
| 599 | variable-initializer | 변수의 초기값을 지정합니다: command = function.Trim() |
| 600 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.StartsWith("AUTOMATION1:", StringComparison.OrdinalIgnoreCase) |
| 600 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.StartsWith("A1:", StringComparison.OrdinalIgnoreCase) |
| 600 | if | 조건에 따라 분기합니다: if (!command.StartsWith("AUTOMATION1:", StringComparison.OrdinalIgnoreCase) && !command.StartsWith("A1:", StringComparison.OrdinalIgnoreCase)) |
| 602 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 605 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.IndexOf(':', StringComparison.Ordinal) |
| 605 | local-declaration | 지역 변수를 선언합니다: var prefixEnd = command.IndexOf(':', StringComparison.Ordinal); |
| 605 | variable-initializer | 변수의 초기값을 지정합니다: prefixEnd = command.IndexOf(':', StringComparison.Ordinal) |
| 606 | if | 조건에 따라 분기합니다: if (prefixEnd < 0 &#124;&#124; prefixEnd + 1 >= command.Length) |
| 608 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 611 | assignment | 값을 대상에 대입합니다: body = command[(prefixEnd + 1)..] |
| 612 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryGetAutomationBody"]
 N0["L594 if"]
 M -->|포함| N0
 N1["L600 if"]
 M -->|포함| N1
 N2["L606 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadAutomationSection` · L615–619

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:615–619](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L615-L619)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CAutomation1Comm.ReadAutomationSection(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| body | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:382–382](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L382-L382) | ReadAutomationSection | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:490–490](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L490-L490) | ReadAutomationSection | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:507–507](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L507-L507) | ReadAutomationSection | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:550–550](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L550-L550) | ReadAutomationSection | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 617 | body.IndexOfAny | resolved | int string.IndexOfAny(char[]) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 617 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: body.IndexOfAny([':', '&#124;']) |
| 617 | local-declaration | 지역 변수를 선언합니다: var sectionEnd = body.IndexOfAny([':', '&#124;']); |
| 617 | variable-initializer | 변수의 초기값을 지정합니다: sectionEnd = body.IndexOfAny([':', '&#124;']) |
| 618 | conditional-expression | 조건에 따라 결과식을 선택합니다: sectionEnd >= 0 ? body[..sectionEnd] : body |
| 618 | return | 호출자에게 값 또는 제어를 반환합니다: return sectionEnd >= 0 ? body[..sectionEnd] : body; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ConnectLocked` · L621–657

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:621–657](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L621-L657)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CAutomation1Comm.ConnectLocked() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L94-L94) | ConnectLocked | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 623 | CloseController | resolved | void Drilling.Common.Interface.CAutomation1Comm.CloseController() · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1724 |
| 624 | Math.Max | resolved | int System.Math.Max(int, int) |
| 630 | ConnectController | resolved | Controller Drilling.Common.Interface.CAutomation1Comm.ConnectController() · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:659 |
| 633 | _controller.Start | unresolved | None |
| 637 | .Invoke | candidate | OverloadResolutionFailure |
| 637 | _controller.Runtime.Axes.Select(axis => axis.AxisName).ToArray | unresolved | None |
| 637 | _controller.Runtime.Axes.Select | unresolved | None |
| 640 | CloseController | resolved | void Drilling.Common.Interface.CAutomation1Comm.CloseController() · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1724 |
| 641 | SetError | candidate | OverloadResolutionFailure |
| 646 | SetState | resolved | void Drilling.Common.Interface.CCommBase.SetState(Drilling.Common.Interface.EN_COMM_STATE) · Drilling.Common/Interface/CComm.cs:114 |
| 652 | CloseController | resolved | void Drilling.Common.Interface.CAutomation1Comm.CloseController() · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1724 |
| 656 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?, System.Exception?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 623 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CloseController() |
| 624 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, Option.RetryCount) |
| 624 | local-declaration | 지역 변수를 선언합니다: var retryCount = Math.Max(1, Option.RetryCount); |
| 624 | variable-initializer | 변수의 초기값을 지정합니다: retryCount = Math.Max(1, Option.RetryCount) |
| 625 | local-declaration | 지역 변수를 선언합니다: Exception? lastException = null; |
| 625 | variable-initializer | 변수의 초기값을 지정합니다: lastException = null |
| 626 | variable-initializer | 변수의 초기값을 지정합니다: tryNo = 0 |
| 626 | for | 초기화·조건·증감이 있는 반복입니다: for (var tryNo = 0; tryNo < retryCount; tryNo++) |
| 628 | try | 예외 처리 범위입니다: try |
| 630 | assignment | 값을 대상에 대입합니다: _controller = ConnectController() |
| 630 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ConnectController() |
| 631 | if | 조건에 따라 분기합니다: if (!_controller.IsRunning) |
| 633 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _controller.Start() |
| 637 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(Data.Number, _controller.Runtime.Axes.Select(axis => axis.AxisName).ToArray()) |
| 637 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _controller.Runtime.Axes.Select(axis => axis.AxisName).ToArray() |
| 637 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _controller.Runtime.Axes.Select(axis => axis.AxisName) |
| 637 | local-declaration | 지역 변수를 선언합니다: var mismatch = AxisValidator?.Invoke(Data.Number, _controller.Runtime.Axes.Select(axis => axis.AxisName).ToArray()); |
| 637 | variable-initializer | 변수의 초기값을 지정합니다: mismatch = AxisValidator?.Invoke(Data.Number, _controller.Runtime.Axes.Select(axis => axis.AxisName).ToArray()) |
| 638 | if | 조건에 따라 분기합니다: if (mismatch is not null) |
| 640 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CloseController() |
| 641 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetError(mismatch) |
| 642 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 645 | assignment | 값을 대상에 대입합니다: LastError = "" |
| 646 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetState(EN_COMM_STATE.Online) |
| 647 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 649 | catch | 지정 예외를 처리합니다: catch (Exception ex) |
| 651 | assignment | 값을 대상에 대입합니다: lastException = ex |
| 652 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CloseController() |
| 656 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Automation1 connection failed. Endpoint={Option.Endpoint}", lastException) |
| 656 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Automation1 connection failed. Endpoint={Option.Endpoint}", lastException); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ConnectLocked"]
 N0["L626 for"]
 M -->|포함| N0
 N1["L628 try"]
 N0 -->|포함| N1
 N2["L631 if"]
 N1 -->|포함| N2
 N3["L638 if"]
 N1 -->|포함| N3
 N4["L649 catch"]
 N1 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ConnectController` · L659–672

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:659–672](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L659-L672)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Controller Drilling.Common.Interface.CAutomation1Comm.ConnectController() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Controller |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:630–630](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L630-L630) | ConnectController | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 661 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 661 | Option.RemoteAddress.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 661 | Option.RemoteAddress.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 663 | Controller.Connect | unresolved | None |
| 668 | Controller.Connect | unresolved | None |
| 671 | Controller.Connect | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 661 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(Option.RemoteAddress) |
| 661 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Option.RemoteAddress.Equals("LOCAL", StringComparison.OrdinalIgnoreCase) |
| 661 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Option.RemoteAddress.Equals("DEFAULT", StringComparison.OrdinalIgnoreCase) |
| 661 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(Option.RemoteAddress) &#124;&#124; Option.RemoteAddress.Equals("LOCAL", StringComparison.OrdinalIgnoreCase) &#124;&#124; Option.RemoteAddress.Equals("DEFAULT", StringComparison.OrdinalIgnoreCase)) |
| 663 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Controller.Connect() |
| 663 | return | 호출자에게 값 또는 제어를 반환합니다: return Controller.Connect(); |
| 666 | if | 조건에 따라 분기합니다: if (Option.Port <= 0) |
| 668 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Controller.Connect(Option.RemoteAddress) |
| 668 | return | 호출자에게 값 또는 제어를 반환합니다: return Controller.Connect(Option.RemoteAddress); |
| 671 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Controller.Connect(Option.RemoteAddress, Option.Port) |
| 671 | return | 호출자에게 값 또는 제어를 반환합니다: return Controller.Connect(Option.RemoteAddress, Option.Port); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ConnectController"]
 N0["L661 if"]
 M -->|포함| N0
 N1["L666 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteAutomation1Function` · L674–709

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:674–709](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L674-L709)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CAutomation1Comm.ExecuteAutomation1Function(Controller, string, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| controller | Controller | None | False /  |
| function | string | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:116–116](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L116-L116) | ExecuteAutomation1Function | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:322–322](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L322-L322) | ExecuteAutomation1Function | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 676 | function.Trim | resolved | string string.Trim() |
| 677 | command.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 677 | command.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 679 | ExecuteStatus | resolved | string Drilling.Common.Interface.CAutomation1Comm.ExecuteStatus(Controller) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1700 |
| 682 | command.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 682 | command.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 684 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 685 | controller.Runtime.Commands.Execute | unresolved | None |
| 689 | command.IndexOf | resolved | int string.IndexOf(char, System.StringComparison) |
| 691 | body.IndexOfAny | resolved | int string.IndexOfAny(char[]) |
| 693 | section.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 695 | ExecuteSystemFunction | resolved | string Drilling.Common.Interface.CAutomation1Comm.ExecuteSystemFunction(Controller, System.Collections.Generic.IReadOnlyList<string>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1664 |
| 695 | SplitColon | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitColon(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1754 |
| 698 | section.ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 700 | ExecuteScriptFunction | resolved | string Drilling.Common.Interface.CAutomation1Comm.ExecuteScriptFunction(Controller, string, System.Threading.CancellationToken) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:731 |
| 701 | ExecuteTaskFunction | resolved | string Drilling.Common.Interface.CAutomation1Comm.ExecuteTaskFunction(Controller, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:753 |
| 702 | ExecuteCommandFunction | resolved | string Drilling.Common.Interface.CAutomation1Comm.ExecuteCommandFunction(Controller, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:789 |
| 703 | ExecuteAxisFunction | resolved | string Drilling.Common.Interface.CAutomation1Comm.ExecuteAxisFunction(Controller, System.Collections.Generic.IReadOnlyList<string>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1273 |
| 703 | SplitColon | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitColon(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1754 |
| 704 | ExecuteConfiguredHomeSpeedFunction | resolved | string Drilling.Common.Interface.CAutomation1Comm.ExecuteConfiguredHomeSpeedFunction(Controller, System.Collections.Generic.IReadOnlyList<string>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1856 |
| 704 | SplitColon | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitColon(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1754 |
| 705 | ExecuteFeedbackFunction | resolved | string Drilling.Common.Interface.CAutomation1Comm.ExecuteFeedbackFunction(Controller, string[]) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:711 |
| 705 | SplitPipe | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitPipe(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1759 |
| 706 | ExecuteVariableFunction | resolved | string Drilling.Common.Interface.CAutomation1Comm.ExecuteVariableFunction(Controller, string[]) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1916 |
| 706 | SplitPipe | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitPipe(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1759 |
| 707 | ExecuteIoFunction | resolved | string Drilling.Common.Interface.CAutomation1Comm.ExecuteIoFunction(Controller, System.Collections.Generic.IReadOnlyList<string>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1624 |
| 707 | SplitColon | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitColon(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1754 |
| 708 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 676 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: function.Trim() |
| 676 | local-declaration | 지역 변수를 선언합니다: var command = function.Trim(); |
| 676 | variable-initializer | 변수의 초기값을 지정합니다: command = function.Trim() |
| 677 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.Equals("STATUS", StringComparison.OrdinalIgnoreCase) |
| 677 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.Equals("AUTOMATION1:STATUS", StringComparison.OrdinalIgnoreCase) |
| 677 | if | 조건에 따라 분기합니다: if (command.Equals("STATUS", StringComparison.OrdinalIgnoreCase) &#124;&#124; command.Equals("AUTOMATION1:STATUS", StringComparison.OrdinalIgnoreCase)) |
| 679 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteStatus(controller) |
| 679 | return | 호출자에게 값 또는 제어를 반환합니다: return ExecuteStatus(controller); |
| 682 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.StartsWith("AUTOMATION1:", StringComparison.OrdinalIgnoreCase) |
| 682 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.StartsWith("A1:", StringComparison.OrdinalIgnoreCase) |
| 682 | if | 조건에 따라 분기합니다: if (!command.StartsWith("AUTOMATION1:", StringComparison.OrdinalIgnoreCase) && !command.StartsWith("A1:", StringComparison.OrdinalIgnoreCase)) |
| 684 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 685 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.Execute(command, DefaultTaskIndex) |
| 686 | return | 호출자에게 값 또는 제어를 반환합니다: return "OK:COMMAND"; |
| 689 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.IndexOf(':', StringComparison.Ordinal) |
| 689 | local-declaration | 지역 변수를 선언합니다: var prefixEnd = command.IndexOf(':', StringComparison.Ordinal); |
| 689 | variable-initializer | 변수의 초기값을 지정합니다: prefixEnd = command.IndexOf(':', StringComparison.Ordinal) |
| 690 | local-declaration | 지역 변수를 선언합니다: var body = command[(prefixEnd + 1)..]; |
| 690 | variable-initializer | 변수의 초기값을 지정합니다: body = command[(prefixEnd + 1)..] |
| 691 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: body.IndexOfAny([':', '&#124;']) |
| 691 | local-declaration | 지역 변수를 선언합니다: var sectionEnd = body.IndexOfAny([':', '&#124;']); |
| 691 | variable-initializer | 변수의 초기값을 지정합니다: sectionEnd = body.IndexOfAny([':', '&#124;']) |
| 692 | conditional-expression | 조건에 따라 결과식을 선택합니다: sectionEnd >= 0 ? body[..sectionEnd] : body |
| 692 | local-declaration | 지역 변수를 선언합니다: var section = sectionEnd >= 0 ? body[..sectionEnd] : body; |
| 692 | variable-initializer | 변수의 초기값을 지정합니다: section = sectionEnd >= 0 ? body[..sectionEnd] : body |
| 693 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: section.Equals("SYSTEM", StringComparison.OrdinalIgnoreCase) |
| 693 | if | 조건에 따라 분기합니다: if (section.Equals("SYSTEM", StringComparison.OrdinalIgnoreCase)) |
| 695 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteSystemFunction(controller, SplitColon(body)) |
| 695 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitColon(body) |
| 695 | return | 호출자에게 값 또는 제어를 반환합니다: return ExecuteSystemFunction(controller, SplitColon(body)); |
| 698 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: section.ToUpperInvariant() |
| 698 | return | 호출자에게 값 또는 제어를 반환합니다: return section.ToUpperInvariant() switch { "SCRIPT" => ExecuteScriptFunction(controller, body, cancellationToken), "TASK" => ExecuteTaskFunction(controller, body), "COMMAND" => ExecuteCommandFunction(controller, body), "AXIS" => E |
| 698 | switch-expression | 값별 결과식을 선택합니다: section.ToUpperInvariant() switch { "SCRIPT" => ExecuteScriptFunction(controller, body, cancellationToken), "TASK" => ExecuteTaskFunction(controller, body), "COMMAND" => ExecuteCommandFunction(controller, body), "AXIS" => ExecuteA |
| 700 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteScriptFunction(controller, body, cancellationToken) |
| 701 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteTaskFunction(controller, body) |
| 702 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteCommandFunction(controller, body) |
| 703 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxisFunction(controller, SplitColon(body)) |
| 703 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitColon(body) |
| 704 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteConfiguredHomeSpeedFunction(controller, SplitColon(body)) |
| 704 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitColon(body) |
| 705 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteFeedbackFunction(controller, SplitPipe(body)) |
| 705 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitPipe(body) |
| 706 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteVariableFunction(controller, SplitPipe(body)) |
| 706 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitPipe(body) |
| 707 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteIoFunction(controller, SplitColon(body)) |
| 707 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitColon(body) |
| 708 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Automation1 command is unknown: {function}") |
| 708 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Automation1 command is unknown: {function}") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteAutomation1Function"]
 N0["L677 if"]
 M -->|포함| N0
 N1["L682 if"]
 M -->|포함| N1
 N2["L693 if"]
 M -->|포함| N2
 N3["L698 switch-expression"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteFeedbackFunction` · L711–729

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:711–729](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L711-L729)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CAutomation1Comm.ExecuteFeedbackFunction(Controller, string[]) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| controller | Controller | None | False /  |
| fields | string[] | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:705–705](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L705-L705) | ExecuteFeedbackFunction | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 713 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 714 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 718 | new StatusItemConfiguration | unresolved | None |
| 719 | configuration.Axis.Add | unresolved | None |
| 720 | controller.Runtime.Status.GetStatusItems | unresolved | None |
| 721 | Convert.ToDouble | resolved | double System.Convert.ToDouble(object?, System.IFormatProvider?) |
| 721 | GetAxisStatusValue | candidate | OverloadResolutionFailure |
| 721 | new CAutoAxis | resolved | Drilling.Common.Interface.CAutomation1Comm.CAutoAxis.CAutoAxis(string, int?) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1824 |
| 722 | value.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 726 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 727 | controller.Runtime.Commands.Device.DriveSetEncoderPosition | unresolved | None |
| 727 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(string, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1764 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 713 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(fields[2]) |
| 713 | if | 조건에 따라 분기합니다: if (fields.Length < 3 &#124;&#124; string.IsNullOrWhiteSpace(fields[2])) |
| 714 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Auxiliary feedback command requires an axis.") |
| 714 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Auxiliary feedback command requires an axis."); |
| 715 | local-declaration | 지역 변수를 선언합니다: var axis = fields[2]; |
| 715 | variable-initializer | 변수의 초기값을 지정합니다: axis = fields[2] |
| 716 | if | 조건에 따라 분기합니다: if (fields[1] == "READ_AUX") |
| 718 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StatusItemConfiguration() |
| 718 | local-declaration | 지역 변수를 선언합니다: var configuration = new StatusItemConfiguration(); |
| 718 | variable-initializer | 변수의 초기값을 지정합니다: configuration = new StatusItemConfiguration() |
| 719 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: configuration.Axis.Add(AxisStatusItem.AuxiliaryFeedback, axis) |
| 720 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Status.GetStatusItems(configuration) |
| 720 | local-declaration | 지역 변수를 선언합니다: var results = controller.Runtime.Status.GetStatusItems(configuration); |
| 720 | variable-initializer | 변수의 초기값을 지정합니다: results = controller.Runtime.Status.GetStatusItems(configuration) |
| 721 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToDouble(GetAxisStatusValue(results, AxisStatusItem.AuxiliaryFeedback, new CAutoAxis(axis, null)), CultureInfo.InvariantCulture) |
| 721 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetAxisStatusValue(results, AxisStatusItem.AuxiliaryFeedback, new CAutoAxis(axis, null)) |
| 721 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CAutoAxis(axis, null) |
| 721 | local-declaration | 지역 변수를 선언합니다: var value = Convert.ToDouble(GetAxisStatusValue(results, AxisStatusItem.AuxiliaryFeedback, new CAutoAxis(axis, null)), CultureInfo.InvariantCulture); |
| 721 | variable-initializer | 변수의 초기값을 지정합니다: value = Convert.ToDouble(GetAxisStatusValue(results, AxisStatusItem.AuxiliaryFeedback, new CAutoAxis(axis, null)), CultureInfo.InvariantCulture) |
| 722 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.ToString("R", CultureInfo.InvariantCulture) |
| 722 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AUX:{value.ToString("R", CultureInfo.InvariantCulture)}"; |
| 725 | if | 조건에 따라 분기합니다: if (fields[1] != "ZERO_AUX" &#124;&#124; fields.Length != 4) |
| 726 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Unknown auxiliary feedback command.") |
| 726 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Unknown auxiliary feedback command."); |
| 727 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.Device.DriveSetEncoderPosition(axis, DriveEncoderChannel.AuxiliaryEncoder, 0, ReadInt(fields[3], "TASK")) |
| 727 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(fields[3], "TASK") |
| 728 | return | 호출자에게 값 또는 제어를 반환합니다: return "OK:AUX_ZERO"; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteFeedbackFunction"]
 N0["L713 if"]
 M -->|포함| N0
 N1["L716 if"]
 M -->|포함| N1
 N2["L725 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteScriptFunction` · L731–751

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:731–751](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L731-L751)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CAutomation1Comm.ExecuteScriptFunction(Controller, string, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| controller | Controller | None | False /  |
| body | string | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:700–700](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L700-L700) | ExecuteScriptFunction | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 733 | SplitPipe | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitPipe(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1759 |
| 736 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 739 | fields[1].ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 742 | UploadScript | resolved | string Drilling.Common.Interface.CAutomation1Comm.UploadScript(Controller, System.Collections.Generic.IReadOnlyList<string>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:804 |
| 743 | RunControllerScript | resolved | string Drilling.Common.Interface.CAutomation1Comm.RunControllerScript(Controller, System.Collections.Generic.IReadOnlyList<string>, bool) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:817 |
| 744 | RunControllerScript | resolved | string Drilling.Common.Interface.CAutomation1Comm.RunControllerScript(Controller, System.Collections.Generic.IReadOnlyList<string>, bool) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:817 |
| 745 | RunLocalScript | resolved | string Drilling.Common.Interface.CAutomation1Comm.RunLocalScript(Controller, System.Collections.Generic.IReadOnlyList<string>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:840 |
| 746 | RunBufferedScript | resolved | string Drilling.Common.Interface.CAutomation1Comm.RunBufferedScript(Controller, System.Collections.Generic.IReadOnlyList<string>, System.Threading.CancellationToken) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:857 |
| 747 | RunBufferedScriptGroup | resolved | string Drilling.Common.Interface.CAutomation1Comm.RunBufferedScriptGroup(Controller, System.Collections.Generic.IReadOnlyList<string>, System.Threading.CancellationToken) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:873 |
| 748 | StopTask | resolved | string Drilling.Common.Interface.CAutomation1Comm.StopTask(Controller, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1248 |
| 748 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(System.Collections.Generic.IReadOnlyList<string>, int, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1769 |
| 749 | ReadTaskStatus | resolved | string Drilling.Common.Interface.CAutomation1Comm.ReadTaskStatus(Controller, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1255 |
| 749 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(System.Collections.Generic.IReadOnlyList<string>, int, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1769 |
| 750 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 733 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitPipe(body) |
| 733 | local-declaration | 지역 변수를 선언합니다: var fields = SplitPipe(body); |
| 733 | variable-initializer | 변수의 초기값을 지정합니다: fields = SplitPipe(body) |
| 734 | if | 조건에 따라 분기합니다: if (fields.Length < 2) |
| 736 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Automation1 script command is invalid.") |
| 736 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Automation1 script command is invalid."); |
| 739 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields[1].ToUpperInvariant() |
| 739 | local-declaration | 지역 변수를 선언합니다: var command = fields[1].ToUpperInvariant(); |
| 739 | variable-initializer | 변수의 초기값을 지정합니다: command = fields[1].ToUpperInvariant() |
| 740 | return | 호출자에게 값 또는 제어를 반환합니다: return command switch { "UPLOAD" => UploadScript(controller, fields), "RUN" => RunControllerScript(controller, fields), "RUN_IF_IDLE" => RunControllerScript(controller, fields, requireIdle: true), "RUN_LOCAL" => RunLocalScript(con |
| 740 | switch-expression | 값별 결과식을 선택합니다: command switch { "UPLOAD" => UploadScript(controller, fields), "RUN" => RunControllerScript(controller, fields), "RUN_IF_IDLE" => RunControllerScript(controller, fields, requireIdle: true), "RUN_LOCAL" => RunLocalScript(controller |
| 742 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UploadScript(controller, fields) |
| 743 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunControllerScript(controller, fields) |
| 744 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunControllerScript(controller, fields, requireIdle: true) |
| 745 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunLocalScript(controller, fields) |
| 746 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunBufferedScript(controller, fields, cancellationToken) |
| 747 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunBufferedScriptGroup(controller, fields, cancellationToken) |
| 748 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StopTask(controller, ReadInt(fields, 2, DefaultTaskIndex, "TASK")) |
| 748 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(fields, 2, DefaultTaskIndex, "TASK") |
| 749 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadTaskStatus(controller, ReadInt(fields, 2, DefaultTaskIndex, "TASK")) |
| 749 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(fields, 2, DefaultTaskIndex, "TASK") |
| 750 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Automation1 script command is unknown: {command}") |
| 750 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Automation1 script command is unknown: {command}") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteScriptFunction"]
 N0["L734 if"]
 M -->|포함| N0
 N1["L740 switch-expression"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteTaskFunction` · L753–787

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:753–787](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L753-L787)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CAutomation1Comm.ExecuteTaskFunction(Controller, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| controller | Controller | None | False /  |
| body | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:701–701](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L701-L701) | ExecuteTaskFunction | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 755 | body.Contains | resolved | bool string.Contains(char, System.StringComparison) |
| 757 | SplitPipe | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitPipe(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1759 |
| 760 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 763 | fields[1].ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 764 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(System.Collections.Generic.IReadOnlyList<string>, int, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1769 |
| 767 | ReadTaskStatus | resolved | string Drilling.Common.Interface.CAutomation1Comm.ReadTaskStatus(Controller, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1255 |
| 768 | ReadTaskLineStatus | resolved | string Drilling.Common.Interface.CAutomation1Comm.ReadTaskLineStatus(Controller, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1263 |
| 769 | StopTask | resolved | string Drilling.Common.Interface.CAutomation1Comm.StopTask(Controller, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1248 |
| 770 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 773 | SplitColon | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitColon(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1754 |
| 776 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 779 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(string, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1764 |
| 780 | tokens[2].ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 783 | ReadTaskStatus | resolved | string Drilling.Common.Interface.CAutomation1Comm.ReadTaskStatus(Controller, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1255 |
| 784 | ReadTaskLineStatus | resolved | string Drilling.Common.Interface.CAutomation1Comm.ReadTaskLineStatus(Controller, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1263 |
| 785 | StopTask | resolved | string Drilling.Common.Interface.CAutomation1Comm.StopTask(Controller, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1248 |
| 786 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 755 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: body.Contains('&#124;', StringComparison.Ordinal) |
| 755 | if | 조건에 따라 분기합니다: if (body.Contains('&#124;', StringComparison.Ordinal)) |
| 757 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitPipe(body) |
| 757 | local-declaration | 지역 변수를 선언합니다: var fields = SplitPipe(body); |
| 757 | variable-initializer | 변수의 초기값을 지정합니다: fields = SplitPipe(body) |
| 758 | if | 조건에 따라 분기합니다: if (fields.Length < 2) |
| 760 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Automation1 task command is invalid.") |
| 760 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Automation1 task command is invalid."); |
| 763 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields[1].ToUpperInvariant() |
| 763 | local-declaration | 지역 변수를 선언합니다: var pipeCommand = fields[1].ToUpperInvariant(); |
| 763 | variable-initializer | 변수의 초기값을 지정합니다: pipeCommand = fields[1].ToUpperInvariant() |
| 764 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(fields, 2, DefaultTaskIndex, "TASK") |
| 764 | local-declaration | 지역 변수를 선언합니다: var pipeTaskIndex = ReadInt(fields, 2, DefaultTaskIndex, "TASK"); |
| 764 | variable-initializer | 변수의 초기값을 지정합니다: pipeTaskIndex = ReadInt(fields, 2, DefaultTaskIndex, "TASK") |
| 765 | return | 호출자에게 값 또는 제어를 반환합니다: return pipeCommand switch { "STATUS" => ReadTaskStatus(controller, pipeTaskIndex), "LINE_STATUS" => ReadTaskLineStatus(controller, pipeTaskIndex), "STOP" => StopTask(controller, pipeTaskIndex), _ => throw new InvalidOperationExcep |
| 765 | switch-expression | 값별 결과식을 선택합니다: pipeCommand switch { "STATUS" => ReadTaskStatus(controller, pipeTaskIndex), "LINE_STATUS" => ReadTaskLineStatus(controller, pipeTaskIndex), "STOP" => StopTask(controller, pipeTaskIndex), _ => throw new InvalidOperationException($" |
| 767 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadTaskStatus(controller, pipeTaskIndex) |
| 768 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadTaskLineStatus(controller, pipeTaskIndex) |
| 769 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StopTask(controller, pipeTaskIndex) |
| 770 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Automation1 task command is unknown: {pipeCommand}") |
| 770 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Automation1 task command is unknown: {pipeCommand}") |
| 773 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitColon(body) |
| 773 | local-declaration | 지역 변수를 선언합니다: var tokens = SplitColon(body); |
| 773 | variable-initializer | 변수의 초기값을 지정합니다: tokens = SplitColon(body) |
| 774 | if | 조건에 따라 분기합니다: if (tokens.Length < 3) |
| 776 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Automation1 task command is invalid.") |
| 776 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Automation1 task command is invalid."); |
| 779 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(tokens[1], "TASK") |
| 779 | local-declaration | 지역 변수를 선언합니다: var taskIndex = ReadInt(tokens[1], "TASK"); |
| 779 | variable-initializer | 변수의 초기값을 지정합니다: taskIndex = ReadInt(tokens[1], "TASK") |
| 780 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[2].ToUpperInvariant() |
| 780 | local-declaration | 지역 변수를 선언합니다: var command = tokens[2].ToUpperInvariant(); |
| 780 | variable-initializer | 변수의 초기값을 지정합니다: command = tokens[2].ToUpperInvariant() |
| 781 | return | 호출자에게 값 또는 제어를 반환합니다: return command switch { "STATUS" => ReadTaskStatus(controller, taskIndex), "LINE_STATUS" => ReadTaskLineStatus(controller, taskIndex), "STOP" => StopTask(controller, taskIndex), _ => throw new InvalidOperationException($"Automatio |
| 781 | switch-expression | 값별 결과식을 선택합니다: command switch { "STATUS" => ReadTaskStatus(controller, taskIndex), "LINE_STATUS" => ReadTaskLineStatus(controller, taskIndex), "STOP" => StopTask(controller, taskIndex), _ => throw new InvalidOperationException($"Automation1 task |
| 783 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadTaskStatus(controller, taskIndex) |
| 784 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadTaskLineStatus(controller, taskIndex) |
| 785 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StopTask(controller, taskIndex) |
| 786 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Automation1 task command is unknown: {command}") |
| 786 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Automation1 task command is unknown: {command}") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteTaskFunction"]
 N0["L755 if"]
 M -->|포함| N0
 N1["L758 if"]
 N0 -->|포함| N1
 N2["L765 switch-expression"]
 N0 -->|포함| N2
 N3["L774 if"]
 M -->|포함| N3
 N4["L781 switch-expression"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteCommandFunction` · L789–802

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:789–802](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L789-L802)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CAutomation1Comm.ExecuteCommandFunction(Controller, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| controller | Controller | None | False /  |
| body | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:702–702](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L702-L702) | ExecuteCommandFunction | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 791 | SplitPipe | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitPipe(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1759 |
| 794 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 797 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(System.Collections.Generic.IReadOnlyList<string>, int, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1769 |
| 799 | ValidateTask | resolved | void Drilling.Common.Interface.CAutomation1Comm.ValidateTask(Controller, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1745 |
| 800 | controller.Runtime.Commands.Execute | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 791 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitPipe(body) |
| 791 | local-declaration | 지역 변수를 선언합니다: var fields = SplitPipe(body); |
| 791 | variable-initializer | 변수의 초기값을 지정합니다: fields = SplitPipe(body) |
| 792 | if | 조건에 따라 분기합니다: if (fields.Length < 3) |
| 794 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Automation1 direct command is invalid. Use AUTOMATION1:COMMAND&#124;task&#124;aeroscript.") |
| 794 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Automation1 direct command is invalid. Use AUTOMATION1:COMMAND&#124;task&#124;aeroscript."); |
| 797 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(fields, 1, DefaultTaskIndex, "TASK") |
| 797 | local-declaration | 지역 변수를 선언합니다: var taskIndex = ReadInt(fields, 1, DefaultTaskIndex, "TASK"); |
| 797 | variable-initializer | 변수의 초기값을 지정합니다: taskIndex = ReadInt(fields, 1, DefaultTaskIndex, "TASK") |
| 798 | local-declaration | 지역 변수를 선언합니다: var aeroScript = fields[2]; |
| 798 | variable-initializer | 변수의 초기값을 지정합니다: aeroScript = fields[2] |
| 799 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateTask(controller, taskIndex) |
| 800 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.Execute(aeroScript, taskIndex) |
| 801 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:COMMAND:{taskIndex}"; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteCommandFunction"]
 N0["L792 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UploadScript` · L804–815

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:804–815](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L804-L815)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CAutomation1Comm.UploadScript(Controller, System.Collections.Generic.IReadOnlyList<string>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| controller | Controller | None | False /  |
| fields | System.Collections.Generic.IReadOnlyList<string> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:742–742](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L742-L742) | UploadScript | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 808 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 813 | controller.Files.Upload | unresolved | None |
| 814 | Sanitize | resolved | string Drilling.Common.Interface.CAutomation1Comm.Sanitize(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1803 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 806 | if | 조건에 따라 분기합니다: if (fields.Count < 4) |
| 808 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Automation1 script upload command is invalid. Use AUTOMATION1:SCRIPT&#124;UPLOAD&#124;localPath&#124;controllerFile.") |
| 808 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Automation1 script upload command is invalid. Use AUTOMATION1:SCRIPT&#124;UPLOAD&#124;localPath&#124;controllerFile."); |
| 811 | local-declaration | 지역 변수를 선언합니다: var localPath = fields[2]; |
| 811 | variable-initializer | 변수의 초기값을 지정합니다: localPath = fields[2] |
| 812 | local-declaration | 지역 변수를 선언합니다: var controllerFile = fields[3]; |
| 812 | variable-initializer | 변수의 초기값을 지정합니다: controllerFile = fields[3] |
| 813 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Files.Upload(localPath, controllerFile) |
| 814 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(controllerFile) |
| 814 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:SCRIPT:UPLOAD:{Sanitize(controllerFile)}"; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UploadScript"]
 N0["L806 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunControllerScript` · L817–838

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:817–838](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L817-L838)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CAutomation1Comm.RunControllerScript(Controller, System.Collections.Generic.IReadOnlyList<string>, bool) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| controller | Controller | None | False /  |
| fields | System.Collections.Generic.IReadOnlyList<string> | None | False /  |
| requireIdle | bool | None | True / false |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:743–743](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L743-L743) | RunControllerScript | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:744–744](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L744-L744) | RunControllerScript | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 821 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 824 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(System.Collections.Generic.IReadOnlyList<string>, int, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1769 |
| 826 | ValidateTask | resolved | void Drilling.Common.Interface.CAutomation1Comm.ValidateTask(Controller, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1745 |
| 827 | controller.Compiler.CompileControllerFile | unresolved | None |
| 830 | ReadTaskStatus | resolved | string Drilling.Common.Interface.CAutomation1Comm.ReadTaskStatus(Controller, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1255 |
| 831 | status.Split | resolved | string[] string.Split(char, System.StringSplitOptions) |
| 832 | state.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 832 | state.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 833 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 836 | controller.Runtime.Tasks[taskIndex].Program.Run | unresolved | None |
| 837 | ReadTaskStatus | resolved | string Drilling.Common.Interface.CAutomation1Comm.ReadTaskStatus(Controller, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1255 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 819 | if | 조건에 따라 분기합니다: if (fields.Count < 4) |
| 821 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Automation1 script run command is invalid. Use AUTOMATION1:SCRIPT&#124;RUN&#124;task&#124;controllerFile.") |
| 821 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Automation1 script run command is invalid. Use AUTOMATION1:SCRIPT&#124;RUN&#124;task&#124;controllerFile."); |
| 824 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(fields, 2, DefaultTaskIndex, "TASK") |
| 824 | local-declaration | 지역 변수를 선언합니다: var taskIndex = ReadInt(fields, 2, DefaultTaskIndex, "TASK"); |
| 824 | variable-initializer | 변수의 초기값을 지정합니다: taskIndex = ReadInt(fields, 2, DefaultTaskIndex, "TASK") |
| 825 | local-declaration | 지역 변수를 선언합니다: var controllerFile = fields[3]; |
| 825 | variable-initializer | 변수의 초기값을 지정합니다: controllerFile = fields[3] |
| 826 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateTask(controller, taskIndex) |
| 827 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Compiler.CompileControllerFile(controllerFile, compileWithDebugInformation: true) |
| 827 | local-declaration | 지역 변수를 선언합니다: var compiled = controller.Compiler.CompileControllerFile(controllerFile, compileWithDebugInformation: true); |
| 827 | variable-initializer | 변수의 초기값을 지정합니다: compiled = controller.Compiler.CompileControllerFile(controllerFile, compileWithDebugInformation: true) |
| 828 | if | 조건에 따라 분기합니다: if (requireIdle) |
| 830 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadTaskStatus(controller, taskIndex) |
| 830 | local-declaration | 지역 변수를 선언합니다: var status = ReadTaskStatus(controller, taskIndex); |
| 830 | variable-initializer | 변수의 초기값을 지정합니다: status = ReadTaskStatus(controller, taskIndex) |
| 831 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: status.Split(':') |
| 831 | local-declaration | 지역 변수를 선언합니다: var state = status.Split(':')[3]; |
| 831 | variable-initializer | 변수의 초기값을 지정합니다: state = status.Split(':')[3] |
| 832 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Equals("Idle", StringComparison.OrdinalIgnoreCase) |
| 832 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Equals("ProgramComplete", StringComparison.OrdinalIgnoreCase) |
| 832 | if | 조건에 따라 분기합니다: if (!state.Equals("Idle", StringComparison.OrdinalIgnoreCase) && !state.Equals("ProgramComplete", StringComparison.OrdinalIgnoreCase)) |
| 833 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Task {taskIndex} is not idle: {state}") |
| 833 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Task {taskIndex} is not idle: {state}"); |
| 836 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Tasks[taskIndex].Program.Run(compiled) |
| 837 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadTaskStatus(controller, taskIndex) |
| 837 | return | 호출자에게 값 또는 제어를 반환합니다: return ReadTaskStatus(controller, taskIndex); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunControllerScript"]
 N0["L819 if"]
 M -->|포함| N0
 N1["L828 if"]
 M -->|포함| N1
 N2["L832 if"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunLocalScript` · L840–855

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:840–855](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L840-L855)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CAutomation1Comm.RunLocalScript(Controller, System.Collections.Generic.IReadOnlyList<string>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| controller | Controller | None | False /  |
| fields | System.Collections.Generic.IReadOnlyList<string> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:745–745](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L745-L745) | RunLocalScript | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 844 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 847 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(System.Collections.Generic.IReadOnlyList<string>, int, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1769 |
| 850 | ValidateTask | resolved | void Drilling.Common.Interface.CAutomation1Comm.ValidateTask(Controller, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1745 |
| 851 | controller.Files.Upload | unresolved | None |
| 852 | controller.Compiler.CompileControllerFile | unresolved | None |
| 853 | controller.Runtime.Tasks[taskIndex].Program.Run | unresolved | None |
| 854 | ReadTaskStatus | resolved | string Drilling.Common.Interface.CAutomation1Comm.ReadTaskStatus(Controller, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1255 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 842 | if | 조건에 따라 분기합니다: if (fields.Count < 5) |
| 844 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Automation1 local script run command is invalid. Use AUTOMATION1:SCRIPT&#124;RUN_LOCAL&#124;task&#124;localPath&#124;controllerFile.") |
| 844 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Automation1 local script run command is invalid. Use AUTOMATION1:SCRIPT&#124;RUN_LOCAL&#124;task&#124;localPath&#124;controllerFile."); |
| 847 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(fields, 2, DefaultTaskIndex, "TASK") |
| 847 | local-declaration | 지역 변수를 선언합니다: var taskIndex = ReadInt(fields, 2, DefaultTaskIndex, "TASK"); |
| 847 | variable-initializer | 변수의 초기값을 지정합니다: taskIndex = ReadInt(fields, 2, DefaultTaskIndex, "TASK") |
| 848 | local-declaration | 지역 변수를 선언합니다: var localPath = fields[3]; |
| 848 | variable-initializer | 변수의 초기값을 지정합니다: localPath = fields[3] |
| 849 | local-declaration | 지역 변수를 선언합니다: var controllerFile = fields[4]; |
| 849 | variable-initializer | 변수의 초기값을 지정합니다: controllerFile = fields[4] |
| 850 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateTask(controller, taskIndex) |
| 851 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Files.Upload(localPath, controllerFile) |
| 852 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Compiler.CompileControllerFile(controllerFile, compileWithDebugInformation: true) |
| 852 | local-declaration | 지역 변수를 선언합니다: var compiled = controller.Compiler.CompileControllerFile(controllerFile, compileWithDebugInformation: true); |
| 852 | variable-initializer | 변수의 초기값을 지정합니다: compiled = controller.Compiler.CompileControllerFile(controllerFile, compileWithDebugInformation: true) |
| 853 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Tasks[taskIndex].Program.Run(compiled) |
| 854 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadTaskStatus(controller, taskIndex) |
| 854 | return | 호출자에게 값 또는 제어를 반환합니다: return ReadTaskStatus(controller, taskIndex); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunLocalScript"]
 N0["L842 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunBufferedScript` · L857–871

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:857–871](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L857-L871)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CAutomation1Comm.RunBufferedScript(Controller, System.Collections.Generic.IReadOnlyList<string>, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| controller | Controller | None | False /  |
| fields | System.Collections.Generic.IReadOnlyList<string> | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:746–746](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L746-L746) | RunBufferedScript | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 861 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 864 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(System.Collections.Generic.IReadOnlyList<string>, int, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1769 |
| 866 | Math.Max | resolved | int System.Math.Max(int, int) |
| 866 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(System.Collections.Generic.IReadOnlyList<string>, int, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1769 |
| 867 | Math.Max | resolved | int System.Math.Max(int, int) |
| 867 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(System.Collections.Generic.IReadOnlyList<string>, int, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1769 |
| 868 | Math.Max | resolved | int System.Math.Max(int, int) |
| 868 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(System.Collections.Generic.IReadOnlyList<string>, int, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1769 |
| 869 | ValidateTask | resolved | void Drilling.Common.Interface.CAutomation1Comm.ValidateTask(Controller, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1745 |
| 870 | RunBufferedControllerFiles | resolved | string Drilling.Common.Interface.CAutomation1Comm.RunBufferedControllerFiles(Controller, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunRequest>, int, int, int, System.Threading.CancellationToken) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:901 |
| 870 | new CBufferedRunRequest | resolved | Drilling.Common.Interface.CAutomation1Comm.CBufferedRunRequest.CBufferedRunRequest(int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1835 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 859 | if | 조건에 따라 분기합니다: if (fields.Count < 7) |
| 861 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Automation1 buffered run command is invalid. Use AUTOMATION1:SCRIPT&#124;BUFFERED_RUN&#124;task&#124;controllerFile&#124;queueSize&#124;linesPerCommand&#124;timeoutMs.") |
| 861 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Automation1 buffered run command is invalid. Use AUTOMATION1:SCRIPT&#124;BUFFERED_RUN&#124;task&#124;controllerFile&#124;queueSize&#124;linesPerCommand&#124;timeoutMs."); |
| 864 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(fields, 2, DefaultTaskIndex, "TASK") |
| 864 | local-declaration | 지역 변수를 선언합니다: var taskIndex = ReadInt(fields, 2, DefaultTaskIndex, "TASK"); |
| 864 | variable-initializer | 변수의 초기값을 지정합니다: taskIndex = ReadInt(fields, 2, DefaultTaskIndex, "TASK") |
| 865 | local-declaration | 지역 변수를 선언합니다: var controllerFile = fields[3]; |
| 865 | variable-initializer | 변수의 초기값을 지정합니다: controllerFile = fields[3] |
| 866 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, ReadInt(fields, 4, 100, "QUEUE_SIZE")) |
| 866 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(fields, 4, 100, "QUEUE_SIZE") |
| 866 | local-declaration | 지역 변수를 선언합니다: var queueSize = Math.Max(1, ReadInt(fields, 4, 100, "QUEUE_SIZE")); |
| 866 | variable-initializer | 변수의 초기값을 지정합니다: queueSize = Math.Max(1, ReadInt(fields, 4, 100, "QUEUE_SIZE")) |
| 867 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(2, ReadInt(fields, 5, 1000, "LINES_PER_COMMAND")) |
| 867 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(fields, 5, 1000, "LINES_PER_COMMAND") |
| 867 | local-declaration | 지역 변수를 선언합니다: var linesPerCommand = Math.Max(2, ReadInt(fields, 5, 1000, "LINES_PER_COMMAND")); |
| 867 | variable-initializer | 변수의 초기값을 지정합니다: linesPerCommand = Math.Max(2, ReadInt(fields, 5, 1000, "LINES_PER_COMMAND")) |
| 868 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, ReadInt(fields, 6, 600000, "TIMEOUT_MS")) |
| 868 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(fields, 6, 600000, "TIMEOUT_MS") |
| 868 | local-declaration | 지역 변수를 선언합니다: var timeoutMs = Math.Max(0, ReadInt(fields, 6, 600000, "TIMEOUT_MS")); |
| 868 | variable-initializer | 변수의 초기값을 지정합니다: timeoutMs = Math.Max(0, ReadInt(fields, 6, 600000, "TIMEOUT_MS")) |
| 869 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateTask(controller, taskIndex) |
| 870 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunBufferedControllerFiles(controller, [new CBufferedRunRequest(taskIndex, controllerFile)], queueSize, linesPerCommand, timeoutMs, cancellationToken) |
| 870 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CBufferedRunRequest(taskIndex, controllerFile) |
| 870 | return | 호출자에게 값 또는 제어를 반환합니다: return RunBufferedControllerFiles(controller, [new CBufferedRunRequest(taskIndex, controllerFile)], queueSize, linesPerCommand, timeoutMs, cancellationToken); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunBufferedScript"]
 N0["L859 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunBufferedScriptGroup` · L873–899

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:873–899](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L873-L899)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CAutomation1Comm.RunBufferedScriptGroup(Controller, System.Collections.Generic.IReadOnlyList<string>, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| controller | Controller | None | False /  |
| fields | System.Collections.Generic.IReadOnlyList<string> | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:747–747](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L747-L747) | RunBufferedScriptGroup | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 877 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 880 | Math.Max | resolved | int System.Math.Max(int, int) |
| 880 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(System.Collections.Generic.IReadOnlyList<string>, int, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1769 |
| 881 | Math.Max | resolved | int System.Math.Max(int, int) |
| 881 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(System.Collections.Generic.IReadOnlyList<string>, int, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1769 |
| 882 | Math.Max | resolved | int System.Math.Max(int, int) |
| 882 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(System.Collections.Generic.IReadOnlyList<string>, int, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1769 |
| 883 | new List<CBufferedRunRequest> | resolved | System.Collections.Generic.List<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunRequest>.List() |
| 884 | new HashSet<int> | resolved | System.Collections.Generic.HashSet<int>.HashSet() |
| 887 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(System.Collections.Generic.IReadOnlyList<string>, int, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1769 |
| 889 | taskIndexes.Add | resolved | bool System.Collections.Generic.HashSet<int>.Add(int) |
| 891 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 894 | ValidateTask | resolved | void Drilling.Common.Interface.CAutomation1Comm.ValidateTask(Controller, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1745 |
| 895 | requests.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunRequest>.Add(Drilling.Common.Interface.CAutomation1Comm.CBufferedRunRequest) |
| 895 | new CBufferedRunRequest | resolved | Drilling.Common.Interface.CAutomation1Comm.CBufferedRunRequest.CBufferedRunRequest(int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1835 |
| 898 | RunBufferedControllerFiles | resolved | string Drilling.Common.Interface.CAutomation1Comm.RunBufferedControllerFiles(Controller, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunRequest>, int, int, int, System.Threading.CancellationToken) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:901 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 875 | if | 조건에 따라 분기합니다: if (fields.Count < 7 &#124;&#124; (fields.Count - 5) % 2 != 0) |
| 877 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Automation1 buffered run group command is invalid. Use AUTOMATION1:SCRIPT&#124;BUFFERED_RUN_GROUP&#124;queueSize&#124;linesPerCommand&#124;timeoutMs&#124;task&#124;controllerFile...") |
| 877 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Automation1 buffered run group command is invalid. Use AUTOMATION1:SCRIPT&#124;BUFFERED_RUN_GROUP&#124;queueSize&#124;linesPerCommand&#124;timeoutMs&#124;task&#124;controllerFile..."); |
| 880 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, ReadInt(fields, 2, 100, "QUEUE_SIZE")) |
| 880 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(fields, 2, 100, "QUEUE_SIZE") |
| 880 | local-declaration | 지역 변수를 선언합니다: var queueSize = Math.Max(1, ReadInt(fields, 2, 100, "QUEUE_SIZE")); |
| 880 | variable-initializer | 변수의 초기값을 지정합니다: queueSize = Math.Max(1, ReadInt(fields, 2, 100, "QUEUE_SIZE")) |
| 881 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(2, ReadInt(fields, 3, 1000, "LINES_PER_COMMAND")) |
| 881 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(fields, 3, 1000, "LINES_PER_COMMAND") |
| 881 | local-declaration | 지역 변수를 선언합니다: var linesPerCommand = Math.Max(2, ReadInt(fields, 3, 1000, "LINES_PER_COMMAND")); |
| 881 | variable-initializer | 변수의 초기값을 지정합니다: linesPerCommand = Math.Max(2, ReadInt(fields, 3, 1000, "LINES_PER_COMMAND")) |
| 882 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, ReadInt(fields, 4, 600000, "TIMEOUT_MS")) |
| 882 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(fields, 4, 600000, "TIMEOUT_MS") |
| 882 | local-declaration | 지역 변수를 선언합니다: var timeoutMs = Math.Max(0, ReadInt(fields, 4, 600000, "TIMEOUT_MS")); |
| 882 | variable-initializer | 변수의 초기값을 지정합니다: timeoutMs = Math.Max(0, ReadInt(fields, 4, 600000, "TIMEOUT_MS")) |
| 883 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<CBufferedRunRequest>() |
| 883 | local-declaration | 지역 변수를 선언합니다: var requests = new List<CBufferedRunRequest>(); |
| 883 | variable-initializer | 변수의 초기값을 지정합니다: requests = new List<CBufferedRunRequest>() |
| 884 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<int>() |
| 884 | local-declaration | 지역 변수를 선언합니다: var taskIndexes = new HashSet<int>(); |
| 884 | variable-initializer | 변수의 초기값을 지정합니다: taskIndexes = new HashSet<int>() |
| 885 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: index += 2 |
| 885 | variable-initializer | 변수의 초기값을 지정합니다: index = 5 |
| 885 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 5; index + 1 < fields.Count; index += 2) |
| 887 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(fields, index, DefaultTaskIndex, "TASK") |
| 887 | local-declaration | 지역 변수를 선언합니다: var taskIndex = ReadInt(fields, index, DefaultTaskIndex, "TASK"); |
| 887 | variable-initializer | 변수의 초기값을 지정합니다: taskIndex = ReadInt(fields, index, DefaultTaskIndex, "TASK") |
| 888 | local-declaration | 지역 변수를 선언합니다: var controllerFile = fields[index + 1]; |
| 888 | variable-initializer | 변수의 초기값을 지정합니다: controllerFile = fields[index + 1] |
| 889 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: taskIndexes.Add(taskIndex) |
| 889 | if | 조건에 따라 분기합니다: if (!taskIndexes.Add(taskIndex)) |
| 891 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Automation1 buffered run group has duplicated task: {taskIndex}") |
| 891 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Automation1 buffered run group has duplicated task: {taskIndex}"); |
| 894 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateTask(controller, taskIndex) |
| 895 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requests.Add(new CBufferedRunRequest(taskIndex, controllerFile)) |
| 895 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CBufferedRunRequest(taskIndex, controllerFile) |
| 898 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunBufferedControllerFiles(controller, requests, queueSize, linesPerCommand, timeoutMs, cancellationToken) |
| 898 | return | 호출자에게 값 또는 제어를 반환합니다: return RunBufferedControllerFiles(controller, requests, queueSize, linesPerCommand, timeoutMs, cancellationToken); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunBufferedScriptGroup"]
 N0["L875 if"]
 M -->|포함| N0
 N1["L885 for"]
 M -->|포함| N1
 N2["L889 if"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunBufferedControllerFiles` · L901–953

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:901–953](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L901-L953)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CAutomation1Comm.RunBufferedControllerFiles(Controller, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunRequest>, int, int, int, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| controller | Controller | None | False /  |
| requests | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunRequest> | None | False /  |
| queueSize | int | None | False /  |
| linesPerCommand | int | None | False /  |
| timeoutMs | int | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:870–870](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L870-L870) | RunBufferedControllerFiles | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:898–898](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L898-L898) | RunBufferedControllerFiles | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 903 | new List<CBufferedRunQueue> | resolved | System.Collections.Generic.List<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue>.List() |
| 904 | new List<Exception> | resolved | System.Collections.Generic.List<System.Exception>.List() |
| 910 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 911 | controller.Runtime.Commands.BeginCommandQueue | unresolved | None |
| 912 | new CBufferedRunQueue | candidate | OverloadResolutionFailure |
| 913 | commandQueues.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue>.Add(Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue) |
| 920 | UpdateActiveBufferedRunTaskStates | resolved | void Drilling.Common.Interface.CAutomation1Comm.UpdateActiveBufferedRunTaskStates(Controller, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1085 |
| 923 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 924 | item.Queue.Commands.ExecuteFromControllerFile | unresolved | None |
| 927 | UpdateActiveBufferedRunTaskStates | resolved | void Drilling.Common.Interface.CAutomation1Comm.UpdateActiveBufferedRunTaskStates(Controller, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1085 |
| 928 | WaitForBufferedRunTasksComplete | resolved | void Drilling.Common.Interface.CAutomation1Comm.WaitForBufferedRunTasksComplete(Controller, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue>, int, System.Threading.CancellationToken) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:955 |
| 933 | StopBufferedRunTasks | resolved | void Drilling.Common.Interface.CAutomation1Comm.StopBufferedRunTasks(Controller, System.Collections.Generic.IEnumerable<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunRequest>, System.Collections.Generic.ICollection<System.Exception>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1176 |
| 933 | ReadBufferedRunRequests | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunRequest> Drilling.Common.Interface.CAutomation1Comm.ReadBufferedRunRequests(System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1074 |
| 937 | ReadCommandQueueCleanupTimeoutMs | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadCommandQueueCleanupTimeoutMs(System.Exception?, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1218 |
| 938 | EndBufferedCommandQueues | resolved | void Drilling.Common.Interface.CAutomation1Comm.EndBufferedCommandQueues(Controller, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue>, int, System.Collections.Generic.ICollection<System.Exception>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1196 |
| 943 | AddCleanupExceptions | resolved | void Drilling.Common.Interface.CAutomation1Comm.AddCleanupExceptions(System.Exception, System.Collections.Generic.IReadOnlyCollection<System.Exception>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1233 |
| 944 | ExceptionDispatchInfo.Capture(runException).Throw | resolved | void System.Runtime.ExceptionServices.ExceptionDispatchInfo.Throw() |
| 944 | ExceptionDispatchInfo.Capture | resolved | System.Runtime.ExceptionServices.ExceptionDispatchInfo System.Runtime.ExceptionServices.ExceptionDispatchInfo.Capture(System.Exception) |
| 949 | new AggregateException | resolved | System.AggregateException.AggregateException(string?, System.Collections.Generic.IEnumerable<System.Exception>) |
| 952 | string.Join | resolved | string string.Join(string?, params System.ReadOnlySpan<string?>) |
| 952 | requests.Count.ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 952 | queueSize.ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 952 | linesPerCommand.ToString | resolved | string int.ToString(System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 903 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<CBufferedRunQueue>() |
| 903 | local-declaration | 지역 변수를 선언합니다: var commandQueues = new List<CBufferedRunQueue>(); |
| 903 | variable-initializer | 변수의 초기값을 지정합니다: commandQueues = new List<CBufferedRunQueue>() |
| 904 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<Exception>() |
| 904 | local-declaration | 지역 변수를 선언합니다: var cleanupExceptions = new List<Exception>(); |
| 904 | variable-initializer | 변수의 초기값을 지정합니다: cleanupExceptions = new List<Exception>() |
| 905 | local-declaration | 지역 변수를 선언합니다: Exception? runException = null; |
| 905 | variable-initializer | 변수의 초기값을 지정합니다: runException = null |
| 906 | try | 예외 처리 범위입니다: try |
| 908 | foreach | 컬렉션 요소를 순회합니다: foreach (var request in requests) |
| 910 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 911 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.BeginCommandQueue(request.TaskIndex, queueSize, shouldBlockIfFull: false) |
| 911 | local-declaration | 지역 변수를 선언합니다: var commandQueue = controller.Runtime.Commands.BeginCommandQueue(request.TaskIndex, queueSize, shouldBlockIfFull: false); |
| 911 | variable-initializer | 변수의 초기값을 지정합니다: commandQueue = controller.Runtime.Commands.BeginCommandQueue(request.TaskIndex, queueSize, shouldBlockIfFull: false) |
| 912 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CBufferedRunQueue(request, commandQueue, 0) |
| 912 | local-declaration | 지역 변수를 선언합니다: var commandQueueEntry = new CBufferedRunQueue(request, commandQueue, 0); |
| 912 | variable-initializer | 변수의 초기값을 지정합니다: commandQueueEntry = new CBufferedRunQueue(request, commandQueue, 0) |
| 913 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: commandQueues.Add(commandQueueEntry) |
| 914 | assignment | 값을 대상에 대입합니다: commandQueues[^1] = commandQueueEntry with { InitialNumberOfTimesEmptied = commandQueue.Status.NumberOfTimesEmptied } |
| 916 | assignment | 값을 대상에 대입합니다: InitialNumberOfTimesEmptied = commandQueue.Status.NumberOfTimesEmptied |
| 920 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateActiveBufferedRunTaskStates(controller, commandQueues) |
| 921 | foreach | 컬렉션 요소를 순회합니다: foreach (var item in commandQueues) |
| 923 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 924 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Queue.Commands.ExecuteFromControllerFile(item.Request.ControllerFile, linesPerCommand) |
| 927 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateActiveBufferedRunTaskStates(controller, commandQueues) |
| 928 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WaitForBufferedRunTasksComplete(controller, commandQueues, timeoutMs, cancellationToken) |
| 930 | catch | 지정 예외를 처리합니다: catch (Exception ex) |
| 932 | assignment | 값을 대상에 대입합니다: runException = ex |
| 933 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StopBufferedRunTasks(controller, ReadBufferedRunRequests(commandQueues), cleanupExceptions) |
| 933 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadBufferedRunRequests(commandQueues) |
| 935 | finally | 종료 정리 구간입니다: finally |
| 937 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadCommandQueueCleanupTimeoutMs(runException, timeoutMs) |
| 937 | local-declaration | 지역 변수를 선언합니다: var cleanupTimeoutMs = ReadCommandQueueCleanupTimeoutMs(runException, timeoutMs); |
| 937 | variable-initializer | 변수의 초기값을 지정합니다: cleanupTimeoutMs = ReadCommandQueueCleanupTimeoutMs(runException, timeoutMs) |
| 938 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EndBufferedCommandQueues(controller, commandQueues, cleanupTimeoutMs, cleanupExceptions) |
| 941 | if | 조건에 따라 분기합니다: if (runException is not null) |
| 943 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddCleanupExceptions(runException, cleanupExceptions) |
| 944 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExceptionDispatchInfo.Capture(runException).Throw() |
| 944 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExceptionDispatchInfo.Capture(runException) |
| 947 | if | 조건에 따라 분기합니다: if (cleanupExceptions.Count > 0) |
| 949 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new AggregateException("Automation1 buffered run cleanup failed.", cleanupExceptions) |
| 949 | throw | 예외를 발생/전달합니다: throw new AggregateException("Automation1 buffered run cleanup failed.", cleanupExceptions); |
| 952 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(":", "OK", "SCRIPT", "BUFFERED_RUN", requests.Count.ToString(CultureInfo.InvariantCulture), queueSize.ToString(CultureInfo.InvariantCulture), linesPerCommand.ToString(CultureInfo.InvariantCulture)) |
| 952 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requests.Count.ToString(CultureInfo.InvariantCulture) |
| 952 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: queueSize.ToString(CultureInfo.InvariantCulture) |
| 952 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: linesPerCommand.ToString(CultureInfo.InvariantCulture) |
| 952 | return | 호출자에게 값 또는 제어를 반환합니다: return string.Join(":", "OK", "SCRIPT", "BUFFERED_RUN", requests.Count.ToString(CultureInfo.InvariantCulture), queueSize.ToString(CultureInfo.InvariantCulture), linesPerCommand.ToString(CultureInfo.InvariantCulture)); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunBufferedControllerFiles"]
 N0["L906 try"]
 M -->|포함| N0
 N1["L908 foreach"]
 N0 -->|포함| N1
 N2["L921 foreach"]
 N0 -->|포함| N2
 N3["L930 catch"]
 N0 -->|포함| N3
 N4["L935 finally"]
 N0 -->|포함| N4
 N5["L941 if"]
 M -->|포함| N5
 N6["L947 if"]
 M -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `WaitForBufferedRunTasksComplete` · L955–979

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:955–979](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L955-L979)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CAutomation1Comm.WaitForBufferedRunTasksComplete(Controller, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue>, int, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| controller | Controller | None | False /  |
| commandQueues | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue> | None | False /  |
| timeoutMs | int | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:928–928](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L928-L928) | WaitForBufferedRunTasksComplete | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 957 | commandQueues.ToArray | resolved | Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue[] System.Collections.Generic.IEnumerable<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue>.ToArray<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue>() |
| 961 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 963 | ReadBufferedRunTaskStates(controller, queueList).Select(state => state with { FeedComplete = true }).ToArray | resolved | Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState[] System.Collections.Generic.IEnumerable<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState>.ToArray<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState>() |
| 963 | ReadBufferedRunTaskStates(controller, queueList).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState>.Select<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState, Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState>(System.Func<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState, Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState>) |
| 963 | ReadBufferedRunTaskStates | resolved | Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState[] Drilling.Common.Interface.CAutomation1Comm.ReadBufferedRunTaskStates(Controller, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1000 |
| 964 | SetActiveBufferedRunTaskStates | resolved | void Drilling.Common.Interface.CAutomation1Comm.SetActiveBufferedRunTaskStates(System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1096 |
| 965 | FindBufferedRunErrorState | resolved | Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState? Drilling.Common.Interface.CAutomation1Comm.FindBufferedRunErrorState(System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1011 |
| 968 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 971 | AreBufferedRunQueuesComplete | resolved | bool Drilling.Common.Interface.CAutomation1Comm.AreBufferedRunQueuesComplete(System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1024 |
| 976 | ThrowIfBufferedRunTimeout | resolved | void Drilling.Common.Interface.CAutomation1Comm.ThrowIfBufferedRunTimeout(long, int, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1037 |
| 977 | WaitBufferedRunPollInterval | resolved | void Drilling.Common.Interface.CAutomation1Comm.WaitBufferedRunPollInterval(long, int, System.Threading.CancellationToken) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1051 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 957 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: commandQueues.ToArray() |
| 957 | local-declaration | 지역 변수를 선언합니다: var queueList = commandQueues.ToArray(); |
| 957 | variable-initializer | 변수의 초기값을 지정합니다: queueList = commandQueues.ToArray() |
| 958 | local-declaration | 지역 변수를 선언합니다: var startedAt = Environment.TickCount64; |
| 958 | variable-initializer | 변수의 초기값을 지정합니다: startedAt = Environment.TickCount64 |
| 959 | while | 조건을 먼저 확인하며 반복합니다: while (true) |
| 961 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 963 | assignment | 값을 대상에 대입합니다: FeedComplete = true |
| 963 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadBufferedRunTaskStates(controller, queueList).Select(state => state with { FeedComplete = true }).ToArray() |
| 963 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadBufferedRunTaskStates(controller, queueList).Select(state => state with { FeedComplete = true }) |
| 963 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadBufferedRunTaskStates(controller, queueList) |
| 963 | local-declaration | 지역 변수를 선언합니다: var states = ReadBufferedRunTaskStates(controller, queueList).Select(state => state with { FeedComplete = true }).ToArray(); |
| 963 | variable-initializer | 변수의 초기값을 지정합니다: states = ReadBufferedRunTaskStates(controller, queueList).Select(state => state with { FeedComplete = true }).ToArray() |
| 964 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetActiveBufferedRunTaskStates(states) |
| 965 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FindBufferedRunErrorState(states) |
| 965 | local-declaration | 지역 변수를 선언합니다: var errorState = FindBufferedRunErrorState(states); |
| 965 | variable-initializer | 변수의 초기값을 지정합니다: errorState = FindBufferedRunErrorState(states) |
| 966 | if | 조건에 따라 분기합니다: if (errorState is not null) |
| 968 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Automation1 buffered run task error. Task={errorState.TaskIndex}, Error={errorState.Error}") |
| 968 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Automation1 buffered run task error. Task={errorState.TaskIndex}, Error={errorState.Error}"); |
| 971 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AreBufferedRunQueuesComplete(states) |
| 971 | if | 조건에 따라 분기합니다: if (AreBufferedRunQueuesComplete(states)) |
| 973 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 976 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ThrowIfBufferedRunTimeout(startedAt, timeoutMs, states) |
| 977 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WaitBufferedRunPollInterval(startedAt, timeoutMs, cancellationToken) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["WaitForBufferedRunTasksComplete"]
 N0["L959 while"]
 M -->|포함| N0
 N1["L966 if"]
 N0 -->|포함| N1
 N2["L971 if"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadBufferedRunTaskState` · L981–998

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:981–998](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L981-L998)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState Drilling.Common.Interface.CAutomation1Comm.ReadBufferedRunTaskState(Controller, Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| controller | Controller | None | False /  |
| commandQueue | Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1005–1005](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1005-L1005) | ReadBufferedRunTaskState | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1090–1090](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1090-L1090) | ReadBufferedRunTaskState | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 984 | ValidateTask | resolved | void Drilling.Common.Interface.CAutomation1Comm.ValidateTask(Controller, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1745 |
| 987 | new CBufferedRunTaskState | candidate | OverloadResolutionFailure |
| 996 | .ToString | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 983 | local-declaration | 지역 변수를 선언합니다: var request = commandQueue.Request; |
| 983 | variable-initializer | 변수의 초기값을 지정합니다: request = commandQueue.Request |
| 984 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateTask(controller, request.TaskIndex) |
| 985 | local-declaration | 지역 변수를 선언합니다: var taskStatus = controller.Runtime.Tasks[request.TaskIndex].Status; |
| 985 | variable-initializer | 변수의 초기값을 지정합니다: taskStatus = controller.Runtime.Tasks[request.TaskIndex].Status |
| 986 | local-declaration | 지역 변수를 선언합니다: var queueStatus = commandQueue.Queue.Status; |
| 986 | variable-initializer | 변수의 초기값을 지정합니다: queueStatus = commandQueue.Queue.Status |
| 987 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CBufferedRunTaskState( request.TaskIndex, request.ControllerFile, taskStatus.TaskState, queueStatus.NumberOfTimesEmptied, commandQueue.InitialNumberOfTimesEmptied, queueStatus.NumberOfExecutedCommands, queueStatus.Nu… |
| 987 | return | 호출자에게 값 또는 제어를 반환합니다: return new CBufferedRunTaskState( request.TaskIndex, request.ControllerFile, taskStatus.TaskState, queueStatus.NumberOfTimesEmptied, commandQueue.InitialNumberOfTimesEmptied, queueStatus.NumberOfExecutedCommands, queueStatus.Numbe |
| 996 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadBufferedRunTaskStates` · L1000–1009

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1000–1009](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1000-L1009)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState[] Drilling.Common.Interface.CAutomation1Comm.ReadBufferedRunTaskStates(Controller, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState[] |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| controller | Controller | None | False /  |
| commandQueues | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:963–963](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L963-L963) | ReadBufferedRunTaskStates | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1005 | ReadBufferedRunTaskState | resolved | Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState Drilling.Common.Interface.CAutomation1Comm.ReadBufferedRunTaskState(Controller, Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:981 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1002 | local-declaration | 지역 변수를 선언합니다: var states = new CBufferedRunTaskState[commandQueues.Count]; |
| 1002 | variable-initializer | 변수의 초기값을 지정합니다: states = new CBufferedRunTaskState[commandQueues.Count] |
| 1003 | variable-initializer | 변수의 초기값을 지정합니다: index = 0 |
| 1003 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 0; index < commandQueues.Count; index++) |
| 1005 | assignment | 값을 대상에 대입합니다: states[index] = ReadBufferedRunTaskState(controller, commandQueues[index]) |
| 1005 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadBufferedRunTaskState(controller, commandQueues[index]) |
| 1008 | return | 호출자에게 값 또는 제어를 반환합니다: return states; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadBufferedRunTaskStates"]
 N0["L1003 for"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FindBufferedRunErrorState` · L1011–1022

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1011–1022](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1011-L1022)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState? Drilling.Common.Interface.CAutomation1Comm.FindBufferedRunErrorState(System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState? |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| states | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:965–965](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L965-L965) | FindBufferedRunErrorState | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1013 | foreach | 컬렉션 요소를 순회합니다: foreach (var state in states) |
| 1015 | if | 조건에 따라 분기합니다: if (state.State == TaskState.Error) |
| 1017 | return | 호출자에게 값 또는 제어를 반환합니다: return state; |
| 1021 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FindBufferedRunErrorState"]
 N0["L1013 foreach"]
 M -->|포함| N0
 N1["L1015 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AreBufferedRunQueuesComplete` · L1024–1035

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1024–1035](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1024-L1035)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CAutomation1Comm.AreBufferedRunQueuesComplete(System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| states | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:971–971](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L971-L971) | AreBufferedRunQueuesComplete | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1028 | IsBufferedRunQueueComplete | resolved | bool Drilling.Common.Interface.CAutomation1Comm.IsBufferedRunQueueComplete(Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1154 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1026 | foreach | 컬렉션 요소를 순회합니다: foreach (var state in states) |
| 1028 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsBufferedRunQueueComplete(state) |
| 1028 | if | 조건에 따라 분기합니다: if (!IsBufferedRunQueueComplete(state)) |
| 1030 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1034 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AreBufferedRunQueuesComplete"]
 N0["L1026 foreach"]
 M -->|포함| N0
 N1["L1028 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ThrowIfBufferedRunTimeout` · L1037–1049

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1037–1049](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1037-L1049)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CAutomation1Comm.ThrowIfBufferedRunTimeout(long, int, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| startedAt | long | None | False /  |
| timeoutMs | int | None | False /  |
| states | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:976–976](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L976-L976) | ThrowIfBufferedRunTimeout | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1047 | new TimeoutException | resolved | System.TimeoutException.TimeoutException(string?) |
| 1047 | FormatBufferedRunTaskStates | resolved | string Drilling.Common.Interface.CAutomation1Comm.FormatBufferedRunTaskStates(System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1165 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1039 | if | 조건에 따라 분기합니다: if (timeoutMs <= 0) |
| 1041 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1044 | local-declaration | 지역 변수를 선언합니다: var elapsedMs = Environment.TickCount64 - startedAt; |
| 1044 | variable-initializer | 변수의 초기값을 지정합니다: elapsedMs = Environment.TickCount64 - startedAt |
| 1045 | if | 조건에 따라 분기합니다: if (elapsedMs >= timeoutMs) |
| 1047 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TimeoutException($"Automation1 buffered run task queue drain timeout. TimeoutMs={timeoutMs}, States={FormatBufferedRunTaskStates(states)}") |
| 1047 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatBufferedRunTaskStates(states) |
| 1047 | throw | 예외를 발생/전달합니다: throw new TimeoutException($"Automation1 buffered run task queue drain timeout. TimeoutMs={timeoutMs}, States={FormatBufferedRunTaskStates(states)}"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ThrowIfBufferedRunTimeout"]
 N0["L1039 if"]
 M -->|포함| N0
 N1["L1045 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `WaitBufferedRunPollInterval` · L1051–1072

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1051–1072](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1051-L1072)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CAutomation1Comm.WaitBufferedRunPollInterval(long, int, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| startedAt | long | None | False /  |
| timeoutMs | int | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:977–977](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L977-L977) | WaitBufferedRunPollInterval | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1063 | Math.Min | resolved | long System.Math.Min(long, long) |
| 1071 | cancellationToken.WaitHandle.WaitOne | resolved · 동적 구현 선택 가능 | bool System.Threading.WaitHandle.WaitOne(int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1053 | local-declaration | 지역 변수를 선언합니다: var waitMs = CommandQueuePollIntervalMs; |
| 1053 | variable-initializer | 변수의 초기값을 지정합니다: waitMs = CommandQueuePollIntervalMs |
| 1054 | if | 조건에 따라 분기합니다: if (timeoutMs > 0) |
| 1056 | local-declaration | 지역 변수를 선언합니다: var elapsedMs = Environment.TickCount64 - startedAt; |
| 1056 | variable-initializer | 변수의 초기값을 지정합니다: elapsedMs = Environment.TickCount64 - startedAt |
| 1057 | local-declaration | 지역 변수를 선언합니다: var remainingMs = timeoutMs - elapsedMs; |
| 1057 | variable-initializer | 변수의 초기값을 지정합니다: remainingMs = timeoutMs - elapsedMs |
| 1058 | if | 조건에 따라 분기합니다: if (remainingMs <= 0) |
| 1060 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1063 | assignment | 값을 대상에 대입합니다: waitMs = (int)Math.Min(waitMs, remainingMs) |
| 1063 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(waitMs, remainingMs) |
| 1066 | if | 조건에 따라 분기합니다: if (waitMs <= 0) |
| 1068 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1071 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.WaitHandle.WaitOne(waitMs) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["WaitBufferedRunPollInterval"]
 N0["L1054 if"]
 M -->|포함| N0
 N1["L1058 if"]
 N0 -->|포함| N1
 N2["L1066 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadBufferedRunRequests` · L1074–1083

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1074–1083](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1074-L1083)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunRequest> Drilling.Common.Interface.CAutomation1Comm.ReadBufferedRunRequests(System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunRequest> |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| commandQueues | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:933–933](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L933-L933) | ReadBufferedRunRequests | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1076 | new List<CBufferedRunRequest> | resolved | System.Collections.Generic.List<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunRequest>.List(int) |
| 1079 | requests.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunRequest>.Add(Drilling.Common.Interface.CAutomation1Comm.CBufferedRunRequest) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1076 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<CBufferedRunRequest>(commandQueues.Count) |
| 1076 | local-declaration | 지역 변수를 선언합니다: var requests = new List<CBufferedRunRequest>(commandQueues.Count); |
| 1076 | variable-initializer | 변수의 초기값을 지정합니다: requests = new List<CBufferedRunRequest>(commandQueues.Count) |
| 1077 | foreach | 컬렉션 요소를 순회합니다: foreach (var item in commandQueues) |
| 1079 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requests.Add(item.Request) |
| 1082 | return | 호출자에게 값 또는 제어를 반환합니다: return requests; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadBufferedRunRequests"]
 N0["L1077 foreach"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateActiveBufferedRunTaskStates` · L1085–1094

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1085–1094](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1085-L1094)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CAutomation1Comm.UpdateActiveBufferedRunTaskStates(Controller, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue>) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| controller | Controller | None | False /  |
| commandQueues | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:920–920](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L920-L920) | UpdateActiveBufferedRunTaskStates | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:927–927](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L927-L927) | UpdateActiveBufferedRunTaskStates | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1090 | ReadBufferedRunTaskState | resolved | Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState Drilling.Common.Interface.CAutomation1Comm.ReadBufferedRunTaskState(Controller, Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:981 |
| 1093 | SetActiveBufferedRunTaskStates | resolved | void Drilling.Common.Interface.CAutomation1Comm.SetActiveBufferedRunTaskStates(System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1096 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1087 | local-declaration | 지역 변수를 선언합니다: var states = new CBufferedRunTaskState[commandQueues.Count]; |
| 1087 | variable-initializer | 변수의 초기값을 지정합니다: states = new CBufferedRunTaskState[commandQueues.Count] |
| 1088 | variable-initializer | 변수의 초기값을 지정합니다: index = 0 |
| 1088 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 0; index < commandQueues.Count; index++) |
| 1090 | assignment | 값을 대상에 대입합니다: states[index] = ReadBufferedRunTaskState(controller, commandQueues[index]) |
| 1090 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadBufferedRunTaskState(controller, commandQueues[index]) |
| 1093 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetActiveBufferedRunTaskStates(states) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateActiveBufferedRunTaskStates"]
 N0["L1088 for"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetActiveBufferedRunTaskStates` · L1096–1111

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1096–1111](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1096-L1111)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CAutomation1Comm.SetActiveBufferedRunTaskStates(System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState>) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| states | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:964–964](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L964-L964) | SetActiveBufferedRunTaskStates | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1093–1093](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1093-L1093) | SetActiveBufferedRunTaskStates | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1098 | new Dictionary<int, CBufferedRunTaskState> | resolved | System.Collections.Generic.Dictionary<int, Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState>.Dictionary() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1098 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int, CBufferedRunTaskState>() |
| 1098 | local-declaration | 지역 변수를 선언합니다: var nextStates = new Dictionary<int, CBufferedRunTaskState>(); |
| 1098 | variable-initializer | 변수의 초기값을 지정합니다: nextStates = new Dictionary<int, CBufferedRunTaskState>() |
| 1099 | foreach | 컬렉션 요소를 순회합니다: foreach (var state in states) |
| 1101 | assignment | 값을 대상에 대입합니다: nextStates[state.TaskIndex] = state |
| 1104 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_activeBufferedRunLock) |
| 1106 | if | 조건에 따라 분기합니다: if (_activeBufferedRunCancellation is not null) |
| 1108 | assignment | 값을 대상에 대입합니다: _activeBufferedRunTaskStates = nextStates |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetActiveBufferedRunTaskStates"]
 N0["L1099 foreach"]
 M -->|포함| N0
 N1["L1104 lock"]
 M -->|포함| N1
 N2["L1106 if"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FormatActiveBufferedRunTaskStatus` · L1113–1118

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1113–1118](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1113-L1118)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CAutomation1Comm.FormatActiveBufferedRunTaskStatus(Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| state | Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:289–289](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L289-L289) | FormatActiveBufferedRunTaskStatus | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1115 | FormatActiveBufferedRunTaskState | resolved | string Drilling.Common.Interface.CAutomation1Comm.FormatActiveBufferedRunTaskState(Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1125 |
| 1116 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1116 | state.NumberOfExecutedCommands.ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 1116 | state.NumberOfUnexecutedCommands.ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 1117 | string.Join | resolved | string string.Join(string?, params System.ReadOnlySpan<string?>) |
| 1117 | state.TaskIndex.ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 1117 | Sanitize | resolved | string Drilling.Common.Interface.CAutomation1Comm.Sanitize(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1803 |
| 1117 | Sanitize | resolved | string Drilling.Common.Interface.CAutomation1Comm.Sanitize(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1803 |
| 1117 | Sanitize | resolved | string Drilling.Common.Interface.CAutomation1Comm.Sanitize(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1803 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatActiveBufferedRunTaskState(state) |
| 1115 | local-declaration | 지역 변수를 선언합니다: var taskState = FormatActiveBufferedRunTaskState(state); |
| 1115 | variable-initializer | 변수의 초기값을 지정합니다: taskState = FormatActiveBufferedRunTaskState(state) |
| 1116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(state.Error) |
| 1116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.NumberOfExecutedCommands.ToString(CultureInfo.InvariantCulture) |
| 1116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.NumberOfUnexecutedCommands.ToString(CultureInfo.InvariantCulture) |
| 1116 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(state.Error) ? $"QueueEmpty={state.IsQueueEmpty}, QueueExecuted={state.NumberOfExecutedCommands.ToString(CultureInfo.InvariantCulture)}, QueuePending={state.NumberOfUnexecutedCommands.ToString(CultureInfo |
| 1116 | local-declaration | 지역 변수를 선언합니다: var detail = string.IsNullOrWhiteSpace(state.Error) ? $"QueueEmpty={state.IsQueueEmpty}, QueueExecuted={state.NumberOfExecutedCommands.ToString(CultureInfo.InvariantCulture)}, QueuePending={state.NumberOfUnexecutedCommands.ToStrin |
| 1116 | variable-initializer | 변수의 초기값을 지정합니다: detail = string.IsNullOrWhiteSpace(state.Error) ? $"QueueEmpty={state.IsQueueEmpty}, QueueExecuted={state.NumberOfExecutedCommands.ToString(CultureInfo.InvariantCulture)}, QueuePending={state.NumberOfUnexecutedCommands.ToString(Cu |
| 1117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(":", "OK", "TASK", state.TaskIndex.ToString(CultureInfo.InvariantCulture), Sanitize(taskState), Sanitize(state.SourceFile), Sanitize(detail)) |
| 1117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.TaskIndex.ToString(CultureInfo.InvariantCulture) |
| 1117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(taskState) |
| 1117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(state.SourceFile) |
| 1117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(detail) |
| 1117 | return | 호출자에게 값 또는 제어를 반환합니다: return string.Join(":", "OK", "TASK", state.TaskIndex.ToString(CultureInfo.InvariantCulture), Sanitize(taskState), Sanitize(state.SourceFile), Sanitize(detail)); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FormatBufferedRunTaskStatusStarting` · L1120–1123

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1120–1123](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1120-L1123)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CAutomation1Comm.FormatBufferedRunTaskStatusStarting(int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| taskIndex | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:284–284](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L284-L284) | FormatBufferedRunTaskStatusStarting | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1122 | string.Join | resolved | string string.Join(string?, params System.ReadOnlySpan<string?>) |
| 1122 | taskIndex.ToString | resolved | string int.ToString(System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(":", "OK", "TASK", taskIndex.ToString(CultureInfo.InvariantCulture), "QueuePending", "", "Waiting for buffered queue status") |
| 1122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: taskIndex.ToString(CultureInfo.InvariantCulture) |
| 1122 | return | 호출자에게 값 또는 제어를 반환합니다: return string.Join(":", "OK", "TASK", taskIndex.ToString(CultureInfo.InvariantCulture), "QueuePending", "", "Waiting for buffered queue status"); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FormatActiveBufferedRunTaskState` · L1125–1147

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1125–1147](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1125-L1147)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CAutomation1Comm.FormatActiveBufferedRunTaskState(Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| state | Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1115–1115](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1115-L1115) | FormatActiveBufferedRunTaskState | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1129 | state.State.ToString | unresolved | None |
| 1132 | IsBufferedRunQueueComplete | resolved | bool Drilling.Common.Interface.CAutomation1Comm.IsBufferedRunQueueComplete(Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1154 |
| 1138 | state.State.ToString | unresolved | None |
| 1141 | IsBufferedRunQueueComplete | resolved | bool Drilling.Common.Interface.CAutomation1Comm.IsBufferedRunQueueComplete(Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1154 |
| 1141 | HasBufferedRunQueueActivity | resolved | bool Drilling.Common.Interface.CAutomation1Comm.HasBufferedRunQueueActivity(Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1149 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1127 | if | 조건에 따라 분기합니다: if (state.State is TaskState.Error or TaskState.Inactive or TaskState.Unavailable) |
| 1129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.State.ToString() |
| 1129 | return | 호출자에게 값 또는 제어를 반환합니다: return state.State.ToString(); |
| 1132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsBufferedRunQueueComplete(state) |
| 1132 | if | 조건에 따라 분기합니다: if (IsBufferedRunQueueComplete(state)) |
| 1133 | return | 호출자에게 값 또는 제어를 반환합니다: return "QueueComplete"; |
| 1134 | if | 조건에 따라 분기합니다: if (state.State == TaskState.QueueRunning) |
| 1135 | return | 호출자에게 값 또는 제어를 반환합니다: return "QueueRunning"; |
| 1136 | if | 조건에 따라 분기합니다: if (state.State == TaskState.ProgramRunning) |
| 1138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.State.ToString() |
| 1138 | return | 호출자에게 값 또는 제어를 반환합니다: return state.State.ToString(); |
| 1141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsBufferedRunQueueComplete(state) |
| 1141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HasBufferedRunQueueActivity(state) |
| 1141 | if | 조건에 따라 분기합니다: if (!IsBufferedRunQueueComplete(state) && HasBufferedRunQueueActivity(state)) |
| 1143 | return | 호출자에게 값 또는 제어를 반환합니다: return "QueueRunning"; |
| 1146 | return | 호출자에게 값 또는 제어를 반환합니다: return "QueuePending"; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FormatActiveBufferedRunTaskState"]
 N0["L1127 if"]
 M -->|포함| N0
 N1["L1132 if"]
 M -->|포함| N1
 N2["L1134 if"]
 M -->|포함| N2
 N3["L1136 if"]
 M -->|포함| N3
 N4["L1141 if"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `HasBufferedRunQueueActivity` · L1149–1152

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1149–1152](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1149-L1152)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CAutomation1Comm.HasBufferedRunQueueActivity(Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| state | Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1141–1141](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1141-L1141) | HasBufferedRunQueueActivity | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1151 | return | 호출자에게 값 또는 제어를 반환합니다: return !state.IsQueueEmpty &#124;&#124; state.NumberOfExecutedCommands > 0 &#124;&#124; state.NumberOfUnexecutedCommands > 0 &#124;&#124; state.NumberOfTimesEmptied > state.InitialNumberOfTimesEmptied; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsBufferedRunQueueComplete` · L1154–1163

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1154–1163](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1154-L1163)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CAutomation1Comm.IsBufferedRunQueueComplete(Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| state | Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1028–1028](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1028-L1028) | IsBufferedRunQueueComplete | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1132–1132](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1132-L1132) | IsBufferedRunQueueComplete | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1141–1141](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1141-L1141) | IsBufferedRunQueueComplete | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1156 | if | 조건에 따라 분기합니다: if (state.State is TaskState.Error or TaskState.Inactive or TaskState.Unavailable) |
| 1158 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1162 | return | 호출자에게 값 또는 제어를 반환합니다: return state.FeedComplete && state.IsQueueEmpty && state.NumberOfUnexecutedCommands == 0 && state.NumberOfExecutedCommands > 0; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["IsBufferedRunQueueComplete"]
 N0["L1156 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FormatBufferedRunTaskStates` · L1165–1174

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1165–1174](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1165-L1174)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CAutomation1Comm.FormatBufferedRunTaskStates(System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| states | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1047–1047](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1047-L1047) | FormatBufferedRunTaskStates | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1167 | new List<string> | resolved | System.Collections.Generic.List<string>.List(int) |
| 1170 | details.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1170 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1173 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<string>(states.Count) |
| 1167 | local-declaration | 지역 변수를 선언합니다: var details = new List<string>(states.Count); |
| 1167 | variable-initializer | 변수의 초기값을 지정합니다: details = new List<string>(states.Count) |
| 1168 | foreach | 컬렉션 요소를 순회합니다: foreach (var state in states) |
| 1170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: details.Add($"T{state.TaskIndex}={state.State}/QueueEmpty={state.IsQueueEmpty}/QueueEmptied={state.NumberOfTimesEmptied}/Initial={state.InitialNumberOfTimesEmptied}/Executed={state.NumberOfExecutedCommands}/Pending={stat… |
| 1170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(state.Error) |
| 1170 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(state.Error) ? "" : $"/{state.Error}" |
| 1173 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(", ", details) |
| 1173 | return | 호출자에게 값 또는 제어를 반환합니다: return string.Join(", ", details); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FormatBufferedRunTaskStates"]
 N0["L1168 foreach"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `StopBufferedRunTasks` · L1176–1194

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1176–1194](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1176-L1194)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CAutomation1Comm.StopBufferedRunTasks(Controller, System.Collections.Generic.IEnumerable<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunRequest>, System.Collections.Generic.ICollection<System.Exception>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| controller | Controller | None | False /  |
| requests | System.Collections.Generic.IEnumerable<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunRequest> | None | False /  |
| cleanupExceptions | System.Collections.Generic.ICollection<System.Exception> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:933–933](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L933-L933) | StopBufferedRunTasks | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1183 | requests.Select(SelectTaskIndex).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 1183 | requests.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunRequest>.Select<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunRequest, int>(System.Func<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunRequest, int>) |
| 1187 | controller.Runtime.Tasks[taskIndex].Program.Stop | unresolved | None |
| 1191 | cleanupExceptions.Add | resolved · 동적 구현 선택 가능 | void System.Collections.Generic.ICollection<System.Exception>.Add(System.Exception) |
| 1191 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?, System.Exception?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requests.Select(SelectTaskIndex).Distinct() |
| 1183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requests.Select(SelectTaskIndex) |
| 1183 | foreach | 컬렉션 요소를 순회합니다: foreach (var taskIndex in requests.Select(SelectTaskIndex).Distinct()) |
| 1185 | try | 예외 처리 범위입니다: try |
| 1187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Tasks[taskIndex].Program.Stop(5000) |
| 1189 | catch | 지정 예외를 처리합니다: catch (Exception ex) |
| 1191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cleanupExceptions.Add(new InvalidOperationException($"Automation1 buffered run task stop failed. Task={taskIndex}", ex)) |
| 1191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Automation1 buffered run task stop failed. Task={taskIndex}", ex) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["StopBufferedRunTasks"]
 N0["L1183 foreach"]
 M -->|포함| N0
 N1["L1185 try"]
 N0 -->|포함| N1
 N2["L1189 catch"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectTaskIndex` · L1178–1181

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1178–1181](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1178-L1181)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int SelectTaskIndex(Drilling.Common.Interface.CAutomation1Comm.CBufferedRunRequest) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| request | Drilling.Common.Interface.CAutomation1Comm.CBufferedRunRequest | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1180 | return | 호출자에게 값 또는 제어를 반환합니다: return request.TaskIndex; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EndBufferedCommandQueues` · L1196–1216

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1196–1216](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1196-L1216)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CAutomation1Comm.EndBufferedCommandQueues(Controller, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue>, int, System.Collections.Generic.ICollection<System.Exception>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| controller | Controller | None | False /  |
| commandQueues | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue> | None | False /  |
| timeoutMs | int | None | False /  |
| cleanupExceptions | System.Collections.Generic.ICollection<System.Exception> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:938–938](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L938-L938) | EndBufferedCommandQueues | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1198 | commandQueues.AsEnumerable().Reverse | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue>.Reverse<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue>() |
| 1198 | commandQueues.AsEnumerable | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue>.AsEnumerable<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue>() |
| 1204 | controller.Runtime.Commands.EndCommandQueue | unresolved | None |
| 1208 | controller.Runtime.Commands.EndCommandQueue | unresolved | None |
| 1213 | cleanupExceptions.Add | resolved · 동적 구현 선택 가능 | void System.Collections.Generic.ICollection<System.Exception>.Add(System.Exception) |
| 1213 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?, System.Exception?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: commandQueues.AsEnumerable().Reverse() |
| 1198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: commandQueues.AsEnumerable() |
| 1198 | foreach | 컬렉션 요소를 순회합니다: foreach (var item in commandQueues.AsEnumerable().Reverse()) |
| 1200 | try | 예외 처리 범위입니다: try |
| 1202 | if | 조건에 따라 분기합니다: if (timeoutMs <= 0) |
| 1204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.EndCommandQueue(item.Queue) |
| 1206 | else | 앞 조건이 거짓인 경로입니다: else |
| 1208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.EndCommandQueue(item.Queue, timeoutMs) |
| 1211 | catch | 지정 예외를 처리합니다: catch (Exception ex) |
| 1213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cleanupExceptions.Add(new InvalidOperationException($"Automation1 command queue end failed. Task={item.Request.TaskIndex}", ex)) |
| 1213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Automation1 command queue end failed. Task={item.Request.TaskIndex}", ex) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["EndBufferedCommandQueues"]
 N0["L1198 foreach"]
 M -->|포함| N0
 N1["L1200 try"]
 N0 -->|포함| N1
 N2["L1202 if"]
 N1 -->|포함| N2
 N3["L1206 else"]
 N2 -->|포함| N3
 N4["L1211 catch"]
 N1 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadCommandQueueCleanupTimeoutMs` · L1218–1231

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1218–1231](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1218-L1231)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Interface.CAutomation1Comm.ReadCommandQueueCleanupTimeoutMs(System.Exception?, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| runException | System.Exception? | None | False /  |
| timeoutMs | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:937–937](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L937-L937) | ReadCommandQueueCleanupTimeoutMs | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1230 | Math.Min | resolved | int System.Math.Min(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1220 | if | 조건에 따라 분기합니다: if (runException is null) |
| 1222 | return | 호출자에게 값 또는 제어를 반환합니다: return timeoutMs; |
| 1225 | if | 조건에 따라 분기합니다: if (timeoutMs <= 0) |
| 1227 | return | 호출자에게 값 또는 제어를 반환합니다: return CommandQueueCleanupTimeoutMs; |
| 1230 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(timeoutMs, CommandQueueCleanupTimeoutMs) |
| 1230 | return | 호출자에게 값 또는 제어를 반환합니다: return Math.Min(timeoutMs, CommandQueueCleanupTimeoutMs); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadCommandQueueCleanupTimeoutMs"]
 N0["L1220 if"]
 M -->|포함| N0
 N1["L1225 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AddCleanupExceptions` · L1233–1246

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1233–1246](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1233-L1246)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CAutomation1Comm.AddCleanupExceptions(System.Exception, System.Collections.Generic.IReadOnlyCollection<System.Exception>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| exception | System.Exception | None | False /  |
| cleanupExceptions | System.Collections.Generic.IReadOnlyCollection<System.Exception> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:943–943](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L943-L943) | AddCleanupExceptions | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1245 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 1245 | cleanupExceptions.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<System.Exception>.Select<System.Exception, string>(System.Func<System.Exception, string>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1235 | if | 조건에 따라 분기합니다: if (cleanupExceptions.Count == 0) |
| 1237 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1245 | assignment | 값을 대상에 대입합니다: exception.Data["Automation1BufferedRunCleanupErrors"] = string.Join(Environment.NewLine, cleanupExceptions.Select(SelectMessage)) |
| 1245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(Environment.NewLine, cleanupExceptions.Select(SelectMessage)) |
| 1245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cleanupExceptions.Select(SelectMessage) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AddCleanupExceptions"]
 N0["L1235 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectMessage` · L1240–1243

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1240–1243](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1240-L1243)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectMessage(System.Exception) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| error | System.Exception | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1242 | return | 호출자에게 값 또는 제어를 반환합니다: return error.Message; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `StopTask` · L1248–1253

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1248–1253](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1248-L1253)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CAutomation1Comm.StopTask(Controller, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| controller | Controller | None | False /  |
| taskIndex | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:748–748](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L748-L748) | StopTask | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:769–769](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L769-L769) | StopTask | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:785–785](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L785-L785) | StopTask | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1250 | ValidateTask | resolved | void Drilling.Common.Interface.CAutomation1Comm.ValidateTask(Controller, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1745 |
| 1251 | controller.Runtime.Tasks[taskIndex].Program.Stop | unresolved | None |
| 1252 | ReadTaskStatus | resolved | string Drilling.Common.Interface.CAutomation1Comm.ReadTaskStatus(Controller, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1255 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateTask(controller, taskIndex) |
| 1251 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Tasks[taskIndex].Program.Stop(5000) |
| 1252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadTaskStatus(controller, taskIndex) |
| 1252 | return | 호출자에게 값 또는 제어를 반환합니다: return ReadTaskStatus(controller, taskIndex); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadTaskStatus` · L1255–1261

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1255–1261](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1255-L1261)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CAutomation1Comm.ReadTaskStatus(Controller, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| controller | Controller | None | False /  |
| taskIndex | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:749–749](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L749-L749) | ReadTaskStatus | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:767–767](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L767-L767) | ReadTaskStatus | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:783–783](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L783-L783) | ReadTaskStatus | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:830–830](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L830-L830) | ReadTaskStatus | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:837–837](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L837-L837) | ReadTaskStatus | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:854–854](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L854-L854) | ReadTaskStatus | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1252–1252](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1252-L1252) | ReadTaskStatus | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1257 | ValidateTask | resolved | void Drilling.Common.Interface.CAutomation1Comm.ValidateTask(Controller, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1745 |
| 1259 | .ToString | unresolved | None |
| 1260 | string.Join | resolved | string string.Join(string?, params System.ReadOnlySpan<string?>) |
| 1260 | taskIndex.ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 1260 | Sanitize | candidate | OverloadResolutionFailure |
| 1260 | status.TaskState.ToString | unresolved | None |
| 1260 | Sanitize | candidate | OverloadResolutionFailure |
| 1260 | Sanitize | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateTask(controller, taskIndex) |
| 1258 | local-declaration | 지역 변수를 선언합니다: var status = controller.Runtime.Tasks[taskIndex].Status; |
| 1258 | variable-initializer | 변수의 초기값을 지정합니다: status = controller.Runtime.Tasks[taskIndex].Status |
| 1259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString() |
| 1259 | local-declaration | 지역 변수를 선언합니다: var error = status.Error?.ToString() ?? ""; |
| 1259 | variable-initializer | 변수의 초기값을 지정합니다: error = status.Error?.ToString() ?? "" |
| 1260 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(":", "OK", "TASK", taskIndex.ToString(CultureInfo.InvariantCulture), Sanitize(status.TaskState.ToString()), Sanitize(status.AeroScriptSourceFileName ?? ""), Sanitize(error)) |
| 1260 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: taskIndex.ToString(CultureInfo.InvariantCulture) |
| 1260 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(status.TaskState.ToString()) |
| 1260 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: status.TaskState.ToString() |
| 1260 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(status.AeroScriptSourceFileName ?? "") |
| 1260 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(error) |
| 1260 | return | 호출자에게 값 또는 제어를 반환합니다: return string.Join(":", "OK", "TASK", taskIndex.ToString(CultureInfo.InvariantCulture), Sanitize(status.TaskState.ToString()), Sanitize(status.AeroScriptSourceFileName ?? ""), Sanitize(error)); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadTaskLineStatus` · L1263–1271

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1263–1271](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1263-L1271)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CAutomation1Comm.ReadTaskLineStatus(Controller, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| controller | Controller | None | False /  |
| taskIndex | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:768–768](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L768-L768) | ReadTaskLineStatus | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:784–784](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L784-L784) | ReadTaskLineStatus | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1265 | ValidateTask | resolved | void Drilling.Common.Interface.CAutomation1Comm.ValidateTask(Controller, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1745 |
| 1266 | new StatusItemConfiguration | unresolved | None |
| 1267 | configuration.Task.Add | unresolved | None |
| 1268 | controller.Runtime.Status.GetStatusItems | unresolved | None |
| 1269 | Convert.ToInt32 | candidate | OverloadResolutionFailure |
| 1270 | string.Join | resolved | string string.Join(string?, params System.ReadOnlySpan<string?>) |
| 1270 | taskIndex.ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 1270 | currentLine.ToString | resolved | string int.ToString(System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1265 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateTask(controller, taskIndex) |
| 1266 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StatusItemConfiguration() |
| 1266 | local-declaration | 지역 변수를 선언합니다: var configuration = new StatusItemConfiguration(); |
| 1266 | variable-initializer | 변수의 초기값을 지정합니다: configuration = new StatusItemConfiguration() |
| 1267 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: configuration.Task.Add(TaskStatusItem.ProgramLineNumber, taskIndex) |
| 1268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Status.GetStatusItems(configuration) |
| 1268 | local-declaration | 지역 변수를 선언합니다: var results = controller.Runtime.Status.GetStatusItems(configuration); |
| 1268 | variable-initializer | 변수의 초기값을 지정합니다: results = controller.Runtime.Status.GetStatusItems(configuration) |
| 1269 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToInt32(results.Task[TaskStatusItem.ProgramLineNumber, taskIndex].Value, CultureInfo.InvariantCulture) |
| 1269 | local-declaration | 지역 변수를 선언합니다: var currentLine = Convert.ToInt32(results.Task[TaskStatusItem.ProgramLineNumber, taskIndex].Value, CultureInfo.InvariantCulture); |
| 1269 | variable-initializer | 변수의 초기값을 지정합니다: currentLine = Convert.ToInt32(results.Task[TaskStatusItem.ProgramLineNumber, taskIndex].Value, CultureInfo.InvariantCulture) |
| 1270 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(":", "OK", "TASK_LINE", taskIndex.ToString(CultureInfo.InvariantCulture), currentLine.ToString(CultureInfo.InvariantCulture)) |
| 1270 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: taskIndex.ToString(CultureInfo.InvariantCulture) |
| 1270 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: currentLine.ToString(CultureInfo.InvariantCulture) |
| 1270 | return | 호출자에게 값 또는 제어를 반환합니다: return string.Join(":", "OK", "TASK_LINE", taskIndex.ToString(CultureInfo.InvariantCulture), currentLine.ToString(CultureInfo.InvariantCulture)); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteAxisFunction` · L1273–1417

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1273–1417](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1273-L1417)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CAutomation1Comm.ExecuteAxisFunction(Controller, System.Collections.Generic.IReadOnlyList<string>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| controller | Controller | None | False /  |
| tokens | System.Collections.Generic.IReadOnlyList<string> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:703–703](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L703-L703) | ExecuteAxisFunction | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1277 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1280 | CreateAxisReference | resolved | Drilling.Common.Interface.CAutomation1Comm.CAutoAxis Drilling.Common.Interface.CAutomation1Comm.CreateAxisReference(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1581 |
| 1284 | tokens[commandIndex].ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 1285 | tokens[^2].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1285 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(string, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1764 |
| 1361 | controller.Runtime.Commands.Galvo.IfovOff | unresolved | None |
| 1362 | controller.Runtime.Commands.MotionSetup.SetupTaskDistanceUnits | unresolved | None |
| 1363 | controller.Runtime.Commands.MotionSetup.SetupTaskTimeUnits | unresolved | None |
| 1366 | ReadDouble | resolved | double Drilling.Common.Interface.CAutomation1Comm.ReadDouble(System.Collections.Generic.IReadOnlyList<string>, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1774 |
| 1367 | ExecuteAxis | resolved | void Drilling.Common.Interface.CAutomation1Comm.ExecuteAxis(Drilling.Common.Interface.CAutomation1Comm.CAutoAxis, System.Action<int>, System.Action<string>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1597 |
| 1367 | controller.Runtime.Commands.Motion.MoveFreerun | unresolved | None |
| 1367 | controller.Runtime.Commands.Motion.MoveFreerun | unresolved | None |
| 1371 | ReadDouble | resolved | double Drilling.Common.Interface.CAutomation1Comm.ReadDouble(System.Collections.Generic.IReadOnlyList<string>, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1774 |
| 1372 | ReadDouble | resolved | double Drilling.Common.Interface.CAutomation1Comm.ReadDouble(System.Collections.Generic.IReadOnlyList<string>, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1774 |
| 1374 | ExecuteAxis | resolved | void Drilling.Common.Interface.CAutomation1Comm.ExecuteAxis(Drilling.Common.Interface.CAutomation1Comm.CAutoAxis, System.Action<int, double, double>, System.Action<string, double, double>, double, double) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1608 |
| 1376 | ExecuteAxis | resolved | void Drilling.Common.Interface.CAutomation1Comm.ExecuteAxis(Drilling.Common.Interface.CAutomation1Comm.CAutoAxis, System.Action<int, double, double>, System.Action<string, double, double>, double, double) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1608 |
| 1379 | Sanitize | resolved | string Drilling.Common.Interface.CAutomation1Comm.Sanitize(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1803 |
| 1381 | ExecuteAxis | resolved | void Drilling.Common.Interface.CAutomation1Comm.ExecuteAxis(Drilling.Common.Interface.CAutomation1Comm.CAutoAxis, System.Action<int>, System.Action<string>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1597 |
| 1381 | controller.Runtime.Commands.Motion.MoveFreerunStop | unresolved | None |
| 1381 | controller.Runtime.Commands.Motion.MoveFreerunStop | unresolved | None |
| 1382 | Sanitize | resolved | string Drilling.Common.Interface.CAutomation1Comm.Sanitize(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1803 |
| 1384 | ExecuteAxis | resolved | void Drilling.Common.Interface.CAutomation1Comm.ExecuteAxis(Drilling.Common.Interface.CAutomation1Comm.CAutoAxis, System.Action<int>, System.Action<string>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1597 |
| 1384 | controller.Runtime.Commands.Motion.Abort | unresolved | None |
| 1384 | controller.Runtime.Commands.Motion.Abort | unresolved | None |
| 1385 | Sanitize | resolved | string Drilling.Common.Interface.CAutomation1Comm.Sanitize(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1803 |
| 1387 | ExecuteAxis | resolved | void Drilling.Common.Interface.CAutomation1Comm.ExecuteAxis(Drilling.Common.Interface.CAutomation1Comm.CAutoAxis, System.Action<int>, System.Action<string>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1597 |
| 1388 | Sanitize | resolved | string Drilling.Common.Interface.CAutomation1Comm.Sanitize(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1803 |
| 1390 | ExecuteAxis | resolved | void Drilling.Common.Interface.CAutomation1Comm.ExecuteAxis(Drilling.Common.Interface.CAutomation1Comm.CAutoAxis, System.Action<int>, System.Action<string>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1597 |
| 1391 | Sanitize | resolved | string Drilling.Common.Interface.CAutomation1Comm.Sanitize(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1803 |
| 1393 | ExecuteAxis | resolved | void Drilling.Common.Interface.CAutomation1Comm.ExecuteAxis(Drilling.Common.Interface.CAutomation1Comm.CAutoAxis, System.Action<int>, System.Action<string>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1597 |
| 1394 | Sanitize | resolved | string Drilling.Common.Interface.CAutomation1Comm.Sanitize(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1803 |
| 1396 | ExecuteAxis | resolved | void Drilling.Common.Interface.CAutomation1Comm.ExecuteAxis(Drilling.Common.Interface.CAutomation1Comm.CAutoAxis, System.Action<int>, System.Action<string>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1597 |
| 1397 | Sanitize | resolved | string Drilling.Common.Interface.CAutomation1Comm.Sanitize(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1803 |
| 1399 | ExecuteAxis | resolved | void Drilling.Common.Interface.CAutomation1Comm.ExecuteAxis(Drilling.Common.Interface.CAutomation1Comm.CAutoAxis, System.Action<int, double, double>, System.Action<string, double, double>, double, double) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1608 |
| 1399 | ReadDouble | resolved | double Drilling.Common.Interface.CAutomation1Comm.ReadDouble(System.Collections.Generic.IReadOnlyList<string>, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1774 |
| 1399 | ReadDouble | resolved | double Drilling.Common.Interface.CAutomation1Comm.ReadDouble(System.Collections.Generic.IReadOnlyList<string>, int, double, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1784 |
| 1400 | Sanitize | resolved | string Drilling.Common.Interface.CAutomation1Comm.Sanitize(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1803 |
| 1402 | ExecuteAxis | resolved | void Drilling.Common.Interface.CAutomation1Comm.ExecuteAxis(Drilling.Common.Interface.CAutomation1Comm.CAutoAxis, System.Action<int, double, double>, System.Action<string, double, double>, double, double) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1608 |
| 1402 | ReadDouble | resolved | double Drilling.Common.Interface.CAutomation1Comm.ReadDouble(System.Collections.Generic.IReadOnlyList<string>, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1774 |
| 1402 | ReadDouble | resolved | double Drilling.Common.Interface.CAutomation1Comm.ReadDouble(System.Collections.Generic.IReadOnlyList<string>, int, double, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1784 |
| 1403 | Sanitize | resolved | string Drilling.Common.Interface.CAutomation1Comm.Sanitize(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1803 |
| 1405 | controller.Runtime.Commands.Execute | unresolved | None |
| 1406 | Sanitize | resolved | string Drilling.Common.Interface.CAutomation1Comm.Sanitize(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1803 |
| 1408 | ExecuteAxis | resolved | void Drilling.Common.Interface.CAutomation1Comm.ExecuteAxis(Drilling.Common.Interface.CAutomation1Comm.CAutoAxis, System.Action<int>, System.Action<string>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1597 |
| 1409 | Sanitize | resolved | string Drilling.Common.Interface.CAutomation1Comm.Sanitize(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1803 |
| 1411 | ReadAxisStatusAnalogInputNo | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadAxisStatusAnalogInputNo(System.Collections.Generic.IReadOnlyList<string>, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1523 |
| 1412 | ReadAxisStatusExtendedFlag | resolved | bool Drilling.Common.Interface.CAutomation1Comm.ReadAxisStatusExtendedFlag(System.Collections.Generic.IReadOnlyList<string>, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1538 |
| 1413 | ReadAxisStatus | resolved | string Drilling.Common.Interface.CAutomation1Comm.ReadAxisStatus(Controller, Drilling.Common.Interface.CAutomation1Comm.CAutoAxis, string, int, bool) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1419 |
| 1415 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1275 | if | 조건에 따라 분기합니다: if (tokens.Count < 3) |
| 1277 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Automation1 axis command is invalid.") |
| 1277 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Automation1 axis command is invalid."); |
| 1280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateAxisReference(tokens[1]) |
| 1280 | local-declaration | 지역 변수를 선언합니다: var axis = CreateAxisReference(tokens[1]); |
| 1280 | variable-initializer | 변수의 초기값을 지정합니다: axis = CreateAxisReference(tokens[1]) |
| 1281 | local-declaration | 지역 변수를 선언합니다: var axisName = tokens[1]; |
| 1281 | variable-initializer | 변수의 초기값을 지정합니다: axisName = tokens[1] |
| 1282 | local-declaration | 지역 변수를 선언합니다: const int commandIndex = 2; |
| 1282 | variable-initializer | 변수의 초기값을 지정합니다: commandIndex = 2 |
| 1283 | local-declaration | 지역 변수를 선언합니다: var valueIndex = commandIndex + 1; |
| 1283 | variable-initializer | 변수의 초기값을 지정합니다: valueIndex = commandIndex + 1 |
| 1284 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[commandIndex].ToUpperInvariant() |
| 1284 | local-declaration | 지역 변수를 선언합니다: var command = tokens[commandIndex].ToUpperInvariant(); |
| 1284 | variable-initializer | 변수의 초기값을 지정합니다: command = tokens[commandIndex].ToUpperInvariant() |
| 1285 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[^2].Equals("TASK", StringComparison.OrdinalIgnoreCase) |
| 1285 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(tokens[^1], "TASK") |
| 1285 | conditional-expression | 조건에 따라 결과식을 선택합니다: tokens.Count > valueIndex + 1 && tokens[^2].Equals("TASK", StringComparison.OrdinalIgnoreCase) ? ReadInt(tokens[^1], "TASK") : DefaultTaskIndex |
| 1285 | local-declaration | 지역 변수를 선언합니다: var taskIndex = tokens.Count > valueIndex + 1 && tokens[^2].Equals("TASK", StringComparison.OrdinalIgnoreCase) ? ReadInt(tokens[^1], "TASK") : DefaultTaskIndex; |
| 1285 | variable-initializer | 변수의 초기값을 지정합니다: taskIndex = tokens.Count > valueIndex + 1 && tokens[^2].Equals("TASK", StringComparison.OrdinalIgnoreCase) ? ReadInt(tokens[^1], "TASK") : DefaultTaskIndex |
| 1356 | switch | 값에 따라 분기합니다: switch (command) |
| 1358 | case | 분기값/패턴의 구간입니다: case "MANUAL_ABS": |
| 1359 | case | 분기값/패턴의 구간입니다: case "MANUAL_REL": |
| 1360 | case | 분기값/패턴의 구간입니다: case "JOG_START": |
| 1361 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.Galvo.IfovOff(taskIndex) |
| 1362 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.MotionSetup.SetupTaskDistanceUnits(DistanceUnits.Primary, taskIndex) |
| 1363 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.MotionSetup.SetupTaskTimeUnits(TimeUnits.Seconds, taskIndex) |
| 1364 | if | 조건에 따라 분기합니다: if (command == "JOG_START") |
| 1366 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(tokens, valueIndex, "VELOCITY") |
| 1366 | local-declaration | 지역 변수를 선언합니다: var speed = ReadDouble(tokens, valueIndex, "VELOCITY"); |
| 1366 | variable-initializer | 변수의 초기값을 지정합니다: speed = ReadDouble(tokens, valueIndex, "VELOCITY") |
| 1367 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxis(axis, n => controller.Runtime.Commands.Motion.MoveFreerun(n, speed, taskIndex), name => controller.Runtime.Commands.Motion.MoveFreerun(name, speed, taskIndex)) |
| 1367 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.Motion.MoveFreerun(n, speed, taskIndex) |
| 1367 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.Motion.MoveFreerun(name, speed, taskIndex) |
| 1369 | else | 앞 조건이 거짓인 경로입니다: else |
| 1371 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(tokens, valueIndex, "POSITION") |
| 1371 | local-declaration | 지역 변수를 선언합니다: var value = ReadDouble(tokens, valueIndex, "POSITION"); |
| 1371 | variable-initializer | 변수의 초기값을 지정합니다: value = ReadDouble(tokens, valueIndex, "POSITION") |
| 1372 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(tokens, valueIndex + 1, "VELOCITY") |
| 1372 | local-declaration | 지역 변수를 선언합니다: var speed = ReadDouble(tokens, valueIndex + 1, "VELOCITY"); |
| 1372 | variable-initializer | 변수의 초기값을 지정합니다: speed = ReadDouble(tokens, valueIndex + 1, "VELOCITY") |
| 1373 | if | 조건에 따라 분기합니다: if (command == "MANUAL_ABS") |
| 1374 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxis(axis, ExecuteIntCallback5, ExecuteStringCallback5, value, speed) |
| 1375 | else | 앞 조건이 거짓인 경로입니다: else |
| 1376 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxis(axis, ExecuteIntCallback6, ExecuteStringCallback6, value, speed) |
| 1379 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(axisName) |
| 1379 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{Sanitize(axisName)}:{command}"; |
| 1380 | case | 분기값/패턴의 구간입니다: case "JOG_STOP": |
| 1381 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxis(axis, n => controller.Runtime.Commands.Motion.MoveFreerunStop(n, taskIndex), name => controller.Runtime.Commands.Motion.MoveFreerunStop(name, taskIndex)) |
| 1381 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.Motion.MoveFreerunStop(n, taskIndex) |
| 1381 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.Motion.MoveFreerunStop(name, taskIndex) |
| 1382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(axisName) |
| 1382 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{Sanitize(axisName)}:JOG_STOP"; |
| 1383 | case | 분기값/패턴의 구간입니다: case "ABORT_MOTION": |
| 1384 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxis(axis, n => controller.Runtime.Commands.Motion.Abort(n), name => controller.Runtime.Commands.Motion.Abort(name)) |
| 1384 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.Motion.Abort(n) |
| 1384 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.Motion.Abort(name) |
| 1385 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(axisName) |
| 1385 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{Sanitize(axisName)}:ABORT_MOTION"; |
| 1386 | case | 분기값/패턴의 구간입니다: case "SERVO_ON": |
| 1387 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxis(axis, ExecuteIntCallback, ExecuteStringCallback) |
| 1388 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(axisName) |
| 1388 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{Sanitize(axisName)}:SERVO_ON"; |
| 1389 | case | 분기값/패턴의 구간입니다: case "SERVO_OFF": |
| 1390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxis(axis, ExecuteIntCallback2, ExecuteStringCallback2) |
| 1391 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(axisName) |
| 1391 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{Sanitize(axisName)}:SERVO_OFF"; |
| 1392 | case | 분기값/패턴의 구간입니다: case "HOME": |
| 1393 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxis(axis, ExecuteIntCallback3, ExecuteStringCallback3) |
| 1394 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(axisName) |
| 1394 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{Sanitize(axisName)}:HOME"; |
| 1395 | case | 분기값/패턴의 구간입니다: case "HOME_ASYNC": |
| 1396 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxis(axis, ExecuteIntCallback4, ExecuteStringCallback4) |
| 1397 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(axisName) |
| 1397 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{Sanitize(axisName)}:HOME_ASYNC"; |
| 1398 | case | 분기값/패턴의 구간입니다: case "MOVE_ABS": |
| 1399 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxis(axis, ExecuteIntCallback5, ExecuteStringCallback5, ReadDouble(tokens, valueIndex, "MOVE_ABS"), ReadDouble(tokens, valueIndex + 1, 100.0, "VELOCITY")) |
| 1399 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(tokens, valueIndex, "MOVE_ABS") |
| 1399 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(tokens, valueIndex + 1, 100.0, "VELOCITY") |
| 1400 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(axisName) |
| 1400 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{Sanitize(axisName)}:MOVE_ABS"; |
| 1401 | case | 분기값/패턴의 구간입니다: case "MOVE_REL": |
| 1402 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxis(axis, ExecuteIntCallback6, ExecuteStringCallback6, ReadDouble(tokens, valueIndex, "MOVE_REL"), ReadDouble(tokens, valueIndex + 1, 100.0, "VELOCITY")) |
| 1402 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(tokens, valueIndex, "MOVE_REL") |
| 1402 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(tokens, valueIndex + 1, 100.0, "VELOCITY") |
| 1403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(axisName) |
| 1403 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{Sanitize(axisName)}:MOVE_REL"; |
| 1404 | case | 분기값/패턴의 구간입니다: case "STOP": |
| 1405 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.Execute($"Abort({axis.CommandText})", taskIndex) |
| 1406 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(axisName) |
| 1406 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{Sanitize(axisName)}:STOP"; |
| 1407 | case | 분기값/패턴의 구간입니다: case "RESET_ALARM": |
| 1408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxis(axis, ExecuteIntCallback7, ExecuteStringCallback7) |
| 1409 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(axisName) |
| 1409 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{Sanitize(axisName)}:RESET_ALARM"; |
| 1410 | case | 분기값/패턴의 구간입니다: case "READ": |
| 1411 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadAxisStatusAnalogInputNo(tokens, valueIndex) |
| 1411 | local-declaration | 지역 변수를 선언합니다: var analogInputNo = ReadAxisStatusAnalogInputNo(tokens, valueIndex); |
| 1411 | variable-initializer | 변수의 초기값을 지정합니다: analogInputNo = ReadAxisStatusAnalogInputNo(tokens, valueIndex) |
| 1412 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadAxisStatusExtendedFlag(tokens, valueIndex + 1) |
| 1412 | local-declaration | 지역 변수를 선언합니다: var readExtendedStatus = ReadAxisStatusExtendedFlag(tokens, valueIndex + 1); |
| 1412 | variable-initializer | 변수의 초기값을 지정합니다: readExtendedStatus = ReadAxisStatusExtendedFlag(tokens, valueIndex + 1) |
| 1413 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadAxisStatus(controller, axis, axisName, analogInputNo, readExtendedStatus) |
| 1413 | return | 호출자에게 값 또는 제어를 반환합니다: return ReadAxisStatus(controller, axis, axisName, analogInputNo, readExtendedStatus); |
| 1414 | case | 분기값/패턴의 구간입니다: default: |
| 1415 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Automation1 axis command is unknown: {command}") |
| 1415 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Automation1 axis command is unknown: {command}"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteAxisFunction"]
 N0["L1275 if"]
 M -->|포함| N0
 N1["L1356 switch"]
 M -->|포함| N1
 N2["L1364 if"]
 N1 -->|포함| N2
 N3["L1369 else"]
 N2 -->|포함| N3
 N4["L1373 if"]
 N3 -->|포함| N4
 N5["L1375 else"]
 N4 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ExecuteIntCallback` · L1286–1289

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1286–1289](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1286-L1289)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void ExecuteIntCallback(int) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axisNo | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1288 | controller.Runtime.Commands.Motion.Enable | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1288 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.Motion.Enable(axisNo) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ExecuteStringCallback` · L1291–1294

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1291–1294](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1291-L1294)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void ExecuteStringCallback(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axisText | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1293 | controller.Runtime.Commands.Motion.Enable | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.Motion.Enable(axisText) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ExecuteIntCallback2` · L1296–1299

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1296–1299](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1296-L1299)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void ExecuteIntCallback2(int) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axisNo | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1298 | controller.Runtime.Commands.Motion.Disable | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.Motion.Disable(axisNo) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ExecuteStringCallback2` · L1301–1304

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1301–1304](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1301-L1304)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void ExecuteStringCallback2(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axisText | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1303 | controller.Runtime.Commands.Motion.Disable | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1303 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.Motion.Disable(axisText) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ExecuteIntCallback3` · L1306–1309

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1306–1309](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1306-L1309)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void ExecuteIntCallback3(int) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axisNo | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1308 | controller.Runtime.Commands.Motion.Home | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.Motion.Home(axisNo) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ExecuteStringCallback3` · L1311–1314

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1311–1314](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1311-L1314)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void ExecuteStringCallback3(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axisText | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1313 | controller.Runtime.Commands.Motion.Home | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.Motion.Home(axisText) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ExecuteIntCallback4` · L1316–1319

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1316–1319](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1316-L1319)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void ExecuteIntCallback4(int) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axisNo | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1318 | controller.Runtime.Commands.Motion.HomeAsync | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1318 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.Motion.HomeAsync(axisNo) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ExecuteStringCallback4` · L1321–1324

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1321–1324](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1321-L1324)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void ExecuteStringCallback4(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axisText | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1323 | controller.Runtime.Commands.Motion.HomeAsync | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1323 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.Motion.HomeAsync(axisText) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ExecuteIntCallback5` · L1326–1329

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1326–1329](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1326-L1329)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void ExecuteIntCallback5(int, double, double) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axisNo | int | None | False /  |
| position | double | None | False /  |
| velocity | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1328 | controller.Runtime.Commands.Motion.MoveAbsolute | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.Motion.MoveAbsolute(axisNo, position, velocity) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ExecuteStringCallback5` · L1331–1334

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1331–1334](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1331-L1334)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void ExecuteStringCallback5(string, double, double) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axisText | string | None | False /  |
| position | double | None | False /  |
| velocity | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1333 | controller.Runtime.Commands.Motion.MoveAbsolute | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.Motion.MoveAbsolute(axisText, position, velocity) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ExecuteIntCallback6` · L1336–1339

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1336–1339](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1336-L1339)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void ExecuteIntCallback6(int, double, double) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axisNo | int | None | False /  |
| distance | double | None | False /  |
| velocity | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1338 | controller.Runtime.Commands.Motion.MoveIncremental | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1338 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.Motion.MoveIncremental(axisNo, distance, velocity) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ExecuteStringCallback6` · L1341–1344

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1341–1344](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1341-L1344)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void ExecuteStringCallback6(string, double, double) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axisText | string | None | False /  |
| distance | double | None | False /  |
| velocity | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1343 | controller.Runtime.Commands.Motion.MoveIncremental | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1343 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.Motion.MoveIncremental(axisText, distance, velocity) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ExecuteIntCallback7` · L1346–1349

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1346–1349](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1346-L1349)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void ExecuteIntCallback7(int) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axisNo | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1348 | controller.Runtime.Commands.FaultAndError.FaultAcknowledge | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1348 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.FaultAndError.FaultAcknowledge(axisNo) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ExecuteStringCallback7` · L1351–1354

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1351–1354](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1351-L1354)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void ExecuteStringCallback7(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axisText | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1353 | controller.Runtime.Commands.FaultAndError.FaultAcknowledge | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1353 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.FaultAndError.FaultAcknowledge(axisText) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadAxisStatus` · L1419–1505

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1419–1505](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1419-L1505)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CAutomation1Comm.ReadAxisStatus(Controller, Drilling.Common.Interface.CAutomation1Comm.CAutoAxis, string, int, bool) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| controller | Controller | None | False /  |
| axis | Drilling.Common.Interface.CAutomation1Comm.CAutoAxis | None | False /  |
| axisName | string | None | False /  |
| analogInputNo | int | None | False /  |
| readExtendedStatus | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1413–1413](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1413-L1413) | ReadAxisStatus | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1421 | new StatusItemConfiguration | unresolved | None |
| 1422 | ToAnalogInputStatusItem | resolved | AxisStatusItem Drilling.Common.Interface.CAutomation1Comm.ToAnalogInputStatusItem(int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1564 |
| 1425 | configuration.Axis.Add | unresolved | None |
| 1426 | configuration.Axis.Add | unresolved | None |
| 1429 | configuration.Axis.Add | unresolved | None |
| 1430 | configuration.Axis.Add | unresolved | None |
| 1431 | configuration.Axis.Add | unresolved | None |
| 1432 | configuration.Axis.Add | unresolved | None |
| 1435 | configuration.Axis.Add | unresolved | None |
| 1436 | configuration.Axis.Add | unresolved | None |
| 1437 | configuration.Axis.Add | unresolved | None |
| 1441 | configuration.Axis.Add | unresolved | None |
| 1442 | configuration.Axis.Add | unresolved | None |
| 1445 | configuration.Axis.Add | unresolved | None |
| 1446 | configuration.Axis.Add | unresolved | None |
| 1447 | configuration.Axis.Add | unresolved | None |
| 1448 | configuration.Axis.Add | unresolved | None |
| 1451 | configuration.Axis.Add | unresolved | None |
| 1452 | configuration.Axis.Add | unresolved | None |
| 1453 | configuration.Axis.Add | unresolved | None |
| 1456 | controller.Runtime.Status.GetStatusItems | unresolved | None |
| 1457 | Convert.ToDouble | resolved | double System.Convert.ToDouble(object?, System.IFormatProvider?) |
| 1457 | GetAxisStatusValue | candidate | OverloadResolutionFailure |
| 1458 | Convert.ToDouble | resolved | double System.Convert.ToDouble(object?, System.IFormatProvider?) |
| 1458 | GetAxisStatusValue | candidate | OverloadResolutionFailure |
| 1459 | Convert.ToString | resolved | string? System.Convert.ToString(object?, System.IFormatProvider?) |
| 1459 | GetAxisStatusValue | candidate | OverloadResolutionFailure |
| 1460 | Convert.ToInt64 | resolved | long System.Convert.ToInt64(object?, System.IFormatProvider?) |
| 1460 | GetAxisStatusValue | candidate | OverloadResolutionFailure |
| 1461 | Convert.ToString | resolved | string? System.Convert.ToString(object?, System.IFormatProvider?) |
| 1461 | GetAxisStatusValue | candidate | OverloadResolutionFailure |
| 1462 | new List<string> | resolved | System.Collections.Generic.List<string>.List() |
| 1466 | Sanitize | resolved | string Drilling.Common.Interface.CAutomation1Comm.Sanitize(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1803 |
| 1468 | feedback.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 1470 | command.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 1474 | Convert.ToDouble | resolved | double System.Convert.ToDouble(object?, System.IFormatProvider?) |
| 1474 | GetAxisStatusValue | candidate | OverloadResolutionFailure |
| 1475 | Convert.ToDouble | resolved | double System.Convert.ToDouble(object?, System.IFormatProvider?) |
| 1475 | GetAxisStatusValue | candidate | OverloadResolutionFailure |
| 1476 | Convert.ToDouble | resolved | double System.Convert.ToDouble(object?, System.IFormatProvider?) |
| 1476 | GetAxisStatusValue | candidate | OverloadResolutionFailure |
| 1477 | ReadMotorTemperatureFromAnalogInput | candidate | OverloadResolutionFailure |
| 1478 | fields.AddRange | resolved | void System.Collections.Generic.List<string>.AddRange(System.Collections.Generic.IEnumerable<string>) |
| 1480 | auxiliaryFeedback.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 1482 | currentFeedback.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 1484 | galvoLaserOutputRaw.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 1486 | analogInputNo.ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 1488 | motorTemperature.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 1492 | fields.AddRange | resolved | void System.Collections.Generic.List<string>.AddRange(System.Collections.Generic.IEnumerable<string>) |
| 1494 | Sanitize | candidate | OverloadResolutionFailure |
| 1496 | fault.ToString | resolved | string long.ToString(System.IFormatProvider?) |
| 1498 | Sanitize | candidate | OverloadResolutionFailure |
| 1500 | ReadStatusFlag | candidate | OverloadResolutionFailure |
| 1502 | ReadStatusFlag | candidate | OverloadResolutionFailure |
| 1504 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1421 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StatusItemConfiguration() |
| 1421 | local-declaration | 지역 변수를 선언합니다: var configuration = new StatusItemConfiguration(); |
| 1421 | variable-initializer | 변수의 초기값을 지정합니다: configuration = new StatusItemConfiguration() |
| 1422 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToAnalogInputStatusItem(analogInputNo) |
| 1422 | local-declaration | 지역 변수를 선언합니다: var analogInputItem = ToAnalogInputStatusItem(analogInputNo); |
| 1422 | variable-initializer | 변수의 초기값을 지정합니다: analogInputItem = ToAnalogInputStatusItem(analogInputNo) |
| 1423 | if | 조건에 따라 분기합니다: if (axis.AxisNo.HasValue) |
| 1425 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: configuration.Axis.Add(AxisStatusItem.PositionFeedback, axis.AxisNo.Value) |
| 1426 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: configuration.Axis.Add(AxisStatusItem.PositionCommand, axis.AxisNo.Value) |
| 1427 | if | 조건에 따라 분기합니다: if (readExtendedStatus) |
| 1429 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: configuration.Axis.Add(AxisStatusItem.AuxiliaryFeedback, axis.AxisNo.Value) |
| 1430 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: configuration.Axis.Add(AxisStatusItem.CurrentFeedback, axis.AxisNo.Value) |
| 1431 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: configuration.Axis.Add(AxisStatusItem.GalvoLaserOutputRaw, axis.AxisNo.Value) |
| 1432 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: configuration.Axis.Add(analogInputItem, axis.AxisNo.Value) |
| 1435 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: configuration.Axis.Add(AxisStatusItem.DriveStatus, axis.AxisNo.Value) |
| 1436 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: configuration.Axis.Add(AxisStatusItem.AxisFault, axis.AxisNo.Value) |
| 1437 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: configuration.Axis.Add(AxisStatusItem.AxisStatus, axis.AxisNo.Value) |
| 1439 | else | 앞 조건이 거짓인 경로입니다: else |
| 1441 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: configuration.Axis.Add(AxisStatusItem.PositionFeedback, axis.AxisName) |
| 1442 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: configuration.Axis.Add(AxisStatusItem.PositionCommand, axis.AxisName) |
| 1443 | if | 조건에 따라 분기합니다: if (readExtendedStatus) |
| 1445 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: configuration.Axis.Add(AxisStatusItem.AuxiliaryFeedback, axis.AxisName) |
| 1446 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: configuration.Axis.Add(AxisStatusItem.CurrentFeedback, axis.AxisName) |
| 1447 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: configuration.Axis.Add(AxisStatusItem.GalvoLaserOutputRaw, axis.AxisName) |
| 1448 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: configuration.Axis.Add(analogInputItem, axis.AxisName) |
| 1451 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: configuration.Axis.Add(AxisStatusItem.DriveStatus, axis.AxisName) |
| 1452 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: configuration.Axis.Add(AxisStatusItem.AxisFault, axis.AxisName) |
| 1453 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: configuration.Axis.Add(AxisStatusItem.AxisStatus, axis.AxisName) |
| 1456 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Status.GetStatusItems(configuration) |
| 1456 | local-declaration | 지역 변수를 선언합니다: var results = controller.Runtime.Status.GetStatusItems(configuration); |
| 1456 | variable-initializer | 변수의 초기값을 지정합니다: results = controller.Runtime.Status.GetStatusItems(configuration) |
| 1457 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToDouble(GetAxisStatusValue(results, AxisStatusItem.PositionFeedback, axis), CultureInfo.InvariantCulture) |
| 1457 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetAxisStatusValue(results, AxisStatusItem.PositionFeedback, axis) |
| 1457 | local-declaration | 지역 변수를 선언합니다: var feedback = Convert.ToDouble(GetAxisStatusValue(results, AxisStatusItem.PositionFeedback, axis), CultureInfo.InvariantCulture); |
| 1457 | variable-initializer | 변수의 초기값을 지정합니다: feedback = Convert.ToDouble(GetAxisStatusValue(results, AxisStatusItem.PositionFeedback, axis), CultureInfo.InvariantCulture) |
| 1458 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToDouble(GetAxisStatusValue(results, AxisStatusItem.PositionCommand, axis), CultureInfo.InvariantCulture) |
| 1458 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetAxisStatusValue(results, AxisStatusItem.PositionCommand, axis) |
| 1458 | local-declaration | 지역 변수를 선언합니다: var command = Convert.ToDouble(GetAxisStatusValue(results, AxisStatusItem.PositionCommand, axis), CultureInfo.InvariantCulture); |
| 1458 | variable-initializer | 변수의 초기값을 지정합니다: command = Convert.ToDouble(GetAxisStatusValue(results, AxisStatusItem.PositionCommand, axis), CultureInfo.InvariantCulture) |
| 1459 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToString(GetAxisStatusValue(results, AxisStatusItem.DriveStatus, axis), CultureInfo.InvariantCulture) |
| 1459 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetAxisStatusValue(results, AxisStatusItem.DriveStatus, axis) |
| 1459 | local-declaration | 지역 변수를 선언합니다: var driveStatus = Convert.ToString(GetAxisStatusValue(results, AxisStatusItem.DriveStatus, axis), CultureInfo.InvariantCulture) ?? ""; |
| 1459 | variable-initializer | 변수의 초기값을 지정합니다: driveStatus = Convert.ToString(GetAxisStatusValue(results, AxisStatusItem.DriveStatus, axis), CultureInfo.InvariantCulture) ?? "" |
| 1460 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToInt64(GetAxisStatusValue(results, AxisStatusItem.AxisFault, axis), CultureInfo.InvariantCulture) |
| 1460 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetAxisStatusValue(results, AxisStatusItem.AxisFault, axis) |
| 1460 | local-declaration | 지역 변수를 선언합니다: var fault = Convert.ToInt64(GetAxisStatusValue(results, AxisStatusItem.AxisFault, axis), CultureInfo.InvariantCulture); |
| 1460 | variable-initializer | 변수의 초기값을 지정합니다: fault = Convert.ToInt64(GetAxisStatusValue(results, AxisStatusItem.AxisFault, axis), CultureInfo.InvariantCulture) |
| 1461 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToString(GetAxisStatusValue(results, AxisStatusItem.AxisStatus, axis), CultureInfo.InvariantCulture) |
| 1461 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetAxisStatusValue(results, AxisStatusItem.AxisStatus, axis) |
| 1461 | local-declaration | 지역 변수를 선언합니다: var axisStatus = Convert.ToString(GetAxisStatusValue(results, AxisStatusItem.AxisStatus, axis), CultureInfo.InvariantCulture) ?? ""; |
| 1461 | variable-initializer | 변수의 초기값을 지정합니다: axisStatus = Convert.ToString(GetAxisStatusValue(results, AxisStatusItem.AxisStatus, axis), CultureInfo.InvariantCulture) ?? "" |
| 1462 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<string> { "OK", "AXIS", Sanitize(axisName), "FPOS", feedback.ToString("F6", CultureInfo.InvariantCulture), "CPOS", command.ToString("F6", CultureInfo.InvariantCulture) } |
| 1462 | local-declaration | 지역 변수를 선언합니다: var fields = new List<string> { "OK", "AXIS", Sanitize(axisName), "FPOS", feedback.ToString("F6", CultureInfo.InvariantCulture), "CPOS", command.ToString("F6", CultureInfo.InvariantCulture) }; |
| 1462 | variable-initializer | 변수의 초기값을 지정합니다: fields = new List<string> { "OK", "AXIS", Sanitize(axisName), "FPOS", feedback.ToString("F6", CultureInfo.InvariantCulture), "CPOS", command.ToString("F6", CultureInfo.InvariantCulture) } |
| 1466 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(axisName) |
| 1468 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: feedback.ToString("F6", CultureInfo.InvariantCulture) |
| 1470 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.ToString("F6", CultureInfo.InvariantCulture) |
| 1472 | if | 조건에 따라 분기합니다: if (readExtendedStatus) |
| 1474 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToDouble(GetAxisStatusValue(results, AxisStatusItem.AuxiliaryFeedback, axis), CultureInfo.InvariantCulture) |
| 1474 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetAxisStatusValue(results, AxisStatusItem.AuxiliaryFeedback, axis) |
| 1474 | local-declaration | 지역 변수를 선언합니다: var auxiliaryFeedback = Convert.ToDouble(GetAxisStatusValue(results, AxisStatusItem.AuxiliaryFeedback, axis), CultureInfo.InvariantCulture); |
| 1474 | variable-initializer | 변수의 초기값을 지정합니다: auxiliaryFeedback = Convert.ToDouble(GetAxisStatusValue(results, AxisStatusItem.AuxiliaryFeedback, axis), CultureInfo.InvariantCulture) |
| 1475 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToDouble(GetAxisStatusValue(results, AxisStatusItem.CurrentFeedback, axis), CultureInfo.InvariantCulture) |
| 1475 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetAxisStatusValue(results, AxisStatusItem.CurrentFeedback, axis) |
| 1475 | local-declaration | 지역 변수를 선언합니다: var currentFeedback = Convert.ToDouble(GetAxisStatusValue(results, AxisStatusItem.CurrentFeedback, axis), CultureInfo.InvariantCulture); |
| 1475 | variable-initializer | 변수의 초기값을 지정합니다: currentFeedback = Convert.ToDouble(GetAxisStatusValue(results, AxisStatusItem.CurrentFeedback, axis), CultureInfo.InvariantCulture) |
| 1476 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToDouble(GetAxisStatusValue(results, AxisStatusItem.GalvoLaserOutputRaw, axis), CultureInfo.InvariantCulture) |
| 1476 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetAxisStatusValue(results, AxisStatusItem.GalvoLaserOutputRaw, axis) |
| 1476 | local-declaration | 지역 변수를 선언합니다: var galvoLaserOutputRaw = Convert.ToDouble(GetAxisStatusValue(results, AxisStatusItem.GalvoLaserOutputRaw, axis), CultureInfo.InvariantCulture); |
| 1476 | variable-initializer | 변수의 초기값을 지정합니다: galvoLaserOutputRaw = Convert.ToDouble(GetAxisStatusValue(results, AxisStatusItem.GalvoLaserOutputRaw, axis), CultureInfo.InvariantCulture) |
| 1477 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadMotorTemperatureFromAnalogInput(results, analogInputItem, axis) |
| 1477 | local-declaration | 지역 변수를 선언합니다: var motorTemperature = ReadMotorTemperatureFromAnalogInput(results, analogInputItem, axis); |
| 1477 | variable-initializer | 변수의 초기값을 지정합니다: motorTemperature = ReadMotorTemperatureFromAnalogInput(results, analogInputItem, axis) |
| 1478 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields.AddRange([ "AUX", auxiliaryFeedback.ToString("F6", CultureInfo.InvariantCulture), "CURRENT", currentFeedback.ToString("F6", CultureInfo.InvariantCulture), "LASER_RAW", galvoLaserOutputRaw.ToString("F6", CultureInf… |
| 1480 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: auxiliaryFeedback.ToString("F6", CultureInfo.InvariantCulture) |
| 1482 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: currentFeedback.ToString("F6", CultureInfo.InvariantCulture) |
| 1484 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: galvoLaserOutputRaw.ToString("F6", CultureInfo.InvariantCulture) |
| 1486 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: analogInputNo.ToString(CultureInfo.InvariantCulture) |
| 1488 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: motorTemperature.ToString("F6", CultureInfo.InvariantCulture) |
| 1492 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields.AddRange([ "DRIVE", Sanitize(driveStatus), "FAULT", fault.ToString(CultureInfo.InvariantCulture), "HOME", Sanitize(axisStatus), "IN_POSITION", ReadStatusFlag(driveStatus, (long)DriveStatus.InPosition), "MOTION_DON… |
| 1494 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(driveStatus) |
| 1496 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fault.ToString(CultureInfo.InvariantCulture) |
| 1498 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(axisStatus) |
| 1500 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadStatusFlag(driveStatus, (long)DriveStatus.InPosition) |
| 1502 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadStatusFlag(axisStatus, (long)AxisStatus.MotionDone) |
| 1504 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(":", fields) |
| 1504 | return | 호출자에게 값 또는 제어를 반환합니다: return string.Join(":", fields); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadAxisStatus"]
 N0["L1423 if"]
 M -->|포함| N0
 N1["L1427 if"]
 N0 -->|포함| N1
 N2["L1439 else"]
 N0 -->|포함| N2
 N3["L1443 if"]
 N2 -->|포함| N3
 N4["L1472 if"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadStatusFlag` · L1507–1516

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1507–1516](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1507-L1516)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CAutomation1Comm.ReadStatusFlag(string, long) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |
| mask | long | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1509 | long.TryParse | resolved | bool long.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out long) |
| 1511 | Enum.TryParse<DriveStatus> | resolved | bool System.Enum.TryParse<DriveStatus>(string?, out DriveStatus) |
| 1513 | Enum.TryParse<AxisStatus> | resolved | bool System.Enum.TryParse<AxisStatus>(string?, out AxisStatus) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1509 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: long.TryParse(value, NumberStyles.Integer, CultureInfo.InvariantCulture, out var numeric) |
| 1509 | if | 조건에 따라 분기합니다: if (long.TryParse(value, NumberStyles.Integer, CultureInfo.InvariantCulture, out var numeric)) |
| 1510 | conditional-expression | 조건에 따라 결과식을 선택합니다: (numeric & mask) == mask ? "1" : "0" |
| 1510 | return | 호출자에게 값 또는 제어를 반환합니다: return (numeric & mask) == mask ? "1" : "0"; |
| 1511 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enum.TryParse<DriveStatus>(value, out var drive) |
| 1511 | if | 조건에 따라 분기합니다: if (Enum.TryParse<DriveStatus>(value, out var drive) && mask == (long)DriveStatus.InPosition) |
| 1512 | conditional-expression | 조건에 따라 결과식을 선택합니다: ((long)drive & mask) == mask ? "1" : "0" |
| 1512 | return | 호출자에게 값 또는 제어를 반환합니다: return ((long)drive & mask) == mask ? "1" : "0"; |
| 1513 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enum.TryParse<AxisStatus>(value, out var axis) |
| 1513 | if | 조건에 따라 분기합니다: if (Enum.TryParse<AxisStatus>(value, out var axis) && mask == (long)AxisStatus.MotionDone) |
| 1514 | conditional-expression | 조건에 따라 결과식을 선택합니다: ((long)axis & mask) == mask ? "1" : "0" |
| 1514 | return | 호출자에게 값 또는 제어를 반환합니다: return ((long)axis & mask) == mask ? "1" : "0"; |
| 1515 | return | 호출자에게 값 또는 제어를 반환합니다: return "UNKNOWN"; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadStatusFlag"]
 N0["L1509 if"]
 M -->|포함| N0
 N1["L1511 if"]
 M -->|포함| N1
 N2["L1513 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadMotorTemperatureFromAnalogInput` · L1518–1521

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1518–1521](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1518-L1521)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Interface.CAutomation1Comm.ReadMotorTemperatureFromAnalogInput(StatusItemResults, AxisStatusItem, Drilling.Common.Interface.CAutomation1Comm.CAutoAxis) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| results | StatusItemResults | None | False /  |
| analogInputItem | AxisStatusItem | None | False /  |
| axis | Drilling.Common.Interface.CAutomation1Comm.CAutoAxis | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1520 | Convert.ToDouble | resolved | double System.Convert.ToDouble(object?, System.IFormatProvider?) |
| 1520 | GetAxisStatusValue | resolved | object Drilling.Common.Interface.CAutomation1Comm.GetAxisStatusValue(StatusItemResults, AxisStatusItem, Drilling.Common.Interface.CAutomation1Comm.CAutoAxis) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1619 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1520 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToDouble(GetAxisStatusValue(results, analogInputItem, axis), CultureInfo.InvariantCulture) |
| 1520 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetAxisStatusValue(results, analogInputItem, axis) |
| 1520 | return | 호출자에게 값 또는 제어를 반환합니다: return Convert.ToDouble(GetAxisStatusValue(results, analogInputItem, axis), CultureInfo.InvariantCulture); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadAxisStatusAnalogInputNo` · L1523–1536

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1523–1536](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1523-L1536)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Interface.CAutomation1Comm.ReadAxisStatusAnalogInputNo(System.Collections.Generic.IReadOnlyList<string>, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| tokens | System.Collections.Generic.IReadOnlyList<string> | None | False /  |
| valueIndex | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1411–1411](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1411-L1411) | ReadAxisStatusAnalogInputNo | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1530 | tokens[valueIndex].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1535 | ReadAnalogInputNo | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadAnalogInputNo(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1553 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1525 | if | 조건에 따라 분기합니다: if (tokens.Count <= valueIndex) |
| 1527 | return | 호출자에게 값 또는 제어를 반환합니다: return 0; |
| 1530 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[valueIndex].Equals("TASK", StringComparison.OrdinalIgnoreCase) |
| 1530 | if | 조건에 따라 분기합니다: if (tokens[valueIndex].Equals("TASK", StringComparison.OrdinalIgnoreCase)) |
| 1532 | return | 호출자에게 값 또는 제어를 반환합니다: return 0; |
| 1535 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadAnalogInputNo(tokens[valueIndex]) |
| 1535 | return | 호출자에게 값 또는 제어를 반환합니다: return ReadAnalogInputNo(tokens[valueIndex]); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadAxisStatusAnalogInputNo"]
 N0["L1525 if"]
 M -->|포함| N0
 N1["L1530 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadAxisStatusExtendedFlag` · L1538–1551

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1538–1551](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1538-L1551)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CAutomation1Comm.ReadAxisStatusExtendedFlag(System.Collections.Generic.IReadOnlyList<string>, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| tokens | System.Collections.Generic.IReadOnlyList<string> | None | False /  |
| valueIndex | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1412–1412](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1412-L1412) | ReadAxisStatusExtendedFlag | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1545 | tokens[valueIndex].Equals | resolved | bool string.Equals(string?, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1540 | if | 조건에 따라 분기합니다: if (tokens.Count <= valueIndex) |
| 1542 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 1545 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[valueIndex].Equals("BASIC", StringComparison.OrdinalIgnoreCase) |
| 1545 | if | 조건에 따라 분기합니다: if (tokens[valueIndex].Equals("BASIC", StringComparison.OrdinalIgnoreCase)) |
| 1547 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1550 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadAxisStatusExtendedFlag"]
 N0["L1540 if"]
 M -->|포함| N0
 N1["L1545 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadAnalogInputNo` · L1553–1562

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1553–1562](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1553-L1562)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Interface.CAutomation1Comm.ReadAnalogInputNo(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1535–1535](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1535-L1535) | ReadAnalogInputNo | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1555 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(string, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1764 |
| 1558 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1555 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(value, "AIO") |
| 1555 | local-declaration | 지역 변수를 선언합니다: var analogInputNo = ReadInt(value, "AIO"); |
| 1555 | variable-initializer | 변수의 초기값을 지정합니다: analogInputNo = ReadInt(value, "AIO") |
| 1556 | if | 조건에 따라 분기합니다: if (analogInputNo < 0 &#124;&#124; analogInputNo > 3) |
| 1558 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Automation1 analog input number is out of range. AIO={analogInputNo}, Range=0~3") |
| 1558 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Automation1 analog input number is out of range. AIO={analogInputNo}, Range=0~3"); |
| 1561 | return | 호출자에게 값 또는 제어를 반환합니다: return analogInputNo; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadAnalogInputNo"]
 N0["L1556 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ToAnalogInputStatusItem` · L1564–1579

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1564–1579](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1564-L1579)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | AxisStatusItem Drilling.Common.Interface.CAutomation1Comm.ToAnalogInputStatusItem(int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | AxisStatusItem |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| analogInputNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1422–1422](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1422-L1422) | ToAnalogInputStatusItem | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1577 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1566 | switch | 값에 따라 분기합니다: switch (analogInputNo) |
| 1568 | case | 분기값/패턴의 구간입니다: case 0: |
| 1569 | return | 호출자에게 값 또는 제어를 반환합니다: return AxisStatusItem.AnalogInput0; |
| 1570 | case | 분기값/패턴의 구간입니다: case 1: |
| 1571 | return | 호출자에게 값 또는 제어를 반환합니다: return AxisStatusItem.AnalogInput1; |
| 1572 | case | 분기값/패턴의 구간입니다: case 2: |
| 1573 | return | 호출자에게 값 또는 제어를 반환합니다: return AxisStatusItem.AnalogInput2; |
| 1574 | case | 분기값/패턴의 구간입니다: case 3: |
| 1575 | return | 호출자에게 값 또는 제어를 반환합니다: return AxisStatusItem.AnalogInput3; |
| 1576 | case | 분기값/패턴의 구간입니다: default: |
| 1577 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Automation1 analog input number is out of range. AIO={analogInputNo}, Range=0~3") |
| 1577 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Automation1 analog input number is out of range. AIO={analogInputNo}, Range=0~3"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ToAnalogInputStatusItem"]
 N0["L1566 switch"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateAxisReference` · L1581–1595

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1581–1595](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1581-L1595)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.CAutomation1Comm.CAutoAxis Drilling.Common.Interface.CAutomation1Comm.CreateAxisReference(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.Common.Interface.CAutomation1Comm.CAutoAxis |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1280–1280](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1280-L1280) | CreateAxisReference | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1583 | value.Trim | resolved | string string.Trim() |
| 1584 | int.TryParse | resolved | bool int.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out int) |
| 1586 | new CAutoAxis | resolved | Drilling.Common.Interface.CAutomation1Comm.CAutoAxis.CAutoAxis(string, int?) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1824 |
| 1589 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1591 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1594 | new CAutoAxis | resolved | Drilling.Common.Interface.CAutomation1Comm.CAutoAxis.CAutoAxis(string, int?) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1824 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1583 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim() |
| 1583 | local-declaration | 지역 변수를 선언합니다: var axisName = value.Trim(); |
| 1583 | variable-initializer | 변수의 초기값을 지정합니다: axisName = value.Trim() |
| 1584 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(axisName, NumberStyles.Integer, CultureInfo.InvariantCulture, out var axisNo) |
| 1584 | if | 조건에 따라 분기합니다: if (int.TryParse(axisName, NumberStyles.Integer, CultureInfo.InvariantCulture, out var axisNo)) |
| 1586 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CAutoAxis(axisName, axisNo) |
| 1586 | return | 호출자에게 값 또는 제어를 반환합니다: return new CAutoAxis(axisName, axisNo); |
| 1589 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(axisName) |
| 1589 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(axisName)) |
| 1591 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Automation1 axis name is empty.") |
| 1591 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Automation1 axis name is empty."); |
| 1594 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CAutoAxis(axisName, null) |
| 1594 | return | 호출자에게 값 또는 제어를 반환합니다: return new CAutoAxis(axisName, null); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CreateAxisReference"]
 N0["L1584 if"]
 M -->|포함| N0
 N1["L1589 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteAxis` · L1597–1606

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1597–1606](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1597-L1606)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CAutomation1Comm.ExecuteAxis(Drilling.Common.Interface.CAutomation1Comm.CAutoAxis, System.Action<int>, System.Action<string>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | Drilling.Common.Interface.CAutomation1Comm.CAutoAxis | None | False /  |
| byNumber | System.Action<int> | None | False /  |
| byName | System.Action<string> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1367–1367](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1367-L1367) | ExecuteAxis | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1381–1381](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1381-L1381) | ExecuteAxis | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1384–1384](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1384-L1384) | ExecuteAxis | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1387–1387](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1387-L1387) | ExecuteAxis | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1390–1390](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1390-L1390) | ExecuteAxis | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1393–1393](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1393-L1393) | ExecuteAxis | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1396–1396](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1396-L1396) | ExecuteAxis | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1408–1408](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1408-L1408) | ExecuteAxis | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1601 | byNumber | resolved · 동적 구현 선택 가능 | void System.Action<int>.Invoke(int) |
| 1605 | byName | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1599 | if | 조건에 따라 분기합니다: if (axis.AxisNo.HasValue) |
| 1601 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: byNumber(axis.AxisNo.Value) |
| 1602 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1605 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: byName(axis.AxisName) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteAxis"]
 N0["L1599 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteAxis` · L1608–1617

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1608–1617](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1608-L1617)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CAutomation1Comm.ExecuteAxis(Drilling.Common.Interface.CAutomation1Comm.CAutoAxis, System.Action<int, double, double>, System.Action<string, double, double>, double, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | Drilling.Common.Interface.CAutomation1Comm.CAutoAxis | None | False /  |
| byNumber | System.Action<int, double, double> | None | False /  |
| byName | System.Action<string, double, double> | None | False /  |
| value | double | None | False /  |
| velocity | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1374–1374](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1374-L1374) | ExecuteAxis | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1376–1376](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1376-L1376) | ExecuteAxis | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1399–1399](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1399-L1399) | ExecuteAxis | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1402–1402](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1402-L1402) | ExecuteAxis | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1612 | byNumber | resolved · 동적 구현 선택 가능 | void System.Action<int, double, double>.Invoke(int, double, double) |
| 1616 | byName | resolved · 동적 구현 선택 가능 | void System.Action<string, double, double>.Invoke(string, double, double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1610 | if | 조건에 따라 분기합니다: if (axis.AxisNo.HasValue) |
| 1612 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: byNumber(axis.AxisNo.Value, value, velocity) |
| 1613 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1616 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: byName(axis.AxisName, value, velocity) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteAxis"]
 N0["L1610 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetAxisStatusValue` · L1619–1622

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1619–1622](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1619-L1622)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | object Drilling.Common.Interface.CAutomation1Comm.GetAxisStatusValue(StatusItemResults, AxisStatusItem, Drilling.Common.Interface.CAutomation1Comm.CAutoAxis) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | object |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| results | StatusItemResults | None | False /  |
| item | AxisStatusItem | None | False /  |
| axis | Drilling.Common.Interface.CAutomation1Comm.CAutoAxis | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1520–1520](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1520-L1520) | GetAxisStatusValue | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1621 | conditional-expression | 조건에 따라 결과식을 선택합니다: axis.AxisNo.HasValue ? results.Axis[item, axis.AxisNo.Value].Value : results.Axis[item, axis.AxisName].Value |
| 1621 | return | 호출자에게 값 또는 제어를 반환합니다: return axis.AxisNo.HasValue ? results.Axis[item, axis.AxisNo.Value].Value : results.Axis[item, axis.AxisName].Value; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteIoFunction` · L1624–1651

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1624–1651](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1624-L1651)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CAutomation1Comm.ExecuteIoFunction(Controller, System.Collections.Generic.IReadOnlyList<string>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| controller | Controller | None | False /  |
| tokens | System.Collections.Generic.IReadOnlyList<string> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:707–707](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L707-L707) | ExecuteIoFunction | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1628 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1632 | ParseIoAddress | resolved | (int AxisNo, int BitNo, bool IsOutput) Drilling.Common.Interface.CAutomation1Comm.ParseIoAddress(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1789 |
| 1633 | tokens[2].ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 1636 | ReadIo | resolved | string Drilling.Common.Interface.CAutomation1Comm.ReadIo(Controller, string, int, int, bool) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1653 |
| 1641 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1646 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1649 | controller.Runtime.Commands.IO.DigitalOutputSet | unresolved | None |
| 1650 | Sanitize | resolved | string Drilling.Common.Interface.CAutomation1Comm.Sanitize(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1803 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1626 | if | 조건에 따라 분기합니다: if (tokens.Count < 3) |
| 1628 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Automation1 IO command is invalid.") |
| 1628 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Automation1 IO command is invalid."); |
| 1631 | local-declaration | 지역 변수를 선언합니다: var address = tokens[1]; |
| 1631 | variable-initializer | 변수의 초기값을 지정합니다: address = tokens[1] |
| 1632 | assignment | 값을 대상에 대입합니다: var(axisNo, bitNo, isOutput) = ParseIoAddress(address) |
| 1632 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ParseIoAddress(address) |
| 1633 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[2].ToUpperInvariant() |
| 1633 | local-declaration | 지역 변수를 선언합니다: var command = tokens[2].ToUpperInvariant(); |
| 1633 | variable-initializer | 변수의 초기값을 지정합니다: command = tokens[2].ToUpperInvariant() |
| 1634 | if | 조건에 따라 분기합니다: if (command == "READ") |
| 1636 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadIo(controller, address, axisNo, bitNo, isOutput) |
| 1636 | return | 호출자에게 값 또는 제어를 반환합니다: return ReadIo(controller, address, axisNo, bitNo, isOutput); |
| 1639 | if | 조건에 따라 분기합니다: if (command is not ("ON" or "OFF")) |
| 1641 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Automation1 IO command is unknown: {command}") |
| 1641 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Automation1 IO command is unknown: {command}"); |
| 1644 | if | 조건에 따라 분기합니다: if (!isOutput) |
| 1646 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Automation1 IO output command can use DO/Y address only: {address}") |
| 1646 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Automation1 IO output command can use DO/Y address only: {address}"); |
| 1649 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.IO.DigitalOutputSet(axisNo, bitNo, command == "ON" ? 1 : 0) |
| 1649 | conditional-expression | 조건에 따라 결과식을 선택합니다: command == "ON" ? 1 : 0 |
| 1650 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(address) |
| 1650 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:IO:{Sanitize(address)}:{command}"; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteIoFunction"]
 N0["L1626 if"]
 M -->|포함| N0
 N1["L1634 if"]
 M -->|포함| N1
 N2["L1639 if"]
 M -->|포함| N2
 N3["L1644 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadIo` · L1653–1662

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1653–1662](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1653-L1662)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CAutomation1Comm.ReadIo(Controller, string, int, int, bool) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| controller | Controller | None | False /  |
| address | string | None | False /  |
| axisNo | int | None | False /  |
| bitNo | int | None | False /  |
| isOutput | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1636–1636](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1636-L1636) | ReadIo | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1656 | new StatusItemConfiguration | unresolved | None |
| 1657 | configuration.Axis.Add | unresolved | None |
| 1658 | controller.Runtime.Status.GetStatusItems | unresolved | None |
| 1659 | Convert.ToInt64 | candidate | OverloadResolutionFailure |
| 1661 | Sanitize | resolved | string Drilling.Common.Interface.CAutomation1Comm.Sanitize(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1803 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1655 | conditional-expression | 조건에 따라 결과식을 선택합니다: isOutput ? AxisStatusItem.DigitalOutput : AxisStatusItem.DigitalInput |
| 1655 | local-declaration | 지역 변수를 선언합니다: var statusItem = isOutput ? AxisStatusItem.DigitalOutput : AxisStatusItem.DigitalInput; |
| 1655 | variable-initializer | 변수의 초기값을 지정합니다: statusItem = isOutput ? AxisStatusItem.DigitalOutput : AxisStatusItem.DigitalInput |
| 1656 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StatusItemConfiguration() |
| 1656 | local-declaration | 지역 변수를 선언합니다: var configuration = new StatusItemConfiguration(); |
| 1656 | variable-initializer | 변수의 초기값을 지정합니다: configuration = new StatusItemConfiguration() |
| 1657 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: configuration.Axis.Add(statusItem, axisNo) |
| 1658 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Status.GetStatusItems(configuration) |
| 1658 | local-declaration | 지역 변수를 선언합니다: var results = controller.Runtime.Status.GetStatusItems(configuration); |
| 1658 | variable-initializer | 변수의 초기값을 지정합니다: results = controller.Runtime.Status.GetStatusItems(configuration) |
| 1659 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToInt64(results.Axis[statusItem, axisNo].Value, CultureInfo.InvariantCulture) |
| 1659 | local-declaration | 지역 변수를 선언합니다: var maskValue = Convert.ToInt64(results.Axis[statusItem, axisNo].Value, CultureInfo.InvariantCulture); |
| 1659 | variable-initializer | 변수의 초기값을 지정합니다: maskValue = Convert.ToInt64(results.Axis[statusItem, axisNo].Value, CultureInfo.InvariantCulture) |
| 1660 | local-declaration | 지역 변수를 선언합니다: var isOn = (maskValue & (1L << bitNo)) != 0; |
| 1660 | variable-initializer | 변수의 초기값을 지정합니다: isOn = (maskValue & (1L << bitNo)) != 0 |
| 1661 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(address) |
| 1661 | conditional-expression | 조건에 따라 결과식을 선택합니다: isOn ? "ON" : "OFF" |
| 1661 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:IO:{Sanitize(address)}:{(isOn ? "ON" : "OFF")}"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteSystemFunction` · L1664–1683

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1664–1683](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1664-L1683)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CAutomation1Comm.ExecuteSystemFunction(Controller, System.Collections.Generic.IReadOnlyList<string>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| controller | Controller | None | False /  |
| tokens | System.Collections.Generic.IReadOnlyList<string> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:695–695](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L695-L695) | ExecuteSystemFunction | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1668 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1671 | tokens[1].ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 1675 | string.Join | candidate | OverloadResolutionFailure |
| 1675 | controller.Runtime.Axes.Select | unresolved | None |
| 1675 | Uri.EscapeDataString | candidate | OverloadResolutionFailure |
| 1677 | ReadProcessorUsage | resolved | string Drilling.Common.Interface.CAutomation1Comm.ReadProcessorUsage(Controller) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1691 |
| 1679 | ResetController | resolved | string Drilling.Common.Interface.CAutomation1Comm.ResetController(Controller) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1685 |
| 1681 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1666 | if | 조건에 따라 분기합니다: if (tokens.Count < 2) |
| 1668 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Automation1 system command is invalid.") |
| 1668 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Automation1 system command is invalid."); |
| 1671 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[1].ToUpperInvariant() |
| 1671 | local-declaration | 지역 변수를 선언합니다: var command = tokens[1].ToUpperInvariant(); |
| 1671 | variable-initializer | 변수의 초기값을 지정합니다: command = tokens[1].ToUpperInvariant() |
| 1672 | switch | 값에 따라 분기합니다: switch (command) |
| 1674 | case | 분기값/패턴의 구간입니다: case "AXES": |
| 1675 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(",", controller.Runtime.Axes.Select(axis => Uri.EscapeDataString(axis.AxisName))) |
| 1675 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Axes.Select(axis => Uri.EscapeDataString(axis.AxisName)) |
| 1675 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Uri.EscapeDataString(axis.AxisName) |
| 1675 | return | 호출자에게 값 또는 제어를 반환합니다: return "OK:AXES:" + string.Join(",", controller.Runtime.Axes.Select(axis => Uri.EscapeDataString(axis.AxisName))); |
| 1676 | case | 분기값/패턴의 구간입니다: case "PROCESSOR_USAGE": |
| 1677 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadProcessorUsage(controller) |
| 1677 | return | 호출자에게 값 또는 제어를 반환합니다: return ReadProcessorUsage(controller); |
| 1678 | case | 분기값/패턴의 구간입니다: case "RESET": |
| 1679 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResetController(controller) |
| 1679 | return | 호출자에게 값 또는 제어를 반환합니다: return ResetController(controller); |
| 1680 | case | 분기값/패턴의 구간입니다: default: |
| 1681 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Automation1 system command is unknown: {command}") |
| 1681 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Automation1 system command is unknown: {command}"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteSystemFunction"]
 N0["L1666 if"]
 M -->|포함| N0
 N1["L1672 switch"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResetController` · L1685–1689

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1685–1689](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1685-L1689)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CAutomation1Comm.ResetController(Controller) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| controller | Controller | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1679–1679](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1679-L1679) | ResetController | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1687 | controller.Reset | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1687 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Reset() |
| 1688 | return | 호출자에게 값 또는 제어를 반환합니다: return "OK:SYSTEM:RESET"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadProcessorUsage` · L1691–1698

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1691–1698](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1691-L1698)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CAutomation1Comm.ReadProcessorUsage(Controller) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| controller | Controller | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1677–1677](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1677-L1677) | ReadProcessorUsage | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1693 | new StatusItemConfiguration | unresolved | None |
| 1694 | configuration.System.Add | unresolved | None |
| 1695 | controller.Runtime.Status.GetStatusItems | unresolved | None |
| 1696 | Convert.ToDouble | candidate | OverloadResolutionFailure |
| 1697 | usage.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1693 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StatusItemConfiguration() |
| 1693 | local-declaration | 지역 변수를 선언합니다: var configuration = new StatusItemConfiguration(); |
| 1693 | variable-initializer | 변수의 초기값을 지정합니다: configuration = new StatusItemConfiguration() |
| 1694 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: configuration.System.Add(SystemStatusItem.EstimatedProcessorUsage) |
| 1695 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Status.GetStatusItems(configuration) |
| 1695 | local-declaration | 지역 변수를 선언합니다: var results = controller.Runtime.Status.GetStatusItems(configuration); |
| 1695 | variable-initializer | 변수의 초기값을 지정합니다: results = controller.Runtime.Status.GetStatusItems(configuration) |
| 1696 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToDouble(results.System[SystemStatusItem.EstimatedProcessorUsage].Value, CultureInfo.InvariantCulture) |
| 1696 | local-declaration | 지역 변수를 선언합니다: var usage = Convert.ToDouble(results.System[SystemStatusItem.EstimatedProcessorUsage].Value, CultureInfo.InvariantCulture); |
| 1696 | variable-initializer | 변수의 초기값을 지정합니다: usage = Convert.ToDouble(results.System[SystemStatusItem.EstimatedProcessorUsage].Value, CultureInfo.InvariantCulture) |
| 1697 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: usage.ToString("F3", CultureInfo.InvariantCulture) |
| 1697 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:SYSTEM:PROCESSOR_USAGE:{usage.ToString("F3", CultureInfo.InvariantCulture)}"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteStatus` · L1700–1707

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1700–1707](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1700-L1707)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CAutomation1Comm.ExecuteStatus(Controller) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| controller | Controller | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:679–679](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L679-L679) | ExecuteStatus | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1706 | Sanitize | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1702 | local-declaration | 지역 변수를 선언합니다: var host = controller.Information.Host ?? ""; |
| 1702 | variable-initializer | 변수의 초기값을 지정합니다: host = controller.Information.Host ?? "" |
| 1703 | local-declaration | 지역 변수를 선언합니다: var port = controller.Information.Port; |
| 1703 | variable-initializer | 변수의 초기값을 지정합니다: port = controller.Information.Port |
| 1704 | conditional-expression | 조건에 따라 결과식을 선택합니다: controller.IsRunning ? controller.Runtime.Tasks.Count : 0 |
| 1704 | local-declaration | 지역 변수를 선언합니다: var taskCount = controller.IsRunning ? controller.Runtime.Tasks.Count : 0; |
| 1704 | variable-initializer | 변수의 초기값을 지정합니다: taskCount = controller.IsRunning ? controller.Runtime.Tasks.Count : 0 |
| 1705 | conditional-expression | 조건에 따라 결과식을 선택합니다: controller.IsRunning ? controller.Runtime.Axes.Count : 0 |
| 1705 | local-declaration | 지역 변수를 선언합니다: var axisCount = controller.IsRunning ? controller.Runtime.Axes.Count : 0; |
| 1705 | variable-initializer | 변수의 초기값을 지정합니다: axisCount = controller.IsRunning ? controller.Runtime.Axes.Count : 0 |
| 1706 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(host) |
| 1706 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:STATUS:{Sanitize(host)}:{port}:{controller.IsRunning}:{taskCount}:{axisCount}"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EnsureController` · L1709–1722

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1709–1722](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1709-L1722)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Controller Drilling.Common.Interface.CAutomation1Comm.EnsureController() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Controller |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L101-L101) | EnsureController | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1713 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1718 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1711 | if | 조건에 따라 분기합니다: if (_controller is null) |
| 1713 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Automation1 is not connected.") |
| 1713 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Automation1 is not connected."); |
| 1716 | if | 조건에 따라 분기합니다: if (!_controller.IsRunning) |
| 1718 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Automation1 controller is not running.") |
| 1718 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Automation1 controller is not running."); |
| 1721 | return | 호출자에게 값 또는 제어를 반환합니다: return _controller; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["EnsureController"]
 N0["L1711 if"]
 M -->|포함| N0
 N1["L1716 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CloseController` · L1724–1743

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1724–1743](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1724-L1743)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CAutomation1Comm.CloseController() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:46–46](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L46-L46) | CloseController | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L66-L66) | CloseController | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:623–623](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L623-L623) | CloseController | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:640–640](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L640-L640) | CloseController | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:652–652](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L652-L652) | CloseController | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1733 | _controller.Disconnect | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1726 | if | 조건에 따라 분기합니다: if (_controller is null) |
| 1728 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1731 | try | 예외 처리 범위입니다: try |
| 1733 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _controller.Disconnect() |
| 1735 | catch | 지정 예외를 처리합니다: catch  |
| 1739 | finally | 종료 정리 구간입니다: finally |
| 1741 | assignment | 값을 대상에 대입합니다: _controller = null |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CloseController"]
 N0["L1726 if"]
 M -->|포함| N0
 N1["L1731 try"]
 M -->|포함| N1
 N2["L1735 catch"]
 N1 -->|포함| N2
 N3["L1739 finally"]
 N1 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValidateTask` · L1745–1752

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1745–1752](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1745-L1752)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CAutomation1Comm.ValidateTask(Controller, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| controller | Controller | None | False /  |
| taskIndex | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:799–799](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L799-L799) | ValidateTask | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:826–826](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L826-L826) | ValidateTask | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:850–850](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L850-L850) | ValidateTask | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:869–869](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L869-L869) | ValidateTask | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:894–894](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L894-L894) | ValidateTask | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:984–984](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L984-L984) | ValidateTask | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1250–1250](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1250-L1250) | ValidateTask | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1257–1257](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1257-L1257) | ValidateTask | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1265–1265](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1265-L1265) | ValidateTask | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1750 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1747 | local-declaration | 지역 변수를 선언합니다: var taskCount = controller.Runtime.Tasks.Count; |
| 1747 | variable-initializer | 변수의 초기값을 지정합니다: taskCount = controller.Runtime.Tasks.Count |
| 1748 | if | 조건에 따라 분기합니다: if (taskIndex <= 0 &#124;&#124; taskIndex > taskCount) |
| 1750 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Automation1 task index is out of range. Task={taskIndex}, Range=1~{taskCount}") |
| 1750 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Automation1 task index is out of range. Task={taskIndex}, Range=1~{taskCount}"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ValidateTask"]
 N0["L1748 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SplitColon` · L1754–1757

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1754–1757](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1754-L1757)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string[] Drilling.Common.Interface.CAutomation1Comm.SplitColon(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string[] |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:396–396](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L396-L396) | SplitColon | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:402–402](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L402-L402) | SplitColon | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:414–414](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L414-L414) | SplitColon | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:420–420](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L420-L420) | SplitColon | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:521–521](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L521-L521) | SplitColon | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:536–536](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L536-L536) | SplitColon | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:574–574](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L574-L574) | SplitColon | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:695–695](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L695-L695) | SplitColon | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:703–703](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L703-L703) | SplitColon | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:704–704](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L704-L704) | SplitColon | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:707–707](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L707-L707) | SplitColon | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:773–773](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L773-L773) | SplitColon | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1756 | value.Split | resolved | string[] string.Split(char, System.StringSplitOptions) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1756 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Split(':', StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries) |
| 1756 | return | 호출자에게 값 또는 제어를 반환합니다: return value.Split(':', StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SplitPipe` · L1759–1762

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1759–1762](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1759-L1762)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string[] Drilling.Common.Interface.CAutomation1Comm.SplitPipe(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string[] |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:221–221](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L221-L221) | SplitPipe | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:390–390](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L390-L390) | SplitPipe | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:410–410](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L410-L410) | SplitPipe | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:461–461](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L461-L461) | SplitPipe | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:496–496](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L496-L496) | SplitPipe | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:510–510](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L510-L510) | SplitPipe | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:532–532](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L532-L532) | SplitPipe | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:553–553](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L553-L553) | SplitPipe | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:565–565](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L565-L565) | SplitPipe | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:705–705](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L705-L705) | SplitPipe | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:706–706](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L706-L706) | SplitPipe | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:733–733](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L733-L733) | SplitPipe | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:757–757](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L757-L757) | SplitPipe | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:791–791](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L791-L791) | SplitPipe | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1912–1912](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1912-L1912) | SplitPipe | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1761 | value.Split | resolved | string[] string.Split(char, System.StringSplitOptions) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1761 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Split('&#124;', StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries) |
| 1761 | return | 호출자에게 값 또는 제어를 반환합니다: return value.Split('&#124;', StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadInt` · L1764–1767

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1764–1767](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1764-L1767)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(string, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |
| fieldName | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:226–226](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L226-L226) | ReadInt | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:577–577](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L577-L577) | ReadInt | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:727–727](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L727-L727) | ReadInt | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:779–779](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L779-L779) | ReadInt | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1285–1285](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1285-L1285) | ReadInt | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1555–1555](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1555-L1555) | ReadInt | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1771–1771](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1771-L1771) | ReadInt | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1766 | int.TryParse | resolved | bool int.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out int) |
| 1766 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1766 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(value, NumberStyles.Integer, CultureInfo.InvariantCulture, out var result) |
| 1766 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Automation1 {fieldName} value is invalid: {value}") |
| 1766 | conditional-expression | 조건에 따라 결과식을 선택합니다: int.TryParse(value, NumberStyles.Integer, CultureInfo.InvariantCulture, out var result) ? result : throw new InvalidOperationException($"Automation1 {fieldName} value is invalid: {value}") |
| 1766 | return | 호출자에게 값 또는 제어를 반환합니다: return int.TryParse(value, NumberStyles.Integer, CultureInfo.InvariantCulture, out var result) ? result : throw new InvalidOperationException($"Automation1 {fieldName} value is invalid: {value}"); |
| 1766 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Automation1 {fieldName} value is invalid: {value}") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadInt` · L1769–1772

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1769–1772](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1769-L1772)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(System.Collections.Generic.IReadOnlyList<string>, int, int, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| values | System.Collections.Generic.IReadOnlyList<string> | None | False /  |
| index | int | None | False /  |
| defaultValue | int | None | False /  |
| fieldName | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:229–229](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L229-L229) | ReadInt | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:556–556](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L556-L556) | ReadInt | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:568–568](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L568-L568) | ReadInt | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:748–748](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L748-L748) | ReadInt | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:749–749](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L749-L749) | ReadInt | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:764–764](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L764-L764) | ReadInt | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:797–797](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L797-L797) | ReadInt | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:824–824](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L824-L824) | ReadInt | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:847–847](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L847-L847) | ReadInt | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:864–864](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L864-L864) | ReadInt | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:866–866](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L866-L866) | ReadInt | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:867–867](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L867-L867) | ReadInt | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:868–868](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L868-L868) | ReadInt | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:880–880](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L880-L880) | ReadInt | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:881–881](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L881-L881) | ReadInt | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:882–882](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L882-L882) | ReadInt | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:887–887](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L887-L887) | ReadInt | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1771 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1771 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(string, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1764 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1771 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(values[index]) |
| 1771 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(values[index], fieldName) |
| 1771 | conditional-expression | 조건에 따라 결과식을 선택합니다: values.Count <= index &#124;&#124; string.IsNullOrWhiteSpace(values[index]) ? defaultValue : ReadInt(values[index], fieldName) |
| 1771 | return | 호출자에게 값 또는 제어를 반환합니다: return values.Count <= index &#124;&#124; string.IsNullOrWhiteSpace(values[index]) ? defaultValue : ReadInt(values[index], fieldName); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadDouble` · L1774–1782

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1774–1782](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1774-L1782)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Interface.CAutomation1Comm.ReadDouble(System.Collections.Generic.IReadOnlyList<string>, int, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| values | System.Collections.Generic.IReadOnlyList<string> | None | False /  |
| index | int | None | False /  |
| fieldName | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1366–1366](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1366-L1366) | ReadDouble | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1371–1371](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1371-L1371) | ReadDouble | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1372–1372](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1372-L1372) | ReadDouble | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1399–1399](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1399-L1399) | ReadDouble | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1402–1402](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1402-L1402) | ReadDouble | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1786–1786](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1786-L1786) | ReadDouble | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1877–1877](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1877-L1877) | ReadDouble | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1776 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 1778 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1776 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(values[index], NumberStyles.Float, CultureInfo.InvariantCulture, out var result) |
| 1776 | if | 조건에 따라 분기합니다: if (values.Count <= index &#124;&#124; !double.TryParse(values[index], NumberStyles.Float, CultureInfo.InvariantCulture, out var result)) |
| 1778 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Automation1 {fieldName} value is invalid.") |
| 1778 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Automation1 {fieldName} value is invalid."); |
| 1781 | return | 호출자에게 값 또는 제어를 반환합니다: return result; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadDouble"]
 N0["L1776 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadDouble` · L1784–1787

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1784–1787](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1784-L1787)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Interface.CAutomation1Comm.ReadDouble(System.Collections.Generic.IReadOnlyList<string>, int, double, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| values | System.Collections.Generic.IReadOnlyList<string> | None | False /  |
| index | int | None | False /  |
| defaultValue | double | None | False /  |
| fieldName | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1399–1399](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1399-L1399) | ReadDouble | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1402–1402](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1402-L1402) | ReadDouble | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1786 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1786 | ReadDouble | resolved | double Drilling.Common.Interface.CAutomation1Comm.ReadDouble(System.Collections.Generic.IReadOnlyList<string>, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1774 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1786 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(values[index]) |
| 1786 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(values, index, fieldName) |
| 1786 | conditional-expression | 조건에 따라 결과식을 선택합니다: values.Count <= index &#124;&#124; string.IsNullOrWhiteSpace(values[index]) ? defaultValue : ReadDouble(values, index, fieldName) |
| 1786 | return | 호출자에게 값 또는 제어를 반환합니다: return values.Count <= index &#124;&#124; string.IsNullOrWhiteSpace(values[index]) ? defaultValue : ReadDouble(values, index, fieldName); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ParseIoAddress` · L1789–1801

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1789–1801](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1789-L1801)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (int AxisNo, int BitNo, bool IsOutput) Drilling.Common.Interface.CAutomation1Comm.ParseIoAddress(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | (int AxisNo, int BitNo, bool IsOutput) |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| address | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1632–1632](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1632-L1632) | ParseIoAddress | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1791 | address.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 1791 | address.Trim | resolved | string string.Trim() |
| 1792 | normalized.StartsWith | resolved | bool string.StartsWith(char) |
| 1792 | normalized.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 1793 | normalized.Replace("AXIS", "", StringComparison.OrdinalIgnoreCase).Replace("A", "", StringComparison.OrdinalIgnoreCase).Replace("DO", "", StringComparison.OrdinalIgnoreCase).Replace("DI", "", StringComparison.OrdinalIgnoreCase).Replace("Y", "", StringComparison.OrdinalIgnoreCase).Replace | resolved | string string.Replace(string, string?, System.StringComparison) |
| 1793 | normalized.Replace("AXIS", "", StringComparison.OrdinalIgnoreCase).Replace("A", "", StringComparison.OrdinalIgnoreCase).Replace("DO", "", StringComparison.OrdinalIgnoreCase).Replace("DI", "", StringComparison.OrdinalIgnoreCase).Replace | resolved | string string.Replace(string, string?, System.StringComparison) |
| 1793 | normalized.Replace("AXIS", "", StringComparison.OrdinalIgnoreCase).Replace("A", "", StringComparison.OrdinalIgnoreCase).Replace("DO", "", StringComparison.OrdinalIgnoreCase).Replace | resolved | string string.Replace(string, string?, System.StringComparison) |
| 1793 | normalized.Replace("AXIS", "", StringComparison.OrdinalIgnoreCase).Replace("A", "", StringComparison.OrdinalIgnoreCase).Replace | resolved | string string.Replace(string, string?, System.StringComparison) |
| 1793 | normalized.Replace("AXIS", "", StringComparison.OrdinalIgnoreCase).Replace | resolved | string string.Replace(string, string?, System.StringComparison) |
| 1793 | normalized.Replace | resolved | string string.Replace(string, string?, System.StringComparison) |
| 1794 | normalized.Split | resolved | string[] string.Split(char[]?, System.StringSplitOptions) |
| 1795 | int.TryParse | resolved | bool int.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out int) |
| 1795 | int.TryParse | resolved | bool int.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out int) |
| 1797 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1791 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: address.Trim().ToUpperInvariant() |
| 1791 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: address.Trim() |
| 1791 | local-declaration | 지역 변수를 선언합니다: var normalized = address.Trim().ToUpperInvariant(); |
| 1791 | variable-initializer | 변수의 초기값을 지정합니다: normalized = address.Trim().ToUpperInvariant() |
| 1792 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: normalized.StartsWith('Y') |
| 1792 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: normalized.Contains("DO", StringComparison.Ordinal) |
| 1792 | local-declaration | 지역 변수를 선언합니다: var isOutput = normalized.StartsWith('Y') &#124;&#124; normalized.Contains("DO", StringComparison.Ordinal); |
| 1792 | variable-initializer | 변수의 초기값을 지정합니다: isOutput = normalized.StartsWith('Y') &#124;&#124; normalized.Contains("DO", StringComparison.Ordinal) |
| 1793 | assignment | 값을 대상에 대입합니다: normalized = normalized.Replace("AXIS", "", StringComparison.OrdinalIgnoreCase).Replace("A", "", StringComparison.OrdinalIgnoreCase).Replace("DO", "", StringComparison.OrdinalIgnoreCase).Replace("DI", "", StringComparison.OrdinalI |
| 1793 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: normalized.Replace("AXIS", "", StringComparison.OrdinalIgnoreCase).Replace("A", "", StringComparison.OrdinalIgnoreCase).Replace("DO", "", StringComparison.OrdinalIgnoreCase).Replace("DI", "", StringComparison.OrdinalIgno… |
| 1793 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: normalized.Replace("AXIS", "", StringComparison.OrdinalIgnoreCase).Replace("A", "", StringComparison.OrdinalIgnoreCase).Replace("DO", "", StringComparison.OrdinalIgnoreCase).Replace("DI", "", StringComparison.OrdinalIgno… |
| 1793 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: normalized.Replace("AXIS", "", StringComparison.OrdinalIgnoreCase).Replace("A", "", StringComparison.OrdinalIgnoreCase).Replace("DO", "", StringComparison.OrdinalIgnoreCase).Replace("DI", "", StringComparison.OrdinalIgno… |
| 1793 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: normalized.Replace("AXIS", "", StringComparison.OrdinalIgnoreCase).Replace("A", "", StringComparison.OrdinalIgnoreCase).Replace("DO", "", StringComparison.OrdinalIgnoreCase) |
| 1793 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: normalized.Replace("AXIS", "", StringComparison.OrdinalIgnoreCase).Replace("A", "", StringComparison.OrdinalIgnoreCase) |
| 1793 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: normalized.Replace("AXIS", "", StringComparison.OrdinalIgnoreCase) |
| 1794 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: normalized.Split(['.', ':', '/', ','], StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries) |
| 1794 | local-declaration | 지역 변수를 선언합니다: var parts = normalized.Split(['.', ':', '/', ','], StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries); |
| 1794 | variable-initializer | 변수의 초기값을 지정합니다: parts = normalized.Split(['.', ':', '/', ','], StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries) |
| 1795 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(parts[0], NumberStyles.Integer, CultureInfo.InvariantCulture, out var axisNo) |
| 1795 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(parts[1], NumberStyles.Integer, CultureInfo.InvariantCulture, out var bitNo) |
| 1795 | if | 조건에 따라 분기합니다: if (parts.Length < 2 &#124;&#124; !int.TryParse(parts[0], NumberStyles.Integer, CultureInfo.InvariantCulture, out var axisNo) &#124;&#124; !int.TryParse(parts[1], NumberStyles.Integer, CultureInfo.InvariantCulture, out var bitNo) &#124;&#124; axisNo < 0 …) |
| 1797 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Automation1 IO address is invalid: {address}. Use A0.DO1, A0.DI1, 0.1, or 0:1.") |
| 1797 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Automation1 IO address is invalid: {address}. Use A0.DO1, A0.DI1, 0.1, or 0:1."); |
| 1800 | return | 호출자에게 값 또는 제어를 반환합니다: return (axisNo, bitNo, isOutput); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ParseIoAddress"]
 N0["L1795 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Sanitize` · L1803–1806

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1803–1806](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1803-L1806)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CAutomation1Comm.Sanitize(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:97–97](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L97-L97) | Sanitize | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:814–814](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L814-L814) | Sanitize | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1117–1117](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1117-L1117) | Sanitize | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1117–1117](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1117-L1117) | Sanitize | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1117–1117](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1117-L1117) | Sanitize | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1379–1379](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1379-L1379) | Sanitize | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1382–1382](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1382-L1382) | Sanitize | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1385–1385](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1385-L1385) | Sanitize | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1388–1388](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1388-L1388) | Sanitize | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1391–1391](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1391-L1391) | Sanitize | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1394–1394](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1394-L1394) | Sanitize | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1397–1397](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1397-L1397) | Sanitize | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1400–1400](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1400-L1400) | Sanitize | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1403–1403](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1403-L1403) | Sanitize | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1406–1406](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1406-L1406) | Sanitize | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1409–1409](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1409-L1409) | Sanitize | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1466–1466](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1466-L1466) | Sanitize | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1650–1650](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1650-L1650) | Sanitize | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1661–1661](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1661-L1661) | Sanitize | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1810–1810](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1810-L1810) | Sanitize | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1810–1810](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1810-L1810) | Sanitize | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1805 | value.Replace(":", " ", StringComparison.Ordinal).Replace("\r", " ", StringComparison.Ordinal).Replace("\n", " ", StringComparison.Ordinal).Trim | resolved | string string.Trim() |
| 1805 | value.Replace(":", " ", StringComparison.Ordinal).Replace("\r", " ", StringComparison.Ordinal).Replace | resolved | string string.Replace(string, string?, System.StringComparison) |
| 1805 | value.Replace(":", " ", StringComparison.Ordinal).Replace | resolved | string string.Replace(string, string?, System.StringComparison) |
| 1805 | value.Replace | resolved | string string.Replace(string, string?, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1805 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Replace(":", " ", StringComparison.Ordinal).Replace("\r", " ", StringComparison.Ordinal).Replace("\n", " ", StringComparison.Ordinal).Trim() |
| 1805 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Replace(":", " ", StringComparison.Ordinal).Replace("\r", " ", StringComparison.Ordinal).Replace("\n", " ", StringComparison.Ordinal) |
| 1805 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Replace(":", " ", StringComparison.Ordinal).Replace("\r", " ", StringComparison.Ordinal) |
| 1805 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Replace(":", " ", StringComparison.Ordinal) |
| 1805 | return | 호출자에게 값 또는 제어를 반환합니다: return value.Replace(":", " ", StringComparison.Ordinal).Replace("\r", " ", StringComparison.Ordinal).Replace("\n", " ", StringComparison.Ordinal).Trim(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateErrorResponse` · L1808–1811

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1808–1811](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1808-L1811)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CAutomation1Comm.CreateErrorResponse(System.Exception) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| exception | System.Exception | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:143–143](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L143-L143) | CreateErrorResponse | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:348–348](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L348-L348) | CreateErrorResponse | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1810 | string.Join | resolved | string string.Join(string?, params System.ReadOnlySpan<string?>) |
| 1810 | Sanitize | resolved | string Drilling.Common.Interface.CAutomation1Comm.Sanitize(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1803 |
| 1810 | exception.GetType | resolved | System.Type System.Exception.GetType() |
| 1810 | Sanitize | resolved | string Drilling.Common.Interface.CAutomation1Comm.Sanitize(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1803 |
| 1810 | CreateErrorMessage | resolved | string Drilling.Common.Interface.CAutomation1Comm.CreateErrorMessage(System.Exception) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1813 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1810 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(":", "ERROR", "AUTOMATION1", Sanitize(exception.GetType().Name), Sanitize(CreateErrorMessage(exception))) |
| 1810 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(exception.GetType().Name) |
| 1810 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: exception.GetType() |
| 1810 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(CreateErrorMessage(exception)) |
| 1810 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateErrorMessage(exception) |
| 1810 | return | 호출자에게 값 또는 제어를 반환합니다: return string.Join(":", "ERROR", "AUTOMATION1", Sanitize(exception.GetType().Name), Sanitize(CreateErrorMessage(exception))); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateErrorMessage` · L1813–1822

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1813–1822](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1813-L1822)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CAutomation1Comm.CreateErrorMessage(System.Exception) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| exception | System.Exception | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1810–1810](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1810-L1810) | CreateErrorMessage | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1816 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1818 | exception.GetBaseException | resolved · 동적 구현 선택 가능 | System.Exception System.Exception.GetBaseException() |
| 1821 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1821 | exception.GetType | resolved | System.Type System.Exception.GetType() |
| 1821 | message.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1815 | local-declaration | 지역 변수를 선언합니다: var message = exception.Message; |
| 1815 | variable-initializer | 변수의 초기값을 지정합니다: message = exception.Message |
| 1816 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(message) |
| 1816 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(message)) |
| 1818 | assignment | 값을 대상에 대입합니다: message = exception.GetBaseException().Message |
| 1818 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: exception.GetBaseException() |
| 1821 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(message) |
| 1821 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: exception.GetType() |
| 1821 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: message.Trim() |
| 1821 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(message) ? exception.GetType().Name : message.Trim() |
| 1821 | return | 호출자에게 값 또는 제어를 반환합니다: return string.IsNullOrWhiteSpace(message) ? exception.GetType().Name : message.Trim(); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CreateErrorMessage"]
 N0["L1816 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CommandText` · L1826–1832

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1826–1832](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1826-L1832)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CAutomation1Comm.CAutoAxis.CommandText |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:81625:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CommandText` · L1828–1831

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1828–1831](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1828-L1831)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CAutomation1Comm.CAutoAxis.CommandText.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:81625:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1830 | AxisNo.Value.ToString | resolved | string int.ToString(System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1830 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AxisNo.Value.ToString(CultureInfo.InvariantCulture) |
| 1830 | conditional-expression | 조건에 따라 결과식을 선택합니다: AxisNo.HasValue ? AxisNo.Value.ToString(CultureInfo.InvariantCulture) : AxisName |
| 1830 | return | 호출자에게 값 또는 제어를 반환합니다: return AxisNo.HasValue ? AxisNo.Value.ToString(CultureInfo.InvariantCulture) : AxisName; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `FeedComplete` · L1849–1849

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1849–1849](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1849-L1849)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState.FeedComplete |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:82180:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_FeedComplete` · L1849–1849

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1849–1849](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1849-L1849)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState.FeedComplete.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:82180:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_FeedComplete` · L1849–1849

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1849–1849](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1849-L1849)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState.FeedComplete.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:82180:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteConfiguredHomeSpeedFunction` · L1856–1893

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1856–1893](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1856-L1893)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CAutomation1Comm.ExecuteConfiguredHomeSpeedFunction(Controller, System.Collections.Generic.IReadOnlyList<string>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| controller | Controller | None | False /  |
| tokens | System.Collections.Generic.IReadOnlyList<string> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:704–704](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L704-L704) | ExecuteConfiguredHomeSpeedFunction | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1859 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1860 | tokens[1].ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 1863 | tokens[2].Split(',', StringSplitOptions.None).Select(ValidateConfiguredHomeSpeedAxis).Distinct(StringComparer.OrdinalIgnoreCase).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1863 | tokens[2].Split(',', StringSplitOptions.None).Select(ValidateConfiguredHomeSpeedAxis).Distinct | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Distinct<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1863 | tokens[2].Split(',', StringSplitOptions.None).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Select<string, string>(System.Func<string, string>) |
| 1863 | tokens[2].Split | resolved | string[] string.Split(char, System.StringSplitOptions) |
| 1864 | controller.Configuration.Parameters.GetConfiguration | unresolved | None |
| 1865 | axes.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, > System.Collections.Generic.IEnumerable<string>.ToDictionary<string, string, >(System.Func<string, string>, System.Func<string, >, System.Collections.Generic.IEqualityComparer<string>?) |
| 1865 | ConfiguredHomeSpeedAxis | candidate | OverloadResolutionFailure |
| 1866 | axes.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, string> System.Collections.Generic.IEnumerable<string>.ToDictionary<string, string, string>(System.Func<string, string>, System.Func<string, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1868 | ConfiguredHomeSpeedAxis | candidate | OverloadResolutionFailure |
| 1868 | .Trim | unresolved | None |
| 1869 | string.IsNullOrEmpty | candidate | OverloadResolutionFailure |
| 1871 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: System.Collections.Generic.Dictionary<string, > Values, System.Collections.Generic.Dictionary<string, string> Units>>(<anonymous type: System.Collections.Generic.Dictionary<string, > Values, System.Collections.Generic.Dictionary<string, string> Units>, System.Text.Json.JsonSerializerOptions?) |
| 1876 | ValidateConfiguredHomeSpeedAxis | resolved | string Drilling.Common.Interface.CAutomation1Comm.ValidateConfiguredHomeSpeedAxis(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1896 |
| 1877 | ReadDouble | resolved | double Drilling.Common.Interface.CAutomation1Comm.ReadDouble(System.Collections.Generic.IReadOnlyList<string>, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1774 |
| 1878 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1879 | new ArgumentOutOfRangeException | resolved | System.ArgumentOutOfRangeException.ArgumentOutOfRangeException(string?, string?) |
| 1879 | nameof | unresolved | None |
| 1882 | controller.Configuration.Parameters.GetConfiguration | unresolved | None |
| 1883 | ConfiguredHomeSpeedAxis | candidate | OverloadResolutionFailure |
| 1884 | controller.Configuration.Parameters.SetConfiguration | unresolved | None |
| 1885 | controller.Configuration.Parameters.GetConfiguration | unresolved | None |
| 1886 | ConfiguredHomeSpeedAxis | candidate | OverloadResolutionFailure |
| 1887 | double.IsFinite | candidate | OverloadResolutionFailure |
| 1888 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1889 | saved.ToString | unresolved | None |
| 1892 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1858 | if | 조건에 따라 분기합니다: if (tokens.Count < 3) |
| 1859 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Automation1 saved HomeSpeed command is invalid.") |
| 1859 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Automation1 saved HomeSpeed command is invalid."); |
| 1860 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[1].ToUpperInvariant() |
| 1860 | local-declaration | 지역 변수를 선언합니다: var command = tokens[1].ToUpperInvariant(); |
| 1860 | variable-initializer | 변수의 초기값을 지정합니다: command = tokens[1].ToUpperInvariant() |
| 1861 | if | 조건에 따라 분기합니다: if (command == "HOME_SPEEDS" && tokens.Count == 3) |
| 1863 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[2].Split(',', StringSplitOptions.None).Select(ValidateConfiguredHomeSpeedAxis).Distinct(StringComparer.OrdinalIgnoreCase).ToArray() |
| 1863 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[2].Split(',', StringSplitOptions.None).Select(ValidateConfiguredHomeSpeedAxis).Distinct(StringComparer.OrdinalIgnoreCase) |
| 1863 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[2].Split(',', StringSplitOptions.None).Select(ValidateConfiguredHomeSpeedAxis) |
| 1863 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[2].Split(',', StringSplitOptions.None) |
| 1863 | local-declaration | 지역 변수를 선언합니다: var axes = tokens[2].Split(',', StringSplitOptions.None).Select(ValidateConfiguredHomeSpeedAxis).Distinct(StringComparer.OrdinalIgnoreCase).ToArray(); |
| 1863 | variable-initializer | 변수의 초기값을 지정합니다: axes = tokens[2].Split(',', StringSplitOptions.None).Select(ValidateConfiguredHomeSpeedAxis).Distinct(StringComparer.OrdinalIgnoreCase).ToArray() |
| 1864 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Configuration.Parameters.GetConfiguration() |
| 1864 | local-declaration | 지역 변수를 선언합니다: var configuration = controller.Configuration.Parameters.GetConfiguration(); |
| 1864 | variable-initializer | 변수의 초기값을 지정합니다: configuration = controller.Configuration.Parameters.GetConfiguration() |
| 1865 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: axes.ToDictionary(axis => axis, axis => ConfiguredHomeSpeedAxis(configuration, axis).Homing.HomeSpeed.Value, StringComparer.OrdinalIgnoreCase) |
| 1865 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ConfiguredHomeSpeedAxis(configuration, axis) |
| 1865 | local-declaration | 지역 변수를 선언합니다: var values = axes.ToDictionary(axis => axis, axis => ConfiguredHomeSpeedAxis(configuration, axis).Homing.HomeSpeed.Value, StringComparer.OrdinalIgnoreCase); |
| 1865 | variable-initializer | 변수의 초기값을 지정합니다: values = axes.ToDictionary(axis => axis, axis => ConfiguredHomeSpeedAxis(configuration, axis).Homing.HomeSpeed.Value, StringComparer.OrdinalIgnoreCase) |
| 1866 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: axes.ToDictionary(axis => axis, axis => { var primaryUnits = ConfiguredHomeSpeedAxis(configuration, axis).Units.UnitsName.Value?.Trim(); return string.IsNullOrEmpty(primaryUnits) ? string.Empty : $"{primaryUnits}/sec"; }… |
| 1866 | local-declaration | 지역 변수를 선언합니다: var units = axes.ToDictionary(axis => axis, axis => { var primaryUnits = ConfiguredHomeSpeedAxis(configuration, axis).Units.UnitsName.Value?.Trim(); return string.IsNullOrEmpty(primaryUnits) ? string.Empty : $"{primaryUnits}/sec"; |
| 1866 | variable-initializer | 변수의 초기값을 지정합니다: units = axes.ToDictionary(axis => axis, axis => { var primaryUnits = ConfiguredHomeSpeedAxis(configuration, axis).Units.UnitsName.Value?.Trim(); return string.IsNullOrEmpty(primaryUnits) ? string.Empty : $"{primaryUnits}/sec"; },  |
| 1868 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ConfiguredHomeSpeedAxis(configuration, axis) |
| 1868 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Trim() |
| 1868 | local-declaration | 지역 변수를 선언합니다: var primaryUnits = ConfiguredHomeSpeedAxis(configuration, axis).Units.UnitsName.Value?.Trim(); |
| 1868 | variable-initializer | 변수의 초기값을 지정합니다: primaryUnits = ConfiguredHomeSpeedAxis(configuration, axis).Units.UnitsName.Value?.Trim() |
| 1869 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrEmpty(primaryUnits) |
| 1869 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrEmpty(primaryUnits) ? string.Empty : $"{primaryUnits}/sec" |
| 1869 | return | 호출자에게 값 또는 제어를 반환합니다: return string.IsNullOrEmpty(primaryUnits) ? string.Empty : $"{primaryUnits}/sec"; |
| 1871 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(new { Values = values, Units = units }) |
| 1871 | return | 호출자에게 값 또는 제어를 반환합니다: return "OK:CONFIG_HOME_SPEEDS:" + JsonSerializer.Serialize(new { Values = values, Units = units }); |
| 1874 | if | 조건에 따라 분기합니다: if (command == "HOME_SPEED" && tokens.Count == 4) |
| 1876 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateConfiguredHomeSpeedAxis(tokens[2]) |
| 1876 | local-declaration | 지역 변수를 선언합니다: var axis = ValidateConfiguredHomeSpeedAxis(tokens[2]); |
| 1876 | variable-initializer | 변수의 초기값을 지정합니다: axis = ValidateConfiguredHomeSpeedAxis(tokens[2]) |
| 1877 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(tokens, 3, "HOME_SPEED") |
| 1877 | local-declaration | 지역 변수를 선언합니다: var speed = ReadDouble(tokens, 3, "HOME_SPEED"); |
| 1877 | variable-initializer | 변수의 초기값을 지정합니다: speed = ReadDouble(tokens, 3, "HOME_SPEED") |
| 1878 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(speed) |
| 1878 | if | 조건에 따라 분기합니다: if (!double.IsFinite(speed) &#124;&#124; speed <= 0) |
| 1879 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentOutOfRangeException(nameof(speed), "Home speed must be finite and greater than zero.") |
| 1879 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(speed) |
| 1879 | throw | 예외를 발생/전달합니다: throw new ArgumentOutOfRangeException(nameof(speed), "Home speed must be finite and greater than zero."); |
| 1882 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Configuration.Parameters.GetConfiguration() |
| 1882 | local-declaration | 지역 변수를 선언합니다: var configuration = controller.Configuration.Parameters.GetConfiguration(); |
| 1882 | variable-initializer | 변수의 초기값을 지정합니다: configuration = controller.Configuration.Parameters.GetConfiguration() |
| 1883 | assignment | 값을 대상에 대입합니다: ConfiguredHomeSpeedAxis(configuration, axis).Homing.HomeSpeed.Value = speed |
| 1883 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ConfiguredHomeSpeedAxis(configuration, axis) |
| 1884 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Configuration.Parameters.SetConfiguration(configuration) |
| 1885 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Configuration.Parameters.GetConfiguration() |
| 1885 | local-declaration | 지역 변수를 선언합니다: var readback = controller.Configuration.Parameters.GetConfiguration(); |
| 1885 | variable-initializer | 변수의 초기값을 지정합니다: readback = controller.Configuration.Parameters.GetConfiguration() |
| 1886 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ConfiguredHomeSpeedAxis(readback, axis) |
| 1886 | local-declaration | 지역 변수를 선언합니다: var saved = ConfiguredHomeSpeedAxis(readback, axis).Homing.HomeSpeed.Value; |
| 1886 | variable-initializer | 변수의 초기값을 지정합니다: saved = ConfiguredHomeSpeedAxis(readback, axis).Homing.HomeSpeed.Value |
| 1887 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(saved) |
| 1887 | if | 조건에 따라 분기합니다: if (!double.IsFinite(saved) &#124;&#124; saved != speed) |
| 1888 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Saved HomeSpeed did not match the requested value. Axis={axis}") |
| 1888 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Saved HomeSpeed did not match the requested value. Axis={axis}"); |
| 1889 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.ToString("R", CultureInfo.InvariantCulture) |
| 1889 | return | 호출자에게 값 또는 제어를 반환합니다: return "OK:CONFIG_HOME_SPEED:" + saved.ToString("R", CultureInfo.InvariantCulture); |
| 1892 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Automation1 saved HomeSpeed command is unknown: {command}") |
| 1892 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Automation1 saved HomeSpeed command is unknown: {command}"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteConfiguredHomeSpeedFunction"]
 N0["L1858 if"]
 M -->|포함| N0
 N1["L1861 if"]
 M -->|포함| N1
 N2["L1874 if"]
 M -->|포함| N2
 N3["L1878 if"]
 N2 -->|포함| N3
 N4["L1887 if"]
 N2 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ConfiguredHomeSpeedAxis` · L1895–1895

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1895–1895](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1895-L1895)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | AxisParameterCategory Drilling.Common.Interface.CAutomation1Comm.ConfiguredHomeSpeedAxis(ConfiguredParameters, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | AxisParameterCategory |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| configuration | ConfiguredParameters | None | False /  |
| axis | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1895 | int.TryParse | resolved | bool int.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1895 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(axis, NumberStyles.None, CultureInfo.InvariantCulture, out var number) |
| 1895 | conditional-expression | 조건에 따라 결과식을 선택합니다: int.TryParse(axis, NumberStyles.None, CultureInfo.InvariantCulture, out var number) ? configuration.Axes[number] : configuration.Axes[axis] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValidateConfiguredHomeSpeedAxis` · L1896–1904

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1896–1904](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1896-L1904)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CAutomation1Comm.ValidateConfiguredHomeSpeedAxis(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1876–1876](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1876-L1876) | ValidateConfiguredHomeSpeedAxis | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1898 | value.Trim | resolved | string string.Trim() |
| 1899 | axis.All | resolved | bool System.Collections.Generic.IEnumerable<char>.All<char>(System.Func<char, bool>) |
| 1900 | char.IsAsciiLetter | resolved | bool char.IsAsciiLetter(char) |
| 1900 | axis.All | resolved | bool System.Collections.Generic.IEnumerable<char>.All<char>(System.Func<char, bool>) |
| 1900 | char.IsAsciiLetterOrDigit | resolved | bool char.IsAsciiLetterOrDigit(char) |
| 1901 | int.TryParse | resolved | bool int.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out int) |
| 1902 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1898 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim() |
| 1898 | local-declaration | 지역 변수를 선언합니다: var axis = value.Trim(); |
| 1898 | variable-initializer | 변수의 초기값을 지정합니다: axis = value.Trim() |
| 1899 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: axis.All(char.IsAsciiDigit) |
| 1899 | local-declaration | 지역 변수를 선언합니다: var isNumber = axis.Length > 0 && axis.All(char.IsAsciiDigit); |
| 1899 | variable-initializer | 변수의 초기값을 지정합니다: isNumber = axis.Length > 0 && axis.All(char.IsAsciiDigit) |
| 1900 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: char.IsAsciiLetter(axis[0]) |
| 1900 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: axis.All(character => char.IsAsciiLetterOrDigit(character) &#124;&#124; character == '_') |
| 1900 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: char.IsAsciiLetterOrDigit(character) |
| 1900 | local-declaration | 지역 변수를 선언합니다: var isName = axis.Length > 0 && char.IsAsciiLetter(axis[0]) && axis.All(character => char.IsAsciiLetterOrDigit(character) &#124;&#124; character == '_'); |
| 1900 | variable-initializer | 변수의 초기값을 지정합니다: isName = axis.Length > 0 && char.IsAsciiLetter(axis[0]) && axis.All(character => char.IsAsciiLetterOrDigit(character) &#124;&#124; character == '_') |
| 1901 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(axis, NumberStyles.None, CultureInfo.InvariantCulture, out _) |
| 1901 | if | 조건에 따라 분기합니다: if (!isNumber && !isName &#124;&#124; isNumber && !int.TryParse(axis, NumberStyles.None, CultureInfo.InvariantCulture, out _)) |
| 1902 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Automation1 configured axis reference is invalid: {value}") |
| 1902 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Automation1 configured axis reference is invalid: {value}"); |
| 1903 | return | 호출자에게 값 또는 제어를 반환합니다: return axis; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ValidateConfiguredHomeSpeedAxis"]
 N0["L1901 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsMofReadinessReadRequest` · L1908–1914

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1908–1914](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1908-L1914)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CAutomation1Comm.IsMofReadinessReadRequest(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| function | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:385–385](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L385-L385) | IsMofReadinessReadRequest | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1910 | TryGetAutomationBody | resolved | bool Drilling.Common.Interface.CAutomation1Comm.TryGetAutomationBody(string, out string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:591 |
| 1912 | SplitPipe | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitPipe(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1759 |
| 1913 | fields[0].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1913 | fields[1].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1913 | fields[1].Equals | resolved | bool string.Equals(string?, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1910 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetAutomationBody(function, out var body) |
| 1910 | if | 조건에 따라 분기합니다: if (!TryGetAutomationBody(function, out var body)) |
| 1911 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1912 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitPipe(body) |
| 1912 | local-declaration | 지역 변수를 선언합니다: var fields = SplitPipe(body); |
| 1912 | variable-initializer | 변수의 초기값을 지정합니다: fields = SplitPipe(body) |
| 1913 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields[0].Equals("VARIABLE", StringComparison.OrdinalIgnoreCase) |
| 1913 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields[1].Equals("GET_GLOBAL_INTEGER", StringComparison.OrdinalIgnoreCase) |
| 1913 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields[1].Equals("GET_MOF_READINESS", StringComparison.OrdinalIgnoreCase) |
| 1913 | return | 호출자에게 값 또는 제어를 반환합니다: return fields.Length == 3 && fields[0].Equals("VARIABLE", StringComparison.OrdinalIgnoreCase) && (fields[1].Equals("GET_GLOBAL_INTEGER", StringComparison.OrdinalIgnoreCase) &#124;&#124; fields[1].Equals("GET_MOF_READINESS", StringComparison |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["IsMofReadinessReadRequest"]
 N0["L1910 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteVariableFunction` · L1916–1932

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1916–1932](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1916-L1932)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CAutomation1Comm.ExecuteVariableFunction(Controller, string[]) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| controller | Controller | None | False /  |
| fields | string[] | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:706–706](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L706-L706) | ExecuteVariableFunction | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1919 | ExecuteMofReadinessFunction | candidate | OverloadResolutionFailure |
| 1919 | controller.Runtime.Variables.Global.GetInteger | unresolved | None |
| 1919 | controller.Runtime.Variables.Global.SetInteger | unresolved | None |
| 1920 | int.TryParse | resolved | bool int.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out int) |
| 1921 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1924 | controller.Runtime.Variables.Global.GetInteger | unresolved | None |
| 1925 | FormattableString.Invariant | resolved | string System.FormattableString.Invariant(System.FormattableString) |
| 1928 | long.TryParse | resolved | bool long.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out long) |
| 1929 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1930 | controller.Runtime.Variables.Global.SetInteger | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1918 | if | 조건에 따라 분기합니다: if (fields.Length >= 2 && fields[1] is "GET_MOF_READINESS" or "SET_MOF_READINESS") |
| 1919 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteMofReadinessFunction(fields, controller.Runtime.Tasks.Count, index => controller.Runtime.Variables.Global.GetInteger(index), (index, value) => controller.Runtime.Variables.Global.SetInteger(index, value)) |
| 1919 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Variables.Global.GetInteger(index) |
| 1919 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Variables.Global.SetInteger(index, value) |
| 1919 | return | 호출자에게 값 또는 제어를 반환합니다: return ExecuteMofReadinessFunction(fields, controller.Runtime.Tasks.Count, index => controller.Runtime.Variables.Global.GetInteger(index), (index, value) => controller.Runtime.Variables.Global.SetInteger(index, value)); |
| 1920 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(fields[2], NumberStyles.Integer, CultureInfo.InvariantCulture, out var index) |
| 1920 | if | 조건에 따라 분기합니다: if (fields.Length < 3 &#124;&#124; !int.TryParse(fields[2], NumberStyles.Integer, CultureInfo.InvariantCulture, out var index) &#124;&#124; index < 0) |
| 1921 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("A non-negative controller global integer index is required.") |
| 1921 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("A non-negative controller global integer index is required."); |
| 1922 | if | 조건에 따라 분기합니다: if (fields.Length == 3 && fields[1] == "GET_GLOBAL_INTEGER") |
| 1924 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Variables.Global.GetInteger(index) |
| 1924 | local-declaration | 지역 변수를 선언합니다: var value = controller.Runtime.Variables.Global.GetInteger(index); |
| 1924 | variable-initializer | 변수의 초기값을 지정합니다: value = controller.Runtime.Variables.Global.GetInteger(index) |
| 1925 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormattableString.Invariant($"OK:GLOBAL_INTEGER:{index}:{value}") |
| 1925 | return | 호출자에게 값 또는 제어를 반환합니다: return FormattableString.Invariant($"OK:GLOBAL_INTEGER:{index}:{value}"); |
| 1928 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: long.TryParse(fields[3], NumberStyles.Integer, CultureInfo.InvariantCulture, out var written) |
| 1928 | if | 조건에 따라 분기합니다: if (fields.Length != 4 &#124;&#124; fields[1] != "SET_GLOBAL_INTEGER" &#124;&#124; !long.TryParse(fields[3], NumberStyles.Integer, CultureInfo.InvariantCulture, out var written)) |
| 1929 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Invalid controller global integer command.") |
| 1929 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Invalid controller global integer command."); |
| 1930 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Variables.Global.SetInteger(index, written) |
| 1931 | return | 호출자에게 값 또는 제어를 반환합니다: return "OK:GLOBAL_INTEGER_WRITE"; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteVariableFunction"]
 N0["L1918 if"]
 M -->|포함| N0
 N1["L1920 if"]
 M -->|포함| N1
 N2["L1922 if"]
 M -->|포함| N2
 N3["L1928 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteMofReadinessFunction` · L1934–1947

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1934–1947](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1934-L1947)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CAutomation1Comm.ExecuteMofReadinessFunction(string[], int, System.Func<int, long>, System.Action<int, long>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| fields | string[] | None | False /  |
| taskCount | int | None | False /  |
| read | System.Func<int, long> | None | False /  |
| write | System.Action<int, long> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1936 | int.TryParse | resolved | bool int.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out int) |
| 1937 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1940 | CMofReadiness.VariableIndex | resolved | int Drilling.Common.Automation.CMofReadiness.VariableIndex(int, int) · Drilling.Common/Automation/CAutomationManager.cs:1815 |
| 1942 | FormattableString.Invariant | resolved | string System.FormattableString.Invariant(System.FormattableString) |
| 1942 | read | resolved · 동적 구현 선택 가능 | long System.Func<int, long>.Invoke(int) |
| 1943 | long.TryParse | resolved | bool long.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out long) |
| 1944 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1945 | write | resolved · 동적 구현 선택 가능 | void System.Action<int, long>.Invoke(int, long) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1936 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(fields[2], NumberStyles.Integer, CultureInfo.InvariantCulture, out var task) |
| 1936 | if | 조건에 따라 분기합니다: if (fields.Length < 3 &#124;&#124; !int.TryParse(fields[2], NumberStyles.Integer, CultureInfo.InvariantCulture, out var task)) |
| 1937 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("MOF readiness requires an Automation1 Task number.") |
| 1937 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("MOF readiness requires an Automation1 Task number."); |
| 1940 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CMofReadiness.VariableIndex(task, taskCount) |
| 1940 | local-declaration | 지역 변수를 선언합니다: var index = CMofReadiness.VariableIndex(task, taskCount); |
| 1940 | variable-initializer | 변수의 초기값을 지정합니다: index = CMofReadiness.VariableIndex(task, taskCount) |
| 1941 | if | 조건에 따라 분기합니다: if (fields.Length == 3 && fields[1] == "GET_MOF_READINESS") |
| 1942 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormattableString.Invariant($"OK:GLOBAL_INTEGER:{index}:{read(index)}") |
| 1942 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: read(index) |
| 1942 | return | 호출자에게 값 또는 제어를 반환합니다: return FormattableString.Invariant($"OK:GLOBAL_INTEGER:{index}:{read(index)}"); |
| 1943 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: long.TryParse(fields[3], NumberStyles.Integer, CultureInfo.InvariantCulture, out var value) |
| 1943 | if | 조건에 따라 분기합니다: if (fields.Length != 4 &#124;&#124; fields[1] != "SET_MOF_READINESS" &#124;&#124; !long.TryParse(fields[3], NumberStyles.Integer, CultureInfo.InvariantCulture, out var value)) |
| 1944 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Invalid MOF readiness command.") |
| 1944 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Invalid MOF readiness command."); |
| 1945 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: write(index, value) |
| 1946 | return | 호출자에게 값 또는 제어를 반환합니다: return "OK:GLOBAL_INTEGER_WRITE"; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteMofReadinessFunction"]
 N0["L1936 if"]
 M -->|포함| N0
 N1["L1941 if"]
 M -->|포함| N1
 N2["L1943 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
