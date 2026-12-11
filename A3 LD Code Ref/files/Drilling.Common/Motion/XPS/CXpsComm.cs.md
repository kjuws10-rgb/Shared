# Drilling.Common/Motion/XPS/CXpsComm.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 9864b096b93ac57652014d5b64393d6f3bd50097 |
| 원본 SHA256 | 2547fa677b62759bf61624c4dc2fdde006655b9b56079b894b432b3d899ee1f2 |
| 파일 분류 | code |
| 원본 크기/행 | 24,496 bytes / 629 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs) |

## 파일의 역할과 읽는 순서

모션 인터페이스·제어 명령을 정의하거나 전달합니다. 문서 생성 과정에서는 축이나 장비를 움직이지 않았습니다.

![파일 관계도](../../../../diagrams/files/5a9c769138d0b7434886.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CXpsComm | ClassDeclaration | 12–629 | CXpsComm: CCommBase(data, option) |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| _commLock | FieldDeclaration | L15–15 | System.Threading.SemaphoreSlim Drilling.Common.Motion.CXpsComm._commLock |
| _diagnosticLock | FieldDeclaration | L16–16 | object Drilling.Common.Motion.CXpsComm._diagnosticLock |
| _diagnosticSequence | FieldDeclaration | L17–17 | long Drilling.Common.Motion.CXpsComm._diagnosticSequence |
| _lastAppliedDiagnosticSequence | FieldDeclaration | L18–18 | long Drilling.Common.Motion.CXpsComm._lastAppliedDiagnosticSequence |
| _priorityStopGeneration | FieldDeclaration | L19–19 | long Drilling.Common.Motion.CXpsComm._priorityStopGeneration |
| _api | FieldDeclaration | L20–20 | XPS? Drilling.Common.Motion.CXpsComm._api |
| Connect | MethodDeclaration | L21–37 | System.Threading.Tasks.Task Drilling.Common.Motion.CXpsComm.Connect(System.Threading.CancellationToken) |
| Disconnect | MethodDeclaration | L39–51 | System.Threading.Tasks.Task Drilling.Common.Motion.CXpsComm.Disconnect(System.Threading.CancellationToken) |
| Execute | MethodDeclaration | L53–114 | System.Threading.Tasks.Task<string> Drilling.Common.Motion.CXpsComm.Execute(string, System.Threading.CancellationToken) |
| ThrowIfPriorityStopOccurredCallback | LocalFunctionStatement | L63–66 | void ThrowIfPriorityStopOccurredCallback() |
| ConnectLocked | MethodDeclaration | L116–128 | void Drilling.Common.Motion.CXpsComm.ConnectLocked() |
| ExecuteXpsFunction | MethodDeclaration | L130–145 | string Drilling.Common.Motion.CXpsComm.ExecuteXpsFunction(XPS, string, System.Threading.CancellationToken, System.Action?) |
| ExecuteAxisFunction | MethodDeclaration | L147–261 | string Drilling.Common.Motion.CXpsComm.ExecuteAxisFunction(XPS, System.Collections.Generic.IReadOnlyList<string>, System.Threading.CancellationToken, System.Action?) |
| ExecuteIoFunction | MethodDeclaration | L263–288 | string Drilling.Common.Motion.CXpsComm.ExecuteIoFunction(XPS, System.Collections.Generic.IReadOnlyList<string>) |
| ExecuteRawCommand | MethodDeclaration | L290–309 | string Drilling.Common.Motion.CXpsComm.ExecuteRawCommand(XPS, string) |
| ExecuteStatus | LocalFunctionStatement | L297–302 | string ExecuteStatus(XPS) |
| ExecuteSockets | LocalFunctionStatement | L304–308 | string ExecuteSockets(XPS) |
| CloseApi | MethodDeclaration | L311–330 | void Drilling.Common.Motion.CXpsComm.CloseApi() |
| CheckResult | MethodDeclaration | L332–351 | void Drilling.Common.Motion.CXpsComm.CheckResult(XPS, int, string) |
| ReadDouble | MethodDeclaration | L353–361 | double Drilling.Common.Motion.CXpsComm.ReadDouble(System.Collections.Generic.IReadOnlyList<string>, int, string) |
| ExecutePriorityStop | MethodDeclaration | L363–392 | System.Threading.Tasks.Task<string> Drilling.Common.Motion.CXpsComm.ExecutePriorityStop(string, System.Threading.CancellationToken) |
| SelectValue | LocalFunctionStatement | L366–369 | string SelectValue() |
| SelectAggregateexception | LocalFunctionStatement | L371–374 | System.AggregateException? SelectAggregateexception(System.Threading.Tasks.Task<string>) |
| BeginCommandDiagnostic | MethodDeclaration | L394–405 | long Drilling.Common.Motion.CXpsComm.BeginCommandDiagnostic(string) |
| CompletePrimaryCommand | MethodDeclaration | L407–420 | void Drilling.Common.Motion.CXpsComm.CompletePrimaryCommand(long, string) |
| FailPrimaryCommand | MethodDeclaration | L422–437 | string Drilling.Common.Motion.CXpsComm.FailPrimaryCommand(long, System.Exception) |
| CompletePriorityStop | MethodDeclaration | L439–451 | void Drilling.Common.Motion.CXpsComm.CompletePriorityStop(long, string) |
| FailPriorityStop | MethodDeclaration | L453–468 | string Drilling.Common.Motion.CXpsComm.FailPriorityStop(long, System.Exception) |
| CreateErrorResponse | MethodDeclaration | L470–473 | string Drilling.Common.Motion.CXpsComm.CreateErrorResponse(System.Exception) |
| CreateErrorResponse | MethodDeclaration | L475–479 | string Drilling.Common.Motion.CXpsComm.CreateErrorResponse(string) |
| ThrowIfPriorityStopOccurred | MethodDeclaration | L481–487 | void Drilling.Common.Motion.CXpsComm.ThrowIfPriorityStopOccurred(long) |
| SetPrimaryConnected | MethodDeclaration | L489–496 | void Drilling.Common.Motion.CXpsComm.SetPrimaryConnected() |
| SetPrimaryState | MethodDeclaration | L498–504 | void Drilling.Common.Motion.CXpsComm.SetPrimaryState(Drilling.Common.Interface.EN_COMM_STATE) |
| SetPrimaryError | MethodDeclaration | L506–512 | void Drilling.Common.Motion.CXpsComm.SetPrimaryError(System.Exception) |
| ExecutePriorityStopCore | MethodDeclaration | L514–538 | string Drilling.Common.Motion.CXpsComm.ExecutePriorityStopCore(string) |
| IsPriorityStopCommand | MethodDeclaration | L540–550 | bool Drilling.Common.Motion.CXpsComm.IsPriorityStopCommand(string) |
| StopJogAndDisable | MethodDeclaration | L552–576 | void Drilling.Common.Motion.CXpsComm.StopJogAndDisable(XPS, string) |
| IsGroupJogging | MethodDeclaration | L578–583 | bool Drilling.Common.Motion.CXpsComm.IsGroupJogging(XPS, string) |
| ReadPositiveDouble | MethodDeclaration | L585–594 | double Drilling.Common.Motion.CXpsComm.ReadPositiveDouble(System.Collections.Generic.IReadOnlyList<string>, int, string) |
| ReadRequiredFirst | MethodDeclaration | L596–604 | double Drilling.Common.Motion.CXpsComm.ReadRequiredFirst(double[]?, string) |
| ParseDigitalIoAddress | MethodDeclaration | L606–623 | (string GpioName, int BitNo) Drilling.Common.Motion.CXpsComm.ParseDigitalIoAddress(string) |
| SanitizeResponseText | MethodDeclaration | L625–628 | string Drilling.Common.Motion.CXpsComm.SanitizeResponseText(string) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `_commLock` · L15–15

[Drilling.Common/Motion/XPS/CXpsComm.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L15-L15)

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
| 15 | new | resolved | System.Threading.SemaphoreSlim.SemaphoreSlim(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1, 1) |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: _commLock = new(1, 1) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_diagnosticLock` · L16–16

[Drilling.Common/Motion/XPS/CXpsComm.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L16-L16)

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
| 16 | new | resolved | object.Object() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: _diagnosticLock = new() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_diagnosticSequence` · L17–17

[Drilling.Common/Motion/XPS/CXpsComm.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.Common.Motion.CXpsComm._diagnosticSequence |
| 접근/수식자 | Private / private |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lastAppliedDiagnosticSequence` · L18–18

[Drilling.Common/Motion/XPS/CXpsComm.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L18-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.Common.Motion.CXpsComm._lastAppliedDiagnosticSequence |
| 접근/수식자 | Private / private |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_priorityStopGeneration` · L19–19

[Drilling.Common/Motion/XPS/CXpsComm.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.Common.Motion.CXpsComm._priorityStopGeneration |
| 접근/수식자 | Private / private |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_api` · L20–20

[Drilling.Common/Motion/XPS/CXpsComm.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L20-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | XPS? Drilling.Common.Motion.CXpsComm._api |
| 접근/수식자 | Private / private |
| 반환/값 타입 | XPS? |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Connect` · L21–37

[Drilling.Common/Motion/XPS/CXpsComm.cs:21–37](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L21-L37)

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

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 23 | _commLock.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 26 | ConnectLocked | resolved | void Drilling.Common.Motion.CXpsComm.ConnectLocked() · Drilling.Common/Motion/XPS/CXpsComm.cs:116 |
| 30 | CloseApi | resolved | void Drilling.Common.Motion.CXpsComm.CloseApi() · Drilling.Common/Motion/XPS/CXpsComm.cs:311 |
| 31 | SetPrimaryError | resolved | void Drilling.Common.Motion.CXpsComm.SetPrimaryError(System.Exception) · Drilling.Common/Motion/XPS/CXpsComm.cs:506 |
| 35 | _commLock.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 23 | await | 비동기 완료를 기다립니다: await _commLock.WaitAsync(cancellationToken) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _commLock.WaitAsync(cancellationToken) |
| 24 | try | 예외 처리 범위입니다: try |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ConnectLocked() |
| 28 | catch | 지정 예외를 처리합니다: catch (Exception ex) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CloseApi() |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetPrimaryError(ex) |
| 33 | finally | 종료 정리 구간입니다: finally |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _commLock.Release() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Connect"]
 N0["L24 try"]
 M -->|포함| N0
 N1["L28 catch"]
 N0 -->|포함| N1
 N2["L33 finally"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Disconnect` · L39–51

[Drilling.Common/Motion/XPS/CXpsComm.cs:39–51](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L39-L51)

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
| 41 | _commLock.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 44 | CloseApi | resolved | void Drilling.Common.Motion.CXpsComm.CloseApi() · Drilling.Common/Motion/XPS/CXpsComm.cs:311 |
| 45 | SetPrimaryState | resolved | void Drilling.Common.Motion.CXpsComm.SetPrimaryState(Drilling.Common.Interface.EN_COMM_STATE) · Drilling.Common/Motion/XPS/CXpsComm.cs:498 |
| 49 | _commLock.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 41 | await | 비동기 완료를 기다립니다: await _commLock.WaitAsync(cancellationToken) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _commLock.WaitAsync(cancellationToken) |
| 42 | try | 예외 처리 범위입니다: try |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CloseApi() |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetPrimaryState(EN_COMM_STATE.Offline) |
| 47 | finally | 종료 정리 구간입니다: finally |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _commLock.Release() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Disconnect"]
 N0["L42 try"]
 M -->|포함| N0
 N1["L47 finally"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Execute` · L53–114

[Drilling.Common/Motion/XPS/CXpsComm.cs:53–114](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L53-L114)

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
| 55 | Volatile.Read | resolved | long System.Threading.Volatile.Read(ref readonly long) |
| 56 | IsPriorityStopCommand | resolved | bool Drilling.Common.Motion.CXpsComm.IsPriorityStopCommand(string) · Drilling.Common/Motion/XPS/CXpsComm.cs:540 |
| 58 | Interlocked.Increment | resolved | long System.Threading.Interlocked.Increment(ref long) |
| 59 | ExecutePriorityStop | resolved | System.Threading.Tasks.Task<string> Drilling.Common.Motion.CXpsComm.ExecutePriorityStop(string, System.Threading.CancellationToken) · Drilling.Common/Motion/XPS/CXpsComm.cs:363 |
| 62 | _commLock.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 70 | Volatile.Read | resolved | long System.Threading.Volatile.Read(ref readonly long) |
| 72 | CreateErrorResponse | resolved | string Drilling.Common.Motion.CXpsComm.CreateErrorResponse(string) · Drilling.Common/Motion/XPS/CXpsComm.cs:475 |
| 76 | function.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 77 | function.EndsWith | resolved | bool string.EndsWith(string, System.StringComparison) |
| 79 | CreateErrorResponse | resolved | string Drilling.Common.Motion.CXpsComm.CreateErrorResponse(string) · Drilling.Common/Motion/XPS/CXpsComm.cs:475 |
| 82 | BeginCommandDiagnostic | resolved | long Drilling.Common.Motion.CXpsComm.BeginCommandDiagnostic(string) · Drilling.Common/Motion/XPS/CXpsComm.cs:394 |
| 87 | ConnectLocked | resolved | void Drilling.Common.Motion.CXpsComm.ConnectLocked() · Drilling.Common/Motion/XPS/CXpsComm.cs:116 |
| 92 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 95 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 96 | ThrowIfPriorityStopOccurred | resolved | void Drilling.Common.Motion.CXpsComm.ThrowIfPriorityStopOccurred(long) · Drilling.Common/Motion/XPS/CXpsComm.cs:481 |
| 97 | ExecuteXpsFunction | candidate | OverloadResolutionFailure |
| 98 | CompletePrimaryCommand | resolved | void Drilling.Common.Motion.CXpsComm.CompletePrimaryCommand(long, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:407 |
| 107 | FailPrimaryCommand | resolved | string Drilling.Common.Motion.CXpsComm.FailPrimaryCommand(long, System.Exception) · Drilling.Common/Motion/XPS/CXpsComm.cs:422 |
| 112 | _commLock.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Read(ref _priorityStopGeneration) |
| 55 | local-declaration | 지역 변수를 선언합니다: var observedStopGeneration = Volatile.Read(ref _priorityStopGeneration); |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: observedStopGeneration = Volatile.Read(ref _priorityStopGeneration) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsPriorityStopCommand(function) |
| 56 | if | 조건에 따라 분기합니다: if (IsPriorityStopCommand(function)) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.Increment(ref _priorityStopGeneration) |
| 59 | await | 비동기 완료를 기다립니다: await ExecutePriorityStop(function, cancellationToken) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecutePriorityStop(function, cancellationToken) |
| 59 | return | 호출자에게 값 또는 제어를 반환합니다: return await ExecutePriorityStop(function, cancellationToken); |
| 62 | await | 비동기 완료를 기다립니다: await _commLock.WaitAsync(cancellationToken) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _commLock.WaitAsync(cancellationToken) |
| 68 | try | 예외 처리 범위입니다: try |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Read(ref _priorityStopGeneration) |
| 70 | if | 조건에 따라 분기합니다: if (observedStopGeneration != Volatile.Read(ref _priorityStopGeneration)) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateErrorResponse("XPS command invalidated by priority stop.") |
| 72 | return | 호출자에게 값 또는 제어를 반환합니다: return CreateErrorResponse("XPS command invalidated by priority stop."); |
| 75 | if | 조건에 따라 분기합니다: if ((_api is null &#124;&#124; ConnectionState != EN_COMM_STATE.Online) && function.StartsWith("XPS:AXIS:", StringComparison.OrdinalIgnoreCase) && function.EndsWith(":READ", StringComparison.OrdinalIgnoreCase)) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: function.StartsWith("XPS:AXIS:", StringComparison.OrdinalIgnoreCase) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: function.EndsWith(":READ", StringComparison.OrdinalIgnoreCase) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateErrorResponse("XPS primary connection is offline.") |
| 79 | return | 호출자에게 값 또는 제어를 반환합니다: return CreateErrorResponse("XPS primary connection is offline."); |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BeginCommandDiagnostic(function) |
| 82 | local-declaration | 지역 변수를 선언합니다: var diagnosticSequence = BeginCommandDiagnostic(function); |
| 82 | variable-initializer | 변수의 초기값을 지정합니다: diagnosticSequence = BeginCommandDiagnostic(function) |
| 83 | try | 예외 처리 범위입니다: try |
| 85 | if | 조건에 따라 분기합니다: if (_api is null &#124;&#124; ConnectionState != EN_COMM_STATE.Online) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ConnectLocked() |
| 90 | if | 조건에 따라 분기합니다: if (_api is null &#124;&#124; ConnectionState != EN_COMM_STATE.Online) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("XPS primary connection is offline.") |
| 92 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("XPS primary connection is offline."); |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ThrowIfPriorityStopOccurred(observedStopGeneration) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteXpsFunction(_api, function, cancellationToken, ThrowIfPriorityStopOccurredCallback) |
| 97 | local-declaration | 지역 변수를 선언합니다: var response = ExecuteXpsFunction(_api, function, cancellationToken, ThrowIfPriorityStopOccurredCallback); |
| 97 | variable-initializer | 변수의 초기값을 지정합니다: response = ExecuteXpsFunction(_api, function, cancellationToken, ThrowIfPriorityStopOccurredCallback) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CompletePrimaryCommand(diagnosticSequence, response) |
| 99 | return | 호출자에게 값 또는 제어를 반환합니다: return response; |
| 101 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) when (cancellationToken.IsCancellationRequested) |
| 103 | throw | 예외를 발생/전달합니다: throw; |
| 105 | catch | 지정 예외를 처리합니다: catch (Exception ex) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FailPrimaryCommand(diagnosticSequence, ex) |
| 107 | return | 호출자에게 값 또는 제어를 반환합니다: return FailPrimaryCommand(diagnosticSequence, ex); |
| 110 | finally | 종료 정리 구간입니다: finally |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _commLock.Release() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Execute"]
 N0["L56 if"]
 M -->|포함| N0
 N1["L68 try"]
 M -->|포함| N1
 N2["L70 if"]
 N1 -->|포함| N2
 N3["L75 if"]
 N1 -->|포함| N3
 N4["L83 try"]
 N1 -->|포함| N4
 N5["L85 if"]
 N4 -->|포함| N5
 N6["L90 if"]
 N4 -->|포함| N6
 N7["L101 catch"]
 N4 -->|포함| N7
 N8["L105 catch"]
 N4 -->|포함| N8
 N9["L110 finally"]
 N1 -->|포함| N9
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ThrowIfPriorityStopOccurredCallback` · L63–66

[Drilling.Common/Motion/XPS/CXpsComm.cs:63–66](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L63-L66)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void ThrowIfPriorityStopOccurredCallback() |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 65 | ThrowIfPriorityStopOccurred | resolved | void Drilling.Common.Motion.CXpsComm.ThrowIfPriorityStopOccurred(long) · Drilling.Common/Motion/XPS/CXpsComm.cs:481 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ThrowIfPriorityStopOccurred(observedStopGeneration) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ConnectLocked` · L116–128

[Drilling.Common/Motion/XPS/CXpsComm.cs:116–128](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L116-L128)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CXpsComm.ConnectLocked() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L26-L26) | ConnectLocked | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:87–87](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L87-L87) | ConnectLocked | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 118 | CloseApi | resolved | void Drilling.Common.Motion.CXpsComm.CloseApi() · Drilling.Common/Motion/XPS/CXpsComm.cs:311 |
| 119 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 121 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 124 | new XPS | unresolved | None |
| 125 | _api.OpenInstrument | unresolved | None |
| 126 | CheckResult | candidate | OverloadResolutionFailure |
| 127 | SetPrimaryConnected | resolved | void Drilling.Common.Motion.CXpsComm.SetPrimaryConnected() · Drilling.Common/Motion/XPS/CXpsComm.cs:489 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CloseApi() |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(Option.RemoteAddress) |
| 119 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(Option.RemoteAddress) &#124;&#124; Option.Port <= 0) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("XPS endpoint is invalid.") |
| 121 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("XPS endpoint is invalid."); |
| 124 | assignment | 값을 대상에 대입합니다: _api = new XPS() |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new XPS() |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _api.OpenInstrument(Option.RemoteAddress, Option.Port, Option.TimeoutMs) |
| 125 | local-declaration | 지역 변수를 선언합니다: var result = _api.OpenInstrument(Option.RemoteAddress, Option.Port, Option.TimeoutMs); |
| 125 | variable-initializer | 변수의 초기값을 지정합니다: result = _api.OpenInstrument(Option.RemoteAddress, Option.Port, Option.TimeoutMs) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(_api, result, "OpenInstrument") |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetPrimaryConnected() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ConnectLocked"]
 N0["L119 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteXpsFunction` · L130–145

[Drilling.Common/Motion/XPS/CXpsComm.cs:130–145](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L130-L145)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CXpsComm.ExecuteXpsFunction(XPS, string, System.Threading.CancellationToken, System.Action?) |
| 접근/수식자 | Private / private, static |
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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:525–525](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L525-L525) | ExecuteXpsFunction | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 132 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 133 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |
| 134 | function.Split | resolved | string[] string.Split(char, System.StringSplitOptions) |
| 135 | tokens[0].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 137 | ExecuteRawCommand | resolved | string Drilling.Common.Motion.CXpsComm.ExecuteRawCommand(XPS, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:290 |
| 140 | tokens[1].ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 142 | ExecuteAxisFunction | resolved | string Drilling.Common.Motion.CXpsComm.ExecuteAxisFunction(XPS, System.Collections.Generic.IReadOnlyList<string>, System.Threading.CancellationToken, System.Action?) · Drilling.Common/Motion/XPS/CXpsComm.cs:147 |
| 143 | ExecuteIoFunction | resolved | string Drilling.Common.Motion.CXpsComm.ExecuteIoFunction(XPS, System.Collections.Generic.IReadOnlyList<string>) · Drilling.Common/Motion/XPS/CXpsComm.cs:263 |
| 144 | ExecuteRawCommand | resolved | string Drilling.Common.Motion.CXpsComm.ExecuteRawCommand(XPS, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:290 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke() |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: function.Split(':', StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries) |
| 134 | local-declaration | 지역 변수를 선언합니다: var tokens = function.Split(':', StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries); |
| 134 | variable-initializer | 변수의 초기값을 지정합니다: tokens = function.Split(':', StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries) |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[0].Equals("XPS", StringComparison.OrdinalIgnoreCase) |
| 135 | if | 조건에 따라 분기합니다: if (tokens.Length < 2 &#124;&#124; !tokens[0].Equals("XPS", StringComparison.OrdinalIgnoreCase)) |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteRawCommand(api, function) |
| 137 | return | 호출자에게 값 또는 제어를 반환합니다: return ExecuteRawCommand(api, function); |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[1].ToUpperInvariant() |
| 140 | return | 호출자에게 값 또는 제어를 반환합니다: return tokens[1].ToUpperInvariant() switch { "AXIS" => ExecuteAxisFunction(api, tokens, cancellationToken, validateCommandGeneration), "IO" => ExecuteIoFunction(api, tokens), _ => ExecuteRawCommand(api, function)}; |
| 140 | switch-expression | 값별 결과식을 선택합니다: tokens[1].ToUpperInvariant() switch { "AXIS" => ExecuteAxisFunction(api, tokens, cancellationToken, validateCommandGeneration), "IO" => ExecuteIoFunction(api, tokens), _ => ExecuteRawCommand(api, function)} |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxisFunction(api, tokens, cancellationToken, validateCommandGeneration) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteIoFunction(api, tokens) |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteRawCommand(api, function) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteXpsFunction"]
 N0["L135 if"]
 M -->|포함| N0
 N1["L140 switch-expression"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteAxisFunction` · L147–261

[Drilling.Common/Motion/XPS/CXpsComm.cs:147–261](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L147-L261)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CXpsComm.ExecuteAxisFunction(XPS, System.Collections.Generic.IReadOnlyList<string>, System.Threading.CancellationToken, System.Action?) |
| 접근/수식자 | Private / private, static |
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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:142–142](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L142-L142) | ExecuteAxisFunction | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 151 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 157 | tokens[commandIndex].ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 158 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 159 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |
| 163 | CheckResult | candidate | OverloadResolutionFailure |
| 163 | api.GroupMotionEnable | unresolved | None |
| 166 | CheckResult | candidate | OverloadResolutionFailure |
| 166 | api.GroupMotionDisable | unresolved | None |
| 169 | CheckResult | candidate | OverloadResolutionFailure |
| 169 | api.GroupInitialize | unresolved | None |
| 170 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |
| 171 | CheckResult | candidate | OverloadResolutionFailure |
| 171 | api.GroupHomeSearch | unresolved | None |
| 174 | CheckResult | candidate | OverloadResolutionFailure |
| 174 | api.GroupMoveAbsolute | unresolved | None |
| 174 | ReadDouble | resolved | double Drilling.Common.Motion.CXpsComm.ReadDouble(System.Collections.Generic.IReadOnlyList<string>, int, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:353 |
| 177 | CheckResult | candidate | OverloadResolutionFailure |
| 177 | api.GroupMoveRelative | unresolved | None |
| 177 | ReadDouble | resolved | double Drilling.Common.Motion.CXpsComm.ReadDouble(System.Collections.Generic.IReadOnlyList<string>, int, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:353 |
| 180 | CheckResult | candidate | OverloadResolutionFailure |
| 180 | api.PositionerSGammaVelocityAndAccelerationSet | unresolved | None |
| 180 | ReadPositiveDouble | resolved | double Drilling.Common.Motion.CXpsComm.ReadPositiveDouble(System.Collections.Generic.IReadOnlyList<string>, int, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:585 |
| 180 | ReadPositiveDouble | resolved | double Drilling.Common.Motion.CXpsComm.ReadPositiveDouble(System.Collections.Generic.IReadOnlyList<string>, int, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:585 |
| 183 | ReadDouble | resolved | double Drilling.Common.Motion.CXpsComm.ReadDouble(System.Collections.Generic.IReadOnlyList<string>, int, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:353 |
| 184 | ReadPositiveDouble | resolved | double Drilling.Common.Motion.CXpsComm.ReadPositiveDouble(System.Collections.Generic.IReadOnlyList<string>, int, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:585 |
| 185 | Math.Abs | resolved | double System.Math.Abs(double) |
| 187 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 192 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |
| 193 | CheckResult | candidate | OverloadResolutionFailure |
| 193 | api.GroupJogModeEnable | unresolved | None |
| 194 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 195 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |
| 196 | CheckResult | candidate | OverloadResolutionFailure |
| 196 | api.GroupJogParametersSet | unresolved | None |
| 197 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 198 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |
| 204 | StopJogAndDisable | resolved | void Drilling.Common.Motion.CXpsComm.StopJogAndDisable(XPS, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:552 |
| 208 | new AggregateException | resolved | System.AggregateException.AggregateException(string?, params System.Exception[]) |
| 216 | StopJogAndDisable | resolved | void Drilling.Common.Motion.CXpsComm.StopJogAndDisable(XPS, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:552 |
| 219 | CheckResult | candidate | OverloadResolutionFailure |
| 219 | api.GroupMoveAbort | unresolved | None |
| 222 | CheckResult | candidate | OverloadResolutionFailure |
| 222 | api.GroupInitialize | unresolved | None |
| 225 | CheckResult | candidate | OverloadResolutionFailure |
| 225 | api.GroupPositionCurrentGet | unresolved | None |
| 226 | ReadRequiredFirst | candidate | OverloadResolutionFailure |
| 227 | CheckResult | candidate | OverloadResolutionFailure |
| 227 | api.GroupStatusGet | unresolved | None |
| 228 | CheckResult | candidate | OverloadResolutionFailure |
| 228 | api.GroupStatusStringGet | unresolved | None |
| 229 | CheckResult | candidate | OverloadResolutionFailure |
| 229 | api.GroupMotionStatusGet | unresolved | None |
| 232 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 235 | CheckResult | candidate | OverloadResolutionFailure |
| 235 | api.PositionerHardwareStatusGet | unresolved | None |
| 236 | CheckResult | candidate | OverloadResolutionFailure |
| 236 | api.GroupVelocityCurrentGet | unresolved | None |
| 237 | ReadRequiredFirst | candidate | OverloadResolutionFailure |
| 238 | CheckResult | candidate | OverloadResolutionFailure |
| 238 | api.GroupAccelerationCurrentGet | unresolved | None |
| 239 | ReadRequiredFirst | candidate | OverloadResolutionFailure |
| 240 | string.Join | candidate | OverloadResolutionFailure |
| 246 | positionValue.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 248 | SanitizeResponseText | candidate | OverloadResolutionFailure |
| 250 | motionStatus[0].ToString | unresolved | None |
| 252 | hardwareStatus.ToString | unresolved | None |
| 254 | velocity.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 256 | acceleration.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 259 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 149 | if | 조건에 따라 분기합니다: if (tokens.Count < 5) |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("XPS axis command is invalid.") |
| 151 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("XPS axis command is invalid."); |
| 154 | local-declaration | 지역 변수를 선언합니다: var axisName = tokens[3]; |
| 154 | variable-initializer | 변수의 초기값을 지정합니다: axisName = tokens[3] |
| 155 | conditional-expression | 조건에 따라 결과식을 선택합니다: tokens.Count >= 6 ? tokens[4] : axisName |
| 155 | local-declaration | 지역 변수를 선언합니다: var groupName = tokens.Count >= 6 ? tokens[4] : axisName; |
| 155 | variable-initializer | 변수의 초기값을 지정합니다: groupName = tokens.Count >= 6 ? tokens[4] : axisName |
| 156 | conditional-expression | 조건에 따라 결과식을 선택합니다: tokens.Count >= 6 ? 5 : 4 |
| 156 | local-declaration | 지역 변수를 선언합니다: var commandIndex = tokens.Count >= 6 ? 5 : 4; |
| 156 | variable-initializer | 변수의 초기값을 지정합니다: commandIndex = tokens.Count >= 6 ? 5 : 4 |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[commandIndex].ToUpperInvariant() |
| 157 | local-declaration | 지역 변수를 선언합니다: var command = tokens[commandIndex].ToUpperInvariant(); |
| 157 | variable-initializer | 변수의 초기값을 지정합니다: command = tokens[commandIndex].ToUpperInvariant() |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke() |
| 160 | switch | 값에 따라 분기합니다: switch (command) |
| 162 | case | 분기값/패턴의 구간입니다: case "SERVO_ON": |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupMotionEnable(groupName, out var servoOnError), servoOnError) |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupMotionEnable(groupName, out var servoOnError) |
| 164 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{axisName}:SERVO_ON"; |
| 165 | case | 분기값/패턴의 구간입니다: case "SERVO_OFF": |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupMotionDisable(groupName, out var servoOffError), servoOffError) |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupMotionDisable(groupName, out var servoOffError) |
| 167 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{axisName}:SERVO_OFF"; |
| 168 | case | 분기값/패턴의 구간입니다: case "HOME": |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupInitialize(groupName, out var initializeError), initializeError) |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupInitialize(groupName, out var initializeError) |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke() |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupHomeSearch(groupName, out var homeError), homeError) |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupHomeSearch(groupName, out var homeError) |
| 172 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{axisName}:HOME"; |
| 173 | case | 분기값/패턴의 구간입니다: case "MOVE_ABS": |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupMoveAbsolute(groupName, [ReadDouble(tokens, commandIndex + 1, "MOVE_ABS")], 1, out var moveAbsError), moveAbsError) |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupMoveAbsolute(groupName, [ReadDouble(tokens, commandIndex + 1, "MOVE_ABS")], 1, out var moveAbsError) |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(tokens, commandIndex + 1, "MOVE_ABS") |
| 175 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{axisName}:MOVE_ABS"; |
| 176 | case | 분기값/패턴의 구간입니다: case "MOVE_REL": |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupMoveRelative(groupName, [ReadDouble(tokens, commandIndex + 1, "MOVE_REL")], 1, out var moveRelError), moveRelError) |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupMoveRelative(groupName, [ReadDouble(tokens, commandIndex + 1, "MOVE_REL")], 1, out var moveRelError) |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(tokens, commandIndex + 1, "MOVE_REL") |
| 178 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{axisName}:MOVE_REL"; |
| 179 | case | 분기값/패턴의 구간입니다: case "SET_PROFILE": |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.PositionerSGammaVelocityAndAccelerationSet(axisName, ReadPositiveDouble(tokens, commandIndex + 1, "SET_PROFILE VELOCITY"), ReadPositiveDouble(tokens, commandIndex + 2, "SET_PROFILE ACCELERATION"), ou… |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.PositionerSGammaVelocityAndAccelerationSet(axisName, ReadPositiveDouble(tokens, commandIndex + 1, "SET_PROFILE VELOCITY"), ReadPositiveDouble(tokens, commandIndex + 2, "SET_PROFILE ACCELERATION"), out var profileErro… |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadPositiveDouble(tokens, commandIndex + 1, "SET_PROFILE VELOCITY") |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadPositiveDouble(tokens, commandIndex + 2, "SET_PROFILE ACCELERATION") |
| 181 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{axisName}:SET_PROFILE"; |
| 182 | case | 분기값/패턴의 구간입니다: case "JOG": |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(tokens, commandIndex + 1, "JOG VELOCITY") |
| 183 | local-declaration | 지역 변수를 선언합니다: var jogVelocity = ReadDouble(tokens, commandIndex + 1, "JOG VELOCITY"); |
| 183 | variable-initializer | 변수의 초기값을 지정합니다: jogVelocity = ReadDouble(tokens, commandIndex + 1, "JOG VELOCITY") |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadPositiveDouble(tokens, commandIndex + 2, "JOG ACCELERATION") |
| 184 | local-declaration | 지역 변수를 선언합니다: var jogAcceleration = ReadPositiveDouble(tokens, commandIndex + 2, "JOG ACCELERATION"); |
| 184 | variable-initializer | 변수의 초기값을 지정합니다: jogAcceleration = ReadPositiveDouble(tokens, commandIndex + 2, "JOG ACCELERATION") |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(jogVelocity) |
| 185 | if | 조건에 따라 분기합니다: if (Math.Abs(jogVelocity) <= double.Epsilon) |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("XPS JOG velocity must not be zero.") |
| 187 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("XPS JOG velocity must not be zero."); |
| 190 | try | 예외 처리 범위입니다: try |
| 192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke() |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupJogModeEnable(groupName, out var jogEnableError), jogEnableError) |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupJogModeEnable(groupName, out var jogEnableError) |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke() |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupJogParametersSet(groupName, [jogVelocity], [jogAcceleration], 1, out var jogSetError), jogSetError) |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupJogParametersSet(groupName, [jogVelocity], [jogAcceleration], 1, out var jogSetError) |
| 197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke() |
| 200 | catch | 지정 예외를 처리합니다: catch (Exception jogException) |
| 202 | try | 예외 처리 범위입니다: try |
| 204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StopJogAndDisable(api, groupName) |
| 206 | catch | 지정 예외를 처리합니다: catch (Exception cleanupException) |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new AggregateException("XPS jog start and cleanup both failed.", jogException, cleanupException) |
| 208 | throw | 예외를 발생/전달합니다: throw new AggregateException("XPS jog start and cleanup both failed.", jogException, cleanupException); |
| 211 | throw | 예외를 발생/전달합니다: throw; |
| 214 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{axisName}:JOG"; |
| 215 | case | 분기값/패턴의 구간입니다: case "JOG_STOP": |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StopJogAndDisable(api, groupName) |
| 217 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{axisName}:JOG_STOP"; |
| 218 | case | 분기값/패턴의 구간입니다: case "STOP": |
| 219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupMoveAbort(groupName, out var stopError), stopError) |
| 219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupMoveAbort(groupName, out var stopError) |
| 220 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{axisName}:STOP"; |
| 221 | case | 분기값/패턴의 구간입니다: case "RESET_ALARM": |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupInitialize(groupName, out var resetError), resetError) |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupInitialize(groupName, out var resetError) |
| 223 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:AXIS:{axisName}:RESET_ALARM"; |
| 224 | case | 분기값/패턴의 구간입니다: case "READ": |
| 225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupPositionCurrentGet(groupName, out var position, 1, out var readError), readError) |
| 225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupPositionCurrentGet(groupName, out var position, 1, out var readError) |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadRequiredFirst(position, "position") |
| 226 | local-declaration | 지역 변수를 선언합니다: var positionValue = ReadRequiredFirst(position, "position"); |
| 226 | variable-initializer | 변수의 초기값을 지정합니다: positionValue = ReadRequiredFirst(position, "position") |
| 227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupStatusGet(groupName, out var groupStatus, out var groupStatusError), groupStatusError) |
| 227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupStatusGet(groupName, out var groupStatus, out var groupStatusError) |
| 228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupStatusStringGet(groupStatus, out var groupStatusText, out var groupStatusTextError), groupStatusTextError) |
| 228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupStatusStringGet(groupStatus, out var groupStatusText, out var groupStatusTextError) |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupMotionStatusGet(groupName, out var motionStatus, 1, out var motionStatusError), motionStatusError) |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupMotionStatusGet(groupName, out var motionStatus, 1, out var motionStatusError) |
| 230 | if | 조건에 따라 분기합니다: if (motionStatus.Length == 0) |
| 232 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("XPS motion status response is empty.") |
| 232 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("XPS motion status response is empty."); |
| 235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.PositionerHardwareStatusGet(axisName, out var hardwareStatus, out var hardwareStatusError), hardwareStatusError) |
| 235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.PositionerHardwareStatusGet(axisName, out var hardwareStatus, out var hardwareStatusError) |
| 236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupVelocityCurrentGet(groupName, out var currentVelocity, 1, out var velocityError), velocityError) |
| 236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupVelocityCurrentGet(groupName, out var currentVelocity, 1, out var velocityError) |
| 237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadRequiredFirst(currentVelocity, "velocity") |
| 237 | local-declaration | 지역 변수를 선언합니다: var velocity = ReadRequiredFirst(currentVelocity, "velocity"); |
| 237 | variable-initializer | 변수의 초기값을 지정합니다: velocity = ReadRequiredFirst(currentVelocity, "velocity") |
| 238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupAccelerationCurrentGet(groupName, out var currentAcceleration, 1, out var accelerationError), accelerationError) |
| 238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupAccelerationCurrentGet(groupName, out var currentAcceleration, 1, out var accelerationError) |
| 239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadRequiredFirst(currentAcceleration, "acceleration") |
| 239 | local-declaration | 지역 변수를 선언합니다: var acceleration = ReadRequiredFirst(currentAcceleration, "acceleration"); |
| 239 | variable-initializer | 변수의 초기값을 지정합니다: acceleration = ReadRequiredFirst(currentAcceleration, "acceleration") |
| 240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join( ":", "OK", "AXIS", axisName, "FPOS", positionValue.ToString("F6", CultureInfo.InvariantCulture), "GROUP_STATUS_TEXT", SanitizeResponseText(groupStatusText), "MOTION_STATUS", motionStatus[0].ToString(CultureI… |
| 240 | return | 호출자에게 값 또는 제어를 반환합니다: return string.Join( ":", "OK", "AXIS", axisName, "FPOS", positionValue.ToString("F6", CultureInfo.InvariantCulture), "GROUP_STATUS_TEXT", SanitizeResponseText(groupStatusText), "MOTION_STATUS", motionStatus[0].ToString(CultureInfo |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: positionValue.ToString("F6", CultureInfo.InvariantCulture) |
| 248 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SanitizeResponseText(groupStatusText) |
| 250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: motionStatus[0].ToString(CultureInfo.InvariantCulture) |
| 252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: hardwareStatus.ToString(CultureInfo.InvariantCulture) |
| 254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: velocity.ToString("F6", CultureInfo.InvariantCulture) |
| 256 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: acceleration.ToString("F6", CultureInfo.InvariantCulture) |
| 258 | case | 분기값/패턴의 구간입니다: default: |
| 259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"XPS axis command is unknown: {command}") |
| 259 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"XPS axis command is unknown: {command}"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteAxisFunction"]
 N0["L149 if"]
 M -->|포함| N0
 N1["L160 switch"]
 M -->|포함| N1
 N2["L185 if"]
 N1 -->|포함| N2
 N3["L190 try"]
 N1 -->|포함| N3
 N4["L200 catch"]
 N3 -->|포함| N4
 N5["L202 try"]
 N4 -->|포함| N5
 N6["L206 catch"]
 N5 -->|포함| N6
 N7["L230 if"]
 N1 -->|포함| N7
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteIoFunction` · L263–288

[Drilling.Common/Motion/XPS/CXpsComm.cs:263–288](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L263-L288)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:143–143](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L143-L143) | ExecuteIoFunction | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 267 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 270 | tokens[2].Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 270 | tokens[2].Trim | resolved | string string.Trim() |
| 271 | ParseDigitalIoAddress | resolved | (string GpioName, int BitNo) Drilling.Common.Motion.CXpsComm.ParseDigitalIoAddress(string) · Drilling.Common/Motion/XPS/CXpsComm.cs:606 |
| 272 | tokens[3].ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 276 | CheckResult | candidate | OverloadResolutionFailure |
| 276 | api.GPIODigitalGet | unresolved | None |
| 282 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 286 | CheckResult | candidate | OverloadResolutionFailure |
| 286 | api.GPIODigitalSet | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 265 | if | 조건에 따라 분기합니다: if (tokens.Count < 4) |
| 267 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("XPS IO command is invalid.") |
| 267 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("XPS IO command is invalid."); |
| 270 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[2].Trim().ToUpperInvariant() |
| 270 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[2].Trim() |
| 270 | local-declaration | 지역 변수를 선언합니다: var address = tokens[2].Trim().ToUpperInvariant(); |
| 270 | variable-initializer | 변수의 초기값을 지정합니다: address = tokens[2].Trim().ToUpperInvariant() |
| 271 | assignment | 값을 대상에 대입합니다: var(gpioName, bitNo) = ParseDigitalIoAddress(address) |
| 271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ParseDigitalIoAddress(address) |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[3].ToUpperInvariant() |
| 272 | local-declaration | 지역 변수를 선언합니다: var command = tokens[3].ToUpperInvariant(); |
| 272 | variable-initializer | 변수의 초기값을 지정합니다: command = tokens[3].ToUpperInvariant() |
| 273 | local-declaration | 지역 변수를 선언합니다: var mask = checked((ushort)(1 << bitNo)); |
| 273 | variable-initializer | 변수의 초기값을 지정합니다: mask = checked((ushort)(1 << bitNo)) |
| 274 | if | 조건에 따라 분기합니다: if (command == "READ") |
| 276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GPIODigitalGet(gpioName, out var value, out var readError), readError) |
| 276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GPIODigitalGet(gpioName, out var value, out var readError) |
| 277 | conditional-expression | 조건에 따라 결과식을 선택합니다: (value & mask) != 0 ? "ON" : "OFF" |
| 277 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:IO:{address}:{((value & mask) != 0 ? "ON" : "OFF")}"; |
| 280 | if | 조건에 따라 분기합니다: if (command is not ("ON" or "OFF")) |
| 282 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"XPS IO command is unknown: {command}") |
| 282 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"XPS IO command is unknown: {command}"); |
| 285 | conditional-expression | 조건에 따라 결과식을 선택합니다: command == "ON" ? mask : (ushort)0 |
| 285 | local-declaration | 지역 변수를 선언합니다: var output = command == "ON" ? mask : (ushort)0; |
| 285 | variable-initializer | 변수의 초기값을 지정합니다: output = command == "ON" ? mask : (ushort)0 |
| 286 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GPIODigitalSet(gpioName, mask, output, out var writeError), writeError) |
| 286 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GPIODigitalSet(gpioName, mask, output, out var writeError) |
| 287 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:IO:{address}:{command}"; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteIoFunction"]
 N0["L265 if"]
 M -->|포함| N0
 N1["L274 if"]
 M -->|포함| N1
 N2["L280 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteRawCommand` · L290–309

[Drilling.Common/Motion/XPS/CXpsComm.cs:290–309](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L290-L309)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:137–137](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L137-L137) | ExecuteRawCommand | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:144–144](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L144-L144) | ExecuteRawCommand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 292 | function.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 292 | function.Trim | resolved | string string.Trim() |
| 294 | ExecuteStatus | resolved | string ExecuteStatus(XPS) · Drilling.Common/Motion/XPS/CXpsComm.cs:297 |
| 295 | ExecuteSockets | resolved | string ExecuteSockets(XPS) · Drilling.Common/Motion/XPS/CXpsComm.cs:304 |
| 296 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: function.Trim().ToUpperInvariant() |
| 292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: function.Trim() |
| 292 | return | 호출자에게 값 또는 제어를 반환합니다: return function.Trim().ToUpperInvariant() switch { "STATUS" => ExecuteStatus(api), "SOCKETS" => ExecuteSockets(api), _ => throw new InvalidOperationException($"XPS raw command is not supported yet: {function}")}; |
| 292 | switch-expression | 값별 결과식을 선택합니다: function.Trim().ToUpperInvariant() switch { "STATUS" => ExecuteStatus(api), "SOCKETS" => ExecuteSockets(api), _ => throw new InvalidOperationException($"XPS raw command is not supported yet: {function}")} |
| 294 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteStatus(api) |
| 295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteSockets(api) |
| 296 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"XPS raw command is not supported yet: {function}") |
| 296 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"XPS raw command is not supported yet: {function}") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteRawCommand"]
 N0["L292 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ExecuteStatus` · L297–302

[Drilling.Common/Motion/XPS/CXpsComm.cs:297–302](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L297-L302)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:294–294](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L294-L294) | ExecuteStatus | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 299 | CheckResult | candidate | OverloadResolutionFailure |
| 299 | xps.ControllerStatusGet | unresolved | None |
| 300 | CheckResult | candidate | OverloadResolutionFailure |
| 300 | xps.ControllerStatusStringGet | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 299 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(xps, xps.ControllerStatusGet(out var status, out var statusError), statusError) |
| 299 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: xps.ControllerStatusGet(out var status, out var statusError) |
| 300 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(xps, xps.ControllerStatusStringGet(status, out var statusText, out var statusTextError), statusTextError) |
| 300 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: xps.ControllerStatusStringGet(status, out var statusText, out var statusTextError) |
| 301 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:STATUS:{status}:{statusText}"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ExecuteSockets` · L304–308

[Drilling.Common/Motion/XPS/CXpsComm.cs:304–308](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L304-L308)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:295–295](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L295-L295) | ExecuteSockets | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 306 | CheckResult | candidate | OverloadResolutionFailure |
| 306 | xps.SocketsStatusGet | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(xps, xps.SocketsStatusGet(out var result, out var socketError), socketError) |
| 306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: xps.SocketsStatusGet(out var result, out var socketError) |
| 307 | return | 호출자에게 값 또는 제어를 반환합니다: return $"OK:SOCKETS:{result}"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CloseApi` · L311–330

[Drilling.Common/Motion/XPS/CXpsComm.cs:311–330](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L311-L330)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CXpsComm.CloseApi() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L30-L30) | CloseApi | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L44-L44) | CloseApi | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:118–118](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L118-L118) | CloseApi | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 320 | _api.CloseInstrument | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 313 | if | 조건에 따라 분기합니다: if (_api is null) |
| 315 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 318 | try | 예외 처리 범위입니다: try |
| 320 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _api.CloseInstrument() |
| 322 | catch | 지정 예외를 처리합니다: catch  |
| 326 | finally | 종료 정리 구간입니다: finally |
| 328 | assignment | 값을 대상에 대입합니다: _api = null |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CloseApi"]
 N0["L313 if"]
 M -->|포함| N0
 N1["L318 try"]
 M -->|포함| N1
 N2["L322 catch"]
 N1 -->|포함| N2
 N3["L326 finally"]
 N1 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CheckResult` · L332–351

[Drilling.Common/Motion/XPS/CXpsComm.cs:332–351](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L332-L351)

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
| 342 | api.ErrorStringGet | unresolved | None |
| 349 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 350 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 334 | if | 조건에 따라 분기합니다: if (result == 0) |
| 336 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 339 | local-declaration | 지역 변수를 선언합니다: var error = ""; |
| 339 | variable-initializer | 변수의 초기값을 지정합니다: error = "" |
| 340 | try | 예외 처리 범위입니다: try |
| 342 | assignment | 값을 대상에 대입합니다: _ = api.ErrorStringGet(result, out error, out _) |
| 342 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.ErrorStringGet(result, out error, out _) |
| 344 | catch | 지정 예외를 처리합니다: catch  |
| 346 | assignment | 값을 대상에 대입합니다: error = "" |
| 349 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(error) |
| 349 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(error) ? detail : error |
| 349 | local-declaration | 지역 변수를 선언합니다: var message = string.IsNullOrWhiteSpace(error) ? detail : error; |
| 349 | variable-initializer | 변수의 초기값을 지정합니다: message = string.IsNullOrWhiteSpace(error) ? detail : error |
| 350 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"XPS command failed. Code={result}, Detail={message}") |
| 350 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"XPS command failed. Code={result}, Detail={message}"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CheckResult"]
 N0["L334 if"]
 M -->|포함| N0
 N1["L340 try"]
 M -->|포함| N1
 N2["L344 catch"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadDouble` · L353–361

[Drilling.Common/Motion/XPS/CXpsComm.cs:353–361](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L353-L361)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:174–174](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L174-L174) | ReadDouble | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:177–177](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L177-L177) | ReadDouble | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:183–183](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L183-L183) | ReadDouble | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:587–587](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L587-L587) | ReadDouble | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 355 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 355 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 357 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(tokens[index], NumberStyles.Float, CultureInfo.InvariantCulture, out var result) |
| 355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(result) |
| 355 | if | 조건에 따라 분기합니다: if (tokens.Count <= index &#124;&#124; !double.TryParse(tokens[index], NumberStyles.Float, CultureInfo.InvariantCulture, out var result) &#124;&#124; !double.IsFinite(result)) |
| 357 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"XPS {command} parameter must be finite.") |
| 357 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"XPS {command} parameter must be finite."); |
| 360 | return | 호출자에게 값 또는 제어를 반환합니다: return result; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadDouble"]
 N0["L355 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecutePriorityStop` · L363–392

[Drilling.Common/Motion/XPS/CXpsComm.cs:363–392](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L363-L392)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:59–59](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L59-L59) | ExecutePriorityStop | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 365 | BeginCommandDiagnostic | resolved | long Drilling.Common.Motion.CXpsComm.BeginCommandDiagnostic(string) · Drilling.Common/Motion/XPS/CXpsComm.cs:394 |
| 378 | Task.Factory.StartNew | resolved | System.Threading.Tasks.Task<string> System.Threading.Tasks.TaskFactory.StartNew<string>(System.Func<string>, System.Threading.CancellationToken, System.Threading.Tasks.TaskCreationOptions, System.Threading.Tasks.TaskScheduler) |
| 379 | stopTask.ContinueWith | resolved | System.Threading.Tasks.Task<System.AggregateException?> System.Threading.Tasks.Task<string>.ContinueWith<System.AggregateException?>(System.Func<System.Threading.Tasks.Task<string>, System.AggregateException?>, System.Threading.CancellationToken, System.Threading.Tasks.TaskContinuationOptions, System.Threading.Tasks.TaskScheduler) |
| 380 | stopTask.WaitAsync | resolved | System.Threading.Tasks.Task<string> System.Threading.Tasks.Task<string>.WaitAsync(System.Threading.CancellationToken) |
| 381 | CompletePriorityStop | resolved | void Drilling.Common.Motion.CXpsComm.CompletePriorityStop(long, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:439 |
| 386 | FailPriorityStop | resolved | string Drilling.Common.Motion.CXpsComm.FailPriorityStop(long, System.Exception) · Drilling.Common/Motion/XPS/CXpsComm.cs:453 |
| 386 | new TimeoutException | resolved | System.TimeoutException.TimeoutException(string?, System.Exception?) |
| 390 | FailPriorityStop | resolved | string Drilling.Common.Motion.CXpsComm.FailPriorityStop(long, System.Exception) · Drilling.Common/Motion/XPS/CXpsComm.cs:453 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 365 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BeginCommandDiagnostic(function) |
| 365 | local-declaration | 지역 변수를 선언합니다: var diagnosticSequence = BeginCommandDiagnostic(function); |
| 365 | variable-initializer | 변수의 초기값을 지정합니다: diagnosticSequence = BeginCommandDiagnostic(function) |
| 376 | try | 예외 처리 범위입니다: try |
| 378 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Factory.StartNew(SelectValue, CancellationToken.None, TaskCreationOptions.LongRunning &#124; TaskCreationOptions.DenyChildAttach, TaskScheduler.Default) |
| 378 | local-declaration | 지역 변수를 선언합니다: var stopTask = Task.Factory.StartNew(SelectValue, CancellationToken.None, TaskCreationOptions.LongRunning &#124; TaskCreationOptions.DenyChildAttach, TaskScheduler.Default); |
| 378 | variable-initializer | 변수의 초기값을 지정합니다: stopTask = Task.Factory.StartNew(SelectValue, CancellationToken.None, TaskCreationOptions.LongRunning &#124; TaskCreationOptions.DenyChildAttach, TaskScheduler.Default) |
| 379 | assignment | 값을 대상에 대입합니다: _ = stopTask.ContinueWith(SelectAggregateexception, CancellationToken.None, TaskContinuationOptions.OnlyOnFaulted &#124; TaskContinuationOptions.ExecuteSynchronously, TaskScheduler.Default) |
| 379 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stopTask.ContinueWith(SelectAggregateexception, CancellationToken.None, TaskContinuationOptions.OnlyOnFaulted &#124; TaskContinuationOptions.ExecuteSynchronously, TaskScheduler.Default) |
| 380 | await | 비동기 완료를 기다립니다: await stopTask.WaitAsync(cancellationToken) |
| 380 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stopTask.WaitAsync(cancellationToken) |
| 380 | local-declaration | 지역 변수를 선언합니다: var response = await stopTask.WaitAsync(cancellationToken); |
| 380 | variable-initializer | 변수의 초기값을 지정합니다: response = await stopTask.WaitAsync(cancellationToken) |
| 381 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CompletePriorityStop(diagnosticSequence, response) |
| 382 | return | 호출자에게 값 또는 제어를 반환합니다: return response; |
| 384 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException exception) when (cancellationToken.IsCancellationRequested) |
| 386 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FailPriorityStop(diagnosticSequence, new TimeoutException($"XPS priority stop timed out after {(Option.TimeoutMs > 0 ? Option.TimeoutMs : 5000)} ms.", exception)) |
| 386 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TimeoutException($"XPS priority stop timed out after {(Option.TimeoutMs > 0 ? Option.TimeoutMs : 5000)} ms.", exception) |
| 386 | conditional-expression | 조건에 따라 결과식을 선택합니다: Option.TimeoutMs > 0 ? Option.TimeoutMs : 5000 |
| 386 | return | 호출자에게 값 또는 제어를 반환합니다: return FailPriorityStop(diagnosticSequence, new TimeoutException($"XPS priority stop timed out after {(Option.TimeoutMs > 0 ? Option.TimeoutMs : 5000)} ms.", exception)); |
| 388 | catch | 지정 예외를 처리합니다: catch (Exception ex) |
| 390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FailPriorityStop(diagnosticSequence, ex) |
| 390 | return | 호출자에게 값 또는 제어를 반환합니다: return FailPriorityStop(diagnosticSequence, ex); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecutePriorityStop"]
 N0["L376 try"]
 M -->|포함| N0
 N1["L384 catch"]
 N0 -->|포함| N1
 N2["L388 catch"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectValue` · L366–369

[Drilling.Common/Motion/XPS/CXpsComm.cs:366–369](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L366-L369)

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
| 368 | ExecutePriorityStopCore | resolved | string Drilling.Common.Motion.CXpsComm.ExecutePriorityStopCore(string) · Drilling.Common/Motion/XPS/CXpsComm.cs:514 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 368 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecutePriorityStopCore(function) |
| 368 | return | 호출자에게 값 또는 제어를 반환합니다: return ExecutePriorityStopCore(function); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectAggregateexception` · L371–374

[Drilling.Common/Motion/XPS/CXpsComm.cs:371–374](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L371-L374)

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
| 373 | assignment | 값을 대상에 대입합니다: _ = task.Exception |
| 373 | return | 호출자에게 값 또는 제어를 반환합니다: return _ = task.Exception; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BeginCommandDiagnostic` · L394–405

[Drilling.Common/Motion/XPS/CXpsComm.cs:394–405](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L394-L405)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L82-L82) | BeginCommandDiagnostic | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:365–365](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L365-L365) | BeginCommandDiagnostic | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 396 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_diagnosticLock) |
| 398 | local-declaration | 지역 변수를 선언합니다: var sequence = ++_diagnosticSequence; |
| 398 | variable-initializer | 변수의 초기값을 지정합니다: sequence = ++_diagnosticSequence |
| 399 | assignment | 값을 대상에 대입합니다: _lastAppliedDiagnosticSequence = sequence |
| 400 | assignment | 값을 대상에 대입합니다: LastSent = function |
| 401 | assignment | 값을 대상에 대입합니다: LastReceived = "" |
| 402 | assignment | 값을 대상에 대입합니다: LastChangedAt = DateTimeOffset.Now |
| 403 | return | 호출자에게 값 또는 제어를 반환합니다: return sequence; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BeginCommandDiagnostic"]
 N0["L396 lock"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CompletePrimaryCommand` · L407–420

[Drilling.Common/Motion/XPS/CXpsComm.cs:407–420](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L407-L420)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:98–98](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L98-L98) | CompletePrimaryCommand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 418 | SetState | resolved | void Drilling.Common.Interface.CCommBase.SetState(Drilling.Common.Interface.EN_COMM_STATE) · Drilling.Common/Interface/CComm.cs:114 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 409 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_diagnosticLock) |
| 411 | if | 조건에 따라 분기합니다: if (sequence < _lastAppliedDiagnosticSequence) |
| 413 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 416 | assignment | 값을 대상에 대입합니다: LastReceived = response |
| 417 | assignment | 값을 대상에 대입합니다: LastError = "" |
| 418 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetState(EN_COMM_STATE.Online) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CompletePrimaryCommand"]
 N0["L409 lock"]
 M -->|포함| N0
 N1["L411 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FailPrimaryCommand` · L422–437

[Drilling.Common/Motion/XPS/CXpsComm.cs:422–437](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L422-L437)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:107–107](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L107-L107) | FailPrimaryCommand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 424 | CreateErrorResponse | resolved | string Drilling.Common.Motion.CXpsComm.CreateErrorResponse(System.Exception) · Drilling.Common/Motion/XPS/CXpsComm.cs:470 |
| 434 | SetState | resolved | void Drilling.Common.Interface.CCommBase.SetState(Drilling.Common.Interface.EN_COMM_STATE) · Drilling.Common/Interface/CComm.cs:114 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 424 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateErrorResponse(exception) |
| 424 | local-declaration | 지역 변수를 선언합니다: var response = CreateErrorResponse(exception); |
| 424 | variable-initializer | 변수의 초기값을 지정합니다: response = CreateErrorResponse(exception) |
| 425 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_diagnosticLock) |
| 427 | if | 조건에 따라 분기합니다: if (sequence < _lastAppliedDiagnosticSequence) |
| 429 | return | 호출자에게 값 또는 제어를 반환합니다: return response; |
| 432 | assignment | 값을 대상에 대입합니다: LastReceived = response |
| 433 | assignment | 값을 대상에 대입합니다: LastError = exception.Message |
| 434 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetState(EN_COMM_STATE.Offline) |
| 435 | return | 호출자에게 값 또는 제어를 반환합니다: return response; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FailPrimaryCommand"]
 N0["L425 lock"]
 M -->|포함| N0
 N1["L427 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CompletePriorityStop` · L439–451

[Drilling.Common/Motion/XPS/CXpsComm.cs:439–451](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L439-L451)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:381–381](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L381-L381) | CompletePriorityStop | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 441 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_diagnosticLock) |
| 443 | if | 조건에 따라 분기합니다: if (sequence < _lastAppliedDiagnosticSequence) |
| 445 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 448 | assignment | 값을 대상에 대입합니다: LastReceived = response |
| 449 | assignment | 값을 대상에 대입합니다: LastChangedAt = DateTimeOffset.Now |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CompletePriorityStop"]
 N0["L441 lock"]
 M -->|포함| N0
 N1["L443 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FailPriorityStop` · L453–468

[Drilling.Common/Motion/XPS/CXpsComm.cs:453–468](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L453-L468)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:386–386](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L386-L386) | FailPriorityStop | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:390–390](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L390-L390) | FailPriorityStop | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 455 | CreateErrorResponse | resolved | string Drilling.Common.Motion.CXpsComm.CreateErrorResponse(System.Exception) · Drilling.Common/Motion/XPS/CXpsComm.cs:470 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 455 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateErrorResponse(exception) |
| 455 | local-declaration | 지역 변수를 선언합니다: var response = CreateErrorResponse(exception); |
| 455 | variable-initializer | 변수의 초기값을 지정합니다: response = CreateErrorResponse(exception) |
| 456 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_diagnosticLock) |
| 458 | if | 조건에 따라 분기합니다: if (sequence < _lastAppliedDiagnosticSequence) |
| 460 | return | 호출자에게 값 또는 제어를 반환합니다: return response; |
| 463 | assignment | 값을 대상에 대입합니다: LastReceived = response |
| 464 | assignment | 값을 대상에 대입합니다: LastError = $"XPS priority stop failed. {exception.Message}" |
| 465 | assignment | 값을 대상에 대입합니다: LastChangedAt = DateTimeOffset.Now |
| 466 | return | 호출자에게 값 또는 제어를 반환합니다: return response; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FailPriorityStop"]
 N0["L456 lock"]
 M -->|포함| N0
 N1["L458 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateErrorResponse` · L470–473

[Drilling.Common/Motion/XPS/CXpsComm.cs:470–473](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L470-L473)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:424–424](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L424-L424) | CreateErrorResponse | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:455–455](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L455-L455) | CreateErrorResponse | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 472 | CreateErrorResponse | resolved | string Drilling.Common.Motion.CXpsComm.CreateErrorResponse(string) · Drilling.Common/Motion/XPS/CXpsComm.cs:475 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 472 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateErrorResponse(exception.Message) |
| 472 | return | 호출자에게 값 또는 제어를 반환합니다: return CreateErrorResponse(exception.Message); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateErrorResponse` · L475–479

[Drilling.Common/Motion/XPS/CXpsComm.cs:475–479](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L475-L479)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:72–72](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L72-L72) | CreateErrorResponse | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:79–79](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L79-L79) | CreateErrorResponse | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:472–472](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L472-L472) | CreateErrorResponse | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 477 | SanitizeResponseText | resolved | string Drilling.Common.Motion.CXpsComm.SanitizeResponseText(string) · Drilling.Common/Motion/XPS/CXpsComm.cs:625 |
| 478 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 477 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SanitizeResponseText(message) |
| 477 | local-declaration | 지역 변수를 선언합니다: var detail = SanitizeResponseText(message); |
| 477 | variable-initializer | 변수의 초기값을 지정합니다: detail = SanitizeResponseText(message) |
| 478 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(detail) |
| 478 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(detail) ? "UNKNOWN" : detail |
| 478 | return | 호출자에게 값 또는 제어를 반환합니다: return $"ERR:XPS:{(string.IsNullOrWhiteSpace(detail) ? "UNKNOWN" : detail)}"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ThrowIfPriorityStopOccurred` · L481–487

[Drilling.Common/Motion/XPS/CXpsComm.cs:481–487](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L481-L487)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L65-L65) | ThrowIfPriorityStopOccurred | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:96–96](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L96-L96) | ThrowIfPriorityStopOccurred | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 483 | Volatile.Read | resolved | long System.Threading.Volatile.Read(ref readonly long) |
| 485 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 483 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Read(ref _priorityStopGeneration) |
| 483 | if | 조건에 따라 분기합니다: if (observedStopGeneration != Volatile.Read(ref _priorityStopGeneration)) |
| 485 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("XPS command invalidated by priority stop.") |
| 485 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("XPS command invalidated by priority stop."); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ThrowIfPriorityStopOccurred"]
 N0["L483 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetPrimaryConnected` · L489–496

[Drilling.Common/Motion/XPS/CXpsComm.cs:489–496](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L489-L496)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CXpsComm.SetPrimaryConnected() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:127–127](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L127-L127) | SetPrimaryConnected | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 494 | SetState | resolved | void Drilling.Common.Interface.CCommBase.SetState(Drilling.Common.Interface.EN_COMM_STATE) · Drilling.Common/Interface/CComm.cs:114 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 491 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_diagnosticLock) |
| 493 | assignment | 값을 대상에 대입합니다: LastError = "" |
| 494 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetState(EN_COMM_STATE.Online) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetPrimaryConnected"]
 N0["L491 lock"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetPrimaryState` · L498–504

[Drilling.Common/Motion/XPS/CXpsComm.cs:498–504](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L498-L504)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:45–45](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L45-L45) | SetPrimaryState | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 502 | SetState | resolved | void Drilling.Common.Interface.CCommBase.SetState(Drilling.Common.Interface.EN_COMM_STATE) · Drilling.Common/Interface/CComm.cs:114 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 500 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_diagnosticLock) |
| 502 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetState(state) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetPrimaryState"]
 N0["L500 lock"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetPrimaryError` · L506–512

[Drilling.Common/Motion/XPS/CXpsComm.cs:506–512](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L506-L512)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L31-L31) | SetPrimaryError | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 510 | SetError | resolved | void Drilling.Common.Interface.CCommBase.SetError(System.Exception) · Drilling.Common/Interface/CComm.cs:120 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 508 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_diagnosticLock) |
| 510 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetError(exception) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetPrimaryError"]
 N0["L508 lock"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecutePriorityStopCore` · L514–538

[Drilling.Common/Motion/XPS/CXpsComm.cs:514–538](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L514-L538)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:368–368](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L368-L368) | ExecutePriorityStopCore | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 516 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 518 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 521 | new XPS | unresolved | None |
| 524 | CheckResult | candidate | OverloadResolutionFailure |
| 524 | stopApi.OpenInstrument | unresolved | None |
| 525 | ExecuteXpsFunction | resolved | string Drilling.Common.Motion.CXpsComm.ExecuteXpsFunction(XPS, string, System.Threading.CancellationToken, System.Action?) · Drilling.Common/Motion/XPS/CXpsComm.cs:130 |
| 531 | stopApi.CloseInstrument | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 516 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(Option.RemoteAddress) |
| 516 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(Option.RemoteAddress) &#124;&#124; Option.Port <= 0) |
| 518 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("XPS endpoint is invalid.") |
| 518 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("XPS endpoint is invalid."); |
| 521 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new XPS() |
| 521 | local-declaration | 지역 변수를 선언합니다: var stopApi = new XPS(); |
| 521 | variable-initializer | 변수의 초기값을 지정합니다: stopApi = new XPS() |
| 522 | try | 예외 처리 범위입니다: try |
| 524 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(stopApi, stopApi.OpenInstrument(Option.RemoteAddress, Option.Port, Option.TimeoutMs), "OpenInstrument for priority stop") |
| 524 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stopApi.OpenInstrument(Option.RemoteAddress, Option.Port, Option.TimeoutMs) |
| 525 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteXpsFunction(stopApi, function, CancellationToken.None) |
| 525 | return | 호출자에게 값 또는 제어를 반환합니다: return ExecuteXpsFunction(stopApi, function, CancellationToken.None); |
| 527 | finally | 종료 정리 구간입니다: finally |
| 529 | try | 예외 처리 범위입니다: try |
| 531 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stopApi.CloseInstrument() |
| 533 | catch | 지정 예외를 처리합니다: catch  |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecutePriorityStopCore"]
 N0["L516 if"]
 M -->|포함| N0
 N1["L522 try"]
 M -->|포함| N1
 N2["L527 finally"]
 N1 -->|포함| N2
 N3["L529 try"]
 N2 -->|포함| N3
 N4["L533 catch"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsPriorityStopCommand` · L540–550

[Drilling.Common/Motion/XPS/CXpsComm.cs:540–550](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L540-L550)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:56–56](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L56-L56) | IsPriorityStopCommand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 542 | function.Split | resolved | string[] string.Split(char, System.StringSplitOptions) |
| 543 | tokens[0].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 543 | tokens[1].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 549 | tokens[commandIndex].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 549 | tokens[commandIndex].Equals | resolved | bool string.Equals(string?, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 542 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: function.Split(':', StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries) |
| 542 | local-declaration | 지역 변수를 선언합니다: var tokens = function.Split(':', StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries); |
| 542 | variable-initializer | 변수의 초기값을 지정합니다: tokens = function.Split(':', StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries) |
| 543 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[0].Equals("XPS", StringComparison.OrdinalIgnoreCase) |
| 543 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[1].Equals("AXIS", StringComparison.OrdinalIgnoreCase) |
| 543 | if | 조건에 따라 분기합니다: if (tokens.Length < 5 &#124;&#124; !tokens[0].Equals("XPS", StringComparison.OrdinalIgnoreCase) &#124;&#124; !tokens[1].Equals("AXIS", StringComparison.OrdinalIgnoreCase)) |
| 545 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 548 | conditional-expression | 조건에 따라 결과식을 선택합니다: tokens.Length >= 6 ? 5 : 4 |
| 548 | local-declaration | 지역 변수를 선언합니다: var commandIndex = tokens.Length >= 6 ? 5 : 4; |
| 548 | variable-initializer | 변수의 초기값을 지정합니다: commandIndex = tokens.Length >= 6 ? 5 : 4 |
| 549 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[commandIndex].Equals("JOG_STOP", StringComparison.OrdinalIgnoreCase) |
| 549 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[commandIndex].Equals("STOP", StringComparison.OrdinalIgnoreCase) |
| 549 | return | 호출자에게 값 또는 제어를 반환합니다: return tokens[commandIndex].Equals("JOG_STOP", StringComparison.OrdinalIgnoreCase) &#124;&#124; tokens[commandIndex].Equals("STOP", StringComparison.OrdinalIgnoreCase); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["IsPriorityStopCommand"]
 N0["L543 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `StopJogAndDisable` · L552–576

[Drilling.Common/Motion/XPS/CXpsComm.cs:552–576](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L552-L576)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CXpsComm.StopJogAndDisable(XPS, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/XPS/CXpsComm.cs:315:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| api | XPS | None | False /  |
| groupName | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:204–204](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L204-L204) | StopJogAndDisable | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:216–216](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L216-L216) | StopJogAndDisable | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 554 | CheckResult | candidate | OverloadResolutionFailure |
| 554 | api.GroupMoveAbort | unresolved | None |
| 555 | Stopwatch.GetTimestamp | resolved | long System.Diagnostics.Stopwatch.GetTimestamp() |
| 558 | api.GroupJogModeDisable | unresolved | None |
| 564 | IsGroupJogging | resolved | bool Drilling.Common.Motion.CXpsComm.IsGroupJogging(XPS, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:578 |
| 569 | Stopwatch.GetElapsedTime | resolved | System.TimeSpan System.Diagnostics.Stopwatch.GetElapsedTime(long) |
| 569 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 571 | CheckResult | candidate | OverloadResolutionFailure |
| 574 | Thread.Sleep | resolved | void System.Threading.Thread.Sleep(int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 554 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupMoveAbort(groupName, out var abortError), abortError) |
| 554 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupMoveAbort(groupName, out var abortError) |
| 555 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetTimestamp() |
| 555 | local-declaration | 지역 변수를 선언합니다: var startedAt = Stopwatch.GetTimestamp(); |
| 555 | variable-initializer | 변수의 초기값을 지정합니다: startedAt = Stopwatch.GetTimestamp() |
| 556 | while | 조건을 먼저 확인하며 반복합니다: while (true) |
| 558 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupJogModeDisable(groupName, out var disableError) |
| 558 | local-declaration | 지역 변수를 선언합니다: var disableResult = api.GroupJogModeDisable(groupName, out var disableError); |
| 558 | variable-initializer | 변수의 초기값을 지정합니다: disableResult = api.GroupJogModeDisable(groupName, out var disableError) |
| 559 | if | 조건에 따라 분기합니다: if (disableResult == 0) |
| 561 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 564 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsGroupJogging(api, groupName) |
| 564 | if | 조건에 따라 분기합니다: if (!IsGroupJogging(api, groupName)) |
| 566 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 569 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetElapsedTime(startedAt) |
| 569 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(2) |
| 569 | if | 조건에 따라 분기합니다: if (Stopwatch.GetElapsedTime(startedAt) >= TimeSpan.FromSeconds(2)) |
| 571 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, disableResult, disableError) |
| 574 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Thread.Sleep(20) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["StopJogAndDisable"]
 N0["L556 while"]
 M -->|포함| N0
 N1["L559 if"]
 N0 -->|포함| N1
 N2["L564 if"]
 N0 -->|포함| N2
 N3["L569 if"]
 N0 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsGroupJogging` · L578–583

[Drilling.Common/Motion/XPS/CXpsComm.cs:578–583](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L578-L583)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:564–564](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L564-L564) | IsGroupJogging | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 580 | CheckResult | candidate | OverloadResolutionFailure |
| 580 | api.GroupStatusGet | unresolved | None |
| 581 | CheckResult | candidate | OverloadResolutionFailure |
| 581 | api.GroupStatusStringGet | unresolved | None |
| 582 | statusText.Contains | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 580 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupStatusGet(groupName, out var status, out var statusError), statusError) |
| 580 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupStatusGet(groupName, out var status, out var statusError) |
| 581 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckResult(api, api.GroupStatusStringGet(status, out var statusText, out var statusTextError), statusTextError) |
| 581 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: api.GroupStatusStringGet(status, out var statusText, out var statusTextError) |
| 582 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: statusText.Contains("JOGGING", StringComparison.OrdinalIgnoreCase) |
| 582 | return | 호출자에게 값 또는 제어를 반환합니다: return statusText.Contains("JOGGING", StringComparison.OrdinalIgnoreCase); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadPositiveDouble` · L585–594

[Drilling.Common/Motion/XPS/CXpsComm.cs:585–594](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L585-L594)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:180–180](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L180-L180) | ReadPositiveDouble | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:180–180](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L180-L180) | ReadPositiveDouble | False |
| [Drilling.Common/Motion/XPS/CXpsComm.cs:184–184](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L184-L184) | ReadPositiveDouble | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 587 | ReadDouble | resolved | double Drilling.Common.Motion.CXpsComm.ReadDouble(System.Collections.Generic.IReadOnlyList<string>, int, string) · Drilling.Common/Motion/XPS/CXpsComm.cs:353 |
| 590 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 587 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(tokens, index, command) |
| 587 | local-declaration | 지역 변수를 선언합니다: var value = ReadDouble(tokens, index, command); |
| 587 | variable-initializer | 변수의 초기값을 지정합니다: value = ReadDouble(tokens, index, command) |
| 588 | if | 조건에 따라 분기합니다: if (value <= 0.0) |
| 590 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"XPS {command} must be greater than 0.") |
| 590 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"XPS {command} must be greater than 0."); |
| 593 | return | 호출자에게 값 또는 제어를 반환합니다: return value; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadPositiveDouble"]
 N0["L588 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadRequiredFirst` · L596–604

[Drilling.Common/Motion/XPS/CXpsComm.cs:596–604](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L596-L604)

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
| 598 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 600 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 598 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(values[0]) |
| 598 | if | 조건에 따라 분기합니다: if (values is not { Length: > 0 } &#124;&#124; !double.IsFinite(values[0])) |
| 600 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"XPS {valueName} status response is empty or non-finite.") |
| 600 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"XPS {valueName} status response is empty or non-finite."); |
| 603 | return | 호출자에게 값 또는 제어를 반환합니다: return values[0]; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadRequiredFirst"]
 N0["L598 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ParseDigitalIoAddress` · L606–623

[Drilling.Common/Motion/XPS/CXpsComm.cs:606–623](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L606-L623)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:271–271](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L271-L271) | ParseDigitalIoAddress | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 608 | address.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 608 | address.Trim | resolved | string string.Trim() |
| 609 | normalized.LastIndexOfAny | resolved | int string.LastIndexOfAny(char[]) |
| 612 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 615 | normalized[..separatorIndex].TrimEnd | resolved | string string.TrimEnd(char) |
| 616 | normalized[(separatorIndex + 1)..].TrimEnd | resolved | string string.TrimEnd(char) |
| 617 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 617 | int.TryParse | resolved | bool int.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out int) |
| 619 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 608 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: address.Trim().ToUpperInvariant() |
| 608 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: address.Trim() |
| 608 | local-declaration | 지역 변수를 선언합니다: var normalized = address.Trim().ToUpperInvariant(); |
| 608 | variable-initializer | 변수의 초기값을 지정합니다: normalized = address.Trim().ToUpperInvariant() |
| 609 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: normalized.LastIndexOfAny(['.', ':', '/', '[']) |
| 609 | local-declaration | 지역 변수를 선언합니다: var separatorIndex = normalized.LastIndexOfAny(['.', ':', '/', '[']); |
| 609 | variable-initializer | 변수의 초기값을 지정합니다: separatorIndex = normalized.LastIndexOfAny(['.', ':', '/', '[']) |
| 610 | if | 조건에 따라 분기합니다: if (separatorIndex < 1) |
| 612 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"XPS digital IO address is invalid: {address}. Use GPIOName.BitNo, for example GPIO1.0") |
| 612 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"XPS digital IO address is invalid: {address}. Use GPIOName.BitNo, for example GPIO1.0"); |
| 615 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: normalized[..separatorIndex].TrimEnd(']') |
| 615 | local-declaration | 지역 변수를 선언합니다: var gpioName = normalized[..separatorIndex].TrimEnd(']'); |
| 615 | variable-initializer | 변수의 초기값을 지정합니다: gpioName = normalized[..separatorIndex].TrimEnd(']') |
| 616 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: normalized[(separatorIndex + 1)..].TrimEnd(']') |
| 616 | local-declaration | 지역 변수를 선언합니다: var bitText = normalized[(separatorIndex + 1)..].TrimEnd(']'); |
| 616 | variable-initializer | 변수의 초기값을 지정합니다: bitText = normalized[(separatorIndex + 1)..].TrimEnd(']') |
| 617 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(gpioName) |
| 617 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(bitText, NumberStyles.Integer, CultureInfo.InvariantCulture, out var bitNo) |
| 617 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(gpioName) &#124;&#124; !int.TryParse(bitText, NumberStyles.Integer, CultureInfo.InvariantCulture, out var bitNo) &#124;&#124; bitNo < 0 &#124;&#124; bitNo > 15) |
| 619 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"XPS digital IO address is invalid: {address}. Bit number must be 0~15.") |
| 619 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"XPS digital IO address is invalid: {address}. Bit number must be 0~15."); |
| 622 | return | 호출자에게 값 또는 제어를 반환합니다: return (gpioName, bitNo); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ParseDigitalIoAddress"]
 N0["L610 if"]
 M -->|포함| N0
 N1["L617 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SanitizeResponseText` · L625–628

[Drilling.Common/Motion/XPS/CXpsComm.cs:625–628](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L625-L628)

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
| [Drilling.Common/Motion/XPS/CXpsComm.cs:477–477](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Motion/XPS/CXpsComm.cs#L477-L477) | SanitizeResponseText | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 627 | value.Replace(":", " ", StringComparison.Ordinal).Replace("\r", " ", StringComparison.Ordinal).Replace("\n", " ", StringComparison.Ordinal).Trim | resolved | string string.Trim() |
| 627 | value.Replace(":", " ", StringComparison.Ordinal).Replace("\r", " ", StringComparison.Ordinal).Replace | resolved | string string.Replace(string, string?, System.StringComparison) |
| 627 | value.Replace(":", " ", StringComparison.Ordinal).Replace | resolved | string string.Replace(string, string?, System.StringComparison) |
| 627 | value.Replace | resolved | string string.Replace(string, string?, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 627 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Replace(":", " ", StringComparison.Ordinal).Replace("\r", " ", StringComparison.Ordinal).Replace("\n", " ", StringComparison.Ordinal).Trim() |
| 627 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Replace(":", " ", StringComparison.Ordinal).Replace("\r", " ", StringComparison.Ordinal).Replace("\n", " ", StringComparison.Ordinal) |
| 627 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Replace(":", " ", StringComparison.Ordinal).Replace("\r", " ", StringComparison.Ordinal) |
| 627 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Replace(":", " ", StringComparison.Ordinal) |
| 627 | return | 호출자에게 값 또는 제어를 반환합니다: return value.Replace(":", " ", StringComparison.Ordinal).Replace("\r", " ", StringComparison.Ordinal).Replace("\n", " ", StringComparison.Ordinal).Trim(); |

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
