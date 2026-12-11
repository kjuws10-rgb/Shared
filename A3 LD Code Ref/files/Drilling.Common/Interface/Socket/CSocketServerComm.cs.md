# Drilling.Common/Interface/Socket/CSocketServerComm.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 9864b096b93ac57652014d5b64393d6f3bd50097 |
| 원본 SHA256 | 25e28b47757043b489b90e470b361f9d6eda400f8b31b8049335e9e5de68e771 |
| 파일 분류 | code |
| 원본 크기/행 | 14,629 bytes / 405 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs) |

## 파일의 역할과 읽는 순서

외부 통신과 장치 인터페이스를 연결합니다. 요청 생성·전송·수신·장치 실행을 같은 의미로 합치지 않습니다.

![파일 관계도](../../../../diagrams/files/639c27f34e81ea1b26ed.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CSocketServerComm | ClassDeclaration | 7–405 | CSocketServerComm: CCommBase(data, option) |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| MaxMessageLength | FieldDeclaration | L10–10 | int Drilling.Common.Interface.CSocketServerComm.MaxMessageLength |
| _clients | FieldDeclaration | L11–11 | System.Collections.Concurrent.ConcurrentDictionary<int, System.Net.Sockets.TcpClient> Drilling.Common.Interface.CSocketServerComm._clients |
| HasConnectedClient | PropertyDeclaration | L12–12 | bool Drilling.Common.Interface.CSocketServerComm.HasConnectedClient |
| _clientTasks | FieldDeclaration | L13–13 | System.Collections.Concurrent.ConcurrentDictionary<int, System.Threading.Tasks.Task> Drilling.Common.Interface.CSocketServerComm._clientTasks |
| _serverLock | FieldDeclaration | L14–14 | System.Threading.SemaphoreSlim Drilling.Common.Interface.CSocketServerComm._serverLock |
| _listener | FieldDeclaration | L15–15 | System.Net.Sockets.TcpListener? Drilling.Common.Interface.CSocketServerComm._listener |
| _serverCts | FieldDeclaration | L16–16 | System.Threading.CancellationTokenSource? Drilling.Common.Interface.CSocketServerComm._serverCts |
| _acceptTask | FieldDeclaration | L17–17 | System.Threading.Tasks.Task? Drilling.Common.Interface.CSocketServerComm._acceptTask |
| _clientSequence | FieldDeclaration | L18–18 | int Drilling.Common.Interface.CSocketServerComm._clientSequence |
| MessageReceived | EventFieldDeclaration | L19–19 | System.Func<Drilling.Common.Interface.ST_COMM_RECEIVED_MESSAGE, System.Threading.CancellationToken, System.Threading.Tasks.Task<string>>? Drilling.Common.Interface.CSocketServerComm.MessageReceived |
| Connect | MethodDeclaration | L20–64 | System.Threading.Tasks.Task Drilling.Common.Interface.CSocketServerComm.Connect(System.Threading.CancellationToken) |
| SelectValue | LocalFunctionStatement | L44–47 | System.Threading.Tasks.Task SelectValue() |
| Disconnect | MethodDeclaration | L66–79 | System.Threading.Tasks.Task Drilling.Common.Interface.CSocketServerComm.Disconnect(System.Threading.CancellationToken) |
| Execute | MethodDeclaration | L81–117 | System.Threading.Tasks.Task<string> Drilling.Common.Interface.CSocketServerComm.Execute(string, System.Threading.CancellationToken) |
| AcceptLoop | MethodDeclaration | L119–171 | System.Threading.Tasks.Task Drilling.Common.Interface.CSocketServerComm.AcceptLoop(System.Net.Sockets.TcpListener, System.Threading.CancellationToken) |
| SelectValue | LocalFunctionStatement | L147–150 | System.Threading.Tasks.Task SelectValue() |
| CleanupClientTaskCallback | LocalFunctionStatement | L152–155 | void CleanupClientTaskCallback(System.Threading.Tasks.Task) |
| ReceiveLoop | MethodDeclaration | L173–223 | System.Threading.Tasks.Task Drilling.Common.Interface.CSocketServerComm.ReceiveLoop(int, System.Net.Sockets.TcpClient, System.Threading.CancellationToken) |
| CleanupClientTask | MethodDeclaration | L225–235 | void Drilling.Common.Interface.CSocketServerComm.CleanupClientTask(int, System.Threading.Tasks.Task) |
| RaiseMessageReceived | MethodDeclaration | L237–263 | System.Threading.Tasks.Task<string> Drilling.Common.Interface.CSocketServerComm.RaiseMessageReceived(string, string, System.Threading.CancellationToken) |
| StopServer | MethodDeclaration | L265–306 | System.Threading.Tasks.Task Drilling.Common.Interface.CSocketServerComm.StopServer() |
| CloseAllClients | MethodDeclaration | L308–317 | void Drilling.Common.Interface.CSocketServerComm.CloseAllClients() |
| IsAllowedRemote | MethodDeclaration | L319–338 | bool Drilling.Common.Interface.CSocketServerComm.IsAllowedRemote(System.Net.Sockets.TcpClient) |
| ResolveBindAddress | MethodDeclaration | L340–348 | System.Net.IPAddress Drilling.Common.Interface.CSocketServerComm.ResolveBindAddress(string) |
| ReadProtocolLine | MethodDeclaration | L350–375 | System.Threading.Tasks.Task<string?> Drilling.Common.Interface.CSocketServerComm.ReadProtocolLine(System.IO.StreamReader, System.Threading.CancellationToken) |
| ReadProtocolLineWithTimeout | MethodDeclaration | L377–389 | System.Threading.Tasks.Task<string?> Drilling.Common.Interface.CSocketServerComm.ReadProtocolLineWithTimeout(System.IO.StreamReader, System.Threading.CancellationToken) |
| GetRemoteEndPoint | MethodDeclaration | L391–394 | string Drilling.Common.Interface.CSocketServerComm.GetRemoteEndPoint(System.Net.Sockets.TcpClient) |
| NormalizeReceivedMessage | MethodDeclaration | L396–399 | string Drilling.Common.Interface.CSocketServerComm.NormalizeReceivedMessage(string) |
| NormalizeProtocolLine | MethodDeclaration | L401–404 | string Drilling.Common.Interface.CSocketServerComm.NormalizeProtocolLine(string) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `MaxMessageLength` · L10–10

[Drilling.Common/Interface/Socket/CSocketServerComm.cs:10–10](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L10-L10)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Interface.CSocketServerComm.MaxMessageLength |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Interface/Socket/CSocketServerComm.cs:144:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 10 | variable-initializer | 변수의 초기값을 지정합니다: MaxMessageLength = 8192 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_clients` · L11–11

[Drilling.Common/Interface/Socket/CSocketServerComm.cs:11–11](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L11-L11)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Concurrent.ConcurrentDictionary<int, System.Net.Sockets.TcpClient> Drilling.Common.Interface.CSocketServerComm._clients |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Concurrent.ConcurrentDictionary<int, System.Net.Sockets.TcpClient> |
| 소속 타입 | source:Drilling.Common/Interface/Socket/CSocketServerComm.cs:144:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 11 | new | resolved | System.Collections.Concurrent.ConcurrentDictionary<int, System.Net.Sockets.TcpClient>.ConcurrentDictionary() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 11 | variable-initializer | 변수의 초기값을 지정합니다: _clients = new() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `HasConnectedClient` · L12–12

[Drilling.Common/Interface/Socket/CSocketServerComm.cs:12–12](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L12-L12)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CSocketServerComm.HasConnectedClient |
| 접근/수식자 | Internal / internal |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/Socket/CSocketServerComm.cs:144:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_clientTasks` · L13–13

[Drilling.Common/Interface/Socket/CSocketServerComm.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L13-L13)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Concurrent.ConcurrentDictionary<int, System.Threading.Tasks.Task> Drilling.Common.Interface.CSocketServerComm._clientTasks |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Concurrent.ConcurrentDictionary<int, System.Threading.Tasks.Task> |
| 소속 타입 | source:Drilling.Common/Interface/Socket/CSocketServerComm.cs:144:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 13 | new | resolved | System.Collections.Concurrent.ConcurrentDictionary<int, System.Threading.Tasks.Task>.ConcurrentDictionary() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 13 | variable-initializer | 변수의 초기값을 지정합니다: _clientTasks = new() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_serverLock` · L14–14

[Drilling.Common/Interface/Socket/CSocketServerComm.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L14-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.SemaphoreSlim Drilling.Common.Interface.CSocketServerComm._serverLock |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Threading.SemaphoreSlim |
| 소속 타입 | source:Drilling.Common/Interface/Socket/CSocketServerComm.cs:144:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 14 | new | resolved | System.Threading.SemaphoreSlim.SemaphoreSlim(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1, 1) |
| 14 | variable-initializer | 변수의 초기값을 지정합니다: _serverLock = new(1, 1) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_listener` · L15–15

[Drilling.Common/Interface/Socket/CSocketServerComm.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Net.Sockets.TcpListener? Drilling.Common.Interface.CSocketServerComm._listener |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Net.Sockets.TcpListener? |
| 소속 타입 | source:Drilling.Common/Interface/Socket/CSocketServerComm.cs:144:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_serverCts` · L16–16

[Drilling.Common/Interface/Socket/CSocketServerComm.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.CancellationTokenSource? Drilling.Common.Interface.CSocketServerComm._serverCts |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Threading.CancellationTokenSource? |
| 소속 타입 | source:Drilling.Common/Interface/Socket/CSocketServerComm.cs:144:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_acceptTask` · L17–17

[Drilling.Common/Interface/Socket/CSocketServerComm.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task? Drilling.Common.Interface.CSocketServerComm._acceptTask |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Threading.Tasks.Task? |
| 소속 타입 | source:Drilling.Common/Interface/Socket/CSocketServerComm.cs:144:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_clientSequence` · L18–18

[Drilling.Common/Interface/Socket/CSocketServerComm.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L18-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Interface.CSocketServerComm._clientSequence |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Interface/Socket/CSocketServerComm.cs:144:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `MessageReceived` · L19–19

[Drilling.Common/Interface/Socket/CSocketServerComm.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<Drilling.Common.Interface.ST_COMM_RECEIVED_MESSAGE, System.Threading.CancellationToken, System.Threading.Tasks.Task<string>>? Drilling.Common.Interface.CSocketServerComm.MessageReceived |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.Func<Drilling.Common.Interface.ST_COMM_RECEIVED_MESSAGE, System.Threading.CancellationToken, System.Threading.Tasks.Task<string>>? |
| 소속 타입 | source:Drilling.Common/Interface/Socket/CSocketServerComm.cs:144:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Connect` · L20–64

[Drilling.Common/Interface/Socket/CSocketServerComm.cs:20–64](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L20-L64)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Interface.CSocketServerComm.Connect(System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Interface/Socket/CSocketServerComm.cs:144:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Socket/CSocketServerComm.cs:85–85](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L85-L85) | Connect | True |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 22 | _serverLock.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 28 | SetState | resolved | void Drilling.Common.Interface.CCommBase.SetState(Drilling.Common.Interface.EN_COMM_STATE) · Drilling.Common/Interface/CComm.cs:114 |
| 32 | StopServer | resolved | System.Threading.Tasks.Task Drilling.Common.Interface.CSocketServerComm.StopServer() · Drilling.Common/Interface/Socket/CSocketServerComm.cs:265 |
| 35 | SetError | resolved | void Drilling.Common.Interface.CCommBase.SetError(string) · Drilling.Common/Interface/CComm.cs:126 |
| 39 | ResolveBindAddress | resolved | System.Net.IPAddress Drilling.Common.Interface.CSocketServerComm.ResolveBindAddress(string) · Drilling.Common/Interface/Socket/CSocketServerComm.cs:340 |
| 40 | new TcpListener | resolved | System.Net.Sockets.TcpListener.TcpListener(System.Net.IPAddress, int) |
| 41 | listener.Start | resolved | void System.Net.Sockets.TcpListener.Start() |
| 43 | new CancellationTokenSource | resolved | System.Threading.CancellationTokenSource.CancellationTokenSource() |
| 49 | Task.Run | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Run(System.Func<System.Threading.Tasks.Task?>, System.Threading.CancellationToken) |
| 53 | SetState | resolved | void Drilling.Common.Interface.CCommBase.SetState(Drilling.Common.Interface.EN_COMM_STATE) · Drilling.Common/Interface/CComm.cs:114 |
| 57 | StopServer | resolved | System.Threading.Tasks.Task Drilling.Common.Interface.CSocketServerComm.StopServer() · Drilling.Common/Interface/Socket/CSocketServerComm.cs:265 |
| 58 | SetError | resolved | void Drilling.Common.Interface.CCommBase.SetError(System.Exception) · Drilling.Common/Interface/CComm.cs:120 |
| 62 | _serverLock.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 22 | await | 비동기 완료를 기다립니다: await _serverLock.WaitAsync(cancellationToken) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _serverLock.WaitAsync(cancellationToken) |
| 23 | try | 예외 처리 범위입니다: try |
| 25 | if | 조건에 따라 분기합니다: if (_listener is not null && _serverCts is not null && !_serverCts.IsCancellationRequested) |
| 27 | assignment | 값을 대상에 대입합니다: LastError = "" |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetState(EN_COMM_STATE.Online) |
| 29 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 32 | await | 비동기 완료를 기다립니다: await StopServer() |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StopServer() |
| 33 | if | 조건에 따라 분기합니다: if (Option.Port <= 0) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetError("Socket server port is invalid.") |
| 36 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResolveBindAddress(Option.LocalAddress) |
| 39 | local-declaration | 지역 변수를 선언합니다: var bindAddress = ResolveBindAddress(Option.LocalAddress); |
| 39 | variable-initializer | 변수의 초기값을 지정합니다: bindAddress = ResolveBindAddress(Option.LocalAddress) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TcpListener(bindAddress, Option.Port) |
| 40 | local-declaration | 지역 변수를 선언합니다: var listener = new TcpListener(bindAddress, Option.Port); |
| 40 | variable-initializer | 변수의 초기값을 지정합니다: listener = new TcpListener(bindAddress, Option.Port) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: listener.Start() |
| 42 | assignment | 값을 대상에 대입합니다: _listener = listener |
| 43 | assignment | 값을 대상에 대입합니다: _serverCts = new CancellationTokenSource() |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CancellationTokenSource() |
| 49 | assignment | 값을 대상에 대입합니다: _acceptTask = Task.Run(SelectValue, CancellationToken.None) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(SelectValue, CancellationToken.None) |
| 50 | assignment | 값을 대상에 대입합니다: LastSent = "" |
| 51 | assignment | 값을 대상에 대입합니다: LastReceived = "" |
| 52 | assignment | 값을 대상에 대입합니다: LastError = "" |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetState(EN_COMM_STATE.Online) |
| 55 | catch | 지정 예외를 처리합니다: catch (Exception ex) when (ex is SocketException or ArgumentException or InvalidOperationException) |
| 57 | await | 비동기 완료를 기다립니다: await StopServer() |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StopServer() |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetError(ex) |
| 60 | finally | 종료 정리 구간입니다: finally |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _serverLock.Release() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Connect"]
 N0["L23 try"]
 M -->|포함| N0
 N1["L25 if"]
 N0 -->|포함| N1
 N2["L33 if"]
 N0 -->|포함| N2
 N3["L55 catch"]
 N0 -->|포함| N3
 N4["L60 finally"]
 N0 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectValue` · L44–47

[Drilling.Common/Interface/Socket/CSocketServerComm.cs:44–47](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L44-L47)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task SelectValue() |
| 접근/수식자 | Private /  |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Interface/Socket/CSocketServerComm.cs:144:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 46 | AcceptLoop | resolved | System.Threading.Tasks.Task Drilling.Common.Interface.CSocketServerComm.AcceptLoop(System.Net.Sockets.TcpListener, System.Threading.CancellationToken) · Drilling.Common/Interface/Socket/CSocketServerComm.cs:119 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AcceptLoop(listener, _serverCts.Token) |
| 46 | return | 호출자에게 값 또는 제어를 반환합니다: return AcceptLoop(listener, _serverCts.Token); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Disconnect` · L66–79

[Drilling.Common/Interface/Socket/CSocketServerComm.cs:66–79](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L66-L79)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Interface.CSocketServerComm.Disconnect(System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Interface/Socket/CSocketServerComm.cs:144:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 68 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 69 | _serverLock.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 72 | StopServer | resolved | System.Threading.Tasks.Task Drilling.Common.Interface.CSocketServerComm.StopServer() · Drilling.Common/Interface/Socket/CSocketServerComm.cs:265 |
| 73 | SetState | resolved | void Drilling.Common.Interface.CCommBase.SetState(Drilling.Common.Interface.EN_COMM_STATE) · Drilling.Common/Interface/CComm.cs:114 |
| 77 | _serverLock.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 69 | await | 비동기 완료를 기다립니다: await _serverLock.WaitAsync(cancellationToken) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _serverLock.WaitAsync(cancellationToken) |
| 70 | try | 예외 처리 범위입니다: try |
| 72 | await | 비동기 완료를 기다립니다: await StopServer() |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StopServer() |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetState(EN_COMM_STATE.Offline) |
| 75 | finally | 종료 정리 구간입니다: finally |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _serverLock.Release() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Disconnect"]
 N0["L70 try"]
 M -->|포함| N0
 N1["L75 finally"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Execute` · L81–117

[Drilling.Common/Interface/Socket/CSocketServerComm.cs:81–117](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L81-L117)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<string> Drilling.Common.Interface.CSocketServerComm.Execute(string, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override, async |
| 반환/값 타입 | System.Threading.Tasks.Task<string> |
| 소속 타입 | source:Drilling.Common/Interface/Socket/CSocketServerComm.cs:144:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| function | string | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 85 | Connect | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task Drilling.Common.Interface.CSocketServerComm.Connect(System.Threading.CancellationToken) · Drilling.Common/Interface/Socket/CSocketServerComm.cs:20 |
| 93 | function.Trim | resolved | string string.Trim() |
| 94 | command.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 94 | command.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 99 | SetState | resolved | void Drilling.Common.Interface.CCommBase.SetState(Drilling.Common.Interface.EN_COMM_STATE) · Drilling.Common/Interface/CComm.cs:114 |
| 103 | command.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 105 | CloseAllClients | resolved | void Drilling.Common.Interface.CSocketServerComm.CloseAllClients() · Drilling.Common/Interface/Socket/CSocketServerComm.cs:308 |
| 109 | SetState | resolved | void Drilling.Common.Interface.CCommBase.SetState(Drilling.Common.Interface.EN_COMM_STATE) · Drilling.Common/Interface/CComm.cs:114 |
| 115 | SetCommandError | resolved | void Drilling.Common.Interface.CCommBase.SetCommandError(string) · Drilling.Common/Interface/CComm.cs:132 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 83 | if | 조건에 따라 분기합니다: if (_listener is null) |
| 85 | await | 비동기 완료를 기다립니다: await Connect(cancellationToken) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Connect(cancellationToken) |
| 88 | if | 조건에 따라 분기합니다: if (_listener is null) |
| 90 | return | 호출자에게 값 또는 제어를 반환합니다: return ""; |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: function.Trim() |
| 93 | local-declaration | 지역 변수를 선언합니다: var command = function.Trim(); |
| 93 | variable-initializer | 변수의 초기값을 지정합니다: command = function.Trim() |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.Equals("STATUS", StringComparison.OrdinalIgnoreCase) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.Equals("CLIENTS", StringComparison.OrdinalIgnoreCase) |
| 94 | if | 조건에 따라 분기합니다: if (command.Equals("STATUS", StringComparison.OrdinalIgnoreCase) &#124;&#124; command.Equals("CLIENTS", StringComparison.OrdinalIgnoreCase)) |
| 96 | assignment | 값을 대상에 대입합니다: LastSent = command |
| 97 | assignment | 값을 대상에 대입합니다: LastReceived = $"OK:SOCKET_SERVER:CLIENTS:{_clients.Count}" |
| 98 | assignment | 값을 대상에 대입합니다: LastError = "" |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetState(EN_COMM_STATE.Online) |
| 100 | return | 호출자에게 값 또는 제어를 반환합니다: return LastReceived; |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.Equals("CLOSE_CLIENTS", StringComparison.OrdinalIgnoreCase) |
| 103 | if | 조건에 따라 분기합니다: if (command.Equals("CLOSE_CLIENTS", StringComparison.OrdinalIgnoreCase)) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CloseAllClients() |
| 106 | assignment | 값을 대상에 대입합니다: LastSent = command |
| 107 | assignment | 값을 대상에 대입합니다: LastReceived = "OK:SOCKET_SERVER:CLOSE_CLIENTS" |
| 108 | assignment | 값을 대상에 대입합니다: LastError = "" |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetState(EN_COMM_STATE.Online) |
| 110 | return | 호출자에게 값 또는 제어를 반환합니다: return LastReceived; |
| 113 | assignment | 값을 대상에 대입합니다: LastSent = command |
| 114 | assignment | 값을 대상에 대입합니다: LastReceived = "" |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetCommandError($"Socket server command is not supported: {command}") |
| 116 | return | 호출자에게 값 또는 제어를 반환합니다: return ""; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Execute"]
 N0["L83 if"]
 M -->|포함| N0
 N1["L88 if"]
 M -->|포함| N1
 N2["L94 if"]
 M -->|포함| N2
 N3["L103 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AcceptLoop` · L119–171

[Drilling.Common/Interface/Socket/CSocketServerComm.cs:119–171](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L119-L171)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Interface.CSocketServerComm.AcceptLoop(System.Net.Sockets.TcpListener, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Interface/Socket/CSocketServerComm.cs:144:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| listener | System.Net.Sockets.TcpListener | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Socket/CSocketServerComm.cs:46–46](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L46-L46) | AcceptLoop | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 126 | listener.AcceptTcpClientAsync | resolved | System.Threading.Tasks.ValueTask<System.Net.Sockets.TcpClient> System.Net.Sockets.TcpListener.AcceptTcpClientAsync(System.Threading.CancellationToken) |
| 127 | IsAllowedRemote | resolved | bool Drilling.Common.Interface.CSocketServerComm.IsAllowedRemote(System.Net.Sockets.TcpClient) · Drilling.Common/Interface/Socket/CSocketServerComm.cs:319 |
| 129 | client.Close | resolved | void System.Net.Sockets.TcpClient.Close() |
| 133 | Math.Max | resolved | int System.Math.Max(int, int) |
| 138 | client.Close | resolved | void System.Net.Sockets.TcpClient.Close() |
| 143 | Interlocked.Increment | resolved | int System.Threading.Interlocked.Increment(ref int) |
| 146 | SetState | resolved | void Drilling.Common.Interface.CCommBase.SetState(Drilling.Common.Interface.EN_COMM_STATE) · Drilling.Common/Interface/CComm.cs:114 |
| 157 | Task.Run | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Run(System.Func<System.Threading.Tasks.Task?>, System.Threading.CancellationToken) |
| 159 | receiveTask.ContinueWith | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.ContinueWith(System.Action<System.Threading.Tasks.Task>, System.Threading.CancellationToken, System.Threading.Tasks.TaskContinuationOptions, System.Threading.Tasks.TaskScheduler) |
| 163 | .Close | resolved | void System.Net.Sockets.TcpClient.Close() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 121 | while | 조건을 먼저 확인하며 반복합니다: while (!cancellationToken.IsCancellationRequested) |
| 123 | local-declaration | 지역 변수를 선언합니다: TcpClient? client = null; |
| 123 | variable-initializer | 변수의 초기값을 지정합니다: client = null |
| 124 | try | 예외 처리 범위입니다: try |
| 126 | assignment | 값을 대상에 대입합니다: client = await listener.AcceptTcpClientAsync(cancellationToken) |
| 126 | await | 비동기 완료를 기다립니다: await listener.AcceptTcpClientAsync(cancellationToken) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: listener.AcceptTcpClientAsync(cancellationToken) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsAllowedRemote(client) |
| 127 | if | 조건에 따라 분기합니다: if (!IsAllowedRemote(client)) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: client.Close() |
| 130 | continue | 다음 반복으로 진행합니다: continue; |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, Option.MaxClientCount) |
| 133 | local-declaration | 지역 변수를 선언합니다: var maxClientCount = Math.Max(1, Option.MaxClientCount); |
| 133 | variable-initializer | 변수의 초기값을 지정합니다: maxClientCount = Math.Max(1, Option.MaxClientCount) |
| 134 | if | 조건에 따라 분기합니다: if (_clients.Count >= maxClientCount) |
| 136 | assignment | 값을 대상에 대입합니다: LastError = $"Socket server max client count reached: {maxClientCount}" |
| 137 | assignment | 값을 대상에 대입합니다: LastChangedAt = DateTimeOffset.Now |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: client.Close() |
| 139 | continue | 다음 반복으로 진행합니다: continue; |
| 142 | assignment | 값을 대상에 대입합니다: client.NoDelay = true |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.Increment(ref _clientSequence) |
| 143 | local-declaration | 지역 변수를 선언합니다: var clientId = Interlocked.Increment(ref _clientSequence); |
| 143 | variable-initializer | 변수의 초기값을 지정합니다: clientId = Interlocked.Increment(ref _clientSequence) |
| 144 | assignment | 값을 대상에 대입합니다: _clients[clientId] = client |
| 145 | assignment | 값을 대상에 대입합니다: LastError = "" |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetState(EN_COMM_STATE.Online) |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(SelectValue, CancellationToken.None) |
| 157 | local-declaration | 지역 변수를 선언합니다: var receiveTask = Task.Run(SelectValue, CancellationToken.None); |
| 157 | variable-initializer | 변수의 초기값을 지정합니다: receiveTask = Task.Run(SelectValue, CancellationToken.None) |
| 158 | assignment | 값을 대상에 대입합니다: _clientTasks[clientId] = receiveTask |
| 159 | assignment | 값을 대상에 대입합니다: _ = receiveTask.ContinueWith(CleanupClientTaskCallback, CancellationToken.None, TaskContinuationOptions.ExecuteSynchronously, TaskScheduler.Default) |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: receiveTask.ContinueWith(CleanupClientTaskCallback, CancellationToken.None, TaskContinuationOptions.ExecuteSynchronously, TaskScheduler.Default) |
| 161 | catch | 지정 예외를 처리합니다: catch (Exception ex) when (cancellationToken.IsCancellationRequested &#124;&#124; ex is ObjectDisposedException or SocketException or OperationCanceledException) |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Close() |
| 164 | if | 조건에 따라 분기합니다: if (!cancellationToken.IsCancellationRequested) |
| 166 | assignment | 값을 대상에 대입합니다: LastError = ex.Message |
| 167 | assignment | 값을 대상에 대입합니다: LastChangedAt = DateTimeOffset.Now |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AcceptLoop"]
 N0["L121 while"]
 M -->|포함| N0
 N1["L124 try"]
 N0 -->|포함| N1
 N2["L127 if"]
 N1 -->|포함| N2
 N3["L134 if"]
 N1 -->|포함| N3
 N4["L161 catch"]
 N1 -->|포함| N4
 N5["L164 if"]
 N4 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectValue` · L147–150

[Drilling.Common/Interface/Socket/CSocketServerComm.cs:147–150](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L147-L150)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task SelectValue() |
| 접근/수식자 | Private /  |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Interface/Socket/CSocketServerComm.cs:144:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 149 | ReceiveLoop | resolved | System.Threading.Tasks.Task Drilling.Common.Interface.CSocketServerComm.ReceiveLoop(int, System.Net.Sockets.TcpClient, System.Threading.CancellationToken) · Drilling.Common/Interface/Socket/CSocketServerComm.cs:173 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReceiveLoop(clientId, client, cancellationToken) |
| 149 | return | 호출자에게 값 또는 제어를 반환합니다: return ReceiveLoop(clientId, client, cancellationToken); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `CleanupClientTaskCallback` · L152–155

[Drilling.Common/Interface/Socket/CSocketServerComm.cs:152–155](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L152-L155)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void CleanupClientTaskCallback(System.Threading.Tasks.Task) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/Socket/CSocketServerComm.cs:144:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| task | System.Threading.Tasks.Task | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 154 | CleanupClientTask | resolved | void Drilling.Common.Interface.CSocketServerComm.CleanupClientTask(int, System.Threading.Tasks.Task) · Drilling.Common/Interface/Socket/CSocketServerComm.cs:225 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CleanupClientTask(clientId, task) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReceiveLoop` · L173–223

[Drilling.Common/Interface/Socket/CSocketServerComm.cs:173–223](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L173-L223)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Interface.CSocketServerComm.ReceiveLoop(int, System.Net.Sockets.TcpClient, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Interface/Socket/CSocketServerComm.cs:144:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| clientId | int | None | False /  |
| client | System.Net.Sockets.TcpClient | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Socket/CSocketServerComm.cs:149–149](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L149-L149) | ReceiveLoop | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 175 | GetRemoteEndPoint | resolved | string Drilling.Common.Interface.CSocketServerComm.GetRemoteEndPoint(System.Net.Sockets.TcpClient) · Drilling.Common/Interface/Socket/CSocketServerComm.cs:391 |
| 180 | client.GetStream | resolved | System.Net.Sockets.NetworkStream System.Net.Sockets.TcpClient.GetStream() |
| 181 | new StreamReader | resolved | System.IO.StreamReader.StreamReader(System.IO.Stream, System.Text.Encoding?, bool, int, bool) |
| 182 | new StreamWriter | resolved | System.IO.StreamWriter.StreamWriter(System.IO.Stream, System.Text.Encoding?, int, bool) |
| 182 | new UTF8Encoding | resolved | System.Text.UTF8Encoding.UTF8Encoding(bool) |
| 189 | ReadProtocolLineWithTimeout | resolved | System.Threading.Tasks.Task<string?> Drilling.Common.Interface.CSocketServerComm.ReadProtocolLineWithTimeout(System.IO.StreamReader, System.Threading.CancellationToken) · Drilling.Common/Interface/Socket/CSocketServerComm.cs:377 |
| 195 | NormalizeReceivedMessage | resolved | string Drilling.Common.Interface.CSocketServerComm.NormalizeReceivedMessage(string) · Drilling.Common/Interface/Socket/CSocketServerComm.cs:396 |
| 196 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 201 | RaiseMessageReceived | resolved | System.Threading.Tasks.Task<string> Drilling.Common.Interface.CSocketServerComm.RaiseMessageReceived(string, string, System.Threading.CancellationToken) · Drilling.Common/Interface/Socket/CSocketServerComm.cs:237 |
| 202 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 204 | NormalizeProtocolLine | resolved | string Drilling.Common.Interface.CSocketServerComm.NormalizeProtocolLine(string) · Drilling.Common/Interface/Socket/CSocketServerComm.cs:401 |
| 205 | writer.WriteLineAsync | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task System.IO.StreamWriter.WriteLineAsync(System.ReadOnlyMemory<char>, System.Threading.CancellationToken) |
| 205 | protocolResponse.AsMemory | resolved | System.ReadOnlyMemory<char> string?.AsMemory() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetRemoteEndPoint(client) |
| 175 | local-declaration | 지역 변수를 선언합니다: var remoteEndPoint = GetRemoteEndPoint(client); |
| 175 | variable-initializer | 변수의 초기값을 지정합니다: remoteEndPoint = GetRemoteEndPoint(client) |
| 176 | try | 예외 처리 범위입니다: try |
| 178 | using | 자원 사용과 정리 범위를 지정합니다: using (client) |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: client.GetStream() |
| 180 | local-declaration | 지역 변수를 선언합니다: var stream = client.GetStream(); |
| 180 | variable-initializer | 변수의 초기값을 지정합니다: stream = client.GetStream() |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StreamReader(stream, Encoding.UTF8, detectEncodingFromByteOrderMarks: false, bufferSize: 4096, leaveOpen: true) |
| 181 | using-declaration | 정리할 자원을 선언합니다: using var reader = new StreamReader(stream, Encoding.UTF8, detectEncodingFromByteOrderMarks: false, bufferSize: 4096, leaveOpen: true); |
| 181 | variable-initializer | 변수의 초기값을 지정합니다: reader = new StreamReader(stream, Encoding.UTF8, detectEncodingFromByteOrderMarks: false, bufferSize: 4096, leaveOpen: true) |
| 182 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new UTF8Encoding(encoderShouldEmitUTF8Identifier: false) |
| 182 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StreamWriter(stream, new UTF8Encoding(encoderShouldEmitUTF8Identifier: false), bufferSize: 4096, leaveOpen: true) { AutoFlush = true, NewLine = "\n" } |
| 182 | using-declaration | 정리할 자원을 선언합니다: using var writer = new StreamWriter(stream, new UTF8Encoding(encoderShouldEmitUTF8Identifier: false), bufferSize: 4096, leaveOpen: true) { AutoFlush = true, NewLine = "\n" }; |
| 182 | variable-initializer | 변수의 초기값을 지정합니다: writer = new StreamWriter(stream, new UTF8Encoding(encoderShouldEmitUTF8Identifier: false), bufferSize: 4096, leaveOpen: true) { AutoFlush = true, NewLine = "\n" } |
| 184 | assignment | 값을 대상에 대입합니다: AutoFlush = true |
| 185 | assignment | 값을 대상에 대입합니다: NewLine = "\n" |
| 187 | while | 조건을 먼저 확인하며 반복합니다: while (!cancellationToken.IsCancellationRequested && client.Connected) |
| 189 | await | 비동기 완료를 기다립니다: await ReadProtocolLineWithTimeout(reader, cancellationToken) |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadProtocolLineWithTimeout(reader, cancellationToken) |
| 189 | local-declaration | 지역 변수를 선언합니다: var line = await ReadProtocolLineWithTimeout(reader, cancellationToken); |
| 189 | variable-initializer | 변수의 초기값을 지정합니다: line = await ReadProtocolLineWithTimeout(reader, cancellationToken) |
| 190 | if | 조건에 따라 분기합니다: if (line is null) |
| 192 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeReceivedMessage(line) |
| 195 | local-declaration | 지역 변수를 선언합니다: var message = NormalizeReceivedMessage(line); |
| 195 | variable-initializer | 변수의 초기값을 지정합니다: message = NormalizeReceivedMessage(line) |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(message) |
| 196 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(message)) |
| 198 | continue | 다음 반복으로 진행합니다: continue; |
| 201 | await | 비동기 완료를 기다립니다: await RaiseMessageReceived(remoteEndPoint, message, cancellationToken) |
| 201 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RaiseMessageReceived(remoteEndPoint, message, cancellationToken) |
| 201 | local-declaration | 지역 변수를 선언합니다: var response = await RaiseMessageReceived(remoteEndPoint, message, cancellationToken); |
| 201 | variable-initializer | 변수의 초기값을 지정합니다: response = await RaiseMessageReceived(remoteEndPoint, message, cancellationToken) |
| 202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(response) |
| 202 | if | 조건에 따라 분기합니다: if (!string.IsNullOrWhiteSpace(response)) |
| 204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeProtocolLine(response) |
| 204 | local-declaration | 지역 변수를 선언합니다: var protocolResponse = NormalizeProtocolLine(response); |
| 204 | variable-initializer | 변수의 초기값을 지정합니다: protocolResponse = NormalizeProtocolLine(response) |
| 205 | await | 비동기 완료를 기다립니다: await writer.WriteLineAsync(protocolResponse.AsMemory(), cancellationToken) |
| 205 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: writer.WriteLineAsync(protocolResponse.AsMemory(), cancellationToken) |
| 205 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: protocolResponse.AsMemory() |
| 206 | assignment | 값을 대상에 대입합니다: LastSent = protocolResponse |
| 207 | assignment | 값을 대상에 대입합니다: LastChangedAt = DateTimeOffset.Now |
| 212 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) when (cancellationToken.IsCancellationRequested) |
| 215 | catch | 지정 예외를 처리합니다: catch (Exception ex) |
| 217 | if | 조건에 따라 분기합니다: if (!cancellationToken.IsCancellationRequested) |
| 219 | assignment | 값을 대상에 대입합니다: LastError = ex.Message |
| 220 | assignment | 값을 대상에 대입합니다: LastChangedAt = DateTimeOffset.Now |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReceiveLoop"]
 N0["L176 try"]
 M -->|포함| N0
 N1["L178 using"]
 N0 -->|포함| N1
 N2["L187 while"]
 N1 -->|포함| N2
 N3["L190 if"]
 N2 -->|포함| N3
 N4["L196 if"]
 N2 -->|포함| N4
 N5["L202 if"]
 N2 -->|포함| N5
 N6["L212 catch"]
 N0 -->|포함| N6
 N7["L215 catch"]
 N0 -->|포함| N7
 N8["L217 if"]
 N7 -->|포함| N8
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CleanupClientTask` · L225–235

[Drilling.Common/Interface/Socket/CSocketServerComm.cs:225–235](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L225-L235)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CSocketServerComm.CleanupClientTask(int, System.Threading.Tasks.Task) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/Socket/CSocketServerComm.cs:144:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| clientId | int | None | False /  |
| task | System.Threading.Tasks.Task | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Socket/CSocketServerComm.cs:154–154](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L154-L154) | CleanupClientTask | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 229 | .GetBaseException | resolved · 동적 구현 선택 가능 | System.Exception System.AggregateException.GetBaseException() |
| 233 | _clients.TryRemove | resolved | bool System.Collections.Concurrent.ConcurrentDictionary<int, System.Net.Sockets.TcpClient>.TryRemove(int, out System.Net.Sockets.TcpClient) |
| 234 | _clientTasks.TryRemove | resolved | bool System.Collections.Concurrent.ConcurrentDictionary<int, System.Threading.Tasks.Task>.TryRemove(int, out System.Threading.Tasks.Task) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 227 | if | 조건에 따라 분기합니다: if (task.IsFaulted) |
| 229 | assignment | 값을 대상에 대입합니다: LastError = task.Exception?.GetBaseException().Message ?? "Socket server receive task failed." |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .GetBaseException() |
| 230 | assignment | 값을 대상에 대입합니다: LastChangedAt = DateTimeOffset.Now |
| 233 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _clients.TryRemove(clientId, out _) |
| 234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _clientTasks.TryRemove(clientId, out _) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CleanupClientTask"]
 N0["L227 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RaiseMessageReceived` · L237–263

[Drilling.Common/Interface/Socket/CSocketServerComm.cs:237–263](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L237-L263)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<string> Drilling.Common.Interface.CSocketServerComm.RaiseMessageReceived(string, string, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task<string> |
| 소속 타입 | source:Drilling.Common/Interface/Socket/CSocketServerComm.cs:144:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| remoteEndPoint | string | None | False /  |
| message | string | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Socket/CSocketServerComm.cs:201–201](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L201-L201) | RaiseMessageReceived | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 241 | SetState | resolved | void Drilling.Common.Interface.CCommBase.SetState(Drilling.Common.Interface.EN_COMM_STATE) · Drilling.Common/Interface/CComm.cs:114 |
| 250 | handler | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<string> System.Func<Drilling.Common.Interface.ST_COMM_RECEIVED_MESSAGE, System.Threading.CancellationToken, System.Threading.Tasks.Task<string>>.Invoke(Drilling.Common.Interface.ST_COMM_RECEIVED_MESSAGE, System.Threading.CancellationToken) |
| 250 | new ST_COMM_RECEIVED_MESSAGE | resolved | Drilling.Common.Interface.ST_COMM_RECEIVED_MESSAGE.ST_COMM_RECEIVED_MESSAGE(string, string, System.DateTimeOffset) · Drilling.Common/Interface/CComm.cs:77 |
| 251 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 261 | NormalizeProtocolLine | resolved | string Drilling.Common.Interface.CSocketServerComm.NormalizeProtocolLine(string) · Drilling.Common/Interface/Socket/CSocketServerComm.cs:401 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 239 | assignment | 값을 대상에 대입합니다: LastReceived = message |
| 240 | assignment | 값을 대상에 대입합니다: LastError = "" |
| 241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetState(EN_COMM_STATE.Online) |
| 242 | local-declaration | 지역 변수를 선언합니다: var handler = MessageReceived; |
| 242 | variable-initializer | 변수의 초기값을 지정합니다: handler = MessageReceived |
| 243 | if | 조건에 따라 분기합니다: if (handler is null) |
| 245 | return | 호출자에게 값 또는 제어를 반환합니다: return "ACK"; |
| 248 | try | 예외 처리 범위입니다: try |
| 250 | await | 비동기 완료를 기다립니다: await handler(new ST_COMM_RECEIVED_MESSAGE(remoteEndPoint, message, DateTimeOffset.Now), cancellationToken) |
| 250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: handler(new ST_COMM_RECEIVED_MESSAGE(remoteEndPoint, message, DateTimeOffset.Now), cancellationToken) |
| 250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_COMM_RECEIVED_MESSAGE(remoteEndPoint, message, DateTimeOffset.Now) |
| 250 | local-declaration | 지역 변수를 선언합니다: var response = await handler(new ST_COMM_RECEIVED_MESSAGE(remoteEndPoint, message, DateTimeOffset.Now), cancellationToken); |
| 250 | variable-initializer | 변수의 초기값을 지정합니다: response = await handler(new ST_COMM_RECEIVED_MESSAGE(remoteEndPoint, message, DateTimeOffset.Now), cancellationToken) |
| 251 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(response) |
| 251 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(response) ? "ACK" : response |
| 251 | return | 호출자에게 값 또는 제어를 반환합니다: return string.IsNullOrWhiteSpace(response) ? "ACK" : response; |
| 253 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) when (cancellationToken.IsCancellationRequested) |
| 255 | throw | 예외를 발생/전달합니다: throw; |
| 257 | catch | 지정 예외를 처리합니다: catch (Exception ex) |
| 259 | assignment | 값을 대상에 대입합니다: LastError = ex.Message |
| 260 | assignment | 값을 대상에 대입합니다: LastChangedAt = DateTimeOffset.Now |
| 261 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeProtocolLine(ex.Message) |
| 261 | return | 호출자에게 값 또는 제어를 반환합니다: return $"NAK&#124;{NormalizeProtocolLine(ex.Message)}"; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RaiseMessageReceived"]
 N0["L243 if"]
 M -->|포함| N0
 N1["L248 try"]
 M -->|포함| N1
 N2["L253 catch"]
 N1 -->|포함| N2
 N3["L257 catch"]
 N1 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `StopServer` · L265–306

[Drilling.Common/Interface/Socket/CSocketServerComm.cs:265–306](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L265-L306)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Interface.CSocketServerComm.StopServer() |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Interface/Socket/CSocketServerComm.cs:144:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Socket/CSocketServerComm.cs:32–32](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L32-L32) | StopServer | False |
| [Drilling.Common/Interface/Socket/CSocketServerComm.cs:57–57](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L57-L57) | StopServer | False |
| [Drilling.Common/Interface/Socket/CSocketServerComm.cs:72–72](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L72-L72) | StopServer | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 273 | .Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |
| 274 | .Stop | resolved | void System.Net.Sockets.TcpListener.Stop() |
| 275 | CloseAllClients | resolved | void Drilling.Common.Interface.CSocketServerComm.CloseAllClients() · Drilling.Common/Interface/Socket/CSocketServerComm.cs:308 |
| 280 | acceptTask.ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 287 | _clientTasks.Values.ToArray | resolved | System.Threading.Tasks.Task[] System.Collections.Generic.IEnumerable<System.Threading.Tasks.Task>.ToArray<System.Threading.Tasks.Task>() |
| 292 | Task.WhenAll(clientTasks).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 292 | Task.WhenAll | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WhenAll(params System.Threading.Tasks.Task[]) |
| 304 | _clientTasks.Clear | resolved | void System.Collections.Concurrent.ConcurrentDictionary<int, System.Threading.Tasks.Task>.Clear() |
| 305 | .Dispose | resolved | void System.Threading.CancellationTokenSource.Dispose() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 267 | local-declaration | 지역 변수를 선언합니다: var cts = _serverCts; |
| 267 | variable-initializer | 변수의 초기값을 지정합니다: cts = _serverCts |
| 268 | local-declaration | 지역 변수를 선언합니다: var listener = _listener; |
| 268 | variable-initializer | 변수의 초기값을 지정합니다: listener = _listener |
| 269 | local-declaration | 지역 변수를 선언합니다: var acceptTask = _acceptTask; |
| 269 | variable-initializer | 변수의 초기값을 지정합니다: acceptTask = _acceptTask |
| 270 | assignment | 값을 대상에 대입합니다: _serverCts = null |
| 271 | assignment | 값을 대상에 대입합니다: _listener = null |
| 272 | assignment | 값을 대상에 대입합니다: _acceptTask = null |
| 273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Cancel() |
| 274 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Stop() |
| 275 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CloseAllClients() |
| 276 | if | 조건에 따라 분기합니다: if (acceptTask is not null) |
| 278 | try | 예외 처리 범위입니다: try |
| 280 | await | 비동기 완료를 기다립니다: await acceptTask.ConfigureAwait(false) |
| 280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: acceptTask.ConfigureAwait(false) |
| 282 | catch | 지정 예외를 처리합니다: catch (Exception ex) when (ex is ObjectDisposedException or SocketException or OperationCanceledException) |
| 287 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _clientTasks.Values.ToArray() |
| 287 | local-declaration | 지역 변수를 선언합니다: var clientTasks = _clientTasks.Values.ToArray(); |
| 287 | variable-initializer | 변수의 초기값을 지정합니다: clientTasks = _clientTasks.Values.ToArray() |
| 288 | if | 조건에 따라 분기합니다: if (clientTasks.Length > 0) |
| 290 | try | 예외 처리 범위입니다: try |
| 292 | await | 비동기 완료를 기다립니다: await Task.WhenAll(clientTasks).ConfigureAwait(false) |
| 292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.WhenAll(clientTasks).ConfigureAwait(false) |
| 292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.WhenAll(clientTasks) |
| 294 | catch | 지정 예외를 처리합니다: catch (Exception ex) when (ex is ObjectDisposedException or SocketException or IOException or OperationCanceledException) |
| 296 | if | 조건에 따라 분기합니다: if (cts is not null && !cts.IsCancellationRequested) |
| 298 | assignment | 값을 대상에 대입합니다: LastError = ex.Message |
| 299 | assignment | 값을 대상에 대입합니다: LastChangedAt = DateTimeOffset.Now |
| 304 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _clientTasks.Clear() |
| 305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Dispose() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["StopServer"]
 N0["L276 if"]
 M -->|포함| N0
 N1["L278 try"]
 N0 -->|포함| N1
 N2["L282 catch"]
 N1 -->|포함| N2
 N3["L288 if"]
 M -->|포함| N3
 N4["L290 try"]
 N3 -->|포함| N4
 N5["L294 catch"]
 N4 -->|포함| N5
 N6["L296 if"]
 N5 -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CloseAllClients` · L308–317

[Drilling.Common/Interface/Socket/CSocketServerComm.cs:308–317](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L308-L317)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CSocketServerComm.CloseAllClients() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/Socket/CSocketServerComm.cs:144:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Socket/CSocketServerComm.cs:105–105](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L105-L105) | CloseAllClients | False |
| [Drilling.Common/Interface/Socket/CSocketServerComm.cs:275–275](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L275-L275) | CloseAllClients | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 310 | _clients.ToArray | resolved | System.Collections.Generic.KeyValuePair<int, System.Net.Sockets.TcpClient>[] System.Collections.Concurrent.ConcurrentDictionary<int, System.Net.Sockets.TcpClient>.ToArray() |
| 312 | _clients.TryRemove | resolved | bool System.Collections.Concurrent.ConcurrentDictionary<int, System.Net.Sockets.TcpClient>.TryRemove(int, out System.Net.Sockets.TcpClient) |
| 314 | client.Close | resolved | void System.Net.Sockets.TcpClient.Close() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 310 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _clients.ToArray() |
| 310 | foreach | 컬렉션 요소를 순회합니다: foreach (var pair in _clients.ToArray()) |
| 312 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _clients.TryRemove(pair.Key, out var client) |
| 312 | if | 조건에 따라 분기합니다: if (_clients.TryRemove(pair.Key, out var client)) |
| 314 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: client.Close() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CloseAllClients"]
 N0["L310 foreach"]
 M -->|포함| N0
 N1["L312 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsAllowedRemote` · L319–338

[Drilling.Common/Interface/Socket/CSocketServerComm.cs:319–338](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L319-L338)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CSocketServerComm.IsAllowedRemote(System.Net.Sockets.TcpClient) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/Socket/CSocketServerComm.cs:144:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| client | System.Net.Sockets.TcpClient | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Socket/CSocketServerComm.cs:127–127](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L127-L127) | IsAllowedRemote | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 321 | Option.RemoteAddress.Trim | resolved | string string.Trim() |
| 322 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 322 | allowedRemote.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 322 | allowedRemote.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 322 | allowedRemote.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 332 | IPAddress.TryParse | resolved | bool System.Net.IPAddress.TryParse(string?, out System.Net.IPAddress?) |
| 334 | remoteEndPoint.Address.Equals | resolved · 동적 구현 선택 가능 | bool System.Net.IPAddress.Equals(object?) |
| 337 | remoteEndPoint.Address.ToString().Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 337 | remoteEndPoint.Address.ToString | resolved · 동적 구현 선택 가능 | string System.Net.IPAddress.ToString() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Option.RemoteAddress.Trim() |
| 321 | local-declaration | 지역 변수를 선언합니다: var allowedRemote = Option.RemoteAddress.Trim(); |
| 321 | variable-initializer | 변수의 초기값을 지정합니다: allowedRemote = Option.RemoteAddress.Trim() |
| 322 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(allowedRemote) |
| 322 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: allowedRemote.Equals("*", StringComparison.OrdinalIgnoreCase) |
| 322 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: allowedRemote.Equals("ANY", StringComparison.OrdinalIgnoreCase) |
| 322 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: allowedRemote.Equals("0.0.0.0", StringComparison.OrdinalIgnoreCase) |
| 322 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(allowedRemote) &#124;&#124; allowedRemote.Equals("*", StringComparison.OrdinalIgnoreCase) &#124;&#124; allowedRemote.Equals("ANY", StringComparison.OrdinalIgnoreCase) &#124;&#124; allowedRemote.Equals("0.0.0.0", StringCompar…) |
| 324 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 327 | if | 조건에 따라 분기합니다: if (client.Client.RemoteEndPoint is not IPEndPoint remoteEndPoint) |
| 329 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IPAddress.TryParse(allowedRemote, out var allowedAddress) |
| 332 | if | 조건에 따라 분기합니다: if (IPAddress.TryParse(allowedRemote, out var allowedAddress)) |
| 334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: remoteEndPoint.Address.Equals(allowedAddress) |
| 334 | return | 호출자에게 값 또는 제어를 반환합니다: return remoteEndPoint.Address.Equals(allowedAddress); |
| 337 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: remoteEndPoint.Address.ToString().Equals(allowedRemote, StringComparison.OrdinalIgnoreCase) |
| 337 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: remoteEndPoint.Address.ToString() |
| 337 | return | 호출자에게 값 또는 제어를 반환합니다: return remoteEndPoint.Address.ToString().Equals(allowedRemote, StringComparison.OrdinalIgnoreCase); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["IsAllowedRemote"]
 N0["L322 if"]
 M -->|포함| N0
 N1["L327 if"]
 M -->|포함| N1
 N2["L332 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResolveBindAddress` · L340–348

[Drilling.Common/Interface/Socket/CSocketServerComm.cs:340–348](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L340-L348)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Net.IPAddress Drilling.Common.Interface.CSocketServerComm.ResolveBindAddress(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Net.IPAddress |
| 소속 타입 | source:Drilling.Common/Interface/Socket/CSocketServerComm.cs:144:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| localAddress | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Socket/CSocketServerComm.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L39-L39) | ResolveBindAddress | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 342 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 342 | localAddress.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 342 | localAddress.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 347 | IPAddress.TryParse | resolved | bool System.Net.IPAddress.TryParse(string?, out System.Net.IPAddress?) |
| 347 | new ArgumentException | resolved | System.ArgumentException.ArgumentException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 342 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(localAddress) |
| 342 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: localAddress.Equals("*", StringComparison.OrdinalIgnoreCase) |
| 342 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: localAddress.Equals("ANY", StringComparison.OrdinalIgnoreCase) |
| 342 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(localAddress) &#124;&#124; localAddress.Equals("*", StringComparison.OrdinalIgnoreCase) &#124;&#124; localAddress.Equals("ANY", StringComparison.OrdinalIgnoreCase)) |
| 344 | return | 호출자에게 값 또는 제어를 반환합니다: return IPAddress.Any; |
| 347 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IPAddress.TryParse(localAddress, out var address) |
| 347 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentException($"Socket server local address is invalid: {localAddress}") |
| 347 | conditional-expression | 조건에 따라 결과식을 선택합니다: IPAddress.TryParse(localAddress, out var address) ? address : throw new ArgumentException($"Socket server local address is invalid: {localAddress}") |
| 347 | return | 호출자에게 값 또는 제어를 반환합니다: return IPAddress.TryParse(localAddress, out var address) ? address : throw new ArgumentException($"Socket server local address is invalid: {localAddress}"); |
| 347 | throw | 예외를 발생/전달합니다: throw new ArgumentException($"Socket server local address is invalid: {localAddress}") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ResolveBindAddress"]
 N0["L342 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadProtocolLine` · L350–375

[Drilling.Common/Interface/Socket/CSocketServerComm.cs:350–375](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L350-L375)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<string?> Drilling.Common.Interface.CSocketServerComm.ReadProtocolLine(System.IO.StreamReader, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task<string?> |
| 소속 타입 | source:Drilling.Common/Interface/Socket/CSocketServerComm.cs:144:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| reader | System.IO.StreamReader | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Socket/CSocketServerComm.cs:383–383](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L383-L383) | ReadProtocolLine | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 353 | new StringBuilder | resolved | System.Text.StringBuilder.StringBuilder() |
| 356 | reader.ReadAsync | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.ValueTask<int> System.IO.StreamReader.ReadAsync(System.Memory<char>, System.Threading.CancellationToken) |
| 356 | buffer.AsMemory | resolved | System.Memory<char> char[].AsMemory<char>(int, int) |
| 359 | message.ToString | resolved · 동적 구현 선택 가능 | string System.Text.StringBuilder.ToString() |
| 365 | message.ToString().TrimEnd | resolved | string string.TrimEnd(char) |
| 365 | message.ToString | resolved · 동적 구현 선택 가능 | string System.Text.StringBuilder.ToString() |
| 370 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 373 | message.Append | resolved | System.Text.StringBuilder System.Text.StringBuilder.Append(char) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 352 | local-declaration | 지역 변수를 선언합니다: var buffer = new char[1]; |
| 352 | variable-initializer | 변수의 초기값을 지정합니다: buffer = new char[1] |
| 353 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StringBuilder() |
| 353 | local-declaration | 지역 변수를 선언합니다: var message = new StringBuilder(); |
| 353 | variable-initializer | 변수의 초기값을 지정합니다: message = new StringBuilder() |
| 354 | while | 조건을 먼저 확인하며 반복합니다: while (true) |
| 356 | await | 비동기 완료를 기다립니다: await reader.ReadAsync(buffer.AsMemory(0, 1), cancellationToken) |
| 356 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reader.ReadAsync(buffer.AsMemory(0, 1), cancellationToken) |
| 356 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: buffer.AsMemory(0, 1) |
| 356 | local-declaration | 지역 변수를 선언합니다: var readCount = await reader.ReadAsync(buffer.AsMemory(0, 1), cancellationToken); |
| 356 | variable-initializer | 변수의 초기값을 지정합니다: readCount = await reader.ReadAsync(buffer.AsMemory(0, 1), cancellationToken) |
| 357 | if | 조건에 따라 분기합니다: if (readCount == 0) |
| 359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: message.ToString() |
| 359 | conditional-expression | 조건에 따라 결과식을 선택합니다: message.Length == 0 ? null : message.ToString() |
| 359 | return | 호출자에게 값 또는 제어를 반환합니다: return message.Length == 0 ? null : message.ToString(); |
| 362 | local-declaration | 지역 변수를 선언합니다: var ch = buffer[0]; |
| 362 | variable-initializer | 변수의 초기값을 지정합니다: ch = buffer[0] |
| 363 | if | 조건에 따라 분기합니다: if (ch == '\n') |
| 365 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: message.ToString().TrimEnd('\r') |
| 365 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: message.ToString() |
| 365 | return | 호출자에게 값 또는 제어를 반환합니다: return message.ToString().TrimEnd('\r'); |
| 368 | if | 조건에 따라 분기합니다: if (message.Length >= MaxMessageLength) |
| 370 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"Socket server message exceeded {MaxMessageLength} characters.") |
| 370 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"Socket server message exceeded {MaxMessageLength} characters."); |
| 373 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: message.Append(ch) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadProtocolLine"]
 N0["L354 while"]
 M -->|포함| N0
 N1["L357 if"]
 N0 -->|포함| N1
 N2["L363 if"]
 N0 -->|포함| N2
 N3["L368 if"]
 N0 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadProtocolLineWithTimeout` · L377–389

[Drilling.Common/Interface/Socket/CSocketServerComm.cs:377–389](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L377-L389)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<string?> Drilling.Common.Interface.CSocketServerComm.ReadProtocolLineWithTimeout(System.IO.StreamReader, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task<string?> |
| 소속 타입 | source:Drilling.Common/Interface/Socket/CSocketServerComm.cs:144:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| reader | System.IO.StreamReader | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Socket/CSocketServerComm.cs:189–189](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L189-L189) | ReadProtocolLineWithTimeout | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 379 | CancellationTokenSource.CreateLinkedTokenSource | resolved | System.Threading.CancellationTokenSource System.Threading.CancellationTokenSource.CreateLinkedTokenSource(System.Threading.CancellationToken) |
| 380 | timeoutCts.CancelAfter | resolved | void System.Threading.CancellationTokenSource.CancelAfter(System.TimeSpan) |
| 380 | TimeSpan.FromMilliseconds | resolved | System.TimeSpan System.TimeSpan.FromMilliseconds(long) |
| 380 | Math.Max | resolved | int System.Math.Max(int, int) |
| 383 | ReadProtocolLine | resolved | System.Threading.Tasks.Task<string?> Drilling.Common.Interface.CSocketServerComm.ReadProtocolLine(System.IO.StreamReader, System.Threading.CancellationToken) · Drilling.Common/Interface/Socket/CSocketServerComm.cs:350 |
| 387 | new TimeoutException | resolved | System.TimeoutException.TimeoutException(string?) |
| 387 | Math.Max | resolved | int System.Math.Max(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 379 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancellationTokenSource.CreateLinkedTokenSource(cancellationToken) |
| 379 | using-declaration | 정리할 자원을 선언합니다: using var timeoutCts = CancellationTokenSource.CreateLinkedTokenSource(cancellationToken); |
| 379 | variable-initializer | 변수의 초기값을 지정합니다: timeoutCts = CancellationTokenSource.CreateLinkedTokenSource(cancellationToken) |
| 380 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: timeoutCts.CancelAfter(TimeSpan.FromMilliseconds(Math.Max(1, Option.TimeoutMs))) |
| 380 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromMilliseconds(Math.Max(1, Option.TimeoutMs)) |
| 380 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, Option.TimeoutMs) |
| 381 | try | 예외 처리 범위입니다: try |
| 383 | await | 비동기 완료를 기다립니다: await ReadProtocolLine(reader, timeoutCts.Token) |
| 383 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadProtocolLine(reader, timeoutCts.Token) |
| 383 | return | 호출자에게 값 또는 제어를 반환합니다: return await ReadProtocolLine(reader, timeoutCts.Token); |
| 385 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) when (!cancellationToken.IsCancellationRequested) |
| 387 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TimeoutException($"Socket server receive timeout after {Math.Max(1, Option.TimeoutMs)} ms.") |
| 387 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, Option.TimeoutMs) |
| 387 | throw | 예외를 발생/전달합니다: throw new TimeoutException($"Socket server receive timeout after {Math.Max(1, Option.TimeoutMs)} ms."); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadProtocolLineWithTimeout"]
 N0["L381 try"]
 M -->|포함| N0
 N1["L385 catch"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetRemoteEndPoint` · L391–394

[Drilling.Common/Interface/Socket/CSocketServerComm.cs:391–394](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L391-L394)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CSocketServerComm.GetRemoteEndPoint(System.Net.Sockets.TcpClient) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Socket/CSocketServerComm.cs:144:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| client | System.Net.Sockets.TcpClient | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Socket/CSocketServerComm.cs:175–175](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L175-L175) | GetRemoteEndPoint | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 393 | .ToString | resolved · 동적 구현 선택 가능 | string? object.ToString() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 393 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString() |
| 393 | return | 호출자에게 값 또는 제어를 반환합니다: return client.Client.RemoteEndPoint?.ToString() ?? "UNKNOWN"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NormalizeReceivedMessage` · L396–399

[Drilling.Common/Interface/Socket/CSocketServerComm.cs:396–399](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L396-L399)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CSocketServerComm.NormalizeReceivedMessage(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Socket/CSocketServerComm.cs:144:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| message | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Socket/CSocketServerComm.cs:195–195](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L195-L195) | NormalizeReceivedMessage | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 398 | message.TrimEnd('\0').Trim | resolved | string string.Trim() |
| 398 | message.TrimEnd | resolved | string string.TrimEnd(char) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 398 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: message.TrimEnd('\0').Trim() |
| 398 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: message.TrimEnd('\0') |
| 398 | return | 호출자에게 값 또는 제어를 반환합니다: return message.TrimEnd('\0').Trim(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NormalizeProtocolLine` · L401–404

[Drilling.Common/Interface/Socket/CSocketServerComm.cs:401–404](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L401-L404)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CSocketServerComm.NormalizeProtocolLine(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Socket/CSocketServerComm.cs:144:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Socket/CSocketServerComm.cs:204–204](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L204-L204) | NormalizeProtocolLine | False |
| [Drilling.Common/Interface/Socket/CSocketServerComm.cs:261–261](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Socket/CSocketServerComm.cs#L261-L261) | NormalizeProtocolLine | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 403 | value.Replace('\r', ' ').Replace('\n', ' ').Trim | resolved | string string.Trim() |
| 403 | value.Replace('\r', ' ').Replace | resolved | string string.Replace(char, char) |
| 403 | value.Replace | resolved | string string.Replace(char, char) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Replace('\r', ' ').Replace('\n', ' ').Trim() |
| 403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Replace('\r', ' ').Replace('\n', ' ') |
| 403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Replace('\r', ' ') |
| 403 | return | 호출자에게 값 또는 제어를 반환합니다: return value.Replace('\r', ' ').Replace('\n', ' ').Trim(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/Drilling.Common/Interface/Socket/CSocketServerComm.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
