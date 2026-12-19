# Drilling.Common/Motion/XPS/CXpsComm.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | f5126ea4caf51660a4c20e40aceaacddb32e705d |
| 원본 SHA256 | af67c2aa1fddd58b024cb5d5666f25a244d49fad767791ac47519a72beb41438 |
| 파일 분류 | code |
| 원본 크기/행 | 33,784 bytes / 850 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs) |

## 파일의 역할과 읽는 순서

모션 인터페이스·제어 명령을 정의하거나 전달합니다. 문서 생성 과정에서는 축이나 장비를 움직이지 않았습니다.

![파일 관계도](../../../../diagrams/files/5a9c769138d0b7434886.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CXpsComm | ClassDeclaration | 12–850 | CXpsComm: CCommBase(data, option) |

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
| Disconnect | MethodDeclaration | L75–90 | System.Threading.Tasks.Task Drilling.Common.Motion.CXpsComm.Disconnect(System.Threading.CancellationToken) |
| Execute | MethodDeclaration | L92–118 | System.Threading.Tasks.Task<string> Drilling.Common.Motion.CXpsComm.Execute(string, System.Threading.CancellationToken) |
| ExecuteLocked | MethodDeclaration | L120–167 | string Drilling.Common.Motion.CXpsComm.ExecuteLocked(string, long, System.Threading.CancellationToken) |
| ValidateCommand | LocalFunctionStatement | L129–135 | void ValidateCommand() |
| ConnectLocked | MethodDeclaration | L169–181 | void Drilling.Common.Motion.CXpsComm.ConnectLocked() |
| ExecuteXpsFunction | MethodDeclaration | L183–198 | string Drilling.Common.Motion.CXpsComm.ExecuteXpsFunction(XPS, string, System.Threading.CancellationToken, System.Action?) |
| ExecuteAxisFunction | MethodDeclaration | L200–323 | string Drilling.Common.Motion.CXpsComm.ExecuteAxisFunction(XPS, System.Collections.Generic.IReadOnlyList<string>, System.Threading.CancellationToken, System.Action?) |
| ReadAxisFeedback | MethodDeclaration | L325–360 | string Drilling.Common.Motion.CXpsComm.ReadAxisFeedback(XPS, string, string) |
| ExecuteIoFunction | MethodDeclaration | L362–387 | string Drilling.Common.Motion.CXpsComm.ExecuteIoFunction(XPS, System.Collections.Generic.IReadOnlyList<string>) |
| ExecuteRawCommand | MethodDeclaration | L389–408 | string Drilling.Common.Motion.CXpsComm.ExecuteRawCommand(XPS, string) |
| ExecuteStatus | LocalFunctionStatement | L396–401 | string ExecuteStatus(XPS) |
| ExecuteSockets | LocalFunctionStatement | L403–407 | string ExecuteSockets(XPS) |
| CloseApi | MethodDeclaration | L410–429 | void Drilling.Common.Motion.CXpsComm.CloseApi() |
| CheckResult | MethodDeclaration | L431–451 | void Drilling.Common.Motion.CXpsComm.CheckResult(XPS, int, string) |
| ReadDouble | MethodDeclaration | L453–461 | double Drilling.Common.Motion.CXpsComm.ReadDouble(System.Collections.Generic.IReadOnlyList<string>, int, string) |
| ExecutePriorityStop | MethodDeclaration | L463–492 | System.Threading.Tasks.Task<string> Drilling.Common.Motion.CXpsComm.ExecutePriorityStop(string, System.Threading.CancellationToken) |
| SelectValue | LocalFunctionStatement | L466–469 | string SelectValue() |
| SelectAggregateexception | LocalFunctionStatement | L471–474 | System.AggregateException? SelectAggregateexception(System.Threading.Tasks.Task<string>) |
| BeginCommandDiagnostic | MethodDeclaration | L494–505 | long Drilling.Common.Motion.CXpsComm.BeginCommandDiagnostic(string) |
| CompletePrimaryCommand | MethodDeclaration | L507–520 | void Drilling.Common.Motion.CXpsComm.CompletePrimaryCommand(long, string) |
| FailPrimaryCommand | MethodDeclaration | L522–543 | string Drilling.Common.Motion.CXpsComm.FailPrimaryCommand(long, System.Exception) |
| IsConnectionAlive | MethodDeclaration | L545–561 | bool Drilling.Common.Motion.CXpsComm.IsConnectionAlive() |
| CompletePriorityStop | MethodDeclaration | L563–575 | void Drilling.Common.Motion.CXpsComm.CompletePriorityStop(long, string) |
| FailPriorityStop | MethodDeclaration | L577–592 | string Drilling.Common.Motion.CXpsComm.FailPriorityStop(long, System.Exception) |
| CreateErrorResponse | MethodDeclaration | L594–597 | string Drilling.Common.Motion.CXpsComm.CreateErrorResponse(System.Exception) |
| CreateErrorResponse | MethodDeclaration | L599–603 | string Drilling.Common.Motion.CXpsComm.CreateErrorResponse(string) |
| ThrowIfPriorityStopOccurred | MethodDeclaration | L605–611 | void Drilling.Common.Motion.CXpsComm.ThrowIfPriorityStopOccurred(long) |
| SetPrimaryConnected | MethodDeclaration | L613–620 | void Drilling.Common.Motion.CXpsComm.SetPrimaryConnected() |
| SetPrimaryState | MethodDeclaration | L622–628 | void Drilling.Common.Motion.CXpsComm.SetPrimaryState(Drilling.Common.Interface.EN_COMM_STATE) |
| SetPrimaryError | MethodDeclaration | L630–636 | void Drilling.Common.Motion.CXpsComm.SetPrimaryError(System.Exception) |
| ExecutePriorityStopCore | MethodDeclaration | L638–662 | string Drilling.Common.Motion.CXpsComm.ExecutePriorityStopCore(string) |
| IsPriorityStopCommand | MethodDeclaration | L664–674 | bool Drilling.Common.Motion.CXpsComm.IsPriorityStopCommand(string) |
| StopJogAndDisable | MethodDeclaration | L676–735 | void Drilling.Common.Motion.CXpsComm.StopJogAndDisable(XPS, string, string) |
| DisableJogBacklashIfNeeded | MethodDeclaration | L737–746 | void Drilling.Common.Motion.CXpsComm.DisableJogBacklashIfNeeded(XPS, string) |
| RestoreJogBacklash | MethodDeclaration | L748–772 | void Drilling.Common.Motion.CXpsComm.RestoreJogBacklash(XPS, string) |
| IsGroupMotionIdle | MethodDeclaration | L774–780 | bool Drilling.Common.Motion.CXpsComm.IsGroupMotionIdle(XPS, string) |
| IsGroupJogging | MethodDeclaration | L782–787 | bool Drilling.Common.Motion.CXpsComm.IsGroupJogging(XPS, string) |
| ReadGroupStatusText | MethodDeclaration | L789–794 | string Drilling.Common.Motion.CXpsComm.ReadGroupStatusText(XPS, string) |
| IsNotInitializedStatus | MethodDeclaration | L796–799 | bool Drilling.Common.Motion.CXpsComm.IsNotInitializedStatus(string) |
| IsDisabledStatus | MethodDeclaration | L801–804 | bool Drilling.Common.Motion.CXpsComm.IsDisabledStatus(string) |
| ReadPositiveDouble | MethodDeclaration | L806–815 | double Drilling.Common.Motion.CXpsComm.ReadPositiveDouble(System.Collections.Generic.IReadOnlyList<string>, int, string) |
| ReadRequiredFirst | MethodDeclaration | L817–825 | double Drilling.Common.Motion.CXpsComm.ReadRequiredFirst(double[]?, string) |
| ParseDigitalIoAddress | MethodDeclaration | L827–844 | (string GpioName, int BitNo) Drilling.Common.Motion.CXpsComm.ParseDigitalIoAddress(string) |
| SanitizeResponseText | MethodDeclaration | L846–849 | string Drilling.Common.Motion.CXpsComm.SanitizeResponseText(string) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `MoveReadTimeoutMs` · L15–15

[Drilling.Common/Motion/XPS/CXpsComm.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L15-L15)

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

[Drilling.Common/Motion/XPS/CXpsComm.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L16-L16)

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

[Drilling.Common/Motion/XPS/CXpsComm.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L17-L17)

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

[Drilling.Common/Motion/XPS/CXpsComm.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L18-L18)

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

[Drilling.Common/Motion/XPS/CXpsComm.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L20-L20)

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

[Drilling.Common/Motion/XPS/CXpsComm.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L21-L21)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CXpsComm._autoReconnectSuppressed |
| 접근/수식자 | Private / private, volatile |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_nextConnectAt` · L22–22

[Drilling.Common/Motion/XPS/CXpsComm.cs:22–22](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L22-L22)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.Common.Motion.CXpsComm._nextConnectAt |
| 접근/수식자 | Private / private |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_diagnosticSequence` · L23–23

[Drilling.Common/Motion/XPS/CXpsComm.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L23-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.Common.Motion.CXpsComm._diagnosticSequence |
| 접근/수식자 | Private / private |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lastAppliedDiagnosticSequence` · L24–24

[Drilling.Common/Motion/XPS/CXpsComm.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L24-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.Common.Motion.CXpsComm._lastAppliedDiagnosticSequence |
| 접근/수식자 | Private / private |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_priorityStopGeneration` · L25–25

[Drilling.Common/Motion/XPS/CXpsComm.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L25-L25)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.Common.Motion.CXpsComm._priorityStopGeneration |
| 접근/수식자 | Private / private |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_api` · L26–26

[Drilling.Common/Motion/XPS/CXpsComm.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L26-L26)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | XPS? Drilling.Common.Motion.CXpsComm._api |
| 접근/수식자 | Private / private |
| 반환/값 타입 | XPS? |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResetAutoReconnectPolicy` · L28–32

[Drilling.Common/Motion/XPS/CXpsComm.cs:28–32](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L28-L32)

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

[Drilling.Common/Motion/XPS/CXpsComm.cs:34–34](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L34-L34)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CXpsComm.SuppressAutoReconnect() |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:79–79](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L79-L79) | SuppressAutoReconnect | True |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 34 | assignment | 값을 대상에 대입합니다: _autoReconnectSuppressed = true |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsOnline` · L36–36

[Drilling.Common/Motion/XPS/CXpsComm.cs:36–36](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L36-L36)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CXpsComm.IsOnline |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CanConnect` · L37–37

[Drilling.Common/Motion/XPS/CXpsComm.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L37-L37)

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

[Drilling.Common/Motion/XPS/CXpsComm.cs:39–73](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L39-L73)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:102–102](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L102-L102) | Connect | True |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 41 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 45 | _commLock.WaitAsync(cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 45 | _commLock.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 52 | Task.Run(() => { if (!CanConnect) return; try { ConnectLocked(); Interlocked.Exchange(ref _nextConnectAt, 0); } catch (Exception ex) { CloseApi(); Interlocked.Exchange(ref _nextConnectAt, Environment.TickCount64 + AutoReconnectIntervalMs); SetPrimaryError(ex); } }, cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 52 | Task.Run | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Run(System.Action, System.Threading.CancellationToken) |
| 58 | ConnectLocked | resolved | void Drilling.Common.Motion.CXpsComm.ConnectLocked() · Drilling.Common/Motion/XPS/CXpsComm.cs:169 |
| 59 | Interlocked.Exchange | resolved | long System.Threading.Interlocked.Exchange(ref long, long) |
| 63 | CloseApi | resolved | void Drilling.Common.Motion.CXpsComm.CloseApi() · Drilling.Common/Motion/XPS/CXpsComm.cs:410 |
| 64 | Interlocked.Exchange | resolved | long System.Threading.Interlocked.Exchange(ref long, long) |
| 65 | SetPrimaryError | resolved | void Drilling.Common.Motion.CXpsComm.SetPrimaryError(System.Exception) · Drilling.Common/Motion/XPS/CXpsComm.cs:630 |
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

### MethodDeclaration `Disconnect` · L75–90

[Drilling.Common/Motion/XPS/CXpsComm.cs:75–90](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L75-L90)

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
| 79 | SuppressAutoReconnect | resolved · 동적 구현 선택 가능 | void Drilling.Common.Motion.CXpsComm.SuppressAutoReconnect() · Drilling.Common/Motion/XPS/CXpsComm.cs:34 |
| 80 | _commLock.WaitAsync().ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 80 | _commLock.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync() |
| 83 | Task.Run(CloseApi).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 83 | Task.Run | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Run(System.Action) |
| 84 | SetPrimaryState | resolved | void Drilling.Common.Motion.CXpsComm.SetPrimaryState(Drilling.Common.Interface.EN_COMM_STATE) · Drilling.Common/Motion/XPS/CXpsComm.cs:622 |
| 88 | _commLock.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SuppressAutoReconnect() |
| 80 | await | 비동기 완료를 기다립니다: await _commLock.WaitAsync().ConfigureAwait(false) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _commLock.WaitAsync().ConfigureAwait(false) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _commLock.WaitAsync() |
| 81 | try | 예외 처리 범위입니다: try |
| 83 | await | 비동기 완료를 기다립니다: await Task.Run(CloseApi).ConfigureAwait(false) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(CloseApi).ConfigureAwait(false) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(CloseApi) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetPrimaryState(EN_COMM_STATE.Offline) |
| 86 | finally | 종료 정리 구간입니다: finally |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _commLock.Release() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Disconnect"]
 N0["L81 try"]
 M -->|포함| N0
 N1["L86 finally"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Execute` · L92–118

[Drilling.Common/Motion/XPS/CXpsComm.cs:92–118](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L92-L118)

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
| 94 | Volatile.Read | resolved | long System.Threading.Volatile.Read(ref readonly long) |
| 95 | IsPriorityStopCommand | resolved | bool Drilling.Common.Motion.CXpsComm.IsPriorityStopCommand(string) · Drilling.Common/Motion/XPS/CXpsComm.cs:664 |
| 97 | Interlocked.Increment | resolved | long System.Threading.Interlocked.Increment(ref long) |
| 98 | ExecutePriorityStop(function, cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<string> System.Threading.Tasks.Task<string>.ConfigureAwait(bool) |
| 98 | ExecutePriorityStop | resolved | System.Threading.Tasks.Task<string> Drilling.Common.Motion.CXpsComm.ExecutePriorityStop(string, System.Threading.CancellationToken) · Drilling.Common/Motion/XPS/CXpsComm.cs:463 |
| 102 | Connect(cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 102 | Connect | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task Drilling.Common.Motion.CXpsComm.Connect(System.Threading.CancellationToken) · Drilling.Common/Motion/XPS/CXpsComm.cs:39 |
| 104 | _commLock.WaitAsync(cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 104 | _commLock.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 108 | CreateErrorResponse | resolved | string Drilling.Common.Motion.CXpsComm.CreateErrorResponse(string) · Drilling.Common/Motion/XPS/CXpsComm.cs:599 |
| 110 | Task.Run( () => ExecuteLocked(function, observedStopGeneration, cancellationToken), cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<string> System.Threading.Tasks.Task<string>.ConfigureAwait(bool) |
| 110 | Task.Run | resolved | System.Threading.Tasks.Task<string> System.Threading.Tasks.Task.Run<string>(System.Func<string>, System.Threading.CancellationToken) |
| 111 | ExecuteLocked | resolved | string Drilling.Common.Motion.CXpsComm.ExecuteLocked(string, long, System.Threading.CancellationToken) · Drilling.Common/Motion/XPS/CXpsComm.cs:120 |
| 116 | _commLock.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Read(ref _priorityStopGeneration) |
| 94 | local-declaration | 지역 변수를 선언합니다: var observedStopGeneration = Volatile.Read(ref _priorityStopGeneration); |
| 94 | variable-initializer | 변수의 초기값을 지정합니다: observedStopGeneration = Volatile.Read(ref _priorityStopGeneration) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsPriorityStopCommand(function) |
| 95 | if | 조건에 따라 분기합니다: if (IsPriorityStopCommand(function)) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.Increment(ref _priorityStopGeneration) |
| 98 | await | 비동기 완료를 기다립니다: await ExecutePriorityStop(function, cancellationToken).ConfigureAwait(false) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecutePriorityStop(function, cancellationToken).ConfigureAwait(false) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecutePriorityStop(function, cancellationToken) |
| 98 | return | 호출자에게 값 또는 제어를 반환합니다: return await ExecutePriorityStop(function, cancellationToken).ConfigureAwait(false); |
| 101 | if | 조건에 따라 분기합니다: if (!IsOnline) |
| 102 | await | 비동기 완료를 기다립니다: await Connect(cancellationToken).ConfigureAwait(false) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Connect(cancellationToken).ConfigureAwait(false) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Connect(cancellationToken) |
| 104 | await | 비동기 완료를 기다립니다: await _commLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _commLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _commLock.WaitAsync(cancellationToken) |
| 105 | try | 예외 처리 범위입니다: try |
| 107 | if | 조건에 따라 분기합니다: if (_autoReconnectSuppressed &#124;&#124; !IsOnline) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateErrorResponse("XPS primary connection is offline.") |
| 108 | return | 호출자에게 값 또는 제어를 반환합니다: return CreateErrorResponse("XPS primary connection is offline."); |
| 110 | await | 비동기 완료를 기다립니다: await Task.Run( () => ExecuteLocked(function, observedStopGeneration, cancellationToken), cancellationToken).ConfigureAwait(false) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run( () => ExecuteLocked(function, observedStopGeneration, cancellationToken), cancellationToken).ConfigureAwait(false) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run( () => ExecuteLocked(function, observedStopGeneration, cancellationToken), cancellationToken) |
| 110 | return | 호출자에게 값 또는 제어를 반환합니다: return await Task.Run( () => ExecuteLocked(function, observedStopGeneration, cancellationToken), cancellationToken).ConfigureAwait(false); |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteLocked(function, observedStopGeneration, cancellationToken) |
| 114 | finally | 종료 정리 구간입니다: finally |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _commLock.Release() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Execute"]
 N0["L95 if"]
 M -->|포함| N0
 N1["L101 if"]
 M -->|포함| N1
 N2["L105 try"]
 M -->|포함| N2
 N3["L107 if"]
 N2 -->|포함| N3
 N4["L114 finally"]
 N2 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteLocked` · L120–167

[Drilling.Common/Motion/XPS/CXpsComm.cs:120–167](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L120-L167)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:111–111](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L111-L111) | ExecuteLocked | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 122 | Volatile.Read | resolved | long System.Threading.Volatile.Read(ref readonly long) |
| 123 | CreateErrorResponse | resolved | string Drilling.Common.Motion.CXpsComm.CreateErrorResponse(string) · Drilling.Common/Motion/XPS/CXpsComm.cs:599 |
| 125 | BeginCommandDiagnostic | resolved | long Drilling.Common.Motion.CXpsComm.BeginCommandDiagnostic(string) · Drilling.Common/Motion/XPS/CXpsComm.cs:494 |
| 128 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 137 | ValidateCommand | resolved | void ValidateCommand() · Drilling.Common/Motion/XPS/CXpsComm.cs:129 |
| 138 | function.EndsWith | resolved | bool string.EndsWith(string, System.StringComparison) |
| 139 | function.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 140 | function.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 143 | api.SetTimeout | unresolved | None |
| 148 | ExecuteXpsFunction | resolved | string Drilling.Common.Motion.CXpsComm.ExecuteXpsFunction(XPS, string, System.Threading.CancellationToken, System.Action?) · Drilling.Common/Motion/XPS/CXpsComm.cs:183 |
| 153 | api.SetTimeout | unresolved | None |
| 156 | CompletePrimaryCommand | resolved | void Drilling.Common.Motion.CXpsComm.CompletePrimaryCommand(long, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:507 |
| 165 | FailPrimaryCommand | resolved | string Drilling.Common.Motion.CXpsComm.FailPrimaryCommand(long, System.Exception) · Drilling.Common/Motion/XPS/CXpsComm.cs:522 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Read(ref _priorityStopGeneration) |
| 122 | if | 조건에 따라 분기합니다: if (observedStopGeneration != Volatile.Read(ref _priorityStopGeneration)) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateErrorResponse("XPS command invalidated by priority stop.") |
| 123 | return | 호출자에게 값 또는 제어를 반환합니다: return CreateErrorResponse("XPS command invalidated by priority stop."); |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BeginCommandDiagnostic(function) |
| 125 | local-declaration | 지역 변수를 선언합니다: var diagnosticSequence = BeginCommandDiagnostic(function); |
| 125 | variable-initializer | 변수의 초기값을 지정합니다: diagnosticSequence = BeginCommandDiagnostic(function) |
| 126 | try | 예외 처리 범위입니다: try |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("XPS primary connection is offline.") |
| 128 | local-declaration | 지역 변수를 선언합니다: var api = _api ?? throw new InvalidOperationException("XPS primary connection is offline."); |
| 128 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("XPS primary connection is offline.") |
| 128 | variable-initializer | 변수의 초기값을 지정합니다: api = _api ?? throw new InvalidOperationException("XPS primary connection is offline.") |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateCommand() |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: function.EndsWith(":HOME", StringComparison.OrdinalIgnoreCase) |
| 138 | local-declaration | 지역 변수를 선언합니다: var isMove = function.EndsWith(":HOME", StringComparison.OrdinalIgnoreCase) &#124;&#124; function.Contains(":MOVE_ABS:", StringComparison.OrdinalIgnoreCase) &#124;&#124; function.Contains(":MOVE_REL:", StringComparison.OrdinalIgnoreCase); |
| 138 | variable-initializer | 변수의 초기값을 지정합니다: isMove = function.EndsWith(":HOME", StringComparison.OrdinalIgnoreCase) &#124;&#124; function.Contains(":MOVE_ABS:", StringComparison.OrdinalIgnoreCase) &#124;&#124; function.Contains(":MOVE_REL:", StringComparison.OrdinalIgnoreCase) |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: function.Contains(":MOVE_ABS:", StringComparison.OrdinalIgnoreCase) |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: function.Contains(":MOVE_REL:", StringComparison.OrdinalIgnoreCase) |
| 141 | conditional-expression | 조건에 따라 결과식을 선택합니다: Option.TimeoutMs > 0 ? Option.TimeoutMs : 3000 |
| 141 | local-declaration | 지역 변수를 선언합니다: var commandTimeoutMs = Option.TimeoutMs > 0 ? Option.TimeoutMs : 3000; |
| 141 | variable-initializer | 변수의 초기값을 지정합니다: commandTimeoutMs = Option.TimeoutMs > 0 ? Option.TimeoutMs : 3000 |
| 142 | if | 조건에 따라 분기합니다: if (isMove) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.SetTimeout(commandTimeoutMs, MoveReadTimeoutMs) |
| 145 | local-declaration | 지역 변수를 선언합니다: string response; |
| 146 | try | 예외 처리 범위입니다: try |
| 148 | assignment | 값을 대상에 대입합니다: response = ExecuteXpsFunction(api, function, cancellationToken, ValidateCommand) |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteXpsFunction(api, function, cancellationToken, ValidateCommand) |
| 150 | finally | 종료 정리 구간입니다: finally |
| 152 | if | 조건에 따라 분기합니다: if (isMove) |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.SetTimeout(commandTimeoutMs, commandTimeoutMs) |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CompletePrimaryCommand(diagnosticSequence, response) |
| 157 | return | 호출자에게 값 또는 제어를 반환합니다: return response; |
| 159 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) when (cancellationToken.IsCancellationRequested) |
| 161 | throw | 예외를 발생/전달합니다: throw; |
| 163 | catch | 지정 예외를 처리합니다: catch (Exception ex) |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FailPrimaryCommand(diagnosticSequence, ex) |
| 165 | return | 호출자에게 값 또는 제어를 반환합니다: return FailPrimaryCommand(diagnosticSequence, ex); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteLocked"]
 N0["L122 if"]
 M -->|포함| N0
 N1["L126 try"]
 M -->|포함| N1
 N2["L142 if"]
 N1 -->|포함| N2
 N3["L146 try"]
 N1 -->|포함| N3
 N4["L150 finally"]
 N3 -->|포함| N4
 N5["L152 if"]
 N4 -->|포함| N5
 N6["L159 catch"]
 N1 -->|포함| N6
 N7["L163 catch"]
 N1 -->|포함| N7
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ValidateCommand` · L129–135

[Drilling.Common/Motion/XPS/CXpsComm.cs:129–135](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L129-L135)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void ValidateCommand() |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:137–137](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L137-L137) | ValidateCommand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 131 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 132 | ThrowIfPriorityStopOccurred | resolved | void Drilling.Common.Motion.CXpsComm.ThrowIfPriorityStopOccurred(long) · Drilling.Common/Motion/XPS/CXpsComm.cs:605 |
| 134 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ThrowIfPriorityStopOccurred(observedStopGeneration) |
| 133 | if | 조건에 따라 분기합니다: if (_autoReconnectSuppressed) |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("XPS interface was disconnected.") |
| 134 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("XPS interface was disconnected."); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ValidateCommand"]
 N0["L133 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ConnectLocked` · L169–181

[Drilling.Common/Motion/XPS/CXpsComm.cs:169–181](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L169-L181)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CXpsComm.ConnectLocked() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L58-L58) | ConnectLocked | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 171 | CloseApi | resolved | void Drilling.Common.Motion.CXpsComm.CloseApi() · Drilling.Common/Motion/XPS/CXpsComm.cs:410 |
| 172 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 174 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 177 | new XPS | unresolved | None |
| 178 | _api.OpenInstrument | unresolved | None |
| 179 | CheckResult | candidate | OverloadResolutionFailure |
| 180 | SetPrimaryConnected | resolved | void Drilling.Common.Motion.CXpsComm.SetPrimaryConnected() · Drilling.Common/Motion/XPS/CXpsComm.cs:613 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CloseApi() |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(Option.RemoteAddress) |
| 172 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(Option.RemoteAddress) &#124;&#124; Option.Port <= 0) |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("XPS endpoint is invalid.") |
| 174 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("XPS endpoint is invalid."); |
| 177 | assignment | 값을 대상에 대입합니다: _api = new XPS() |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new XPS() |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _api.OpenInstrument(Option.RemoteAddress, Option.Port, Option.TimeoutMs) |
| 178 | local-declaration | 지역 변수를 선언합니다: var result = _api.OpenInstrument(Option.RemoteAddress, Option.Port, Option.TimeoutMs); |
| 178 | variable-initializer | 변수의 초기값을 지정합니다: result = _api.OpenInstrument(Option.RemoteAddress, Option.Port, Option.TimeoutMs) |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(_api, result, "OpenInstrument") |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetPrimaryConnected() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ConnectLocked"]
 N0["L172 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteXpsFunction` · L183–198

[Drilling.Common/Motion/XPS/CXpsComm.cs:183–198](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L183-L198)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:148–148](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L148-L148) | ExecuteXpsFunction | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:649–649](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L649-L649) | ExecuteXpsFunction | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 185 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 186 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |
| 187 | function.Split | resolved | string[] string.Split(char, System.StringSplitOptions) |
| 188 | tokens[0].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 190 | ExecuteRawCommand | resolved | string Drilling.Common.Motion.CXpsComm.ExecuteRawCommand(XPS, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:389 |
| 193 | tokens[1].ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 195 | ExecuteAxisFunction | resolved | string Drilling.Common.Motion.CXpsComm.ExecuteAxisFunction(XPS, System.Collections.Generic.IReadOnlyList<string>, System.Threading.CancellationToken, System.Action?) · Drilling.Common/Motion/XPS/CXpsComm.cs:200 |
| 196 | ExecuteIoFunction | resolved | string Drilling.Common.Motion.CXpsComm.ExecuteIoFunction(XPS, System.Collections.Generic.IReadOnlyList<string>) · Drilling.Common/Motion/XPS/CXpsComm.cs:362 |
| 197 | ExecuteRawCommand | resolved | string Drilling.Common.Motion.CXpsComm.ExecuteRawCommand(XPS, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:389 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke() |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: function.Split(':', StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries) |
| 187 | local-declaration | 지역 변수를 선언합니다: var tokens = function.Split(':', StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries); |
| 187 | variable-initializer | 변수의 초기값을 지정합니다: tokens = function.Split(':', StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries) |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[0].Equals("XPS", StringComparison.OrdinalIgnoreCase) |
| 188 | if | 조건에 따라 분기합니다: if (tokens.Length < 2 &#124;&#124; !tokens[0].Equals("XPS", StringComparison.OrdinalIgnoreCase)) |
| 190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteRawCommand(api, function) |
| 190 | return | 호출자에게 값 또는 제어를 반환합니다: return ExecuteRawCommand(api, function); |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[1].ToUpperInvariant() |
| 193 | return | 호출자에게 값 또는 제어를 반환합니다: return tokens[1].ToUpperInvariant() switch { "AXIS" => ExecuteAxisFunction(api, tokens, cancellationToken, validateCommandGeneration), "IO" => ExecuteIoFunction(api, tokens), _ => ExecuteRawCommand(api, function)}; |
| 193 | switch-expression | 값별 결과식을 선택합니다: tokens[1].ToUpperInvariant() switch { "AXIS" => ExecuteAxisFunction(api, tokens, cancellationToken, validateCommandGeneration), "IO" => ExecuteIoFunction(api, tokens), _ => ExecuteRawCommand(api, function)} |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxisFunction(api, tokens, cancellationToken, validateCommandGeneration) |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteIoFunction(api, tokens) |
| 197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteRawCommand(api, function) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteXpsFunction"]
 N0["L188 if"]
 M -->|포함| N0
 N1["L193 switch-expression"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteAxisFunction` · L200–323

[Drilling.Common/Motion/XPS/CXpsComm.cs:200–323](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L200-L323)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:195–195](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L195-L195) | ExecuteAxisFunction | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 204 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 210 | tokens[commandIndex].ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 211 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 212 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |
| 216 | ReadGroupStatusText | resolved | string Drilling.Common.Motion.CXpsComm.ReadGroupStatusText(XPS, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:789 |
| 217 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |
| 218 | IsNotInitializedStatus | resolved | bool Drilling.Common.Motion.CXpsComm.IsNotInitializedStatus(string) · Drilling.Common/Motion/XPS/CXpsComm.cs:796 |
| 220 | CheckResult | candidate | OverloadResolutionFailure |
| 220 | api.GroupInitialize | unresolved | None |
| 221 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |
| 224 | CheckResult | candidate | OverloadResolutionFailure |
| 224 | api.GroupMotionEnable | unresolved | None |
| 227 | ReadGroupStatusText | resolved | string Drilling.Common.Motion.CXpsComm.ReadGroupStatusText(XPS, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:789 |
| 228 | IsNotInitializedStatus | resolved | bool Drilling.Common.Motion.CXpsComm.IsNotInitializedStatus(string) · Drilling.Common/Motion/XPS/CXpsComm.cs:796 |
| 228 | IsDisabledStatus | resolved | bool Drilling.Common.Motion.CXpsComm.IsDisabledStatus(string) · Drilling.Common/Motion/XPS/CXpsComm.cs:801 |
| 230 | CheckResult | candidate | OverloadResolutionFailure |
| 230 | api.GroupMotionDisable | unresolved | None |
| 235 | ReadGroupStatusText | resolved | string Drilling.Common.Motion.CXpsComm.ReadGroupStatusText(XPS, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:789 |
| 236 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |
| 237 | IsNotInitializedStatus | resolved | bool Drilling.Common.Motion.CXpsComm.IsNotInitializedStatus(string) · Drilling.Common/Motion/XPS/CXpsComm.cs:796 |
| 239 | CheckResult | candidate | OverloadResolutionFailure |
| 239 | api.GroupInitialize | unresolved | None |
| 240 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |
| 243 | CheckResult | candidate | OverloadResolutionFailure |
| 243 | api.GroupHomeSearch | unresolved | None |
| 246 | CheckResult | candidate | OverloadResolutionFailure |
| 246 | api.GroupMoveAbsolute | unresolved | None |
| 246 | ReadDouble | resolved | double Drilling.Common.Motion.CXpsComm.ReadDouble(System.Collections.Generic.IReadOnlyList<string>, int, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:453 |
| 249 | CheckResult | candidate | OverloadResolutionFailure |
| 249 | api.GroupMoveRelative | unresolved | None |
| 249 | ReadDouble | resolved | double Drilling.Common.Motion.CXpsComm.ReadDouble(System.Collections.Generic.IReadOnlyList<string>, int, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:453 |
| 252 | CheckResult | candidate | OverloadResolutionFailure |
| 252 | api.PositionerSGammaVelocityAndAccelerationSet | unresolved | None |
| 252 | ReadPositiveDouble | resolved | double Drilling.Common.Motion.CXpsComm.ReadPositiveDouble(System.Collections.Generic.IReadOnlyList<string>, int, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:806 |
| 252 | ReadPositiveDouble | resolved | double Drilling.Common.Motion.CXpsComm.ReadPositiveDouble(System.Collections.Generic.IReadOnlyList<string>, int, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:806 |
| 255 | ReadDouble | resolved | double Drilling.Common.Motion.CXpsComm.ReadDouble(System.Collections.Generic.IReadOnlyList<string>, int, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:453 |
| 256 | ReadPositiveDouble | resolved | double Drilling.Common.Motion.CXpsComm.ReadPositiveDouble(System.Collections.Generic.IReadOnlyList<string>, int, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:806 |
| 257 | Math.Abs | resolved | double System.Math.Abs(double) |
| 259 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 264 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |
| 265 | DisableJogBacklashIfNeeded | resolved | void Drilling.Common.Motion.CXpsComm.DisableJogBacklashIfNeeded(XPS, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:737 |
| 266 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 267 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |
| 268 | IsGroupJogging | resolved | bool Drilling.Common.Motion.CXpsComm.IsGroupJogging(XPS, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:782 |
| 270 | CheckResult | candidate | OverloadResolutionFailure |
| 270 | api.GroupJogModeEnable | unresolved | None |
| 272 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 273 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |
| 274 | CheckResult | candidate | OverloadResolutionFailure |
| 274 | api.GroupJogParametersSet | unresolved | None |
| 275 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 276 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |
| 282 | StopJogAndDisable | resolved | void Drilling.Common.Motion.CXpsComm.StopJogAndDisable(XPS, string, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:676 |
| 286 | new AggregateException | resolved | System.AggregateException.AggregateException(string?, params System.Exception[]) |
| 294 | StopJogAndDisable | resolved | void Drilling.Common.Motion.CXpsComm.StopJogAndDisable(XPS, string, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:676 |
| 297 | CheckResult | candidate | OverloadResolutionFailure |
| 297 | api.GroupMoveAbort | unresolved | None |
| 298 | _jogBacklashRestore.ContainsKey | resolved | bool System.Collections.Concurrent.ConcurrentDictionary<string, byte>.ContainsKey(string) |
| 299 | StopJogAndDisable | resolved | void Drilling.Common.Motion.CXpsComm.StopJogAndDisable(XPS, string, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:676 |
| 302 | CheckResult | candidate | OverloadResolutionFailure |
| 302 | api.GroupInitialize | unresolved | None |
| 308 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 309 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |
| 312 | ReadAxisFeedback | resolved | string Drilling.Common.Motion.CXpsComm.ReadAxisFeedback(XPS, string, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:325 |
| 314 | ex.Message.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 316 | cancellationToken.WaitHandle.WaitOne | resolved · 동적 구현 선택 가능 | bool System.Threading.WaitHandle.WaitOne(int) |
| 317 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 321 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 202 | if | 조건에 따라 분기합니다: if (tokens.Count < 5) |
| 204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("XPS axis command is invalid.") |
| 204 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("XPS axis command is invalid."); |
| 207 | local-declaration | 지역 변수를 선언합니다: var axisName = tokens[3]; |
| 207 | variable-initializer | 변수의 초기값을 지정합니다: axisName = tokens[3] |
| 208 | conditional-expression | 조건에 따라 결과식을 선택합니다: tokens.Count >= 6 ? tokens[4] : axisName |
| 208 | local-declaration | 지역 변수를 선언합니다: var groupName = tokens.Count >= 6 ? tokens[4] : axisName; |
| 208 | variable-initializer | 변수의 초기값을 지정합니다: groupName = tokens.Count >= 6 ? tokens[4] : axisName |
| 209 | conditional-expression | 조건에 따라 결과식을 선택합니다: tokens.Count >= 6 ? 5 : 4 |
| 209 | local-declaration | 지역 변수를 선언합니다: var commandIndex = tokens.Count >= 6 ? 5 : 4; |
| 209 | variable-initializer | 변수의 초기값을 지정합니다: commandIndex = tokens.Count >= 6 ? 5 : 4 |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[commandIndex].ToUpperInvariant() |
| 210 | local-declaration | 지역 변수를 선언합니다: var command = tokens[commandIndex].ToUpperInvariant(); |
| 210 | variable-initializer | 변수의 초기값을 지정합니다: command = tokens[commandIndex].ToUpperInvariant() |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke() |
| 213 | switch | 값에 따라 분기합니다: switch (command) |
| 215 | case | 분기값/패턴의 구간입니다: case "SERVO_ON": |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadGroupStatusText(api, groupName) |
| 216 | local-declaration | 지역 변수를 선언합니다: var servoOnStatusText = ReadGroupStatusText(api, groupName); |
| 216 | variable-initializer | 변수의 초기값을 지정합니다: servoOnStatusText = ReadGroupStatusText(api, groupName) |
| 217 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke() |
| 218 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsNotInitializedStatus(servoOnStatusText) |
| 218 | if | 조건에 따라 분기합니다: if (IsNotInitializedStatus(servoOnStatusText)) |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupInitialize(groupName, out var servoOnInitError), servoOnInitError) |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupInitialize(groupName, out var servoOnInitError) |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke() |
| 224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupMotionEnable(groupName, out var servoOnError), servoOnError) |
| 224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupMotionEnable(groupName, out var servoOnError) |
| 225 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{axisName}:SERVO_ON"; |
| 226 | case | 분기값/패턴의 구간입니다: case "SERVO_OFF": |
| 227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadGroupStatusText(api, groupName) |
| 227 | local-declaration | 지역 변수를 선언합니다: var servoOffStatusText = ReadGroupStatusText(api, groupName); |
| 227 | variable-initializer | 변수의 초기값을 지정합니다: servoOffStatusText = ReadGroupStatusText(api, groupName) |
| 228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsNotInitializedStatus(servoOffStatusText) |
| 228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsDisabledStatus(servoOffStatusText) |
| 228 | if | 조건에 따라 분기합니다: if (!IsNotInitializedStatus(servoOffStatusText) && !IsDisabledStatus(servoOffStatusText)) |
| 230 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupMotionDisable(groupName, out var servoOffError), servoOffError) |
| 230 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupMotionDisable(groupName, out var servoOffError) |
| 233 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{axisName}:SERVO_OFF"; |
| 234 | case | 분기값/패턴의 구간입니다: case "HOME": |
| 235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadGroupStatusText(api, groupName) |
| 235 | local-declaration | 지역 변수를 선언합니다: var homeStatusText = ReadGroupStatusText(api, groupName); |
| 235 | variable-initializer | 변수의 초기값을 지정합니다: homeStatusText = ReadGroupStatusText(api, groupName) |
| 236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke() |
| 237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsNotInitializedStatus(homeStatusText) |
| 237 | if | 조건에 따라 분기합니다: if (IsNotInitializedStatus(homeStatusText)) |
| 239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupInitialize(groupName, out var initializeError), initializeError) |
| 239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupInitialize(groupName, out var initializeError) |
| 240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke() |
| 243 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupHomeSearch(groupName, out var homeError), homeError) |
| 243 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupHomeSearch(groupName, out var homeError) |
| 244 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{axisName}:HOME"; |
| 245 | case | 분기값/패턴의 구간입니다: case "MOVE_ABS": |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupMoveAbsolute(groupName, [ReadDouble(tokens, commandIndex + 1, "MOVE_ABS")], 1, out var moveAbsError), moveAbsError) |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupMoveAbsolute(groupName, [ReadDouble(tokens, commandIndex + 1, "MOVE_ABS")], 1, out var moveAbsError) |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(tokens, commandIndex + 1, "MOVE_ABS") |
| 247 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{axisName}:MOVE_ABS"; |
| 248 | case | 분기값/패턴의 구간입니다: case "MOVE_REL": |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupMoveRelative(groupName, [ReadDouble(tokens, commandIndex + 1, "MOVE_REL")], 1, out var moveRelError), moveRelError) |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupMoveRelative(groupName, [ReadDouble(tokens, commandIndex + 1, "MOVE_REL")], 1, out var moveRelError) |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(tokens, commandIndex + 1, "MOVE_REL") |
| 250 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{axisName}:MOVE_REL"; |
| 251 | case | 분기값/패턴의 구간입니다: case "SET_PROFILE": |
| 252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.PositionerSGammaVelocityAndAccelerationSet(axisName, ReadPositiveDouble(tokens, commandIndex + 1, "SET_PROFILE VELOCITY"), ReadPositiveDouble(tokens, commandIndex + 2, "SET_PROFILE ACCELERATION"), ou… |
| 252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.PositionerSGammaVelocityAndAccelerationSet(axisName, ReadPositiveDouble(tokens, commandIndex + 1, "SET_PROFILE VELOCITY"), ReadPositiveDouble(tokens, commandIndex + 2, "SET_PROFILE ACCELERATION"), out var profileErro… |
| 252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadPositiveDouble(tokens, commandIndex + 1, "SET_PROFILE VELOCITY") |
| 252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadPositiveDouble(tokens, commandIndex + 2, "SET_PROFILE ACCELERATION") |
| 253 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{axisName}:SET_PROFILE"; |
| 254 | case | 분기값/패턴의 구간입니다: case "JOG": |
| 255 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(tokens, commandIndex + 1, "JOG VELOCITY") |
| 255 | local-declaration | 지역 변수를 선언합니다: var jogVelocity = ReadDouble(tokens, commandIndex + 1, "JOG VELOCITY"); |
| 255 | variable-initializer | 변수의 초기값을 지정합니다: jogVelocity = ReadDouble(tokens, commandIndex + 1, "JOG VELOCITY") |
| 256 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadPositiveDouble(tokens, commandIndex + 2, "JOG ACCELERATION") |
| 256 | local-declaration | 지역 변수를 선언합니다: var jogAcceleration = ReadPositiveDouble(tokens, commandIndex + 2, "JOG ACCELERATION"); |
| 256 | variable-initializer | 변수의 초기값을 지정합니다: jogAcceleration = ReadPositiveDouble(tokens, commandIndex + 2, "JOG ACCELERATION") |
| 257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(jogVelocity) |
| 257 | if | 조건에 따라 분기합니다: if (Math.Abs(jogVelocity) <= double.Epsilon) |
| 259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("XPS JOG velocity must not be zero.") |
| 259 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("XPS JOG velocity must not be zero."); |
| 262 | try | 예외 처리 범위입니다: try |
| 264 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke() |
| 265 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisableJogBacklashIfNeeded(api, axisName) |
| 266 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 267 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke() |
| 268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsGroupJogging(api, groupName) |
| 268 | if | 조건에 따라 분기합니다: if (!IsGroupJogging(api, groupName)) |
| 270 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupJogModeEnable(groupName, out var jogEnableError), jogEnableError) |
| 270 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupJogModeEnable(groupName, out var jogEnableError) |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke() |
| 274 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupJogParametersSet(groupName, [jogVelocity], [jogAcceleration], 1, out var jogSetError), jogSetError) |
| 274 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupJogParametersSet(groupName, [jogVelocity], [jogAcceleration], 1, out var jogSetError) |
| 275 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke() |
| 278 | catch | 지정 예외를 처리합니다: catch (Exception jogException) |
| 280 | try | 예외 처리 범위입니다: try |
| 282 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StopJogAndDisable(api, groupName, axisName) |
| 284 | catch | 지정 예외를 처리합니다: catch (Exception cleanupException) |
| 286 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new AggregateException("XPS jog start and cleanup both failed.", jogException, cleanupException) |
| 286 | throw | 예외를 발생/전달합니다: throw new AggregateException("XPS jog start and cleanup both failed.", jogException, cleanupException); |
| 289 | throw | 예외를 발생/전달합니다: throw; |
| 292 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{axisName}:JOG"; |
| 293 | case | 분기값/패턴의 구간입니다: case "JOG_STOP": |
| 294 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StopJogAndDisable(api, groupName, axisName) |
| 295 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{axisName}:JOG_STOP"; |
| 296 | case | 분기값/패턴의 구간입니다: case "STOP": |
| 297 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupMoveAbort(groupName, out var stopError), stopError) |
| 297 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupMoveAbort(groupName, out var stopError) |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _jogBacklashRestore.ContainsKey(axisName) |
| 298 | if | 조건에 따라 분기합니다: if (_jogBacklashRestore.ContainsKey(axisName)) |
| 299 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StopJogAndDisable(api, groupName, axisName) |
| 300 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{axisName}:STOP"; |
| 301 | case | 분기값/패턴의 구간입니다: case "RESET_ALARM": |
| 302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupInitialize(groupName, out var resetError), resetError) |
| 302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupInitialize(groupName, out var resetError) |
| 303 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{axisName}:RESET_ALARM"; |
| 304 | case | 분기값/패턴의 구간입니다: case "READ": |
| 306 | variable-initializer | 변수의 초기값을 지정합니다: attempt = 0 |
| 306 | for | 초기화·조건·증감이 있는 반복입니다: for (var attempt = 0; ; attempt++) |
| 308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 309 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke() |
| 310 | try | 예외 처리 범위입니다: try |
| 312 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadAxisFeedback(api, axisName, groupName) |
| 312 | return | 호출자에게 값 또는 제어를 반환합니다: return ReadAxisFeedback(api, axisName, groupName); |
| 314 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ex.Message.Contains("Busy socket", StringComparison.OrdinalIgnoreCase) |
| 314 | catch | 지정 예외를 처리합니다: catch (Exception ex) when (attempt < 10 && ex.Message.Contains("Busy socket", StringComparison.OrdinalIgnoreCase)) |
| 316 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.WaitHandle.WaitOne(50 + attempt * 25) |
| 316 | if | 조건에 따라 분기합니다: if (cancellationToken.WaitHandle.WaitOne(50 + attempt * 25)) |
| 317 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 320 | case | 분기값/패턴의 구간입니다: default: |
| 321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"XPS axis command is unknown: {command}") |
| 321 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"XPS axis command is unknown: {command}"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteAxisFunction"]
 N0["L202 if"]
 M -->|포함| N0
 N1["L213 switch"]
 M -->|포함| N1
 N2["L218 if"]
 N1 -->|포함| N2
 N3["L228 if"]
 N1 -->|포함| N3
 N4["L237 if"]
 N1 -->|포함| N4
 N5["L257 if"]
 N1 -->|포함| N5
 N6["L262 try"]
 N1 -->|포함| N6
 N7["L268 if"]
 N6 -->|포함| N7
 N8["L278 catch"]
 N6 -->|포함| N8
 N9["L280 try"]
 N8 -->|포함| N9
 N10["L284 catch"]
 N9 -->|포함| N10
 N11["L298 if"]
 N1 -->|포함| N11
 N12["L306 for"]
 N1 -->|포함| N12
 N13["L310 try"]
 N12 -->|포함| N13
 N14["L314 catch"]
 N13 -->|포함| N14
 N15["L316 if"]
 N14 -->|포함| N15
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadAxisFeedback` · L325–360

[Drilling.Common/Motion/XPS/CXpsComm.cs:325–360](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L325-L360)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:312–312](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L312-L312) | ReadAxisFeedback | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 327 | CheckResult | candidate | OverloadResolutionFailure |
| 327 | api.GroupPositionCurrentGet | unresolved | None |
| 328 | ReadRequiredFirst | candidate | OverloadResolutionFailure |
| 329 | CheckResult | candidate | OverloadResolutionFailure |
| 329 | api.GroupStatusGet | unresolved | None |
| 330 | CheckResult | candidate | OverloadResolutionFailure |
| 330 | api.GroupStatusStringGet | unresolved | None |
| 331 | CheckResult | candidate | OverloadResolutionFailure |
| 331 | api.GroupMotionStatusGet | unresolved | None |
| 334 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 337 | CheckResult | candidate | OverloadResolutionFailure |
| 337 | api.PositionerHardwareStatusGet | unresolved | None |
| 338 | CheckResult | candidate | OverloadResolutionFailure |
| 338 | api.GroupVelocityCurrentGet | unresolved | None |
| 339 | ReadRequiredFirst | candidate | OverloadResolutionFailure |
| 340 | CheckResult | candidate | OverloadResolutionFailure |
| 340 | api.GroupAccelerationCurrentGet | unresolved | None |
| 341 | ReadRequiredFirst | candidate | OverloadResolutionFailure |
| 342 | string.Join | candidate | OverloadResolutionFailure |
| 348 | positionValue.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 350 | SanitizeResponseText | candidate | OverloadResolutionFailure |
| 352 | motionStatus[0].ToString | unresolved | None |
| 354 | hardwareStatus.ToString | unresolved | None |
| 356 | velocity.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 358 | acceleration.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 327 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupPositionCurrentGet(groupName, out var position, 1, out var readError), readError) |
| 327 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupPositionCurrentGet(groupName, out var position, 1, out var readError) |
| 328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadRequiredFirst(position, "position") |
| 328 | local-declaration | 지역 변수를 선언합니다: var positionValue = ReadRequiredFirst(position, "position"); |
| 328 | variable-initializer | 변수의 초기값을 지정합니다: positionValue = ReadRequiredFirst(position, "position") |
| 329 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupStatusGet(groupName, out var groupStatus, out var groupStatusError), groupStatusError) |
| 329 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupStatusGet(groupName, out var groupStatus, out var groupStatusError) |
| 330 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupStatusStringGet(groupStatus, out var groupStatusText, out var groupStatusTextError), groupStatusTextError) |
| 330 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupStatusStringGet(groupStatus, out var groupStatusText, out var groupStatusTextError) |
| 331 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupMotionStatusGet(groupName, out var motionStatus, 1, out var motionStatusError), motionStatusError) |
| 331 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupMotionStatusGet(groupName, out var motionStatus, 1, out var motionStatusError) |
| 332 | if | 조건에 따라 분기합니다: if (motionStatus.Length == 0) |
| 334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("XPS motion status response is empty.") |
| 334 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("XPS motion status response is empty."); |
| 337 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.PositionerHardwareStatusGet(axisName, out var hardwareStatus, out var hardwareStatusError), hardwareStatusError) |
| 337 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.PositionerHardwareStatusGet(axisName, out var hardwareStatus, out var hardwareStatusError) |
| 338 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupVelocityCurrentGet(groupName, out var currentVelocity, 1, out var velocityError), velocityError) |
| 338 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupVelocityCurrentGet(groupName, out var currentVelocity, 1, out var velocityError) |
| 339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadRequiredFirst(currentVelocity, "velocity") |
| 339 | local-declaration | 지역 변수를 선언합니다: var velocity = ReadRequiredFirst(currentVelocity, "velocity"); |
| 339 | variable-initializer | 변수의 초기값을 지정합니다: velocity = ReadRequiredFirst(currentVelocity, "velocity") |
| 340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupAccelerationCurrentGet(groupName, out var currentAcceleration, 1, out var accelerationError), accelerationError) |
| 340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupAccelerationCurrentGet(groupName, out var currentAcceleration, 1, out var accelerationError) |
| 341 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadRequiredFirst(currentAcceleration, "acceleration") |
| 341 | local-declaration | 지역 변수를 선언합니다: var acceleration = ReadRequiredFirst(currentAcceleration, "acceleration"); |
| 341 | variable-initializer | 변수의 초기값을 지정합니다: acceleration = ReadRequiredFirst(currentAcceleration, "acceleration") |
| 342 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join( ":", "OK", "AXIS", axisName, "FPOS", positionValue.ToString("F6", CultureInfo.InvariantCulture), "GROUP_STATUS_TEXT", SanitizeResponseText(groupStatusText), "MOTION_STATUS", motionStatus[0].ToString(CultureI… |
| 342 | return | 호출자에게 값 또는 제어를 반환합니다: return string.Join( ":", "OK", "AXIS", axisName, "FPOS", positionValue.ToString("F6", CultureInfo.InvariantCulture), "GROUP_STATUS_TEXT", SanitizeResponseText(groupStatusText), "MOTION_STATUS", motionStatus[0].ToString(CultureInfo |
| 348 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: positionValue.ToString("F6", CultureInfo.InvariantCulture) |
| 350 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SanitizeResponseText(groupStatusText) |
| 352 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: motionStatus[0].ToString(CultureInfo.InvariantCulture) |
| 354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: hardwareStatus.ToString(CultureInfo.InvariantCulture) |
| 356 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: velocity.ToString("F6", CultureInfo.InvariantCulture) |
| 358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: acceleration.ToString("F6", CultureInfo.InvariantCulture) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadAxisFeedback"]
 N0["L332 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteIoFunction` · L362–387

[Drilling.Common/Motion/XPS/CXpsComm.cs:362–387](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L362-L387)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:196–196](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L196-L196) | ExecuteIoFunction | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 366 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 369 | tokens[2].Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 369 | tokens[2].Trim | resolved | string string.Trim() |
| 370 | ParseDigitalIoAddress | resolved | (string GpioName, int BitNo) Drilling.Common.Motion.CXpsComm.ParseDigitalIoAddress(string) · Drilling.Common/Motion/XPS/CXpsComm.cs:827 |
| 371 | tokens[3].ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 375 | CheckResult | candidate | OverloadResolutionFailure |
| 375 | api.GPIODigitalGet | unresolved | None |
| 381 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 385 | CheckResult | candidate | OverloadResolutionFailure |
| 385 | api.GPIODigitalSet | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 364 | if | 조건에 따라 분기합니다: if (tokens.Count < 4) |
| 366 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("XPS IO command is invalid.") |
| 366 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("XPS IO command is invalid."); |
| 369 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[2].Trim().ToUpperInvariant() |
| 369 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[2].Trim() |
| 369 | local-declaration | 지역 변수를 선언합니다: var address = tokens[2].Trim().ToUpperInvariant(); |
| 369 | variable-initializer | 변수의 초기값을 지정합니다: address = tokens[2].Trim().ToUpperInvariant() |
| 370 | assignment | 값을 대상에 대입합니다: var(gpioName, bitNo) = ParseDigitalIoAddress(address) |
| 370 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ParseDigitalIoAddress(address) |
| 371 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[3].ToUpperInvariant() |
| 371 | local-declaration | 지역 변수를 선언합니다: var command = tokens[3].ToUpperInvariant(); |
| 371 | variable-initializer | 변수의 초기값을 지정합니다: command = tokens[3].ToUpperInvariant() |
| 372 | local-declaration | 지역 변수를 선언합니다: var mask = checked((ushort)(1 << bitNo)); |
| 372 | variable-initializer | 변수의 초기값을 지정합니다: mask = checked((ushort)(1 << bitNo)) |
| 373 | if | 조건에 따라 분기합니다: if (command == "READ") |
| 375 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GPIODigitalGet(gpioName, out var value, out var readError), readError) |
| 375 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GPIODigitalGet(gpioName, out var value, out var readError) |
| 376 | conditional-expression | 조건에 따라 결과식을 선택합니다: (value & mask) != 0 ? "ON" : "OFF" |
| 376 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:IO:{address}:{((value & mask) != 0 ? "ON" : "OFF")}"; |
| 379 | if | 조건에 따라 분기합니다: if (command is not ("ON" or "OFF")) |
| 381 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"XPS IO command is unknown: {command}") |
| 381 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"XPS IO command is unknown: {command}"); |
| 384 | conditional-expression | 조건에 따라 결과식을 선택합니다: command == "ON" ? mask : (ushort)0 |
| 384 | local-declaration | 지역 변수를 선언합니다: var output = command == "ON" ? mask : (ushort)0; |
| 384 | variable-initializer | 변수의 초기값을 지정합니다: output = command == "ON" ? mask : (ushort)0 |
| 385 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GPIODigitalSet(gpioName, mask, output, out var writeError), writeError) |
| 385 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GPIODigitalSet(gpioName, mask, output, out var writeError) |
| 386 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:IO:{address}:{command}"; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteIoFunction"]
 N0["L364 if"]
 M -->|포함| N0
 N1["L373 if"]
 M -->|포함| N1
 N2["L379 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteRawCommand` · L389–408

[Drilling.Common/Motion/XPS/CXpsComm.cs:389–408](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L389-L408)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:190–190](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L190-L190) | ExecuteRawCommand | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:197–197](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L197-L197) | ExecuteRawCommand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 391 | function.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 391 | function.Trim | resolved | string string.Trim() |
| 393 | ExecuteStatus | resolved | string ExecuteStatus(XPS) · Drilling.Common/Motion/XPS/CXpsComm.cs:396 |
| 394 | ExecuteSockets | resolved | string ExecuteSockets(XPS) · Drilling.Common/Motion/XPS/CXpsComm.cs:403 |
| 395 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 391 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: function.Trim().ToUpperInvariant() |
| 391 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: function.Trim() |
| 391 | return | 호출자에게 값 또는 제어를 반환합니다: return function.Trim().ToUpperInvariant() switch { "STATUS" => ExecuteStatus(api), "SOCKETS" => ExecuteSockets(api), _ => throw new InvalidOperationException($"XPS raw command is not supported yet: {function}")}; |
| 391 | switch-expression | 값별 결과식을 선택합니다: function.Trim().ToUpperInvariant() switch { "STATUS" => ExecuteStatus(api), "SOCKETS" => ExecuteSockets(api), _ => throw new InvalidOperationException($"XPS raw command is not supported yet: {function}")} |
| 393 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteStatus(api) |
| 394 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteSockets(api) |
| 395 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"XPS raw command is not supported yet: {function}") |
| 395 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"XPS raw command is not supported yet: {function}") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteRawCommand"]
 N0["L391 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ExecuteStatus` · L396–401

[Drilling.Common/Motion/XPS/CXpsComm.cs:396–401](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L396-L401)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:393–393](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L393-L393) | ExecuteStatus | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 398 | CheckResult | candidate | OverloadResolutionFailure |
| 398 | xps.ControllerStatusGet | unresolved | None |
| 399 | CheckResult | candidate | OverloadResolutionFailure |
| 399 | xps.ControllerStatusStringGet | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 398 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(xps, xps.ControllerStatusGet(out var status, out var statusError), statusError) |
| 398 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: xps.ControllerStatusGet(out var status, out var statusError) |
| 399 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(xps, xps.ControllerStatusStringGet(status, out var statusText, out var statusTextError), statusTextError) |
| 399 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: xps.ControllerStatusStringGet(status, out var statusText, out var statusTextError) |
| 400 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:STATUS:{status}:{statusText}"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ExecuteSockets` · L403–407

[Drilling.Common/Motion/XPS/CXpsComm.cs:403–407](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L403-L407)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:394–394](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L394-L394) | ExecuteSockets | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 405 | CheckResult | candidate | OverloadResolutionFailure |
| 405 | xps.SocketsStatusGet | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 405 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(xps, xps.SocketsStatusGet(out var result, out var socketError), socketError) |
| 405 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: xps.SocketsStatusGet(out var result, out var socketError) |
| 406 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:SOCKETS:{result}"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CloseApi` · L410–429

[Drilling.Common/Motion/XPS/CXpsComm.cs:410–429](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L410-L429)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CXpsComm.CloseApi() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L63-L63) | CloseApi | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:171–171](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L171-L171) | CloseApi | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 419 | _api.CloseInstrument | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 412 | if | 조건에 따라 분기합니다: if (_api is null) |
| 414 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 417 | try | 예외 처리 범위입니다: try |
| 419 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _api.CloseInstrument() |
| 421 | catch | 지정 예외를 처리합니다: catch  |
| 425 | finally | 종료 정리 구간입니다: finally |
| 427 | assignment | 값을 대상에 대입합니다: _api = null |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CloseApi"]
 N0["L412 if"]
 M -->|포함| N0
 N1["L417 try"]
 M -->|포함| N1
 N2["L421 catch"]
 N1 -->|포함| N2
 N3["L425 finally"]
 N1 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CheckResult` · L431–451

[Drilling.Common/Motion/XPS/CXpsComm.cs:431–451](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L431-L451)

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
| 439 | int.TryParse | resolved | bool int.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out int) |
| 439 | .Trim | resolved | string string.Trim() |
| 442 | api.ErrorStringGet | unresolved | None |
| 449 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 450 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 433 | if | 조건에 따라 분기합니다: if (result == 0) |
| 435 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 438 | local-declaration | 지역 변수를 선언합니다: var error = ""; |
| 438 | variable-initializer | 변수의 초기값을 지정합니다: error = "" |
| 439 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(detail?.Trim(), NumberStyles.Integer, CultureInfo.InvariantCulture, out var controllerCode) |
| 439 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Trim() |
| 439 | conditional-expression | 조건에 따라 결과식을 선택합니다: int.TryParse(detail?.Trim(), NumberStyles.Integer, CultureInfo.InvariantCulture, out var controllerCode) ? controllerCode : result |
| 439 | local-declaration | 지역 변수를 선언합니다: var errorCode = int.TryParse(detail?.Trim(), NumberStyles.Integer, CultureInfo.InvariantCulture, out var controllerCode) ? controllerCode : result; |
| 439 | variable-initializer | 변수의 초기값을 지정합니다: errorCode = int.TryParse(detail?.Trim(), NumberStyles.Integer, CultureInfo.InvariantCulture, out var controllerCode) ? controllerCode : result |
| 440 | try | 예외 처리 범위입니다: try |
| 442 | assignment | 값을 대상에 대입합니다: _ = api.ErrorStringGet(errorCode, out error, out _) |
| 442 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.ErrorStringGet(errorCode, out error, out _) |
| 444 | catch | 지정 예외를 처리합니다: catch  |
| 446 | assignment | 값을 대상에 대입합니다: error = "" |
| 449 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(error) |
| 449 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(error) ? detail : error |
| 449 | local-declaration | 지역 변수를 선언합니다: var message = string.IsNullOrWhiteSpace(error) ? detail : error; |
| 449 | variable-initializer | 변수의 초기값을 지정합니다: message = string.IsNullOrWhiteSpace(error) ? detail : error |
| 450 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"XPS command failed. Code={result}, Detail={message}") |
| 450 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"XPS command failed. Code={result}, Detail={message}"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CheckResult"]
 N0["L433 if"]
 M -->|포함| N0
 N1["L440 try"]
 M -->|포함| N1
 N2["L444 catch"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadDouble` · L453–461

[Drilling.Common/Motion/XPS/CXpsComm.cs:453–461](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L453-L461)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:246–246](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L246-L246) | ReadDouble | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:249–249](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L249-L249) | ReadDouble | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:255–255](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L255-L255) | ReadDouble | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:808–808](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L808-L808) | ReadDouble | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 455 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 455 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 457 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 455 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(tokens[index], NumberStyles.Float, CultureInfo.InvariantCulture, out var result) |
| 455 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(result) |
| 455 | if | 조건에 따라 분기합니다: if (tokens.Count <= index &#124;&#124; !double.TryParse(tokens[index], NumberStyles.Float, CultureInfo.InvariantCulture, out var result) &#124;&#124; !double.IsFinite(result)) |
| 457 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"XPS {command} parameter must be finite.") |
| 457 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"XPS {command} parameter must be finite."); |
| 460 | return | 호출자에게 값 또는 제어를 반환합니다: return result; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadDouble"]
 N0["L455 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecutePriorityStop` · L463–492

[Drilling.Common/Motion/XPS/CXpsComm.cs:463–492](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L463-L492)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:98–98](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L98-L98) | ExecutePriorityStop | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 465 | BeginCommandDiagnostic | resolved | long Drilling.Common.Motion.CXpsComm.BeginCommandDiagnostic(string) · Drilling.Common/Motion/XPS/CXpsComm.cs:494 |
| 478 | Task.Factory.StartNew | resolved | System.Threading.Tasks.Task<string> System.Threading.Tasks.TaskFactory.StartNew<string>(System.Func<string>, System.Threading.CancellationToken, System.Threading.Tasks.TaskCreationOptions, System.Threading.Tasks.TaskScheduler) |
| 479 | stopTask.ContinueWith | resolved | System.Threading.Tasks.Task<System.AggregateException?> System.Threading.Tasks.Task<string>.ContinueWith<System.AggregateException?>(System.Func<System.Threading.Tasks.Task<string>, System.AggregateException?>, System.Threading.CancellationToken, System.Threading.Tasks.TaskContinuationOptions, System.Threading.Tasks.TaskScheduler) |
| 480 | stopTask.WaitAsync | resolved | System.Threading.Tasks.Task<string> System.Threading.Tasks.Task<string>.WaitAsync(System.Threading.CancellationToken) |
| 481 | CompletePriorityStop | resolved | void Drilling.Common.Motion.CXpsComm.CompletePriorityStop(long, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:563 |
| 486 | FailPriorityStop | resolved | string Drilling.Common.Motion.CXpsComm.FailPriorityStop(long, System.Exception) · Drilling.Common/Motion/XPS/CXpsComm.cs:577 |
| 486 | new TimeoutException | resolved | System.TimeoutException.TimeoutException(string?, System.Exception?) |
| 490 | FailPriorityStop | resolved | string Drilling.Common.Motion.CXpsComm.FailPriorityStop(long, System.Exception) · Drilling.Common/Motion/XPS/CXpsComm.cs:577 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 465 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BeginCommandDiagnostic(function) |
| 465 | local-declaration | 지역 변수를 선언합니다: var diagnosticSequence = BeginCommandDiagnostic(function); |
| 465 | variable-initializer | 변수의 초기값을 지정합니다: diagnosticSequence = BeginCommandDiagnostic(function) |
| 476 | try | 예외 처리 범위입니다: try |
| 478 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Factory.StartNew(SelectValue, CancellationToken.None, TaskCreationOptions.LongRunning &#124; TaskCreationOptions.DenyChildAttach, TaskScheduler.Default) |
| 478 | local-declaration | 지역 변수를 선언합니다: var stopTask = Task.Factory.StartNew(SelectValue, CancellationToken.None, TaskCreationOptions.LongRunning &#124; TaskCreationOptions.DenyChildAttach, TaskScheduler.Default); |
| 478 | variable-initializer | 변수의 초기값을 지정합니다: stopTask = Task.Factory.StartNew(SelectValue, CancellationToken.None, TaskCreationOptions.LongRunning &#124; TaskCreationOptions.DenyChildAttach, TaskScheduler.Default) |
| 479 | assignment | 값을 대상에 대입합니다: _ = stopTask.ContinueWith(SelectAggregateexception, CancellationToken.None, TaskContinuationOptions.OnlyOnFaulted &#124; TaskContinuationOptions.ExecuteSynchronously, TaskScheduler.Default) |
| 479 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stopTask.ContinueWith(SelectAggregateexception, CancellationToken.None, TaskContinuationOptions.OnlyOnFaulted &#124; TaskContinuationOptions.ExecuteSynchronously, TaskScheduler.Default) |
| 480 | await | 비동기 완료를 기다립니다: await stopTask.WaitAsync(cancellationToken) |
| 480 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stopTask.WaitAsync(cancellationToken) |
| 480 | local-declaration | 지역 변수를 선언합니다: var response = await stopTask.WaitAsync(cancellationToken); |
| 480 | variable-initializer | 변수의 초기값을 지정합니다: response = await stopTask.WaitAsync(cancellationToken) |
| 481 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CompletePriorityStop(diagnosticSequence, response) |
| 482 | return | 호출자에게 값 또는 제어를 반환합니다: return response; |
| 484 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException exception) when (cancellationToken.IsCancellationRequested) |
| 486 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FailPriorityStop(diagnosticSequence, new TimeoutException($"XPS priority stop timed out after {(Option.TimeoutMs > 0 ? Option.TimeoutMs : 5000)} ms.", exception)) |
| 486 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TimeoutException($"XPS priority stop timed out after {(Option.TimeoutMs > 0 ? Option.TimeoutMs : 5000)} ms.", exception) |
| 486 | conditional-expression | 조건에 따라 결과식을 선택합니다: Option.TimeoutMs > 0 ? Option.TimeoutMs : 5000 |
| 486 | return | 호출자에게 값 또는 제어를 반환합니다: return FailPriorityStop(diagnosticSequence, new TimeoutException($"XPS priority stop timed out after {(Option.TimeoutMs > 0 ? Option.TimeoutMs : 5000)} ms.", exception)); |
| 488 | catch | 지정 예외를 처리합니다: catch (Exception ex) |
| 490 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FailPriorityStop(diagnosticSequence, ex) |
| 490 | return | 호출자에게 값 또는 제어를 반환합니다: return FailPriorityStop(diagnosticSequence, ex); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecutePriorityStop"]
 N0["L476 try"]
 M -->|포함| N0
 N1["L484 catch"]
 N0 -->|포함| N1
 N2["L488 catch"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectValue` · L466–469

[Drilling.Common/Motion/XPS/CXpsComm.cs:466–469](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L466-L469)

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
| 468 | ExecutePriorityStopCore | resolved | string Drilling.Common.Motion.CXpsComm.ExecutePriorityStopCore(string) · Drilling.Common/Motion/XPS/CXpsComm.cs:638 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 468 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecutePriorityStopCore(function) |
| 468 | return | 호출자에게 값 또는 제어를 반환합니다: return ExecutePriorityStopCore(function); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectAggregateexception` · L471–474

[Drilling.Common/Motion/XPS/CXpsComm.cs:471–474](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L471-L474)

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
| 473 | assignment | 값을 대상에 대입합니다: _ = task.Exception |
| 473 | return | 호출자에게 값 또는 제어를 반환합니다: return _ = task.Exception; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BeginCommandDiagnostic` · L494–505

[Drilling.Common/Motion/XPS/CXpsComm.cs:494–505](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L494-L505)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:125–125](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L125-L125) | BeginCommandDiagnostic | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:465–465](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L465-L465) | BeginCommandDiagnostic | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 496 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_diagnosticLock) |
| 498 | local-declaration | 지역 변수를 선언합니다: var sequence = ++_diagnosticSequence; |
| 498 | variable-initializer | 변수의 초기값을 지정합니다: sequence = ++_diagnosticSequence |
| 499 | assignment | 값을 대상에 대입합니다: _lastAppliedDiagnosticSequence = sequence |
| 500 | assignment | 값을 대상에 대입합니다: LastSent = function |
| 501 | assignment | 값을 대상에 대입합니다: LastReceived = "" |
| 502 | assignment | 값을 대상에 대입합니다: LastChangedAt = DateTimeOffset.Now |
| 503 | return | 호출자에게 값 또는 제어를 반환합니다: return sequence; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BeginCommandDiagnostic"]
 N0["L496 lock"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CompletePrimaryCommand` · L507–520

[Drilling.Common/Motion/XPS/CXpsComm.cs:507–520](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L507-L520)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:156–156](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L156-L156) | CompletePrimaryCommand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 518 | SetState | resolved | void Drilling.Common.Interface.CCommBase.SetState(Drilling.Common.Interface.EN_COMM_STATE) · Drilling.Common/Interface/CComm.cs:114 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 509 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_diagnosticLock) |
| 511 | if | 조건에 따라 분기합니다: if (sequence < _lastAppliedDiagnosticSequence) |
| 513 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 516 | assignment | 값을 대상에 대입합니다: LastReceived = response |
| 517 | assignment | 값을 대상에 대입합니다: LastError = "" |
| 518 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetState(EN_COMM_STATE.Online) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CompletePrimaryCommand"]
 N0["L509 lock"]
 M -->|포함| N0
 N1["L511 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FailPrimaryCommand` · L522–543

[Drilling.Common/Motion/XPS/CXpsComm.cs:522–543](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L522-L543)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:165–165](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L165-L165) | FailPrimaryCommand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 524 | CreateErrorResponse | resolved | string Drilling.Common.Motion.CXpsComm.CreateErrorResponse(System.Exception) · Drilling.Common/Motion/XPS/CXpsComm.cs:594 |
| 525 | IsConnectionAlive | resolved | bool Drilling.Common.Motion.CXpsComm.IsConnectionAlive() · Drilling.Common/Motion/XPS/CXpsComm.cs:545 |
| 537 | Interlocked.Exchange | resolved | long System.Threading.Interlocked.Exchange(ref long, long) |
| 538 | SetState | resolved | void Drilling.Common.Interface.CCommBase.SetState(Drilling.Common.Interface.EN_COMM_STATE) · Drilling.Common/Interface/CComm.cs:114 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 524 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateErrorResponse(exception) |
| 524 | local-declaration | 지역 변수를 선언합니다: var response = CreateErrorResponse(exception); |
| 524 | variable-initializer | 변수의 초기값을 지정합니다: response = CreateErrorResponse(exception) |
| 525 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsConnectionAlive() |
| 525 | local-declaration | 지역 변수를 선언합니다: var connectionDead = !IsConnectionAlive(); |
| 525 | variable-initializer | 변수의 초기값을 지정합니다: connectionDead = !IsConnectionAlive() |
| 526 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_diagnosticLock) |
| 528 | if | 조건에 따라 분기합니다: if (sequence < _lastAppliedDiagnosticSequence) |
| 530 | return | 호출자에게 값 또는 제어를 반환합니다: return response; |
| 533 | assignment | 값을 대상에 대입합니다: LastReceived = response |
| 534 | assignment | 값을 대상에 대입합니다: LastError = exception.Message |
| 535 | if | 조건에 따라 분기합니다: if (connectionDead) |
| 537 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.Exchange(ref _nextConnectAt, Environment.TickCount64 + AutoReconnectIntervalMs) |
| 538 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetState(EN_COMM_STATE.Offline) |
| 541 | return | 호출자에게 값 또는 제어를 반환합니다: return response; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FailPrimaryCommand"]
 N0["L526 lock"]
 M -->|포함| N0
 N1["L528 if"]
 N0 -->|포함| N1
 N2["L535 if"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsConnectionAlive` · L545–561

[Drilling.Common/Motion/XPS/CXpsComm.cs:545–561](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L545-L561)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CXpsComm.IsConnectionAlive() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:525–525](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L525-L525) | IsConnectionAlive | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 555 | api.ControllerStatusGet | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 547 | local-declaration | 지역 변수를 선언합니다: var api = _api; |
| 547 | variable-initializer | 변수의 초기값을 지정합니다: api = _api |
| 548 | if | 조건에 따라 분기합니다: if (api is null) |
| 550 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 553 | try | 예외 처리 범위입니다: try |
| 555 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.ControllerStatusGet(out _, out _) |
| 555 | return | 호출자에게 값 또는 제어를 반환합니다: return api.ControllerStatusGet(out _, out _) == 0; |
| 557 | catch | 지정 예외를 처리합니다: catch  |
| 559 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["IsConnectionAlive"]
 N0["L548 if"]
 M -->|포함| N0
 N1["L553 try"]
 M -->|포함| N1
 N2["L557 catch"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CompletePriorityStop` · L563–575

[Drilling.Common/Motion/XPS/CXpsComm.cs:563–575](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L563-L575)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:481–481](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L481-L481) | CompletePriorityStop | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 565 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_diagnosticLock) |
| 567 | if | 조건에 따라 분기합니다: if (sequence < _lastAppliedDiagnosticSequence) |
| 569 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 572 | assignment | 값을 대상에 대입합니다: LastReceived = response |
| 573 | assignment | 값을 대상에 대입합니다: LastChangedAt = DateTimeOffset.Now |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CompletePriorityStop"]
 N0["L565 lock"]
 M -->|포함| N0
 N1["L567 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FailPriorityStop` · L577–592

[Drilling.Common/Motion/XPS/CXpsComm.cs:577–592](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L577-L592)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:486–486](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L486-L486) | FailPriorityStop | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:490–490](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L490-L490) | FailPriorityStop | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 579 | CreateErrorResponse | resolved | string Drilling.Common.Motion.CXpsComm.CreateErrorResponse(System.Exception) · Drilling.Common/Motion/XPS/CXpsComm.cs:594 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 579 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateErrorResponse(exception) |
| 579 | local-declaration | 지역 변수를 선언합니다: var response = CreateErrorResponse(exception); |
| 579 | variable-initializer | 변수의 초기값을 지정합니다: response = CreateErrorResponse(exception) |
| 580 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_diagnosticLock) |
| 582 | if | 조건에 따라 분기합니다: if (sequence < _lastAppliedDiagnosticSequence) |
| 584 | return | 호출자에게 값 또는 제어를 반환합니다: return response; |
| 587 | assignment | 값을 대상에 대입합니다: LastReceived = response |
| 588 | assignment | 값을 대상에 대입합니다: LastError = $"XPS priority stop failed. {exception.Message}" |
| 589 | assignment | 값을 대상에 대입합니다: LastChangedAt = DateTimeOffset.Now |
| 590 | return | 호출자에게 값 또는 제어를 반환합니다: return response; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FailPriorityStop"]
 N0["L580 lock"]
 M -->|포함| N0
 N1["L582 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateErrorResponse` · L594–597

[Drilling.Common/Motion/XPS/CXpsComm.cs:594–597](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L594-L597)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:524–524](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L524-L524) | CreateErrorResponse | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:579–579](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L579-L579) | CreateErrorResponse | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 596 | CreateErrorResponse | resolved | string Drilling.Common.Motion.CXpsComm.CreateErrorResponse(string) · Drilling.Common/Motion/XPS/CXpsComm.cs:599 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 596 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateErrorResponse(exception.Message) |
| 596 | return | 호출자에게 값 또는 제어를 반환합니다: return CreateErrorResponse(exception.Message); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateErrorResponse` · L599–603

[Drilling.Common/Motion/XPS/CXpsComm.cs:599–603](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L599-L603)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:108–108](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L108-L108) | CreateErrorResponse | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:123–123](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L123-L123) | CreateErrorResponse | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:596–596](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L596-L596) | CreateErrorResponse | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 601 | SanitizeResponseText | resolved | string Drilling.Common.Motion.CXpsComm.SanitizeResponseText(string) · Drilling.Common/Motion/XPS/CXpsComm.cs:846 |
| 602 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 601 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SanitizeResponseText(message) |
| 601 | local-declaration | 지역 변수를 선언합니다: var detail = SanitizeResponseText(message); |
| 601 | variable-initializer | 변수의 초기값을 지정합니다: detail = SanitizeResponseText(message) |
| 602 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(detail) |
| 602 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(detail) ? "UNKNOWN" : detail |
| 602 | return | 호출자에게 값 또는 제어를 반환합니다: return $"ERR:XPS:{(string.IsNullOrWhiteSpace(detail) ? "UNKNOWN" : detail)}"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ThrowIfPriorityStopOccurred` · L605–611

[Drilling.Common/Motion/XPS/CXpsComm.cs:605–611](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L605-L611)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:132–132](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L132-L132) | ThrowIfPriorityStopOccurred | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 607 | Volatile.Read | resolved | long System.Threading.Volatile.Read(ref readonly long) |
| 609 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 607 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Read(ref _priorityStopGeneration) |
| 607 | if | 조건에 따라 분기합니다: if (observedStopGeneration != Volatile.Read(ref _priorityStopGeneration)) |
| 609 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("XPS command invalidated by priority stop.") |
| 609 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("XPS command invalidated by priority stop."); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ThrowIfPriorityStopOccurred"]
 N0["L607 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetPrimaryConnected` · L613–620

[Drilling.Common/Motion/XPS/CXpsComm.cs:613–620](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L613-L620)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CXpsComm.SetPrimaryConnected() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:180–180](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L180-L180) | SetPrimaryConnected | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 618 | SetState | resolved | void Drilling.Common.Interface.CCommBase.SetState(Drilling.Common.Interface.EN_COMM_STATE) · Drilling.Common/Interface/CComm.cs:114 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 615 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_diagnosticLock) |
| 617 | assignment | 값을 대상에 대입합니다: LastError = "" |
| 618 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetState(EN_COMM_STATE.Online) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetPrimaryConnected"]
 N0["L615 lock"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetPrimaryState` · L622–628

[Drilling.Common/Motion/XPS/CXpsComm.cs:622–628](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L622-L628)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:84–84](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L84-L84) | SetPrimaryState | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 626 | SetState | resolved | void Drilling.Common.Interface.CCommBase.SetState(Drilling.Common.Interface.EN_COMM_STATE) · Drilling.Common/Interface/CComm.cs:114 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 624 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_diagnosticLock) |
| 626 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetState(state) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetPrimaryState"]
 N0["L624 lock"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetPrimaryError` · L630–636

[Drilling.Common/Motion/XPS/CXpsComm.cs:630–636](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L630-L636)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L65-L65) | SetPrimaryError | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 634 | SetError | resolved | void Drilling.Common.Interface.CCommBase.SetError(System.Exception) · Drilling.Common/Interface/CComm.cs:120 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 632 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_diagnosticLock) |
| 634 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetError(exception) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetPrimaryError"]
 N0["L632 lock"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecutePriorityStopCore` · L638–662

[Drilling.Common/Motion/XPS/CXpsComm.cs:638–662](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L638-L662)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:468–468](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L468-L468) | ExecutePriorityStopCore | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 640 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 642 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 645 | new XPS | unresolved | None |
| 648 | CheckResult | candidate | OverloadResolutionFailure |
| 648 | stopApi.OpenInstrument | unresolved | None |
| 649 | ExecuteXpsFunction | resolved | string Drilling.Common.Motion.CXpsComm.ExecuteXpsFunction(XPS, string, System.Threading.CancellationToken, System.Action?) · Drilling.Common/Motion/XPS/CXpsComm.cs:183 |
| 655 | stopApi.CloseInstrument | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 640 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(Option.RemoteAddress) |
| 640 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(Option.RemoteAddress) &#124;&#124; Option.Port <= 0) |
| 642 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("XPS endpoint is invalid.") |
| 642 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("XPS endpoint is invalid."); |
| 645 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new XPS() |
| 645 | local-declaration | 지역 변수를 선언합니다: var stopApi = new XPS(); |
| 645 | variable-initializer | 변수의 초기값을 지정합니다: stopApi = new XPS() |
| 646 | try | 예외 처리 범위입니다: try |
| 648 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(stopApi, stopApi.OpenInstrument(Option.RemoteAddress, Option.Port, Option.TimeoutMs), "OpenInstrument for priority stop") |
| 648 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stopApi.OpenInstrument(Option.RemoteAddress, Option.Port, Option.TimeoutMs) |
| 649 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteXpsFunction(stopApi, function, CancellationToken.None) |
| 649 | return | 호출자에게 값 또는 제어를 반환합니다: return ExecuteXpsFunction(stopApi, function, CancellationToken.None); |
| 651 | finally | 종료 정리 구간입니다: finally |
| 653 | try | 예외 처리 범위입니다: try |
| 655 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stopApi.CloseInstrument() |
| 657 | catch | 지정 예외를 처리합니다: catch  |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecutePriorityStopCore"]
 N0["L640 if"]
 M -->|포함| N0
 N1["L646 try"]
 M -->|포함| N1
 N2["L651 finally"]
 N1 -->|포함| N2
 N3["L653 try"]
 N2 -->|포함| N3
 N4["L657 catch"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsPriorityStopCommand` · L664–674

[Drilling.Common/Motion/XPS/CXpsComm.cs:664–674](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L664-L674)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:95–95](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L95-L95) | IsPriorityStopCommand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 666 | function.Split | resolved | string[] string.Split(char, System.StringSplitOptions) |
| 667 | tokens[0].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 667 | tokens[1].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 673 | tokens[commandIndex].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 673 | tokens[commandIndex].Equals | resolved | bool string.Equals(string?, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 666 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: function.Split(':', StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries) |
| 666 | local-declaration | 지역 변수를 선언합니다: var tokens = function.Split(':', StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries); |
| 666 | variable-initializer | 변수의 초기값을 지정합니다: tokens = function.Split(':', StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries) |
| 667 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[0].Equals("XPS", StringComparison.OrdinalIgnoreCase) |
| 667 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[1].Equals("AXIS", StringComparison.OrdinalIgnoreCase) |
| 667 | if | 조건에 따라 분기합니다: if (tokens.Length < 5 &#124;&#124; !tokens[0].Equals("XPS", StringComparison.OrdinalIgnoreCase) &#124;&#124; !tokens[1].Equals("AXIS", StringComparison.OrdinalIgnoreCase)) |
| 669 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 672 | conditional-expression | 조건에 따라 결과식을 선택합니다: tokens.Length >= 6 ? 5 : 4 |
| 672 | local-declaration | 지역 변수를 선언합니다: var commandIndex = tokens.Length >= 6 ? 5 : 4; |
| 672 | variable-initializer | 변수의 초기값을 지정합니다: commandIndex = tokens.Length >= 6 ? 5 : 4 |
| 673 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[commandIndex].Equals("JOG_STOP", StringComparison.OrdinalIgnoreCase) |
| 673 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[commandIndex].Equals("STOP", StringComparison.OrdinalIgnoreCase) |
| 673 | return | 호출자에게 값 또는 제어를 반환합니다: return tokens[commandIndex].Equals("JOG_STOP", StringComparison.OrdinalIgnoreCase) &#124;&#124; tokens[commandIndex].Equals("STOP", StringComparison.OrdinalIgnoreCase); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["IsPriorityStopCommand"]
 N0["L667 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `StopJogAndDisable` · L676–735

[Drilling.Common/Motion/XPS/CXpsComm.cs:676–735](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L676-L735)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:282–282](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L282-L282) | StopJogAndDisable | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:294–294](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L294-L294) | StopJogAndDisable | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:299–299](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L299-L299) | StopJogAndDisable | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 678 | IsGroupJogging | resolved | bool Drilling.Common.Motion.CXpsComm.IsGroupJogging(XPS, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:782 |
| 681 | api.PositionerJogMaximumVelocityAndAccelerationGet | unresolved | None |
| 686 | api.GroupJogParametersSet | unresolved | None |
| 687 | IsGroupJogging | resolved | bool Drilling.Common.Motion.CXpsComm.IsGroupJogging(XPS, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:782 |
| 689 | CheckResult | candidate | OverloadResolutionFailure |
| 692 | Stopwatch.GetTimestamp | resolved | long System.Diagnostics.Stopwatch.GetTimestamp() |
| 693 | Stopwatch.GetElapsedTime | resolved | System.TimeSpan System.Diagnostics.Stopwatch.GetElapsedTime(long) |
| 693 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 695 | api.GroupVelocityCurrentGet | unresolved | None |
| 695 | Math.Abs | candidate | OverloadResolutionFailure |
| 700 | Thread.Sleep | resolved | void System.Threading.Thread.Sleep(int) |
| 703 | IsGroupMotionIdle | resolved | bool Drilling.Common.Motion.CXpsComm.IsGroupMotionIdle(XPS, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:774 |
| 705 | api.GroupMoveAbort | unresolved | None |
| 706 | IsGroupMotionIdle | resolved | bool Drilling.Common.Motion.CXpsComm.IsGroupMotionIdle(XPS, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:774 |
| 708 | CheckResult | candidate | OverloadResolutionFailure |
| 712 | Stopwatch.GetTimestamp | resolved | long System.Diagnostics.Stopwatch.GetTimestamp() |
| 715 | api.GroupJogModeDisable | unresolved | None |
| 721 | IsGroupJogging | resolved | bool Drilling.Common.Motion.CXpsComm.IsGroupJogging(XPS, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:782 |
| 726 | Stopwatch.GetElapsedTime | resolved | System.TimeSpan System.Diagnostics.Stopwatch.GetElapsedTime(long) |
| 726 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 728 | CheckResult | candidate | OverloadResolutionFailure |
| 731 | Thread.Sleep | resolved | void System.Threading.Thread.Sleep(int) |
| 734 | RestoreJogBacklash | resolved | void Drilling.Common.Motion.CXpsComm.RestoreJogBacklash(XPS, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:748 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 678 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsGroupJogging(api, groupName) |
| 678 | if | 조건에 따라 분기합니다: if (IsGroupJogging(api, groupName)) |
| 680 | local-declaration | 지역 변수를 선언합니다: var decelAcceleration = 1.0; |
| 680 | variable-initializer | 변수의 초기값을 지정합니다: decelAcceleration = 1.0 |
| 681 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.PositionerJogMaximumVelocityAndAccelerationGet(positionerName, out _, out var jogMaxAcceleration, out _) |
| 681 | if | 조건에 따라 분기합니다: if (api.PositionerJogMaximumVelocityAndAccelerationGet(positionerName, out _, out var jogMaxAcceleration, out _) == 0 && jogMaxAcceleration > 0.0) |
| 683 | assignment | 값을 대상에 대입합니다: decelAcceleration = jogMaxAcceleration |
| 686 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupJogParametersSet(groupName, [0.0], [decelAcceleration], 1, out var zeroVelocityError) |
| 686 | local-declaration | 지역 변수를 선언합니다: var zeroVelocityResult = api.GroupJogParametersSet(groupName, [0.0], [decelAcceleration], 1, out var zeroVelocityError); |
| 686 | variable-initializer | 변수의 초기값을 지정합니다: zeroVelocityResult = api.GroupJogParametersSet(groupName, [0.0], [decelAcceleration], 1, out var zeroVelocityError) |
| 687 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsGroupJogging(api, groupName) |
| 687 | if | 조건에 따라 분기합니다: if (zeroVelocityResult != 0 && IsGroupJogging(api, groupName)) |
| 689 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, zeroVelocityResult, zeroVelocityError) |
| 692 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetTimestamp() |
| 692 | local-declaration | 지역 변수를 선언합니다: var settleStartedAt = Stopwatch.GetTimestamp(); |
| 692 | variable-initializer | 변수의 초기값을 지정합니다: settleStartedAt = Stopwatch.GetTimestamp() |
| 693 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetElapsedTime(settleStartedAt) |
| 693 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(5) |
| 693 | while | 조건을 먼저 확인하며 반복합니다: while (Stopwatch.GetElapsedTime(settleStartedAt) < TimeSpan.FromSeconds(5)) |
| 695 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupVelocityCurrentGet(groupName, out var currentVelocity, 1, out _) |
| 695 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(currentVelocity[0]) |
| 695 | if | 조건에 따라 분기합니다: if (api.GroupVelocityCurrentGet(groupName, out var currentVelocity, 1, out _) == 0 && currentVelocity.Length > 0 && Math.Abs(currentVelocity[0]) < 1e-6) |
| 697 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 700 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Thread.Sleep(20) |
| 703 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsGroupMotionIdle(api, groupName) |
| 703 | else | 앞 조건이 거짓인 경로입니다: else |
| 703 | if | 조건에 따라 분기합니다: if (!IsGroupMotionIdle(api, groupName)) |
| 705 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupMoveAbort(groupName, out var abortError) |
| 705 | local-declaration | 지역 변수를 선언합니다: var abortResult = api.GroupMoveAbort(groupName, out var abortError); |
| 705 | variable-initializer | 변수의 초기값을 지정합니다: abortResult = api.GroupMoveAbort(groupName, out var abortError) |
| 706 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsGroupMotionIdle(api, groupName) |
| 706 | if | 조건에 따라 분기합니다: if (abortResult != 0 && !IsGroupMotionIdle(api, groupName)) |
| 708 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, abortResult, abortError) |
| 712 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetTimestamp() |
| 712 | local-declaration | 지역 변수를 선언합니다: var startedAt = Stopwatch.GetTimestamp(); |
| 712 | variable-initializer | 변수의 초기값을 지정합니다: startedAt = Stopwatch.GetTimestamp() |
| 713 | while | 조건을 먼저 확인하며 반복합니다: while (true) |
| 715 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupJogModeDisable(groupName, out var disableError) |
| 715 | local-declaration | 지역 변수를 선언합니다: var disableResult = api.GroupJogModeDisable(groupName, out var disableError); |
| 715 | variable-initializer | 변수의 초기값을 지정합니다: disableResult = api.GroupJogModeDisable(groupName, out var disableError) |
| 716 | if | 조건에 따라 분기합니다: if (disableResult == 0) |
| 718 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 721 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsGroupJogging(api, groupName) |
| 721 | if | 조건에 따라 분기합니다: if (!IsGroupJogging(api, groupName)) |
| 723 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 726 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetElapsedTime(startedAt) |
| 726 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(2) |
| 726 | if | 조건에 따라 분기합니다: if (Stopwatch.GetElapsedTime(startedAt) >= TimeSpan.FromSeconds(2)) |
| 728 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, disableResult, disableError) |
| 731 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Thread.Sleep(20) |
| 734 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RestoreJogBacklash(api, positionerName) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["StopJogAndDisable"]
 N0["L678 if"]
 M -->|포함| N0
 N1["L681 if"]
 N0 -->|포함| N1
 N2["L687 if"]
 N0 -->|포함| N2
 N3["L693 while"]
 N0 -->|포함| N3
 N4["L695 if"]
 N3 -->|포함| N4
 N5["L703 else"]
 N0 -->|포함| N5
 N6["L703 if"]
 N0 -->|포함| N6
 N7["L706 if"]
 N5 -->|포함| N7
 N8["L713 while"]
 M -->|포함| N8
 N9["L716 if"]
 N8 -->|포함| N9
 N10["L721 if"]
 N8 -->|포함| N10
 N11["L726 if"]
 N8 -->|포함| N11
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DisableJogBacklashIfNeeded` · L737–746

[Drilling.Common/Motion/XPS/CXpsComm.cs:737–746](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L737-L746)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:265–265](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L265-L265) | DisableJogBacklashIfNeeded | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 739 | CheckResult | candidate | OverloadResolutionFailure |
| 739 | api.PositionerBacklashGet | unresolved | None |
| 740 | string.Equals | candidate | OverloadResolutionFailure |
| 740 | .Trim | unresolved | None |
| 744 | _jogBacklashRestore.TryAdd | resolved | bool System.Collections.Concurrent.ConcurrentDictionary<string, byte>.TryAdd(string, byte) |
| 745 | CheckResult | candidate | OverloadResolutionFailure |
| 745 | api.PositionerBacklashDisable | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 739 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.PositionerBacklashGet(positionerName, out _, out var status, out var getError), getError) |
| 739 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.PositionerBacklashGet(positionerName, out _, out var status, out var getError) |
| 740 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Equals(status?.Trim(), "Enable", StringComparison.OrdinalIgnoreCase) |
| 740 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Trim() |
| 740 | if | 조건에 따라 분기합니다: if (!string.Equals(status?.Trim(), "Enable", StringComparison.OrdinalIgnoreCase)) |
| 741 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 744 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _jogBacklashRestore.TryAdd(positionerName, 0) |
| 745 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.PositionerBacklashDisable(positionerName, out var disableError), disableError) |
| 745 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.PositionerBacklashDisable(positionerName, out var disableError) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DisableJogBacklashIfNeeded"]
 N0["L740 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RestoreJogBacklash` · L748–772

[Drilling.Common/Motion/XPS/CXpsComm.cs:748–772](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L748-L772)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:734–734](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L734-L734) | RestoreJogBacklash | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 750 | _jogBacklashRestore.TryRemove | resolved | bool System.Collections.Concurrent.ConcurrentDictionary<string, byte>.TryRemove(string, out byte) |
| 755 | Stopwatch.GetTimestamp | resolved | long System.Diagnostics.Stopwatch.GetTimestamp() |
| 758 | api.PositionerBacklashEnable | unresolved | None |
| 761 | Stopwatch.GetElapsedTime | resolved | System.TimeSpan System.Diagnostics.Stopwatch.GetElapsedTime(long) |
| 761 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 762 | CheckResult | candidate | OverloadResolutionFailure |
| 764 | Thread.Sleep | resolved | void System.Threading.Thread.Sleep(int) |
| 769 | _jogBacklashRestore.TryAdd | resolved | bool System.Collections.Concurrent.ConcurrentDictionary<string, byte>.TryAdd(string, byte) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 750 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _jogBacklashRestore.TryRemove(positionerName, out _) |
| 750 | if | 조건에 따라 분기합니다: if (!_jogBacklashRestore.TryRemove(positionerName, out _)) |
| 751 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 753 | try | 예외 처리 범위입니다: try |
| 755 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetTimestamp() |
| 755 | local-declaration | 지역 변수를 선언합니다: var startedAt = Stopwatch.GetTimestamp(); |
| 755 | variable-initializer | 변수의 초기값을 지정합니다: startedAt = Stopwatch.GetTimestamp() |
| 756 | while | 조건을 먼저 확인하며 반복합니다: while (true) |
| 758 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.PositionerBacklashEnable(positionerName, out var error) |
| 758 | local-declaration | 지역 변수를 선언합니다: var result = api.PositionerBacklashEnable(positionerName, out var error); |
| 758 | variable-initializer | 변수의 초기값을 지정합니다: result = api.PositionerBacklashEnable(positionerName, out var error) |
| 759 | if | 조건에 따라 분기합니다: if (result == 0) |
| 760 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 761 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetElapsedTime(startedAt) |
| 761 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(3) |
| 761 | if | 조건에 따라 분기합니다: if (Stopwatch.GetElapsedTime(startedAt) >= TimeSpan.FromSeconds(3)) |
| 762 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, result, error) |
| 764 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Thread.Sleep(50) |
| 767 | catch | 지정 예외를 처리합니다: catch  |
| 769 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _jogBacklashRestore.TryAdd(positionerName, 0) |
| 770 | throw | 예외를 발생/전달합니다: throw; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RestoreJogBacklash"]
 N0["L750 if"]
 M -->|포함| N0
 N1["L753 try"]
 M -->|포함| N1
 N2["L756 while"]
 N1 -->|포함| N2
 N3["L759 if"]
 N2 -->|포함| N3
 N4["L761 if"]
 N2 -->|포함| N4
 N5["L767 catch"]
 N1 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsGroupMotionIdle` · L774–780

[Drilling.Common/Motion/XPS/CXpsComm.cs:774–780](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L774-L780)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:703–703](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L703-L703) | IsGroupMotionIdle | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:706–706](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L706-L706) | IsGroupMotionIdle | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 776 | CheckResult | candidate | OverloadResolutionFailure |
| 776 | api.GroupStatusGet | unresolved | None |
| 777 | CheckResult | candidate | OverloadResolutionFailure |
| 777 | api.GroupStatusStringGet | unresolved | None |
| 778 | statusText.TrimStart | unresolved | None |
| 779 | text.StartsWith | unresolved | None |
| 779 | text.StartsWith | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 776 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupStatusGet(groupName, out var status, out var statusError), statusError) |
| 776 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupStatusGet(groupName, out var status, out var statusError) |
| 777 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupStatusStringGet(status, out var statusText, out var statusTextError), statusTextError) |
| 777 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupStatusStringGet(status, out var statusText, out var statusTextError) |
| 778 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: statusText.TrimStart() |
| 778 | local-declaration | 지역 변수를 선언합니다: var text = statusText.TrimStart(); |
| 778 | variable-initializer | 변수의 초기값을 지정합니다: text = statusText.TrimStart() |
| 779 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.StartsWith("JOGGING", StringComparison.OrdinalIgnoreCase) |
| 779 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.StartsWith("MOVING", StringComparison.OrdinalIgnoreCase) |
| 779 | return | 호출자에게 값 또는 제어를 반환합니다: return !text.StartsWith("JOGGING", StringComparison.OrdinalIgnoreCase) && !text.StartsWith("MOVING", StringComparison.OrdinalIgnoreCase); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsGroupJogging` · L782–787

[Drilling.Common/Motion/XPS/CXpsComm.cs:782–787](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L782-L787)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:268–268](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L268-L268) | IsGroupJogging | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:678–678](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L678-L678) | IsGroupJogging | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:687–687](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L687-L687) | IsGroupJogging | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:721–721](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L721-L721) | IsGroupJogging | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 784 | CheckResult | candidate | OverloadResolutionFailure |
| 784 | api.GroupStatusGet | unresolved | None |
| 785 | CheckResult | candidate | OverloadResolutionFailure |
| 785 | api.GroupStatusStringGet | unresolved | None |
| 786 | statusText.TrimStart().StartsWith | unresolved | None |
| 786 | statusText.TrimStart | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 784 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupStatusGet(groupName, out var status, out var statusError), statusError) |
| 784 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupStatusGet(groupName, out var status, out var statusError) |
| 785 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupStatusStringGet(status, out var statusText, out var statusTextError), statusTextError) |
| 785 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupStatusStringGet(status, out var statusText, out var statusTextError) |
| 786 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: statusText.TrimStart().StartsWith("JOGGING", StringComparison.OrdinalIgnoreCase) |
| 786 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: statusText.TrimStart() |
| 786 | return | 호출자에게 값 또는 제어를 반환합니다: return statusText.TrimStart().StartsWith("JOGGING", StringComparison.OrdinalIgnoreCase); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadGroupStatusText` · L789–794

[Drilling.Common/Motion/XPS/CXpsComm.cs:789–794](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L789-L794)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:216–216](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L216-L216) | ReadGroupStatusText | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:227–227](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L227-L227) | ReadGroupStatusText | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:235–235](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L235-L235) | ReadGroupStatusText | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 791 | CheckResult | candidate | OverloadResolutionFailure |
| 791 | api.GroupStatusGet | unresolved | None |
| 792 | CheckResult | candidate | OverloadResolutionFailure |
| 792 | api.GroupStatusStringGet | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 791 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupStatusGet(groupName, out var status, out var statusError), statusError) |
| 791 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupStatusGet(groupName, out var status, out var statusError) |
| 792 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupStatusStringGet(status, out var statusText, out var statusTextError), statusTextError) |
| 792 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupStatusStringGet(status, out var statusText, out var statusTextError) |
| 793 | return | 호출자에게 값 또는 제어를 반환합니다: return statusText; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsNotInitializedStatus` · L796–799

[Drilling.Common/Motion/XPS/CXpsComm.cs:796–799](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L796-L799)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:218–218](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L218-L218) | IsNotInitializedStatus | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:228–228](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L228-L228) | IsNotInitializedStatus | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:237–237](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L237-L237) | IsNotInitializedStatus | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 798 | statusText.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 798 | statusText.Contains | resolved | bool string.Contains(string, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 798 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: statusText.Contains("NOT INIT", StringComparison.OrdinalIgnoreCase) |
| 798 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: statusText.Contains("NOTINIT", StringComparison.OrdinalIgnoreCase) |
| 798 | return | 호출자에게 값 또는 제어를 반환합니다: return statusText.Contains("NOT INIT", StringComparison.OrdinalIgnoreCase) &#124;&#124; statusText.Contains("NOTINIT", StringComparison.OrdinalIgnoreCase); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsDisabledStatus` · L801–804

[Drilling.Common/Motion/XPS/CXpsComm.cs:801–804](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L801-L804)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:228–228](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L228-L228) | IsDisabledStatus | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 803 | statusText.TrimStart().StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 803 | statusText.TrimStart | resolved | string string.TrimStart() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 803 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: statusText.TrimStart().StartsWith("DISABLE", StringComparison.OrdinalIgnoreCase) |
| 803 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: statusText.TrimStart() |
| 803 | return | 호출자에게 값 또는 제어를 반환합니다: return statusText.TrimStart().StartsWith("DISABLE", StringComparison.OrdinalIgnoreCase); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadPositiveDouble` · L806–815

[Drilling.Common/Motion/XPS/CXpsComm.cs:806–815](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L806-L815)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:252–252](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L252-L252) | ReadPositiveDouble | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:252–252](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L252-L252) | ReadPositiveDouble | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:256–256](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L256-L256) | ReadPositiveDouble | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 808 | ReadDouble | resolved | double Drilling.Common.Motion.CXpsComm.ReadDouble(System.Collections.Generic.IReadOnlyList<string>, int, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:453 |
| 811 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 808 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(tokens, index, command) |
| 808 | local-declaration | 지역 변수를 선언합니다: var value = ReadDouble(tokens, index, command); |
| 808 | variable-initializer | 변수의 초기값을 지정합니다: value = ReadDouble(tokens, index, command) |
| 809 | if | 조건에 따라 분기합니다: if (value <= 0.0) |
| 811 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"XPS {command} must be greater than 0.") |
| 811 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"XPS {command} must be greater than 0."); |
| 814 | return | 호출자에게 값 또는 제어를 반환합니다: return value; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadPositiveDouble"]
 N0["L809 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadRequiredFirst` · L817–825

[Drilling.Common/Motion/XPS/CXpsComm.cs:817–825](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L817-L825)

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
| 819 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 821 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 819 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(values[0]) |
| 819 | if | 조건에 따라 분기합니다: if (values is not { Length: > 0 } &#124;&#124; !double.IsFinite(values[0])) |
| 821 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"XPS {valueName} status response is empty or non-finite.") |
| 821 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"XPS {valueName} status response is empty or non-finite."); |
| 824 | return | 호출자에게 값 또는 제어를 반환합니다: return values[0]; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadRequiredFirst"]
 N0["L819 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ParseDigitalIoAddress` · L827–844

[Drilling.Common/Motion/XPS/CXpsComm.cs:827–844](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L827-L844)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:370–370](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L370-L370) | ParseDigitalIoAddress | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 829 | address.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 829 | address.Trim | resolved | string string.Trim() |
| 830 | normalized.LastIndexOfAny | resolved | int string.LastIndexOfAny(char[]) |
| 833 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 836 | normalized[..separatorIndex].TrimEnd | resolved | string string.TrimEnd(char) |
| 837 | normalized[(separatorIndex + 1)..].TrimEnd | resolved | string string.TrimEnd(char) |
| 838 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 838 | int.TryParse | resolved | bool int.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out int) |
| 840 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 829 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: address.Trim().ToUpperInvariant() |
| 829 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: address.Trim() |
| 829 | local-declaration | 지역 변수를 선언합니다: var normalized = address.Trim().ToUpperInvariant(); |
| 829 | variable-initializer | 변수의 초기값을 지정합니다: normalized = address.Trim().ToUpperInvariant() |
| 830 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: normalized.LastIndexOfAny(['.', ':', '/', '[']) |
| 830 | local-declaration | 지역 변수를 선언합니다: var separatorIndex = normalized.LastIndexOfAny(['.', ':', '/', '[']); |
| 830 | variable-initializer | 변수의 초기값을 지정합니다: separatorIndex = normalized.LastIndexOfAny(['.', ':', '/', '[']) |
| 831 | if | 조건에 따라 분기합니다: if (separatorIndex < 1) |
| 833 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"XPS digital IO address is invalid: {address}. Use GPIOName.BitNo, for example GPIO1.0") |
| 833 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"XPS digital IO address is invalid: {address}. Use GPIOName.BitNo, for example GPIO1.0"); |
| 836 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: normalized[..separatorIndex].TrimEnd(']') |
| 836 | local-declaration | 지역 변수를 선언합니다: var gpioName = normalized[..separatorIndex].TrimEnd(']'); |
| 836 | variable-initializer | 변수의 초기값을 지정합니다: gpioName = normalized[..separatorIndex].TrimEnd(']') |
| 837 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: normalized[(separatorIndex + 1)..].TrimEnd(']') |
| 837 | local-declaration | 지역 변수를 선언합니다: var bitText = normalized[(separatorIndex + 1)..].TrimEnd(']'); |
| 837 | variable-initializer | 변수의 초기값을 지정합니다: bitText = normalized[(separatorIndex + 1)..].TrimEnd(']') |
| 838 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(gpioName) |
| 838 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(bitText, NumberStyles.Integer, CultureInfo.InvariantCulture, out var bitNo) |
| 838 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(gpioName) &#124;&#124; !int.TryParse(bitText, NumberStyles.Integer, CultureInfo.InvariantCulture, out var bitNo) &#124;&#124; bitNo < 0 &#124;&#124; bitNo > 15) |
| 840 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"XPS digital IO address is invalid: {address}. Bit number must be 0~15.") |
| 840 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"XPS digital IO address is invalid: {address}. Bit number must be 0~15."); |
| 843 | return | 호출자에게 값 또는 제어를 반환합니다: return (gpioName, bitNo); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ParseDigitalIoAddress"]
 N0["L831 if"]
 M -->|포함| N0
 N1["L838 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SanitizeResponseText` · L846–849

[Drilling.Common/Motion/XPS/CXpsComm.cs:846–849](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L846-L849)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:601–601](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Motion/XPS/CXpsComm.cs#L601-L601) | SanitizeResponseText | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 848 | value.Replace(":", " ", StringComparison.Ordinal).Replace("\r", " ", StringComparison.Ordinal).Replace("\n", " ", StringComparison.Ordinal).Trim | resolved | string string.Trim() |
| 848 | value.Replace(":", " ", StringComparison.Ordinal).Replace("\r", " ", StringComparison.Ordinal).Replace | resolved | string string.Replace(string, string?, System.StringComparison) |
| 848 | value.Replace(":", " ", StringComparison.Ordinal).Replace | resolved | string string.Replace(string, string?, System.StringComparison) |
| 848 | value.Replace | resolved | string string.Replace(string, string?, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 848 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Replace(":", " ", StringComparison.Ordinal).Replace("\r", " ", StringComparison.Ordinal).Replace("\n", " ", StringComparison.Ordinal).Trim() |
| 848 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Replace(":", " ", StringComparison.Ordinal).Replace("\r", " ", StringComparison.Ordinal).Replace("\n", " ", StringComparison.Ordinal) |
| 848 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Replace(":", " ", StringComparison.Ordinal).Replace("\r", " ", StringComparison.Ordinal) |
| 848 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Replace(":", " ", StringComparison.Ordinal) |
| 848 | return | 호출자에게 값 또는 제어를 반환합니다: return value.Replace(":", " ", StringComparison.Ordinal).Replace("\r", " ", StringComparison.Ordinal).Replace("\n", " ", StringComparison.Ordinal).Trim(); |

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
