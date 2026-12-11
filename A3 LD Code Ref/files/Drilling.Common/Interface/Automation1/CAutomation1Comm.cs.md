# Drilling.Common/Interface/Automation1/CAutomation1Comm.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 9864b096b93ac57652014d5b64393d6f3bd50097 |
| 원본 SHA256 | e04b1fc1b0848f0f3ed1ee10e1b960de6a377544677e00b8aed868103cb39ce3 |
| 파일 분류 | code |
| 원본 크기/행 | 88,376 bytes / 1,927 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs) |

## 파일의 역할과 읽는 순서

외부 통신과 장치 인터페이스를 연결합니다. 요청 생성·전송·수신·장치 실행을 같은 의미로 합치지 않습니다.

![파일 관계도](../../../../diagrams/files/eeac03ce4c71b2868950.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CAutomation1Comm | ClassDeclaration | 9–1926 | CAutomation1Comm: CCommBase(data, option) |
| CAutoAxis | RecordDeclaration | 1801–1810 | CAutoAxis |
| CBufferedRunRequest | RecordDeclaration | 1812–1812 | CBufferedRunRequest |
| CBufferedRunQueue | RecordDeclaration | 1813–1813 | CBufferedRunQueue |
| CBufferedRunTaskState | RecordDeclaration | 1814–1827 | CBufferedRunTaskState |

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
| Execute | MethodDeclaration | L77–162 | System.Threading.Tasks.Task<string> Drilling.Common.Interface.CAutomation1Comm.Execute(string, System.Threading.CancellationToken) |
| SelectValue | LocalFunctionStatement | L113–116 | string SelectValue() |
| AcquireCommandLockOrReadBufferedStatus | MethodDeclaration | L164–200 | System.Threading.Tasks.Task<string?> Drilling.Common.Interface.CAutomation1Comm.AcquireCommandLockOrReadBufferedStatus(string, System.Threading.CancellationToken) |
| FinishBufferedRunAfterStatusReads | MethodDeclaration | L202–215 | System.Threading.Tasks.Task Drilling.Common.Interface.CAutomation1Comm.FinishBufferedRunAfterStatusReads(System.Threading.CancellationTokenSource) |
| RegisterActiveBufferedRun | MethodDeclaration | L217–236 | void Drilling.Common.Interface.CAutomation1Comm.RegisterActiveBufferedRun(System.Threading.CancellationTokenSource, string) |
| UnregisterActiveBufferedRun | MethodDeclaration | L238–250 | void Drilling.Common.Interface.CAutomation1Comm.UnregisterActiveBufferedRun(System.Threading.CancellationTokenSource) |
| SignalBufferedRunChanged | MethodDeclaration | L253–258 | void Drilling.Common.Interface.CAutomation1Comm.SignalBufferedRunChanged() |
| TryReadActiveBufferedRunTaskStatus | MethodDeclaration | L260–297 | bool Drilling.Common.Interface.CAutomation1Comm.TryReadActiveBufferedRunTaskStatus(string, out string) |
| TryExecuteActiveBufferedRunStatusRead | MethodDeclaration | L299–357 | System.Threading.Tasks.Task<string?> Drilling.Common.Interface.CAutomation1Comm.TryExecuteActiveBufferedRunStatusRead(string, System.Threading.CancellationToken) |
| ReadBufferedRunStatus | LocalFunctionStatement | L319–322 | string ReadBufferedRunStatus() |
| TryGetActiveBufferedRunController | MethodDeclaration | L359–372 | bool Drilling.Common.Interface.CAutomation1Comm.TryGetActiveBufferedRunController(out Controller) |
| IsBufferedRunReadOnlyStatusRequest | MethodDeclaration | L374–424 | bool Drilling.Common.Interface.CAutomation1Comm.IsBufferedRunReadOnlyStatusRequest(string) |
| RememberTaskStatusResponse | MethodDeclaration | L426–442 | void Drilling.Common.Interface.CAutomation1Comm.RememberTaskStatusResponse(string, string) |
| CancelActiveBufferedRunIfStopCommand | MethodDeclaration | L444–450 | void Drilling.Common.Interface.CAutomation1Comm.CancelActiveBufferedRunIfStopCommand(string) |
| CancelActiveBufferedRun | MethodDeclaration | L452–458 | void Drilling.Common.Interface.CAutomation1Comm.CancelActiveBufferedRun() |
| IsBufferedRunCommand | MethodDeclaration | L460–475 | bool Drilling.Common.Interface.CAutomation1Comm.IsBufferedRunCommand(string) |
| IsBufferedRunStopCommand | MethodDeclaration | L477–503 | bool Drilling.Common.Interface.CAutomation1Comm.IsBufferedRunStopCommand(string) |
| IsTaskStopCommand | MethodDeclaration | L505–515 | bool Drilling.Common.Interface.CAutomation1Comm.IsTaskStopCommand(string) |
| TryReadTaskStatusRequest | MethodDeclaration | L517–566 | bool Drilling.Common.Interface.CAutomation1Comm.TryReadTaskStatusRequest(string, out int) |
| TryGetAutomationBody | MethodDeclaration | L568–590 | bool Drilling.Common.Interface.CAutomation1Comm.TryGetAutomationBody(string, out string) |
| ReadAutomationSection | MethodDeclaration | L592–596 | string Drilling.Common.Interface.CAutomation1Comm.ReadAutomationSection(string) |
| ConnectLocked | MethodDeclaration | L598–634 | bool Drilling.Common.Interface.CAutomation1Comm.ConnectLocked() |
| ConnectController | MethodDeclaration | L636–649 | Controller Drilling.Common.Interface.CAutomation1Comm.ConnectController() |
| ExecuteAutomation1Function | MethodDeclaration | L651–686 | string Drilling.Common.Interface.CAutomation1Comm.ExecuteAutomation1Function(Controller, string, System.Threading.CancellationToken) |
| ExecuteFeedbackFunction | MethodDeclaration | L688–706 | string Drilling.Common.Interface.CAutomation1Comm.ExecuteFeedbackFunction(Controller, string[]) |
| ExecuteScriptFunction | MethodDeclaration | L708–728 | string Drilling.Common.Interface.CAutomation1Comm.ExecuteScriptFunction(Controller, string, System.Threading.CancellationToken) |
| ExecuteTaskFunction | MethodDeclaration | L730–764 | string Drilling.Common.Interface.CAutomation1Comm.ExecuteTaskFunction(Controller, string) |
| ExecuteCommandFunction | MethodDeclaration | L766–779 | string Drilling.Common.Interface.CAutomation1Comm.ExecuteCommandFunction(Controller, string) |
| UploadScript | MethodDeclaration | L781–792 | string Drilling.Common.Interface.CAutomation1Comm.UploadScript(Controller, System.Collections.Generic.IReadOnlyList<string>) |
| RunControllerScript | MethodDeclaration | L794–815 | string Drilling.Common.Interface.CAutomation1Comm.RunControllerScript(Controller, System.Collections.Generic.IReadOnlyList<string>, bool) |
| RunLocalScript | MethodDeclaration | L817–832 | string Drilling.Common.Interface.CAutomation1Comm.RunLocalScript(Controller, System.Collections.Generic.IReadOnlyList<string>) |
| RunBufferedScript | MethodDeclaration | L834–848 | string Drilling.Common.Interface.CAutomation1Comm.RunBufferedScript(Controller, System.Collections.Generic.IReadOnlyList<string>, System.Threading.CancellationToken) |
| RunBufferedScriptGroup | MethodDeclaration | L850–876 | string Drilling.Common.Interface.CAutomation1Comm.RunBufferedScriptGroup(Controller, System.Collections.Generic.IReadOnlyList<string>, System.Threading.CancellationToken) |
| RunBufferedControllerFiles | MethodDeclaration | L878–930 | string Drilling.Common.Interface.CAutomation1Comm.RunBufferedControllerFiles(Controller, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunRequest>, int, int, int, System.Threading.CancellationToken) |
| WaitForBufferedRunTasksComplete | MethodDeclaration | L932–956 | void Drilling.Common.Interface.CAutomation1Comm.WaitForBufferedRunTasksComplete(Controller, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue>, int, System.Threading.CancellationToken) |
| ReadBufferedRunTaskState | MethodDeclaration | L958–975 | Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState Drilling.Common.Interface.CAutomation1Comm.ReadBufferedRunTaskState(Controller, Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue) |
| ReadBufferedRunTaskStates | MethodDeclaration | L977–986 | Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState[] Drilling.Common.Interface.CAutomation1Comm.ReadBufferedRunTaskStates(Controller, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue>) |
| FindBufferedRunErrorState | MethodDeclaration | L988–999 | Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState? Drilling.Common.Interface.CAutomation1Comm.FindBufferedRunErrorState(System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState>) |
| AreBufferedRunQueuesComplete | MethodDeclaration | L1001–1012 | bool Drilling.Common.Interface.CAutomation1Comm.AreBufferedRunQueuesComplete(System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState>) |
| ThrowIfBufferedRunTimeout | MethodDeclaration | L1014–1026 | void Drilling.Common.Interface.CAutomation1Comm.ThrowIfBufferedRunTimeout(long, int, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState>) |
| WaitBufferedRunPollInterval | MethodDeclaration | L1028–1049 | void Drilling.Common.Interface.CAutomation1Comm.WaitBufferedRunPollInterval(long, int, System.Threading.CancellationToken) |
| ReadBufferedRunRequests | MethodDeclaration | L1051–1060 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunRequest> Drilling.Common.Interface.CAutomation1Comm.ReadBufferedRunRequests(System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue>) |
| UpdateActiveBufferedRunTaskStates | MethodDeclaration | L1062–1071 | void Drilling.Common.Interface.CAutomation1Comm.UpdateActiveBufferedRunTaskStates(Controller, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue>) |
| SetActiveBufferedRunTaskStates | MethodDeclaration | L1073–1088 | void Drilling.Common.Interface.CAutomation1Comm.SetActiveBufferedRunTaskStates(System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState>) |
| FormatActiveBufferedRunTaskStatus | MethodDeclaration | L1090–1095 | string Drilling.Common.Interface.CAutomation1Comm.FormatActiveBufferedRunTaskStatus(Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState) |
| FormatBufferedRunTaskStatusStarting | MethodDeclaration | L1097–1100 | string Drilling.Common.Interface.CAutomation1Comm.FormatBufferedRunTaskStatusStarting(int) |
| FormatActiveBufferedRunTaskState | MethodDeclaration | L1102–1124 | string Drilling.Common.Interface.CAutomation1Comm.FormatActiveBufferedRunTaskState(Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState) |
| HasBufferedRunQueueActivity | MethodDeclaration | L1126–1129 | bool Drilling.Common.Interface.CAutomation1Comm.HasBufferedRunQueueActivity(Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState) |
| IsBufferedRunQueueComplete | MethodDeclaration | L1131–1140 | bool Drilling.Common.Interface.CAutomation1Comm.IsBufferedRunQueueComplete(Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState) |
| FormatBufferedRunTaskStates | MethodDeclaration | L1142–1151 | string Drilling.Common.Interface.CAutomation1Comm.FormatBufferedRunTaskStates(System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState>) |
| StopBufferedRunTasks | MethodDeclaration | L1153–1171 | void Drilling.Common.Interface.CAutomation1Comm.StopBufferedRunTasks(Controller, System.Collections.Generic.IEnumerable<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunRequest>, System.Collections.Generic.ICollection<System.Exception>) |
| SelectTaskIndex | LocalFunctionStatement | L1155–1158 | int SelectTaskIndex(Drilling.Common.Interface.CAutomation1Comm.CBufferedRunRequest) |
| EndBufferedCommandQueues | MethodDeclaration | L1173–1193 | void Drilling.Common.Interface.CAutomation1Comm.EndBufferedCommandQueues(Controller, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue>, int, System.Collections.Generic.ICollection<System.Exception>) |
| ReadCommandQueueCleanupTimeoutMs | MethodDeclaration | L1195–1208 | int Drilling.Common.Interface.CAutomation1Comm.ReadCommandQueueCleanupTimeoutMs(System.Exception?, int) |
| AddCleanupExceptions | MethodDeclaration | L1210–1223 | void Drilling.Common.Interface.CAutomation1Comm.AddCleanupExceptions(System.Exception, System.Collections.Generic.IReadOnlyCollection<System.Exception>) |
| SelectMessage | LocalFunctionStatement | L1217–1220 | string SelectMessage(System.Exception) |
| StopTask | MethodDeclaration | L1225–1230 | string Drilling.Common.Interface.CAutomation1Comm.StopTask(Controller, int) |
| ReadTaskStatus | MethodDeclaration | L1232–1238 | string Drilling.Common.Interface.CAutomation1Comm.ReadTaskStatus(Controller, int) |
| ReadTaskLineStatus | MethodDeclaration | L1240–1248 | string Drilling.Common.Interface.CAutomation1Comm.ReadTaskLineStatus(Controller, int) |
| ExecuteAxisFunction | MethodDeclaration | L1250–1394 | string Drilling.Common.Interface.CAutomation1Comm.ExecuteAxisFunction(Controller, System.Collections.Generic.IReadOnlyList<string>) |
| ExecuteIntCallback | LocalFunctionStatement | L1263–1266 | void ExecuteIntCallback(int) |
| ExecuteStringCallback | LocalFunctionStatement | L1268–1271 | void ExecuteStringCallback(string) |
| ExecuteIntCallback2 | LocalFunctionStatement | L1273–1276 | void ExecuteIntCallback2(int) |
| ExecuteStringCallback2 | LocalFunctionStatement | L1278–1281 | void ExecuteStringCallback2(string) |
| ExecuteIntCallback3 | LocalFunctionStatement | L1283–1286 | void ExecuteIntCallback3(int) |
| ExecuteStringCallback3 | LocalFunctionStatement | L1288–1291 | void ExecuteStringCallback3(string) |
| ExecuteIntCallback4 | LocalFunctionStatement | L1293–1296 | void ExecuteIntCallback4(int) |
| ExecuteStringCallback4 | LocalFunctionStatement | L1298–1301 | void ExecuteStringCallback4(string) |
| ExecuteIntCallback5 | LocalFunctionStatement | L1303–1306 | void ExecuteIntCallback5(int, double, double) |
| ExecuteStringCallback5 | LocalFunctionStatement | L1308–1311 | void ExecuteStringCallback5(string, double, double) |
| ExecuteIntCallback6 | LocalFunctionStatement | L1313–1316 | void ExecuteIntCallback6(int, double, double) |
| ExecuteStringCallback6 | LocalFunctionStatement | L1318–1321 | void ExecuteStringCallback6(string, double, double) |
| ExecuteIntCallback7 | LocalFunctionStatement | L1323–1326 | void ExecuteIntCallback7(int) |
| ExecuteStringCallback7 | LocalFunctionStatement | L1328–1331 | void ExecuteStringCallback7(string) |
| ReadAxisStatus | MethodDeclaration | L1396–1482 | string Drilling.Common.Interface.CAutomation1Comm.ReadAxisStatus(Controller, Drilling.Common.Interface.CAutomation1Comm.CAutoAxis, string, int, bool) |
| ReadStatusFlag | MethodDeclaration | L1484–1493 | string Drilling.Common.Interface.CAutomation1Comm.ReadStatusFlag(string, long) |
| ReadMotorTemperatureFromAnalogInput | MethodDeclaration | L1495–1498 | double Drilling.Common.Interface.CAutomation1Comm.ReadMotorTemperatureFromAnalogInput(StatusItemResults, AxisStatusItem, Drilling.Common.Interface.CAutomation1Comm.CAutoAxis) |
| ReadAxisStatusAnalogInputNo | MethodDeclaration | L1500–1513 | int Drilling.Common.Interface.CAutomation1Comm.ReadAxisStatusAnalogInputNo(System.Collections.Generic.IReadOnlyList<string>, int) |
| ReadAxisStatusExtendedFlag | MethodDeclaration | L1515–1528 | bool Drilling.Common.Interface.CAutomation1Comm.ReadAxisStatusExtendedFlag(System.Collections.Generic.IReadOnlyList<string>, int) |
| ReadAnalogInputNo | MethodDeclaration | L1530–1539 | int Drilling.Common.Interface.CAutomation1Comm.ReadAnalogInputNo(string) |
| ToAnalogInputStatusItem | MethodDeclaration | L1541–1556 | AxisStatusItem Drilling.Common.Interface.CAutomation1Comm.ToAnalogInputStatusItem(int) |
| CreateAxisReference | MethodDeclaration | L1558–1572 | Drilling.Common.Interface.CAutomation1Comm.CAutoAxis Drilling.Common.Interface.CAutomation1Comm.CreateAxisReference(string) |
| ExecuteAxis | MethodDeclaration | L1574–1583 | void Drilling.Common.Interface.CAutomation1Comm.ExecuteAxis(Drilling.Common.Interface.CAutomation1Comm.CAutoAxis, System.Action<int>, System.Action<string>) |
| ExecuteAxis | MethodDeclaration | L1585–1594 | void Drilling.Common.Interface.CAutomation1Comm.ExecuteAxis(Drilling.Common.Interface.CAutomation1Comm.CAutoAxis, System.Action<int, double, double>, System.Action<string, double, double>, double, double) |
| GetAxisStatusValue | MethodDeclaration | L1596–1599 | object Drilling.Common.Interface.CAutomation1Comm.GetAxisStatusValue(StatusItemResults, AxisStatusItem, Drilling.Common.Interface.CAutomation1Comm.CAutoAxis) |
| ExecuteIoFunction | MethodDeclaration | L1601–1628 | string Drilling.Common.Interface.CAutomation1Comm.ExecuteIoFunction(Controller, System.Collections.Generic.IReadOnlyList<string>) |
| ReadIo | MethodDeclaration | L1630–1639 | string Drilling.Common.Interface.CAutomation1Comm.ReadIo(Controller, string, int, int, bool) |
| ExecuteSystemFunction | MethodDeclaration | L1641–1660 | string Drilling.Common.Interface.CAutomation1Comm.ExecuteSystemFunction(Controller, System.Collections.Generic.IReadOnlyList<string>) |
| ResetController | MethodDeclaration | L1662–1666 | string Drilling.Common.Interface.CAutomation1Comm.ResetController(Controller) |
| ReadProcessorUsage | MethodDeclaration | L1668–1675 | string Drilling.Common.Interface.CAutomation1Comm.ReadProcessorUsage(Controller) |
| ExecuteStatus | MethodDeclaration | L1677–1684 | string Drilling.Common.Interface.CAutomation1Comm.ExecuteStatus(Controller) |
| EnsureController | MethodDeclaration | L1686–1699 | Controller Drilling.Common.Interface.CAutomation1Comm.EnsureController() |
| CloseController | MethodDeclaration | L1701–1720 | void Drilling.Common.Interface.CAutomation1Comm.CloseController() |
| ValidateTask | MethodDeclaration | L1722–1729 | void Drilling.Common.Interface.CAutomation1Comm.ValidateTask(Controller, int) |
| SplitColon | MethodDeclaration | L1731–1734 | string[] Drilling.Common.Interface.CAutomation1Comm.SplitColon(string) |
| SplitPipe | MethodDeclaration | L1736–1739 | string[] Drilling.Common.Interface.CAutomation1Comm.SplitPipe(string) |
| ReadInt | MethodDeclaration | L1741–1744 | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(string, string) |
| ReadInt | MethodDeclaration | L1746–1749 | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(System.Collections.Generic.IReadOnlyList<string>, int, int, string) |
| ReadDouble | MethodDeclaration | L1751–1759 | double Drilling.Common.Interface.CAutomation1Comm.ReadDouble(System.Collections.Generic.IReadOnlyList<string>, int, string) |
| ReadDouble | MethodDeclaration | L1761–1764 | double Drilling.Common.Interface.CAutomation1Comm.ReadDouble(System.Collections.Generic.IReadOnlyList<string>, int, double, string) |
| ParseIoAddress | MethodDeclaration | L1766–1778 | (int AxisNo, int BitNo, bool IsOutput) Drilling.Common.Interface.CAutomation1Comm.ParseIoAddress(string) |
| Sanitize | MethodDeclaration | L1780–1783 | string Drilling.Common.Interface.CAutomation1Comm.Sanitize(string) |
| CreateErrorResponse | MethodDeclaration | L1785–1788 | string Drilling.Common.Interface.CAutomation1Comm.CreateErrorResponse(System.Exception) |
| CreateErrorMessage | MethodDeclaration | L1790–1799 | string Drilling.Common.Interface.CAutomation1Comm.CreateErrorMessage(System.Exception) |
| CommandText | PropertyDeclaration | L1803–1809 | string Drilling.Common.Interface.CAutomation1Comm.CAutoAxis.CommandText |
| get_CommandText | GetAccessorDeclaration | L1805–1808 | string Drilling.Common.Interface.CAutomation1Comm.CAutoAxis.CommandText.get |
| FeedComplete | PropertyDeclaration | L1826–1826 | bool Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState.FeedComplete |
| get_FeedComplete | GetAccessorDeclaration | L1826–1826 | bool Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState.FeedComplete.get |
| set_FeedComplete | InitAccessorDeclaration | L1826–1826 | void Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState.FeedComplete.init |
| ExecuteConfiguredHomeSpeedFunction | MethodDeclaration | L1833–1870 | string Drilling.Common.Interface.CAutomation1Comm.ExecuteConfiguredHomeSpeedFunction(Controller, System.Collections.Generic.IReadOnlyList<string>) |
| ConfiguredHomeSpeedAxis | MethodDeclaration | L1872–1872 | AxisParameterCategory Drilling.Common.Interface.CAutomation1Comm.ConfiguredHomeSpeedAxis(ConfiguredParameters, string) |
| ValidateConfiguredHomeSpeedAxis | MethodDeclaration | L1873–1881 | string Drilling.Common.Interface.CAutomation1Comm.ValidateConfiguredHomeSpeedAxis(string) |
| IsMofReadinessReadRequest | MethodDeclaration | L1885–1891 | bool Drilling.Common.Interface.CAutomation1Comm.IsMofReadinessReadRequest(string) |
| ExecuteVariableFunction | MethodDeclaration | L1893–1909 | string Drilling.Common.Interface.CAutomation1Comm.ExecuteVariableFunction(Controller, string[]) |
| ExecuteMofReadinessFunction | MethodDeclaration | L1911–1924 | string Drilling.Common.Interface.CAutomation1Comm.ExecuteMofReadinessFunction(string[], int, System.Func<int, long>, System.Action<int, long>) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `DefaultTaskIndex` · L13–13

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L13-L13)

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

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L14-L14)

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

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L15-L15)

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

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L16-L16)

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

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L19-L19)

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

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L20-L20)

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

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L21-L21)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Controller? Drilling.Common.Interface.CAutomation1Comm._controller |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Controller? |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_activeBufferedRunCancellation` · L22–22

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:22–22](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L22-L22)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.CancellationTokenSource? Drilling.Common.Interface.CAutomation1Comm._activeBufferedRunCancellation |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Threading.CancellationTokenSource? |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_bufferedRunChanged` · L23–23

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L23-L23)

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

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L24-L24)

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

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L25-L25)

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

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L26-L26)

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

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:27–27](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L27-L27)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<int, System.Collections.Generic.IReadOnlyList<string>, string?>? Drilling.Common.Interface.CAutomation1Comm.AxisValidator |
| 접근/수식자 | Internal / internal |
| 반환/값 타입 | System.Func<int, System.Collections.Generic.IReadOnlyList<string>, string?>? |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_AxisValidator` · L27–27

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:27–27](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L27-L27)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<int, System.Collections.Generic.IReadOnlyList<string>, string?>? Drilling.Common.Interface.CAutomation1Comm.AxisValidator.get |
| 접근/수식자 | Internal / get |
| 반환/값 타입 | System.Func<int, System.Collections.Generic.IReadOnlyList<string>, string?>? |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_AxisValidator` · L27–27

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:27–27](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L27-L27)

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

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:30–55](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L30-L55)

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
| 46 | CloseController | resolved | void Drilling.Common.Interface.CAutomation1Comm.CloseController() · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1701 |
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

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:57–75](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L57-L75)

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
| 59 | CancelActiveBufferedRun | resolved | void Drilling.Common.Interface.CAutomation1Comm.CancelActiveBufferedRun() · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:452 |
| 60 | _commLock.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 64 | _statusReadLock.WaitAsync(cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 64 | _statusReadLock.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 66 | CloseController | resolved | void Drilling.Common.Interface.CAutomation1Comm.CloseController() · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1701 |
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

### MethodDeclaration `Execute` · L77–162

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:77–162](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L77-L162)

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
| 79 | CancelActiveBufferedRunIfStopCommand | resolved | void Drilling.Common.Interface.CAutomation1Comm.CancelActiveBufferedRunIfStopCommand(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:444 |
| 80 | AcquireCommandLockOrReadBufferedStatus(function, cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<string?> System.Threading.Tasks.Task<string?>.ConfigureAwait(bool) |
| 80 | AcquireCommandLockOrReadBufferedStatus | resolved | System.Threading.Tasks.Task<string?> Drilling.Common.Interface.CAutomation1Comm.AcquireCommandLockOrReadBufferedStatus(string, System.Threading.CancellationToken) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:164 |
| 92 | _statusReadLock.WaitAsync(cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 92 | _statusReadLock.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 94 | ConnectLocked | resolved | bool Drilling.Common.Interface.CAutomation1Comm.ConnectLocked() · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:598 |
| 97 | Sanitize | resolved | string Drilling.Common.Interface.CAutomation1Comm.Sanitize(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1780 |
| 101 | EnsureController | resolved | Controller Drilling.Common.Interface.CAutomation1Comm.EnsureController() · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1686 |
| 102 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 103 | IsBufferedRunCommand | resolved | bool Drilling.Common.Interface.CAutomation1Comm.IsBufferedRunCommand(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:460 |
| 105 | CancellationTokenSource.CreateLinkedTokenSource | resolved | System.Threading.CancellationTokenSource System.Threading.CancellationTokenSource.CreateLinkedTokenSource(System.Threading.CancellationToken) |
| 107 | RegisterActiveBufferedRun | resolved | void Drilling.Common.Interface.CAutomation1Comm.RegisterActiveBufferedRun(System.Threading.CancellationTokenSource, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:217 |
| 109 | _statusReadLock.Release | resolved | int System.Threading.SemaphoreSlim.Release() |
| 118 | Task.Run | resolved | System.Threading.Tasks.Task<string> System.Threading.Tasks.Task.Run<string>(System.Func<string>, System.Threading.CancellationToken) |
| 119 | RememberTaskStatusResponse | resolved | void Drilling.Common.Interface.CAutomation1Comm.RememberTaskStatusResponse(string, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:426 |
| 123 | SetState | resolved | void Drilling.Common.Interface.CCommBase.SetState(Drilling.Common.Interface.EN_COMM_STATE) · Drilling.Common/Interface/CComm.cs:114 |
| 133 | CreateErrorResponse | candidate | OverloadResolutionFailure |
| 136 | SetCommandError | resolved | void Drilling.Common.Interface.CCommBase.SetCommandError(string) · Drilling.Common/Interface/CComm.cs:132 |
| 136 | CreateErrorMessage | candidate | OverloadResolutionFailure |
| 137 | SetState | resolved | void Drilling.Common.Interface.CCommBase.SetState(Drilling.Common.Interface.EN_COMM_STATE) · Drilling.Common/Interface/CComm.cs:114 |
| 142 | CreateErrorResponse | resolved | string Drilling.Common.Interface.CAutomation1Comm.CreateErrorResponse(System.Exception) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1785 |
| 145 | SetError | resolved | void Drilling.Common.Interface.CCommBase.SetError(System.Exception) · Drilling.Common/Interface/CComm.cs:120 |
| 153 | _statusReadLock.Release | resolved | int System.Threading.SemaphoreSlim.Release() |
| 155 | FinishBufferedRunAfterStatusReads(bufferedRunCancellation).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 155 | FinishBufferedRunAfterStatusReads | resolved | System.Threading.Tasks.Task Drilling.Common.Interface.CAutomation1Comm.FinishBufferedRunAfterStatusReads(System.Threading.CancellationTokenSource) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:202 |
| 159 | _commLock.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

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
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsBufferedRunCommand(function) |
| 103 | if | 조건에 따라 분기합니다: if (IsBufferedRunCommand(function)) |
| 105 | assignment | 값을 대상에 대입합니다: bufferedRunCancellation = CancellationTokenSource.CreateLinkedTokenSource(cancellationToken) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancellationTokenSource.CreateLinkedTokenSource(cancellationToken) |
| 106 | assignment | 값을 대상에 대입합니다: executeCancellationToken = bufferedRunCancellation.Token |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RegisterActiveBufferedRun(bufferedRunCancellation, function) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _statusReadLock.Release() |
| 110 | assignment | 값을 대상에 대입합니다: statusReadLocked = false |
| 118 | await | 비동기 완료를 기다립니다: await Task.Run(SelectValue, executeCancellationToken) |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(SelectValue, executeCancellationToken) |
| 118 | local-declaration | 지역 변수를 선언합니다: var response = await Task.Run(SelectValue, executeCancellationToken); |
| 118 | variable-initializer | 변수의 초기값을 지정합니다: response = await Task.Run(SelectValue, executeCancellationToken) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RememberTaskStatusResponse(function, response) |
| 120 | assignment | 값을 대상에 대입합니다: LastSent = function |
| 121 | assignment | 값을 대상에 대입합니다: LastReceived = response |
| 122 | assignment | 값을 대상에 대입합니다: LastError = "" |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetState(EN_COMM_STATE.Online) |
| 124 | return | 호출자에게 값 또는 제어를 반환합니다: return LastReceived; |
| 126 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) when (executeCancellationToken.IsCancellationRequested) |
| 128 | assignment | 값을 대상에 대입합니다: LastReceived = "" |
| 129 | throw | 예외를 발생/전달합니다: throw; |
| 131 | catch | 지정 예외를 처리합니다: catch (Aerotech.Automation1.ControllerOperationException ex) |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateErrorResponse(ex) |
| 133 | local-declaration | 지역 변수를 선언합니다: var response = CreateErrorResponse(ex); |
| 133 | variable-initializer | 변수의 초기값을 지정합니다: response = CreateErrorResponse(ex) |
| 134 | assignment | 값을 대상에 대입합니다: LastSent = function |
| 135 | assignment | 값을 대상에 대입합니다: LastReceived = response |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetCommandError(CreateErrorMessage(ex)) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateErrorMessage(ex) |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetState(EN_COMM_STATE.Online) |
| 138 | return | 호출자에게 값 또는 제어를 반환합니다: return response; |
| 140 | catch | 지정 예외를 처리합니다: catch (Exception ex) |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateErrorResponse(ex) |
| 142 | local-declaration | 지역 변수를 선언합니다: var response = CreateErrorResponse(ex); |
| 142 | variable-initializer | 변수의 초기값을 지정합니다: response = CreateErrorResponse(ex) |
| 143 | assignment | 값을 대상에 대입합니다: LastSent = function |
| 144 | assignment | 값을 대상에 대입합니다: LastReceived = response |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetError(ex) |
| 146 | return | 호출자에게 값 또는 제어를 반환합니다: return response; |
| 148 | finally | 종료 정리 구간입니다: finally |
| 150 | try | 예외 처리 범위입니다: try |
| 152 | if | 조건에 따라 분기합니다: if (statusReadLocked) |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _statusReadLock.Release() |
| 154 | if | 조건에 따라 분기합니다: if (bufferedRunCancellation is not null) |
| 155 | await | 비동기 완료를 기다립니다: await FinishBufferedRunAfterStatusReads(bufferedRunCancellation).ConfigureAwait(false) |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FinishBufferedRunAfterStatusReads(bufferedRunCancellation).ConfigureAwait(false) |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FinishBufferedRunAfterStatusReads(bufferedRunCancellation) |
| 157 | finally | 종료 정리 구간입니다: finally |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _commLock.Release() |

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
 N3["L103 if"]
 N1 -->|포함| N3
 N4["L126 catch"]
 N1 -->|포함| N4
 N5["L131 catch"]
 N1 -->|포함| N5
 N6["L140 catch"]
 N1 -->|포함| N6
 N7["L148 finally"]
 N1 -->|포함| N7
 N8["L150 try"]
 N7 -->|포함| N8
 N9["L152 if"]
 N8 -->|포함| N9
 N10["L154 if"]
 N8 -->|포함| N10
 N11["L157 finally"]
 N8 -->|포함| N11
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectValue` · L113–116

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:113–116](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L113-L116)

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
| 115 | ExecuteAutomation1Function | resolved | string Drilling.Common.Interface.CAutomation1Comm.ExecuteAutomation1Function(Controller, string, System.Threading.CancellationToken) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:651 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAutomation1Function(controller, function, executeCancellationToken) |
| 115 | return | 호출자에게 값 또는 제어를 반환합니다: return ExecuteAutomation1Function(controller, function, executeCancellationToken); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AcquireCommandLockOrReadBufferedStatus` · L164–200

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:164–200](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L164-L200)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L80-L80) | AcquireCommandLockOrReadBufferedStatus | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 166 | IsBufferedRunReadOnlyStatusRequest | resolved | bool Drilling.Common.Interface.CAutomation1Comm.IsBufferedRunReadOnlyStatusRequest(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:374 |
| 166 | TryReadTaskStatusRequest | resolved | bool Drilling.Common.Interface.CAutomation1Comm.TryReadTaskStatusRequest(string, out int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:517 |
| 168 | _commLock.WaitAsync(token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 168 | _commLock.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 174 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 178 | TryReadActiveBufferedRunTaskStatus | resolved | bool Drilling.Common.Interface.CAutomation1Comm.TryReadActiveBufferedRunTaskStatus(string, out string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:260 |
| 180 | TryExecuteActiveBufferedRunStatusRead(function, token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<string?> System.Threading.Tasks.Task<string?>.ConfigureAwait(bool) |
| 180 | TryExecuteActiveBufferedRunStatusRead | resolved | System.Threading.Tasks.Task<string?> Drilling.Common.Interface.CAutomation1Comm.TryExecuteActiveBufferedRunStatusRead(string, System.Threading.CancellationToken) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:299 |
| 186 | CancellationTokenSource.CreateLinkedTokenSource | resolved | System.Threading.CancellationTokenSource System.Threading.CancellationTokenSource.CreateLinkedTokenSource(System.Threading.CancellationToken) |
| 187 | _commLock.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 189 | Task.WhenAny(acquired, changed.WaitAsync(wait.Token)).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<System.Threading.Tasks.Task> System.Threading.Tasks.Task<System.Threading.Tasks.Task>.ConfigureAwait(bool) |
| 189 | Task.WhenAny | resolved | System.Threading.Tasks.Task<System.Threading.Tasks.Task> System.Threading.Tasks.Task.WhenAny(System.Threading.Tasks.Task, System.Threading.Tasks.Task) |
| 189 | changed.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.Threading.CancellationToken) |
| 190 | wait.Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |
| 193 | acquired.ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsBufferedRunReadOnlyStatusRequest(function) |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryReadTaskStatusRequest(function, out _) |
| 166 | if | 조건에 따라 분기합니다: if (!IsBufferedRunReadOnlyStatusRequest(function) && !TryReadTaskStatusRequest(function, out _)) |
| 168 | await | 비동기 완료를 기다립니다: await _commLock.WaitAsync(token).ConfigureAwait(false) |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _commLock.WaitAsync(token).ConfigureAwait(false) |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _commLock.WaitAsync(token) |
| 169 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 172 | while | 조건을 먼저 확인하며 반복합니다: while (true) |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 175 | local-declaration | 지역 변수를 선언합니다: Task changed; |
| 176 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_activeBufferedRunLock) |
| 177 | assignment | 값을 대상에 대입합니다: changed = _bufferedRunChanged.Task |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryReadActiveBufferedRunTaskStatus(function, out var taskStatus) |
| 178 | if | 조건에 따라 분기합니다: if (TryReadActiveBufferedRunTaskStatus(function, out var taskStatus)) |
| 179 | return | 호출자에게 값 또는 제어를 반환합니다: return taskStatus; |
| 180 | await | 비동기 완료를 기다립니다: await TryExecuteActiveBufferedRunStatusRead(function, token).ConfigureAwait(false) |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryExecuteActiveBufferedRunStatusRead(function, token).ConfigureAwait(false) |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryExecuteActiveBufferedRunStatusRead(function, token) |
| 180 | local-declaration | 지역 변수를 선언합니다: var status = await TryExecuteActiveBufferedRunStatusRead(function, token).ConfigureAwait(false); |
| 180 | variable-initializer | 변수의 초기값을 지정합니다: status = await TryExecuteActiveBufferedRunStatusRead(function, token).ConfigureAwait(false) |
| 181 | if | 조건에 따라 분기합니다: if (status is not null) |
| 182 | return | 호출자에게 값 또는 제어를 반환합니다: return status; |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancellationTokenSource.CreateLinkedTokenSource(token) |
| 186 | using-declaration | 정리할 자원을 선언합니다: using var wait = CancellationTokenSource.CreateLinkedTokenSource(token); |
| 186 | variable-initializer | 변수의 초기값을 지정합니다: wait = CancellationTokenSource.CreateLinkedTokenSource(token) |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _commLock.WaitAsync(wait.Token) |
| 187 | local-declaration | 지역 변수를 선언합니다: var acquired = _commLock.WaitAsync(wait.Token); |
| 187 | variable-initializer | 변수의 초기값을 지정합니다: acquired = _commLock.WaitAsync(wait.Token) |
| 188 | if | 조건에 따라 분기합니다: if (!acquired.IsCompleted) |
| 189 | await | 비동기 완료를 기다립니다: await Task.WhenAny(acquired, changed.WaitAsync(wait.Token)).ConfigureAwait(false) |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.WhenAny(acquired, changed.WaitAsync(wait.Token)).ConfigureAwait(false) |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.WhenAny(acquired, changed.WaitAsync(wait.Token)) |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: changed.WaitAsync(wait.Token) |
| 190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: wait.Cancel() |
| 191 | try | 예외 처리 범위입니다: try |
| 193 | await | 비동기 완료를 기다립니다: await acquired.ConfigureAwait(false) |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: acquired.ConfigureAwait(false) |
| 194 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 196 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) when (!token.IsCancellationRequested) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AcquireCommandLockOrReadBufferedStatus"]
 N0["L166 if"]
 M -->|포함| N0
 N1["L172 while"]
 M -->|포함| N1
 N2["L176 lock"]
 N1 -->|포함| N2
 N3["L178 if"]
 N1 -->|포함| N3
 N4["L181 if"]
 N1 -->|포함| N4
 N5["L188 if"]
 N1 -->|포함| N5
 N6["L191 try"]
 N1 -->|포함| N6
 N7["L196 catch"]
 N6 -->|포함| N7
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FinishBufferedRunAfterStatusReads` · L202–215

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:202–215](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L202-L215)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:155–155](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L155-L155) | FinishBufferedRunAfterStatusReads | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 205 | _statusReadLock.WaitAsync().ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 205 | _statusReadLock.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync() |
| 208 | UnregisterActiveBufferedRun | resolved | void Drilling.Common.Interface.CAutomation1Comm.UnregisterActiveBufferedRun(System.Threading.CancellationTokenSource) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:238 |
| 209 | cancellation.Dispose | resolved | void System.Threading.CancellationTokenSource.Dispose() |
| 213 | _statusReadLock.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 205 | await | 비동기 완료를 기다립니다: await _statusReadLock.WaitAsync().ConfigureAwait(false) |
| 205 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _statusReadLock.WaitAsync().ConfigureAwait(false) |
| 205 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _statusReadLock.WaitAsync() |
| 206 | try | 예외 처리 범위입니다: try |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UnregisterActiveBufferedRun(cancellation) |
| 209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellation.Dispose() |
| 211 | finally | 종료 정리 구간입니다: finally |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _statusReadLock.Release() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FinishBufferedRunAfterStatusReads"]
 N0["L206 try"]
 M -->|포함| N0
 N1["L211 finally"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RegisterActiveBufferedRun` · L217–236

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:217–236](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L217-L236)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:107–107](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L107-L107) | RegisterActiveBufferedRun | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 219 | TryGetAutomationBody | resolved | bool Drilling.Common.Interface.CAutomation1Comm.TryGetAutomationBody(string, out string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:568 |
| 220 | SplitPipe | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitPipe(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1736 |
| 221 | new HashSet<int> | resolved | System.Collections.Generic.HashSet<int>.HashSet() |
| 222 | fields[1].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 225 | tasks.Add | resolved | bool System.Collections.Generic.HashSet<int>.Add(int) |
| 225 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(string, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1741 |
| 228 | tasks.Add | resolved | bool System.Collections.Generic.HashSet<int>.Add(int) |
| 228 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(System.Collections.Generic.IReadOnlyList<string>, int, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1746 |
| 232 | new Dictionary<int, CBufferedRunTaskState> | resolved | System.Collections.Generic.Dictionary<int, Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState>.Dictionary() |
| 234 | SignalBufferedRunChanged | resolved | void Drilling.Common.Interface.CAutomation1Comm.SignalBufferedRunChanged() · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:253 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetAutomationBody(function, out var body) |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitPipe(body) |
| 220 | local-declaration | 지역 변수를 선언합니다: var fields = SplitPipe(body); |
| 220 | variable-initializer | 변수의 초기값을 지정합니다: fields = SplitPipe(body) |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<int>() |
| 221 | local-declaration | 지역 변수를 선언합니다: var tasks = new HashSet<int>(); |
| 221 | variable-initializer | 변수의 초기값을 지정합니다: tasks = new HashSet<int>() |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields[1].Equals("BUFFERED_RUN_GROUP", StringComparison.OrdinalIgnoreCase) |
| 222 | if | 조건에 따라 분기합니다: if (fields.Length > 1 && fields[1].Equals("BUFFERED_RUN_GROUP", StringComparison.OrdinalIgnoreCase)) |
| 224 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: index += 2 |
| 224 | variable-initializer | 변수의 초기값을 지정합니다: index = 5 |
| 224 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 5; index + 1 < fields.Length; index += 2) |
| 225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tasks.Add(ReadInt(fields[index], "TASK")) |
| 225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(fields[index], "TASK") |
| 227 | else | 앞 조건이 거짓인 경로입니다: else |
| 228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tasks.Add(ReadInt(fields, 2, DefaultTaskIndex, "TASK")) |
| 228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(fields, 2, DefaultTaskIndex, "TASK") |
| 229 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_activeBufferedRunLock) |
| 231 | assignment | 값을 대상에 대입합니다: _activeBufferedRunCancellation = cancellation |
| 232 | assignment | 값을 대상에 대입합니다: _activeBufferedRunTaskStates = new Dictionary<int, CBufferedRunTaskState>() |
| 232 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int, CBufferedRunTaskState>() |
| 233 | assignment | 값을 대상에 대입합니다: _activeBufferedRunRequestedTasks = tasks |
| 234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SignalBufferedRunChanged() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RegisterActiveBufferedRun"]
 N0["L222 if"]
 M -->|포함| N0
 N1["L224 for"]
 N0 -->|포함| N1
 N2["L227 else"]
 N0 -->|포함| N2
 N3["L229 lock"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UnregisterActiveBufferedRun` · L238–250

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:238–250](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L238-L250)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:208–208](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L208-L208) | UnregisterActiveBufferedRun | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 242 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 245 | new Dictionary<int, CBufferedRunTaskState> | resolved | System.Collections.Generic.Dictionary<int, Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState>.Dictionary() |
| 246 | new HashSet<int> | resolved | System.Collections.Generic.HashSet<int>.HashSet() |
| 247 | SignalBufferedRunChanged | resolved | void Drilling.Common.Interface.CAutomation1Comm.SignalBufferedRunChanged() · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:253 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 240 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_activeBufferedRunLock) |
| 242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_activeBufferedRunCancellation, cancellation) |
| 242 | if | 조건에 따라 분기합니다: if (ReferenceEquals(_activeBufferedRunCancellation, cancellation)) |
| 244 | assignment | 값을 대상에 대입합니다: _activeBufferedRunCancellation = null |
| 245 | assignment | 값을 대상에 대입합니다: _activeBufferedRunTaskStates = new Dictionary<int, CBufferedRunTaskState>() |
| 245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int, CBufferedRunTaskState>() |
| 246 | assignment | 값을 대상에 대입합니다: _activeBufferedRunRequestedTasks = new HashSet<int>() |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<int>() |
| 247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SignalBufferedRunChanged() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UnregisterActiveBufferedRun"]
 N0["L240 lock"]
 M -->|포함| N0
 N1["L242 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SignalBufferedRunChanged` · L253–258

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:253–258](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L253-L258)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CAutomation1Comm.SignalBufferedRunChanged() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:234–234](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L234-L234) | SignalBufferedRunChanged | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:247–247](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L247-L247) | SignalBufferedRunChanged | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 256 | new | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 257 | previous.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 255 | local-declaration | 지역 변수를 선언합니다: var previous = _bufferedRunChanged; |
| 255 | variable-initializer | 변수의 초기값을 지정합니다: previous = _bufferedRunChanged |
| 256 | assignment | 값을 대상에 대입합니다: _bufferedRunChanged = new(TaskCreationOptions.RunContinuationsAsynchronously) |
| 256 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(TaskCreationOptions.RunContinuationsAsynchronously) |
| 257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: previous.TrySetResult() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryReadActiveBufferedRunTaskStatus` · L260–297

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:260–297](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L260-L297)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:178–178](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L178-L178) | TryReadActiveBufferedRunTaskStatus | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 263 | TryReadTaskStatusRequest | resolved | bool Drilling.Common.Interface.CAutomation1Comm.TryReadTaskStatusRequest(string, out int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:517 |
| 275 | _activeBufferedRunTaskStates.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<int, Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState>.TryGetValue(int, out Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState) |
| 277 | _activeBufferedRunRequestedTasks.Contains | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlySet<int>.Contains(int) |
| 277 | _lastTaskStatusResponses.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<int, string>.TryGetValue(int, out string) |
| 283 | FormatBufferedRunTaskStatusStarting | resolved | string Drilling.Common.Interface.CAutomation1Comm.FormatBufferedRunTaskStatusStarting(int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1097 |
| 288 | FormatActiveBufferedRunTaskStatus | resolved | string Drilling.Common.Interface.CAutomation1Comm.FormatActiveBufferedRunTaskStatus(Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1090 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 262 | assignment | 값을 대상에 대입합니다: response = "" |
| 263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryReadTaskStatusRequest(function, out var taskIndex) |
| 263 | if | 조건에 따라 분기합니다: if (!TryReadTaskStatusRequest(function, out var taskIndex)) |
| 265 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 268 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_activeBufferedRunLock) |
| 270 | if | 조건에 따라 분기합니다: if (_activeBufferedRunCancellation is null) |
| 272 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 275 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _activeBufferedRunTaskStates.TryGetValue(taskIndex, out var state) |
| 275 | if | 조건에 따라 분기합니다: if (!_activeBufferedRunTaskStates.TryGetValue(taskIndex, out var state)) |
| 277 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _activeBufferedRunRequestedTasks.Contains(taskIndex) |
| 277 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lastTaskStatusResponses.TryGetValue(taskIndex, out var lastResponse) |
| 277 | if | 조건에 따라 분기합니다: if (!_activeBufferedRunRequestedTasks.Contains(taskIndex) && _lastTaskStatusResponses.TryGetValue(taskIndex, out var lastResponse)) |
| 279 | assignment | 값을 대상에 대입합니다: response = lastResponse |
| 281 | else | 앞 조건이 거짓인 경로입니다: else |
| 283 | assignment | 값을 대상에 대입합니다: response = FormatBufferedRunTaskStatusStarting(taskIndex) |
| 283 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatBufferedRunTaskStatusStarting(taskIndex) |
| 286 | else | 앞 조건이 거짓인 경로입니다: else |
| 288 | assignment | 값을 대상에 대입합니다: response = FormatActiveBufferedRunTaskStatus(state) |
| 288 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatActiveBufferedRunTaskStatus(state) |
| 289 | assignment | 값을 대상에 대입합니다: _lastTaskStatusResponses[taskIndex] = response |
| 292 | assignment | 값을 대상에 대입합니다: LastSent = function |
| 293 | assignment | 값을 대상에 대입합니다: LastReceived = response |
| 294 | assignment | 값을 대상에 대입합니다: LastError = "" |
| 295 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryReadActiveBufferedRunTaskStatus"]
 N0["L263 if"]
 M -->|포함| N0
 N1["L268 lock"]
 M -->|포함| N1
 N2["L270 if"]
 N1 -->|포함| N2
 N3["L275 if"]
 N1 -->|포함| N3
 N4["L277 if"]
 N3 -->|포함| N4
 N5["L281 else"]
 N4 -->|포함| N5
 N6["L286 else"]
 N3 -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryExecuteActiveBufferedRunStatusRead` · L299–357

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:299–357](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L299-L357)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:180–180](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L180-L180) | TryExecuteActiveBufferedRunStatusRead | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 301 | IsBufferedRunReadOnlyStatusRequest | resolved | bool Drilling.Common.Interface.CAutomation1Comm.IsBufferedRunReadOnlyStatusRequest(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:374 |
| 312 | _statusReadLock.WaitAsync(cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 312 | _statusReadLock.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 317 | TryGetActiveBufferedRunController | resolved | bool Drilling.Common.Interface.CAutomation1Comm.TryGetActiveBufferedRunController(out Controller) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:359 |
| 324 | Task.Run(ReadBufferedRunStatus, cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<string> System.Threading.Tasks.Task<string>.ConfigureAwait(bool) |
| 324 | Task.Run | resolved | System.Threading.Tasks.Task<string> System.Threading.Tasks.Task.Run<string>(System.Func<string>, System.Threading.CancellationToken) |
| 325 | RememberTaskStatusResponse | resolved | void Drilling.Common.Interface.CAutomation1Comm.RememberTaskStatusResponse(string, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:426 |
| 329 | SetState | resolved | void Drilling.Common.Interface.CCommBase.SetState(Drilling.Common.Interface.EN_COMM_STATE) · Drilling.Common/Interface/CComm.cs:114 |
| 338 | CreateErrorResponse | candidate | OverloadResolutionFailure |
| 341 | SetCommandError | resolved | void Drilling.Common.Interface.CCommBase.SetCommandError(string) · Drilling.Common/Interface/CComm.cs:132 |
| 341 | CreateErrorMessage | candidate | OverloadResolutionFailure |
| 342 | SetState | resolved | void Drilling.Common.Interface.CCommBase.SetState(Drilling.Common.Interface.EN_COMM_STATE) · Drilling.Common/Interface/CComm.cs:114 |
| 347 | CreateErrorResponse | resolved | string Drilling.Common.Interface.CAutomation1Comm.CreateErrorResponse(System.Exception) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1785 |
| 350 | SetError | resolved | void Drilling.Common.Interface.CCommBase.SetError(System.Exception) · Drilling.Common/Interface/CComm.cs:120 |
| 355 | _statusReadLock.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsBufferedRunReadOnlyStatusRequest(function) |
| 301 | if | 조건에 따라 분기합니다: if (!IsBufferedRunReadOnlyStatusRequest(function)) |
| 303 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 306 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_activeBufferedRunLock) |
| 308 | if | 조건에 따라 분기합니다: if (_activeBufferedRunCancellation is null) |
| 309 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 312 | await | 비동기 완료를 기다립니다: await _statusReadLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 312 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _statusReadLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 312 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _statusReadLock.WaitAsync(cancellationToken) |
| 313 | try | 예외 처리 범위입니다: try |
| 317 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetActiveBufferedRunController(out var controller) |
| 317 | if | 조건에 따라 분기합니다: if (!TryGetActiveBufferedRunController(out var controller)) |
| 318 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 324 | await | 비동기 완료를 기다립니다: await Task.Run(ReadBufferedRunStatus, cancellationToken).ConfigureAwait(false) |
| 324 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(ReadBufferedRunStatus, cancellationToken).ConfigureAwait(false) |
| 324 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(ReadBufferedRunStatus, cancellationToken) |
| 324 | local-declaration | 지역 변수를 선언합니다: var response = await Task.Run(ReadBufferedRunStatus, cancellationToken).ConfigureAwait(false); |
| 324 | variable-initializer | 변수의 초기값을 지정합니다: response = await Task.Run(ReadBufferedRunStatus, cancellationToken).ConfigureAwait(false) |
| 325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RememberTaskStatusResponse(function, response) |
| 326 | assignment | 값을 대상에 대입합니다: LastSent = function |
| 327 | assignment | 값을 대상에 대입합니다: LastReceived = response |
| 328 | assignment | 값을 대상에 대입합니다: LastError = "" |
| 329 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetState(EN_COMM_STATE.Online) |
| 330 | return | 호출자에게 값 또는 제어를 반환합니다: return response; |
| 332 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) when (cancellationToken.IsCancellationRequested) |
| 334 | throw | 예외를 발생/전달합니다: throw; |
| 336 | catch | 지정 예외를 처리합니다: catch (Aerotech.Automation1.ControllerOperationException ex) |
| 338 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateErrorResponse(ex) |
| 338 | local-declaration | 지역 변수를 선언합니다: var response = CreateErrorResponse(ex); |
| 338 | variable-initializer | 변수의 초기값을 지정합니다: response = CreateErrorResponse(ex) |
| 339 | assignment | 값을 대상에 대입합니다: LastSent = function |
| 340 | assignment | 값을 대상에 대입합니다: LastReceived = response |
| 341 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetCommandError(CreateErrorMessage(ex)) |
| 341 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateErrorMessage(ex) |
| 342 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetState(EN_COMM_STATE.Online) |
| 343 | return | 호출자에게 값 또는 제어를 반환합니다: return response; |
| 345 | catch | 지정 예외를 처리합니다: catch (Exception ex) |
| 347 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateErrorResponse(ex) |
| 347 | local-declaration | 지역 변수를 선언합니다: var response = CreateErrorResponse(ex); |
| 347 | variable-initializer | 변수의 초기값을 지정합니다: response = CreateErrorResponse(ex) |
| 348 | assignment | 값을 대상에 대입합니다: LastSent = function |
| 349 | assignment | 값을 대상에 대입합니다: LastReceived = response |
| 350 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetError(ex) |
| 351 | return | 호출자에게 값 또는 제어를 반환합니다: return response; |
| 353 | finally | 종료 정리 구간입니다: finally |
| 355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _statusReadLock.Release() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryExecuteActiveBufferedRunStatusRead"]
 N0["L301 if"]
 M -->|포함| N0
 N1["L306 lock"]
 M -->|포함| N1
 N2["L308 if"]
 N1 -->|포함| N2
 N3["L313 try"]
 M -->|포함| N3
 N4["L317 if"]
 N3 -->|포함| N4
 N5["L332 catch"]
 N3 -->|포함| N5
 N6["L336 catch"]
 N3 -->|포함| N6
 N7["L345 catch"]
 N3 -->|포함| N7
 N8["L353 finally"]
 N3 -->|포함| N8
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ReadBufferedRunStatus` · L319–322

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:319–322](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L319-L322)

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
| 321 | ExecuteAutomation1Function | resolved | string Drilling.Common.Interface.CAutomation1Comm.ExecuteAutomation1Function(Controller, string, System.Threading.CancellationToken) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:651 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAutomation1Function(controller, function, cancellationToken) |
| 321 | return | 호출자에게 값 또는 제어를 반환합니다: return ExecuteAutomation1Function(controller, function, cancellationToken); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryGetActiveBufferedRunController` · L359–372

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:359–372](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L359-L372)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:317–317](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L317-L317) | TryGetActiveBufferedRunController | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 361 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_activeBufferedRunLock) |
| 363 | if | 조건에 따라 분기합니다: if (_activeBufferedRunCancellation is null &#124;&#124; _controller is null &#124;&#124; ConnectionState != EN_COMM_STATE.Online) |
| 365 | assignment | 값을 대상에 대입합니다: controller = null ! |
| 366 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 369 | assignment | 값을 대상에 대입합니다: controller = _controller |
| 370 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryGetActiveBufferedRunController"]
 N0["L361 lock"]
 M -->|포함| N0
 N1["L363 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsBufferedRunReadOnlyStatusRequest` · L374–424

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:374–424](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L374-L424)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:166–166](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L166-L166) | IsBufferedRunReadOnlyStatusRequest | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:301–301](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L301-L301) | IsBufferedRunReadOnlyStatusRequest | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 376 | TryGetAutomationBody | resolved | bool Drilling.Common.Interface.CAutomation1Comm.TryGetAutomationBody(string, out string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:568 |
| 381 | ReadAutomationSection | resolved | string Drilling.Common.Interface.CAutomation1Comm.ReadAutomationSection(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:592 |
| 382 | section.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 384 | IsMofReadinessReadRequest | resolved | bool Drilling.Common.Interface.CAutomation1Comm.IsMofReadinessReadRequest(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1885 |
| 387 | section.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 389 | SplitPipe | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitPipe(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1736 |
| 390 | fields[1].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 393 | section.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 395 | SplitColon | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitColon(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1731 |
| 396 | tokens[2].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 399 | section.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 401 | SplitColon | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitColon(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1731 |
| 402 | tokens[2].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 405 | section.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 407 | body.Contains | resolved | bool string.Contains(char, System.StringComparison) |
| 409 | SplitPipe | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitPipe(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1736 |
| 410 | fields[1].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 413 | SplitColon | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitColon(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1731 |
| 414 | tokens[2].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 417 | section.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 419 | SplitColon | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitColon(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1731 |
| 420 | tokens[1].Equals | resolved | bool string.Equals(string?, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 376 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetAutomationBody(function, out var body) |
| 376 | if | 조건에 따라 분기합니다: if (!TryGetAutomationBody(function, out var body)) |
| 378 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 381 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadAutomationSection(body) |
| 381 | local-declaration | 지역 변수를 선언합니다: var section = ReadAutomationSection(body); |
| 381 | variable-initializer | 변수의 초기값을 지정합니다: section = ReadAutomationSection(body) |
| 382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: section.Equals("VARIABLE", StringComparison.OrdinalIgnoreCase) |
| 382 | if | 조건에 따라 분기합니다: if (section.Equals("VARIABLE", StringComparison.OrdinalIgnoreCase)) |
| 384 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsMofReadinessReadRequest(function) |
| 384 | return | 호출자에게 값 또는 제어를 반환합니다: return IsMofReadinessReadRequest(function); |
| 387 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: section.Equals("FEEDBACK", StringComparison.OrdinalIgnoreCase) |
| 387 | if | 조건에 따라 분기합니다: if (section.Equals("FEEDBACK", StringComparison.OrdinalIgnoreCase)) |
| 389 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitPipe(body) |
| 389 | local-declaration | 지역 변수를 선언합니다: var fields = SplitPipe(body); |
| 389 | variable-initializer | 변수의 초기값을 지정합니다: fields = SplitPipe(body) |
| 390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields[1].Equals("READ_AUX", StringComparison.OrdinalIgnoreCase) |
| 390 | return | 호출자에게 값 또는 제어를 반환합니다: return fields.Length >= 2 && fields[1].Equals("READ_AUX", StringComparison.OrdinalIgnoreCase); |
| 393 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: section.Equals("AXIS", StringComparison.OrdinalIgnoreCase) |
| 393 | if | 조건에 따라 분기합니다: if (section.Equals("AXIS", StringComparison.OrdinalIgnoreCase)) |
| 395 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitColon(body) |
| 395 | local-declaration | 지역 변수를 선언합니다: var tokens = SplitColon(body); |
| 395 | variable-initializer | 변수의 초기값을 지정합니다: tokens = SplitColon(body) |
| 396 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[2].Equals("READ", StringComparison.OrdinalIgnoreCase) |
| 396 | return | 호출자에게 값 또는 제어를 반환합니다: return tokens.Length >= 3 && tokens[2].Equals("READ", StringComparison.OrdinalIgnoreCase); |
| 399 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: section.Equals("IO", StringComparison.OrdinalIgnoreCase) |
| 399 | if | 조건에 따라 분기합니다: if (section.Equals("IO", StringComparison.OrdinalIgnoreCase)) |
| 401 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitColon(body) |
| 401 | local-declaration | 지역 변수를 선언합니다: var tokens = SplitColon(body); |
| 401 | variable-initializer | 변수의 초기값을 지정합니다: tokens = SplitColon(body) |
| 402 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[2].Equals("READ", StringComparison.OrdinalIgnoreCase) |
| 402 | return | 호출자에게 값 또는 제어를 반환합니다: return tokens.Length >= 3 && tokens[2].Equals("READ", StringComparison.OrdinalIgnoreCase); |
| 405 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: section.Equals("TASK", StringComparison.OrdinalIgnoreCase) |
| 405 | if | 조건에 따라 분기합니다: if (section.Equals("TASK", StringComparison.OrdinalIgnoreCase)) |
| 407 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: body.Contains('&#124;', StringComparison.Ordinal) |
| 407 | if | 조건에 따라 분기합니다: if (body.Contains('&#124;', StringComparison.Ordinal)) |
| 409 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitPipe(body) |
| 409 | local-declaration | 지역 변수를 선언합니다: var fields = SplitPipe(body); |
| 409 | variable-initializer | 변수의 초기값을 지정합니다: fields = SplitPipe(body) |
| 410 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields[1].Equals("LINE_STATUS", StringComparison.OrdinalIgnoreCase) |
| 410 | return | 호출자에게 값 또는 제어를 반환합니다: return fields.Length >= 2 && fields[1].Equals("LINE_STATUS", StringComparison.OrdinalIgnoreCase); |
| 413 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitColon(body) |
| 413 | local-declaration | 지역 변수를 선언합니다: var tokens = SplitColon(body); |
| 413 | variable-initializer | 변수의 초기값을 지정합니다: tokens = SplitColon(body) |
| 414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[2].Equals("LINE_STATUS", StringComparison.OrdinalIgnoreCase) |
| 414 | return | 호출자에게 값 또는 제어를 반환합니다: return tokens.Length >= 3 && tokens[2].Equals("LINE_STATUS", StringComparison.OrdinalIgnoreCase); |
| 417 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: section.Equals("SYSTEM", StringComparison.OrdinalIgnoreCase) |
| 417 | if | 조건에 따라 분기합니다: if (section.Equals("SYSTEM", StringComparison.OrdinalIgnoreCase)) |
| 419 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitColon(body) |
| 419 | local-declaration | 지역 변수를 선언합니다: var tokens = SplitColon(body); |
| 419 | variable-initializer | 변수의 초기값을 지정합니다: tokens = SplitColon(body) |
| 420 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[1].Equals("PROCESSOR_USAGE", StringComparison.OrdinalIgnoreCase) |
| 420 | return | 호출자에게 값 또는 제어를 반환합니다: return tokens.Length >= 2 && tokens[1].Equals("PROCESSOR_USAGE", StringComparison.OrdinalIgnoreCase); |
| 423 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["IsBufferedRunReadOnlyStatusRequest"]
 N0["L376 if"]
 M -->|포함| N0
 N1["L382 if"]
 M -->|포함| N1
 N2["L387 if"]
 M -->|포함| N2
 N3["L393 if"]
 M -->|포함| N3
 N4["L399 if"]
 M -->|포함| N4
 N5["L405 if"]
 M -->|포함| N5
 N6["L407 if"]
 N5 -->|포함| N6
 N7["L417 if"]
 M -->|포함| N7
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RememberTaskStatusResponse` · L426–442

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:426–442](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L426-L442)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:119–119](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L119-L119) | RememberTaskStatusResponse | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:325–325](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L325-L325) | RememberTaskStatusResponse | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 428 | TryReadTaskStatusRequest | resolved | bool Drilling.Common.Interface.CAutomation1Comm.TryReadTaskStatusRequest(string, out int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:517 |
| 433 | response.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 428 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryReadTaskStatusRequest(function, out var taskIndex) |
| 428 | if | 조건에 따라 분기합니다: if (!TryReadTaskStatusRequest(function, out var taskIndex)) |
| 430 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 433 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: response.StartsWith("OK:TASK:", StringComparison.OrdinalIgnoreCase) |
| 433 | if | 조건에 따라 분기합니다: if (!response.StartsWith("OK:TASK:", StringComparison.OrdinalIgnoreCase)) |
| 435 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 438 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_activeBufferedRunLock) |
| 440 | assignment | 값을 대상에 대입합니다: _lastTaskStatusResponses[taskIndex] = response |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RememberTaskStatusResponse"]
 N0["L428 if"]
 M -->|포함| N0
 N1["L433 if"]
 M -->|포함| N1
 N2["L438 lock"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CancelActiveBufferedRunIfStopCommand` · L444–450

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:444–450](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L444-L450)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:79–79](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L79-L79) | CancelActiveBufferedRunIfStopCommand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 446 | IsBufferedRunStopCommand | resolved | bool Drilling.Common.Interface.CAutomation1Comm.IsBufferedRunStopCommand(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:477 |
| 448 | CancelActiveBufferedRun | resolved | void Drilling.Common.Interface.CAutomation1Comm.CancelActiveBufferedRun() · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:452 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 446 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsBufferedRunStopCommand(function) |
| 446 | if | 조건에 따라 분기합니다: if (IsBufferedRunStopCommand(function)) |
| 448 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelActiveBufferedRun() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CancelActiveBufferedRunIfStopCommand"]
 N0["L446 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CancelActiveBufferedRun` · L452–458

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:452–458](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L452-L458)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CAutomation1Comm.CancelActiveBufferedRun() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:59–59](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L59-L59) | CancelActiveBufferedRun | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:448–448](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L448-L448) | CancelActiveBufferedRun | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 456 | .Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 454 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_activeBufferedRunLock) |
| 456 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Cancel() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CancelActiveBufferedRun"]
 N0["L454 lock"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsBufferedRunCommand` · L460–475

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:460–475](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L460-L475)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:103–103](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L103-L103) | IsBufferedRunCommand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 462 | TryGetAutomationBody | resolved | bool Drilling.Common.Interface.CAutomation1Comm.TryGetAutomationBody(string, out string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:568 |
| 467 | ReadAutomationSection | resolved | string Drilling.Common.Interface.CAutomation1Comm.ReadAutomationSection(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:592 |
| 468 | section.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 473 | SplitPipe | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitPipe(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1736 |
| 474 | fields[1].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 474 | fields[1].Equals | resolved | bool string.Equals(string?, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 462 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetAutomationBody(function, out var body) |
| 462 | if | 조건에 따라 분기합니다: if (!TryGetAutomationBody(function, out var body)) |
| 464 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 467 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadAutomationSection(body) |
| 467 | local-declaration | 지역 변수를 선언합니다: var section = ReadAutomationSection(body); |
| 467 | variable-initializer | 변수의 초기값을 지정합니다: section = ReadAutomationSection(body) |
| 468 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: section.Equals("SCRIPT", StringComparison.OrdinalIgnoreCase) |
| 468 | if | 조건에 따라 분기합니다: if (!section.Equals("SCRIPT", StringComparison.OrdinalIgnoreCase)) |
| 470 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 473 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitPipe(body) |
| 473 | local-declaration | 지역 변수를 선언합니다: var fields = SplitPipe(body); |
| 473 | variable-initializer | 변수의 초기값을 지정합니다: fields = SplitPipe(body) |
| 474 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields[1].Equals("BUFFERED_RUN", StringComparison.OrdinalIgnoreCase) |
| 474 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields[1].Equals("BUFFERED_RUN_GROUP", StringComparison.OrdinalIgnoreCase) |
| 474 | return | 호출자에게 값 또는 제어를 반환합니다: return fields.Length >= 2 && (fields[1].Equals("BUFFERED_RUN", StringComparison.OrdinalIgnoreCase) &#124;&#124; fields[1].Equals("BUFFERED_RUN_GROUP", StringComparison.OrdinalIgnoreCase)); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["IsBufferedRunCommand"]
 N0["L462 if"]
 M -->|포함| N0
 N1["L468 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsBufferedRunStopCommand` · L477–503

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:477–503](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L477-L503)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:446–446](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L446-L446) | IsBufferedRunStopCommand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 479 | TryGetAutomationBody | resolved | bool Drilling.Common.Interface.CAutomation1Comm.TryGetAutomationBody(string, out string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:568 |
| 484 | ReadAutomationSection | resolved | string Drilling.Common.Interface.CAutomation1Comm.ReadAutomationSection(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:592 |
| 485 | section.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 487 | SplitPipe | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitPipe(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1736 |
| 488 | fields[1].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 491 | section.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 493 | IsTaskStopCommand | resolved | bool Drilling.Common.Interface.CAutomation1Comm.IsTaskStopCommand(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:505 |
| 496 | section.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 498 | SplitColon | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitColon(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1731 |
| 499 | tokens[2].Equals | resolved | bool string.Equals(string?, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 479 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetAutomationBody(function, out var body) |
| 479 | if | 조건에 따라 분기합니다: if (!TryGetAutomationBody(function, out var body)) |
| 481 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 484 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadAutomationSection(body) |
| 484 | local-declaration | 지역 변수를 선언합니다: var section = ReadAutomationSection(body); |
| 484 | variable-initializer | 변수의 초기값을 지정합니다: section = ReadAutomationSection(body) |
| 485 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: section.Equals("SCRIPT", StringComparison.OrdinalIgnoreCase) |
| 485 | if | 조건에 따라 분기합니다: if (section.Equals("SCRIPT", StringComparison.OrdinalIgnoreCase)) |
| 487 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitPipe(body) |
| 487 | local-declaration | 지역 변수를 선언합니다: var fields = SplitPipe(body); |
| 487 | variable-initializer | 변수의 초기값을 지정합니다: fields = SplitPipe(body) |
| 488 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields[1].Equals("STOP", StringComparison.OrdinalIgnoreCase) |
| 488 | return | 호출자에게 값 또는 제어를 반환합니다: return fields.Length >= 2 && fields[1].Equals("STOP", StringComparison.OrdinalIgnoreCase); |
| 491 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: section.Equals("TASK", StringComparison.OrdinalIgnoreCase) |
| 491 | if | 조건에 따라 분기합니다: if (section.Equals("TASK", StringComparison.OrdinalIgnoreCase)) |
| 493 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsTaskStopCommand(body) |
| 493 | return | 호출자에게 값 또는 제어를 반환합니다: return IsTaskStopCommand(body); |
| 496 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: section.Equals("AXIS", StringComparison.OrdinalIgnoreCase) |
| 496 | if | 조건에 따라 분기합니다: if (section.Equals("AXIS", StringComparison.OrdinalIgnoreCase)) |
| 498 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitColon(body) |
| 498 | local-declaration | 지역 변수를 선언합니다: var tokens = SplitColon(body); |
| 498 | variable-initializer | 변수의 초기값을 지정합니다: tokens = SplitColon(body) |
| 499 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[2].Equals("STOP", StringComparison.OrdinalIgnoreCase) |
| 499 | return | 호출자에게 값 또는 제어를 반환합니다: return tokens.Length >= 3 && tokens[2].Equals("STOP", StringComparison.OrdinalIgnoreCase); |
| 502 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["IsBufferedRunStopCommand"]
 N0["L479 if"]
 M -->|포함| N0
 N1["L485 if"]
 M -->|포함| N1
 N2["L491 if"]
 M -->|포함| N2
 N3["L496 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsTaskStopCommand` · L505–515

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:505–515](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L505-L515)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:493–493](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L493-L493) | IsTaskStopCommand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 507 | body.Contains | resolved | bool string.Contains(char, System.StringComparison) |
| 509 | SplitPipe | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitPipe(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1736 |
| 510 | fields[1].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 513 | SplitColon | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitColon(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1731 |
| 514 | tokens[2].Equals | resolved | bool string.Equals(string?, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 507 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: body.Contains('&#124;', StringComparison.Ordinal) |
| 507 | if | 조건에 따라 분기합니다: if (body.Contains('&#124;', StringComparison.Ordinal)) |
| 509 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitPipe(body) |
| 509 | local-declaration | 지역 변수를 선언합니다: var fields = SplitPipe(body); |
| 509 | variable-initializer | 변수의 초기값을 지정합니다: fields = SplitPipe(body) |
| 510 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields[1].Equals("STOP", StringComparison.OrdinalIgnoreCase) |
| 510 | return | 호출자에게 값 또는 제어를 반환합니다: return fields.Length >= 2 && fields[1].Equals("STOP", StringComparison.OrdinalIgnoreCase); |
| 513 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitColon(body) |
| 513 | local-declaration | 지역 변수를 선언합니다: var tokens = SplitColon(body); |
| 513 | variable-initializer | 변수의 초기값을 지정합니다: tokens = SplitColon(body) |
| 514 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[2].Equals("STOP", StringComparison.OrdinalIgnoreCase) |
| 514 | return | 호출자에게 값 또는 제어를 반환합니다: return tokens.Length >= 3 && tokens[2].Equals("STOP", StringComparison.OrdinalIgnoreCase); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["IsTaskStopCommand"]
 N0["L507 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryReadTaskStatusRequest` · L517–566

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:517–566](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L517-L566)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:166–166](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L166-L166) | TryReadTaskStatusRequest | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:263–263](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L263-L263) | TryReadTaskStatusRequest | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:428–428](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L428-L428) | TryReadTaskStatusRequest | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 520 | TryGetAutomationBody | resolved | bool Drilling.Common.Interface.CAutomation1Comm.TryGetAutomationBody(string, out string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:568 |
| 527 | ReadAutomationSection | resolved | string Drilling.Common.Interface.CAutomation1Comm.ReadAutomationSection(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:592 |
| 528 | section.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 530 | SplitPipe | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitPipe(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1736 |
| 531 | fields[1].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 533 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(System.Collections.Generic.IReadOnlyList<string>, int, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1746 |
| 538 | section.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 540 | body.Contains | resolved | bool string.Contains(char, System.StringComparison) |
| 542 | SplitPipe | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitPipe(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1736 |
| 543 | fields[1].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 545 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(System.Collections.Generic.IReadOnlyList<string>, int, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1746 |
| 551 | SplitColon | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitColon(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1731 |
| 552 | tokens[2].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 554 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(string, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1741 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 519 | assignment | 값을 대상에 대입합니다: taskIndex = DefaultTaskIndex |
| 520 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetAutomationBody(function, out var body) |
| 520 | if | 조건에 따라 분기합니다: if (!TryGetAutomationBody(function, out var body)) |
| 522 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 525 | try | 예외 처리 범위입니다: try |
| 527 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadAutomationSection(body) |
| 527 | local-declaration | 지역 변수를 선언합니다: var section = ReadAutomationSection(body); |
| 527 | variable-initializer | 변수의 초기값을 지정합니다: section = ReadAutomationSection(body) |
| 528 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: section.Equals("SCRIPT", StringComparison.OrdinalIgnoreCase) |
| 528 | if | 조건에 따라 분기합니다: if (section.Equals("SCRIPT", StringComparison.OrdinalIgnoreCase)) |
| 530 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitPipe(body) |
| 530 | local-declaration | 지역 변수를 선언합니다: var fields = SplitPipe(body); |
| 530 | variable-initializer | 변수의 초기값을 지정합니다: fields = SplitPipe(body) |
| 531 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields[1].Equals("STATUS", StringComparison.OrdinalIgnoreCase) |
| 531 | if | 조건에 따라 분기합니다: if (fields.Length >= 2 && fields[1].Equals("STATUS", StringComparison.OrdinalIgnoreCase)) |
| 533 | assignment | 값을 대상에 대입합니다: taskIndex = ReadInt(fields, 2, DefaultTaskIndex, "TASK") |
| 533 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(fields, 2, DefaultTaskIndex, "TASK") |
| 534 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 538 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: section.Equals("TASK", StringComparison.OrdinalIgnoreCase) |
| 538 | if | 조건에 따라 분기합니다: if (section.Equals("TASK", StringComparison.OrdinalIgnoreCase)) |
| 540 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: body.Contains('&#124;', StringComparison.Ordinal) |
| 540 | if | 조건에 따라 분기합니다: if (body.Contains('&#124;', StringComparison.Ordinal)) |
| 542 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitPipe(body) |
| 542 | local-declaration | 지역 변수를 선언합니다: var fields = SplitPipe(body); |
| 542 | variable-initializer | 변수의 초기값을 지정합니다: fields = SplitPipe(body) |
| 543 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields[1].Equals("STATUS", StringComparison.OrdinalIgnoreCase) |
| 543 | if | 조건에 따라 분기합니다: if (fields.Length >= 2 && fields[1].Equals("STATUS", StringComparison.OrdinalIgnoreCase)) |
| 545 | assignment | 값을 대상에 대입합니다: taskIndex = ReadInt(fields, 2, DefaultTaskIndex, "TASK") |
| 545 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(fields, 2, DefaultTaskIndex, "TASK") |
| 546 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 549 | else | 앞 조건이 거짓인 경로입니다: else |
| 551 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitColon(body) |
| 551 | local-declaration | 지역 변수를 선언합니다: var tokens = SplitColon(body); |
| 551 | variable-initializer | 변수의 초기값을 지정합니다: tokens = SplitColon(body) |
| 552 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[2].Equals("STATUS", StringComparison.OrdinalIgnoreCase) |
| 552 | if | 조건에 따라 분기합니다: if (tokens.Length >= 3 && tokens[2].Equals("STATUS", StringComparison.OrdinalIgnoreCase)) |
| 554 | assignment | 값을 대상에 대입합니다: taskIndex = ReadInt(tokens[1], "TASK") |
| 554 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(tokens[1], "TASK") |
| 555 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 560 | catch | 지정 예외를 처리합니다: catch (InvalidOperationException) |
| 562 | assignment | 값을 대상에 대입합니다: taskIndex = DefaultTaskIndex |
| 565 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryReadTaskStatusRequest"]
 N0["L520 if"]
 M -->|포함| N0
 N1["L525 try"]
 M -->|포함| N1
 N2["L528 if"]
 N1 -->|포함| N2
 N3["L531 if"]
 N2 -->|포함| N3
 N4["L538 if"]
 N1 -->|포함| N4
 N5["L540 if"]
 N4 -->|포함| N5
 N6["L543 if"]
 N5 -->|포함| N6
 N7["L549 else"]
 N5 -->|포함| N7
 N8["L552 if"]
 N7 -->|포함| N8
 N9["L560 catch"]
 N1 -->|포함| N9
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryGetAutomationBody` · L568–590

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:568–590](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L568-L590)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:219–219](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L219-L219) | TryGetAutomationBody | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:376–376](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L376-L376) | TryGetAutomationBody | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:462–462](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L462-L462) | TryGetAutomationBody | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:479–479](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L479-L479) | TryGetAutomationBody | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:520–520](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L520-L520) | TryGetAutomationBody | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1887–1887](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1887-L1887) | TryGetAutomationBody | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 571 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 576 | function.Trim | resolved | string string.Trim() |
| 577 | command.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 577 | command.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 582 | command.IndexOf | resolved | int string.IndexOf(char, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 570 | assignment | 값을 대상에 대입합니다: body = "" |
| 571 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(function) |
| 571 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(function)) |
| 573 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 576 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: function.Trim() |
| 576 | local-declaration | 지역 변수를 선언합니다: var command = function.Trim(); |
| 576 | variable-initializer | 변수의 초기값을 지정합니다: command = function.Trim() |
| 577 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.StartsWith("AUTOMATION1:", StringComparison.OrdinalIgnoreCase) |
| 577 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.StartsWith("A1:", StringComparison.OrdinalIgnoreCase) |
| 577 | if | 조건에 따라 분기합니다: if (!command.StartsWith("AUTOMATION1:", StringComparison.OrdinalIgnoreCase) && !command.StartsWith("A1:", StringComparison.OrdinalIgnoreCase)) |
| 579 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 582 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.IndexOf(':', StringComparison.Ordinal) |
| 582 | local-declaration | 지역 변수를 선언합니다: var prefixEnd = command.IndexOf(':', StringComparison.Ordinal); |
| 582 | variable-initializer | 변수의 초기값을 지정합니다: prefixEnd = command.IndexOf(':', StringComparison.Ordinal) |
| 583 | if | 조건에 따라 분기합니다: if (prefixEnd < 0 &#124;&#124; prefixEnd + 1 >= command.Length) |
| 585 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 588 | assignment | 값을 대상에 대입합니다: body = command[(prefixEnd + 1)..] |
| 589 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryGetAutomationBody"]
 N0["L571 if"]
 M -->|포함| N0
 N1["L577 if"]
 M -->|포함| N1
 N2["L583 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadAutomationSection` · L592–596

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:592–596](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L592-L596)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:381–381](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L381-L381) | ReadAutomationSection | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:467–467](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L467-L467) | ReadAutomationSection | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:484–484](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L484-L484) | ReadAutomationSection | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:527–527](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L527-L527) | ReadAutomationSection | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 594 | body.IndexOfAny | resolved | int string.IndexOfAny(char[]) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 594 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: body.IndexOfAny([':', '&#124;']) |
| 594 | local-declaration | 지역 변수를 선언합니다: var sectionEnd = body.IndexOfAny([':', '&#124;']); |
| 594 | variable-initializer | 변수의 초기값을 지정합니다: sectionEnd = body.IndexOfAny([':', '&#124;']) |
| 595 | conditional-expression | 조건에 따라 결과식을 선택합니다: sectionEnd >= 0 ? body[..sectionEnd] : body |
| 595 | return | 호출자에게 값 또는 제어를 반환합니다: return sectionEnd >= 0 ? body[..sectionEnd] : body; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ConnectLocked` · L598–634

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:598–634](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L598-L634)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CAutomation1Comm.ConnectLocked() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L94-L94) | ConnectLocked | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 600 | CloseController | resolved | void Drilling.Common.Interface.CAutomation1Comm.CloseController() · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1701 |
| 601 | Math.Max | resolved | int System.Math.Max(int, int) |
| 607 | ConnectController | resolved | Controller Drilling.Common.Interface.CAutomation1Comm.ConnectController() · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:636 |
| 610 | _controller.Start | unresolved | None |
| 614 | .Invoke | candidate | OverloadResolutionFailure |
| 614 | _controller.Runtime.Axes.Select(axis => axis.AxisName).ToArray | unresolved | None |
| 614 | _controller.Runtime.Axes.Select | unresolved | None |
| 617 | CloseController | resolved | void Drilling.Common.Interface.CAutomation1Comm.CloseController() · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1701 |
| 618 | SetError | candidate | OverloadResolutionFailure |
| 623 | SetState | resolved | void Drilling.Common.Interface.CCommBase.SetState(Drilling.Common.Interface.EN_COMM_STATE) · Drilling.Common/Interface/CComm.cs:114 |
| 629 | CloseController | resolved | void Drilling.Common.Interface.CAutomation1Comm.CloseController() · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1701 |
| 633 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?, System.Exception?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 600 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CloseController() |
| 601 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, Option.RetryCount) |
| 601 | local-declaration | 지역 변수를 선언합니다: var retryCount = Math.Max(1, Option.RetryCount); |
| 601 | variable-initializer | 변수의 초기값을 지정합니다: retryCount = Math.Max(1, Option.RetryCount) |
| 602 | local-declaration | 지역 변수를 선언합니다: Exception? lastException = null; |
| 602 | variable-initializer | 변수의 초기값을 지정합니다: lastException = null |
| 603 | variable-initializer | 변수의 초기값을 지정합니다: tryNo = 0 |
| 603 | for | 초기화·조건·증감이 있는 반복입니다: for (var tryNo = 0; tryNo < retryCount; tryNo++) |
| 605 | try | 예외 처리 범위입니다: try |
| 607 | assignment | 값을 대상에 대입합니다: _controller = ConnectController() |
| 607 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ConnectController() |
| 608 | if | 조건에 따라 분기합니다: if (!_controller.IsRunning) |
| 610 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _controller.Start() |
| 614 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(Data.Number, _controller.Runtime.Axes.Select(axis => axis.AxisName).ToArray()) |
| 614 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _controller.Runtime.Axes.Select(axis => axis.AxisName).ToArray() |
| 614 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _controller.Runtime.Axes.Select(axis => axis.AxisName) |
| 614 | local-declaration | 지역 변수를 선언합니다: var mismatch = AxisValidator?.Invoke(Data.Number, _controller.Runtime.Axes.Select(axis => axis.AxisName).ToArray()); |
| 614 | variable-initializer | 변수의 초기값을 지정합니다: mismatch = AxisValidator?.Invoke(Data.Number, _controller.Runtime.Axes.Select(axis => axis.AxisName).ToArray()) |
| 615 | if | 조건에 따라 분기합니다: if (mismatch is not null) |
| 617 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CloseController() |
| 618 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetError(mismatch) |
| 619 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 622 | assignment | 값을 대상에 대입합니다: LastError = "" |
| 623 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetState(EN_COMM_STATE.Online) |
| 624 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 626 | catch | 지정 예외를 처리합니다: catch (Exception ex) |
| 628 | assignment | 값을 대상에 대입합니다: lastException = ex |
| 629 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CloseController() |
| 633 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Automation1 connection failed. Endpoint={Option.Endpoint}", lastException) |
| 633 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Automation1 connection failed. Endpoint={Option.Endpoint}", lastException); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ConnectLocked"]
 N0["L603 for"]
 M -->|포함| N0
 N1["L605 try"]
 N0 -->|포함| N1
 N2["L608 if"]
 N1 -->|포함| N2
 N3["L615 if"]
 N1 -->|포함| N3
 N4["L626 catch"]
 N1 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ConnectController` · L636–649

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:636–649](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L636-L649)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Controller Drilling.Common.Interface.CAutomation1Comm.ConnectController() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Controller |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:607–607](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L607-L607) | ConnectController | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 638 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 638 | Option.RemoteAddress.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 638 | Option.RemoteAddress.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 640 | Controller.Connect | unresolved | None |
| 645 | Controller.Connect | unresolved | None |
| 648 | Controller.Connect | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 638 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(Option.RemoteAddress) |
| 638 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Option.RemoteAddress.Equals("LOCAL", StringComparison.OrdinalIgnoreCase) |
| 638 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Option.RemoteAddress.Equals("DEFAULT", StringComparison.OrdinalIgnoreCase) |
| 638 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(Option.RemoteAddress) &#124;&#124; Option.RemoteAddress.Equals("LOCAL", StringComparison.OrdinalIgnoreCase) &#124;&#124; Option.RemoteAddress.Equals("DEFAULT", StringComparison.OrdinalIgnoreCase)) |
| 640 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Controller.Connect() |
| 640 | return | 호출자에게 값 또는 제어를 반환합니다: return Controller.Connect(); |
| 643 | if | 조건에 따라 분기합니다: if (Option.Port <= 0) |
| 645 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Controller.Connect(Option.RemoteAddress) |
| 645 | return | 호출자에게 값 또는 제어를 반환합니다: return Controller.Connect(Option.RemoteAddress); |
| 648 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Controller.Connect(Option.RemoteAddress, Option.Port) |
| 648 | return | 호출자에게 값 또는 제어를 반환합니다: return Controller.Connect(Option.RemoteAddress, Option.Port); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ConnectController"]
 N0["L638 if"]
 M -->|포함| N0
 N1["L643 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteAutomation1Function` · L651–686

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:651–686](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L651-L686)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:115–115](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L115-L115) | ExecuteAutomation1Function | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:321–321](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L321-L321) | ExecuteAutomation1Function | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 653 | function.Trim | resolved | string string.Trim() |
| 654 | command.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 654 | command.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 656 | ExecuteStatus | resolved | string Drilling.Common.Interface.CAutomation1Comm.ExecuteStatus(Controller) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1677 |
| 659 | command.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 659 | command.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 661 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 662 | controller.Runtime.Commands.Execute | unresolved | None |
| 666 | command.IndexOf | resolved | int string.IndexOf(char, System.StringComparison) |
| 668 | body.IndexOfAny | resolved | int string.IndexOfAny(char[]) |
| 670 | section.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 672 | ExecuteSystemFunction | resolved | string Drilling.Common.Interface.CAutomation1Comm.ExecuteSystemFunction(Controller, System.Collections.Generic.IReadOnlyList<string>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1641 |
| 672 | SplitColon | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitColon(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1731 |
| 675 | section.ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 677 | ExecuteScriptFunction | resolved | string Drilling.Common.Interface.CAutomation1Comm.ExecuteScriptFunction(Controller, string, System.Threading.CancellationToken) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:708 |
| 678 | ExecuteTaskFunction | resolved | string Drilling.Common.Interface.CAutomation1Comm.ExecuteTaskFunction(Controller, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:730 |
| 679 | ExecuteCommandFunction | resolved | string Drilling.Common.Interface.CAutomation1Comm.ExecuteCommandFunction(Controller, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:766 |
| 680 | ExecuteAxisFunction | resolved | string Drilling.Common.Interface.CAutomation1Comm.ExecuteAxisFunction(Controller, System.Collections.Generic.IReadOnlyList<string>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1250 |
| 680 | SplitColon | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitColon(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1731 |
| 681 | ExecuteConfiguredHomeSpeedFunction | resolved | string Drilling.Common.Interface.CAutomation1Comm.ExecuteConfiguredHomeSpeedFunction(Controller, System.Collections.Generic.IReadOnlyList<string>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1833 |
| 681 | SplitColon | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitColon(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1731 |
| 682 | ExecuteFeedbackFunction | resolved | string Drilling.Common.Interface.CAutomation1Comm.ExecuteFeedbackFunction(Controller, string[]) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:688 |
| 682 | SplitPipe | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitPipe(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1736 |
| 683 | ExecuteVariableFunction | resolved | string Drilling.Common.Interface.CAutomation1Comm.ExecuteVariableFunction(Controller, string[]) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1893 |
| 683 | SplitPipe | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitPipe(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1736 |
| 684 | ExecuteIoFunction | resolved | string Drilling.Common.Interface.CAutomation1Comm.ExecuteIoFunction(Controller, System.Collections.Generic.IReadOnlyList<string>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1601 |
| 684 | SplitColon | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitColon(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1731 |
| 685 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 653 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: function.Trim() |
| 653 | local-declaration | 지역 변수를 선언합니다: var command = function.Trim(); |
| 653 | variable-initializer | 변수의 초기값을 지정합니다: command = function.Trim() |
| 654 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.Equals("STATUS", StringComparison.OrdinalIgnoreCase) |
| 654 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.Equals("AUTOMATION1:STATUS", StringComparison.OrdinalIgnoreCase) |
| 654 | if | 조건에 따라 분기합니다: if (command.Equals("STATUS", StringComparison.OrdinalIgnoreCase) &#124;&#124; command.Equals("AUTOMATION1:STATUS", StringComparison.OrdinalIgnoreCase)) |
| 656 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteStatus(controller) |
| 656 | return | 호출자에게 값 또는 제어를 반환합니다: return ExecuteStatus(controller); |
| 659 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.StartsWith("AUTOMATION1:", StringComparison.OrdinalIgnoreCase) |
| 659 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.StartsWith("A1:", StringComparison.OrdinalIgnoreCase) |
| 659 | if | 조건에 따라 분기합니다: if (!command.StartsWith("AUTOMATION1:", StringComparison.OrdinalIgnoreCase) && !command.StartsWith("A1:", StringComparison.OrdinalIgnoreCase)) |
| 661 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 662 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.Execute(command, DefaultTaskIndex) |
| 663 | return | 호출자에게 값 또는 제어를 반환합니다: return "OK:COMMAND"; |
| 666 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.IndexOf(':', StringComparison.Ordinal) |
| 666 | local-declaration | 지역 변수를 선언합니다: var prefixEnd = command.IndexOf(':', StringComparison.Ordinal); |
| 666 | variable-initializer | 변수의 초기값을 지정합니다: prefixEnd = command.IndexOf(':', StringComparison.Ordinal) |
| 667 | local-declaration | 지역 변수를 선언합니다: var body = command[(prefixEnd + 1)..]; |
| 667 | variable-initializer | 변수의 초기값을 지정합니다: body = command[(prefixEnd + 1)..] |
| 668 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: body.IndexOfAny([':', '&#124;']) |
| 668 | local-declaration | 지역 변수를 선언합니다: var sectionEnd = body.IndexOfAny([':', '&#124;']); |
| 668 | variable-initializer | 변수의 초기값을 지정합니다: sectionEnd = body.IndexOfAny([':', '&#124;']) |
| 669 | conditional-expression | 조건에 따라 결과식을 선택합니다: sectionEnd >= 0 ? body[..sectionEnd] : body |
| 669 | local-declaration | 지역 변수를 선언합니다: var section = sectionEnd >= 0 ? body[..sectionEnd] : body; |
| 669 | variable-initializer | 변수의 초기값을 지정합니다: section = sectionEnd >= 0 ? body[..sectionEnd] : body |
| 670 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: section.Equals("SYSTEM", StringComparison.OrdinalIgnoreCase) |
| 670 | if | 조건에 따라 분기합니다: if (section.Equals("SYSTEM", StringComparison.OrdinalIgnoreCase)) |
| 672 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteSystemFunction(controller, SplitColon(body)) |
| 672 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitColon(body) |
| 672 | return | 호출자에게 값 또는 제어를 반환합니다: return ExecuteSystemFunction(controller, SplitColon(body)); |
| 675 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: section.ToUpperInvariant() |
| 675 | return | 호출자에게 값 또는 제어를 반환합니다: return section.ToUpperInvariant() switch { "SCRIPT" => ExecuteScriptFunction(controller, body, cancellationToken), "TASK" => ExecuteTaskFunction(controller, body), "COMMAND" => ExecuteCommandFunction(controller, body), "AXIS" => E |
| 675 | switch-expression | 값별 결과식을 선택합니다: section.ToUpperInvariant() switch { "SCRIPT" => ExecuteScriptFunction(controller, body, cancellationToken), "TASK" => ExecuteTaskFunction(controller, body), "COMMAND" => ExecuteCommandFunction(controller, body), "AXIS" => ExecuteA |
| 677 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteScriptFunction(controller, body, cancellationToken) |
| 678 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteTaskFunction(controller, body) |
| 679 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteCommandFunction(controller, body) |
| 680 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxisFunction(controller, SplitColon(body)) |
| 680 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitColon(body) |
| 681 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteConfiguredHomeSpeedFunction(controller, SplitColon(body)) |
| 681 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitColon(body) |
| 682 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteFeedbackFunction(controller, SplitPipe(body)) |
| 682 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitPipe(body) |
| 683 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteVariableFunction(controller, SplitPipe(body)) |
| 683 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitPipe(body) |
| 684 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteIoFunction(controller, SplitColon(body)) |
| 684 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitColon(body) |
| 685 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Automation1 command is unknown: {function}") |
| 685 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Automation1 command is unknown: {function}") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteAutomation1Function"]
 N0["L654 if"]
 M -->|포함| N0
 N1["L659 if"]
 M -->|포함| N1
 N2["L670 if"]
 M -->|포함| N2
 N3["L675 switch-expression"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteFeedbackFunction` · L688–706

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:688–706](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L688-L706)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:682–682](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L682-L682) | ExecuteFeedbackFunction | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 690 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 691 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 695 | new StatusItemConfiguration | unresolved | None |
| 696 | configuration.Axis.Add | unresolved | None |
| 697 | controller.Runtime.Status.GetStatusItems | unresolved | None |
| 698 | Convert.ToDouble | resolved | double System.Convert.ToDouble(object?, System.IFormatProvider?) |
| 698 | GetAxisStatusValue | candidate | OverloadResolutionFailure |
| 698 | new CAutoAxis | resolved | Drilling.Common.Interface.CAutomation1Comm.CAutoAxis.CAutoAxis(string, int?) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1801 |
| 699 | value.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 703 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 704 | controller.Runtime.Commands.Device.DriveSetEncoderPosition | unresolved | None |
| 704 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(string, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1741 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 690 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(fields[2]) |
| 690 | if | 조건에 따라 분기합니다: if (fields.Length < 3 &#124;&#124; string.IsNullOrWhiteSpace(fields[2])) |
| 691 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Auxiliary feedback command requires an axis.") |
| 691 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Auxiliary feedback command requires an axis."); |
| 692 | local-declaration | 지역 변수를 선언합니다: var axis = fields[2]; |
| 692 | variable-initializer | 변수의 초기값을 지정합니다: axis = fields[2] |
| 693 | if | 조건에 따라 분기합니다: if (fields[1] == "READ_AUX") |
| 695 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StatusItemConfiguration() |
| 695 | local-declaration | 지역 변수를 선언합니다: var configuration = new StatusItemConfiguration(); |
| 695 | variable-initializer | 변수의 초기값을 지정합니다: configuration = new StatusItemConfiguration() |
| 696 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: configuration.Axis.Add(AxisStatusItem.AuxiliaryFeedback, axis) |
| 697 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Status.GetStatusItems(configuration) |
| 697 | local-declaration | 지역 변수를 선언합니다: var results = controller.Runtime.Status.GetStatusItems(configuration); |
| 697 | variable-initializer | 변수의 초기값을 지정합니다: results = controller.Runtime.Status.GetStatusItems(configuration) |
| 698 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToDouble(GetAxisStatusValue(results, AxisStatusItem.AuxiliaryFeedback, new CAutoAxis(axis, null)), CultureInfo.InvariantCulture) |
| 698 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetAxisStatusValue(results, AxisStatusItem.AuxiliaryFeedback, new CAutoAxis(axis, null)) |
| 698 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CAutoAxis(axis, null) |
| 698 | local-declaration | 지역 변수를 선언합니다: var value = Convert.ToDouble(GetAxisStatusValue(results, AxisStatusItem.AuxiliaryFeedback, new CAutoAxis(axis, null)), CultureInfo.InvariantCulture); |
| 698 | variable-initializer | 변수의 초기값을 지정합니다: value = Convert.ToDouble(GetAxisStatusValue(results, AxisStatusItem.AuxiliaryFeedback, new CAutoAxis(axis, null)), CultureInfo.InvariantCulture) |
| 699 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.ToString("R", CultureInfo.InvariantCulture) |
| 699 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AUX:{value.ToString("R", CultureInfo.InvariantCulture)}"; |
| 702 | if | 조건에 따라 분기합니다: if (fields[1] != "ZERO_AUX" &#124;&#124; fields.Length != 4) |
| 703 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Unknown auxiliary feedback command.") |
| 703 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Unknown auxiliary feedback command."); |
| 704 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.Device.DriveSetEncoderPosition(axis, DriveEncoderChannel.AuxiliaryEncoder, 0, ReadInt(fields[3], "TASK")) |
| 704 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(fields[3], "TASK") |
| 705 | return | 호출자에게 값 또는 제어를 반환합니다: return "OK:AUX_ZERO"; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteFeedbackFunction"]
 N0["L690 if"]
 M -->|포함| N0
 N1["L693 if"]
 M -->|포함| N1
 N2["L702 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteScriptFunction` · L708–728

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:708–728](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L708-L728)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:677–677](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L677-L677) | ExecuteScriptFunction | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 710 | SplitPipe | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitPipe(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1736 |
| 713 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 716 | fields[1].ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 719 | UploadScript | resolved | string Drilling.Common.Interface.CAutomation1Comm.UploadScript(Controller, System.Collections.Generic.IReadOnlyList<string>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:781 |
| 720 | RunControllerScript | resolved | string Drilling.Common.Interface.CAutomation1Comm.RunControllerScript(Controller, System.Collections.Generic.IReadOnlyList<string>, bool) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:794 |
| 721 | RunControllerScript | resolved | string Drilling.Common.Interface.CAutomation1Comm.RunControllerScript(Controller, System.Collections.Generic.IReadOnlyList<string>, bool) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:794 |
| 722 | RunLocalScript | resolved | string Drilling.Common.Interface.CAutomation1Comm.RunLocalScript(Controller, System.Collections.Generic.IReadOnlyList<string>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:817 |
| 723 | RunBufferedScript | resolved | string Drilling.Common.Interface.CAutomation1Comm.RunBufferedScript(Controller, System.Collections.Generic.IReadOnlyList<string>, System.Threading.CancellationToken) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:834 |
| 724 | RunBufferedScriptGroup | resolved | string Drilling.Common.Interface.CAutomation1Comm.RunBufferedScriptGroup(Controller, System.Collections.Generic.IReadOnlyList<string>, System.Threading.CancellationToken) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:850 |
| 725 | StopTask | resolved | string Drilling.Common.Interface.CAutomation1Comm.StopTask(Controller, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1225 |
| 725 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(System.Collections.Generic.IReadOnlyList<string>, int, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1746 |
| 726 | ReadTaskStatus | resolved | string Drilling.Common.Interface.CAutomation1Comm.ReadTaskStatus(Controller, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1232 |
| 726 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(System.Collections.Generic.IReadOnlyList<string>, int, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1746 |
| 727 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 710 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitPipe(body) |
| 710 | local-declaration | 지역 변수를 선언합니다: var fields = SplitPipe(body); |
| 710 | variable-initializer | 변수의 초기값을 지정합니다: fields = SplitPipe(body) |
| 711 | if | 조건에 따라 분기합니다: if (fields.Length < 2) |
| 713 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Automation1 script command is invalid.") |
| 713 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Automation1 script command is invalid."); |
| 716 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields[1].ToUpperInvariant() |
| 716 | local-declaration | 지역 변수를 선언합니다: var command = fields[1].ToUpperInvariant(); |
| 716 | variable-initializer | 변수의 초기값을 지정합니다: command = fields[1].ToUpperInvariant() |
| 717 | return | 호출자에게 값 또는 제어를 반환합니다: return command switch { "UPLOAD" => UploadScript(controller, fields), "RUN" => RunControllerScript(controller, fields), "RUN_IF_IDLE" => RunControllerScript(controller, fields, requireIdle: true), "RUN_LOCAL" => RunLocalScript(con |
| 717 | switch-expression | 값별 결과식을 선택합니다: command switch { "UPLOAD" => UploadScript(controller, fields), "RUN" => RunControllerScript(controller, fields), "RUN_IF_IDLE" => RunControllerScript(controller, fields, requireIdle: true), "RUN_LOCAL" => RunLocalScript(controller |
| 719 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UploadScript(controller, fields) |
| 720 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunControllerScript(controller, fields) |
| 721 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunControllerScript(controller, fields, requireIdle: true) |
| 722 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunLocalScript(controller, fields) |
| 723 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunBufferedScript(controller, fields, cancellationToken) |
| 724 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunBufferedScriptGroup(controller, fields, cancellationToken) |
| 725 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StopTask(controller, ReadInt(fields, 2, DefaultTaskIndex, "TASK")) |
| 725 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(fields, 2, DefaultTaskIndex, "TASK") |
| 726 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadTaskStatus(controller, ReadInt(fields, 2, DefaultTaskIndex, "TASK")) |
| 726 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(fields, 2, DefaultTaskIndex, "TASK") |
| 727 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Automation1 script command is unknown: {command}") |
| 727 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Automation1 script command is unknown: {command}") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteScriptFunction"]
 N0["L711 if"]
 M -->|포함| N0
 N1["L717 switch-expression"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteTaskFunction` · L730–764

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:730–764](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L730-L764)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:678–678](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L678-L678) | ExecuteTaskFunction | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 732 | body.Contains | resolved | bool string.Contains(char, System.StringComparison) |
| 734 | SplitPipe | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitPipe(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1736 |
| 737 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 740 | fields[1].ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 741 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(System.Collections.Generic.IReadOnlyList<string>, int, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1746 |
| 744 | ReadTaskStatus | resolved | string Drilling.Common.Interface.CAutomation1Comm.ReadTaskStatus(Controller, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1232 |
| 745 | ReadTaskLineStatus | resolved | string Drilling.Common.Interface.CAutomation1Comm.ReadTaskLineStatus(Controller, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1240 |
| 746 | StopTask | resolved | string Drilling.Common.Interface.CAutomation1Comm.StopTask(Controller, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1225 |
| 747 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 750 | SplitColon | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitColon(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1731 |
| 753 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 756 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(string, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1741 |
| 757 | tokens[2].ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 760 | ReadTaskStatus | resolved | string Drilling.Common.Interface.CAutomation1Comm.ReadTaskStatus(Controller, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1232 |
| 761 | ReadTaskLineStatus | resolved | string Drilling.Common.Interface.CAutomation1Comm.ReadTaskLineStatus(Controller, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1240 |
| 762 | StopTask | resolved | string Drilling.Common.Interface.CAutomation1Comm.StopTask(Controller, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1225 |
| 763 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 732 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: body.Contains('&#124;', StringComparison.Ordinal) |
| 732 | if | 조건에 따라 분기합니다: if (body.Contains('&#124;', StringComparison.Ordinal)) |
| 734 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitPipe(body) |
| 734 | local-declaration | 지역 변수를 선언합니다: var fields = SplitPipe(body); |
| 734 | variable-initializer | 변수의 초기값을 지정합니다: fields = SplitPipe(body) |
| 735 | if | 조건에 따라 분기합니다: if (fields.Length < 2) |
| 737 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Automation1 task command is invalid.") |
| 737 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Automation1 task command is invalid."); |
| 740 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields[1].ToUpperInvariant() |
| 740 | local-declaration | 지역 변수를 선언합니다: var pipeCommand = fields[1].ToUpperInvariant(); |
| 740 | variable-initializer | 변수의 초기값을 지정합니다: pipeCommand = fields[1].ToUpperInvariant() |
| 741 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(fields, 2, DefaultTaskIndex, "TASK") |
| 741 | local-declaration | 지역 변수를 선언합니다: var pipeTaskIndex = ReadInt(fields, 2, DefaultTaskIndex, "TASK"); |
| 741 | variable-initializer | 변수의 초기값을 지정합니다: pipeTaskIndex = ReadInt(fields, 2, DefaultTaskIndex, "TASK") |
| 742 | return | 호출자에게 값 또는 제어를 반환합니다: return pipeCommand switch { "STATUS" => ReadTaskStatus(controller, pipeTaskIndex), "LINE_STATUS" => ReadTaskLineStatus(controller, pipeTaskIndex), "STOP" => StopTask(controller, pipeTaskIndex), _ => throw new InvalidOperationExcep |
| 742 | switch-expression | 값별 결과식을 선택합니다: pipeCommand switch { "STATUS" => ReadTaskStatus(controller, pipeTaskIndex), "LINE_STATUS" => ReadTaskLineStatus(controller, pipeTaskIndex), "STOP" => StopTask(controller, pipeTaskIndex), _ => throw new InvalidOperationException($" |
| 744 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadTaskStatus(controller, pipeTaskIndex) |
| 745 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadTaskLineStatus(controller, pipeTaskIndex) |
| 746 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StopTask(controller, pipeTaskIndex) |
| 747 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Automation1 task command is unknown: {pipeCommand}") |
| 747 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Automation1 task command is unknown: {pipeCommand}") |
| 750 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitColon(body) |
| 750 | local-declaration | 지역 변수를 선언합니다: var tokens = SplitColon(body); |
| 750 | variable-initializer | 변수의 초기값을 지정합니다: tokens = SplitColon(body) |
| 751 | if | 조건에 따라 분기합니다: if (tokens.Length < 3) |
| 753 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Automation1 task command is invalid.") |
| 753 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Automation1 task command is invalid."); |
| 756 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(tokens[1], "TASK") |
| 756 | local-declaration | 지역 변수를 선언합니다: var taskIndex = ReadInt(tokens[1], "TASK"); |
| 756 | variable-initializer | 변수의 초기값을 지정합니다: taskIndex = ReadInt(tokens[1], "TASK") |
| 757 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[2].ToUpperInvariant() |
| 757 | local-declaration | 지역 변수를 선언합니다: var command = tokens[2].ToUpperInvariant(); |
| 757 | variable-initializer | 변수의 초기값을 지정합니다: command = tokens[2].ToUpperInvariant() |
| 758 | return | 호출자에게 값 또는 제어를 반환합니다: return command switch { "STATUS" => ReadTaskStatus(controller, taskIndex), "LINE_STATUS" => ReadTaskLineStatus(controller, taskIndex), "STOP" => StopTask(controller, taskIndex), _ => throw new InvalidOperationException($"Automatio |
| 758 | switch-expression | 값별 결과식을 선택합니다: command switch { "STATUS" => ReadTaskStatus(controller, taskIndex), "LINE_STATUS" => ReadTaskLineStatus(controller, taskIndex), "STOP" => StopTask(controller, taskIndex), _ => throw new InvalidOperationException($"Automation1 task |
| 760 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadTaskStatus(controller, taskIndex) |
| 761 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadTaskLineStatus(controller, taskIndex) |
| 762 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StopTask(controller, taskIndex) |
| 763 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Automation1 task command is unknown: {command}") |
| 763 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Automation1 task command is unknown: {command}") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteTaskFunction"]
 N0["L732 if"]
 M -->|포함| N0
 N1["L735 if"]
 N0 -->|포함| N1
 N2["L742 switch-expression"]
 N0 -->|포함| N2
 N3["L751 if"]
 M -->|포함| N3
 N4["L758 switch-expression"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteCommandFunction` · L766–779

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:766–779](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L766-L779)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:679–679](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L679-L679) | ExecuteCommandFunction | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 768 | SplitPipe | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitPipe(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1736 |
| 771 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 774 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(System.Collections.Generic.IReadOnlyList<string>, int, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1746 |
| 776 | ValidateTask | resolved | void Drilling.Common.Interface.CAutomation1Comm.ValidateTask(Controller, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1722 |
| 777 | controller.Runtime.Commands.Execute | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 768 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitPipe(body) |
| 768 | local-declaration | 지역 변수를 선언합니다: var fields = SplitPipe(body); |
| 768 | variable-initializer | 변수의 초기값을 지정합니다: fields = SplitPipe(body) |
| 769 | if | 조건에 따라 분기합니다: if (fields.Length < 3) |
| 771 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Automation1 direct command is invalid. Use AUTOMATION1:COMMAND&#124;task&#124;aeroscript.") |
| 771 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Automation1 direct command is invalid. Use AUTOMATION1:COMMAND&#124;task&#124;aeroscript."); |
| 774 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(fields, 1, DefaultTaskIndex, "TASK") |
| 774 | local-declaration | 지역 변수를 선언합니다: var taskIndex = ReadInt(fields, 1, DefaultTaskIndex, "TASK"); |
| 774 | variable-initializer | 변수의 초기값을 지정합니다: taskIndex = ReadInt(fields, 1, DefaultTaskIndex, "TASK") |
| 775 | local-declaration | 지역 변수를 선언합니다: var aeroScript = fields[2]; |
| 775 | variable-initializer | 변수의 초기값을 지정합니다: aeroScript = fields[2] |
| 776 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateTask(controller, taskIndex) |
| 777 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.Execute(aeroScript, taskIndex) |
| 778 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:COMMAND:{taskIndex}"; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteCommandFunction"]
 N0["L769 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UploadScript` · L781–792

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:781–792](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L781-L792)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:719–719](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L719-L719) | UploadScript | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 785 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 790 | controller.Files.Upload | unresolved | None |
| 791 | Sanitize | resolved | string Drilling.Common.Interface.CAutomation1Comm.Sanitize(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1780 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 783 | if | 조건에 따라 분기합니다: if (fields.Count < 4) |
| 785 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Automation1 script upload command is invalid. Use AUTOMATION1:SCRIPT&#124;UPLOAD&#124;localPath&#124;controllerFile.") |
| 785 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Automation1 script upload command is invalid. Use AUTOMATION1:SCRIPT&#124;UPLOAD&#124;localPath&#124;controllerFile."); |
| 788 | local-declaration | 지역 변수를 선언합니다: var localPath = fields[2]; |
| 788 | variable-initializer | 변수의 초기값을 지정합니다: localPath = fields[2] |
| 789 | local-declaration | 지역 변수를 선언합니다: var controllerFile = fields[3]; |
| 789 | variable-initializer | 변수의 초기값을 지정합니다: controllerFile = fields[3] |
| 790 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Files.Upload(localPath, controllerFile) |
| 791 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(controllerFile) |
| 791 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:SCRIPT:UPLOAD:{Sanitize(controllerFile)}"; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UploadScript"]
 N0["L783 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunControllerScript` · L794–815

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:794–815](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L794-L815)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:720–720](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L720-L720) | RunControllerScript | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:721–721](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L721-L721) | RunControllerScript | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 798 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 801 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(System.Collections.Generic.IReadOnlyList<string>, int, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1746 |
| 803 | ValidateTask | resolved | void Drilling.Common.Interface.CAutomation1Comm.ValidateTask(Controller, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1722 |
| 804 | controller.Compiler.CompileControllerFile | unresolved | None |
| 807 | ReadTaskStatus | resolved | string Drilling.Common.Interface.CAutomation1Comm.ReadTaskStatus(Controller, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1232 |
| 808 | status.Split | resolved | string[] string.Split(char, System.StringSplitOptions) |
| 809 | state.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 809 | state.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 810 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 813 | controller.Runtime.Tasks[taskIndex].Program.Run | unresolved | None |
| 814 | ReadTaskStatus | resolved | string Drilling.Common.Interface.CAutomation1Comm.ReadTaskStatus(Controller, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1232 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 796 | if | 조건에 따라 분기합니다: if (fields.Count < 4) |
| 798 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Automation1 script run command is invalid. Use AUTOMATION1:SCRIPT&#124;RUN&#124;task&#124;controllerFile.") |
| 798 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Automation1 script run command is invalid. Use AUTOMATION1:SCRIPT&#124;RUN&#124;task&#124;controllerFile."); |
| 801 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(fields, 2, DefaultTaskIndex, "TASK") |
| 801 | local-declaration | 지역 변수를 선언합니다: var taskIndex = ReadInt(fields, 2, DefaultTaskIndex, "TASK"); |
| 801 | variable-initializer | 변수의 초기값을 지정합니다: taskIndex = ReadInt(fields, 2, DefaultTaskIndex, "TASK") |
| 802 | local-declaration | 지역 변수를 선언합니다: var controllerFile = fields[3]; |
| 802 | variable-initializer | 변수의 초기값을 지정합니다: controllerFile = fields[3] |
| 803 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateTask(controller, taskIndex) |
| 804 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Compiler.CompileControllerFile(controllerFile, compileWithDebugInformation: true) |
| 804 | local-declaration | 지역 변수를 선언합니다: var compiled = controller.Compiler.CompileControllerFile(controllerFile, compileWithDebugInformation: true); |
| 804 | variable-initializer | 변수의 초기값을 지정합니다: compiled = controller.Compiler.CompileControllerFile(controllerFile, compileWithDebugInformation: true) |
| 805 | if | 조건에 따라 분기합니다: if (requireIdle) |
| 807 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadTaskStatus(controller, taskIndex) |
| 807 | local-declaration | 지역 변수를 선언합니다: var status = ReadTaskStatus(controller, taskIndex); |
| 807 | variable-initializer | 변수의 초기값을 지정합니다: status = ReadTaskStatus(controller, taskIndex) |
| 808 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: status.Split(':') |
| 808 | local-declaration | 지역 변수를 선언합니다: var state = status.Split(':')[3]; |
| 808 | variable-initializer | 변수의 초기값을 지정합니다: state = status.Split(':')[3] |
| 809 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Equals("Idle", StringComparison.OrdinalIgnoreCase) |
| 809 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Equals("ProgramComplete", StringComparison.OrdinalIgnoreCase) |
| 809 | if | 조건에 따라 분기합니다: if (!state.Equals("Idle", StringComparison.OrdinalIgnoreCase) && !state.Equals("ProgramComplete", StringComparison.OrdinalIgnoreCase)) |
| 810 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Task {taskIndex} is not idle: {state}") |
| 810 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Task {taskIndex} is not idle: {state}"); |
| 813 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Tasks[taskIndex].Program.Run(compiled) |
| 814 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadTaskStatus(controller, taskIndex) |
| 814 | return | 호출자에게 값 또는 제어를 반환합니다: return ReadTaskStatus(controller, taskIndex); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunControllerScript"]
 N0["L796 if"]
 M -->|포함| N0
 N1["L805 if"]
 M -->|포함| N1
 N2["L809 if"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunLocalScript` · L817–832

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:817–832](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L817-L832)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:722–722](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L722-L722) | RunLocalScript | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 821 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 824 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(System.Collections.Generic.IReadOnlyList<string>, int, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1746 |
| 827 | ValidateTask | resolved | void Drilling.Common.Interface.CAutomation1Comm.ValidateTask(Controller, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1722 |
| 828 | controller.Files.Upload | unresolved | None |
| 829 | controller.Compiler.CompileControllerFile | unresolved | None |
| 830 | controller.Runtime.Tasks[taskIndex].Program.Run | unresolved | None |
| 831 | ReadTaskStatus | resolved | string Drilling.Common.Interface.CAutomation1Comm.ReadTaskStatus(Controller, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1232 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 819 | if | 조건에 따라 분기합니다: if (fields.Count < 5) |
| 821 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Automation1 local script run command is invalid. Use AUTOMATION1:SCRIPT&#124;RUN_LOCAL&#124;task&#124;localPath&#124;controllerFile.") |
| 821 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Automation1 local script run command is invalid. Use AUTOMATION1:SCRIPT&#124;RUN_LOCAL&#124;task&#124;localPath&#124;controllerFile."); |
| 824 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(fields, 2, DefaultTaskIndex, "TASK") |
| 824 | local-declaration | 지역 변수를 선언합니다: var taskIndex = ReadInt(fields, 2, DefaultTaskIndex, "TASK"); |
| 824 | variable-initializer | 변수의 초기값을 지정합니다: taskIndex = ReadInt(fields, 2, DefaultTaskIndex, "TASK") |
| 825 | local-declaration | 지역 변수를 선언합니다: var localPath = fields[3]; |
| 825 | variable-initializer | 변수의 초기값을 지정합니다: localPath = fields[3] |
| 826 | local-declaration | 지역 변수를 선언합니다: var controllerFile = fields[4]; |
| 826 | variable-initializer | 변수의 초기값을 지정합니다: controllerFile = fields[4] |
| 827 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateTask(controller, taskIndex) |
| 828 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Files.Upload(localPath, controllerFile) |
| 829 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Compiler.CompileControllerFile(controllerFile, compileWithDebugInformation: true) |
| 829 | local-declaration | 지역 변수를 선언합니다: var compiled = controller.Compiler.CompileControllerFile(controllerFile, compileWithDebugInformation: true); |
| 829 | variable-initializer | 변수의 초기값을 지정합니다: compiled = controller.Compiler.CompileControllerFile(controllerFile, compileWithDebugInformation: true) |
| 830 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Tasks[taskIndex].Program.Run(compiled) |
| 831 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadTaskStatus(controller, taskIndex) |
| 831 | return | 호출자에게 값 또는 제어를 반환합니다: return ReadTaskStatus(controller, taskIndex); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunLocalScript"]
 N0["L819 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunBufferedScript` · L834–848

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:834–848](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L834-L848)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:723–723](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L723-L723) | RunBufferedScript | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 838 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 841 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(System.Collections.Generic.IReadOnlyList<string>, int, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1746 |
| 843 | Math.Max | resolved | int System.Math.Max(int, int) |
| 843 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(System.Collections.Generic.IReadOnlyList<string>, int, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1746 |
| 844 | Math.Max | resolved | int System.Math.Max(int, int) |
| 844 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(System.Collections.Generic.IReadOnlyList<string>, int, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1746 |
| 845 | Math.Max | resolved | int System.Math.Max(int, int) |
| 845 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(System.Collections.Generic.IReadOnlyList<string>, int, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1746 |
| 846 | ValidateTask | resolved | void Drilling.Common.Interface.CAutomation1Comm.ValidateTask(Controller, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1722 |
| 847 | RunBufferedControllerFiles | resolved | string Drilling.Common.Interface.CAutomation1Comm.RunBufferedControllerFiles(Controller, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunRequest>, int, int, int, System.Threading.CancellationToken) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:878 |
| 847 | new CBufferedRunRequest | resolved | Drilling.Common.Interface.CAutomation1Comm.CBufferedRunRequest.CBufferedRunRequest(int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1812 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 836 | if | 조건에 따라 분기합니다: if (fields.Count < 7) |
| 838 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Automation1 buffered run command is invalid. Use AUTOMATION1:SCRIPT&#124;BUFFERED_RUN&#124;task&#124;controllerFile&#124;queueSize&#124;linesPerCommand&#124;timeoutMs.") |
| 838 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Automation1 buffered run command is invalid. Use AUTOMATION1:SCRIPT&#124;BUFFERED_RUN&#124;task&#124;controllerFile&#124;queueSize&#124;linesPerCommand&#124;timeoutMs."); |
| 841 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(fields, 2, DefaultTaskIndex, "TASK") |
| 841 | local-declaration | 지역 변수를 선언합니다: var taskIndex = ReadInt(fields, 2, DefaultTaskIndex, "TASK"); |
| 841 | variable-initializer | 변수의 초기값을 지정합니다: taskIndex = ReadInt(fields, 2, DefaultTaskIndex, "TASK") |
| 842 | local-declaration | 지역 변수를 선언합니다: var controllerFile = fields[3]; |
| 842 | variable-initializer | 변수의 초기값을 지정합니다: controllerFile = fields[3] |
| 843 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, ReadInt(fields, 4, 100, "QUEUE_SIZE")) |
| 843 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(fields, 4, 100, "QUEUE_SIZE") |
| 843 | local-declaration | 지역 변수를 선언합니다: var queueSize = Math.Max(1, ReadInt(fields, 4, 100, "QUEUE_SIZE")); |
| 843 | variable-initializer | 변수의 초기값을 지정합니다: queueSize = Math.Max(1, ReadInt(fields, 4, 100, "QUEUE_SIZE")) |
| 844 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(2, ReadInt(fields, 5, 1000, "LINES_PER_COMMAND")) |
| 844 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(fields, 5, 1000, "LINES_PER_COMMAND") |
| 844 | local-declaration | 지역 변수를 선언합니다: var linesPerCommand = Math.Max(2, ReadInt(fields, 5, 1000, "LINES_PER_COMMAND")); |
| 844 | variable-initializer | 변수의 초기값을 지정합니다: linesPerCommand = Math.Max(2, ReadInt(fields, 5, 1000, "LINES_PER_COMMAND")) |
| 845 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, ReadInt(fields, 6, 600000, "TIMEOUT_MS")) |
| 845 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(fields, 6, 600000, "TIMEOUT_MS") |
| 845 | local-declaration | 지역 변수를 선언합니다: var timeoutMs = Math.Max(0, ReadInt(fields, 6, 600000, "TIMEOUT_MS")); |
| 845 | variable-initializer | 변수의 초기값을 지정합니다: timeoutMs = Math.Max(0, ReadInt(fields, 6, 600000, "TIMEOUT_MS")) |
| 846 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateTask(controller, taskIndex) |
| 847 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunBufferedControllerFiles(controller, [new CBufferedRunRequest(taskIndex, controllerFile)], queueSize, linesPerCommand, timeoutMs, cancellationToken) |
| 847 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CBufferedRunRequest(taskIndex, controllerFile) |
| 847 | return | 호출자에게 값 또는 제어를 반환합니다: return RunBufferedControllerFiles(controller, [new CBufferedRunRequest(taskIndex, controllerFile)], queueSize, linesPerCommand, timeoutMs, cancellationToken); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunBufferedScript"]
 N0["L836 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunBufferedScriptGroup` · L850–876

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:850–876](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L850-L876)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:724–724](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L724-L724) | RunBufferedScriptGroup | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 854 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 857 | Math.Max | resolved | int System.Math.Max(int, int) |
| 857 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(System.Collections.Generic.IReadOnlyList<string>, int, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1746 |
| 858 | Math.Max | resolved | int System.Math.Max(int, int) |
| 858 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(System.Collections.Generic.IReadOnlyList<string>, int, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1746 |
| 859 | Math.Max | resolved | int System.Math.Max(int, int) |
| 859 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(System.Collections.Generic.IReadOnlyList<string>, int, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1746 |
| 860 | new List<CBufferedRunRequest> | resolved | System.Collections.Generic.List<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunRequest>.List() |
| 861 | new HashSet<int> | resolved | System.Collections.Generic.HashSet<int>.HashSet() |
| 864 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(System.Collections.Generic.IReadOnlyList<string>, int, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1746 |
| 866 | taskIndexes.Add | resolved | bool System.Collections.Generic.HashSet<int>.Add(int) |
| 868 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 871 | ValidateTask | resolved | void Drilling.Common.Interface.CAutomation1Comm.ValidateTask(Controller, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1722 |
| 872 | requests.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunRequest>.Add(Drilling.Common.Interface.CAutomation1Comm.CBufferedRunRequest) |
| 872 | new CBufferedRunRequest | resolved | Drilling.Common.Interface.CAutomation1Comm.CBufferedRunRequest.CBufferedRunRequest(int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1812 |
| 875 | RunBufferedControllerFiles | resolved | string Drilling.Common.Interface.CAutomation1Comm.RunBufferedControllerFiles(Controller, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunRequest>, int, int, int, System.Threading.CancellationToken) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:878 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 852 | if | 조건에 따라 분기합니다: if (fields.Count < 7 &#124;&#124; (fields.Count - 5) % 2 != 0) |
| 854 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Automation1 buffered run group command is invalid. Use AUTOMATION1:SCRIPT&#124;BUFFERED_RUN_GROUP&#124;queueSize&#124;linesPerCommand&#124;timeoutMs&#124;task&#124;controllerFile...") |
| 854 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Automation1 buffered run group command is invalid. Use AUTOMATION1:SCRIPT&#124;BUFFERED_RUN_GROUP&#124;queueSize&#124;linesPerCommand&#124;timeoutMs&#124;task&#124;controllerFile..."); |
| 857 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, ReadInt(fields, 2, 100, "QUEUE_SIZE")) |
| 857 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(fields, 2, 100, "QUEUE_SIZE") |
| 857 | local-declaration | 지역 변수를 선언합니다: var queueSize = Math.Max(1, ReadInt(fields, 2, 100, "QUEUE_SIZE")); |
| 857 | variable-initializer | 변수의 초기값을 지정합니다: queueSize = Math.Max(1, ReadInt(fields, 2, 100, "QUEUE_SIZE")) |
| 858 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(2, ReadInt(fields, 3, 1000, "LINES_PER_COMMAND")) |
| 858 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(fields, 3, 1000, "LINES_PER_COMMAND") |
| 858 | local-declaration | 지역 변수를 선언합니다: var linesPerCommand = Math.Max(2, ReadInt(fields, 3, 1000, "LINES_PER_COMMAND")); |
| 858 | variable-initializer | 변수의 초기값을 지정합니다: linesPerCommand = Math.Max(2, ReadInt(fields, 3, 1000, "LINES_PER_COMMAND")) |
| 859 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, ReadInt(fields, 4, 600000, "TIMEOUT_MS")) |
| 859 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(fields, 4, 600000, "TIMEOUT_MS") |
| 859 | local-declaration | 지역 변수를 선언합니다: var timeoutMs = Math.Max(0, ReadInt(fields, 4, 600000, "TIMEOUT_MS")); |
| 859 | variable-initializer | 변수의 초기값을 지정합니다: timeoutMs = Math.Max(0, ReadInt(fields, 4, 600000, "TIMEOUT_MS")) |
| 860 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<CBufferedRunRequest>() |
| 860 | local-declaration | 지역 변수를 선언합니다: var requests = new List<CBufferedRunRequest>(); |
| 860 | variable-initializer | 변수의 초기값을 지정합니다: requests = new List<CBufferedRunRequest>() |
| 861 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<int>() |
| 861 | local-declaration | 지역 변수를 선언합니다: var taskIndexes = new HashSet<int>(); |
| 861 | variable-initializer | 변수의 초기값을 지정합니다: taskIndexes = new HashSet<int>() |
| 862 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: index += 2 |
| 862 | variable-initializer | 변수의 초기값을 지정합니다: index = 5 |
| 862 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 5; index + 1 < fields.Count; index += 2) |
| 864 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(fields, index, DefaultTaskIndex, "TASK") |
| 864 | local-declaration | 지역 변수를 선언합니다: var taskIndex = ReadInt(fields, index, DefaultTaskIndex, "TASK"); |
| 864 | variable-initializer | 변수의 초기값을 지정합니다: taskIndex = ReadInt(fields, index, DefaultTaskIndex, "TASK") |
| 865 | local-declaration | 지역 변수를 선언합니다: var controllerFile = fields[index + 1]; |
| 865 | variable-initializer | 변수의 초기값을 지정합니다: controllerFile = fields[index + 1] |
| 866 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: taskIndexes.Add(taskIndex) |
| 866 | if | 조건에 따라 분기합니다: if (!taskIndexes.Add(taskIndex)) |
| 868 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Automation1 buffered run group has duplicated task: {taskIndex}") |
| 868 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Automation1 buffered run group has duplicated task: {taskIndex}"); |
| 871 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateTask(controller, taskIndex) |
| 872 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requests.Add(new CBufferedRunRequest(taskIndex, controllerFile)) |
| 872 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CBufferedRunRequest(taskIndex, controllerFile) |
| 875 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunBufferedControllerFiles(controller, requests, queueSize, linesPerCommand, timeoutMs, cancellationToken) |
| 875 | return | 호출자에게 값 또는 제어를 반환합니다: return RunBufferedControllerFiles(controller, requests, queueSize, linesPerCommand, timeoutMs, cancellationToken); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunBufferedScriptGroup"]
 N0["L852 if"]
 M -->|포함| N0
 N1["L862 for"]
 M -->|포함| N1
 N2["L866 if"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunBufferedControllerFiles` · L878–930

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:878–930](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L878-L930)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:847–847](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L847-L847) | RunBufferedControllerFiles | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:875–875](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L875-L875) | RunBufferedControllerFiles | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 880 | new List<CBufferedRunQueue> | resolved | System.Collections.Generic.List<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue>.List() |
| 881 | new List<Exception> | resolved | System.Collections.Generic.List<System.Exception>.List() |
| 887 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 888 | controller.Runtime.Commands.BeginCommandQueue | unresolved | None |
| 889 | new CBufferedRunQueue | candidate | OverloadResolutionFailure |
| 890 | commandQueues.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue>.Add(Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue) |
| 897 | UpdateActiveBufferedRunTaskStates | resolved | void Drilling.Common.Interface.CAutomation1Comm.UpdateActiveBufferedRunTaskStates(Controller, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1062 |
| 900 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 901 | item.Queue.Commands.ExecuteFromControllerFile | unresolved | None |
| 904 | UpdateActiveBufferedRunTaskStates | resolved | void Drilling.Common.Interface.CAutomation1Comm.UpdateActiveBufferedRunTaskStates(Controller, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1062 |
| 905 | WaitForBufferedRunTasksComplete | resolved | void Drilling.Common.Interface.CAutomation1Comm.WaitForBufferedRunTasksComplete(Controller, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue>, int, System.Threading.CancellationToken) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:932 |
| 910 | StopBufferedRunTasks | resolved | void Drilling.Common.Interface.CAutomation1Comm.StopBufferedRunTasks(Controller, System.Collections.Generic.IEnumerable<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunRequest>, System.Collections.Generic.ICollection<System.Exception>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1153 |
| 910 | ReadBufferedRunRequests | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunRequest> Drilling.Common.Interface.CAutomation1Comm.ReadBufferedRunRequests(System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1051 |
| 914 | ReadCommandQueueCleanupTimeoutMs | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadCommandQueueCleanupTimeoutMs(System.Exception?, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1195 |
| 915 | EndBufferedCommandQueues | resolved | void Drilling.Common.Interface.CAutomation1Comm.EndBufferedCommandQueues(Controller, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue>, int, System.Collections.Generic.ICollection<System.Exception>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1173 |
| 920 | AddCleanupExceptions | resolved | void Drilling.Common.Interface.CAutomation1Comm.AddCleanupExceptions(System.Exception, System.Collections.Generic.IReadOnlyCollection<System.Exception>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1210 |
| 921 | ExceptionDispatchInfo.Capture(runException).Throw | resolved | void System.Runtime.ExceptionServices.ExceptionDispatchInfo.Throw() |
| 921 | ExceptionDispatchInfo.Capture | resolved | System.Runtime.ExceptionServices.ExceptionDispatchInfo System.Runtime.ExceptionServices.ExceptionDispatchInfo.Capture(System.Exception) |
| 926 | new AggregateException | resolved | System.AggregateException.AggregateException(string?, System.Collections.Generic.IEnumerable<System.Exception>) |
| 929 | string.Join | resolved | string string.Join(string?, params System.ReadOnlySpan<string?>) |
| 929 | requests.Count.ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 929 | queueSize.ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 929 | linesPerCommand.ToString | resolved | string int.ToString(System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 880 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<CBufferedRunQueue>() |
| 880 | local-declaration | 지역 변수를 선언합니다: var commandQueues = new List<CBufferedRunQueue>(); |
| 880 | variable-initializer | 변수의 초기값을 지정합니다: commandQueues = new List<CBufferedRunQueue>() |
| 881 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<Exception>() |
| 881 | local-declaration | 지역 변수를 선언합니다: var cleanupExceptions = new List<Exception>(); |
| 881 | variable-initializer | 변수의 초기값을 지정합니다: cleanupExceptions = new List<Exception>() |
| 882 | local-declaration | 지역 변수를 선언합니다: Exception? runException = null; |
| 882 | variable-initializer | 변수의 초기값을 지정합니다: runException = null |
| 883 | try | 예외 처리 범위입니다: try |
| 885 | foreach | 컬렉션 요소를 순회합니다: foreach (var request in requests) |
| 887 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 888 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.BeginCommandQueue(request.TaskIndex, queueSize, shouldBlockIfFull: false) |
| 888 | local-declaration | 지역 변수를 선언합니다: var commandQueue = controller.Runtime.Commands.BeginCommandQueue(request.TaskIndex, queueSize, shouldBlockIfFull: false); |
| 888 | variable-initializer | 변수의 초기값을 지정합니다: commandQueue = controller.Runtime.Commands.BeginCommandQueue(request.TaskIndex, queueSize, shouldBlockIfFull: false) |
| 889 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CBufferedRunQueue(request, commandQueue, 0) |
| 889 | local-declaration | 지역 변수를 선언합니다: var commandQueueEntry = new CBufferedRunQueue(request, commandQueue, 0); |
| 889 | variable-initializer | 변수의 초기값을 지정합니다: commandQueueEntry = new CBufferedRunQueue(request, commandQueue, 0) |
| 890 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: commandQueues.Add(commandQueueEntry) |
| 891 | assignment | 값을 대상에 대입합니다: commandQueues[^1] = commandQueueEntry with { InitialNumberOfTimesEmptied = commandQueue.Status.NumberOfTimesEmptied } |
| 893 | assignment | 값을 대상에 대입합니다: InitialNumberOfTimesEmptied = commandQueue.Status.NumberOfTimesEmptied |
| 897 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateActiveBufferedRunTaskStates(controller, commandQueues) |
| 898 | foreach | 컬렉션 요소를 순회합니다: foreach (var item in commandQueues) |
| 900 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 901 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Queue.Commands.ExecuteFromControllerFile(item.Request.ControllerFile, linesPerCommand) |
| 904 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateActiveBufferedRunTaskStates(controller, commandQueues) |
| 905 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WaitForBufferedRunTasksComplete(controller, commandQueues, timeoutMs, cancellationToken) |
| 907 | catch | 지정 예외를 처리합니다: catch (Exception ex) |
| 909 | assignment | 값을 대상에 대입합니다: runException = ex |
| 910 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StopBufferedRunTasks(controller, ReadBufferedRunRequests(commandQueues), cleanupExceptions) |
| 910 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadBufferedRunRequests(commandQueues) |
| 912 | finally | 종료 정리 구간입니다: finally |
| 914 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadCommandQueueCleanupTimeoutMs(runException, timeoutMs) |
| 914 | local-declaration | 지역 변수를 선언합니다: var cleanupTimeoutMs = ReadCommandQueueCleanupTimeoutMs(runException, timeoutMs); |
| 914 | variable-initializer | 변수의 초기값을 지정합니다: cleanupTimeoutMs = ReadCommandQueueCleanupTimeoutMs(runException, timeoutMs) |
| 915 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EndBufferedCommandQueues(controller, commandQueues, cleanupTimeoutMs, cleanupExceptions) |
| 918 | if | 조건에 따라 분기합니다: if (runException is not null) |
| 920 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddCleanupExceptions(runException, cleanupExceptions) |
| 921 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExceptionDispatchInfo.Capture(runException).Throw() |
| 921 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExceptionDispatchInfo.Capture(runException) |
| 924 | if | 조건에 따라 분기합니다: if (cleanupExceptions.Count > 0) |
| 926 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new AggregateException("Automation1 buffered run cleanup failed.", cleanupExceptions) |
| 926 | throw | 예외를 발생/전달합니다: throw new AggregateException("Automation1 buffered run cleanup failed.", cleanupExceptions); |
| 929 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(":", "OK", "SCRIPT", "BUFFERED_RUN", requests.Count.ToString(CultureInfo.InvariantCulture), queueSize.ToString(CultureInfo.InvariantCulture), linesPerCommand.ToString(CultureInfo.InvariantCulture)) |
| 929 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requests.Count.ToString(CultureInfo.InvariantCulture) |
| 929 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: queueSize.ToString(CultureInfo.InvariantCulture) |
| 929 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: linesPerCommand.ToString(CultureInfo.InvariantCulture) |
| 929 | return | 호출자에게 값 또는 제어를 반환합니다: return string.Join(":", "OK", "SCRIPT", "BUFFERED_RUN", requests.Count.ToString(CultureInfo.InvariantCulture), queueSize.ToString(CultureInfo.InvariantCulture), linesPerCommand.ToString(CultureInfo.InvariantCulture)); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunBufferedControllerFiles"]
 N0["L883 try"]
 M -->|포함| N0
 N1["L885 foreach"]
 N0 -->|포함| N1
 N2["L898 foreach"]
 N0 -->|포함| N2
 N3["L907 catch"]
 N0 -->|포함| N3
 N4["L912 finally"]
 N0 -->|포함| N4
 N5["L918 if"]
 M -->|포함| N5
 N6["L924 if"]
 M -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `WaitForBufferedRunTasksComplete` · L932–956

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:932–956](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L932-L956)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:905–905](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L905-L905) | WaitForBufferedRunTasksComplete | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 934 | commandQueues.ToArray | resolved | Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue[] System.Collections.Generic.IEnumerable<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue>.ToArray<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue>() |
| 938 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 940 | ReadBufferedRunTaskStates(controller, queueList).Select(state => state with { FeedComplete = true }).ToArray | resolved | Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState[] System.Collections.Generic.IEnumerable<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState>.ToArray<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState>() |
| 940 | ReadBufferedRunTaskStates(controller, queueList).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState>.Select<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState, Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState>(System.Func<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState, Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState>) |
| 940 | ReadBufferedRunTaskStates | resolved | Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState[] Drilling.Common.Interface.CAutomation1Comm.ReadBufferedRunTaskStates(Controller, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:977 |
| 941 | SetActiveBufferedRunTaskStates | resolved | void Drilling.Common.Interface.CAutomation1Comm.SetActiveBufferedRunTaskStates(System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1073 |
| 942 | FindBufferedRunErrorState | resolved | Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState? Drilling.Common.Interface.CAutomation1Comm.FindBufferedRunErrorState(System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:988 |
| 945 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 948 | AreBufferedRunQueuesComplete | resolved | bool Drilling.Common.Interface.CAutomation1Comm.AreBufferedRunQueuesComplete(System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1001 |
| 953 | ThrowIfBufferedRunTimeout | resolved | void Drilling.Common.Interface.CAutomation1Comm.ThrowIfBufferedRunTimeout(long, int, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1014 |
| 954 | WaitBufferedRunPollInterval | resolved | void Drilling.Common.Interface.CAutomation1Comm.WaitBufferedRunPollInterval(long, int, System.Threading.CancellationToken) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1028 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 934 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: commandQueues.ToArray() |
| 934 | local-declaration | 지역 변수를 선언합니다: var queueList = commandQueues.ToArray(); |
| 934 | variable-initializer | 변수의 초기값을 지정합니다: queueList = commandQueues.ToArray() |
| 935 | local-declaration | 지역 변수를 선언합니다: var startedAt = Environment.TickCount64; |
| 935 | variable-initializer | 변수의 초기값을 지정합니다: startedAt = Environment.TickCount64 |
| 936 | while | 조건을 먼저 확인하며 반복합니다: while (true) |
| 938 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 940 | assignment | 값을 대상에 대입합니다: FeedComplete = true |
| 940 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadBufferedRunTaskStates(controller, queueList).Select(state => state with { FeedComplete = true }).ToArray() |
| 940 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadBufferedRunTaskStates(controller, queueList).Select(state => state with { FeedComplete = true }) |
| 940 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadBufferedRunTaskStates(controller, queueList) |
| 940 | local-declaration | 지역 변수를 선언합니다: var states = ReadBufferedRunTaskStates(controller, queueList).Select(state => state with { FeedComplete = true }).ToArray(); |
| 940 | variable-initializer | 변수의 초기값을 지정합니다: states = ReadBufferedRunTaskStates(controller, queueList).Select(state => state with { FeedComplete = true }).ToArray() |
| 941 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetActiveBufferedRunTaskStates(states) |
| 942 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FindBufferedRunErrorState(states) |
| 942 | local-declaration | 지역 변수를 선언합니다: var errorState = FindBufferedRunErrorState(states); |
| 942 | variable-initializer | 변수의 초기값을 지정합니다: errorState = FindBufferedRunErrorState(states) |
| 943 | if | 조건에 따라 분기합니다: if (errorState is not null) |
| 945 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Automation1 buffered run task error. Task={errorState.TaskIndex}, Error={errorState.Error}") |
| 945 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Automation1 buffered run task error. Task={errorState.TaskIndex}, Error={errorState.Error}"); |
| 948 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AreBufferedRunQueuesComplete(states) |
| 948 | if | 조건에 따라 분기합니다: if (AreBufferedRunQueuesComplete(states)) |
| 950 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 953 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ThrowIfBufferedRunTimeout(startedAt, timeoutMs, states) |
| 954 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WaitBufferedRunPollInterval(startedAt, timeoutMs, cancellationToken) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["WaitForBufferedRunTasksComplete"]
 N0["L936 while"]
 M -->|포함| N0
 N1["L943 if"]
 N0 -->|포함| N1
 N2["L948 if"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadBufferedRunTaskState` · L958–975

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:958–975](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L958-L975)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:982–982](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L982-L982) | ReadBufferedRunTaskState | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1067–1067](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1067-L1067) | ReadBufferedRunTaskState | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 961 | ValidateTask | resolved | void Drilling.Common.Interface.CAutomation1Comm.ValidateTask(Controller, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1722 |
| 964 | new CBufferedRunTaskState | candidate | OverloadResolutionFailure |
| 973 | .ToString | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 960 | local-declaration | 지역 변수를 선언합니다: var request = commandQueue.Request; |
| 960 | variable-initializer | 변수의 초기값을 지정합니다: request = commandQueue.Request |
| 961 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateTask(controller, request.TaskIndex) |
| 962 | local-declaration | 지역 변수를 선언합니다: var taskStatus = controller.Runtime.Tasks[request.TaskIndex].Status; |
| 962 | variable-initializer | 변수의 초기값을 지정합니다: taskStatus = controller.Runtime.Tasks[request.TaskIndex].Status |
| 963 | local-declaration | 지역 변수를 선언합니다: var queueStatus = commandQueue.Queue.Status; |
| 963 | variable-initializer | 변수의 초기값을 지정합니다: queueStatus = commandQueue.Queue.Status |
| 964 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CBufferedRunTaskState( request.TaskIndex, request.ControllerFile, taskStatus.TaskState, queueStatus.NumberOfTimesEmptied, commandQueue.InitialNumberOfTimesEmptied, queueStatus.NumberOfExecutedCommands, queueStatus.Nu… |
| 964 | return | 호출자에게 값 또는 제어를 반환합니다: return new CBufferedRunTaskState( request.TaskIndex, request.ControllerFile, taskStatus.TaskState, queueStatus.NumberOfTimesEmptied, commandQueue.InitialNumberOfTimesEmptied, queueStatus.NumberOfExecutedCommands, queueStatus.Numbe |
| 973 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadBufferedRunTaskStates` · L977–986

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:977–986](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L977-L986)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:940–940](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L940-L940) | ReadBufferedRunTaskStates | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 982 | ReadBufferedRunTaskState | resolved | Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState Drilling.Common.Interface.CAutomation1Comm.ReadBufferedRunTaskState(Controller, Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:958 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 979 | local-declaration | 지역 변수를 선언합니다: var states = new CBufferedRunTaskState[commandQueues.Count]; |
| 979 | variable-initializer | 변수의 초기값을 지정합니다: states = new CBufferedRunTaskState[commandQueues.Count] |
| 980 | variable-initializer | 변수의 초기값을 지정합니다: index = 0 |
| 980 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 0; index < commandQueues.Count; index++) |
| 982 | assignment | 값을 대상에 대입합니다: states[index] = ReadBufferedRunTaskState(controller, commandQueues[index]) |
| 982 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadBufferedRunTaskState(controller, commandQueues[index]) |
| 985 | return | 호출자에게 값 또는 제어를 반환합니다: return states; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadBufferedRunTaskStates"]
 N0["L980 for"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FindBufferedRunErrorState` · L988–999

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:988–999](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L988-L999)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:942–942](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L942-L942) | FindBufferedRunErrorState | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 990 | foreach | 컬렉션 요소를 순회합니다: foreach (var state in states) |
| 992 | if | 조건에 따라 분기합니다: if (state.State == TaskState.Error) |
| 994 | return | 호출자에게 값 또는 제어를 반환합니다: return state; |
| 998 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FindBufferedRunErrorState"]
 N0["L990 foreach"]
 M -->|포함| N0
 N1["L992 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AreBufferedRunQueuesComplete` · L1001–1012

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1001–1012](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1001-L1012)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:948–948](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L948-L948) | AreBufferedRunQueuesComplete | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1005 | IsBufferedRunQueueComplete | resolved | bool Drilling.Common.Interface.CAutomation1Comm.IsBufferedRunQueueComplete(Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1131 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1003 | foreach | 컬렉션 요소를 순회합니다: foreach (var state in states) |
| 1005 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsBufferedRunQueueComplete(state) |
| 1005 | if | 조건에 따라 분기합니다: if (!IsBufferedRunQueueComplete(state)) |
| 1007 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1011 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AreBufferedRunQueuesComplete"]
 N0["L1003 foreach"]
 M -->|포함| N0
 N1["L1005 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ThrowIfBufferedRunTimeout` · L1014–1026

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1014–1026](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1014-L1026)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:953–953](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L953-L953) | ThrowIfBufferedRunTimeout | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1024 | new TimeoutException | resolved | System.TimeoutException.TimeoutException(string?) |
| 1024 | FormatBufferedRunTaskStates | resolved | string Drilling.Common.Interface.CAutomation1Comm.FormatBufferedRunTaskStates(System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1142 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1016 | if | 조건에 따라 분기합니다: if (timeoutMs <= 0) |
| 1018 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1021 | local-declaration | 지역 변수를 선언합니다: var elapsedMs = Environment.TickCount64 - startedAt; |
| 1021 | variable-initializer | 변수의 초기값을 지정합니다: elapsedMs = Environment.TickCount64 - startedAt |
| 1022 | if | 조건에 따라 분기합니다: if (elapsedMs >= timeoutMs) |
| 1024 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TimeoutException($"Automation1 buffered run task queue drain timeout. TimeoutMs={timeoutMs}, States={FormatBufferedRunTaskStates(states)}") |
| 1024 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatBufferedRunTaskStates(states) |
| 1024 | throw | 예외를 발생/전달합니다: throw new TimeoutException($"Automation1 buffered run task queue drain timeout. TimeoutMs={timeoutMs}, States={FormatBufferedRunTaskStates(states)}"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ThrowIfBufferedRunTimeout"]
 N0["L1016 if"]
 M -->|포함| N0
 N1["L1022 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `WaitBufferedRunPollInterval` · L1028–1049

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1028–1049](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1028-L1049)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:954–954](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L954-L954) | WaitBufferedRunPollInterval | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1040 | Math.Min | resolved | long System.Math.Min(long, long) |
| 1048 | cancellationToken.WaitHandle.WaitOne | resolved · 동적 구현 선택 가능 | bool System.Threading.WaitHandle.WaitOne(int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1030 | local-declaration | 지역 변수를 선언합니다: var waitMs = CommandQueuePollIntervalMs; |
| 1030 | variable-initializer | 변수의 초기값을 지정합니다: waitMs = CommandQueuePollIntervalMs |
| 1031 | if | 조건에 따라 분기합니다: if (timeoutMs > 0) |
| 1033 | local-declaration | 지역 변수를 선언합니다: var elapsedMs = Environment.TickCount64 - startedAt; |
| 1033 | variable-initializer | 변수의 초기값을 지정합니다: elapsedMs = Environment.TickCount64 - startedAt |
| 1034 | local-declaration | 지역 변수를 선언합니다: var remainingMs = timeoutMs - elapsedMs; |
| 1034 | variable-initializer | 변수의 초기값을 지정합니다: remainingMs = timeoutMs - elapsedMs |
| 1035 | if | 조건에 따라 분기합니다: if (remainingMs <= 0) |
| 1037 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1040 | assignment | 값을 대상에 대입합니다: waitMs = (int)Math.Min(waitMs, remainingMs) |
| 1040 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(waitMs, remainingMs) |
| 1043 | if | 조건에 따라 분기합니다: if (waitMs <= 0) |
| 1045 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1048 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.WaitHandle.WaitOne(waitMs) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["WaitBufferedRunPollInterval"]
 N0["L1031 if"]
 M -->|포함| N0
 N1["L1035 if"]
 N0 -->|포함| N1
 N2["L1043 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadBufferedRunRequests` · L1051–1060

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1051–1060](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1051-L1060)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:910–910](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L910-L910) | ReadBufferedRunRequests | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1053 | new List<CBufferedRunRequest> | resolved | System.Collections.Generic.List<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunRequest>.List(int) |
| 1056 | requests.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunRequest>.Add(Drilling.Common.Interface.CAutomation1Comm.CBufferedRunRequest) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1053 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<CBufferedRunRequest>(commandQueues.Count) |
| 1053 | local-declaration | 지역 변수를 선언합니다: var requests = new List<CBufferedRunRequest>(commandQueues.Count); |
| 1053 | variable-initializer | 변수의 초기값을 지정합니다: requests = new List<CBufferedRunRequest>(commandQueues.Count) |
| 1054 | foreach | 컬렉션 요소를 순회합니다: foreach (var item in commandQueues) |
| 1056 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requests.Add(item.Request) |
| 1059 | return | 호출자에게 값 또는 제어를 반환합니다: return requests; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadBufferedRunRequests"]
 N0["L1054 foreach"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateActiveBufferedRunTaskStates` · L1062–1071

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1062–1071](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1062-L1071)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:897–897](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L897-L897) | UpdateActiveBufferedRunTaskStates | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:904–904](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L904-L904) | UpdateActiveBufferedRunTaskStates | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1067 | ReadBufferedRunTaskState | resolved | Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState Drilling.Common.Interface.CAutomation1Comm.ReadBufferedRunTaskState(Controller, Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:958 |
| 1070 | SetActiveBufferedRunTaskStates | resolved | void Drilling.Common.Interface.CAutomation1Comm.SetActiveBufferedRunTaskStates(System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1073 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1064 | local-declaration | 지역 변수를 선언합니다: var states = new CBufferedRunTaskState[commandQueues.Count]; |
| 1064 | variable-initializer | 변수의 초기값을 지정합니다: states = new CBufferedRunTaskState[commandQueues.Count] |
| 1065 | variable-initializer | 변수의 초기값을 지정합니다: index = 0 |
| 1065 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 0; index < commandQueues.Count; index++) |
| 1067 | assignment | 값을 대상에 대입합니다: states[index] = ReadBufferedRunTaskState(controller, commandQueues[index]) |
| 1067 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadBufferedRunTaskState(controller, commandQueues[index]) |
| 1070 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetActiveBufferedRunTaskStates(states) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateActiveBufferedRunTaskStates"]
 N0["L1065 for"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetActiveBufferedRunTaskStates` · L1073–1088

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1073–1088](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1073-L1088)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:941–941](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L941-L941) | SetActiveBufferedRunTaskStates | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1070–1070](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1070-L1070) | SetActiveBufferedRunTaskStates | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1075 | new Dictionary<int, CBufferedRunTaskState> | resolved | System.Collections.Generic.Dictionary<int, Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState>.Dictionary() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1075 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int, CBufferedRunTaskState>() |
| 1075 | local-declaration | 지역 변수를 선언합니다: var nextStates = new Dictionary<int, CBufferedRunTaskState>(); |
| 1075 | variable-initializer | 변수의 초기값을 지정합니다: nextStates = new Dictionary<int, CBufferedRunTaskState>() |
| 1076 | foreach | 컬렉션 요소를 순회합니다: foreach (var state in states) |
| 1078 | assignment | 값을 대상에 대입합니다: nextStates[state.TaskIndex] = state |
| 1081 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_activeBufferedRunLock) |
| 1083 | if | 조건에 따라 분기합니다: if (_activeBufferedRunCancellation is not null) |
| 1085 | assignment | 값을 대상에 대입합니다: _activeBufferedRunTaskStates = nextStates |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetActiveBufferedRunTaskStates"]
 N0["L1076 foreach"]
 M -->|포함| N0
 N1["L1081 lock"]
 M -->|포함| N1
 N2["L1083 if"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FormatActiveBufferedRunTaskStatus` · L1090–1095

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1090–1095](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1090-L1095)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:288–288](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L288-L288) | FormatActiveBufferedRunTaskStatus | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1092 | FormatActiveBufferedRunTaskState | resolved | string Drilling.Common.Interface.CAutomation1Comm.FormatActiveBufferedRunTaskState(Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1102 |
| 1093 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1093 | state.NumberOfExecutedCommands.ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 1093 | state.NumberOfUnexecutedCommands.ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 1094 | string.Join | resolved | string string.Join(string?, params System.ReadOnlySpan<string?>) |
| 1094 | state.TaskIndex.ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 1094 | Sanitize | resolved | string Drilling.Common.Interface.CAutomation1Comm.Sanitize(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1780 |
| 1094 | Sanitize | resolved | string Drilling.Common.Interface.CAutomation1Comm.Sanitize(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1780 |
| 1094 | Sanitize | resolved | string Drilling.Common.Interface.CAutomation1Comm.Sanitize(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1780 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1092 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatActiveBufferedRunTaskState(state) |
| 1092 | local-declaration | 지역 변수를 선언합니다: var taskState = FormatActiveBufferedRunTaskState(state); |
| 1092 | variable-initializer | 변수의 초기값을 지정합니다: taskState = FormatActiveBufferedRunTaskState(state) |
| 1093 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(state.Error) |
| 1093 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.NumberOfExecutedCommands.ToString(CultureInfo.InvariantCulture) |
| 1093 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.NumberOfUnexecutedCommands.ToString(CultureInfo.InvariantCulture) |
| 1093 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(state.Error) ? $"QueueEmpty={state.IsQueueEmpty}, QueueExecuted={state.NumberOfExecutedCommands.ToString(CultureInfo.InvariantCulture)}, QueuePending={state.NumberOfUnexecutedCommands.ToString(CultureInfo |
| 1093 | local-declaration | 지역 변수를 선언합니다: var detail = string.IsNullOrWhiteSpace(state.Error) ? $"QueueEmpty={state.IsQueueEmpty}, QueueExecuted={state.NumberOfExecutedCommands.ToString(CultureInfo.InvariantCulture)}, QueuePending={state.NumberOfUnexecutedCommands.ToStrin |
| 1093 | variable-initializer | 변수의 초기값을 지정합니다: detail = string.IsNullOrWhiteSpace(state.Error) ? $"QueueEmpty={state.IsQueueEmpty}, QueueExecuted={state.NumberOfExecutedCommands.ToString(CultureInfo.InvariantCulture)}, QueuePending={state.NumberOfUnexecutedCommands.ToString(Cu |
| 1094 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(":", "OK", "TASK", state.TaskIndex.ToString(CultureInfo.InvariantCulture), Sanitize(taskState), Sanitize(state.SourceFile), Sanitize(detail)) |
| 1094 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.TaskIndex.ToString(CultureInfo.InvariantCulture) |
| 1094 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(taskState) |
| 1094 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(state.SourceFile) |
| 1094 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(detail) |
| 1094 | return | 호출자에게 값 또는 제어를 반환합니다: return string.Join(":", "OK", "TASK", state.TaskIndex.ToString(CultureInfo.InvariantCulture), Sanitize(taskState), Sanitize(state.SourceFile), Sanitize(detail)); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FormatBufferedRunTaskStatusStarting` · L1097–1100

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1097–1100](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1097-L1100)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:283–283](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L283-L283) | FormatBufferedRunTaskStatusStarting | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1099 | string.Join | resolved | string string.Join(string?, params System.ReadOnlySpan<string?>) |
| 1099 | taskIndex.ToString | resolved | string int.ToString(System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1099 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(":", "OK", "TASK", taskIndex.ToString(CultureInfo.InvariantCulture), "QueuePending", "", "Waiting for buffered queue status") |
| 1099 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: taskIndex.ToString(CultureInfo.InvariantCulture) |
| 1099 | return | 호출자에게 값 또는 제어를 반환합니다: return string.Join(":", "OK", "TASK", taskIndex.ToString(CultureInfo.InvariantCulture), "QueuePending", "", "Waiting for buffered queue status"); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FormatActiveBufferedRunTaskState` · L1102–1124

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1102–1124](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1102-L1124)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1092–1092](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1092-L1092) | FormatActiveBufferedRunTaskState | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1106 | state.State.ToString | unresolved | None |
| 1109 | IsBufferedRunQueueComplete | resolved | bool Drilling.Common.Interface.CAutomation1Comm.IsBufferedRunQueueComplete(Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1131 |
| 1115 | state.State.ToString | unresolved | None |
| 1118 | IsBufferedRunQueueComplete | resolved | bool Drilling.Common.Interface.CAutomation1Comm.IsBufferedRunQueueComplete(Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1131 |
| 1118 | HasBufferedRunQueueActivity | resolved | bool Drilling.Common.Interface.CAutomation1Comm.HasBufferedRunQueueActivity(Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1126 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1104 | if | 조건에 따라 분기합니다: if (state.State is TaskState.Error or TaskState.Inactive or TaskState.Unavailable) |
| 1106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.State.ToString() |
| 1106 | return | 호출자에게 값 또는 제어를 반환합니다: return state.State.ToString(); |
| 1109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsBufferedRunQueueComplete(state) |
| 1109 | if | 조건에 따라 분기합니다: if (IsBufferedRunQueueComplete(state)) |
| 1110 | return | 호출자에게 값 또는 제어를 반환합니다: return "QueueComplete"; |
| 1111 | if | 조건에 따라 분기합니다: if (state.State == TaskState.QueueRunning) |
| 1112 | return | 호출자에게 값 또는 제어를 반환합니다: return "QueueRunning"; |
| 1113 | if | 조건에 따라 분기합니다: if (state.State == TaskState.ProgramRunning) |
| 1115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.State.ToString() |
| 1115 | return | 호출자에게 값 또는 제어를 반환합니다: return state.State.ToString(); |
| 1118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsBufferedRunQueueComplete(state) |
| 1118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HasBufferedRunQueueActivity(state) |
| 1118 | if | 조건에 따라 분기합니다: if (!IsBufferedRunQueueComplete(state) && HasBufferedRunQueueActivity(state)) |
| 1120 | return | 호출자에게 값 또는 제어를 반환합니다: return "QueueRunning"; |
| 1123 | return | 호출자에게 값 또는 제어를 반환합니다: return "QueuePending"; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FormatActiveBufferedRunTaskState"]
 N0["L1104 if"]
 M -->|포함| N0
 N1["L1109 if"]
 M -->|포함| N1
 N2["L1111 if"]
 M -->|포함| N2
 N3["L1113 if"]
 M -->|포함| N3
 N4["L1118 if"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `HasBufferedRunQueueActivity` · L1126–1129

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1126–1129](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1126-L1129)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1118–1118](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1118-L1118) | HasBufferedRunQueueActivity | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1128 | return | 호출자에게 값 또는 제어를 반환합니다: return !state.IsQueueEmpty &#124;&#124; state.NumberOfExecutedCommands > 0 &#124;&#124; state.NumberOfUnexecutedCommands > 0 &#124;&#124; state.NumberOfTimesEmptied > state.InitialNumberOfTimesEmptied; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsBufferedRunQueueComplete` · L1131–1140

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1131–1140](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1131-L1140)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1005–1005](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1005-L1005) | IsBufferedRunQueueComplete | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1109–1109](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1109-L1109) | IsBufferedRunQueueComplete | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1118–1118](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1118-L1118) | IsBufferedRunQueueComplete | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1133 | if | 조건에 따라 분기합니다: if (state.State is TaskState.Error or TaskState.Inactive or TaskState.Unavailable) |
| 1135 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1139 | return | 호출자에게 값 또는 제어를 반환합니다: return state.FeedComplete && state.IsQueueEmpty && state.NumberOfUnexecutedCommands == 0 && state.NumberOfExecutedCommands > 0; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["IsBufferedRunQueueComplete"]
 N0["L1133 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FormatBufferedRunTaskStates` · L1142–1151

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1142–1151](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1142-L1151)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1024–1024](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1024-L1024) | FormatBufferedRunTaskStates | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1144 | new List<string> | resolved | System.Collections.Generic.List<string>.List(int) |
| 1147 | details.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1147 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1150 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<string>(states.Count) |
| 1144 | local-declaration | 지역 변수를 선언합니다: var details = new List<string>(states.Count); |
| 1144 | variable-initializer | 변수의 초기값을 지정합니다: details = new List<string>(states.Count) |
| 1145 | foreach | 컬렉션 요소를 순회합니다: foreach (var state in states) |
| 1147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: details.Add($"T{state.TaskIndex}={state.State}/QueueEmpty={state.IsQueueEmpty}/QueueEmptied={state.NumberOfTimesEmptied}/Initial={state.InitialNumberOfTimesEmptied}/Executed={state.NumberOfExecutedCommands}/Pending={stat… |
| 1147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(state.Error) |
| 1147 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(state.Error) ? "" : $"/{state.Error}" |
| 1150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(", ", details) |
| 1150 | return | 호출자에게 값 또는 제어를 반환합니다: return string.Join(", ", details); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FormatBufferedRunTaskStates"]
 N0["L1145 foreach"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `StopBufferedRunTasks` · L1153–1171

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1153–1171](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1153-L1171)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:910–910](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L910-L910) | StopBufferedRunTasks | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1160 | requests.Select(SelectTaskIndex).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 1160 | requests.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunRequest>.Select<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunRequest, int>(System.Func<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunRequest, int>) |
| 1164 | controller.Runtime.Tasks[taskIndex].Program.Stop | unresolved | None |
| 1168 | cleanupExceptions.Add | resolved · 동적 구현 선택 가능 | void System.Collections.Generic.ICollection<System.Exception>.Add(System.Exception) |
| 1168 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?, System.Exception?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requests.Select(SelectTaskIndex).Distinct() |
| 1160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requests.Select(SelectTaskIndex) |
| 1160 | foreach | 컬렉션 요소를 순회합니다: foreach (var taskIndex in requests.Select(SelectTaskIndex).Distinct()) |
| 1162 | try | 예외 처리 범위입니다: try |
| 1164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Tasks[taskIndex].Program.Stop(5000) |
| 1166 | catch | 지정 예외를 처리합니다: catch (Exception ex) |
| 1168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cleanupExceptions.Add(new InvalidOperationException($"Automation1 buffered run task stop failed. Task={taskIndex}", ex)) |
| 1168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Automation1 buffered run task stop failed. Task={taskIndex}", ex) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["StopBufferedRunTasks"]
 N0["L1160 foreach"]
 M -->|포함| N0
 N1["L1162 try"]
 N0 -->|포함| N1
 N2["L1166 catch"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectTaskIndex` · L1155–1158

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1155–1158](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1155-L1158)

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
| 1157 | return | 호출자에게 값 또는 제어를 반환합니다: return request.TaskIndex; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EndBufferedCommandQueues` · L1173–1193

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1173–1193](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1173-L1193)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:915–915](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L915-L915) | EndBufferedCommandQueues | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1175 | commandQueues.AsEnumerable().Reverse | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue>.Reverse<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue>() |
| 1175 | commandQueues.AsEnumerable | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue>.AsEnumerable<Drilling.Common.Interface.CAutomation1Comm.CBufferedRunQueue>() |
| 1181 | controller.Runtime.Commands.EndCommandQueue | unresolved | None |
| 1185 | controller.Runtime.Commands.EndCommandQueue | unresolved | None |
| 1190 | cleanupExceptions.Add | resolved · 동적 구현 선택 가능 | void System.Collections.Generic.ICollection<System.Exception>.Add(System.Exception) |
| 1190 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?, System.Exception?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: commandQueues.AsEnumerable().Reverse() |
| 1175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: commandQueues.AsEnumerable() |
| 1175 | foreach | 컬렉션 요소를 순회합니다: foreach (var item in commandQueues.AsEnumerable().Reverse()) |
| 1177 | try | 예외 처리 범위입니다: try |
| 1179 | if | 조건에 따라 분기합니다: if (timeoutMs <= 0) |
| 1181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.EndCommandQueue(item.Queue) |
| 1183 | else | 앞 조건이 거짓인 경로입니다: else |
| 1185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.EndCommandQueue(item.Queue, timeoutMs) |
| 1188 | catch | 지정 예외를 처리합니다: catch (Exception ex) |
| 1190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cleanupExceptions.Add(new InvalidOperationException($"Automation1 command queue end failed. Task={item.Request.TaskIndex}", ex)) |
| 1190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Automation1 command queue end failed. Task={item.Request.TaskIndex}", ex) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["EndBufferedCommandQueues"]
 N0["L1175 foreach"]
 M -->|포함| N0
 N1["L1177 try"]
 N0 -->|포함| N1
 N2["L1179 if"]
 N1 -->|포함| N2
 N3["L1183 else"]
 N2 -->|포함| N3
 N4["L1188 catch"]
 N1 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadCommandQueueCleanupTimeoutMs` · L1195–1208

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1195–1208](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1195-L1208)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:914–914](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L914-L914) | ReadCommandQueueCleanupTimeoutMs | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1207 | Math.Min | resolved | int System.Math.Min(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1197 | if | 조건에 따라 분기합니다: if (runException is null) |
| 1199 | return | 호출자에게 값 또는 제어를 반환합니다: return timeoutMs; |
| 1202 | if | 조건에 따라 분기합니다: if (timeoutMs <= 0) |
| 1204 | return | 호출자에게 값 또는 제어를 반환합니다: return CommandQueueCleanupTimeoutMs; |
| 1207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(timeoutMs, CommandQueueCleanupTimeoutMs) |
| 1207 | return | 호출자에게 값 또는 제어를 반환합니다: return Math.Min(timeoutMs, CommandQueueCleanupTimeoutMs); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadCommandQueueCleanupTimeoutMs"]
 N0["L1197 if"]
 M -->|포함| N0
 N1["L1202 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AddCleanupExceptions` · L1210–1223

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1210–1223](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1210-L1223)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:920–920](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L920-L920) | AddCleanupExceptions | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1222 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 1222 | cleanupExceptions.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<System.Exception>.Select<System.Exception, string>(System.Func<System.Exception, string>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1212 | if | 조건에 따라 분기합니다: if (cleanupExceptions.Count == 0) |
| 1214 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1222 | assignment | 값을 대상에 대입합니다: exception.Data["Automation1BufferedRunCleanupErrors"] = string.Join(Environment.NewLine, cleanupExceptions.Select(SelectMessage)) |
| 1222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(Environment.NewLine, cleanupExceptions.Select(SelectMessage)) |
| 1222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cleanupExceptions.Select(SelectMessage) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AddCleanupExceptions"]
 N0["L1212 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectMessage` · L1217–1220

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1217–1220](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1217-L1220)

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
| 1219 | return | 호출자에게 값 또는 제어를 반환합니다: return error.Message; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `StopTask` · L1225–1230

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1225–1230](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1225-L1230)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:725–725](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L725-L725) | StopTask | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:746–746](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L746-L746) | StopTask | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:762–762](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L762-L762) | StopTask | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1227 | ValidateTask | resolved | void Drilling.Common.Interface.CAutomation1Comm.ValidateTask(Controller, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1722 |
| 1228 | controller.Runtime.Tasks[taskIndex].Program.Stop | unresolved | None |
| 1229 | ReadTaskStatus | resolved | string Drilling.Common.Interface.CAutomation1Comm.ReadTaskStatus(Controller, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1232 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateTask(controller, taskIndex) |
| 1228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Tasks[taskIndex].Program.Stop(5000) |
| 1229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadTaskStatus(controller, taskIndex) |
| 1229 | return | 호출자에게 값 또는 제어를 반환합니다: return ReadTaskStatus(controller, taskIndex); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadTaskStatus` · L1232–1238

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1232–1238](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1232-L1238)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:726–726](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L726-L726) | ReadTaskStatus | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:744–744](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L744-L744) | ReadTaskStatus | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:760–760](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L760-L760) | ReadTaskStatus | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:807–807](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L807-L807) | ReadTaskStatus | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:814–814](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L814-L814) | ReadTaskStatus | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:831–831](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L831-L831) | ReadTaskStatus | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1229–1229](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1229-L1229) | ReadTaskStatus | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1234 | ValidateTask | resolved | void Drilling.Common.Interface.CAutomation1Comm.ValidateTask(Controller, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1722 |
| 1236 | .ToString | unresolved | None |
| 1237 | string.Join | resolved | string string.Join(string?, params System.ReadOnlySpan<string?>) |
| 1237 | taskIndex.ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 1237 | Sanitize | candidate | OverloadResolutionFailure |
| 1237 | status.TaskState.ToString | unresolved | None |
| 1237 | Sanitize | candidate | OverloadResolutionFailure |
| 1237 | Sanitize | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateTask(controller, taskIndex) |
| 1235 | local-declaration | 지역 변수를 선언합니다: var status = controller.Runtime.Tasks[taskIndex].Status; |
| 1235 | variable-initializer | 변수의 초기값을 지정합니다: status = controller.Runtime.Tasks[taskIndex].Status |
| 1236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString() |
| 1236 | local-declaration | 지역 변수를 선언합니다: var error = status.Error?.ToString() ?? ""; |
| 1236 | variable-initializer | 변수의 초기값을 지정합니다: error = status.Error?.ToString() ?? "" |
| 1237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(":", "OK", "TASK", taskIndex.ToString(CultureInfo.InvariantCulture), Sanitize(status.TaskState.ToString()), Sanitize(status.AeroScriptSourceFileName ?? ""), Sanitize(error)) |
| 1237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: taskIndex.ToString(CultureInfo.InvariantCulture) |
| 1237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(status.TaskState.ToString()) |
| 1237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: status.TaskState.ToString() |
| 1237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(status.AeroScriptSourceFileName ?? "") |
| 1237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(error) |
| 1237 | return | 호출자에게 값 또는 제어를 반환합니다: return string.Join(":", "OK", "TASK", taskIndex.ToString(CultureInfo.InvariantCulture), Sanitize(status.TaskState.ToString()), Sanitize(status.AeroScriptSourceFileName ?? ""), Sanitize(error)); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadTaskLineStatus` · L1240–1248

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1240–1248](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1240-L1248)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:745–745](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L745-L745) | ReadTaskLineStatus | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:761–761](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L761-L761) | ReadTaskLineStatus | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1242 | ValidateTask | resolved | void Drilling.Common.Interface.CAutomation1Comm.ValidateTask(Controller, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1722 |
| 1243 | new StatusItemConfiguration | unresolved | None |
| 1244 | configuration.Task.Add | unresolved | None |
| 1245 | controller.Runtime.Status.GetStatusItems | unresolved | None |
| 1246 | Convert.ToInt32 | candidate | OverloadResolutionFailure |
| 1247 | string.Join | resolved | string string.Join(string?, params System.ReadOnlySpan<string?>) |
| 1247 | taskIndex.ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 1247 | currentLine.ToString | resolved | string int.ToString(System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateTask(controller, taskIndex) |
| 1243 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StatusItemConfiguration() |
| 1243 | local-declaration | 지역 변수를 선언합니다: var configuration = new StatusItemConfiguration(); |
| 1243 | variable-initializer | 변수의 초기값을 지정합니다: configuration = new StatusItemConfiguration() |
| 1244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: configuration.Task.Add(TaskStatusItem.ProgramLineNumber, taskIndex) |
| 1245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Status.GetStatusItems(configuration) |
| 1245 | local-declaration | 지역 변수를 선언합니다: var results = controller.Runtime.Status.GetStatusItems(configuration); |
| 1245 | variable-initializer | 변수의 초기값을 지정합니다: results = controller.Runtime.Status.GetStatusItems(configuration) |
| 1246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToInt32(results.Task[TaskStatusItem.ProgramLineNumber, taskIndex].Value, CultureInfo.InvariantCulture) |
| 1246 | local-declaration | 지역 변수를 선언합니다: var currentLine = Convert.ToInt32(results.Task[TaskStatusItem.ProgramLineNumber, taskIndex].Value, CultureInfo.InvariantCulture); |
| 1246 | variable-initializer | 변수의 초기값을 지정합니다: currentLine = Convert.ToInt32(results.Task[TaskStatusItem.ProgramLineNumber, taskIndex].Value, CultureInfo.InvariantCulture) |
| 1247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(":", "OK", "TASK_LINE", taskIndex.ToString(CultureInfo.InvariantCulture), currentLine.ToString(CultureInfo.InvariantCulture)) |
| 1247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: taskIndex.ToString(CultureInfo.InvariantCulture) |
| 1247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: currentLine.ToString(CultureInfo.InvariantCulture) |
| 1247 | return | 호출자에게 값 또는 제어를 반환합니다: return string.Join(":", "OK", "TASK_LINE", taskIndex.ToString(CultureInfo.InvariantCulture), currentLine.ToString(CultureInfo.InvariantCulture)); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteAxisFunction` · L1250–1394

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1250–1394](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1250-L1394)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:680–680](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L680-L680) | ExecuteAxisFunction | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1254 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1257 | CreateAxisReference | resolved | Drilling.Common.Interface.CAutomation1Comm.CAutoAxis Drilling.Common.Interface.CAutomation1Comm.CreateAxisReference(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1558 |
| 1261 | tokens[commandIndex].ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 1262 | tokens[^2].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1262 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(string, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1741 |
| 1338 | controller.Runtime.Commands.Galvo.IfovOff | unresolved | None |
| 1339 | controller.Runtime.Commands.MotionSetup.SetupTaskDistanceUnits | unresolved | None |
| 1340 | controller.Runtime.Commands.MotionSetup.SetupTaskTimeUnits | unresolved | None |
| 1343 | ReadDouble | resolved | double Drilling.Common.Interface.CAutomation1Comm.ReadDouble(System.Collections.Generic.IReadOnlyList<string>, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1751 |
| 1344 | ExecuteAxis | resolved | void Drilling.Common.Interface.CAutomation1Comm.ExecuteAxis(Drilling.Common.Interface.CAutomation1Comm.CAutoAxis, System.Action<int>, System.Action<string>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1574 |
| 1344 | controller.Runtime.Commands.Motion.MoveFreerun | unresolved | None |
| 1344 | controller.Runtime.Commands.Motion.MoveFreerun | unresolved | None |
| 1348 | ReadDouble | resolved | double Drilling.Common.Interface.CAutomation1Comm.ReadDouble(System.Collections.Generic.IReadOnlyList<string>, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1751 |
| 1349 | ReadDouble | resolved | double Drilling.Common.Interface.CAutomation1Comm.ReadDouble(System.Collections.Generic.IReadOnlyList<string>, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1751 |
| 1351 | ExecuteAxis | resolved | void Drilling.Common.Interface.CAutomation1Comm.ExecuteAxis(Drilling.Common.Interface.CAutomation1Comm.CAutoAxis, System.Action<int, double, double>, System.Action<string, double, double>, double, double) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1585 |
| 1353 | ExecuteAxis | resolved | void Drilling.Common.Interface.CAutomation1Comm.ExecuteAxis(Drilling.Common.Interface.CAutomation1Comm.CAutoAxis, System.Action<int, double, double>, System.Action<string, double, double>, double, double) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1585 |
| 1356 | Sanitize | resolved | string Drilling.Common.Interface.CAutomation1Comm.Sanitize(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1780 |
| 1358 | ExecuteAxis | resolved | void Drilling.Common.Interface.CAutomation1Comm.ExecuteAxis(Drilling.Common.Interface.CAutomation1Comm.CAutoAxis, System.Action<int>, System.Action<string>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1574 |
| 1358 | controller.Runtime.Commands.Motion.MoveFreerunStop | unresolved | None |
| 1358 | controller.Runtime.Commands.Motion.MoveFreerunStop | unresolved | None |
| 1359 | Sanitize | resolved | string Drilling.Common.Interface.CAutomation1Comm.Sanitize(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1780 |
| 1361 | ExecuteAxis | resolved | void Drilling.Common.Interface.CAutomation1Comm.ExecuteAxis(Drilling.Common.Interface.CAutomation1Comm.CAutoAxis, System.Action<int>, System.Action<string>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1574 |
| 1361 | controller.Runtime.Commands.Motion.Abort | unresolved | None |
| 1361 | controller.Runtime.Commands.Motion.Abort | unresolved | None |
| 1362 | Sanitize | resolved | string Drilling.Common.Interface.CAutomation1Comm.Sanitize(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1780 |
| 1364 | ExecuteAxis | resolved | void Drilling.Common.Interface.CAutomation1Comm.ExecuteAxis(Drilling.Common.Interface.CAutomation1Comm.CAutoAxis, System.Action<int>, System.Action<string>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1574 |
| 1365 | Sanitize | resolved | string Drilling.Common.Interface.CAutomation1Comm.Sanitize(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1780 |
| 1367 | ExecuteAxis | resolved | void Drilling.Common.Interface.CAutomation1Comm.ExecuteAxis(Drilling.Common.Interface.CAutomation1Comm.CAutoAxis, System.Action<int>, System.Action<string>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1574 |
| 1368 | Sanitize | resolved | string Drilling.Common.Interface.CAutomation1Comm.Sanitize(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1780 |
| 1370 | ExecuteAxis | resolved | void Drilling.Common.Interface.CAutomation1Comm.ExecuteAxis(Drilling.Common.Interface.CAutomation1Comm.CAutoAxis, System.Action<int>, System.Action<string>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1574 |
| 1371 | Sanitize | resolved | string Drilling.Common.Interface.CAutomation1Comm.Sanitize(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1780 |
| 1373 | ExecuteAxis | resolved | void Drilling.Common.Interface.CAutomation1Comm.ExecuteAxis(Drilling.Common.Interface.CAutomation1Comm.CAutoAxis, System.Action<int>, System.Action<string>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1574 |
| 1374 | Sanitize | resolved | string Drilling.Common.Interface.CAutomation1Comm.Sanitize(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1780 |
| 1376 | ExecuteAxis | resolved | void Drilling.Common.Interface.CAutomation1Comm.ExecuteAxis(Drilling.Common.Interface.CAutomation1Comm.CAutoAxis, System.Action<int, double, double>, System.Action<string, double, double>, double, double) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1585 |
| 1376 | ReadDouble | resolved | double Drilling.Common.Interface.CAutomation1Comm.ReadDouble(System.Collections.Generic.IReadOnlyList<string>, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1751 |
| 1376 | ReadDouble | resolved | double Drilling.Common.Interface.CAutomation1Comm.ReadDouble(System.Collections.Generic.IReadOnlyList<string>, int, double, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1761 |
| 1377 | Sanitize | resolved | string Drilling.Common.Interface.CAutomation1Comm.Sanitize(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1780 |
| 1379 | ExecuteAxis | resolved | void Drilling.Common.Interface.CAutomation1Comm.ExecuteAxis(Drilling.Common.Interface.CAutomation1Comm.CAutoAxis, System.Action<int, double, double>, System.Action<string, double, double>, double, double) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1585 |
| 1379 | ReadDouble | resolved | double Drilling.Common.Interface.CAutomation1Comm.ReadDouble(System.Collections.Generic.IReadOnlyList<string>, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1751 |
| 1379 | ReadDouble | resolved | double Drilling.Common.Interface.CAutomation1Comm.ReadDouble(System.Collections.Generic.IReadOnlyList<string>, int, double, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1761 |
| 1380 | Sanitize | resolved | string Drilling.Common.Interface.CAutomation1Comm.Sanitize(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1780 |
| 1382 | controller.Runtime.Commands.Execute | unresolved | None |
| 1383 | Sanitize | resolved | string Drilling.Common.Interface.CAutomation1Comm.Sanitize(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1780 |
| 1385 | ExecuteAxis | resolved | void Drilling.Common.Interface.CAutomation1Comm.ExecuteAxis(Drilling.Common.Interface.CAutomation1Comm.CAutoAxis, System.Action<int>, System.Action<string>) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1574 |
| 1386 | Sanitize | resolved | string Drilling.Common.Interface.CAutomation1Comm.Sanitize(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1780 |
| 1388 | ReadAxisStatusAnalogInputNo | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadAxisStatusAnalogInputNo(System.Collections.Generic.IReadOnlyList<string>, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1500 |
| 1389 | ReadAxisStatusExtendedFlag | resolved | bool Drilling.Common.Interface.CAutomation1Comm.ReadAxisStatusExtendedFlag(System.Collections.Generic.IReadOnlyList<string>, int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1515 |
| 1390 | ReadAxisStatus | resolved | string Drilling.Common.Interface.CAutomation1Comm.ReadAxisStatus(Controller, Drilling.Common.Interface.CAutomation1Comm.CAutoAxis, string, int, bool) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1396 |
| 1392 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1252 | if | 조건에 따라 분기합니다: if (tokens.Count < 3) |
| 1254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Automation1 axis command is invalid.") |
| 1254 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Automation1 axis command is invalid."); |
| 1257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateAxisReference(tokens[1]) |
| 1257 | local-declaration | 지역 변수를 선언합니다: var axis = CreateAxisReference(tokens[1]); |
| 1257 | variable-initializer | 변수의 초기값을 지정합니다: axis = CreateAxisReference(tokens[1]) |
| 1258 | local-declaration | 지역 변수를 선언합니다: var axisName = tokens[1]; |
| 1258 | variable-initializer | 변수의 초기값을 지정합니다: axisName = tokens[1] |
| 1259 | local-declaration | 지역 변수를 선언합니다: const int commandIndex = 2; |
| 1259 | variable-initializer | 변수의 초기값을 지정합니다: commandIndex = 2 |
| 1260 | local-declaration | 지역 변수를 선언합니다: var valueIndex = commandIndex + 1; |
| 1260 | variable-initializer | 변수의 초기값을 지정합니다: valueIndex = commandIndex + 1 |
| 1261 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[commandIndex].ToUpperInvariant() |
| 1261 | local-declaration | 지역 변수를 선언합니다: var command = tokens[commandIndex].ToUpperInvariant(); |
| 1261 | variable-initializer | 변수의 초기값을 지정합니다: command = tokens[commandIndex].ToUpperInvariant() |
| 1262 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[^2].Equals("TASK", StringComparison.OrdinalIgnoreCase) |
| 1262 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(tokens[^1], "TASK") |
| 1262 | conditional-expression | 조건에 따라 결과식을 선택합니다: tokens.Count > valueIndex + 1 && tokens[^2].Equals("TASK", StringComparison.OrdinalIgnoreCase) ? ReadInt(tokens[^1], "TASK") : DefaultTaskIndex |
| 1262 | local-declaration | 지역 변수를 선언합니다: var taskIndex = tokens.Count > valueIndex + 1 && tokens[^2].Equals("TASK", StringComparison.OrdinalIgnoreCase) ? ReadInt(tokens[^1], "TASK") : DefaultTaskIndex; |
| 1262 | variable-initializer | 변수의 초기값을 지정합니다: taskIndex = tokens.Count > valueIndex + 1 && tokens[^2].Equals("TASK", StringComparison.OrdinalIgnoreCase) ? ReadInt(tokens[^1], "TASK") : DefaultTaskIndex |
| 1333 | switch | 값에 따라 분기합니다: switch (command) |
| 1335 | case | 분기값/패턴의 구간입니다: case "MANUAL_ABS": |
| 1336 | case | 분기값/패턴의 구간입니다: case "MANUAL_REL": |
| 1337 | case | 분기값/패턴의 구간입니다: case "JOG_START": |
| 1338 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.Galvo.IfovOff(taskIndex) |
| 1339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.MotionSetup.SetupTaskDistanceUnits(DistanceUnits.Primary, taskIndex) |
| 1340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.MotionSetup.SetupTaskTimeUnits(TimeUnits.Seconds, taskIndex) |
| 1341 | if | 조건에 따라 분기합니다: if (command == "JOG_START") |
| 1343 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(tokens, valueIndex, "VELOCITY") |
| 1343 | local-declaration | 지역 변수를 선언합니다: var speed = ReadDouble(tokens, valueIndex, "VELOCITY"); |
| 1343 | variable-initializer | 변수의 초기값을 지정합니다: speed = ReadDouble(tokens, valueIndex, "VELOCITY") |
| 1344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxis(axis, n => controller.Runtime.Commands.Motion.MoveFreerun(n, speed, taskIndex), name => controller.Runtime.Commands.Motion.MoveFreerun(name, speed, taskIndex)) |
| 1344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.Motion.MoveFreerun(n, speed, taskIndex) |
| 1344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.Motion.MoveFreerun(name, speed, taskIndex) |
| 1346 | else | 앞 조건이 거짓인 경로입니다: else |
| 1348 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(tokens, valueIndex, "POSITION") |
| 1348 | local-declaration | 지역 변수를 선언합니다: var value = ReadDouble(tokens, valueIndex, "POSITION"); |
| 1348 | variable-initializer | 변수의 초기값을 지정합니다: value = ReadDouble(tokens, valueIndex, "POSITION") |
| 1349 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(tokens, valueIndex + 1, "VELOCITY") |
| 1349 | local-declaration | 지역 변수를 선언합니다: var speed = ReadDouble(tokens, valueIndex + 1, "VELOCITY"); |
| 1349 | variable-initializer | 변수의 초기값을 지정합니다: speed = ReadDouble(tokens, valueIndex + 1, "VELOCITY") |
| 1350 | if | 조건에 따라 분기합니다: if (command == "MANUAL_ABS") |
| 1351 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxis(axis, ExecuteIntCallback5, ExecuteStringCallback5, value, speed) |
| 1352 | else | 앞 조건이 거짓인 경로입니다: else |
| 1353 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxis(axis, ExecuteIntCallback6, ExecuteStringCallback6, value, speed) |
| 1356 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(axisName) |
| 1356 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{Sanitize(axisName)}:{command}"; |
| 1357 | case | 분기값/패턴의 구간입니다: case "JOG_STOP": |
| 1358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxis(axis, n => controller.Runtime.Commands.Motion.MoveFreerunStop(n, taskIndex), name => controller.Runtime.Commands.Motion.MoveFreerunStop(name, taskIndex)) |
| 1358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.Motion.MoveFreerunStop(n, taskIndex) |
| 1358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.Motion.MoveFreerunStop(name, taskIndex) |
| 1359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(axisName) |
| 1359 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{Sanitize(axisName)}:JOG_STOP"; |
| 1360 | case | 분기값/패턴의 구간입니다: case "ABORT_MOTION": |
| 1361 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxis(axis, n => controller.Runtime.Commands.Motion.Abort(n), name => controller.Runtime.Commands.Motion.Abort(name)) |
| 1361 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.Motion.Abort(n) |
| 1361 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.Motion.Abort(name) |
| 1362 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(axisName) |
| 1362 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{Sanitize(axisName)}:ABORT_MOTION"; |
| 1363 | case | 분기값/패턴의 구간입니다: case "SERVO_ON": |
| 1364 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxis(axis, ExecuteIntCallback, ExecuteStringCallback) |
| 1365 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(axisName) |
| 1365 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{Sanitize(axisName)}:SERVO_ON"; |
| 1366 | case | 분기값/패턴의 구간입니다: case "SERVO_OFF": |
| 1367 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxis(axis, ExecuteIntCallback2, ExecuteStringCallback2) |
| 1368 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(axisName) |
| 1368 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{Sanitize(axisName)}:SERVO_OFF"; |
| 1369 | case | 분기값/패턴의 구간입니다: case "HOME": |
| 1370 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxis(axis, ExecuteIntCallback3, ExecuteStringCallback3) |
| 1371 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(axisName) |
| 1371 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{Sanitize(axisName)}:HOME"; |
| 1372 | case | 분기값/패턴의 구간입니다: case "HOME_ASYNC": |
| 1373 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxis(axis, ExecuteIntCallback4, ExecuteStringCallback4) |
| 1374 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(axisName) |
| 1374 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{Sanitize(axisName)}:HOME_ASYNC"; |
| 1375 | case | 분기값/패턴의 구간입니다: case "MOVE_ABS": |
| 1376 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxis(axis, ExecuteIntCallback5, ExecuteStringCallback5, ReadDouble(tokens, valueIndex, "MOVE_ABS"), ReadDouble(tokens, valueIndex + 1, 100.0, "VELOCITY")) |
| 1376 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(tokens, valueIndex, "MOVE_ABS") |
| 1376 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(tokens, valueIndex + 1, 100.0, "VELOCITY") |
| 1377 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(axisName) |
| 1377 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{Sanitize(axisName)}:MOVE_ABS"; |
| 1378 | case | 분기값/패턴의 구간입니다: case "MOVE_REL": |
| 1379 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxis(axis, ExecuteIntCallback6, ExecuteStringCallback6, ReadDouble(tokens, valueIndex, "MOVE_REL"), ReadDouble(tokens, valueIndex + 1, 100.0, "VELOCITY")) |
| 1379 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(tokens, valueIndex, "MOVE_REL") |
| 1379 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(tokens, valueIndex + 1, 100.0, "VELOCITY") |
| 1380 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(axisName) |
| 1380 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{Sanitize(axisName)}:MOVE_REL"; |
| 1381 | case | 분기값/패턴의 구간입니다: case "STOP": |
| 1382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.Execute($"Abort({axis.CommandText})", taskIndex) |
| 1383 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(axisName) |
| 1383 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{Sanitize(axisName)}:STOP"; |
| 1384 | case | 분기값/패턴의 구간입니다: case "RESET_ALARM": |
| 1385 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxis(axis, ExecuteIntCallback7, ExecuteStringCallback7) |
| 1386 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(axisName) |
| 1386 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{Sanitize(axisName)}:RESET_ALARM"; |
| 1387 | case | 분기값/패턴의 구간입니다: case "READ": |
| 1388 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadAxisStatusAnalogInputNo(tokens, valueIndex) |
| 1388 | local-declaration | 지역 변수를 선언합니다: var analogInputNo = ReadAxisStatusAnalogInputNo(tokens, valueIndex); |
| 1388 | variable-initializer | 변수의 초기값을 지정합니다: analogInputNo = ReadAxisStatusAnalogInputNo(tokens, valueIndex) |
| 1389 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadAxisStatusExtendedFlag(tokens, valueIndex + 1) |
| 1389 | local-declaration | 지역 변수를 선언합니다: var readExtendedStatus = ReadAxisStatusExtendedFlag(tokens, valueIndex + 1); |
| 1389 | variable-initializer | 변수의 초기값을 지정합니다: readExtendedStatus = ReadAxisStatusExtendedFlag(tokens, valueIndex + 1) |
| 1390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadAxisStatus(controller, axis, axisName, analogInputNo, readExtendedStatus) |
| 1390 | return | 호출자에게 값 또는 제어를 반환합니다: return ReadAxisStatus(controller, axis, axisName, analogInputNo, readExtendedStatus); |
| 1391 | case | 분기값/패턴의 구간입니다: default: |
| 1392 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Automation1 axis command is unknown: {command}") |
| 1392 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Automation1 axis command is unknown: {command}"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteAxisFunction"]
 N0["L1252 if"]
 M -->|포함| N0
 N1["L1333 switch"]
 M -->|포함| N1
 N2["L1341 if"]
 N1 -->|포함| N2
 N3["L1346 else"]
 N2 -->|포함| N3
 N4["L1350 if"]
 N3 -->|포함| N4
 N5["L1352 else"]
 N4 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ExecuteIntCallback` · L1263–1266

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1263–1266](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1263-L1266)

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
| 1265 | controller.Runtime.Commands.Motion.Enable | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1265 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.Motion.Enable(axisNo) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ExecuteStringCallback` · L1268–1271

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1268–1271](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1268-L1271)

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
| 1270 | controller.Runtime.Commands.Motion.Enable | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1270 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.Motion.Enable(axisText) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ExecuteIntCallback2` · L1273–1276

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1273–1276](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1273-L1276)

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
| 1275 | controller.Runtime.Commands.Motion.Disable | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1275 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.Motion.Disable(axisNo) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ExecuteStringCallback2` · L1278–1281

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1278–1281](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1278-L1281)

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
| 1280 | controller.Runtime.Commands.Motion.Disable | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.Motion.Disable(axisText) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ExecuteIntCallback3` · L1283–1286

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1283–1286](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1283-L1286)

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
| 1285 | controller.Runtime.Commands.Motion.Home | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1285 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.Motion.Home(axisNo) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ExecuteStringCallback3` · L1288–1291

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1288–1291](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1288-L1291)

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
| 1290 | controller.Runtime.Commands.Motion.Home | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1290 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.Motion.Home(axisText) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ExecuteIntCallback4` · L1293–1296

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1293–1296](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1293-L1296)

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
| 1295 | controller.Runtime.Commands.Motion.HomeAsync | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.Motion.HomeAsync(axisNo) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ExecuteStringCallback4` · L1298–1301

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1298–1301](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1298-L1301)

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
| 1300 | controller.Runtime.Commands.Motion.HomeAsync | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1300 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.Motion.HomeAsync(axisText) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ExecuteIntCallback5` · L1303–1306

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1303–1306](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1303-L1306)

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
| 1305 | controller.Runtime.Commands.Motion.MoveAbsolute | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.Motion.MoveAbsolute(axisNo, position, velocity) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ExecuteStringCallback5` · L1308–1311

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1308–1311](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1308-L1311)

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
| 1310 | controller.Runtime.Commands.Motion.MoveAbsolute | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1310 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.Motion.MoveAbsolute(axisText, position, velocity) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ExecuteIntCallback6` · L1313–1316

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1313–1316](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1313-L1316)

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
| 1315 | controller.Runtime.Commands.Motion.MoveIncremental | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1315 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.Motion.MoveIncremental(axisNo, distance, velocity) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ExecuteStringCallback6` · L1318–1321

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1318–1321](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1318-L1321)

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
| 1320 | controller.Runtime.Commands.Motion.MoveIncremental | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1320 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.Motion.MoveIncremental(axisText, distance, velocity) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ExecuteIntCallback7` · L1323–1326

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1323–1326](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1323-L1326)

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
| 1325 | controller.Runtime.Commands.FaultAndError.FaultAcknowledge | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.FaultAndError.FaultAcknowledge(axisNo) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ExecuteStringCallback7` · L1328–1331

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1328–1331](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1328-L1331)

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
| 1330 | controller.Runtime.Commands.FaultAndError.FaultAcknowledge | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1330 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.FaultAndError.FaultAcknowledge(axisText) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadAxisStatus` · L1396–1482

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1396–1482](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1396-L1482)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1390–1390](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1390-L1390) | ReadAxisStatus | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1398 | new StatusItemConfiguration | unresolved | None |
| 1399 | ToAnalogInputStatusItem | resolved | AxisStatusItem Drilling.Common.Interface.CAutomation1Comm.ToAnalogInputStatusItem(int) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1541 |
| 1402 | configuration.Axis.Add | unresolved | None |
| 1403 | configuration.Axis.Add | unresolved | None |
| 1406 | configuration.Axis.Add | unresolved | None |
| 1407 | configuration.Axis.Add | unresolved | None |
| 1408 | configuration.Axis.Add | unresolved | None |
| 1409 | configuration.Axis.Add | unresolved | None |
| 1412 | configuration.Axis.Add | unresolved | None |
| 1413 | configuration.Axis.Add | unresolved | None |
| 1414 | configuration.Axis.Add | unresolved | None |
| 1418 | configuration.Axis.Add | unresolved | None |
| 1419 | configuration.Axis.Add | unresolved | None |
| 1422 | configuration.Axis.Add | unresolved | None |
| 1423 | configuration.Axis.Add | unresolved | None |
| 1424 | configuration.Axis.Add | unresolved | None |
| 1425 | configuration.Axis.Add | unresolved | None |
| 1428 | configuration.Axis.Add | unresolved | None |
| 1429 | configuration.Axis.Add | unresolved | None |
| 1430 | configuration.Axis.Add | unresolved | None |
| 1433 | controller.Runtime.Status.GetStatusItems | unresolved | None |
| 1434 | Convert.ToDouble | resolved | double System.Convert.ToDouble(object?, System.IFormatProvider?) |
| 1434 | GetAxisStatusValue | candidate | OverloadResolutionFailure |
| 1435 | Convert.ToDouble | resolved | double System.Convert.ToDouble(object?, System.IFormatProvider?) |
| 1435 | GetAxisStatusValue | candidate | OverloadResolutionFailure |
| 1436 | Convert.ToString | resolved | string? System.Convert.ToString(object?, System.IFormatProvider?) |
| 1436 | GetAxisStatusValue | candidate | OverloadResolutionFailure |
| 1437 | Convert.ToInt64 | resolved | long System.Convert.ToInt64(object?, System.IFormatProvider?) |
| 1437 | GetAxisStatusValue | candidate | OverloadResolutionFailure |
| 1438 | Convert.ToString | resolved | string? System.Convert.ToString(object?, System.IFormatProvider?) |
| 1438 | GetAxisStatusValue | candidate | OverloadResolutionFailure |
| 1439 | new List<string> | resolved | System.Collections.Generic.List<string>.List() |
| 1443 | Sanitize | resolved | string Drilling.Common.Interface.CAutomation1Comm.Sanitize(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1780 |
| 1445 | feedback.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 1447 | command.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 1451 | Convert.ToDouble | resolved | double System.Convert.ToDouble(object?, System.IFormatProvider?) |
| 1451 | GetAxisStatusValue | candidate | OverloadResolutionFailure |
| 1452 | Convert.ToDouble | resolved | double System.Convert.ToDouble(object?, System.IFormatProvider?) |
| 1452 | GetAxisStatusValue | candidate | OverloadResolutionFailure |
| 1453 | Convert.ToDouble | resolved | double System.Convert.ToDouble(object?, System.IFormatProvider?) |
| 1453 | GetAxisStatusValue | candidate | OverloadResolutionFailure |
| 1454 | ReadMotorTemperatureFromAnalogInput | candidate | OverloadResolutionFailure |
| 1455 | fields.AddRange | resolved | void System.Collections.Generic.List<string>.AddRange(System.Collections.Generic.IEnumerable<string>) |
| 1457 | auxiliaryFeedback.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 1459 | currentFeedback.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 1461 | galvoLaserOutputRaw.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 1463 | analogInputNo.ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 1465 | motorTemperature.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 1469 | fields.AddRange | resolved | void System.Collections.Generic.List<string>.AddRange(System.Collections.Generic.IEnumerable<string>) |
| 1471 | Sanitize | candidate | OverloadResolutionFailure |
| 1473 | fault.ToString | resolved | string long.ToString(System.IFormatProvider?) |
| 1475 | Sanitize | candidate | OverloadResolutionFailure |
| 1477 | ReadStatusFlag | candidate | OverloadResolutionFailure |
| 1479 | ReadStatusFlag | candidate | OverloadResolutionFailure |
| 1481 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1398 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StatusItemConfiguration() |
| 1398 | local-declaration | 지역 변수를 선언합니다: var configuration = new StatusItemConfiguration(); |
| 1398 | variable-initializer | 변수의 초기값을 지정합니다: configuration = new StatusItemConfiguration() |
| 1399 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToAnalogInputStatusItem(analogInputNo) |
| 1399 | local-declaration | 지역 변수를 선언합니다: var analogInputItem = ToAnalogInputStatusItem(analogInputNo); |
| 1399 | variable-initializer | 변수의 초기값을 지정합니다: analogInputItem = ToAnalogInputStatusItem(analogInputNo) |
| 1400 | if | 조건에 따라 분기합니다: if (axis.AxisNo.HasValue) |
| 1402 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: configuration.Axis.Add(AxisStatusItem.PositionFeedback, axis.AxisNo.Value) |
| 1403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: configuration.Axis.Add(AxisStatusItem.PositionCommand, axis.AxisNo.Value) |
| 1404 | if | 조건에 따라 분기합니다: if (readExtendedStatus) |
| 1406 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: configuration.Axis.Add(AxisStatusItem.AuxiliaryFeedback, axis.AxisNo.Value) |
| 1407 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: configuration.Axis.Add(AxisStatusItem.CurrentFeedback, axis.AxisNo.Value) |
| 1408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: configuration.Axis.Add(AxisStatusItem.GalvoLaserOutputRaw, axis.AxisNo.Value) |
| 1409 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: configuration.Axis.Add(analogInputItem, axis.AxisNo.Value) |
| 1412 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: configuration.Axis.Add(AxisStatusItem.DriveStatus, axis.AxisNo.Value) |
| 1413 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: configuration.Axis.Add(AxisStatusItem.AxisFault, axis.AxisNo.Value) |
| 1414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: configuration.Axis.Add(AxisStatusItem.AxisStatus, axis.AxisNo.Value) |
| 1416 | else | 앞 조건이 거짓인 경로입니다: else |
| 1418 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: configuration.Axis.Add(AxisStatusItem.PositionFeedback, axis.AxisName) |
| 1419 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: configuration.Axis.Add(AxisStatusItem.PositionCommand, axis.AxisName) |
| 1420 | if | 조건에 따라 분기합니다: if (readExtendedStatus) |
| 1422 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: configuration.Axis.Add(AxisStatusItem.AuxiliaryFeedback, axis.AxisName) |
| 1423 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: configuration.Axis.Add(AxisStatusItem.CurrentFeedback, axis.AxisName) |
| 1424 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: configuration.Axis.Add(AxisStatusItem.GalvoLaserOutputRaw, axis.AxisName) |
| 1425 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: configuration.Axis.Add(analogInputItem, axis.AxisName) |
| 1428 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: configuration.Axis.Add(AxisStatusItem.DriveStatus, axis.AxisName) |
| 1429 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: configuration.Axis.Add(AxisStatusItem.AxisFault, axis.AxisName) |
| 1430 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: configuration.Axis.Add(AxisStatusItem.AxisStatus, axis.AxisName) |
| 1433 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Status.GetStatusItems(configuration) |
| 1433 | local-declaration | 지역 변수를 선언합니다: var results = controller.Runtime.Status.GetStatusItems(configuration); |
| 1433 | variable-initializer | 변수의 초기값을 지정합니다: results = controller.Runtime.Status.GetStatusItems(configuration) |
| 1434 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToDouble(GetAxisStatusValue(results, AxisStatusItem.PositionFeedback, axis), CultureInfo.InvariantCulture) |
| 1434 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetAxisStatusValue(results, AxisStatusItem.PositionFeedback, axis) |
| 1434 | local-declaration | 지역 변수를 선언합니다: var feedback = Convert.ToDouble(GetAxisStatusValue(results, AxisStatusItem.PositionFeedback, axis), CultureInfo.InvariantCulture); |
| 1434 | variable-initializer | 변수의 초기값을 지정합니다: feedback = Convert.ToDouble(GetAxisStatusValue(results, AxisStatusItem.PositionFeedback, axis), CultureInfo.InvariantCulture) |
| 1435 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToDouble(GetAxisStatusValue(results, AxisStatusItem.PositionCommand, axis), CultureInfo.InvariantCulture) |
| 1435 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetAxisStatusValue(results, AxisStatusItem.PositionCommand, axis) |
| 1435 | local-declaration | 지역 변수를 선언합니다: var command = Convert.ToDouble(GetAxisStatusValue(results, AxisStatusItem.PositionCommand, axis), CultureInfo.InvariantCulture); |
| 1435 | variable-initializer | 변수의 초기값을 지정합니다: command = Convert.ToDouble(GetAxisStatusValue(results, AxisStatusItem.PositionCommand, axis), CultureInfo.InvariantCulture) |
| 1436 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToString(GetAxisStatusValue(results, AxisStatusItem.DriveStatus, axis), CultureInfo.InvariantCulture) |
| 1436 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetAxisStatusValue(results, AxisStatusItem.DriveStatus, axis) |
| 1436 | local-declaration | 지역 변수를 선언합니다: var driveStatus = Convert.ToString(GetAxisStatusValue(results, AxisStatusItem.DriveStatus, axis), CultureInfo.InvariantCulture) ?? ""; |
| 1436 | variable-initializer | 변수의 초기값을 지정합니다: driveStatus = Convert.ToString(GetAxisStatusValue(results, AxisStatusItem.DriveStatus, axis), CultureInfo.InvariantCulture) ?? "" |
| 1437 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToInt64(GetAxisStatusValue(results, AxisStatusItem.AxisFault, axis), CultureInfo.InvariantCulture) |
| 1437 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetAxisStatusValue(results, AxisStatusItem.AxisFault, axis) |
| 1437 | local-declaration | 지역 변수를 선언합니다: var fault = Convert.ToInt64(GetAxisStatusValue(results, AxisStatusItem.AxisFault, axis), CultureInfo.InvariantCulture); |
| 1437 | variable-initializer | 변수의 초기값을 지정합니다: fault = Convert.ToInt64(GetAxisStatusValue(results, AxisStatusItem.AxisFault, axis), CultureInfo.InvariantCulture) |
| 1438 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToString(GetAxisStatusValue(results, AxisStatusItem.AxisStatus, axis), CultureInfo.InvariantCulture) |
| 1438 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetAxisStatusValue(results, AxisStatusItem.AxisStatus, axis) |
| 1438 | local-declaration | 지역 변수를 선언합니다: var axisStatus = Convert.ToString(GetAxisStatusValue(results, AxisStatusItem.AxisStatus, axis), CultureInfo.InvariantCulture) ?? ""; |
| 1438 | variable-initializer | 변수의 초기값을 지정합니다: axisStatus = Convert.ToString(GetAxisStatusValue(results, AxisStatusItem.AxisStatus, axis), CultureInfo.InvariantCulture) ?? "" |
| 1439 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<string> { "OK", "AXIS", Sanitize(axisName), "FPOS", feedback.ToString("F6", CultureInfo.InvariantCulture), "CPOS", command.ToString("F6", CultureInfo.InvariantCulture) } |
| 1439 | local-declaration | 지역 변수를 선언합니다: var fields = new List<string> { "OK", "AXIS", Sanitize(axisName), "FPOS", feedback.ToString("F6", CultureInfo.InvariantCulture), "CPOS", command.ToString("F6", CultureInfo.InvariantCulture) }; |
| 1439 | variable-initializer | 변수의 초기값을 지정합니다: fields = new List<string> { "OK", "AXIS", Sanitize(axisName), "FPOS", feedback.ToString("F6", CultureInfo.InvariantCulture), "CPOS", command.ToString("F6", CultureInfo.InvariantCulture) } |
| 1443 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(axisName) |
| 1445 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: feedback.ToString("F6", CultureInfo.InvariantCulture) |
| 1447 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.ToString("F6", CultureInfo.InvariantCulture) |
| 1449 | if | 조건에 따라 분기합니다: if (readExtendedStatus) |
| 1451 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToDouble(GetAxisStatusValue(results, AxisStatusItem.AuxiliaryFeedback, axis), CultureInfo.InvariantCulture) |
| 1451 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetAxisStatusValue(results, AxisStatusItem.AuxiliaryFeedback, axis) |
| 1451 | local-declaration | 지역 변수를 선언합니다: var auxiliaryFeedback = Convert.ToDouble(GetAxisStatusValue(results, AxisStatusItem.AuxiliaryFeedback, axis), CultureInfo.InvariantCulture); |
| 1451 | variable-initializer | 변수의 초기값을 지정합니다: auxiliaryFeedback = Convert.ToDouble(GetAxisStatusValue(results, AxisStatusItem.AuxiliaryFeedback, axis), CultureInfo.InvariantCulture) |
| 1452 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToDouble(GetAxisStatusValue(results, AxisStatusItem.CurrentFeedback, axis), CultureInfo.InvariantCulture) |
| 1452 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetAxisStatusValue(results, AxisStatusItem.CurrentFeedback, axis) |
| 1452 | local-declaration | 지역 변수를 선언합니다: var currentFeedback = Convert.ToDouble(GetAxisStatusValue(results, AxisStatusItem.CurrentFeedback, axis), CultureInfo.InvariantCulture); |
| 1452 | variable-initializer | 변수의 초기값을 지정합니다: currentFeedback = Convert.ToDouble(GetAxisStatusValue(results, AxisStatusItem.CurrentFeedback, axis), CultureInfo.InvariantCulture) |
| 1453 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToDouble(GetAxisStatusValue(results, AxisStatusItem.GalvoLaserOutputRaw, axis), CultureInfo.InvariantCulture) |
| 1453 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetAxisStatusValue(results, AxisStatusItem.GalvoLaserOutputRaw, axis) |
| 1453 | local-declaration | 지역 변수를 선언합니다: var galvoLaserOutputRaw = Convert.ToDouble(GetAxisStatusValue(results, AxisStatusItem.GalvoLaserOutputRaw, axis), CultureInfo.InvariantCulture); |
| 1453 | variable-initializer | 변수의 초기값을 지정합니다: galvoLaserOutputRaw = Convert.ToDouble(GetAxisStatusValue(results, AxisStatusItem.GalvoLaserOutputRaw, axis), CultureInfo.InvariantCulture) |
| 1454 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadMotorTemperatureFromAnalogInput(results, analogInputItem, axis) |
| 1454 | local-declaration | 지역 변수를 선언합니다: var motorTemperature = ReadMotorTemperatureFromAnalogInput(results, analogInputItem, axis); |
| 1454 | variable-initializer | 변수의 초기값을 지정합니다: motorTemperature = ReadMotorTemperatureFromAnalogInput(results, analogInputItem, axis) |
| 1455 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields.AddRange([ "AUX", auxiliaryFeedback.ToString("F6", CultureInfo.InvariantCulture), "CURRENT", currentFeedback.ToString("F6", CultureInfo.InvariantCulture), "LASER_RAW", galvoLaserOutputRaw.ToString("F6", CultureInf… |
| 1457 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: auxiliaryFeedback.ToString("F6", CultureInfo.InvariantCulture) |
| 1459 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: currentFeedback.ToString("F6", CultureInfo.InvariantCulture) |
| 1461 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: galvoLaserOutputRaw.ToString("F6", CultureInfo.InvariantCulture) |
| 1463 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: analogInputNo.ToString(CultureInfo.InvariantCulture) |
| 1465 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: motorTemperature.ToString("F6", CultureInfo.InvariantCulture) |
| 1469 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields.AddRange([ "DRIVE", Sanitize(driveStatus), "FAULT", fault.ToString(CultureInfo.InvariantCulture), "HOME", Sanitize(axisStatus), "IN_POSITION", ReadStatusFlag(driveStatus, (long)DriveStatus.InPosition), "MOTION_DON… |
| 1471 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(driveStatus) |
| 1473 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fault.ToString(CultureInfo.InvariantCulture) |
| 1475 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(axisStatus) |
| 1477 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadStatusFlag(driveStatus, (long)DriveStatus.InPosition) |
| 1479 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadStatusFlag(axisStatus, (long)AxisStatus.MotionDone) |
| 1481 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(":", fields) |
| 1481 | return | 호출자에게 값 또는 제어를 반환합니다: return string.Join(":", fields); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadAxisStatus"]
 N0["L1400 if"]
 M -->|포함| N0
 N1["L1404 if"]
 N0 -->|포함| N1
 N2["L1416 else"]
 N0 -->|포함| N2
 N3["L1420 if"]
 N2 -->|포함| N3
 N4["L1449 if"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadStatusFlag` · L1484–1493

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1484–1493](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1484-L1493)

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
| 1486 | long.TryParse | resolved | bool long.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out long) |
| 1488 | Enum.TryParse<DriveStatus> | resolved | bool System.Enum.TryParse<DriveStatus>(string?, out DriveStatus) |
| 1490 | Enum.TryParse<AxisStatus> | resolved | bool System.Enum.TryParse<AxisStatus>(string?, out AxisStatus) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1486 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: long.TryParse(value, NumberStyles.Integer, CultureInfo.InvariantCulture, out var numeric) |
| 1486 | if | 조건에 따라 분기합니다: if (long.TryParse(value, NumberStyles.Integer, CultureInfo.InvariantCulture, out var numeric)) |
| 1487 | conditional-expression | 조건에 따라 결과식을 선택합니다: (numeric & mask) == mask ? "1" : "0" |
| 1487 | return | 호출자에게 값 또는 제어를 반환합니다: return (numeric & mask) == mask ? "1" : "0"; |
| 1488 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enum.TryParse<DriveStatus>(value, out var drive) |
| 1488 | if | 조건에 따라 분기합니다: if (Enum.TryParse<DriveStatus>(value, out var drive) && mask == (long)DriveStatus.InPosition) |
| 1489 | conditional-expression | 조건에 따라 결과식을 선택합니다: ((long)drive & mask) == mask ? "1" : "0" |
| 1489 | return | 호출자에게 값 또는 제어를 반환합니다: return ((long)drive & mask) == mask ? "1" : "0"; |
| 1490 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enum.TryParse<AxisStatus>(value, out var axis) |
| 1490 | if | 조건에 따라 분기합니다: if (Enum.TryParse<AxisStatus>(value, out var axis) && mask == (long)AxisStatus.MotionDone) |
| 1491 | conditional-expression | 조건에 따라 결과식을 선택합니다: ((long)axis & mask) == mask ? "1" : "0" |
| 1491 | return | 호출자에게 값 또는 제어를 반환합니다: return ((long)axis & mask) == mask ? "1" : "0"; |
| 1492 | return | 호출자에게 값 또는 제어를 반환합니다: return "UNKNOWN"; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadStatusFlag"]
 N0["L1486 if"]
 M -->|포함| N0
 N1["L1488 if"]
 M -->|포함| N1
 N2["L1490 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadMotorTemperatureFromAnalogInput` · L1495–1498

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1495–1498](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1495-L1498)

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
| 1497 | Convert.ToDouble | resolved | double System.Convert.ToDouble(object?, System.IFormatProvider?) |
| 1497 | GetAxisStatusValue | resolved | object Drilling.Common.Interface.CAutomation1Comm.GetAxisStatusValue(StatusItemResults, AxisStatusItem, Drilling.Common.Interface.CAutomation1Comm.CAutoAxis) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1596 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1497 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToDouble(GetAxisStatusValue(results, analogInputItem, axis), CultureInfo.InvariantCulture) |
| 1497 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetAxisStatusValue(results, analogInputItem, axis) |
| 1497 | return | 호출자에게 값 또는 제어를 반환합니다: return Convert.ToDouble(GetAxisStatusValue(results, analogInputItem, axis), CultureInfo.InvariantCulture); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadAxisStatusAnalogInputNo` · L1500–1513

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1500–1513](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1500-L1513)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1388–1388](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1388-L1388) | ReadAxisStatusAnalogInputNo | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1507 | tokens[valueIndex].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1512 | ReadAnalogInputNo | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadAnalogInputNo(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1530 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1502 | if | 조건에 따라 분기합니다: if (tokens.Count <= valueIndex) |
| 1504 | return | 호출자에게 값 또는 제어를 반환합니다: return 0; |
| 1507 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[valueIndex].Equals("TASK", StringComparison.OrdinalIgnoreCase) |
| 1507 | if | 조건에 따라 분기합니다: if (tokens[valueIndex].Equals("TASK", StringComparison.OrdinalIgnoreCase)) |
| 1509 | return | 호출자에게 값 또는 제어를 반환합니다: return 0; |
| 1512 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadAnalogInputNo(tokens[valueIndex]) |
| 1512 | return | 호출자에게 값 또는 제어를 반환합니다: return ReadAnalogInputNo(tokens[valueIndex]); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadAxisStatusAnalogInputNo"]
 N0["L1502 if"]
 M -->|포함| N0
 N1["L1507 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadAxisStatusExtendedFlag` · L1515–1528

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1515–1528](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1515-L1528)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1389–1389](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1389-L1389) | ReadAxisStatusExtendedFlag | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1522 | tokens[valueIndex].Equals | resolved | bool string.Equals(string?, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1517 | if | 조건에 따라 분기합니다: if (tokens.Count <= valueIndex) |
| 1519 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 1522 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[valueIndex].Equals("BASIC", StringComparison.OrdinalIgnoreCase) |
| 1522 | if | 조건에 따라 분기합니다: if (tokens[valueIndex].Equals("BASIC", StringComparison.OrdinalIgnoreCase)) |
| 1524 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1527 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadAxisStatusExtendedFlag"]
 N0["L1517 if"]
 M -->|포함| N0
 N1["L1522 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadAnalogInputNo` · L1530–1539

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1530–1539](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1530-L1539)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1512–1512](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1512-L1512) | ReadAnalogInputNo | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1532 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(string, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1741 |
| 1535 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1532 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(value, "AIO") |
| 1532 | local-declaration | 지역 변수를 선언합니다: var analogInputNo = ReadInt(value, "AIO"); |
| 1532 | variable-initializer | 변수의 초기값을 지정합니다: analogInputNo = ReadInt(value, "AIO") |
| 1533 | if | 조건에 따라 분기합니다: if (analogInputNo < 0 &#124;&#124; analogInputNo > 3) |
| 1535 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Automation1 analog input number is out of range. AIO={analogInputNo}, Range=0~3") |
| 1535 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Automation1 analog input number is out of range. AIO={analogInputNo}, Range=0~3"); |
| 1538 | return | 호출자에게 값 또는 제어를 반환합니다: return analogInputNo; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadAnalogInputNo"]
 N0["L1533 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ToAnalogInputStatusItem` · L1541–1556

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1541–1556](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1541-L1556)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1399–1399](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1399-L1399) | ToAnalogInputStatusItem | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1554 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1543 | switch | 값에 따라 분기합니다: switch (analogInputNo) |
| 1545 | case | 분기값/패턴의 구간입니다: case 0: |
| 1546 | return | 호출자에게 값 또는 제어를 반환합니다: return AxisStatusItem.AnalogInput0; |
| 1547 | case | 분기값/패턴의 구간입니다: case 1: |
| 1548 | return | 호출자에게 값 또는 제어를 반환합니다: return AxisStatusItem.AnalogInput1; |
| 1549 | case | 분기값/패턴의 구간입니다: case 2: |
| 1550 | return | 호출자에게 값 또는 제어를 반환합니다: return AxisStatusItem.AnalogInput2; |
| 1551 | case | 분기값/패턴의 구간입니다: case 3: |
| 1552 | return | 호출자에게 값 또는 제어를 반환합니다: return AxisStatusItem.AnalogInput3; |
| 1553 | case | 분기값/패턴의 구간입니다: default: |
| 1554 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Automation1 analog input number is out of range. AIO={analogInputNo}, Range=0~3") |
| 1554 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Automation1 analog input number is out of range. AIO={analogInputNo}, Range=0~3"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ToAnalogInputStatusItem"]
 N0["L1543 switch"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateAxisReference` · L1558–1572

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1558–1572](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1558-L1572)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1257–1257](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1257-L1257) | CreateAxisReference | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1560 | value.Trim | resolved | string string.Trim() |
| 1561 | int.TryParse | resolved | bool int.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out int) |
| 1563 | new CAutoAxis | resolved | Drilling.Common.Interface.CAutomation1Comm.CAutoAxis.CAutoAxis(string, int?) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1801 |
| 1566 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1568 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1571 | new CAutoAxis | resolved | Drilling.Common.Interface.CAutomation1Comm.CAutoAxis.CAutoAxis(string, int?) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1801 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1560 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim() |
| 1560 | local-declaration | 지역 변수를 선언합니다: var axisName = value.Trim(); |
| 1560 | variable-initializer | 변수의 초기값을 지정합니다: axisName = value.Trim() |
| 1561 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(axisName, NumberStyles.Integer, CultureInfo.InvariantCulture, out var axisNo) |
| 1561 | if | 조건에 따라 분기합니다: if (int.TryParse(axisName, NumberStyles.Integer, CultureInfo.InvariantCulture, out var axisNo)) |
| 1563 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CAutoAxis(axisName, axisNo) |
| 1563 | return | 호출자에게 값 또는 제어를 반환합니다: return new CAutoAxis(axisName, axisNo); |
| 1566 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(axisName) |
| 1566 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(axisName)) |
| 1568 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Automation1 axis name is empty.") |
| 1568 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Automation1 axis name is empty."); |
| 1571 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CAutoAxis(axisName, null) |
| 1571 | return | 호출자에게 값 또는 제어를 반환합니다: return new CAutoAxis(axisName, null); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CreateAxisReference"]
 N0["L1561 if"]
 M -->|포함| N0
 N1["L1566 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteAxis` · L1574–1583

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1574–1583](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1574-L1583)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1344–1344](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1344-L1344) | ExecuteAxis | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1358–1358](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1358-L1358) | ExecuteAxis | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1361–1361](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1361-L1361) | ExecuteAxis | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1364–1364](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1364-L1364) | ExecuteAxis | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1367–1367](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1367-L1367) | ExecuteAxis | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1370–1370](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1370-L1370) | ExecuteAxis | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1373–1373](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1373-L1373) | ExecuteAxis | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1385–1385](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1385-L1385) | ExecuteAxis | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1578 | byNumber | resolved · 동적 구현 선택 가능 | void System.Action<int>.Invoke(int) |
| 1582 | byName | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1576 | if | 조건에 따라 분기합니다: if (axis.AxisNo.HasValue) |
| 1578 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: byNumber(axis.AxisNo.Value) |
| 1579 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1582 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: byName(axis.AxisName) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteAxis"]
 N0["L1576 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteAxis` · L1585–1594

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1585–1594](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1585-L1594)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1351–1351](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1351-L1351) | ExecuteAxis | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1353–1353](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1353-L1353) | ExecuteAxis | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1376–1376](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1376-L1376) | ExecuteAxis | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1379–1379](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1379-L1379) | ExecuteAxis | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1589 | byNumber | resolved · 동적 구현 선택 가능 | void System.Action<int, double, double>.Invoke(int, double, double) |
| 1593 | byName | resolved · 동적 구현 선택 가능 | void System.Action<string, double, double>.Invoke(string, double, double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1587 | if | 조건에 따라 분기합니다: if (axis.AxisNo.HasValue) |
| 1589 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: byNumber(axis.AxisNo.Value, value, velocity) |
| 1590 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1593 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: byName(axis.AxisName, value, velocity) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteAxis"]
 N0["L1587 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetAxisStatusValue` · L1596–1599

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1596–1599](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1596-L1599)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1497–1497](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1497-L1497) | GetAxisStatusValue | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1598 | conditional-expression | 조건에 따라 결과식을 선택합니다: axis.AxisNo.HasValue ? results.Axis[item, axis.AxisNo.Value].Value : results.Axis[item, axis.AxisName].Value |
| 1598 | return | 호출자에게 값 또는 제어를 반환합니다: return axis.AxisNo.HasValue ? results.Axis[item, axis.AxisNo.Value].Value : results.Axis[item, axis.AxisName].Value; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteIoFunction` · L1601–1628

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1601–1628](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1601-L1628)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:684–684](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L684-L684) | ExecuteIoFunction | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1605 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1609 | ParseIoAddress | resolved | (int AxisNo, int BitNo, bool IsOutput) Drilling.Common.Interface.CAutomation1Comm.ParseIoAddress(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1766 |
| 1610 | tokens[2].ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 1613 | ReadIo | resolved | string Drilling.Common.Interface.CAutomation1Comm.ReadIo(Controller, string, int, int, bool) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1630 |
| 1618 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1623 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1626 | controller.Runtime.Commands.IO.DigitalOutputSet | unresolved | None |
| 1627 | Sanitize | resolved | string Drilling.Common.Interface.CAutomation1Comm.Sanitize(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1780 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1603 | if | 조건에 따라 분기합니다: if (tokens.Count < 3) |
| 1605 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Automation1 IO command is invalid.") |
| 1605 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Automation1 IO command is invalid."); |
| 1608 | local-declaration | 지역 변수를 선언합니다: var address = tokens[1]; |
| 1608 | variable-initializer | 변수의 초기값을 지정합니다: address = tokens[1] |
| 1609 | assignment | 값을 대상에 대입합니다: var(axisNo, bitNo, isOutput) = ParseIoAddress(address) |
| 1609 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ParseIoAddress(address) |
| 1610 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[2].ToUpperInvariant() |
| 1610 | local-declaration | 지역 변수를 선언합니다: var command = tokens[2].ToUpperInvariant(); |
| 1610 | variable-initializer | 변수의 초기값을 지정합니다: command = tokens[2].ToUpperInvariant() |
| 1611 | if | 조건에 따라 분기합니다: if (command == "READ") |
| 1613 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadIo(controller, address, axisNo, bitNo, isOutput) |
| 1613 | return | 호출자에게 값 또는 제어를 반환합니다: return ReadIo(controller, address, axisNo, bitNo, isOutput); |
| 1616 | if | 조건에 따라 분기합니다: if (command is not ("ON" or "OFF")) |
| 1618 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Automation1 IO command is unknown: {command}") |
| 1618 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Automation1 IO command is unknown: {command}"); |
| 1621 | if | 조건에 따라 분기합니다: if (!isOutput) |
| 1623 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Automation1 IO output command can use DO/Y address only: {address}") |
| 1623 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Automation1 IO output command can use DO/Y address only: {address}"); |
| 1626 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Commands.IO.DigitalOutputSet(axisNo, bitNo, command == "ON" ? 1 : 0) |
| 1626 | conditional-expression | 조건에 따라 결과식을 선택합니다: command == "ON" ? 1 : 0 |
| 1627 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(address) |
| 1627 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:IO:{Sanitize(address)}:{command}"; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteIoFunction"]
 N0["L1603 if"]
 M -->|포함| N0
 N1["L1611 if"]
 M -->|포함| N1
 N2["L1616 if"]
 M -->|포함| N2
 N3["L1621 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadIo` · L1630–1639

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1630–1639](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1630-L1639)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1613–1613](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1613-L1613) | ReadIo | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1633 | new StatusItemConfiguration | unresolved | None |
| 1634 | configuration.Axis.Add | unresolved | None |
| 1635 | controller.Runtime.Status.GetStatusItems | unresolved | None |
| 1636 | Convert.ToInt64 | candidate | OverloadResolutionFailure |
| 1638 | Sanitize | resolved | string Drilling.Common.Interface.CAutomation1Comm.Sanitize(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1780 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1632 | conditional-expression | 조건에 따라 결과식을 선택합니다: isOutput ? AxisStatusItem.DigitalOutput : AxisStatusItem.DigitalInput |
| 1632 | local-declaration | 지역 변수를 선언합니다: var statusItem = isOutput ? AxisStatusItem.DigitalOutput : AxisStatusItem.DigitalInput; |
| 1632 | variable-initializer | 변수의 초기값을 지정합니다: statusItem = isOutput ? AxisStatusItem.DigitalOutput : AxisStatusItem.DigitalInput |
| 1633 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StatusItemConfiguration() |
| 1633 | local-declaration | 지역 변수를 선언합니다: var configuration = new StatusItemConfiguration(); |
| 1633 | variable-initializer | 변수의 초기값을 지정합니다: configuration = new StatusItemConfiguration() |
| 1634 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: configuration.Axis.Add(statusItem, axisNo) |
| 1635 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Status.GetStatusItems(configuration) |
| 1635 | local-declaration | 지역 변수를 선언합니다: var results = controller.Runtime.Status.GetStatusItems(configuration); |
| 1635 | variable-initializer | 변수의 초기값을 지정합니다: results = controller.Runtime.Status.GetStatusItems(configuration) |
| 1636 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToInt64(results.Axis[statusItem, axisNo].Value, CultureInfo.InvariantCulture) |
| 1636 | local-declaration | 지역 변수를 선언합니다: var maskValue = Convert.ToInt64(results.Axis[statusItem, axisNo].Value, CultureInfo.InvariantCulture); |
| 1636 | variable-initializer | 변수의 초기값을 지정합니다: maskValue = Convert.ToInt64(results.Axis[statusItem, axisNo].Value, CultureInfo.InvariantCulture) |
| 1637 | local-declaration | 지역 변수를 선언합니다: var isOn = (maskValue & (1L << bitNo)) != 0; |
| 1637 | variable-initializer | 변수의 초기값을 지정합니다: isOn = (maskValue & (1L << bitNo)) != 0 |
| 1638 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(address) |
| 1638 | conditional-expression | 조건에 따라 결과식을 선택합니다: isOn ? "ON" : "OFF" |
| 1638 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:IO:{Sanitize(address)}:{(isOn ? "ON" : "OFF")}"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteSystemFunction` · L1641–1660

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1641–1660](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1641-L1660)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:672–672](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L672-L672) | ExecuteSystemFunction | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1645 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1648 | tokens[1].ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 1652 | string.Join | candidate | OverloadResolutionFailure |
| 1652 | controller.Runtime.Axes.Select | unresolved | None |
| 1652 | Uri.EscapeDataString | candidate | OverloadResolutionFailure |
| 1654 | ReadProcessorUsage | resolved | string Drilling.Common.Interface.CAutomation1Comm.ReadProcessorUsage(Controller) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1668 |
| 1656 | ResetController | resolved | string Drilling.Common.Interface.CAutomation1Comm.ResetController(Controller) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1662 |
| 1658 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1643 | if | 조건에 따라 분기합니다: if (tokens.Count < 2) |
| 1645 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Automation1 system command is invalid.") |
| 1645 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Automation1 system command is invalid."); |
| 1648 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[1].ToUpperInvariant() |
| 1648 | local-declaration | 지역 변수를 선언합니다: var command = tokens[1].ToUpperInvariant(); |
| 1648 | variable-initializer | 변수의 초기값을 지정합니다: command = tokens[1].ToUpperInvariant() |
| 1649 | switch | 값에 따라 분기합니다: switch (command) |
| 1651 | case | 분기값/패턴의 구간입니다: case "AXES": |
| 1652 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(",", controller.Runtime.Axes.Select(axis => Uri.EscapeDataString(axis.AxisName))) |
| 1652 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Axes.Select(axis => Uri.EscapeDataString(axis.AxisName)) |
| 1652 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Uri.EscapeDataString(axis.AxisName) |
| 1652 | return | 호출자에게 값 또는 제어를 반환합니다: return "OK:AXES:" + string.Join(",", controller.Runtime.Axes.Select(axis => Uri.EscapeDataString(axis.AxisName))); |
| 1653 | case | 분기값/패턴의 구간입니다: case "PROCESSOR_USAGE": |
| 1654 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadProcessorUsage(controller) |
| 1654 | return | 호출자에게 값 또는 제어를 반환합니다: return ReadProcessorUsage(controller); |
| 1655 | case | 분기값/패턴의 구간입니다: case "RESET": |
| 1656 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResetController(controller) |
| 1656 | return | 호출자에게 값 또는 제어를 반환합니다: return ResetController(controller); |
| 1657 | case | 분기값/패턴의 구간입니다: default: |
| 1658 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Automation1 system command is unknown: {command}") |
| 1658 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Automation1 system command is unknown: {command}"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteSystemFunction"]
 N0["L1643 if"]
 M -->|포함| N0
 N1["L1649 switch"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResetController` · L1662–1666

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1662–1666](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1662-L1666)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1656–1656](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1656-L1656) | ResetController | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1664 | controller.Reset | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1664 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Reset() |
| 1665 | return | 호출자에게 값 또는 제어를 반환합니다: return "OK:SYSTEM:RESET"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadProcessorUsage` · L1668–1675

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1668–1675](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1668-L1675)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1654–1654](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1654-L1654) | ReadProcessorUsage | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1670 | new StatusItemConfiguration | unresolved | None |
| 1671 | configuration.System.Add | unresolved | None |
| 1672 | controller.Runtime.Status.GetStatusItems | unresolved | None |
| 1673 | Convert.ToDouble | candidate | OverloadResolutionFailure |
| 1674 | usage.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1670 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StatusItemConfiguration() |
| 1670 | local-declaration | 지역 변수를 선언합니다: var configuration = new StatusItemConfiguration(); |
| 1670 | variable-initializer | 변수의 초기값을 지정합니다: configuration = new StatusItemConfiguration() |
| 1671 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: configuration.System.Add(SystemStatusItem.EstimatedProcessorUsage) |
| 1672 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Status.GetStatusItems(configuration) |
| 1672 | local-declaration | 지역 변수를 선언합니다: var results = controller.Runtime.Status.GetStatusItems(configuration); |
| 1672 | variable-initializer | 변수의 초기값을 지정합니다: results = controller.Runtime.Status.GetStatusItems(configuration) |
| 1673 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToDouble(results.System[SystemStatusItem.EstimatedProcessorUsage].Value, CultureInfo.InvariantCulture) |
| 1673 | local-declaration | 지역 변수를 선언합니다: var usage = Convert.ToDouble(results.System[SystemStatusItem.EstimatedProcessorUsage].Value, CultureInfo.InvariantCulture); |
| 1673 | variable-initializer | 변수의 초기값을 지정합니다: usage = Convert.ToDouble(results.System[SystemStatusItem.EstimatedProcessorUsage].Value, CultureInfo.InvariantCulture) |
| 1674 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: usage.ToString("F3", CultureInfo.InvariantCulture) |
| 1674 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:SYSTEM:PROCESSOR_USAGE:{usage.ToString("F3", CultureInfo.InvariantCulture)}"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteStatus` · L1677–1684

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1677–1684](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1677-L1684)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:656–656](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L656-L656) | ExecuteStatus | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1683 | Sanitize | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1679 | local-declaration | 지역 변수를 선언합니다: var host = controller.Information.Host ?? ""; |
| 1679 | variable-initializer | 변수의 초기값을 지정합니다: host = controller.Information.Host ?? "" |
| 1680 | local-declaration | 지역 변수를 선언합니다: var port = controller.Information.Port; |
| 1680 | variable-initializer | 변수의 초기값을 지정합니다: port = controller.Information.Port |
| 1681 | conditional-expression | 조건에 따라 결과식을 선택합니다: controller.IsRunning ? controller.Runtime.Tasks.Count : 0 |
| 1681 | local-declaration | 지역 변수를 선언합니다: var taskCount = controller.IsRunning ? controller.Runtime.Tasks.Count : 0; |
| 1681 | variable-initializer | 변수의 초기값을 지정합니다: taskCount = controller.IsRunning ? controller.Runtime.Tasks.Count : 0 |
| 1682 | conditional-expression | 조건에 따라 결과식을 선택합니다: controller.IsRunning ? controller.Runtime.Axes.Count : 0 |
| 1682 | local-declaration | 지역 변수를 선언합니다: var axisCount = controller.IsRunning ? controller.Runtime.Axes.Count : 0; |
| 1682 | variable-initializer | 변수의 초기값을 지정합니다: axisCount = controller.IsRunning ? controller.Runtime.Axes.Count : 0 |
| 1683 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(host) |
| 1683 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:STATUS:{Sanitize(host)}:{port}:{controller.IsRunning}:{taskCount}:{axisCount}"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EnsureController` · L1686–1699

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1686–1699](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1686-L1699)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Controller Drilling.Common.Interface.CAutomation1Comm.EnsureController() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Controller |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L101-L101) | EnsureController | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1690 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1695 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1688 | if | 조건에 따라 분기합니다: if (_controller is null) |
| 1690 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Automation1 is not connected.") |
| 1690 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Automation1 is not connected."); |
| 1693 | if | 조건에 따라 분기합니다: if (!_controller.IsRunning) |
| 1695 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Automation1 controller is not running.") |
| 1695 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Automation1 controller is not running."); |
| 1698 | return | 호출자에게 값 또는 제어를 반환합니다: return _controller; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["EnsureController"]
 N0["L1688 if"]
 M -->|포함| N0
 N1["L1693 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CloseController` · L1701–1720

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1701–1720](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1701-L1720)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CAutomation1Comm.CloseController() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:232:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:46–46](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L46-L46) | CloseController | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L66-L66) | CloseController | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:600–600](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L600-L600) | CloseController | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:617–617](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L617-L617) | CloseController | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:629–629](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L629-L629) | CloseController | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1710 | _controller.Disconnect | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1703 | if | 조건에 따라 분기합니다: if (_controller is null) |
| 1705 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1708 | try | 예외 처리 범위입니다: try |
| 1710 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _controller.Disconnect() |
| 1712 | catch | 지정 예외를 처리합니다: catch  |
| 1716 | finally | 종료 정리 구간입니다: finally |
| 1718 | assignment | 값을 대상에 대입합니다: _controller = null |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CloseController"]
 N0["L1703 if"]
 M -->|포함| N0
 N1["L1708 try"]
 M -->|포함| N1
 N2["L1712 catch"]
 N1 -->|포함| N2
 N3["L1716 finally"]
 N1 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValidateTask` · L1722–1729

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1722–1729](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1722-L1729)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:776–776](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L776-L776) | ValidateTask | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:803–803](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L803-L803) | ValidateTask | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:827–827](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L827-L827) | ValidateTask | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:846–846](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L846-L846) | ValidateTask | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:871–871](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L871-L871) | ValidateTask | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:961–961](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L961-L961) | ValidateTask | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1227–1227](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1227-L1227) | ValidateTask | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1234–1234](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1234-L1234) | ValidateTask | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1242–1242](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1242-L1242) | ValidateTask | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1727 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1724 | local-declaration | 지역 변수를 선언합니다: var taskCount = controller.Runtime.Tasks.Count; |
| 1724 | variable-initializer | 변수의 초기값을 지정합니다: taskCount = controller.Runtime.Tasks.Count |
| 1725 | if | 조건에 따라 분기합니다: if (taskIndex <= 0 &#124;&#124; taskIndex > taskCount) |
| 1727 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Automation1 task index is out of range. Task={taskIndex}, Range=1~{taskCount}") |
| 1727 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Automation1 task index is out of range. Task={taskIndex}, Range=1~{taskCount}"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ValidateTask"]
 N0["L1725 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SplitColon` · L1731–1734

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1731–1734](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1731-L1734)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:395–395](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L395-L395) | SplitColon | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:401–401](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L401-L401) | SplitColon | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:413–413](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L413-L413) | SplitColon | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:419–419](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L419-L419) | SplitColon | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:498–498](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L498-L498) | SplitColon | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:513–513](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L513-L513) | SplitColon | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:551–551](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L551-L551) | SplitColon | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:672–672](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L672-L672) | SplitColon | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:680–680](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L680-L680) | SplitColon | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:681–681](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L681-L681) | SplitColon | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:684–684](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L684-L684) | SplitColon | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:750–750](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L750-L750) | SplitColon | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1733 | value.Split | resolved | string[] string.Split(char, System.StringSplitOptions) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1733 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Split(':', StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries) |
| 1733 | return | 호출자에게 값 또는 제어를 반환합니다: return value.Split(':', StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SplitPipe` · L1736–1739

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1736–1739](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1736-L1739)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:220–220](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L220-L220) | SplitPipe | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:389–389](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L389-L389) | SplitPipe | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:409–409](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L409-L409) | SplitPipe | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:473–473](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L473-L473) | SplitPipe | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:487–487](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L487-L487) | SplitPipe | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:509–509](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L509-L509) | SplitPipe | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:530–530](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L530-L530) | SplitPipe | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:542–542](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L542-L542) | SplitPipe | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:682–682](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L682-L682) | SplitPipe | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:683–683](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L683-L683) | SplitPipe | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:710–710](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L710-L710) | SplitPipe | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:734–734](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L734-L734) | SplitPipe | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:768–768](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L768-L768) | SplitPipe | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1889–1889](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1889-L1889) | SplitPipe | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1738 | value.Split | resolved | string[] string.Split(char, System.StringSplitOptions) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1738 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Split('&#124;', StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries) |
| 1738 | return | 호출자에게 값 또는 제어를 반환합니다: return value.Split('&#124;', StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadInt` · L1741–1744

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1741–1744](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1741-L1744)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:225–225](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L225-L225) | ReadInt | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:554–554](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L554-L554) | ReadInt | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:704–704](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L704-L704) | ReadInt | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:756–756](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L756-L756) | ReadInt | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1262–1262](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1262-L1262) | ReadInt | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1532–1532](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1532-L1532) | ReadInt | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1748–1748](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1748-L1748) | ReadInt | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1743 | int.TryParse | resolved | bool int.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out int) |
| 1743 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1743 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(value, NumberStyles.Integer, CultureInfo.InvariantCulture, out var result) |
| 1743 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Automation1 {fieldName} value is invalid: {value}") |
| 1743 | conditional-expression | 조건에 따라 결과식을 선택합니다: int.TryParse(value, NumberStyles.Integer, CultureInfo.InvariantCulture, out var result) ? result : throw new InvalidOperationException($"Automation1 {fieldName} value is invalid: {value}") |
| 1743 | return | 호출자에게 값 또는 제어를 반환합니다: return int.TryParse(value, NumberStyles.Integer, CultureInfo.InvariantCulture, out var result) ? result : throw new InvalidOperationException($"Automation1 {fieldName} value is invalid: {value}"); |
| 1743 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Automation1 {fieldName} value is invalid: {value}") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadInt` · L1746–1749

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1746–1749](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1746-L1749)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:228–228](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L228-L228) | ReadInt | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:533–533](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L533-L533) | ReadInt | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:545–545](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L545-L545) | ReadInt | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:725–725](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L725-L725) | ReadInt | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:726–726](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L726-L726) | ReadInt | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:741–741](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L741-L741) | ReadInt | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:774–774](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L774-L774) | ReadInt | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:801–801](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L801-L801) | ReadInt | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:824–824](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L824-L824) | ReadInt | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:841–841](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L841-L841) | ReadInt | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:843–843](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L843-L843) | ReadInt | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:844–844](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L844-L844) | ReadInt | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:845–845](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L845-L845) | ReadInt | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:857–857](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L857-L857) | ReadInt | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:858–858](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L858-L858) | ReadInt | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:859–859](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L859-L859) | ReadInt | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:864–864](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L864-L864) | ReadInt | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1748 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1748 | ReadInt | resolved | int Drilling.Common.Interface.CAutomation1Comm.ReadInt(string, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1741 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1748 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(values[index]) |
| 1748 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(values[index], fieldName) |
| 1748 | conditional-expression | 조건에 따라 결과식을 선택합니다: values.Count <= index &#124;&#124; string.IsNullOrWhiteSpace(values[index]) ? defaultValue : ReadInt(values[index], fieldName) |
| 1748 | return | 호출자에게 값 또는 제어를 반환합니다: return values.Count <= index &#124;&#124; string.IsNullOrWhiteSpace(values[index]) ? defaultValue : ReadInt(values[index], fieldName); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadDouble` · L1751–1759

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1751–1759](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1751-L1759)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1343–1343](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1343-L1343) | ReadDouble | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1348–1348](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1348-L1348) | ReadDouble | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1349–1349](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1349-L1349) | ReadDouble | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1376–1376](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1376-L1376) | ReadDouble | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1379–1379](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1379-L1379) | ReadDouble | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1763–1763](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1763-L1763) | ReadDouble | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1854–1854](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1854-L1854) | ReadDouble | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1753 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 1755 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1753 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(values[index], NumberStyles.Float, CultureInfo.InvariantCulture, out var result) |
| 1753 | if | 조건에 따라 분기합니다: if (values.Count <= index &#124;&#124; !double.TryParse(values[index], NumberStyles.Float, CultureInfo.InvariantCulture, out var result)) |
| 1755 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Automation1 {fieldName} value is invalid.") |
| 1755 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Automation1 {fieldName} value is invalid."); |
| 1758 | return | 호출자에게 값 또는 제어를 반환합니다: return result; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadDouble"]
 N0["L1753 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadDouble` · L1761–1764

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1761–1764](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1761-L1764)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1376–1376](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1376-L1376) | ReadDouble | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1379–1379](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1379-L1379) | ReadDouble | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1763 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1763 | ReadDouble | resolved | double Drilling.Common.Interface.CAutomation1Comm.ReadDouble(System.Collections.Generic.IReadOnlyList<string>, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1751 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1763 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(values[index]) |
| 1763 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(values, index, fieldName) |
| 1763 | conditional-expression | 조건에 따라 결과식을 선택합니다: values.Count <= index &#124;&#124; string.IsNullOrWhiteSpace(values[index]) ? defaultValue : ReadDouble(values, index, fieldName) |
| 1763 | return | 호출자에게 값 또는 제어를 반환합니다: return values.Count <= index &#124;&#124; string.IsNullOrWhiteSpace(values[index]) ? defaultValue : ReadDouble(values, index, fieldName); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ParseIoAddress` · L1766–1778

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1766–1778](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1766-L1778)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1609–1609](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1609-L1609) | ParseIoAddress | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1768 | address.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 1768 | address.Trim | resolved | string string.Trim() |
| 1769 | normalized.StartsWith | resolved | bool string.StartsWith(char) |
| 1769 | normalized.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 1770 | normalized.Replace("AXIS", "", StringComparison.OrdinalIgnoreCase).Replace("A", "", StringComparison.OrdinalIgnoreCase).Replace("DO", "", StringComparison.OrdinalIgnoreCase).Replace("DI", "", StringComparison.OrdinalIgnoreCase).Replace("Y", "", StringComparison.OrdinalIgnoreCase).Replace | resolved | string string.Replace(string, string?, System.StringComparison) |
| 1770 | normalized.Replace("AXIS", "", StringComparison.OrdinalIgnoreCase).Replace("A", "", StringComparison.OrdinalIgnoreCase).Replace("DO", "", StringComparison.OrdinalIgnoreCase).Replace("DI", "", StringComparison.OrdinalIgnoreCase).Replace | resolved | string string.Replace(string, string?, System.StringComparison) |
| 1770 | normalized.Replace("AXIS", "", StringComparison.OrdinalIgnoreCase).Replace("A", "", StringComparison.OrdinalIgnoreCase).Replace("DO", "", StringComparison.OrdinalIgnoreCase).Replace | resolved | string string.Replace(string, string?, System.StringComparison) |
| 1770 | normalized.Replace("AXIS", "", StringComparison.OrdinalIgnoreCase).Replace("A", "", StringComparison.OrdinalIgnoreCase).Replace | resolved | string string.Replace(string, string?, System.StringComparison) |
| 1770 | normalized.Replace("AXIS", "", StringComparison.OrdinalIgnoreCase).Replace | resolved | string string.Replace(string, string?, System.StringComparison) |
| 1770 | normalized.Replace | resolved | string string.Replace(string, string?, System.StringComparison) |
| 1771 | normalized.Split | resolved | string[] string.Split(char[]?, System.StringSplitOptions) |
| 1772 | int.TryParse | resolved | bool int.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out int) |
| 1772 | int.TryParse | resolved | bool int.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out int) |
| 1774 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1768 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: address.Trim().ToUpperInvariant() |
| 1768 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: address.Trim() |
| 1768 | local-declaration | 지역 변수를 선언합니다: var normalized = address.Trim().ToUpperInvariant(); |
| 1768 | variable-initializer | 변수의 초기값을 지정합니다: normalized = address.Trim().ToUpperInvariant() |
| 1769 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: normalized.StartsWith('Y') |
| 1769 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: normalized.Contains("DO", StringComparison.Ordinal) |
| 1769 | local-declaration | 지역 변수를 선언합니다: var isOutput = normalized.StartsWith('Y') &#124;&#124; normalized.Contains("DO", StringComparison.Ordinal); |
| 1769 | variable-initializer | 변수의 초기값을 지정합니다: isOutput = normalized.StartsWith('Y') &#124;&#124; normalized.Contains("DO", StringComparison.Ordinal) |
| 1770 | assignment | 값을 대상에 대입합니다: normalized = normalized.Replace("AXIS", "", StringComparison.OrdinalIgnoreCase).Replace("A", "", StringComparison.OrdinalIgnoreCase).Replace("DO", "", StringComparison.OrdinalIgnoreCase).Replace("DI", "", StringComparison.OrdinalI |
| 1770 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: normalized.Replace("AXIS", "", StringComparison.OrdinalIgnoreCase).Replace("A", "", StringComparison.OrdinalIgnoreCase).Replace("DO", "", StringComparison.OrdinalIgnoreCase).Replace("DI", "", StringComparison.OrdinalIgno… |
| 1770 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: normalized.Replace("AXIS", "", StringComparison.OrdinalIgnoreCase).Replace("A", "", StringComparison.OrdinalIgnoreCase).Replace("DO", "", StringComparison.OrdinalIgnoreCase).Replace("DI", "", StringComparison.OrdinalIgno… |
| 1770 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: normalized.Replace("AXIS", "", StringComparison.OrdinalIgnoreCase).Replace("A", "", StringComparison.OrdinalIgnoreCase).Replace("DO", "", StringComparison.OrdinalIgnoreCase).Replace("DI", "", StringComparison.OrdinalIgno… |
| 1770 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: normalized.Replace("AXIS", "", StringComparison.OrdinalIgnoreCase).Replace("A", "", StringComparison.OrdinalIgnoreCase).Replace("DO", "", StringComparison.OrdinalIgnoreCase) |
| 1770 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: normalized.Replace("AXIS", "", StringComparison.OrdinalIgnoreCase).Replace("A", "", StringComparison.OrdinalIgnoreCase) |
| 1770 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: normalized.Replace("AXIS", "", StringComparison.OrdinalIgnoreCase) |
| 1771 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: normalized.Split(['.', ':', '/', ','], StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries) |
| 1771 | local-declaration | 지역 변수를 선언합니다: var parts = normalized.Split(['.', ':', '/', ','], StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries); |
| 1771 | variable-initializer | 변수의 초기값을 지정합니다: parts = normalized.Split(['.', ':', '/', ','], StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries) |
| 1772 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(parts[0], NumberStyles.Integer, CultureInfo.InvariantCulture, out var axisNo) |
| 1772 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(parts[1], NumberStyles.Integer, CultureInfo.InvariantCulture, out var bitNo) |
| 1772 | if | 조건에 따라 분기합니다: if (parts.Length < 2 &#124;&#124; !int.TryParse(parts[0], NumberStyles.Integer, CultureInfo.InvariantCulture, out var axisNo) &#124;&#124; !int.TryParse(parts[1], NumberStyles.Integer, CultureInfo.InvariantCulture, out var bitNo) &#124;&#124; axisNo < 0 …) |
| 1774 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Automation1 IO address is invalid: {address}. Use A0.DO1, A0.DI1, 0.1, or 0:1.") |
| 1774 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Automation1 IO address is invalid: {address}. Use A0.DO1, A0.DI1, 0.1, or 0:1."); |
| 1777 | return | 호출자에게 값 또는 제어를 반환합니다: return (axisNo, bitNo, isOutput); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ParseIoAddress"]
 N0["L1772 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Sanitize` · L1780–1783

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1780–1783](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1780-L1783)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:97–97](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L97-L97) | Sanitize | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:791–791](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L791-L791) | Sanitize | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1094–1094](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1094-L1094) | Sanitize | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1094–1094](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1094-L1094) | Sanitize | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1094–1094](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1094-L1094) | Sanitize | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1356–1356](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1356-L1356) | Sanitize | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1359–1359](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1359-L1359) | Sanitize | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1362–1362](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1362-L1362) | Sanitize | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1365–1365](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1365-L1365) | Sanitize | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1368–1368](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1368-L1368) | Sanitize | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1371–1371](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1371-L1371) | Sanitize | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1374–1374](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1374-L1374) | Sanitize | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1377–1377](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1377-L1377) | Sanitize | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1380–1380](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1380-L1380) | Sanitize | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1383–1383](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1383-L1383) | Sanitize | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1386–1386](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1386-L1386) | Sanitize | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1443–1443](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1443-L1443) | Sanitize | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1627–1627](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1627-L1627) | Sanitize | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1638–1638](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1638-L1638) | Sanitize | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1787–1787](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1787-L1787) | Sanitize | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1787–1787](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1787-L1787) | Sanitize | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1782 | value.Replace(":", " ", StringComparison.Ordinal).Replace("\r", " ", StringComparison.Ordinal).Replace("\n", " ", StringComparison.Ordinal).Trim | resolved | string string.Trim() |
| 1782 | value.Replace(":", " ", StringComparison.Ordinal).Replace("\r", " ", StringComparison.Ordinal).Replace | resolved | string string.Replace(string, string?, System.StringComparison) |
| 1782 | value.Replace(":", " ", StringComparison.Ordinal).Replace | resolved | string string.Replace(string, string?, System.StringComparison) |
| 1782 | value.Replace | resolved | string string.Replace(string, string?, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1782 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Replace(":", " ", StringComparison.Ordinal).Replace("\r", " ", StringComparison.Ordinal).Replace("\n", " ", StringComparison.Ordinal).Trim() |
| 1782 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Replace(":", " ", StringComparison.Ordinal).Replace("\r", " ", StringComparison.Ordinal).Replace("\n", " ", StringComparison.Ordinal) |
| 1782 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Replace(":", " ", StringComparison.Ordinal).Replace("\r", " ", StringComparison.Ordinal) |
| 1782 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Replace(":", " ", StringComparison.Ordinal) |
| 1782 | return | 호출자에게 값 또는 제어를 반환합니다: return value.Replace(":", " ", StringComparison.Ordinal).Replace("\r", " ", StringComparison.Ordinal).Replace("\n", " ", StringComparison.Ordinal).Trim(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateErrorResponse` · L1785–1788

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1785–1788](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1785-L1788)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:142–142](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L142-L142) | CreateErrorResponse | False |
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:347–347](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L347-L347) | CreateErrorResponse | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1787 | string.Join | resolved | string string.Join(string?, params System.ReadOnlySpan<string?>) |
| 1787 | Sanitize | resolved | string Drilling.Common.Interface.CAutomation1Comm.Sanitize(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1780 |
| 1787 | exception.GetType | resolved | System.Type System.Exception.GetType() |
| 1787 | Sanitize | resolved | string Drilling.Common.Interface.CAutomation1Comm.Sanitize(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1780 |
| 1787 | CreateErrorMessage | resolved | string Drilling.Common.Interface.CAutomation1Comm.CreateErrorMessage(System.Exception) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1790 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1787 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(":", "ERROR", "AUTOMATION1", Sanitize(exception.GetType().Name), Sanitize(CreateErrorMessage(exception))) |
| 1787 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(exception.GetType().Name) |
| 1787 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: exception.GetType() |
| 1787 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sanitize(CreateErrorMessage(exception)) |
| 1787 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateErrorMessage(exception) |
| 1787 | return | 호출자에게 값 또는 제어를 반환합니다: return string.Join(":", "ERROR", "AUTOMATION1", Sanitize(exception.GetType().Name), Sanitize(CreateErrorMessage(exception))); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateErrorMessage` · L1790–1799

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1790–1799](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1790-L1799)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1787–1787](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1787-L1787) | CreateErrorMessage | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1793 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1795 | exception.GetBaseException | resolved · 동적 구현 선택 가능 | System.Exception System.Exception.GetBaseException() |
| 1798 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1798 | exception.GetType | resolved | System.Type System.Exception.GetType() |
| 1798 | message.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1792 | local-declaration | 지역 변수를 선언합니다: var message = exception.Message; |
| 1792 | variable-initializer | 변수의 초기값을 지정합니다: message = exception.Message |
| 1793 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(message) |
| 1793 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(message)) |
| 1795 | assignment | 값을 대상에 대입합니다: message = exception.GetBaseException().Message |
| 1795 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: exception.GetBaseException() |
| 1798 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(message) |
| 1798 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: exception.GetType() |
| 1798 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: message.Trim() |
| 1798 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(message) ? exception.GetType().Name : message.Trim() |
| 1798 | return | 호출자에게 값 또는 제어를 반환합니다: return string.IsNullOrWhiteSpace(message) ? exception.GetType().Name : message.Trim(); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CreateErrorMessage"]
 N0["L1793 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CommandText` · L1803–1809

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1803–1809](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1803-L1809)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CAutomation1Comm.CAutoAxis.CommandText |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:80215:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CommandText` · L1805–1808

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1805–1808](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1805-L1808)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CAutomation1Comm.CAutoAxis.CommandText.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:80215:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1807 | AxisNo.Value.ToString | resolved | string int.ToString(System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1807 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AxisNo.Value.ToString(CultureInfo.InvariantCulture) |
| 1807 | conditional-expression | 조건에 따라 결과식을 선택합니다: AxisNo.HasValue ? AxisNo.Value.ToString(CultureInfo.InvariantCulture) : AxisName |
| 1807 | return | 호출자에게 값 또는 제어를 반환합니다: return AxisNo.HasValue ? AxisNo.Value.ToString(CultureInfo.InvariantCulture) : AxisName; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `FeedComplete` · L1826–1826

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1826–1826](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1826-L1826)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState.FeedComplete |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:80770:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_FeedComplete` · L1826–1826

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1826–1826](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1826-L1826)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState.FeedComplete.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:80770:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_FeedComplete` · L1826–1826

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1826–1826](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1826-L1826)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CAutomation1Comm.CBufferedRunTaskState.FeedComplete.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:80770:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteConfiguredHomeSpeedFunction` · L1833–1870

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1833–1870](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1833-L1870)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:681–681](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L681-L681) | ExecuteConfiguredHomeSpeedFunction | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1836 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1837 | tokens[1].ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 1840 | tokens[2].Split(',', StringSplitOptions.None).Select(ValidateConfiguredHomeSpeedAxis).Distinct(StringComparer.OrdinalIgnoreCase).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1840 | tokens[2].Split(',', StringSplitOptions.None).Select(ValidateConfiguredHomeSpeedAxis).Distinct | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Distinct<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1840 | tokens[2].Split(',', StringSplitOptions.None).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Select<string, string>(System.Func<string, string>) |
| 1840 | tokens[2].Split | resolved | string[] string.Split(char, System.StringSplitOptions) |
| 1841 | controller.Configuration.Parameters.GetConfiguration | unresolved | None |
| 1842 | axes.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, > System.Collections.Generic.IEnumerable<string>.ToDictionary<string, string, >(System.Func<string, string>, System.Func<string, >, System.Collections.Generic.IEqualityComparer<string>?) |
| 1842 | ConfiguredHomeSpeedAxis | candidate | OverloadResolutionFailure |
| 1843 | axes.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, string> System.Collections.Generic.IEnumerable<string>.ToDictionary<string, string, string>(System.Func<string, string>, System.Func<string, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1845 | ConfiguredHomeSpeedAxis | candidate | OverloadResolutionFailure |
| 1845 | .Trim | unresolved | None |
| 1846 | string.IsNullOrEmpty | candidate | OverloadResolutionFailure |
| 1848 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: System.Collections.Generic.Dictionary<string, > Values, System.Collections.Generic.Dictionary<string, string> Units>>(<anonymous type: System.Collections.Generic.Dictionary<string, > Values, System.Collections.Generic.Dictionary<string, string> Units>, System.Text.Json.JsonSerializerOptions?) |
| 1853 | ValidateConfiguredHomeSpeedAxis | resolved | string Drilling.Common.Interface.CAutomation1Comm.ValidateConfiguredHomeSpeedAxis(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1873 |
| 1854 | ReadDouble | resolved | double Drilling.Common.Interface.CAutomation1Comm.ReadDouble(System.Collections.Generic.IReadOnlyList<string>, int, string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1751 |
| 1855 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1856 | new ArgumentOutOfRangeException | resolved | System.ArgumentOutOfRangeException.ArgumentOutOfRangeException(string?, string?) |
| 1856 | nameof | unresolved | None |
| 1859 | controller.Configuration.Parameters.GetConfiguration | unresolved | None |
| 1860 | ConfiguredHomeSpeedAxis | candidate | OverloadResolutionFailure |
| 1861 | controller.Configuration.Parameters.SetConfiguration | unresolved | None |
| 1862 | controller.Configuration.Parameters.GetConfiguration | unresolved | None |
| 1863 | ConfiguredHomeSpeedAxis | candidate | OverloadResolutionFailure |
| 1864 | double.IsFinite | candidate | OverloadResolutionFailure |
| 1865 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1866 | saved.ToString | unresolved | None |
| 1869 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1835 | if | 조건에 따라 분기합니다: if (tokens.Count < 3) |
| 1836 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Automation1 saved HomeSpeed command is invalid.") |
| 1836 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Automation1 saved HomeSpeed command is invalid."); |
| 1837 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[1].ToUpperInvariant() |
| 1837 | local-declaration | 지역 변수를 선언합니다: var command = tokens[1].ToUpperInvariant(); |
| 1837 | variable-initializer | 변수의 초기값을 지정합니다: command = tokens[1].ToUpperInvariant() |
| 1838 | if | 조건에 따라 분기합니다: if (command == "HOME_SPEEDS" && tokens.Count == 3) |
| 1840 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[2].Split(',', StringSplitOptions.None).Select(ValidateConfiguredHomeSpeedAxis).Distinct(StringComparer.OrdinalIgnoreCase).ToArray() |
| 1840 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[2].Split(',', StringSplitOptions.None).Select(ValidateConfiguredHomeSpeedAxis).Distinct(StringComparer.OrdinalIgnoreCase) |
| 1840 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[2].Split(',', StringSplitOptions.None).Select(ValidateConfiguredHomeSpeedAxis) |
| 1840 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[2].Split(',', StringSplitOptions.None) |
| 1840 | local-declaration | 지역 변수를 선언합니다: var axes = tokens[2].Split(',', StringSplitOptions.None).Select(ValidateConfiguredHomeSpeedAxis).Distinct(StringComparer.OrdinalIgnoreCase).ToArray(); |
| 1840 | variable-initializer | 변수의 초기값을 지정합니다: axes = tokens[2].Split(',', StringSplitOptions.None).Select(ValidateConfiguredHomeSpeedAxis).Distinct(StringComparer.OrdinalIgnoreCase).ToArray() |
| 1841 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Configuration.Parameters.GetConfiguration() |
| 1841 | local-declaration | 지역 변수를 선언합니다: var configuration = controller.Configuration.Parameters.GetConfiguration(); |
| 1841 | variable-initializer | 변수의 초기값을 지정합니다: configuration = controller.Configuration.Parameters.GetConfiguration() |
| 1842 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: axes.ToDictionary(axis => axis, axis => ConfiguredHomeSpeedAxis(configuration, axis).Homing.HomeSpeed.Value, StringComparer.OrdinalIgnoreCase) |
| 1842 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ConfiguredHomeSpeedAxis(configuration, axis) |
| 1842 | local-declaration | 지역 변수를 선언합니다: var values = axes.ToDictionary(axis => axis, axis => ConfiguredHomeSpeedAxis(configuration, axis).Homing.HomeSpeed.Value, StringComparer.OrdinalIgnoreCase); |
| 1842 | variable-initializer | 변수의 초기값을 지정합니다: values = axes.ToDictionary(axis => axis, axis => ConfiguredHomeSpeedAxis(configuration, axis).Homing.HomeSpeed.Value, StringComparer.OrdinalIgnoreCase) |
| 1843 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: axes.ToDictionary(axis => axis, axis => { var primaryUnits = ConfiguredHomeSpeedAxis(configuration, axis).Units.UnitsName.Value?.Trim(); return string.IsNullOrEmpty(primaryUnits) ? string.Empty : $"{primaryUnits}/sec"; }… |
| 1843 | local-declaration | 지역 변수를 선언합니다: var units = axes.ToDictionary(axis => axis, axis => { var primaryUnits = ConfiguredHomeSpeedAxis(configuration, axis).Units.UnitsName.Value?.Trim(); return string.IsNullOrEmpty(primaryUnits) ? string.Empty : $"{primaryUnits}/sec"; |
| 1843 | variable-initializer | 변수의 초기값을 지정합니다: units = axes.ToDictionary(axis => axis, axis => { var primaryUnits = ConfiguredHomeSpeedAxis(configuration, axis).Units.UnitsName.Value?.Trim(); return string.IsNullOrEmpty(primaryUnits) ? string.Empty : $"{primaryUnits}/sec"; },  |
| 1845 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ConfiguredHomeSpeedAxis(configuration, axis) |
| 1845 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Trim() |
| 1845 | local-declaration | 지역 변수를 선언합니다: var primaryUnits = ConfiguredHomeSpeedAxis(configuration, axis).Units.UnitsName.Value?.Trim(); |
| 1845 | variable-initializer | 변수의 초기값을 지정합니다: primaryUnits = ConfiguredHomeSpeedAxis(configuration, axis).Units.UnitsName.Value?.Trim() |
| 1846 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrEmpty(primaryUnits) |
| 1846 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrEmpty(primaryUnits) ? string.Empty : $"{primaryUnits}/sec" |
| 1846 | return | 호출자에게 값 또는 제어를 반환합니다: return string.IsNullOrEmpty(primaryUnits) ? string.Empty : $"{primaryUnits}/sec"; |
| 1848 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(new { Values = values, Units = units }) |
| 1848 | return | 호출자에게 값 또는 제어를 반환합니다: return "OK:CONFIG_HOME_SPEEDS:" + JsonSerializer.Serialize(new { Values = values, Units = units }); |
| 1851 | if | 조건에 따라 분기합니다: if (command == "HOME_SPEED" && tokens.Count == 4) |
| 1853 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateConfiguredHomeSpeedAxis(tokens[2]) |
| 1853 | local-declaration | 지역 변수를 선언합니다: var axis = ValidateConfiguredHomeSpeedAxis(tokens[2]); |
| 1853 | variable-initializer | 변수의 초기값을 지정합니다: axis = ValidateConfiguredHomeSpeedAxis(tokens[2]) |
| 1854 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(tokens, 3, "HOME_SPEED") |
| 1854 | local-declaration | 지역 변수를 선언합니다: var speed = ReadDouble(tokens, 3, "HOME_SPEED"); |
| 1854 | variable-initializer | 변수의 초기값을 지정합니다: speed = ReadDouble(tokens, 3, "HOME_SPEED") |
| 1855 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(speed) |
| 1855 | if | 조건에 따라 분기합니다: if (!double.IsFinite(speed) &#124;&#124; speed <= 0) |
| 1856 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentOutOfRangeException(nameof(speed), "Home speed must be finite and greater than zero.") |
| 1856 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(speed) |
| 1856 | throw | 예외를 발생/전달합니다: throw new ArgumentOutOfRangeException(nameof(speed), "Home speed must be finite and greater than zero."); |
| 1859 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Configuration.Parameters.GetConfiguration() |
| 1859 | local-declaration | 지역 변수를 선언합니다: var configuration = controller.Configuration.Parameters.GetConfiguration(); |
| 1859 | variable-initializer | 변수의 초기값을 지정합니다: configuration = controller.Configuration.Parameters.GetConfiguration() |
| 1860 | assignment | 값을 대상에 대입합니다: ConfiguredHomeSpeedAxis(configuration, axis).Homing.HomeSpeed.Value = speed |
| 1860 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ConfiguredHomeSpeedAxis(configuration, axis) |
| 1861 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Configuration.Parameters.SetConfiguration(configuration) |
| 1862 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Configuration.Parameters.GetConfiguration() |
| 1862 | local-declaration | 지역 변수를 선언합니다: var readback = controller.Configuration.Parameters.GetConfiguration(); |
| 1862 | variable-initializer | 변수의 초기값을 지정합니다: readback = controller.Configuration.Parameters.GetConfiguration() |
| 1863 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ConfiguredHomeSpeedAxis(readback, axis) |
| 1863 | local-declaration | 지역 변수를 선언합니다: var saved = ConfiguredHomeSpeedAxis(readback, axis).Homing.HomeSpeed.Value; |
| 1863 | variable-initializer | 변수의 초기값을 지정합니다: saved = ConfiguredHomeSpeedAxis(readback, axis).Homing.HomeSpeed.Value |
| 1864 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(saved) |
| 1864 | if | 조건에 따라 분기합니다: if (!double.IsFinite(saved) &#124;&#124; saved != speed) |
| 1865 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Saved HomeSpeed did not match the requested value. Axis={axis}") |
| 1865 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Saved HomeSpeed did not match the requested value. Axis={axis}"); |
| 1866 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.ToString("R", CultureInfo.InvariantCulture) |
| 1866 | return | 호출자에게 값 또는 제어를 반환합니다: return "OK:CONFIG_HOME_SPEED:" + saved.ToString("R", CultureInfo.InvariantCulture); |
| 1869 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Automation1 saved HomeSpeed command is unknown: {command}") |
| 1869 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Automation1 saved HomeSpeed command is unknown: {command}"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteConfiguredHomeSpeedFunction"]
 N0["L1835 if"]
 M -->|포함| N0
 N1["L1838 if"]
 M -->|포함| N1
 N2["L1851 if"]
 M -->|포함| N2
 N3["L1855 if"]
 N2 -->|포함| N3
 N4["L1864 if"]
 N2 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ConfiguredHomeSpeedAxis` · L1872–1872

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1872–1872](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1872-L1872)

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
| 1872 | int.TryParse | resolved | bool int.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1872 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(axis, NumberStyles.None, CultureInfo.InvariantCulture, out var number) |
| 1872 | conditional-expression | 조건에 따라 결과식을 선택합니다: int.TryParse(axis, NumberStyles.None, CultureInfo.InvariantCulture, out var number) ? configuration.Axes[number] : configuration.Axes[axis] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValidateConfiguredHomeSpeedAxis` · L1873–1881

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1873–1881](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1873-L1881)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1853–1853](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1853-L1853) | ValidateConfiguredHomeSpeedAxis | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1875 | value.Trim | resolved | string string.Trim() |
| 1876 | axis.All | resolved | bool System.Collections.Generic.IEnumerable<char>.All<char>(System.Func<char, bool>) |
| 1877 | char.IsAsciiLetter | resolved | bool char.IsAsciiLetter(char) |
| 1877 | axis.All | resolved | bool System.Collections.Generic.IEnumerable<char>.All<char>(System.Func<char, bool>) |
| 1877 | char.IsAsciiLetterOrDigit | resolved | bool char.IsAsciiLetterOrDigit(char) |
| 1878 | int.TryParse | resolved | bool int.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out int) |
| 1879 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1875 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim() |
| 1875 | local-declaration | 지역 변수를 선언합니다: var axis = value.Trim(); |
| 1875 | variable-initializer | 변수의 초기값을 지정합니다: axis = value.Trim() |
| 1876 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: axis.All(char.IsAsciiDigit) |
| 1876 | local-declaration | 지역 변수를 선언합니다: var isNumber = axis.Length > 0 && axis.All(char.IsAsciiDigit); |
| 1876 | variable-initializer | 변수의 초기값을 지정합니다: isNumber = axis.Length > 0 && axis.All(char.IsAsciiDigit) |
| 1877 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: char.IsAsciiLetter(axis[0]) |
| 1877 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: axis.All(character => char.IsAsciiLetterOrDigit(character) &#124;&#124; character == '_') |
| 1877 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: char.IsAsciiLetterOrDigit(character) |
| 1877 | local-declaration | 지역 변수를 선언합니다: var isName = axis.Length > 0 && char.IsAsciiLetter(axis[0]) && axis.All(character => char.IsAsciiLetterOrDigit(character) &#124;&#124; character == '_'); |
| 1877 | variable-initializer | 변수의 초기값을 지정합니다: isName = axis.Length > 0 && char.IsAsciiLetter(axis[0]) && axis.All(character => char.IsAsciiLetterOrDigit(character) &#124;&#124; character == '_') |
| 1878 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(axis, NumberStyles.None, CultureInfo.InvariantCulture, out _) |
| 1878 | if | 조건에 따라 분기합니다: if (!isNumber && !isName &#124;&#124; isNumber && !int.TryParse(axis, NumberStyles.None, CultureInfo.InvariantCulture, out _)) |
| 1879 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Automation1 configured axis reference is invalid: {value}") |
| 1879 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Automation1 configured axis reference is invalid: {value}"); |
| 1880 | return | 호출자에게 값 또는 제어를 반환합니다: return axis; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ValidateConfiguredHomeSpeedAxis"]
 N0["L1878 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsMofReadinessReadRequest` · L1885–1891

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1885–1891](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1885-L1891)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:384–384](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L384-L384) | IsMofReadinessReadRequest | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1887 | TryGetAutomationBody | resolved | bool Drilling.Common.Interface.CAutomation1Comm.TryGetAutomationBody(string, out string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:568 |
| 1889 | SplitPipe | resolved | string[] Drilling.Common.Interface.CAutomation1Comm.SplitPipe(string) · Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1736 |
| 1890 | fields[0].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1890 | fields[1].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1890 | fields[1].Equals | resolved | bool string.Equals(string?, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1887 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetAutomationBody(function, out var body) |
| 1887 | if | 조건에 따라 분기합니다: if (!TryGetAutomationBody(function, out var body)) |
| 1888 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1889 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitPipe(body) |
| 1889 | local-declaration | 지역 변수를 선언합니다: var fields = SplitPipe(body); |
| 1889 | variable-initializer | 변수의 초기값을 지정합니다: fields = SplitPipe(body) |
| 1890 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields[0].Equals("VARIABLE", StringComparison.OrdinalIgnoreCase) |
| 1890 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields[1].Equals("GET_GLOBAL_INTEGER", StringComparison.OrdinalIgnoreCase) |
| 1890 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields[1].Equals("GET_MOF_READINESS", StringComparison.OrdinalIgnoreCase) |
| 1890 | return | 호출자에게 값 또는 제어를 반환합니다: return fields.Length == 3 && fields[0].Equals("VARIABLE", StringComparison.OrdinalIgnoreCase) && (fields[1].Equals("GET_GLOBAL_INTEGER", StringComparison.OrdinalIgnoreCase) &#124;&#124; fields[1].Equals("GET_MOF_READINESS", StringComparison |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["IsMofReadinessReadRequest"]
 N0["L1887 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteVariableFunction` · L1893–1909

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1893–1909](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1893-L1909)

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
| [Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:683–683](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L683-L683) | ExecuteVariableFunction | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1896 | ExecuteMofReadinessFunction | candidate | OverloadResolutionFailure |
| 1896 | controller.Runtime.Variables.Global.GetInteger | unresolved | None |
| 1896 | controller.Runtime.Variables.Global.SetInteger | unresolved | None |
| 1897 | int.TryParse | resolved | bool int.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out int) |
| 1898 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1901 | controller.Runtime.Variables.Global.GetInteger | unresolved | None |
| 1902 | FormattableString.Invariant | resolved | string System.FormattableString.Invariant(System.FormattableString) |
| 1905 | long.TryParse | resolved | bool long.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out long) |
| 1906 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1907 | controller.Runtime.Variables.Global.SetInteger | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1895 | if | 조건에 따라 분기합니다: if (fields.Length >= 2 && fields[1] is "GET_MOF_READINESS" or "SET_MOF_READINESS") |
| 1896 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteMofReadinessFunction(fields, controller.Runtime.Tasks.Count, index => controller.Runtime.Variables.Global.GetInteger(index), (index, value) => controller.Runtime.Variables.Global.SetInteger(index, value)) |
| 1896 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Variables.Global.GetInteger(index) |
| 1896 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Variables.Global.SetInteger(index, value) |
| 1896 | return | 호출자에게 값 또는 제어를 반환합니다: return ExecuteMofReadinessFunction(fields, controller.Runtime.Tasks.Count, index => controller.Runtime.Variables.Global.GetInteger(index), (index, value) => controller.Runtime.Variables.Global.SetInteger(index, value)); |
| 1897 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(fields[2], NumberStyles.Integer, CultureInfo.InvariantCulture, out var index) |
| 1897 | if | 조건에 따라 분기합니다: if (fields.Length < 3 &#124;&#124; !int.TryParse(fields[2], NumberStyles.Integer, CultureInfo.InvariantCulture, out var index) &#124;&#124; index < 0) |
| 1898 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("A non-negative controller global integer index is required.") |
| 1898 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("A non-negative controller global integer index is required."); |
| 1899 | if | 조건에 따라 분기합니다: if (fields.Length == 3 && fields[1] == "GET_GLOBAL_INTEGER") |
| 1901 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Variables.Global.GetInteger(index) |
| 1901 | local-declaration | 지역 변수를 선언합니다: var value = controller.Runtime.Variables.Global.GetInteger(index); |
| 1901 | variable-initializer | 변수의 초기값을 지정합니다: value = controller.Runtime.Variables.Global.GetInteger(index) |
| 1902 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormattableString.Invariant($"OK:GLOBAL_INTEGER:{index}:{value}") |
| 1902 | return | 호출자에게 값 또는 제어를 반환합니다: return FormattableString.Invariant($"OK:GLOBAL_INTEGER:{index}:{value}"); |
| 1905 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: long.TryParse(fields[3], NumberStyles.Integer, CultureInfo.InvariantCulture, out var written) |
| 1905 | if | 조건에 따라 분기합니다: if (fields.Length != 4 &#124;&#124; fields[1] != "SET_GLOBAL_INTEGER" &#124;&#124; !long.TryParse(fields[3], NumberStyles.Integer, CultureInfo.InvariantCulture, out var written)) |
| 1906 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Invalid controller global integer command.") |
| 1906 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Invalid controller global integer command."); |
| 1907 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Runtime.Variables.Global.SetInteger(index, written) |
| 1908 | return | 호출자에게 값 또는 제어를 반환합니다: return "OK:GLOBAL_INTEGER_WRITE"; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteVariableFunction"]
 N0["L1895 if"]
 M -->|포함| N0
 N1["L1897 if"]
 M -->|포함| N1
 N2["L1899 if"]
 M -->|포함| N2
 N3["L1905 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteMofReadinessFunction` · L1911–1924

[Drilling.Common/Interface/Automation1/CAutomation1Comm.cs:1911–1924](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Automation1/CAutomation1Comm.cs#L1911-L1924)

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
| 1913 | int.TryParse | resolved | bool int.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out int) |
| 1914 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1917 | CMofReadiness.VariableIndex | resolved | int Drilling.Common.Automation.CMofReadiness.VariableIndex(int, int) · Drilling.Common/Automation/CAutomationManager.cs:1785 |
| 1919 | FormattableString.Invariant | resolved | string System.FormattableString.Invariant(System.FormattableString) |
| 1919 | read | resolved · 동적 구현 선택 가능 | long System.Func<int, long>.Invoke(int) |
| 1920 | long.TryParse | resolved | bool long.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out long) |
| 1921 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1922 | write | resolved · 동적 구현 선택 가능 | void System.Action<int, long>.Invoke(int, long) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1913 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(fields[2], NumberStyles.Integer, CultureInfo.InvariantCulture, out var task) |
| 1913 | if | 조건에 따라 분기합니다: if (fields.Length < 3 &#124;&#124; !int.TryParse(fields[2], NumberStyles.Integer, CultureInfo.InvariantCulture, out var task)) |
| 1914 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("MOF readiness requires an Automation1 Task number.") |
| 1914 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("MOF readiness requires an Automation1 Task number."); |
| 1917 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CMofReadiness.VariableIndex(task, taskCount) |
| 1917 | local-declaration | 지역 변수를 선언합니다: var index = CMofReadiness.VariableIndex(task, taskCount); |
| 1917 | variable-initializer | 변수의 초기값을 지정합니다: index = CMofReadiness.VariableIndex(task, taskCount) |
| 1918 | if | 조건에 따라 분기합니다: if (fields.Length == 3 && fields[1] == "GET_MOF_READINESS") |
| 1919 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormattableString.Invariant($"OK:GLOBAL_INTEGER:{index}:{read(index)}") |
| 1919 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: read(index) |
| 1919 | return | 호출자에게 값 또는 제어를 반환합니다: return FormattableString.Invariant($"OK:GLOBAL_INTEGER:{index}:{read(index)}"); |
| 1920 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: long.TryParse(fields[3], NumberStyles.Integer, CultureInfo.InvariantCulture, out var value) |
| 1920 | if | 조건에 따라 분기합니다: if (fields.Length != 4 &#124;&#124; fields[1] != "SET_MOF_READINESS" &#124;&#124; !long.TryParse(fields[3], NumberStyles.Integer, CultureInfo.InvariantCulture, out var value)) |
| 1921 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Invalid MOF readiness command.") |
| 1921 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Invalid MOF readiness command."); |
| 1922 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: write(index, value) |
| 1923 | return | 호출자에게 값 또는 제어를 반환합니다: return "OK:GLOBAL_INTEGER_WRITE"; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteMofReadinessFunction"]
 N0["L1913 if"]
 M -->|포함| N0
 N1["L1918 if"]
 M -->|포함| N1
 N2["L1920 if"]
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
