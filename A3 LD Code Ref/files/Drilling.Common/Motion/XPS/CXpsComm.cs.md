# Drilling.Common/Motion/XPS/CXpsComm.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c685e8bb1d4a6561222c2760cabffde8882a1e21 |
| 원본 SHA256 | 2bb7a8f10ce1473d8f2f2e475ac3cc6c91768504292d8b3751816864fc132fde |
| 파일 분류 | code |
| 원본 크기/행 | 33,499 bytes / 845 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs) |

## 파일의 역할과 읽는 순서

모션 인터페이스·제어 명령을 정의하거나 전달합니다. 문서 생성 과정에서는 축이나 장비를 움직이지 않았습니다.

![파일 관계도](../../../../diagrams/files/5a9c769138d0b7434886.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CXpsComm | ClassDeclaration | 12–845 | CXpsComm: CCommBase(data, option) |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| MoveReadTimeoutMs | FieldDeclaration | L15–15 | int Drilling.Common.Motion.CXpsComm.MoveReadTimeoutMs |
| AutoReconnectIntervalMs | FieldDeclaration | L16–16 | int Drilling.Common.Motion.CXpsComm.AutoReconnectIntervalMs |
| _commLock | FieldDeclaration | L17–17 | System.Threading.SemaphoreSlim Drilling.Common.Motion.CXpsComm._commLock |
| _diagnosticLock | FieldDeclaration | L18–18 | object Drilling.Common.Motion.CXpsComm._diagnosticLock |
| _jogBacklashRestore | FieldDeclaration | L20–20 | System.Collections.Concurrent.ConcurrentDictionary<string, byte> Drilling.Common.Motion.CXpsComm._jogBacklashRestore |
| _autoReconnectSuppressed | FieldDeclaration | L21–21 | bool Drilling.Common.Motion.CXpsComm._autoReconnectSuppressed |
| _nextConnectAt | FieldDeclaration | L22–22 | long Drilling.Common.Motion.CXpsComm._nextConnectAt |
| _diagnosticSequence | FieldDeclaration | L23–23 | long Drilling.Common.Motion.CXpsComm._diagnosticSequence |
| _lastAppliedDiagnosticSequence | FieldDeclaration | L24–24 | long Drilling.Common.Motion.CXpsComm._lastAppliedDiagnosticSequence |
| _priorityStopGeneration | FieldDeclaration | L25–25 | long Drilling.Common.Motion.CXpsComm._priorityStopGeneration |
| _api | FieldDeclaration | L26–26 | XPS? Drilling.Common.Motion.CXpsComm._api |
| ResetAutoReconnectPolicy | MethodDeclaration | L28–32 | void Drilling.Common.Motion.CXpsComm.ResetAutoReconnectPolicy() |
| SuppressAutoReconnect | MethodDeclaration | L34–34 | void Drilling.Common.Motion.CXpsComm.SuppressAutoReconnect() |
| IsOnline | PropertyDeclaration | L36–36 | bool Drilling.Common.Motion.CXpsComm.IsOnline |
| CanConnect | PropertyDeclaration | L37–37 | bool Drilling.Common.Motion.CXpsComm.CanConnect |
| Connect | MethodDeclaration | L39–73 | System.Threading.Tasks.Task Drilling.Common.Motion.CXpsComm.Connect(System.Threading.CancellationToken) |
| Disconnect | MethodDeclaration | L75–89 | System.Threading.Tasks.Task Drilling.Common.Motion.CXpsComm.Disconnect(System.Threading.CancellationToken) |
| Execute | MethodDeclaration | L91–117 | System.Threading.Tasks.Task<string> Drilling.Common.Motion.CXpsComm.Execute(string, System.Threading.CancellationToken) |
| ExecuteLocked | MethodDeclaration | L119–166 | string Drilling.Common.Motion.CXpsComm.ExecuteLocked(string, long, System.Threading.CancellationToken) |
| ValidateCommand | LocalFunctionStatement | L128–134 | void ValidateCommand() |
| ConnectLocked | MethodDeclaration | L168–180 | void Drilling.Common.Motion.CXpsComm.ConnectLocked() |
| ExecuteXpsFunction | MethodDeclaration | L182–197 | string Drilling.Common.Motion.CXpsComm.ExecuteXpsFunction(XPS, string, System.Threading.CancellationToken, System.Action?) |
| ExecuteAxisFunction | MethodDeclaration | L199–318 | string Drilling.Common.Motion.CXpsComm.ExecuteAxisFunction(XPS, System.Collections.Generic.IReadOnlyList<string>, System.Threading.CancellationToken, System.Action?) |
| ReadAxisFeedback | MethodDeclaration | L320–355 | string Drilling.Common.Motion.CXpsComm.ReadAxisFeedback(XPS, string, string) |
| ExecuteIoFunction | MethodDeclaration | L357–382 | string Drilling.Common.Motion.CXpsComm.ExecuteIoFunction(XPS, System.Collections.Generic.IReadOnlyList<string>) |
| ExecuteRawCommand | MethodDeclaration | L384–403 | string Drilling.Common.Motion.CXpsComm.ExecuteRawCommand(XPS, string) |
| ExecuteStatus | LocalFunctionStatement | L391–396 | string ExecuteStatus(XPS) |
| ExecuteSockets | LocalFunctionStatement | L398–402 | string ExecuteSockets(XPS) |
| CloseApi | MethodDeclaration | L405–424 | void Drilling.Common.Motion.CXpsComm.CloseApi() |
| CheckResult | MethodDeclaration | L426–446 | void Drilling.Common.Motion.CXpsComm.CheckResult(XPS, int, string) |
| ReadDouble | MethodDeclaration | L448–456 | double Drilling.Common.Motion.CXpsComm.ReadDouble(System.Collections.Generic.IReadOnlyList<string>, int, string) |
| ExecutePriorityStop | MethodDeclaration | L458–487 | System.Threading.Tasks.Task<string> Drilling.Common.Motion.CXpsComm.ExecutePriorityStop(string, System.Threading.CancellationToken) |
| SelectValue | LocalFunctionStatement | L461–464 | string SelectValue() |
| SelectAggregateexception | LocalFunctionStatement | L466–469 | System.AggregateException? SelectAggregateexception(System.Threading.Tasks.Task<string>) |
| BeginCommandDiagnostic | MethodDeclaration | L489–500 | long Drilling.Common.Motion.CXpsComm.BeginCommandDiagnostic(string) |
| CompletePrimaryCommand | MethodDeclaration | L502–515 | void Drilling.Common.Motion.CXpsComm.CompletePrimaryCommand(long, string) |
| FailPrimaryCommand | MethodDeclaration | L517–538 | string Drilling.Common.Motion.CXpsComm.FailPrimaryCommand(long, System.Exception) |
| IsConnectionAlive | MethodDeclaration | L540–556 | bool Drilling.Common.Motion.CXpsComm.IsConnectionAlive() |
| CompletePriorityStop | MethodDeclaration | L558–570 | void Drilling.Common.Motion.CXpsComm.CompletePriorityStop(long, string) |
| FailPriorityStop | MethodDeclaration | L572–587 | string Drilling.Common.Motion.CXpsComm.FailPriorityStop(long, System.Exception) |
| CreateErrorResponse | MethodDeclaration | L589–592 | string Drilling.Common.Motion.CXpsComm.CreateErrorResponse(System.Exception) |
| CreateErrorResponse | MethodDeclaration | L594–598 | string Drilling.Common.Motion.CXpsComm.CreateErrorResponse(string) |
| ThrowIfPriorityStopOccurred | MethodDeclaration | L600–606 | void Drilling.Common.Motion.CXpsComm.ThrowIfPriorityStopOccurred(long) |
| SetPrimaryConnected | MethodDeclaration | L608–615 | void Drilling.Common.Motion.CXpsComm.SetPrimaryConnected() |
| SetPrimaryState | MethodDeclaration | L617–623 | void Drilling.Common.Motion.CXpsComm.SetPrimaryState(Drilling.Common.Interface.EN_COMM_STATE) |
| SetPrimaryError | MethodDeclaration | L625–631 | void Drilling.Common.Motion.CXpsComm.SetPrimaryError(System.Exception) |
| ExecutePriorityStopCore | MethodDeclaration | L633–657 | string Drilling.Common.Motion.CXpsComm.ExecutePriorityStopCore(string) |
| IsPriorityStopCommand | MethodDeclaration | L659–669 | bool Drilling.Common.Motion.CXpsComm.IsPriorityStopCommand(string) |
| StopJogAndDisable | MethodDeclaration | L671–730 | void Drilling.Common.Motion.CXpsComm.StopJogAndDisable(XPS, string, string) |
| DisableJogBacklashIfNeeded | MethodDeclaration | L732–741 | void Drilling.Common.Motion.CXpsComm.DisableJogBacklashIfNeeded(XPS, string) |
| RestoreJogBacklash | MethodDeclaration | L743–767 | void Drilling.Common.Motion.CXpsComm.RestoreJogBacklash(XPS, string) |
| IsGroupMotionIdle | MethodDeclaration | L769–775 | bool Drilling.Common.Motion.CXpsComm.IsGroupMotionIdle(XPS, string) |
| IsGroupJogging | MethodDeclaration | L777–782 | bool Drilling.Common.Motion.CXpsComm.IsGroupJogging(XPS, string) |
| ReadGroupStatusText | MethodDeclaration | L784–789 | string Drilling.Common.Motion.CXpsComm.ReadGroupStatusText(XPS, string) |
| IsNotInitializedStatus | MethodDeclaration | L791–794 | bool Drilling.Common.Motion.CXpsComm.IsNotInitializedStatus(string) |
| IsDisabledStatus | MethodDeclaration | L796–799 | bool Drilling.Common.Motion.CXpsComm.IsDisabledStatus(string) |
| ReadPositiveDouble | MethodDeclaration | L801–810 | double Drilling.Common.Motion.CXpsComm.ReadPositiveDouble(System.Collections.Generic.IReadOnlyList<string>, int, string) |
| ReadRequiredFirst | MethodDeclaration | L812–820 | double Drilling.Common.Motion.CXpsComm.ReadRequiredFirst(double[]?, string) |
| ParseDigitalIoAddress | MethodDeclaration | L822–839 | (string GpioName, int BitNo) Drilling.Common.Motion.CXpsComm.ParseDigitalIoAddress(string) |
| SanitizeResponseText | MethodDeclaration | L841–844 | string Drilling.Common.Motion.CXpsComm.SanitizeResponseText(string) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `MoveReadTimeoutMs` · L15–15

[Drilling.Common/Motion/XPS/CXpsComm.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Motion.CXpsComm.MoveReadTimeoutMs |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: MoveReadTimeoutMs = 120000 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `AutoReconnectIntervalMs` · L16–16

[Drilling.Common/Motion/XPS/CXpsComm.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Motion.CXpsComm.AutoReconnectIntervalMs |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: AutoReconnectIntervalMs = 5000 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_commLock` · L17–17

[Drilling.Common/Motion/XPS/CXpsComm.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.SemaphoreSlim Drilling.Common.Motion.CXpsComm._commLock |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Threading.SemaphoreSlim |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 17 | new | resolved | System.Threading.SemaphoreSlim.SemaphoreSlim(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1, 1) |
| 17 | variable-initializer | 변수의 초기값을 지정합니다: _commLock = new(1, 1) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_diagnosticLock` · L18–18

[Drilling.Common/Motion/XPS/CXpsComm.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L18-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | object Drilling.Common.Motion.CXpsComm._diagnosticLock |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | object |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 18 | new | resolved | object.Object() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 18 | variable-initializer | 변수의 초기값을 지정합니다: _diagnosticLock = new() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_jogBacklashRestore` · L20–20

[Drilling.Common/Motion/XPS/CXpsComm.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L20-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Concurrent.ConcurrentDictionary<string, byte> Drilling.Common.Motion.CXpsComm._jogBacklashRestore |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Concurrent.ConcurrentDictionary<string, byte> |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 20 | new | resolved | System.Collections.Concurrent.ConcurrentDictionary<string, byte>.ConcurrentDictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.OrdinalIgnoreCase) |
| 20 | variable-initializer | 변수의 초기값을 지정합니다: _jogBacklashRestore = new(StringComparer.OrdinalIgnoreCase) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_autoReconnectSuppressed` · L21–21

[Drilling.Common/Motion/XPS/CXpsComm.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L21-L21)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CXpsComm._autoReconnectSuppressed |
| 접근/수식자 | Private / private, volatile |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_nextConnectAt` · L22–22

[Drilling.Common/Motion/XPS/CXpsComm.cs:22–22](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L22-L22)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.Common.Motion.CXpsComm._nextConnectAt |
| 접근/수식자 | Private / private |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_diagnosticSequence` · L23–23

[Drilling.Common/Motion/XPS/CXpsComm.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L23-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.Common.Motion.CXpsComm._diagnosticSequence |
| 접근/수식자 | Private / private |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lastAppliedDiagnosticSequence` · L24–24

[Drilling.Common/Motion/XPS/CXpsComm.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L24-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.Common.Motion.CXpsComm._lastAppliedDiagnosticSequence |
| 접근/수식자 | Private / private |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_priorityStopGeneration` · L25–25

[Drilling.Common/Motion/XPS/CXpsComm.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L25-L25)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.Common.Motion.CXpsComm._priorityStopGeneration |
| 접근/수식자 | Private / private |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_api` · L26–26

[Drilling.Common/Motion/XPS/CXpsComm.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L26-L26)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | XPS? Drilling.Common.Motion.CXpsComm._api |
| 접근/수식자 | Private / private |
| 반환/값 타입 | XPS? |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResetAutoReconnectPolicy` · L28–32

[Drilling.Common/Motion/XPS/CXpsComm.cs:28–32](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L28-L32)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CXpsComm.ResetAutoReconnectPolicy() |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 30 | Interlocked.Exchange | resolved | long System.Threading.Interlocked.Exchange(ref long, long) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.Exchange(ref _nextConnectAt, 0) |
| 31 | assignment | 값을 대상에 대입합니다: _autoReconnectSuppressed = false |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SuppressAutoReconnect` · L34–34

[Drilling.Common/Motion/XPS/CXpsComm.cs:34–34](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L34-L34)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CXpsComm.SuppressAutoReconnect() |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:78–78](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L78-L78) | SuppressAutoReconnect | True |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 34 | assignment | 값을 대상에 대입합니다: _autoReconnectSuppressed = true |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsOnline` · L36–36

[Drilling.Common/Motion/XPS/CXpsComm.cs:36–36](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L36-L36)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CXpsComm.IsOnline |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CanConnect` · L37–37

[Drilling.Common/Motion/XPS/CXpsComm.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L37-L37)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CXpsComm.CanConnect |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 37 | Interlocked.Read | resolved | long System.Threading.Interlocked.Read(ref readonly long) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.Read(ref _nextConnectAt) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Connect` · L39–73

[Drilling.Common/Motion/XPS/CXpsComm.cs:39–73](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L39-L73)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Motion.CXpsComm.Connect(System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L101-L101) | Connect | True |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 41 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 45 | _commLock.WaitAsync(cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 45 | _commLock.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 52 | Task.Run(() => { if (!CanConnect) return; try { ConnectLocked(); Interlocked.Exchange(ref _nextConnectAt, 0); } catch (Exception ex) { CloseApi(); Interlocked.Exchange(ref _nextConnectAt, Environment.TickCount64 + AutoReconnectIntervalMs); SetPrimaryError(ex); } }, cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 52 | Task.Run | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Run(System.Action, System.Threading.CancellationToken) |
| 58 | ConnectLocked | resolved | void Drilling.Common.Motion.CXpsComm.ConnectLocked() · Drilling.Common/Motion/XPS/CXpsComm.cs:168 |
| 59 | Interlocked.Exchange | resolved | long System.Threading.Interlocked.Exchange(ref long, long) |
| 63 | CloseApi | resolved | void Drilling.Common.Motion.CXpsComm.CloseApi() · Drilling.Common/Motion/XPS/CXpsComm.cs:405 |
| 64 | Interlocked.Exchange | resolved | long System.Threading.Interlocked.Exchange(ref long, long) |
| 65 | SetPrimaryError | resolved | void Drilling.Common.Motion.CXpsComm.SetPrimaryError(System.Exception) · Drilling.Common/Motion/XPS/CXpsComm.cs:625 |
| 71 | _commLock.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 42 | if | 조건에 따라 분기합니다: if (IsOnline &#124;&#124; !CanConnect) |
| 43 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 45 | await | 비동기 완료를 기다립니다: await _commLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _commLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _commLock.WaitAsync(cancellationToken) |
| 46 | try | 예외 처리 범위입니다: try |
| 49 | if | 조건에 따라 분기합니다: if (IsOnline &#124;&#124; !CanConnect) |
| 50 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 52 | await | 비동기 완료를 기다립니다: await Task.Run(() => { if (!CanConnect) return; try { ConnectLocked(); Interlocked.Exchange(ref _nextConnectAt, 0); } catch (Exception ex) { CloseApi(); Interlocked.Exchange(ref _nextConnectAt, Environment.TickCount64 + AutoReconn |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => { if (!CanConnect) return; try { ConnectLocked(); Interlocked.Exchange(ref _nextConnectAt, 0); } catch (Exception ex) { CloseApi(); Interlocked.Exchange(ref _nextConnectAt, Environment.TickCount64 + AutoRe… |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => { if (!CanConnect) return; try { ConnectLocked(); Interlocked.Exchange(ref _nextConnectAt, 0); } catch (Exception ex) { CloseApi(); Interlocked.Exchange(ref _nextConnectAt, Environment.TickCount64 + AutoRe… |
| 54 | if | 조건에 따라 분기합니다: if (!CanConnect) |
| 55 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 56 | try | 예외 처리 범위입니다: try |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ConnectLocked() |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.Exchange(ref _nextConnectAt, 0) |
| 61 | catch | 지정 예외를 처리합니다: catch (Exception ex) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CloseApi() |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.Exchange(ref _nextConnectAt, Environment.TickCount64 + AutoReconnectIntervalMs) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetPrimaryError(ex) |
| 69 | finally | 종료 정리 구간입니다: finally |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _commLock.Release() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Connect"]
 N0["L42 if"]
 M -->|포함| N0
 N1["L46 try"]
 M -->|포함| N1
 N2["L49 if"]
 N1 -->|포함| N2
 N3["L54 if"]
 N1 -->|포함| N3
 N4["L56 try"]
 N1 -->|포함| N4
 N5["L61 catch"]
 N4 -->|포함| N5
 N6["L69 finally"]
 N1 -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Disconnect` · L75–89

[Drilling.Common/Motion/XPS/CXpsComm.cs:75–89](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L75-L89)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Motion.CXpsComm.Disconnect(System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 77 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 78 | SuppressAutoReconnect | resolved · 동적 구현 선택 가능 | void Drilling.Common.Motion.CXpsComm.SuppressAutoReconnect() · Drilling.Common/Motion/XPS/CXpsComm.cs:34 |
| 79 | _commLock.WaitAsync(cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 79 | _commLock.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 82 | Task.Run(CloseApi, cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 82 | Task.Run | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Run(System.Action, System.Threading.CancellationToken) |
| 83 | SetPrimaryState | resolved | void Drilling.Common.Motion.CXpsComm.SetPrimaryState(Drilling.Common.Interface.EN_COMM_STATE) · Drilling.Common/Motion/XPS/CXpsComm.cs:617 |
| 87 | _commLock.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SuppressAutoReconnect() |
| 79 | await | 비동기 완료를 기다립니다: await _commLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _commLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _commLock.WaitAsync(cancellationToken) |
| 80 | try | 예외 처리 범위입니다: try |
| 82 | await | 비동기 완료를 기다립니다: await Task.Run(CloseApi, cancellationToken).ConfigureAwait(false) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(CloseApi, cancellationToken).ConfigureAwait(false) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(CloseApi, cancellationToken) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetPrimaryState(EN_COMM_STATE.Offline) |
| 85 | finally | 종료 정리 구간입니다: finally |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _commLock.Release() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Disconnect"]
 N0["L80 try"]
 M -->|포함| N0
 N1["L85 finally"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Execute` · L91–117

[Drilling.Common/Motion/XPS/CXpsComm.cs:91–117](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L91-L117)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<string> Drilling.Common.Motion.CXpsComm.Execute(string, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override, async |
| 반환/값 타입 | System.Threading.Tasks.Task<string> |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| function | string | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 93 | Volatile.Read | resolved | long System.Threading.Volatile.Read(ref readonly long) |
| 94 | IsPriorityStopCommand | resolved | bool Drilling.Common.Motion.CXpsComm.IsPriorityStopCommand(string) · Drilling.Common/Motion/XPS/CXpsComm.cs:659 |
| 96 | Interlocked.Increment | resolved | long System.Threading.Interlocked.Increment(ref long) |
| 97 | ExecutePriorityStop(function, cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<string> System.Threading.Tasks.Task<string>.ConfigureAwait(bool) |
| 97 | ExecutePriorityStop | resolved | System.Threading.Tasks.Task<string> Drilling.Common.Motion.CXpsComm.ExecutePriorityStop(string, System.Threading.CancellationToken) · Drilling.Common/Motion/XPS/CXpsComm.cs:458 |
| 101 | Connect(cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 101 | Connect | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task Drilling.Common.Motion.CXpsComm.Connect(System.Threading.CancellationToken) · Drilling.Common/Motion/XPS/CXpsComm.cs:39 |
| 103 | _commLock.WaitAsync(cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 103 | _commLock.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 107 | CreateErrorResponse | resolved | string Drilling.Common.Motion.CXpsComm.CreateErrorResponse(string) · Drilling.Common/Motion/XPS/CXpsComm.cs:594 |
| 109 | Task.Run( () => ExecuteLocked(function, observedStopGeneration, cancellationToken), cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<string> System.Threading.Tasks.Task<string>.ConfigureAwait(bool) |
| 109 | Task.Run | resolved | System.Threading.Tasks.Task<string> System.Threading.Tasks.Task.Run<string>(System.Func<string>, System.Threading.CancellationToken) |
| 110 | ExecuteLocked | resolved | string Drilling.Common.Motion.CXpsComm.ExecuteLocked(string, long, System.Threading.CancellationToken) · Drilling.Common/Motion/XPS/CXpsComm.cs:119 |
| 115 | _commLock.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Read(ref _priorityStopGeneration) |
| 93 | local-declaration | 지역 변수를 선언합니다: var observedStopGeneration = Volatile.Read(ref _priorityStopGeneration); |
| 93 | variable-initializer | 변수의 초기값을 지정합니다: observedStopGeneration = Volatile.Read(ref _priorityStopGeneration) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsPriorityStopCommand(function) |
| 94 | if | 조건에 따라 분기합니다: if (IsPriorityStopCommand(function)) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.Increment(ref _priorityStopGeneration) |
| 97 | await | 비동기 완료를 기다립니다: await ExecutePriorityStop(function, cancellationToken).ConfigureAwait(false) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecutePriorityStop(function, cancellationToken).ConfigureAwait(false) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecutePriorityStop(function, cancellationToken) |
| 97 | return | 호출자에게 값 또는 제어를 반환합니다: return await ExecutePriorityStop(function, cancellationToken).ConfigureAwait(false); |
| 100 | if | 조건에 따라 분기합니다: if (!IsOnline) |
| 101 | await | 비동기 완료를 기다립니다: await Connect(cancellationToken).ConfigureAwait(false) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Connect(cancellationToken).ConfigureAwait(false) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Connect(cancellationToken) |
| 103 | await | 비동기 완료를 기다립니다: await _commLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _commLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _commLock.WaitAsync(cancellationToken) |
| 104 | try | 예외 처리 범위입니다: try |
| 106 | if | 조건에 따라 분기합니다: if (_autoReconnectSuppressed &#124;&#124; !IsOnline) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateErrorResponse("XPS primary connection is offline.") |
| 107 | return | 호출자에게 값 또는 제어를 반환합니다: return CreateErrorResponse("XPS primary connection is offline."); |
| 109 | await | 비동기 완료를 기다립니다: await Task.Run( () => ExecuteLocked(function, observedStopGeneration, cancellationToken), cancellationToken).ConfigureAwait(false) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run( () => ExecuteLocked(function, observedStopGeneration, cancellationToken), cancellationToken).ConfigureAwait(false) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run( () => ExecuteLocked(function, observedStopGeneration, cancellationToken), cancellationToken) |
| 109 | return | 호출자에게 값 또는 제어를 반환합니다: return await Task.Run( () => ExecuteLocked(function, observedStopGeneration, cancellationToken), cancellationToken).ConfigureAwait(false); |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteLocked(function, observedStopGeneration, cancellationToken) |
| 113 | finally | 종료 정리 구간입니다: finally |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _commLock.Release() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Execute"]
 N0["L94 if"]
 M -->|포함| N0
 N1["L100 if"]
 M -->|포함| N1
 N2["L104 try"]
 M -->|포함| N2
 N3["L106 if"]
 N2 -->|포함| N3
 N4["L113 finally"]
 N2 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteLocked` · L119–166

[Drilling.Common/Motion/XPS/CXpsComm.cs:119–166](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L119-L166)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CXpsComm.ExecuteLocked(string, long, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| function | string | None | False /  |
| observedStopGeneration | long | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:110–110](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L110-L110) | ExecuteLocked | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 121 | Volatile.Read | resolved | long System.Threading.Volatile.Read(ref readonly long) |
| 122 | CreateErrorResponse | resolved | string Drilling.Common.Motion.CXpsComm.CreateErrorResponse(string) · Drilling.Common/Motion/XPS/CXpsComm.cs:594 |
| 124 | BeginCommandDiagnostic | resolved | long Drilling.Common.Motion.CXpsComm.BeginCommandDiagnostic(string) · Drilling.Common/Motion/XPS/CXpsComm.cs:489 |
| 127 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 136 | ValidateCommand | resolved | void ValidateCommand() · Drilling.Common/Motion/XPS/CXpsComm.cs:128 |
| 137 | function.EndsWith | resolved | bool string.EndsWith(string, System.StringComparison) |
| 138 | function.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 139 | function.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 142 | api.SetTimeout | unresolved | None |
| 147 | ExecuteXpsFunction | resolved | string Drilling.Common.Motion.CXpsComm.ExecuteXpsFunction(XPS, string, System.Threading.CancellationToken, System.Action?) · Drilling.Common/Motion/XPS/CXpsComm.cs:182 |
| 152 | api.SetTimeout | unresolved | None |
| 155 | CompletePrimaryCommand | resolved | void Drilling.Common.Motion.CXpsComm.CompletePrimaryCommand(long, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:502 |
| 164 | FailPrimaryCommand | resolved | string Drilling.Common.Motion.CXpsComm.FailPrimaryCommand(long, System.Exception) · Drilling.Common/Motion/XPS/CXpsComm.cs:517 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Read(ref _priorityStopGeneration) |
| 121 | if | 조건에 따라 분기합니다: if (observedStopGeneration != Volatile.Read(ref _priorityStopGeneration)) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateErrorResponse("XPS command invalidated by priority stop.") |
| 122 | return | 호출자에게 값 또는 제어를 반환합니다: return CreateErrorResponse("XPS command invalidated by priority stop."); |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BeginCommandDiagnostic(function) |
| 124 | local-declaration | 지역 변수를 선언합니다: var diagnosticSequence = BeginCommandDiagnostic(function); |
| 124 | variable-initializer | 변수의 초기값을 지정합니다: diagnosticSequence = BeginCommandDiagnostic(function) |
| 125 | try | 예외 처리 범위입니다: try |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("XPS primary connection is offline.") |
| 127 | local-declaration | 지역 변수를 선언합니다: var api = _api ?? throw new InvalidOperationException("XPS primary connection is offline."); |
| 127 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("XPS primary connection is offline.") |
| 127 | variable-initializer | 변수의 초기값을 지정합니다: api = _api ?? throw new InvalidOperationException("XPS primary connection is offline.") |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateCommand() |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: function.EndsWith(":HOME", StringComparison.OrdinalIgnoreCase) |
| 137 | local-declaration | 지역 변수를 선언합니다: var isMove = function.EndsWith(":HOME", StringComparison.OrdinalIgnoreCase) &#124;&#124; function.Contains(":MOVE_ABS:", StringComparison.OrdinalIgnoreCase) &#124;&#124; function.Contains(":MOVE_REL:", StringComparison.OrdinalIgnoreCase); |
| 137 | variable-initializer | 변수의 초기값을 지정합니다: isMove = function.EndsWith(":HOME", StringComparison.OrdinalIgnoreCase) &#124;&#124; function.Contains(":MOVE_ABS:", StringComparison.OrdinalIgnoreCase) &#124;&#124; function.Contains(":MOVE_REL:", StringComparison.OrdinalIgnoreCase) |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: function.Contains(":MOVE_ABS:", StringComparison.OrdinalIgnoreCase) |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: function.Contains(":MOVE_REL:", StringComparison.OrdinalIgnoreCase) |
| 140 | conditional-expression | 조건에 따라 결과식을 선택합니다: Option.TimeoutMs > 0 ? Option.TimeoutMs : 3000 |
| 140 | local-declaration | 지역 변수를 선언합니다: var commandTimeoutMs = Option.TimeoutMs > 0 ? Option.TimeoutMs : 3000; |
| 140 | variable-initializer | 변수의 초기값을 지정합니다: commandTimeoutMs = Option.TimeoutMs > 0 ? Option.TimeoutMs : 3000 |
| 141 | if | 조건에 따라 분기합니다: if (isMove) |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.SetTimeout(commandTimeoutMs, MoveReadTimeoutMs) |
| 144 | local-declaration | 지역 변수를 선언합니다: string response; |
| 145 | try | 예외 처리 범위입니다: try |
| 147 | assignment | 값을 대상에 대입합니다: response = ExecuteXpsFunction(api, function, cancellationToken, ValidateCommand) |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteXpsFunction(api, function, cancellationToken, ValidateCommand) |
| 149 | finally | 종료 정리 구간입니다: finally |
| 151 | if | 조건에 따라 분기합니다: if (isMove) |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.SetTimeout(commandTimeoutMs, commandTimeoutMs) |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CompletePrimaryCommand(diagnosticSequence, response) |
| 156 | return | 호출자에게 값 또는 제어를 반환합니다: return response; |
| 158 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) when (cancellationToken.IsCancellationRequested) |
| 160 | throw | 예외를 발생/전달합니다: throw; |
| 162 | catch | 지정 예외를 처리합니다: catch (Exception ex) |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FailPrimaryCommand(diagnosticSequence, ex) |
| 164 | return | 호출자에게 값 또는 제어를 반환합니다: return FailPrimaryCommand(diagnosticSequence, ex); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteLocked"]
 N0["L121 if"]
 M -->|포함| N0
 N1["L125 try"]
 M -->|포함| N1
 N2["L141 if"]
 N1 -->|포함| N2
 N3["L145 try"]
 N1 -->|포함| N3
 N4["L149 finally"]
 N3 -->|포함| N4
 N5["L151 if"]
 N4 -->|포함| N5
 N6["L158 catch"]
 N1 -->|포함| N6
 N7["L162 catch"]
 N1 -->|포함| N7
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ValidateCommand` · L128–134

[Drilling.Common/Motion/XPS/CXpsComm.cs:128–134](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L128-L134)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void ValidateCommand() |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:136–136](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L136-L136) | ValidateCommand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 130 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 131 | ThrowIfPriorityStopOccurred | resolved | void Drilling.Common.Motion.CXpsComm.ThrowIfPriorityStopOccurred(long) · Drilling.Common/Motion/XPS/CXpsComm.cs:600 |
| 133 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ThrowIfPriorityStopOccurred(observedStopGeneration) |
| 132 | if | 조건에 따라 분기합니다: if (_autoReconnectSuppressed) |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("XPS interface was disconnected.") |
| 133 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("XPS interface was disconnected."); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ValidateCommand"]
 N0["L132 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ConnectLocked` · L168–180

[Drilling.Common/Motion/XPS/CXpsComm.cs:168–180](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L168-L180)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CXpsComm.ConnectLocked() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L58-L58) | ConnectLocked | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 170 | CloseApi | resolved | void Drilling.Common.Motion.CXpsComm.CloseApi() · Drilling.Common/Motion/XPS/CXpsComm.cs:405 |
| 171 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 173 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 176 | new XPS | unresolved | None |
| 177 | _api.OpenInstrument | unresolved | None |
| 178 | CheckResult | candidate | OverloadResolutionFailure |
| 179 | SetPrimaryConnected | resolved | void Drilling.Common.Motion.CXpsComm.SetPrimaryConnected() · Drilling.Common/Motion/XPS/CXpsComm.cs:608 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CloseApi() |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(Option.RemoteAddress) |
| 171 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(Option.RemoteAddress) &#124;&#124; Option.Port <= 0) |
| 173 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("XPS endpoint is invalid.") |
| 173 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("XPS endpoint is invalid."); |
| 176 | assignment | 값을 대상에 대입합니다: _api = new XPS() |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new XPS() |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _api.OpenInstrument(Option.RemoteAddress, Option.Port, Option.TimeoutMs) |
| 177 | local-declaration | 지역 변수를 선언합니다: var result = _api.OpenInstrument(Option.RemoteAddress, Option.Port, Option.TimeoutMs); |
| 177 | variable-initializer | 변수의 초기값을 지정합니다: result = _api.OpenInstrument(Option.RemoteAddress, Option.Port, Option.TimeoutMs) |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(_api, result, "OpenInstrument") |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetPrimaryConnected() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ConnectLocked"]
 N0["L171 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteXpsFunction` · L182–197

[Drilling.Common/Motion/XPS/CXpsComm.cs:182–197](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L182-L197)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CXpsComm.ExecuteXpsFunction(XPS, string, System.Threading.CancellationToken, System.Action?) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| api | XPS | None | False /  |
| function | string | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |
| validateCommandGeneration | System.Action? | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:147–147](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L147-L147) | ExecuteXpsFunction | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:644–644](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L644-L644) | ExecuteXpsFunction | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 184 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 185 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |
| 186 | function.Split | resolved | string[] string.Split(char, System.StringSplitOptions) |
| 187 | tokens[0].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 189 | ExecuteRawCommand | resolved | string Drilling.Common.Motion.CXpsComm.ExecuteRawCommand(XPS, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:384 |
| 192 | tokens[1].ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 194 | ExecuteAxisFunction | resolved | string Drilling.Common.Motion.CXpsComm.ExecuteAxisFunction(XPS, System.Collections.Generic.IReadOnlyList<string>, System.Threading.CancellationToken, System.Action?) · Drilling.Common/Motion/XPS/CXpsComm.cs:199 |
| 195 | ExecuteIoFunction | resolved | string Drilling.Common.Motion.CXpsComm.ExecuteIoFunction(XPS, System.Collections.Generic.IReadOnlyList<string>) · Drilling.Common/Motion/XPS/CXpsComm.cs:357 |
| 196 | ExecuteRawCommand | resolved | string Drilling.Common.Motion.CXpsComm.ExecuteRawCommand(XPS, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:384 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke() |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: function.Split(':', StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries) |
| 186 | local-declaration | 지역 변수를 선언합니다: var tokens = function.Split(':', StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries); |
| 186 | variable-initializer | 변수의 초기값을 지정합니다: tokens = function.Split(':', StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries) |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[0].Equals("XPS", StringComparison.OrdinalIgnoreCase) |
| 187 | if | 조건에 따라 분기합니다: if (tokens.Length < 2 &#124;&#124; !tokens[0].Equals("XPS", StringComparison.OrdinalIgnoreCase)) |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteRawCommand(api, function) |
| 189 | return | 호출자에게 값 또는 제어를 반환합니다: return ExecuteRawCommand(api, function); |
| 192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[1].ToUpperInvariant() |
| 192 | return | 호출자에게 값 또는 제어를 반환합니다: return tokens[1].ToUpperInvariant() switch { "AXIS" => ExecuteAxisFunction(api, tokens, cancellationToken, validateCommandGeneration), "IO" => ExecuteIoFunction(api, tokens), _ => ExecuteRawCommand(api, function)}; |
| 192 | switch-expression | 값별 결과식을 선택합니다: tokens[1].ToUpperInvariant() switch { "AXIS" => ExecuteAxisFunction(api, tokens, cancellationToken, validateCommandGeneration), "IO" => ExecuteIoFunction(api, tokens), _ => ExecuteRawCommand(api, function)} |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxisFunction(api, tokens, cancellationToken, validateCommandGeneration) |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteIoFunction(api, tokens) |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteRawCommand(api, function) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteXpsFunction"]
 N0["L187 if"]
 M -->|포함| N0
 N1["L192 switch-expression"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteAxisFunction` · L199–318

[Drilling.Common/Motion/XPS/CXpsComm.cs:199–318](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L199-L318)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CXpsComm.ExecuteAxisFunction(XPS, System.Collections.Generic.IReadOnlyList<string>, System.Threading.CancellationToken, System.Action?) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| api | XPS | None | False /  |
| tokens | System.Collections.Generic.IReadOnlyList<string> | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |
| validateCommandGeneration | System.Action? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:194–194](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L194-L194) | ExecuteAxisFunction | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 203 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 209 | tokens[commandIndex].ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 210 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 211 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |
| 215 | IsNotInitializedStatus | resolved | bool Drilling.Common.Motion.CXpsComm.IsNotInitializedStatus(string) · Drilling.Common/Motion/XPS/CXpsComm.cs:791 |
| 215 | ReadGroupStatusText | resolved | string Drilling.Common.Motion.CXpsComm.ReadGroupStatusText(XPS, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:784 |
| 217 | CheckResult | candidate | OverloadResolutionFailure |
| 217 | api.GroupInitialize | unresolved | None |
| 218 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |
| 221 | CheckResult | candidate | OverloadResolutionFailure |
| 221 | api.GroupMotionEnable | unresolved | None |
| 224 | ReadGroupStatusText | resolved | string Drilling.Common.Motion.CXpsComm.ReadGroupStatusText(XPS, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:784 |
| 225 | IsNotInitializedStatus | resolved | bool Drilling.Common.Motion.CXpsComm.IsNotInitializedStatus(string) · Drilling.Common/Motion/XPS/CXpsComm.cs:791 |
| 225 | IsDisabledStatus | resolved | bool Drilling.Common.Motion.CXpsComm.IsDisabledStatus(string) · Drilling.Common/Motion/XPS/CXpsComm.cs:796 |
| 227 | CheckResult | candidate | OverloadResolutionFailure |
| 227 | api.GroupMotionDisable | unresolved | None |
| 232 | IsNotInitializedStatus | resolved | bool Drilling.Common.Motion.CXpsComm.IsNotInitializedStatus(string) · Drilling.Common/Motion/XPS/CXpsComm.cs:791 |
| 232 | ReadGroupStatusText | resolved | string Drilling.Common.Motion.CXpsComm.ReadGroupStatusText(XPS, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:784 |
| 234 | CheckResult | candidate | OverloadResolutionFailure |
| 234 | api.GroupInitialize | unresolved | None |
| 235 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |
| 238 | CheckResult | candidate | OverloadResolutionFailure |
| 238 | api.GroupHomeSearch | unresolved | None |
| 241 | CheckResult | candidate | OverloadResolutionFailure |
| 241 | api.GroupMoveAbsolute | unresolved | None |
| 241 | ReadDouble | resolved | double Drilling.Common.Motion.CXpsComm.ReadDouble(System.Collections.Generic.IReadOnlyList<string>, int, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:448 |
| 244 | CheckResult | candidate | OverloadResolutionFailure |
| 244 | api.GroupMoveRelative | unresolved | None |
| 244 | ReadDouble | resolved | double Drilling.Common.Motion.CXpsComm.ReadDouble(System.Collections.Generic.IReadOnlyList<string>, int, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:448 |
| 247 | CheckResult | candidate | OverloadResolutionFailure |
| 247 | api.PositionerSGammaVelocityAndAccelerationSet | unresolved | None |
| 247 | ReadPositiveDouble | resolved | double Drilling.Common.Motion.CXpsComm.ReadPositiveDouble(System.Collections.Generic.IReadOnlyList<string>, int, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:801 |
| 247 | ReadPositiveDouble | resolved | double Drilling.Common.Motion.CXpsComm.ReadPositiveDouble(System.Collections.Generic.IReadOnlyList<string>, int, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:801 |
| 250 | ReadDouble | resolved | double Drilling.Common.Motion.CXpsComm.ReadDouble(System.Collections.Generic.IReadOnlyList<string>, int, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:448 |
| 251 | ReadPositiveDouble | resolved | double Drilling.Common.Motion.CXpsComm.ReadPositiveDouble(System.Collections.Generic.IReadOnlyList<string>, int, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:801 |
| 252 | Math.Abs | resolved | double System.Math.Abs(double) |
| 254 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 259 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |
| 260 | DisableJogBacklashIfNeeded | resolved | void Drilling.Common.Motion.CXpsComm.DisableJogBacklashIfNeeded(XPS, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:732 |
| 261 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 262 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |
| 263 | IsGroupJogging | resolved | bool Drilling.Common.Motion.CXpsComm.IsGroupJogging(XPS, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:777 |
| 265 | CheckResult | candidate | OverloadResolutionFailure |
| 265 | api.GroupJogModeEnable | unresolved | None |
| 267 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 268 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |
| 269 | CheckResult | candidate | OverloadResolutionFailure |
| 269 | api.GroupJogParametersSet | unresolved | None |
| 270 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 271 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |
| 277 | StopJogAndDisable | resolved | void Drilling.Common.Motion.CXpsComm.StopJogAndDisable(XPS, string, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:671 |
| 281 | new AggregateException | resolved | System.AggregateException.AggregateException(string?, params System.Exception[]) |
| 289 | StopJogAndDisable | resolved | void Drilling.Common.Motion.CXpsComm.StopJogAndDisable(XPS, string, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:671 |
| 292 | CheckResult | candidate | OverloadResolutionFailure |
| 292 | api.GroupMoveAbort | unresolved | None |
| 293 | _jogBacklashRestore.ContainsKey | resolved | bool System.Collections.Concurrent.ConcurrentDictionary<string, byte>.ContainsKey(string) |
| 294 | StopJogAndDisable | resolved | void Drilling.Common.Motion.CXpsComm.StopJogAndDisable(XPS, string, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:671 |
| 297 | CheckResult | candidate | OverloadResolutionFailure |
| 297 | api.GroupInitialize | unresolved | None |
| 303 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 304 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |
| 307 | ReadAxisFeedback | resolved | string Drilling.Common.Motion.CXpsComm.ReadAxisFeedback(XPS, string, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:320 |
| 309 | ex.Message.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 311 | cancellationToken.WaitHandle.WaitOne | resolved · 동적 구현 선택 가능 | bool System.Threading.WaitHandle.WaitOne(int) |
| 312 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 316 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 201 | if | 조건에 따라 분기합니다: if (tokens.Count < 5) |
| 203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("XPS axis command is invalid.") |
| 203 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("XPS axis command is invalid."); |
| 206 | local-declaration | 지역 변수를 선언합니다: var axisName = tokens[3]; |
| 206 | variable-initializer | 변수의 초기값을 지정합니다: axisName = tokens[3] |
| 207 | conditional-expression | 조건에 따라 결과식을 선택합니다: tokens.Count >= 6 ? tokens[4] : axisName |
| 207 | local-declaration | 지역 변수를 선언합니다: var groupName = tokens.Count >= 6 ? tokens[4] : axisName; |
| 207 | variable-initializer | 변수의 초기값을 지정합니다: groupName = tokens.Count >= 6 ? tokens[4] : axisName |
| 208 | conditional-expression | 조건에 따라 결과식을 선택합니다: tokens.Count >= 6 ? 5 : 4 |
| 208 | local-declaration | 지역 변수를 선언합니다: var commandIndex = tokens.Count >= 6 ? 5 : 4; |
| 208 | variable-initializer | 변수의 초기값을 지정합니다: commandIndex = tokens.Count >= 6 ? 5 : 4 |
| 209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[commandIndex].ToUpperInvariant() |
| 209 | local-declaration | 지역 변수를 선언합니다: var command = tokens[commandIndex].ToUpperInvariant(); |
| 209 | variable-initializer | 변수의 초기값을 지정합니다: command = tokens[commandIndex].ToUpperInvariant() |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke() |
| 212 | switch | 값에 따라 분기합니다: switch (command) |
| 214 | case | 분기값/패턴의 구간입니다: case "SERVO_ON": |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsNotInitializedStatus(ReadGroupStatusText(api, groupName)) |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadGroupStatusText(api, groupName) |
| 215 | if | 조건에 따라 분기합니다: if (IsNotInitializedStatus(ReadGroupStatusText(api, groupName))) |
| 217 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupInitialize(groupName, out var servoOnInitError), servoOnInitError) |
| 217 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupInitialize(groupName, out var servoOnInitError) |
| 218 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke() |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupMotionEnable(groupName, out var servoOnError), servoOnError) |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupMotionEnable(groupName, out var servoOnError) |
| 222 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{axisName}:SERVO_ON"; |
| 223 | case | 분기값/패턴의 구간입니다: case "SERVO_OFF": |
| 224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadGroupStatusText(api, groupName) |
| 224 | local-declaration | 지역 변수를 선언합니다: var servoOffStatusText = ReadGroupStatusText(api, groupName); |
| 224 | variable-initializer | 변수의 초기값을 지정합니다: servoOffStatusText = ReadGroupStatusText(api, groupName) |
| 225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsNotInitializedStatus(servoOffStatusText) |
| 225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsDisabledStatus(servoOffStatusText) |
| 225 | if | 조건에 따라 분기합니다: if (!IsNotInitializedStatus(servoOffStatusText) && !IsDisabledStatus(servoOffStatusText)) |
| 227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupMotionDisable(groupName, out var servoOffError), servoOffError) |
| 227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupMotionDisable(groupName, out var servoOffError) |
| 230 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{axisName}:SERVO_OFF"; |
| 231 | case | 분기값/패턴의 구간입니다: case "HOME": |
| 232 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsNotInitializedStatus(ReadGroupStatusText(api, groupName)) |
| 232 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadGroupStatusText(api, groupName) |
| 232 | if | 조건에 따라 분기합니다: if (IsNotInitializedStatus(ReadGroupStatusText(api, groupName))) |
| 234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupInitialize(groupName, out var initializeError), initializeError) |
| 234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupInitialize(groupName, out var initializeError) |
| 235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke() |
| 238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupHomeSearch(groupName, out var homeError), homeError) |
| 238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupHomeSearch(groupName, out var homeError) |
| 239 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{axisName}:HOME"; |
| 240 | case | 분기값/패턴의 구간입니다: case "MOVE_ABS": |
| 241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupMoveAbsolute(groupName, [ReadDouble(tokens, commandIndex + 1, "MOVE_ABS")], 1, out var moveAbsError), moveAbsError) |
| 241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupMoveAbsolute(groupName, [ReadDouble(tokens, commandIndex + 1, "MOVE_ABS")], 1, out var moveAbsError) |
| 241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(tokens, commandIndex + 1, "MOVE_ABS") |
| 242 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{axisName}:MOVE_ABS"; |
| 243 | case | 분기값/패턴의 구간입니다: case "MOVE_REL": |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupMoveRelative(groupName, [ReadDouble(tokens, commandIndex + 1, "MOVE_REL")], 1, out var moveRelError), moveRelError) |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupMoveRelative(groupName, [ReadDouble(tokens, commandIndex + 1, "MOVE_REL")], 1, out var moveRelError) |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(tokens, commandIndex + 1, "MOVE_REL") |
| 245 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{axisName}:MOVE_REL"; |
| 246 | case | 분기값/패턴의 구간입니다: case "SET_PROFILE": |
| 247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.PositionerSGammaVelocityAndAccelerationSet(axisName, ReadPositiveDouble(tokens, commandIndex + 1, "SET_PROFILE VELOCITY"), ReadPositiveDouble(tokens, commandIndex + 2, "SET_PROFILE ACCELERATION"), ou… |
| 247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.PositionerSGammaVelocityAndAccelerationSet(axisName, ReadPositiveDouble(tokens, commandIndex + 1, "SET_PROFILE VELOCITY"), ReadPositiveDouble(tokens, commandIndex + 2, "SET_PROFILE ACCELERATION"), out var profileErro… |
| 247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadPositiveDouble(tokens, commandIndex + 1, "SET_PROFILE VELOCITY") |
| 247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadPositiveDouble(tokens, commandIndex + 2, "SET_PROFILE ACCELERATION") |
| 248 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{axisName}:SET_PROFILE"; |
| 249 | case | 분기값/패턴의 구간입니다: case "JOG": |
| 250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(tokens, commandIndex + 1, "JOG VELOCITY") |
| 250 | local-declaration | 지역 변수를 선언합니다: var jogVelocity = ReadDouble(tokens, commandIndex + 1, "JOG VELOCITY"); |
| 250 | variable-initializer | 변수의 초기값을 지정합니다: jogVelocity = ReadDouble(tokens, commandIndex + 1, "JOG VELOCITY") |
| 251 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadPositiveDouble(tokens, commandIndex + 2, "JOG ACCELERATION") |
| 251 | local-declaration | 지역 변수를 선언합니다: var jogAcceleration = ReadPositiveDouble(tokens, commandIndex + 2, "JOG ACCELERATION"); |
| 251 | variable-initializer | 변수의 초기값을 지정합니다: jogAcceleration = ReadPositiveDouble(tokens, commandIndex + 2, "JOG ACCELERATION") |
| 252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(jogVelocity) |
| 252 | if | 조건에 따라 분기합니다: if (Math.Abs(jogVelocity) <= double.Epsilon) |
| 254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("XPS JOG velocity must not be zero.") |
| 254 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("XPS JOG velocity must not be zero."); |
| 257 | try | 예외 처리 범위입니다: try |
| 259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke() |
| 260 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisableJogBacklashIfNeeded(api, axisName) |
| 261 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 262 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke() |
| 263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsGroupJogging(api, groupName) |
| 263 | if | 조건에 따라 분기합니다: if (!IsGroupJogging(api, groupName)) |
| 265 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupJogModeEnable(groupName, out var jogEnableError), jogEnableError) |
| 265 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupJogModeEnable(groupName, out var jogEnableError) |
| 267 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke() |
| 269 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupJogParametersSet(groupName, [jogVelocity], [jogAcceleration], 1, out var jogSetError), jogSetError) |
| 269 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupJogParametersSet(groupName, [jogVelocity], [jogAcceleration], 1, out var jogSetError) |
| 270 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke() |
| 273 | catch | 지정 예외를 처리합니다: catch (Exception jogException) |
| 275 | try | 예외 처리 범위입니다: try |
| 277 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StopJogAndDisable(api, groupName, axisName) |
| 279 | catch | 지정 예외를 처리합니다: catch (Exception cleanupException) |
| 281 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new AggregateException("XPS jog start and cleanup both failed.", jogException, cleanupException) |
| 281 | throw | 예외를 발생/전달합니다: throw new AggregateException("XPS jog start and cleanup both failed.", jogException, cleanupException); |
| 284 | throw | 예외를 발생/전달합니다: throw; |
| 287 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{axisName}:JOG"; |
| 288 | case | 분기값/패턴의 구간입니다: case "JOG_STOP": |
| 289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StopJogAndDisable(api, groupName, axisName) |
| 290 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{axisName}:JOG_STOP"; |
| 291 | case | 분기값/패턴의 구간입니다: case "STOP": |
| 292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupMoveAbort(groupName, out var stopError), stopError) |
| 292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupMoveAbort(groupName, out var stopError) |
| 293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _jogBacklashRestore.ContainsKey(axisName) |
| 293 | if | 조건에 따라 분기합니다: if (_jogBacklashRestore.ContainsKey(axisName)) |
| 294 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StopJogAndDisable(api, groupName, axisName) |
| 295 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{axisName}:STOP"; |
| 296 | case | 분기값/패턴의 구간입니다: case "RESET_ALARM": |
| 297 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupInitialize(groupName, out var resetError), resetError) |
| 297 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupInitialize(groupName, out var resetError) |
| 298 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{axisName}:RESET_ALARM"; |
| 299 | case | 분기값/패턴의 구간입니다: case "READ": |
| 301 | variable-initializer | 변수의 초기값을 지정합니다: attempt = 0 |
| 301 | for | 초기화·조건·증감이 있는 반복입니다: for (var attempt = 0; ; attempt++) |
| 303 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 304 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke() |
| 305 | try | 예외 처리 범위입니다: try |
| 307 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadAxisFeedback(api, axisName, groupName) |
| 307 | return | 호출자에게 값 또는 제어를 반환합니다: return ReadAxisFeedback(api, axisName, groupName); |
| 309 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ex.Message.Contains("Busy socket", StringComparison.OrdinalIgnoreCase) |
| 309 | catch | 지정 예외를 처리합니다: catch (Exception ex) when (attempt < 10 && ex.Message.Contains("Busy socket", StringComparison.OrdinalIgnoreCase)) |
| 311 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.WaitHandle.WaitOne(50 + attempt * 25) |
| 311 | if | 조건에 따라 분기합니다: if (cancellationToken.WaitHandle.WaitOne(50 + attempt * 25)) |
| 312 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 315 | case | 분기값/패턴의 구간입니다: default: |
| 316 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"XPS axis command is unknown: {command}") |
| 316 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"XPS axis command is unknown: {command}"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteAxisFunction"]
 N0["L201 if"]
 M -->|포함| N0
 N1["L212 switch"]
 M -->|포함| N1
 N2["L215 if"]
 N1 -->|포함| N2
 N3["L225 if"]
 N1 -->|포함| N3
 N4["L232 if"]
 N1 -->|포함| N4
 N5["L252 if"]
 N1 -->|포함| N5
 N6["L257 try"]
 N1 -->|포함| N6
 N7["L263 if"]
 N6 -->|포함| N7
 N8["L273 catch"]
 N6 -->|포함| N8
 N9["L275 try"]
 N8 -->|포함| N9
 N10["L279 catch"]
 N9 -->|포함| N10
 N11["L293 if"]
 N1 -->|포함| N11
 N12["L301 for"]
 N1 -->|포함| N12
 N13["L305 try"]
 N12 -->|포함| N13
 N14["L309 catch"]
 N13 -->|포함| N14
 N15["L311 if"]
 N14 -->|포함| N15
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadAxisFeedback` · L320–355

[Drilling.Common/Motion/XPS/CXpsComm.cs:320–355](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L320-L355)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CXpsComm.ReadAxisFeedback(XPS, string, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| api | XPS | None | False /  |
| axisName | string | None | False /  |
| groupName | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:307–307](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L307-L307) | ReadAxisFeedback | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 322 | CheckResult | candidate | OverloadResolutionFailure |
| 322 | api.GroupPositionCurrentGet | unresolved | None |
| 323 | ReadRequiredFirst | candidate | OverloadResolutionFailure |
| 324 | CheckResult | candidate | OverloadResolutionFailure |
| 324 | api.GroupStatusGet | unresolved | None |
| 325 | CheckResult | candidate | OverloadResolutionFailure |
| 325 | api.GroupStatusStringGet | unresolved | None |
| 326 | CheckResult | candidate | OverloadResolutionFailure |
| 326 | api.GroupMotionStatusGet | unresolved | None |
| 329 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 332 | CheckResult | candidate | OverloadResolutionFailure |
| 332 | api.PositionerHardwareStatusGet | unresolved | None |
| 333 | CheckResult | candidate | OverloadResolutionFailure |
| 333 | api.GroupVelocityCurrentGet | unresolved | None |
| 334 | ReadRequiredFirst | candidate | OverloadResolutionFailure |
| 335 | CheckResult | candidate | OverloadResolutionFailure |
| 335 | api.GroupAccelerationCurrentGet | unresolved | None |
| 336 | ReadRequiredFirst | candidate | OverloadResolutionFailure |
| 337 | string.Join | candidate | OverloadResolutionFailure |
| 343 | positionValue.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 345 | SanitizeResponseText | candidate | OverloadResolutionFailure |
| 347 | motionStatus[0].ToString | unresolved | None |
| 349 | hardwareStatus.ToString | unresolved | None |
| 351 | velocity.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 353 | acceleration.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 322 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupPositionCurrentGet(groupName, out var position, 1, out var readError), readError) |
| 322 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupPositionCurrentGet(groupName, out var position, 1, out var readError) |
| 323 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadRequiredFirst(position, "position") |
| 323 | local-declaration | 지역 변수를 선언합니다: var positionValue = ReadRequiredFirst(position, "position"); |
| 323 | variable-initializer | 변수의 초기값을 지정합니다: positionValue = ReadRequiredFirst(position, "position") |
| 324 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupStatusGet(groupName, out var groupStatus, out var groupStatusError), groupStatusError) |
| 324 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupStatusGet(groupName, out var groupStatus, out var groupStatusError) |
| 325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupStatusStringGet(groupStatus, out var groupStatusText, out var groupStatusTextError), groupStatusTextError) |
| 325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupStatusStringGet(groupStatus, out var groupStatusText, out var groupStatusTextError) |
| 326 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupMotionStatusGet(groupName, out var motionStatus, 1, out var motionStatusError), motionStatusError) |
| 326 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupMotionStatusGet(groupName, out var motionStatus, 1, out var motionStatusError) |
| 327 | if | 조건에 따라 분기합니다: if (motionStatus.Length == 0) |
| 329 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("XPS motion status response is empty.") |
| 329 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("XPS motion status response is empty."); |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.PositionerHardwareStatusGet(axisName, out var hardwareStatus, out var hardwareStatusError), hardwareStatusError) |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.PositionerHardwareStatusGet(axisName, out var hardwareStatus, out var hardwareStatusError) |
| 333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupVelocityCurrentGet(groupName, out var currentVelocity, 1, out var velocityError), velocityError) |
| 333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupVelocityCurrentGet(groupName, out var currentVelocity, 1, out var velocityError) |
| 334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadRequiredFirst(currentVelocity, "velocity") |
| 334 | local-declaration | 지역 변수를 선언합니다: var velocity = ReadRequiredFirst(currentVelocity, "velocity"); |
| 334 | variable-initializer | 변수의 초기값을 지정합니다: velocity = ReadRequiredFirst(currentVelocity, "velocity") |
| 335 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupAccelerationCurrentGet(groupName, out var currentAcceleration, 1, out var accelerationError), accelerationError) |
| 335 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupAccelerationCurrentGet(groupName, out var currentAcceleration, 1, out var accelerationError) |
| 336 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadRequiredFirst(currentAcceleration, "acceleration") |
| 336 | local-declaration | 지역 변수를 선언합니다: var acceleration = ReadRequiredFirst(currentAcceleration, "acceleration"); |
| 336 | variable-initializer | 변수의 초기값을 지정합니다: acceleration = ReadRequiredFirst(currentAcceleration, "acceleration") |
| 337 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join( ":", "OK", "AXIS", axisName, "FPOS", positionValue.ToString("F6", CultureInfo.InvariantCulture), "GROUP_STATUS_TEXT", SanitizeResponseText(groupStatusText), "MOTION_STATUS", motionStatus[0].ToString(CultureI… |
| 337 | return | 호출자에게 값 또는 제어를 반환합니다: return string.Join( ":", "OK", "AXIS", axisName, "FPOS", positionValue.ToString("F6", CultureInfo.InvariantCulture), "GROUP_STATUS_TEXT", SanitizeResponseText(groupStatusText), "MOTION_STATUS", motionStatus[0].ToString(CultureInfo |
| 343 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: positionValue.ToString("F6", CultureInfo.InvariantCulture) |
| 345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SanitizeResponseText(groupStatusText) |
| 347 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: motionStatus[0].ToString(CultureInfo.InvariantCulture) |
| 349 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: hardwareStatus.ToString(CultureInfo.InvariantCulture) |
| 351 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: velocity.ToString("F6", CultureInfo.InvariantCulture) |
| 353 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: acceleration.ToString("F6", CultureInfo.InvariantCulture) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadAxisFeedback"]
 N0["L327 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteIoFunction` · L357–382

[Drilling.Common/Motion/XPS/CXpsComm.cs:357–382](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L357-L382)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CXpsComm.ExecuteIoFunction(XPS, System.Collections.Generic.IReadOnlyList<string>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| api | XPS | None | False /  |
| tokens | System.Collections.Generic.IReadOnlyList<string> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:195–195](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L195-L195) | ExecuteIoFunction | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 361 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 364 | tokens[2].Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 364 | tokens[2].Trim | resolved | string string.Trim() |
| 365 | ParseDigitalIoAddress | resolved | (string GpioName, int BitNo) Drilling.Common.Motion.CXpsComm.ParseDigitalIoAddress(string) · Drilling.Common/Motion/XPS/CXpsComm.cs:822 |
| 366 | tokens[3].ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 370 | CheckResult | candidate | OverloadResolutionFailure |
| 370 | api.GPIODigitalGet | unresolved | None |
| 376 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 380 | CheckResult | candidate | OverloadResolutionFailure |
| 380 | api.GPIODigitalSet | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 359 | if | 조건에 따라 분기합니다: if (tokens.Count < 4) |
| 361 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("XPS IO command is invalid.") |
| 361 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("XPS IO command is invalid."); |
| 364 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[2].Trim().ToUpperInvariant() |
| 364 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[2].Trim() |
| 364 | local-declaration | 지역 변수를 선언합니다: var address = tokens[2].Trim().ToUpperInvariant(); |
| 364 | variable-initializer | 변수의 초기값을 지정합니다: address = tokens[2].Trim().ToUpperInvariant() |
| 365 | assignment | 값을 대상에 대입합니다: var(gpioName, bitNo) = ParseDigitalIoAddress(address) |
| 365 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ParseDigitalIoAddress(address) |
| 366 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[3].ToUpperInvariant() |
| 366 | local-declaration | 지역 변수를 선언합니다: var command = tokens[3].ToUpperInvariant(); |
| 366 | variable-initializer | 변수의 초기값을 지정합니다: command = tokens[3].ToUpperInvariant() |
| 367 | local-declaration | 지역 변수를 선언합니다: var mask = checked((ushort)(1 << bitNo)); |
| 367 | variable-initializer | 변수의 초기값을 지정합니다: mask = checked((ushort)(1 << bitNo)) |
| 368 | if | 조건에 따라 분기합니다: if (command == "READ") |
| 370 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GPIODigitalGet(gpioName, out var value, out var readError), readError) |
| 370 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GPIODigitalGet(gpioName, out var value, out var readError) |
| 371 | conditional-expression | 조건에 따라 결과식을 선택합니다: (value & mask) != 0 ? "ON" : "OFF" |
| 371 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:IO:{address}:{((value & mask) != 0 ? "ON" : "OFF")}"; |
| 374 | if | 조건에 따라 분기합니다: if (command is not ("ON" or "OFF")) |
| 376 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"XPS IO command is unknown: {command}") |
| 376 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"XPS IO command is unknown: {command}"); |
| 379 | conditional-expression | 조건에 따라 결과식을 선택합니다: command == "ON" ? mask : (ushort)0 |
| 379 | local-declaration | 지역 변수를 선언합니다: var output = command == "ON" ? mask : (ushort)0; |
| 379 | variable-initializer | 변수의 초기값을 지정합니다: output = command == "ON" ? mask : (ushort)0 |
| 380 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GPIODigitalSet(gpioName, mask, output, out var writeError), writeError) |
| 380 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GPIODigitalSet(gpioName, mask, output, out var writeError) |
| 381 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:IO:{address}:{command}"; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteIoFunction"]
 N0["L359 if"]
 M -->|포함| N0
 N1["L368 if"]
 M -->|포함| N1
 N2["L374 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteRawCommand` · L384–403

[Drilling.Common/Motion/XPS/CXpsComm.cs:384–403](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L384-L403)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CXpsComm.ExecuteRawCommand(XPS, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| api | XPS | None | False /  |
| function | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:189–189](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L189-L189) | ExecuteRawCommand | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:196–196](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L196-L196) | ExecuteRawCommand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 386 | function.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 386 | function.Trim | resolved | string string.Trim() |
| 388 | ExecuteStatus | resolved | string ExecuteStatus(XPS) · Drilling.Common/Motion/XPS/CXpsComm.cs:391 |
| 389 | ExecuteSockets | resolved | string ExecuteSockets(XPS) · Drilling.Common/Motion/XPS/CXpsComm.cs:398 |
| 390 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 386 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: function.Trim().ToUpperInvariant() |
| 386 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: function.Trim() |
| 386 | return | 호출자에게 값 또는 제어를 반환합니다: return function.Trim().ToUpperInvariant() switch { "STATUS" => ExecuteStatus(api), "SOCKETS" => ExecuteSockets(api), _ => throw new InvalidOperationException($"XPS raw command is not supported yet: {function}")}; |
| 386 | switch-expression | 값별 결과식을 선택합니다: function.Trim().ToUpperInvariant() switch { "STATUS" => ExecuteStatus(api), "SOCKETS" => ExecuteSockets(api), _ => throw new InvalidOperationException($"XPS raw command is not supported yet: {function}")} |
| 388 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteStatus(api) |
| 389 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteSockets(api) |
| 390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"XPS raw command is not supported yet: {function}") |
| 390 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"XPS raw command is not supported yet: {function}") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteRawCommand"]
 N0["L386 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ExecuteStatus` · L391–396

[Drilling.Common/Motion/XPS/CXpsComm.cs:391–396](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L391-L396)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string ExecuteStatus(XPS) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| xps | XPS | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:388–388](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L388-L388) | ExecuteStatus | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 393 | CheckResult | candidate | OverloadResolutionFailure |
| 393 | xps.ControllerStatusGet | unresolved | None |
| 394 | CheckResult | candidate | OverloadResolutionFailure |
| 394 | xps.ControllerStatusStringGet | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 393 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(xps, xps.ControllerStatusGet(out var status, out var statusError), statusError) |
| 393 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: xps.ControllerStatusGet(out var status, out var statusError) |
| 394 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(xps, xps.ControllerStatusStringGet(status, out var statusText, out var statusTextError), statusTextError) |
| 394 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: xps.ControllerStatusStringGet(status, out var statusText, out var statusTextError) |
| 395 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:STATUS:{status}:{statusText}"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ExecuteSockets` · L398–402

[Drilling.Common/Motion/XPS/CXpsComm.cs:398–402](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L398-L402)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string ExecuteSockets(XPS) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| xps | XPS | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:389–389](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L389-L389) | ExecuteSockets | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 400 | CheckResult | candidate | OverloadResolutionFailure |
| 400 | xps.SocketsStatusGet | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 400 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(xps, xps.SocketsStatusGet(out var result, out var socketError), socketError) |
| 400 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: xps.SocketsStatusGet(out var result, out var socketError) |
| 401 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:SOCKETS:{result}"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CloseApi` · L405–424

[Drilling.Common/Motion/XPS/CXpsComm.cs:405–424](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L405-L424)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CXpsComm.CloseApi() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L63-L63) | CloseApi | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:170–170](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L170-L170) | CloseApi | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 414 | _api.CloseInstrument | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 407 | if | 조건에 따라 분기합니다: if (_api is null) |
| 409 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 412 | try | 예외 처리 범위입니다: try |
| 414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _api.CloseInstrument() |
| 416 | catch | 지정 예외를 처리합니다: catch  |
| 420 | finally | 종료 정리 구간입니다: finally |
| 422 | assignment | 값을 대상에 대입합니다: _api = null |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CloseApi"]
 N0["L407 if"]
 M -->|포함| N0
 N1["L412 try"]
 M -->|포함| N1
 N2["L416 catch"]
 N1 -->|포함| N2
 N3["L420 finally"]
 N1 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CheckResult` · L426–446

[Drilling.Common/Motion/XPS/CXpsComm.cs:426–446](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L426-L446)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CXpsComm.CheckResult(XPS, int, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| api | XPS | None | False /  |
| result | int | None | False /  |
| detail | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 434 | int.TryParse | resolved | bool int.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out int) |
| 434 | .Trim | resolved | string string.Trim() |
| 437 | api.ErrorStringGet | unresolved | None |
| 444 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 445 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 428 | if | 조건에 따라 분기합니다: if (result == 0) |
| 430 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 433 | local-declaration | 지역 변수를 선언합니다: var error = ""; |
| 433 | variable-initializer | 변수의 초기값을 지정합니다: error = "" |
| 434 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(detail?.Trim(), NumberStyles.Integer, CultureInfo.InvariantCulture, out var controllerCode) |
| 434 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Trim() |
| 434 | conditional-expression | 조건에 따라 결과식을 선택합니다: int.TryParse(detail?.Trim(), NumberStyles.Integer, CultureInfo.InvariantCulture, out var controllerCode) ? controllerCode : result |
| 434 | local-declaration | 지역 변수를 선언합니다: var errorCode = int.TryParse(detail?.Trim(), NumberStyles.Integer, CultureInfo.InvariantCulture, out var controllerCode) ? controllerCode : result; |
| 434 | variable-initializer | 변수의 초기값을 지정합니다: errorCode = int.TryParse(detail?.Trim(), NumberStyles.Integer, CultureInfo.InvariantCulture, out var controllerCode) ? controllerCode : result |
| 435 | try | 예외 처리 범위입니다: try |
| 437 | assignment | 값을 대상에 대입합니다: _ = api.ErrorStringGet(errorCode, out error, out _) |
| 437 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.ErrorStringGet(errorCode, out error, out _) |
| 439 | catch | 지정 예외를 처리합니다: catch  |
| 441 | assignment | 값을 대상에 대입합니다: error = "" |
| 444 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(error) |
| 444 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(error) ? detail : error |
| 444 | local-declaration | 지역 변수를 선언합니다: var message = string.IsNullOrWhiteSpace(error) ? detail : error; |
| 444 | variable-initializer | 변수의 초기값을 지정합니다: message = string.IsNullOrWhiteSpace(error) ? detail : error |
| 445 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"XPS command failed. Code={result}, Detail={message}") |
| 445 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"XPS command failed. Code={result}, Detail={message}"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CheckResult"]
 N0["L428 if"]
 M -->|포함| N0
 N1["L435 try"]
 M -->|포함| N1
 N2["L439 catch"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadDouble` · L448–456

[Drilling.Common/Motion/XPS/CXpsComm.cs:448–456](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L448-L456)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CXpsComm.ReadDouble(System.Collections.Generic.IReadOnlyList<string>, int, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| tokens | System.Collections.Generic.IReadOnlyList<string> | None | False /  |
| index | int | None | False /  |
| command | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:241–241](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L241-L241) | ReadDouble | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:244–244](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L244-L244) | ReadDouble | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:250–250](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L250-L250) | ReadDouble | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:803–803](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L803-L803) | ReadDouble | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 450 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 450 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 452 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 450 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(tokens[index], NumberStyles.Float, CultureInfo.InvariantCulture, out var result) |
| 450 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(result) |
| 450 | if | 조건에 따라 분기합니다: if (tokens.Count <= index &#124;&#124; !double.TryParse(tokens[index], NumberStyles.Float, CultureInfo.InvariantCulture, out var result) &#124;&#124; !double.IsFinite(result)) |
| 452 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"XPS {command} parameter must be finite.") |
| 452 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"XPS {command} parameter must be finite."); |
| 455 | return | 호출자에게 값 또는 제어를 반환합니다: return result; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadDouble"]
 N0["L450 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecutePriorityStop` · L458–487

[Drilling.Common/Motion/XPS/CXpsComm.cs:458–487](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L458-L487)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<string> Drilling.Common.Motion.CXpsComm.ExecutePriorityStop(string, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task<string> |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| function | string | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:97–97](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L97-L97) | ExecutePriorityStop | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 460 | BeginCommandDiagnostic | resolved | long Drilling.Common.Motion.CXpsComm.BeginCommandDiagnostic(string) · Drilling.Common/Motion/XPS/CXpsComm.cs:489 |
| 473 | Task.Factory.StartNew | resolved | System.Threading.Tasks.Task<string> System.Threading.Tasks.TaskFactory.StartNew<string>(System.Func<string>, System.Threading.CancellationToken, System.Threading.Tasks.TaskCreationOptions, System.Threading.Tasks.TaskScheduler) |
| 474 | stopTask.ContinueWith | resolved | System.Threading.Tasks.Task<System.AggregateException?> System.Threading.Tasks.Task<string>.ContinueWith<System.AggregateException?>(System.Func<System.Threading.Tasks.Task<string>, System.AggregateException?>, System.Threading.CancellationToken, System.Threading.Tasks.TaskContinuationOptions, System.Threading.Tasks.TaskScheduler) |
| 475 | stopTask.WaitAsync | resolved | System.Threading.Tasks.Task<string> System.Threading.Tasks.Task<string>.WaitAsync(System.Threading.CancellationToken) |
| 476 | CompletePriorityStop | resolved | void Drilling.Common.Motion.CXpsComm.CompletePriorityStop(long, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:558 |
| 481 | FailPriorityStop | resolved | string Drilling.Common.Motion.CXpsComm.FailPriorityStop(long, System.Exception) · Drilling.Common/Motion/XPS/CXpsComm.cs:572 |
| 481 | new TimeoutException | resolved | System.TimeoutException.TimeoutException(string?, System.Exception?) |
| 485 | FailPriorityStop | resolved | string Drilling.Common.Motion.CXpsComm.FailPriorityStop(long, System.Exception) · Drilling.Common/Motion/XPS/CXpsComm.cs:572 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 460 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BeginCommandDiagnostic(function) |
| 460 | local-declaration | 지역 변수를 선언합니다: var diagnosticSequence = BeginCommandDiagnostic(function); |
| 460 | variable-initializer | 변수의 초기값을 지정합니다: diagnosticSequence = BeginCommandDiagnostic(function) |
| 471 | try | 예외 처리 범위입니다: try |
| 473 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Factory.StartNew(SelectValue, CancellationToken.None, TaskCreationOptions.LongRunning &#124; TaskCreationOptions.DenyChildAttach, TaskScheduler.Default) |
| 473 | local-declaration | 지역 변수를 선언합니다: var stopTask = Task.Factory.StartNew(SelectValue, CancellationToken.None, TaskCreationOptions.LongRunning &#124; TaskCreationOptions.DenyChildAttach, TaskScheduler.Default); |
| 473 | variable-initializer | 변수의 초기값을 지정합니다: stopTask = Task.Factory.StartNew(SelectValue, CancellationToken.None, TaskCreationOptions.LongRunning &#124; TaskCreationOptions.DenyChildAttach, TaskScheduler.Default) |
| 474 | assignment | 값을 대상에 대입합니다: _ = stopTask.ContinueWith(SelectAggregateexception, CancellationToken.None, TaskContinuationOptions.OnlyOnFaulted &#124; TaskContinuationOptions.ExecuteSynchronously, TaskScheduler.Default) |
| 474 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stopTask.ContinueWith(SelectAggregateexception, CancellationToken.None, TaskContinuationOptions.OnlyOnFaulted &#124; TaskContinuationOptions.ExecuteSynchronously, TaskScheduler.Default) |
| 475 | await | 비동기 완료를 기다립니다: await stopTask.WaitAsync(cancellationToken) |
| 475 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stopTask.WaitAsync(cancellationToken) |
| 475 | local-declaration | 지역 변수를 선언합니다: var response = await stopTask.WaitAsync(cancellationToken); |
| 475 | variable-initializer | 변수의 초기값을 지정합니다: response = await stopTask.WaitAsync(cancellationToken) |
| 476 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CompletePriorityStop(diagnosticSequence, response) |
| 477 | return | 호출자에게 값 또는 제어를 반환합니다: return response; |
| 479 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException exception) when (cancellationToken.IsCancellationRequested) |
| 481 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FailPriorityStop(diagnosticSequence, new TimeoutException($"XPS priority stop timed out after {(Option.TimeoutMs > 0 ? Option.TimeoutMs : 5000)} ms.", exception)) |
| 481 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TimeoutException($"XPS priority stop timed out after {(Option.TimeoutMs > 0 ? Option.TimeoutMs : 5000)} ms.", exception) |
| 481 | conditional-expression | 조건에 따라 결과식을 선택합니다: Option.TimeoutMs > 0 ? Option.TimeoutMs : 5000 |
| 481 | return | 호출자에게 값 또는 제어를 반환합니다: return FailPriorityStop(diagnosticSequence, new TimeoutException($"XPS priority stop timed out after {(Option.TimeoutMs > 0 ? Option.TimeoutMs : 5000)} ms.", exception)); |
| 483 | catch | 지정 예외를 처리합니다: catch (Exception ex) |
| 485 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FailPriorityStop(diagnosticSequence, ex) |
| 485 | return | 호출자에게 값 또는 제어를 반환합니다: return FailPriorityStop(diagnosticSequence, ex); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecutePriorityStop"]
 N0["L471 try"]
 M -->|포함| N0
 N1["L479 catch"]
 N0 -->|포함| N1
 N2["L483 catch"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectValue` · L461–464

[Drilling.Common/Motion/XPS/CXpsComm.cs:461–464](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L461-L464)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectValue() |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 463 | ExecutePriorityStopCore | resolved | string Drilling.Common.Motion.CXpsComm.ExecutePriorityStopCore(string) · Drilling.Common/Motion/XPS/CXpsComm.cs:633 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 463 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecutePriorityStopCore(function) |
| 463 | return | 호출자에게 값 또는 제어를 반환합니다: return ExecutePriorityStopCore(function); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectAggregateexception` · L466–469

[Drilling.Common/Motion/XPS/CXpsComm.cs:466–469](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L466-L469)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.AggregateException? SelectAggregateexception(System.Threading.Tasks.Task<string>) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | System.AggregateException? |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| task | System.Threading.Tasks.Task<string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 468 | assignment | 값을 대상에 대입합니다: _ = task.Exception |
| 468 | return | 호출자에게 값 또는 제어를 반환합니다: return _ = task.Exception; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BeginCommandDiagnostic` · L489–500

[Drilling.Common/Motion/XPS/CXpsComm.cs:489–500](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L489-L500)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.Common.Motion.CXpsComm.BeginCommandDiagnostic(string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| function | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:124–124](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L124-L124) | BeginCommandDiagnostic | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:460–460](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L460-L460) | BeginCommandDiagnostic | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 491 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_diagnosticLock) |
| 493 | local-declaration | 지역 변수를 선언합니다: var sequence = ++_diagnosticSequence; |
| 493 | variable-initializer | 변수의 초기값을 지정합니다: sequence = ++_diagnosticSequence |
| 494 | assignment | 값을 대상에 대입합니다: _lastAppliedDiagnosticSequence = sequence |
| 495 | assignment | 값을 대상에 대입합니다: LastSent = function |
| 496 | assignment | 값을 대상에 대입합니다: LastReceived = "" |
| 497 | assignment | 값을 대상에 대입합니다: LastChangedAt = DateTimeOffset.Now |
| 498 | return | 호출자에게 값 또는 제어를 반환합니다: return sequence; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BeginCommandDiagnostic"]
 N0["L491 lock"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CompletePrimaryCommand` · L502–515

[Drilling.Common/Motion/XPS/CXpsComm.cs:502–515](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L502-L515)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CXpsComm.CompletePrimaryCommand(long, string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sequence | long | None | False /  |
| response | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:155–155](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L155-L155) | CompletePrimaryCommand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 513 | SetState | resolved | void Drilling.Common.Interface.CCommBase.SetState(Drilling.Common.Interface.EN_COMM_STATE) · Drilling.Common/Interface/CComm.cs:114 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 504 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_diagnosticLock) |
| 506 | if | 조건에 따라 분기합니다: if (sequence < _lastAppliedDiagnosticSequence) |
| 508 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 511 | assignment | 값을 대상에 대입합니다: LastReceived = response |
| 512 | assignment | 값을 대상에 대입합니다: LastError = "" |
| 513 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetState(EN_COMM_STATE.Online) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CompletePrimaryCommand"]
 N0["L504 lock"]
 M -->|포함| N0
 N1["L506 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FailPrimaryCommand` · L517–538

[Drilling.Common/Motion/XPS/CXpsComm.cs:517–538](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L517-L538)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CXpsComm.FailPrimaryCommand(long, System.Exception) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sequence | long | None | False /  |
| exception | System.Exception | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:164–164](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L164-L164) | FailPrimaryCommand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 519 | CreateErrorResponse | resolved | string Drilling.Common.Motion.CXpsComm.CreateErrorResponse(System.Exception) · Drilling.Common/Motion/XPS/CXpsComm.cs:589 |
| 520 | IsConnectionAlive | resolved | bool Drilling.Common.Motion.CXpsComm.IsConnectionAlive() · Drilling.Common/Motion/XPS/CXpsComm.cs:540 |
| 532 | Interlocked.Exchange | resolved | long System.Threading.Interlocked.Exchange(ref long, long) |
| 533 | SetState | resolved | void Drilling.Common.Interface.CCommBase.SetState(Drilling.Common.Interface.EN_COMM_STATE) · Drilling.Common/Interface/CComm.cs:114 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 519 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateErrorResponse(exception) |
| 519 | local-declaration | 지역 변수를 선언합니다: var response = CreateErrorResponse(exception); |
| 519 | variable-initializer | 변수의 초기값을 지정합니다: response = CreateErrorResponse(exception) |
| 520 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsConnectionAlive() |
| 520 | local-declaration | 지역 변수를 선언합니다: var connectionDead = !IsConnectionAlive(); |
| 520 | variable-initializer | 변수의 초기값을 지정합니다: connectionDead = !IsConnectionAlive() |
| 521 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_diagnosticLock) |
| 523 | if | 조건에 따라 분기합니다: if (sequence < _lastAppliedDiagnosticSequence) |
| 525 | return | 호출자에게 값 또는 제어를 반환합니다: return response; |
| 528 | assignment | 값을 대상에 대입합니다: LastReceived = response |
| 529 | assignment | 값을 대상에 대입합니다: LastError = exception.Message |
| 530 | if | 조건에 따라 분기합니다: if (connectionDead) |
| 532 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.Exchange(ref _nextConnectAt, Environment.TickCount64 + AutoReconnectIntervalMs) |
| 533 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetState(EN_COMM_STATE.Offline) |
| 536 | return | 호출자에게 값 또는 제어를 반환합니다: return response; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FailPrimaryCommand"]
 N0["L521 lock"]
 M -->|포함| N0
 N1["L523 if"]
 N0 -->|포함| N1
 N2["L530 if"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsConnectionAlive` · L540–556

[Drilling.Common/Motion/XPS/CXpsComm.cs:540–556](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L540-L556)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CXpsComm.IsConnectionAlive() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:520–520](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L520-L520) | IsConnectionAlive | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 550 | api.ControllerStatusGet | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 542 | local-declaration | 지역 변수를 선언합니다: var api = _api; |
| 542 | variable-initializer | 변수의 초기값을 지정합니다: api = _api |
| 543 | if | 조건에 따라 분기합니다: if (api is null) |
| 545 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 548 | try | 예외 처리 범위입니다: try |
| 550 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.ControllerStatusGet(out _, out _) |
| 550 | return | 호출자에게 값 또는 제어를 반환합니다: return api.ControllerStatusGet(out _, out _) == 0; |
| 552 | catch | 지정 예외를 처리합니다: catch  |
| 554 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["IsConnectionAlive"]
 N0["L543 if"]
 M -->|포함| N0
 N1["L548 try"]
 M -->|포함| N1
 N2["L552 catch"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CompletePriorityStop` · L558–570

[Drilling.Common/Motion/XPS/CXpsComm.cs:558–570](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L558-L570)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CXpsComm.CompletePriorityStop(long, string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sequence | long | None | False /  |
| response | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:476–476](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L476-L476) | CompletePriorityStop | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 560 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_diagnosticLock) |
| 562 | if | 조건에 따라 분기합니다: if (sequence < _lastAppliedDiagnosticSequence) |
| 564 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 567 | assignment | 값을 대상에 대입합니다: LastReceived = response |
| 568 | assignment | 값을 대상에 대입합니다: LastChangedAt = DateTimeOffset.Now |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CompletePriorityStop"]
 N0["L560 lock"]
 M -->|포함| N0
 N1["L562 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FailPriorityStop` · L572–587

[Drilling.Common/Motion/XPS/CXpsComm.cs:572–587](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L572-L587)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CXpsComm.FailPriorityStop(long, System.Exception) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sequence | long | None | False /  |
| exception | System.Exception | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:481–481](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L481-L481) | FailPriorityStop | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:485–485](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L485-L485) | FailPriorityStop | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 574 | CreateErrorResponse | resolved | string Drilling.Common.Motion.CXpsComm.CreateErrorResponse(System.Exception) · Drilling.Common/Motion/XPS/CXpsComm.cs:589 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 574 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateErrorResponse(exception) |
| 574 | local-declaration | 지역 변수를 선언합니다: var response = CreateErrorResponse(exception); |
| 574 | variable-initializer | 변수의 초기값을 지정합니다: response = CreateErrorResponse(exception) |
| 575 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_diagnosticLock) |
| 577 | if | 조건에 따라 분기합니다: if (sequence < _lastAppliedDiagnosticSequence) |
| 579 | return | 호출자에게 값 또는 제어를 반환합니다: return response; |
| 582 | assignment | 값을 대상에 대입합니다: LastReceived = response |
| 583 | assignment | 값을 대상에 대입합니다: LastError = $"XPS priority stop failed. {exception.Message}" |
| 584 | assignment | 값을 대상에 대입합니다: LastChangedAt = DateTimeOffset.Now |
| 585 | return | 호출자에게 값 또는 제어를 반환합니다: return response; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FailPriorityStop"]
 N0["L575 lock"]
 M -->|포함| N0
 N1["L577 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateErrorResponse` · L589–592

[Drilling.Common/Motion/XPS/CXpsComm.cs:589–592](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L589-L592)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CXpsComm.CreateErrorResponse(System.Exception) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| exception | System.Exception | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:519–519](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L519-L519) | CreateErrorResponse | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:574–574](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L574-L574) | CreateErrorResponse | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 591 | CreateErrorResponse | resolved | string Drilling.Common.Motion.CXpsComm.CreateErrorResponse(string) · Drilling.Common/Motion/XPS/CXpsComm.cs:594 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 591 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateErrorResponse(exception.Message) |
| 591 | return | 호출자에게 값 또는 제어를 반환합니다: return CreateErrorResponse(exception.Message); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateErrorResponse` · L594–598

[Drilling.Common/Motion/XPS/CXpsComm.cs:594–598](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L594-L598)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CXpsComm.CreateErrorResponse(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| message | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:107–107](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L107-L107) | CreateErrorResponse | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:122–122](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L122-L122) | CreateErrorResponse | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:591–591](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L591-L591) | CreateErrorResponse | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 596 | SanitizeResponseText | resolved | string Drilling.Common.Motion.CXpsComm.SanitizeResponseText(string) · Drilling.Common/Motion/XPS/CXpsComm.cs:841 |
| 597 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 596 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SanitizeResponseText(message) |
| 596 | local-declaration | 지역 변수를 선언합니다: var detail = SanitizeResponseText(message); |
| 596 | variable-initializer | 변수의 초기값을 지정합니다: detail = SanitizeResponseText(message) |
| 597 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(detail) |
| 597 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(detail) ? "UNKNOWN" : detail |
| 597 | return | 호출자에게 값 또는 제어를 반환합니다: return $"ERR:XPS:{(string.IsNullOrWhiteSpace(detail) ? "UNKNOWN" : detail)}"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ThrowIfPriorityStopOccurred` · L600–606

[Drilling.Common/Motion/XPS/CXpsComm.cs:600–606](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L600-L606)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CXpsComm.ThrowIfPriorityStopOccurred(long) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| observedStopGeneration | long | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:131–131](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L131-L131) | ThrowIfPriorityStopOccurred | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 602 | Volatile.Read | resolved | long System.Threading.Volatile.Read(ref readonly long) |
| 604 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 602 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Read(ref _priorityStopGeneration) |
| 602 | if | 조건에 따라 분기합니다: if (observedStopGeneration != Volatile.Read(ref _priorityStopGeneration)) |
| 604 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("XPS command invalidated by priority stop.") |
| 604 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("XPS command invalidated by priority stop."); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ThrowIfPriorityStopOccurred"]
 N0["L602 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetPrimaryConnected` · L608–615

[Drilling.Common/Motion/XPS/CXpsComm.cs:608–615](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L608-L615)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CXpsComm.SetPrimaryConnected() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:179–179](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L179-L179) | SetPrimaryConnected | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 613 | SetState | resolved | void Drilling.Common.Interface.CCommBase.SetState(Drilling.Common.Interface.EN_COMM_STATE) · Drilling.Common/Interface/CComm.cs:114 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 610 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_diagnosticLock) |
| 612 | assignment | 값을 대상에 대입합니다: LastError = "" |
| 613 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetState(EN_COMM_STATE.Online) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetPrimaryConnected"]
 N0["L610 lock"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetPrimaryState` · L617–623

[Drilling.Common/Motion/XPS/CXpsComm.cs:617–623](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L617-L623)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CXpsComm.SetPrimaryState(Drilling.Common.Interface.EN_COMM_STATE) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| state | Drilling.Common.Interface.EN_COMM_STATE | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:83–83](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L83-L83) | SetPrimaryState | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 621 | SetState | resolved | void Drilling.Common.Interface.CCommBase.SetState(Drilling.Common.Interface.EN_COMM_STATE) · Drilling.Common/Interface/CComm.cs:114 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 619 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_diagnosticLock) |
| 621 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetState(state) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetPrimaryState"]
 N0["L619 lock"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetPrimaryError` · L625–631

[Drilling.Common/Motion/XPS/CXpsComm.cs:625–631](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L625-L631)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CXpsComm.SetPrimaryError(System.Exception) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| exception | System.Exception | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L65-L65) | SetPrimaryError | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 629 | SetError | resolved | void Drilling.Common.Interface.CCommBase.SetError(System.Exception) · Drilling.Common/Interface/CComm.cs:120 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 627 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_diagnosticLock) |
| 629 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetError(exception) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetPrimaryError"]
 N0["L627 lock"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecutePriorityStopCore` · L633–657

[Drilling.Common/Motion/XPS/CXpsComm.cs:633–657](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L633-L657)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CXpsComm.ExecutePriorityStopCore(string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| function | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:463–463](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L463-L463) | ExecutePriorityStopCore | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 635 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 637 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 640 | new XPS | unresolved | None |
| 643 | CheckResult | candidate | OverloadResolutionFailure |
| 643 | stopApi.OpenInstrument | unresolved | None |
| 644 | ExecuteXpsFunction | resolved | string Drilling.Common.Motion.CXpsComm.ExecuteXpsFunction(XPS, string, System.Threading.CancellationToken, System.Action?) · Drilling.Common/Motion/XPS/CXpsComm.cs:182 |
| 650 | stopApi.CloseInstrument | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 635 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(Option.RemoteAddress) |
| 635 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(Option.RemoteAddress) &#124;&#124; Option.Port <= 0) |
| 637 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("XPS endpoint is invalid.") |
| 637 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("XPS endpoint is invalid."); |
| 640 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new XPS() |
| 640 | local-declaration | 지역 변수를 선언합니다: var stopApi = new XPS(); |
| 640 | variable-initializer | 변수의 초기값을 지정합니다: stopApi = new XPS() |
| 641 | try | 예외 처리 범위입니다: try |
| 643 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(stopApi, stopApi.OpenInstrument(Option.RemoteAddress, Option.Port, Option.TimeoutMs), "OpenInstrument for priority stop") |
| 643 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stopApi.OpenInstrument(Option.RemoteAddress, Option.Port, Option.TimeoutMs) |
| 644 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteXpsFunction(stopApi, function, CancellationToken.None) |
| 644 | return | 호출자에게 값 또는 제어를 반환합니다: return ExecuteXpsFunction(stopApi, function, CancellationToken.None); |
| 646 | finally | 종료 정리 구간입니다: finally |
| 648 | try | 예외 처리 범위입니다: try |
| 650 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stopApi.CloseInstrument() |
| 652 | catch | 지정 예외를 처리합니다: catch  |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecutePriorityStopCore"]
 N0["L635 if"]
 M -->|포함| N0
 N1["L641 try"]
 M -->|포함| N1
 N2["L646 finally"]
 N1 -->|포함| N2
 N3["L648 try"]
 N2 -->|포함| N3
 N4["L652 catch"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsPriorityStopCommand` · L659–669

[Drilling.Common/Motion/XPS/CXpsComm.cs:659–669](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L659-L669)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CXpsComm.IsPriorityStopCommand(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| function | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L94-L94) | IsPriorityStopCommand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 661 | function.Split | resolved | string[] string.Split(char, System.StringSplitOptions) |
| 662 | tokens[0].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 662 | tokens[1].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 668 | tokens[commandIndex].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 668 | tokens[commandIndex].Equals | resolved | bool string.Equals(string?, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 661 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: function.Split(':', StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries) |
| 661 | local-declaration | 지역 변수를 선언합니다: var tokens = function.Split(':', StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries); |
| 661 | variable-initializer | 변수의 초기값을 지정합니다: tokens = function.Split(':', StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries) |
| 662 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[0].Equals("XPS", StringComparison.OrdinalIgnoreCase) |
| 662 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[1].Equals("AXIS", StringComparison.OrdinalIgnoreCase) |
| 662 | if | 조건에 따라 분기합니다: if (tokens.Length < 5 &#124;&#124; !tokens[0].Equals("XPS", StringComparison.OrdinalIgnoreCase) &#124;&#124; !tokens[1].Equals("AXIS", StringComparison.OrdinalIgnoreCase)) |
| 664 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 667 | conditional-expression | 조건에 따라 결과식을 선택합니다: tokens.Length >= 6 ? 5 : 4 |
| 667 | local-declaration | 지역 변수를 선언합니다: var commandIndex = tokens.Length >= 6 ? 5 : 4; |
| 667 | variable-initializer | 변수의 초기값을 지정합니다: commandIndex = tokens.Length >= 6 ? 5 : 4 |
| 668 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[commandIndex].Equals("JOG_STOP", StringComparison.OrdinalIgnoreCase) |
| 668 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[commandIndex].Equals("STOP", StringComparison.OrdinalIgnoreCase) |
| 668 | return | 호출자에게 값 또는 제어를 반환합니다: return tokens[commandIndex].Equals("JOG_STOP", StringComparison.OrdinalIgnoreCase) &#124;&#124; tokens[commandIndex].Equals("STOP", StringComparison.OrdinalIgnoreCase); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["IsPriorityStopCommand"]
 N0["L662 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `StopJogAndDisable` · L671–730

[Drilling.Common/Motion/XPS/CXpsComm.cs:671–730](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L671-L730)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CXpsComm.StopJogAndDisable(XPS, string, string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| api | XPS | None | False /  |
| groupName | string | None | False /  |
| positionerName | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:277–277](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L277-L277) | StopJogAndDisable | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:289–289](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L289-L289) | StopJogAndDisable | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:294–294](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L294-L294) | StopJogAndDisable | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 673 | IsGroupJogging | resolved | bool Drilling.Common.Motion.CXpsComm.IsGroupJogging(XPS, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:777 |
| 676 | api.PositionerJogMaximumVelocityAndAccelerationGet | unresolved | None |
| 681 | api.GroupJogParametersSet | unresolved | None |
| 682 | IsGroupJogging | resolved | bool Drilling.Common.Motion.CXpsComm.IsGroupJogging(XPS, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:777 |
| 684 | CheckResult | candidate | OverloadResolutionFailure |
| 687 | Stopwatch.GetTimestamp | resolved | long System.Diagnostics.Stopwatch.GetTimestamp() |
| 688 | Stopwatch.GetElapsedTime | resolved | System.TimeSpan System.Diagnostics.Stopwatch.GetElapsedTime(long) |
| 688 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 690 | api.GroupVelocityCurrentGet | unresolved | None |
| 690 | Math.Abs | candidate | OverloadResolutionFailure |
| 695 | Thread.Sleep | resolved | void System.Threading.Thread.Sleep(int) |
| 698 | IsGroupMotionIdle | resolved | bool Drilling.Common.Motion.CXpsComm.IsGroupMotionIdle(XPS, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:769 |
| 700 | api.GroupMoveAbort | unresolved | None |
| 701 | IsGroupMotionIdle | resolved | bool Drilling.Common.Motion.CXpsComm.IsGroupMotionIdle(XPS, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:769 |
| 703 | CheckResult | candidate | OverloadResolutionFailure |
| 707 | Stopwatch.GetTimestamp | resolved | long System.Diagnostics.Stopwatch.GetTimestamp() |
| 710 | api.GroupJogModeDisable | unresolved | None |
| 716 | IsGroupJogging | resolved | bool Drilling.Common.Motion.CXpsComm.IsGroupJogging(XPS, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:777 |
| 721 | Stopwatch.GetElapsedTime | resolved | System.TimeSpan System.Diagnostics.Stopwatch.GetElapsedTime(long) |
| 721 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 723 | CheckResult | candidate | OverloadResolutionFailure |
| 726 | Thread.Sleep | resolved | void System.Threading.Thread.Sleep(int) |
| 729 | RestoreJogBacklash | resolved | void Drilling.Common.Motion.CXpsComm.RestoreJogBacklash(XPS, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:743 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 673 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsGroupJogging(api, groupName) |
| 673 | if | 조건에 따라 분기합니다: if (IsGroupJogging(api, groupName)) |
| 675 | local-declaration | 지역 변수를 선언합니다: var decelAcceleration = 1.0; |
| 675 | variable-initializer | 변수의 초기값을 지정합니다: decelAcceleration = 1.0 |
| 676 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.PositionerJogMaximumVelocityAndAccelerationGet(positionerName, out _, out var jogMaxAcceleration, out _) |
| 676 | if | 조건에 따라 분기합니다: if (api.PositionerJogMaximumVelocityAndAccelerationGet(positionerName, out _, out var jogMaxAcceleration, out _) == 0 && jogMaxAcceleration > 0.0) |
| 678 | assignment | 값을 대상에 대입합니다: decelAcceleration = jogMaxAcceleration |
| 681 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupJogParametersSet(groupName, [0.0], [decelAcceleration], 1, out var zeroVelocityError) |
| 681 | local-declaration | 지역 변수를 선언합니다: var zeroVelocityResult = api.GroupJogParametersSet(groupName, [0.0], [decelAcceleration], 1, out var zeroVelocityError); |
| 681 | variable-initializer | 변수의 초기값을 지정합니다: zeroVelocityResult = api.GroupJogParametersSet(groupName, [0.0], [decelAcceleration], 1, out var zeroVelocityError) |
| 682 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsGroupJogging(api, groupName) |
| 682 | if | 조건에 따라 분기합니다: if (zeroVelocityResult != 0 && IsGroupJogging(api, groupName)) |
| 684 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, zeroVelocityResult, zeroVelocityError) |
| 687 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetTimestamp() |
| 687 | local-declaration | 지역 변수를 선언합니다: var settleStartedAt = Stopwatch.GetTimestamp(); |
| 687 | variable-initializer | 변수의 초기값을 지정합니다: settleStartedAt = Stopwatch.GetTimestamp() |
| 688 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetElapsedTime(settleStartedAt) |
| 688 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(5) |
| 688 | while | 조건을 먼저 확인하며 반복합니다: while (Stopwatch.GetElapsedTime(settleStartedAt) < TimeSpan.FromSeconds(5)) |
| 690 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupVelocityCurrentGet(groupName, out var currentVelocity, 1, out _) |
| 690 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(currentVelocity[0]) |
| 690 | if | 조건에 따라 분기합니다: if (api.GroupVelocityCurrentGet(groupName, out var currentVelocity, 1, out _) == 0 && currentVelocity.Length > 0 && Math.Abs(currentVelocity[0]) < 1e-6) |
| 692 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 695 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Thread.Sleep(20) |
| 698 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsGroupMotionIdle(api, groupName) |
| 698 | else | 앞 조건이 거짓인 경로입니다: else |
| 698 | if | 조건에 따라 분기합니다: if (!IsGroupMotionIdle(api, groupName)) |
| 700 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupMoveAbort(groupName, out var abortError) |
| 700 | local-declaration | 지역 변수를 선언합니다: var abortResult = api.GroupMoveAbort(groupName, out var abortError); |
| 700 | variable-initializer | 변수의 초기값을 지정합니다: abortResult = api.GroupMoveAbort(groupName, out var abortError) |
| 701 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsGroupMotionIdle(api, groupName) |
| 701 | if | 조건에 따라 분기합니다: if (abortResult != 0 && !IsGroupMotionIdle(api, groupName)) |
| 703 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, abortResult, abortError) |
| 707 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetTimestamp() |
| 707 | local-declaration | 지역 변수를 선언합니다: var startedAt = Stopwatch.GetTimestamp(); |
| 707 | variable-initializer | 변수의 초기값을 지정합니다: startedAt = Stopwatch.GetTimestamp() |
| 708 | while | 조건을 먼저 확인하며 반복합니다: while (true) |
| 710 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupJogModeDisable(groupName, out var disableError) |
| 710 | local-declaration | 지역 변수를 선언합니다: var disableResult = api.GroupJogModeDisable(groupName, out var disableError); |
| 710 | variable-initializer | 변수의 초기값을 지정합니다: disableResult = api.GroupJogModeDisable(groupName, out var disableError) |
| 711 | if | 조건에 따라 분기합니다: if (disableResult == 0) |
| 713 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 716 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsGroupJogging(api, groupName) |
| 716 | if | 조건에 따라 분기합니다: if (!IsGroupJogging(api, groupName)) |
| 718 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 721 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetElapsedTime(startedAt) |
| 721 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(2) |
| 721 | if | 조건에 따라 분기합니다: if (Stopwatch.GetElapsedTime(startedAt) >= TimeSpan.FromSeconds(2)) |
| 723 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, disableResult, disableError) |
| 726 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Thread.Sleep(20) |
| 729 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RestoreJogBacklash(api, positionerName) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["StopJogAndDisable"]
 N0["L673 if"]
 M -->|포함| N0
 N1["L676 if"]
 N0 -->|포함| N1
 N2["L682 if"]
 N0 -->|포함| N2
 N3["L688 while"]
 N0 -->|포함| N3
 N4["L690 if"]
 N3 -->|포함| N4
 N5["L698 else"]
 N0 -->|포함| N5
 N6["L698 if"]
 N0 -->|포함| N6
 N7["L701 if"]
 N5 -->|포함| N7
 N8["L708 while"]
 M -->|포함| N8
 N9["L711 if"]
 N8 -->|포함| N9
 N10["L716 if"]
 N8 -->|포함| N10
 N11["L721 if"]
 N8 -->|포함| N11
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DisableJogBacklashIfNeeded` · L732–741

[Drilling.Common/Motion/XPS/CXpsComm.cs:732–741](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L732-L741)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CXpsComm.DisableJogBacklashIfNeeded(XPS, string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| api | XPS | None | False /  |
| positionerName | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:260–260](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L260-L260) | DisableJogBacklashIfNeeded | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 734 | CheckResult | candidate | OverloadResolutionFailure |
| 734 | api.PositionerBacklashGet | unresolved | None |
| 735 | string.Equals | candidate | OverloadResolutionFailure |
| 735 | .Trim | unresolved | None |
| 739 | _jogBacklashRestore.TryAdd | resolved | bool System.Collections.Concurrent.ConcurrentDictionary<string, byte>.TryAdd(string, byte) |
| 740 | CheckResult | candidate | OverloadResolutionFailure |
| 740 | api.PositionerBacklashDisable | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 734 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.PositionerBacklashGet(positionerName, out _, out var status, out var getError), getError) |
| 734 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.PositionerBacklashGet(positionerName, out _, out var status, out var getError) |
| 735 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Equals(status?.Trim(), "Enable", StringComparison.OrdinalIgnoreCase) |
| 735 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Trim() |
| 735 | if | 조건에 따라 분기합니다: if (!string.Equals(status?.Trim(), "Enable", StringComparison.OrdinalIgnoreCase)) |
| 736 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 739 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _jogBacklashRestore.TryAdd(positionerName, 0) |
| 740 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.PositionerBacklashDisable(positionerName, out var disableError), disableError) |
| 740 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.PositionerBacklashDisable(positionerName, out var disableError) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DisableJogBacklashIfNeeded"]
 N0["L735 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RestoreJogBacklash` · L743–767

[Drilling.Common/Motion/XPS/CXpsComm.cs:743–767](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L743-L767)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CXpsComm.RestoreJogBacklash(XPS, string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| api | XPS | None | False /  |
| positionerName | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:729–729](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L729-L729) | RestoreJogBacklash | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 745 | _jogBacklashRestore.TryRemove | resolved | bool System.Collections.Concurrent.ConcurrentDictionary<string, byte>.TryRemove(string, out byte) |
| 750 | Stopwatch.GetTimestamp | resolved | long System.Diagnostics.Stopwatch.GetTimestamp() |
| 753 | api.PositionerBacklashEnable | unresolved | None |
| 756 | Stopwatch.GetElapsedTime | resolved | System.TimeSpan System.Diagnostics.Stopwatch.GetElapsedTime(long) |
| 756 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 757 | CheckResult | candidate | OverloadResolutionFailure |
| 759 | Thread.Sleep | resolved | void System.Threading.Thread.Sleep(int) |
| 764 | _jogBacklashRestore.TryAdd | resolved | bool System.Collections.Concurrent.ConcurrentDictionary<string, byte>.TryAdd(string, byte) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 745 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _jogBacklashRestore.TryRemove(positionerName, out _) |
| 745 | if | 조건에 따라 분기합니다: if (!_jogBacklashRestore.TryRemove(positionerName, out _)) |
| 746 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 748 | try | 예외 처리 범위입니다: try |
| 750 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetTimestamp() |
| 750 | local-declaration | 지역 변수를 선언합니다: var startedAt = Stopwatch.GetTimestamp(); |
| 750 | variable-initializer | 변수의 초기값을 지정합니다: startedAt = Stopwatch.GetTimestamp() |
| 751 | while | 조건을 먼저 확인하며 반복합니다: while (true) |
| 753 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.PositionerBacklashEnable(positionerName, out var error) |
| 753 | local-declaration | 지역 변수를 선언합니다: var result = api.PositionerBacklashEnable(positionerName, out var error); |
| 753 | variable-initializer | 변수의 초기값을 지정합니다: result = api.PositionerBacklashEnable(positionerName, out var error) |
| 754 | if | 조건에 따라 분기합니다: if (result == 0) |
| 755 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 756 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetElapsedTime(startedAt) |
| 756 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(3) |
| 756 | if | 조건에 따라 분기합니다: if (Stopwatch.GetElapsedTime(startedAt) >= TimeSpan.FromSeconds(3)) |
| 757 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, result, error) |
| 759 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Thread.Sleep(50) |
| 762 | catch | 지정 예외를 처리합니다: catch  |
| 764 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _jogBacklashRestore.TryAdd(positionerName, 0) |
| 765 | throw | 예외를 발생/전달합니다: throw; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RestoreJogBacklash"]
 N0["L745 if"]
 M -->|포함| N0
 N1["L748 try"]
 M -->|포함| N1
 N2["L751 while"]
 N1 -->|포함| N2
 N3["L754 if"]
 N2 -->|포함| N3
 N4["L756 if"]
 N2 -->|포함| N4
 N5["L762 catch"]
 N1 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsGroupMotionIdle` · L769–775

[Drilling.Common/Motion/XPS/CXpsComm.cs:769–775](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L769-L775)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CXpsComm.IsGroupMotionIdle(XPS, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| api | XPS | None | False /  |
| groupName | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:698–698](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L698-L698) | IsGroupMotionIdle | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:701–701](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L701-L701) | IsGroupMotionIdle | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 771 | CheckResult | candidate | OverloadResolutionFailure |
| 771 | api.GroupStatusGet | unresolved | None |
| 772 | CheckResult | candidate | OverloadResolutionFailure |
| 772 | api.GroupStatusStringGet | unresolved | None |
| 773 | statusText.TrimStart | unresolved | None |
| 774 | text.StartsWith | unresolved | None |
| 774 | text.StartsWith | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 771 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupStatusGet(groupName, out var status, out var statusError), statusError) |
| 771 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupStatusGet(groupName, out var status, out var statusError) |
| 772 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupStatusStringGet(status, out var statusText, out var statusTextError), statusTextError) |
| 772 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupStatusStringGet(status, out var statusText, out var statusTextError) |
| 773 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: statusText.TrimStart() |
| 773 | local-declaration | 지역 변수를 선언합니다: var text = statusText.TrimStart(); |
| 773 | variable-initializer | 변수의 초기값을 지정합니다: text = statusText.TrimStart() |
| 774 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.StartsWith("JOGGING", StringComparison.OrdinalIgnoreCase) |
| 774 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.StartsWith("MOVING", StringComparison.OrdinalIgnoreCase) |
| 774 | return | 호출자에게 값 또는 제어를 반환합니다: return !text.StartsWith("JOGGING", StringComparison.OrdinalIgnoreCase) && !text.StartsWith("MOVING", StringComparison.OrdinalIgnoreCase); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsGroupJogging` · L777–782

[Drilling.Common/Motion/XPS/CXpsComm.cs:777–782](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L777-L782)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CXpsComm.IsGroupJogging(XPS, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| api | XPS | None | False /  |
| groupName | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:263–263](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L263-L263) | IsGroupJogging | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:673–673](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L673-L673) | IsGroupJogging | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:682–682](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L682-L682) | IsGroupJogging | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:716–716](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L716-L716) | IsGroupJogging | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 779 | CheckResult | candidate | OverloadResolutionFailure |
| 779 | api.GroupStatusGet | unresolved | None |
| 780 | CheckResult | candidate | OverloadResolutionFailure |
| 780 | api.GroupStatusStringGet | unresolved | None |
| 781 | statusText.TrimStart().StartsWith | unresolved | None |
| 781 | statusText.TrimStart | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 779 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupStatusGet(groupName, out var status, out var statusError), statusError) |
| 779 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupStatusGet(groupName, out var status, out var statusError) |
| 780 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupStatusStringGet(status, out var statusText, out var statusTextError), statusTextError) |
| 780 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupStatusStringGet(status, out var statusText, out var statusTextError) |
| 781 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: statusText.TrimStart().StartsWith("JOGGING", StringComparison.OrdinalIgnoreCase) |
| 781 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: statusText.TrimStart() |
| 781 | return | 호출자에게 값 또는 제어를 반환합니다: return statusText.TrimStart().StartsWith("JOGGING", StringComparison.OrdinalIgnoreCase); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadGroupStatusText` · L784–789

[Drilling.Common/Motion/XPS/CXpsComm.cs:784–789](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L784-L789)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CXpsComm.ReadGroupStatusText(XPS, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| api | XPS | None | False /  |
| groupName | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:215–215](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L215-L215) | ReadGroupStatusText | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:224–224](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L224-L224) | ReadGroupStatusText | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:232–232](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L232-L232) | ReadGroupStatusText | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 786 | CheckResult | candidate | OverloadResolutionFailure |
| 786 | api.GroupStatusGet | unresolved | None |
| 787 | CheckResult | candidate | OverloadResolutionFailure |
| 787 | api.GroupStatusStringGet | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 786 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupStatusGet(groupName, out var status, out var statusError), statusError) |
| 786 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupStatusGet(groupName, out var status, out var statusError) |
| 787 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupStatusStringGet(status, out var statusText, out var statusTextError), statusTextError) |
| 787 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupStatusStringGet(status, out var statusText, out var statusTextError) |
| 788 | return | 호출자에게 값 또는 제어를 반환합니다: return statusText; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsNotInitializedStatus` · L791–794

[Drilling.Common/Motion/XPS/CXpsComm.cs:791–794](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L791-L794)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CXpsComm.IsNotInitializedStatus(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| statusText | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:215–215](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L215-L215) | IsNotInitializedStatus | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:225–225](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L225-L225) | IsNotInitializedStatus | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:232–232](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L232-L232) | IsNotInitializedStatus | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 793 | statusText.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 793 | statusText.Contains | resolved | bool string.Contains(string, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 793 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: statusText.Contains("NOT INIT", StringComparison.OrdinalIgnoreCase) |
| 793 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: statusText.Contains("NOTINIT", StringComparison.OrdinalIgnoreCase) |
| 793 | return | 호출자에게 값 또는 제어를 반환합니다: return statusText.Contains("NOT INIT", StringComparison.OrdinalIgnoreCase) &#124;&#124; statusText.Contains("NOTINIT", StringComparison.OrdinalIgnoreCase); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsDisabledStatus` · L796–799

[Drilling.Common/Motion/XPS/CXpsComm.cs:796–799](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L796-L799)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CXpsComm.IsDisabledStatus(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| statusText | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:225–225](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L225-L225) | IsDisabledStatus | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 798 | statusText.TrimStart().StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 798 | statusText.TrimStart | resolved | string string.TrimStart() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 798 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: statusText.TrimStart().StartsWith("DISABLE", StringComparison.OrdinalIgnoreCase) |
| 798 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: statusText.TrimStart() |
| 798 | return | 호출자에게 값 또는 제어를 반환합니다: return statusText.TrimStart().StartsWith("DISABLE", StringComparison.OrdinalIgnoreCase); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadPositiveDouble` · L801–810

[Drilling.Common/Motion/XPS/CXpsComm.cs:801–810](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L801-L810)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CXpsComm.ReadPositiveDouble(System.Collections.Generic.IReadOnlyList<string>, int, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| tokens | System.Collections.Generic.IReadOnlyList<string> | None | False /  |
| index | int | None | False /  |
| command | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:247–247](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L247-L247) | ReadPositiveDouble | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:247–247](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L247-L247) | ReadPositiveDouble | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:251–251](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L251-L251) | ReadPositiveDouble | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 803 | ReadDouble | resolved | double Drilling.Common.Motion.CXpsComm.ReadDouble(System.Collections.Generic.IReadOnlyList<string>, int, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:448 |
| 806 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 803 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(tokens, index, command) |
| 803 | local-declaration | 지역 변수를 선언합니다: var value = ReadDouble(tokens, index, command); |
| 803 | variable-initializer | 변수의 초기값을 지정합니다: value = ReadDouble(tokens, index, command) |
| 804 | if | 조건에 따라 분기합니다: if (value <= 0.0) |
| 806 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"XPS {command} must be greater than 0.") |
| 806 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"XPS {command} must be greater than 0."); |
| 809 | return | 호출자에게 값 또는 제어를 반환합니다: return value; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadPositiveDouble"]
 N0["L804 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadRequiredFirst` · L812–820

[Drilling.Common/Motion/XPS/CXpsComm.cs:812–820](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L812-L820)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CXpsComm.ReadRequiredFirst(double[]?, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| values | double[]? | None | False /  |
| valueName | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 814 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 816 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 814 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(values[0]) |
| 814 | if | 조건에 따라 분기합니다: if (values is not { Length: > 0 } &#124;&#124; !double.IsFinite(values[0])) |
| 816 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"XPS {valueName} status response is empty or non-finite.") |
| 816 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"XPS {valueName} status response is empty or non-finite."); |
| 819 | return | 호출자에게 값 또는 제어를 반환합니다: return values[0]; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadRequiredFirst"]
 N0["L814 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ParseDigitalIoAddress` · L822–839

[Drilling.Common/Motion/XPS/CXpsComm.cs:822–839](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L822-L839)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (string GpioName, int BitNo) Drilling.Common.Motion.CXpsComm.ParseDigitalIoAddress(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | (string GpioName, int BitNo) |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| address | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:365–365](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L365-L365) | ParseDigitalIoAddress | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 824 | address.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 824 | address.Trim | resolved | string string.Trim() |
| 825 | normalized.LastIndexOfAny | resolved | int string.LastIndexOfAny(char[]) |
| 828 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 831 | normalized[..separatorIndex].TrimEnd | resolved | string string.TrimEnd(char) |
| 832 | normalized[(separatorIndex + 1)..].TrimEnd | resolved | string string.TrimEnd(char) |
| 833 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 833 | int.TryParse | resolved | bool int.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out int) |
| 835 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 824 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: address.Trim().ToUpperInvariant() |
| 824 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: address.Trim() |
| 824 | local-declaration | 지역 변수를 선언합니다: var normalized = address.Trim().ToUpperInvariant(); |
| 824 | variable-initializer | 변수의 초기값을 지정합니다: normalized = address.Trim().ToUpperInvariant() |
| 825 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: normalized.LastIndexOfAny(['.', ':', '/', '[']) |
| 825 | local-declaration | 지역 변수를 선언합니다: var separatorIndex = normalized.LastIndexOfAny(['.', ':', '/', '[']); |
| 825 | variable-initializer | 변수의 초기값을 지정합니다: separatorIndex = normalized.LastIndexOfAny(['.', ':', '/', '[']) |
| 826 | if | 조건에 따라 분기합니다: if (separatorIndex < 1) |
| 828 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"XPS digital IO address is invalid: {address}. Use GPIOName.BitNo, for example GPIO1.0") |
| 828 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"XPS digital IO address is invalid: {address}. Use GPIOName.BitNo, for example GPIO1.0"); |
| 831 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: normalized[..separatorIndex].TrimEnd(']') |
| 831 | local-declaration | 지역 변수를 선언합니다: var gpioName = normalized[..separatorIndex].TrimEnd(']'); |
| 831 | variable-initializer | 변수의 초기값을 지정합니다: gpioName = normalized[..separatorIndex].TrimEnd(']') |
| 832 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: normalized[(separatorIndex + 1)..].TrimEnd(']') |
| 832 | local-declaration | 지역 변수를 선언합니다: var bitText = normalized[(separatorIndex + 1)..].TrimEnd(']'); |
| 832 | variable-initializer | 변수의 초기값을 지정합니다: bitText = normalized[(separatorIndex + 1)..].TrimEnd(']') |
| 833 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(gpioName) |
| 833 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(bitText, NumberStyles.Integer, CultureInfo.InvariantCulture, out var bitNo) |
| 833 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(gpioName) &#124;&#124; !int.TryParse(bitText, NumberStyles.Integer, CultureInfo.InvariantCulture, out var bitNo) &#124;&#124; bitNo < 0 &#124;&#124; bitNo > 15) |
| 835 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"XPS digital IO address is invalid: {address}. Bit number must be 0~15.") |
| 835 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"XPS digital IO address is invalid: {address}. Bit number must be 0~15."); |
| 838 | return | 호출자에게 값 또는 제어를 반환합니다: return (gpioName, bitNo); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ParseDigitalIoAddress"]
 N0["L826 if"]
 M -->|포함| N0
 N1["L833 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SanitizeResponseText` · L841–844

[Drilling.Common/Motion/XPS/CXpsComm.cs:841–844](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L841-L844)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CXpsComm.SanitizeResponseText(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:596–596](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsComm.cs#L596-L596) | SanitizeResponseText | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 843 | value.Replace(":", " ", StringComparison.Ordinal).Replace("\r", " ", StringComparison.Ordinal).Replace("\n", " ", StringComparison.Ordinal).Trim | resolved | string string.Trim() |
| 843 | value.Replace(":", " ", StringComparison.Ordinal).Replace("\r", " ", StringComparison.Ordinal).Replace | resolved | string string.Replace(string, string?, System.StringComparison) |
| 843 | value.Replace(":", " ", StringComparison.Ordinal).Replace | resolved | string string.Replace(string, string?, System.StringComparison) |
| 843 | value.Replace | resolved | string string.Replace(string, string?, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 843 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Replace(":", " ", StringComparison.Ordinal).Replace("\r", " ", StringComparison.Ordinal).Replace("\n", " ", StringComparison.Ordinal).Trim() |
| 843 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Replace(":", " ", StringComparison.Ordinal).Replace("\r", " ", StringComparison.Ordinal).Replace("\n", " ", StringComparison.Ordinal) |
| 843 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Replace(":", " ", StringComparison.Ordinal).Replace("\r", " ", StringComparison.Ordinal) |
| 843 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Replace(":", " ", StringComparison.Ordinal) |
| 843 | return | 호출자에게 값 또는 제어를 반환합니다: return value.Replace(":", " ", StringComparison.Ordinal).Replace("\r", " ", StringComparison.Ordinal).Replace("\n", " ", StringComparison.Ordinal).Trim(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/Drilling.Common/Motion/XPS/CXpsComm.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
