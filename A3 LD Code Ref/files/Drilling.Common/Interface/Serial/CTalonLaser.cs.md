# Drilling.Common/Interface/Serial/CTalonLaser.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | f5126ea4caf51660a4c20e40aceaacddb32e705d |
| 원본 SHA256 | 05d3f479cf502c26b2a27ea2ad58d2b626e210e84e2f98a700757062d1ef40a4 |
| 파일 분류 | code |
| 원본 크기/행 | 16,838 bytes / 428 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs) |

## 파일의 역할과 읽는 순서

외부 통신과 장치 인터페이스를 연결합니다. 요청 생성·전송·수신·장치 실행을 같은 의미로 합치지 않습니다.

![파일 관계도](../../../../diagrams/files/c86345b8f24dc85dc830.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CTalonLaser | ClassDeclaration | 11–359 | CTalonLaser: CSerialComm(data, option) |
| EN_TALON_COMMAND | EnumDeclaration | 361–391 | EN_TALON_COMMAND |
| EN_TALON_ERROR | EnumDeclaration | 393–400 | EN_TALON_ERROR |
| ST_LASER_STATUS | RecordDeclaration | 402–405 | ST_LASER_STATUS |
| ST_TALON_STATUS | RecordDeclaration | 406–428 | ST_TALON_STATUS |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| CommandNewLine | PropertyDeclaration | L15–21 | string Drilling.Common.Interface.CTalonLaser.CommandNewLine |
| get_CommandNewLine | GetAccessorDeclaration | L17–20 | string Drilling.Common.Interface.CTalonLaser.CommandNewLine.get |
| FormatCommand | MethodDeclaration | L23–26 | string Drilling.Common.Interface.CTalonLaser.FormatCommand(string) |
| Execute | MethodDeclaration | L28–77 | System.Threading.Tasks.Task<string> Drilling.Common.Interface.CTalonLaser.Execute(string, System.Threading.CancellationToken) |
| ReadReply | MethodDeclaration | L81–124 | string Drilling.Common.Interface.CTalonLaser.ReadReply(System.Func<int>, System.Action<int>, int, System.Threading.CancellationToken) |
| RemainingMs | LocalFunctionStatement | L85–91 | int RemainingMs() |
| ExpectsResponse | MethodDeclaration | L126–129 | bool Drilling.Common.Interface.CTalonLaser.ExpectsResponse(Drilling.Common.Interface.EN_TALON_COMMAND) |
| Build | MethodDeclaration | L131–165 | string Drilling.Common.Interface.CTalonLaser.Build(Drilling.Common.Interface.EN_TALON_COMMAND, double) |
| Apply | MethodDeclaration | L167–296 | Drilling.Common.Interface.ST_TALON_STATUS Drilling.Common.Interface.CTalonLaser.Apply(Drilling.Common.Interface.EN_TALON_COMMAND, double, string, Drilling.Common.Interface.ST_TALON_STATUS, bool) |
| CreateSimulationResponse | MethodDeclaration | L298–322 | string Drilling.Common.Interface.CTalonLaser.CreateSimulationResponse(Drilling.Common.Interface.EN_TALON_COMMAND, double, Drilling.Common.Interface.ST_TALON_STATUS) |
| IsValidReply | MethodDeclaration | L324–354 | bool Drilling.Common.Interface.CTalonLaser.IsValidReply(Drilling.Common.Interface.EN_TALON_COMMAND, string) |
| ReadDouble | MethodDeclaration | L356–356 | double Drilling.Common.Interface.CTalonLaser.ReadDouble(string) |
| ReadInt | MethodDeclaration | L357–357 | int Drilling.Common.Interface.CTalonLaser.ReadInt(string) |
| ReadBool | MethodDeclaration | L358–358 | bool Drilling.Common.Interface.CTalonLaser.ReadBool(string) |
| SetDiodeCurrent | EnumMemberDeclaration | L363–363 | Drilling.Common.Interface.EN_TALON_COMMAND.SetDiodeCurrent |
| SetQsw | EnumMemberDeclaration | L364–364 | Drilling.Common.Interface.EN_TALON_COMMAND.SetQsw |
| SetEprf | EnumMemberDeclaration | L365–365 | Drilling.Common.Interface.EN_TALON_COMMAND.SetEprf |
| SetLaserOnOff | EnumMemberDeclaration | L366–366 | Drilling.Common.Interface.EN_TALON_COMMAND.SetLaserOnOff |
| SetShutterOpenClose | EnumMemberDeclaration | L367–367 | Drilling.Common.Interface.EN_TALON_COMMAND.SetShutterOpenClose |
| SetGateOpenClose | EnumMemberDeclaration | L368–368 | Drilling.Common.Interface.EN_TALON_COMMAND.SetGateOpenClose |
| SetExtGateEnableDisable | EnumMemberDeclaration | L369–369 | Drilling.Common.Interface.EN_TALON_COMMAND.SetExtGateEnableDisable |
| SetShg | EnumMemberDeclaration | L370–370 | Drilling.Common.Interface.EN_TALON_COMMAND.SetShg |
| SetShgAutotune | EnumMemberDeclaration | L371–371 | Drilling.Common.Interface.EN_TALON_COMMAND.SetShgAutotune |
| SetQMode | EnumMemberDeclaration | L372–372 | Drilling.Common.Interface.EN_TALON_COMMAND.SetQMode |
| GetDiodeCurrent | EnumMemberDeclaration | L373–373 | Drilling.Common.Interface.EN_TALON_COMMAND.GetDiodeCurrent |
| GetQsw | EnumMemberDeclaration | L374–374 | Drilling.Common.Interface.EN_TALON_COMMAND.GetQsw |
| GetEprf | EnumMemberDeclaration | L375–375 | Drilling.Common.Interface.EN_TALON_COMMAND.GetEprf |
| GetShutterOpenClose | EnumMemberDeclaration | L376–376 | Drilling.Common.Interface.EN_TALON_COMMAND.GetShutterOpenClose |
| GetGateOpenClose | EnumMemberDeclaration | L377–377 | Drilling.Common.Interface.EN_TALON_COMMAND.GetGateOpenClose |
| GetExtGateEnableDisable | EnumMemberDeclaration | L378–378 | Drilling.Common.Interface.EN_TALON_COMMAND.GetExtGateEnableDisable |
| GetOutputPower | EnumMemberDeclaration | L379–379 | Drilling.Common.Interface.EN_TALON_COMMAND.GetOutputPower |
| GetShg | EnumMemberDeclaration | L380–380 | Drilling.Common.Interface.EN_TALON_COMMAND.GetShg |
| GetShgAutotune | EnumMemberDeclaration | L381–381 | Drilling.Common.Interface.EN_TALON_COMMAND.GetShgAutotune |
| GetThgSpot | EnumMemberDeclaration | L382–382 | Drilling.Common.Interface.EN_TALON_COMMAND.GetThgSpot |
| GetThgHour | EnumMemberDeclaration | L383–383 | Drilling.Common.Interface.EN_TALON_COMMAND.GetThgHour |
| GetQMode | EnumMemberDeclaration | L384–384 | Drilling.Common.Interface.EN_TALON_COMMAND.GetQMode |
| GetDiodeTemp | EnumMemberDeclaration | L385–385 | Drilling.Common.Interface.EN_TALON_COMMAND.GetDiodeTemp |
| GetTowerTemp | EnumMemberDeclaration | L386–386 | Drilling.Common.Interface.EN_TALON_COMMAND.GetTowerTemp |
| GetLaserOnOff | EnumMemberDeclaration | L387–387 | Drilling.Common.Interface.EN_TALON_COMMAND.GetLaserOnOff |
| RequestStatusString | EnumMemberDeclaration | L388–388 | Drilling.Common.Interface.EN_TALON_COMMAND.RequestStatusString |
| RequestStatusCode | EnumMemberDeclaration | L389–389 | Drilling.Common.Interface.EN_TALON_COMMAND.RequestStatusCode |
| RequestSave | EnumMemberDeclaration | L390–390 | Drilling.Common.Interface.EN_TALON_COMMAND.RequestSave |
| Ok | EnumMemberDeclaration | L395–395 | Drilling.Common.Interface.EN_TALON_ERROR.Ok |
| Warning | EnumMemberDeclaration | L396–396 | Drilling.Common.Interface.EN_TALON_ERROR.Warning |
| Error | EnumMemberDeclaration | L397–397 | Drilling.Common.Interface.EN_TALON_ERROR.Error |
| Timeout | EnumMemberDeclaration | L398–398 | Drilling.Common.Interface.EN_TALON_ERROR.Timeout |
| InvalidResponse | EnumMemberDeclaration | L399–399 | Drilling.Common.Interface.EN_TALON_ERROR.InvalidResponse |
| Talon | PropertyDeclaration | L404–404 | Drilling.Common.Interface.ST_TALON_STATUS? Drilling.Common.Interface.ST_LASER_STATUS.Talon |
| get_Talon | GetAccessorDeclaration | L404–404 | Drilling.Common.Interface.ST_TALON_STATUS? Drilling.Common.Interface.ST_LASER_STATUS.Talon.get |
| set_Talon | InitAccessorDeclaration | L404–404 | void Drilling.Common.Interface.ST_LASER_STATUS.Talon.init |
| Empty | PropertyDeclaration | L427–427 | Drilling.Common.Interface.ST_TALON_STATUS Drilling.Common.Interface.ST_TALON_STATUS.Empty |
| get_Empty | GetAccessorDeclaration | L427–427 | Drilling.Common.Interface.ST_TALON_STATUS Drilling.Common.Interface.ST_TALON_STATUS.Empty.get |

## 멤버별 상세 계약·호출·처리 해설

### PropertyDeclaration `CommandNewLine` · L15–21

[Drilling.Common/Interface/Serial/CTalonLaser.cs:15–21](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L15-L21)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CTalonLaser.CommandNewLine |
| 접근/수식자 | Protected / protected, override |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:281:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CommandNewLine` · L17–20

[Drilling.Common/Interface/Serial/CTalonLaser.cs:17–20](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L17-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CTalonLaser.CommandNewLine.get |
| 접근/수식자 | Protected / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:281:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 19 | return | 호출자에게 값 또는 제어를 반환합니다: return "\r"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FormatCommand` · L23–26

[Drilling.Common/Interface/Serial/CTalonLaser.cs:23–26](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L23-L26)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CTalonLaser.FormatCommand(string) |
| 접근/수식자 | Protected / protected, override |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:281:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| function | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Serial/CTalonLaser.cs:42–42](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L42-L42) | FormatCommand | True |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 25 | function.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: function.Trim() |
| 25 | return | 호출자에게 값 또는 제어를 반환합니다: return function.Trim(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Execute` · L28–77

[Drilling.Common/Interface/Serial/CTalonLaser.cs:28–77](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L28-L77)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<string> Drilling.Common.Interface.CTalonLaser.Execute(string, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override, async |
| 반환/값 타입 | System.Threading.Tasks.Task<string> |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:281:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| function | string | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 30 | SerialLock.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 35 | Connect | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task Drilling.Common.Interface.CSerialComm.Connect(System.Threading.CancellationToken) · Drilling.Common/Interface/Serial/CSerialComm.cs:32 |
| 42 | FormatCommand | resolved · 동적 구현 선택 가능 | string Drilling.Common.Interface.CTalonLaser.FormatCommand(string) · Drilling.Common/Interface/Serial/CTalonLaser.cs:23 |
| 43 | LastSent.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 46 | Task.Run(() => { cancellationToken.ThrowIfCancellationRequested(); if (expectsResponse) port.DiscardInBuffer(); port.Write(LastSent + "\r"); // Non-query commands have no device reply. OK means the port accepted the write. return expectsResponse ? ReadReply(port.ReadByte, ms => port.ReadTimeout = ms, port.ReadTimeout, cancellationToken) : "OK"; }, … | unresolved | None |
| 46 | Task.Run | candidate | OverloadResolutionFailure |
| 48 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 49 | port.DiscardInBuffer | unresolved | None |
| 50 | port.Write | unresolved | None |
| 53 | ReadReply | candidate | OverloadResolutionFailure |
| 58 | SetState | resolved | void Drilling.Common.Interface.CCommBase.SetState(Drilling.Common.Interface.EN_COMM_STATE) · Drilling.Common/Interface/CComm.cs:114 |
| 63 | SetCommandError | resolved | void Drilling.Common.Interface.CCommBase.SetCommandError(string) · Drilling.Common/Interface/CComm.cs:132 |
| 68 | CloseSerialPort | resolved | void Drilling.Common.Interface.CSerialComm.CloseSerialPort() · Drilling.Common/Interface/Serial/CSerialComm.cs:363 |
| 69 | SetError | resolved | void Drilling.Common.Interface.CSerialComm.SetError(System.Exception) · Drilling.Common/Interface/Serial/CSerialComm.cs:192 |
| 75 | SerialLock.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 30 | await | 비동기 완료를 기다립니다: await SerialLock.WaitAsync(cancellationToken) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SerialLock.WaitAsync(cancellationToken) |
| 31 | try | 예외 처리 범위입니다: try |
| 33 | if | 조건에 따라 분기합니다: if (SerialPort is null &#124;&#124; !SerialPort.IsOpen) |
| 35 | await | 비동기 완료를 기다립니다: await Connect(cancellationToken) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Connect(cancellationToken) |
| 38 | local-declaration | 지역 변수를 선언합니다: var port = SerialPort; |
| 38 | variable-initializer | 변수의 초기값을 지정합니다: port = SerialPort |
| 39 | if | 조건에 따라 분기합니다: if (port is null &#124;&#124; !port.IsOpen) |
| 40 | return | 호출자에게 값 또는 제어를 반환합니다: return ""; |
| 42 | assignment | 값을 대상에 대입합니다: LastSent = FormatCommand(function) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatCommand(function) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LastSent.StartsWith("?", StringComparison.Ordinal) |
| 43 | local-declaration | 지역 변수를 선언합니다: var expectsResponse = LastSent.StartsWith("?", StringComparison.Ordinal); |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: expectsResponse = LastSent.StartsWith("?", StringComparison.Ordinal) |
| 44 | try | 예외 처리 범위입니다: try |
| 46 | await | 비동기 완료를 기다립니다: await Task.Run(() => { cancellationToken.ThrowIfCancellationRequested(); if (expectsResponse) port.DiscardInBuffer(); port.Write(LastSent + "\r"); // Non-query commands have no device reply. OK means the port accepted the write. r |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => { cancellationToken.ThrowIfCancellationRequested(); if (expectsResponse) port.DiscardInBuffer(); port.Write(LastSent + "\r"); // Non-query commands have no device reply. OK means the port accepted the writ… |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => { cancellationToken.ThrowIfCancellationRequested(); if (expectsResponse) port.DiscardInBuffer(); port.Write(LastSent + "\r"); // Non-query commands have no device reply. OK means the port accepted the writ… |
| 46 | local-declaration | 지역 변수를 선언합니다: var response = await Task.Run(() => { cancellationToken.ThrowIfCancellationRequested(); if (expectsResponse) port.DiscardInBuffer(); port.Write(LastSent + "\r"); // Non-query commands have no device reply. OK means the port accept |
| 46 | variable-initializer | 변수의 초기값을 지정합니다: response = await Task.Run(() => { cancellationToken.ThrowIfCancellationRequested(); if (expectsResponse) port.DiscardInBuffer(); port.Write(LastSent + "\r"); // Non-query commands have no device reply. OK means the port accepted t |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: port.DiscardInBuffer() |
| 49 | if | 조건에 따라 분기합니다: if (expectsResponse) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: port.Write(LastSent + "\r") |
| 52 | conditional-expression | 조건에 따라 결과식을 선택합니다: expectsResponse ? ReadReply(port.ReadByte, ms => port.ReadTimeout = ms, port.ReadTimeout, cancellationToken) : "OK" |
| 52 | return | 호출자에게 값 또는 제어를 반환합니다: return expectsResponse ? ReadReply(port.ReadByte, ms => port.ReadTimeout = ms, port.ReadTimeout, cancellationToken) : "OK"; |
| 53 | assignment | 값을 대상에 대입합니다: port.ReadTimeout = ms |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadReply(port.ReadByte, ms => port.ReadTimeout = ms, port.ReadTimeout, cancellationToken) |
| 56 | assignment | 값을 대상에 대입합니다: LastReceived = expectsResponse ? response : "" |
| 56 | conditional-expression | 조건에 따라 결과식을 선택합니다: expectsResponse ? response : "" |
| 57 | assignment | 값을 대상에 대입합니다: LastError = "" |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetState(EN_COMM_STATE.Online) |
| 59 | return | 호출자에게 값 또는 제어를 반환합니다: return response; |
| 61 | catch | 지정 예외를 처리합니다: catch (Exception ex) when (expectsResponse && (ex is TimeoutException or InvalidDataException)) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetCommandError($"Talon {LastSent}: {ex.Message}") |
| 64 | assignment | 값을 대상에 대입합니다: LastReceived = "" |
| 64 | return | 호출자에게 값 또는 제어를 반환합니다: return LastReceived = ""; |
| 66 | catch | 지정 예외를 처리합니다: catch (Exception ex) when (ex is IOException or TimeoutException or UnauthorizedAccessException or InvalidOperationException) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CloseSerialPort() |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetError(ex) |
| 70 | assignment | 값을 대상에 대입합니다: LastReceived = "" |
| 70 | return | 호출자에게 값 또는 제어를 반환합니다: return LastReceived = ""; |
| 73 | finally | 종료 정리 구간입니다: finally |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SerialLock.Release() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Execute"]
 N0["L31 try"]
 M -->|포함| N0
 N1["L33 if"]
 N0 -->|포함| N1
 N2["L39 if"]
 N0 -->|포함| N2
 N3["L44 try"]
 N0 -->|포함| N3
 N4["L49 if"]
 N3 -->|포함| N4
 N5["L61 catch"]
 N3 -->|포함| N5
 N6["L66 catch"]
 N3 -->|포함| N6
 N7["L73 finally"]
 N0 -->|포함| N7
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadReply` · L81–124

[Drilling.Common/Interface/Serial/CTalonLaser.cs:81–124](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L81-L124)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CTalonLaser.ReadReply(System.Func<int>, System.Action<int>, int, System.Threading.CancellationToken) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:281:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| readByte | System.Func<int> | None | False /  |
| setReadTimeout | System.Action<int> | None | False /  |
| timeoutMs | int | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 84 | System.Diagnostics.Stopwatch.StartNew | resolved | System.Diagnostics.Stopwatch System.Diagnostics.Stopwatch.StartNew() |
| 93 | new System.Text.StringBuilder | resolved | System.Text.StringBuilder.StringBuilder() |
| 99 | Math.Min | resolved | int System.Math.Min(int, int) |
| 99 | RemainingMs | resolved | int RemainingMs() · Drilling.Common/Interface/Serial/CTalonLaser.cs:85 |
| 102 | setReadTimeout | resolved · 동적 구현 선택 가능 | void System.Action<int>.Invoke(int) |
| 107 | readByte | resolved · 동적 구현 선택 가능 | int System.Func<int>.Invoke() |
| 109 | RemainingMs | resolved | int RemainingMs() · Drilling.Common/Interface/Serial/CTalonLaser.cs:85 |
| 113 | frame.ToString().Trim | resolved | string string.Trim() |
| 113 | frame.ToString | resolved · 동적 구현 선택 가능 | string System.Text.StringBuilder.ToString() |
| 116 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 117 | frame.Append | resolved | System.Text.StringBuilder System.Text.StringBuilder.Append(char) |
| 122 | setReadTimeout | resolved · 동적 구현 선택 가능 | void System.Action<int>.Invoke(int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 83 | local-declaration | 지역 변수를 선언합니다: const int cancellationPollMs = 50; |
| 83 | variable-initializer | 변수의 초기값을 지정합니다: cancellationPollMs = 50 |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.Diagnostics.Stopwatch.StartNew() |
| 84 | local-declaration | 지역 변수를 선언합니다: var timer = System.Diagnostics.Stopwatch.StartNew(); |
| 84 | variable-initializer | 변수의 초기값을 지정합니다: timer = System.Diagnostics.Stopwatch.StartNew() |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new System.Text.StringBuilder() |
| 93 | local-declaration | 지역 변수를 선언합니다: var frame = new System.Text.StringBuilder(); |
| 93 | variable-initializer | 변수의 초기값을 지정합니다: frame = new System.Text.StringBuilder() |
| 94 | local-declaration | 지역 변수를 선언합니다: int activeTimeout = timeoutMs; |
| 94 | variable-initializer | 변수의 초기값을 지정합니다: activeTimeout = timeoutMs |
| 95 | try | 예외 처리 범위입니다: try |
| 97 | while | 조건을 먼저 확인하며 반복합니다: while (true) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(cancellationPollMs, RemainingMs()) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RemainingMs() |
| 99 | local-declaration | 지역 변수를 선언합니다: int slice = Math.Min(cancellationPollMs, RemainingMs()); |
| 99 | variable-initializer | 변수의 초기값을 지정합니다: slice = Math.Min(cancellationPollMs, RemainingMs()) |
| 100 | if | 조건에 따라 분기합니다: if (slice != activeTimeout) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: setReadTimeout(slice) |
| 103 | assignment | 값을 대상에 대입합니다: activeTimeout = slice |
| 106 | local-declaration | 지역 변수를 선언합니다: int b; |
| 107 | assignment | 값을 대상에 대입합니다: b = readByte() |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: readByte() |
| 107 | try | 예외 처리 범위입니다: try |
| 108 | catch | 지정 예외를 처리합니다: catch (TimeoutException) |
| 108 | continue | 다음 반복으로 진행합니다: continue; |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RemainingMs() |
| 110 | if | 조건에 따라 분기합니다: if (b is '\r' or '\n') |
| 112 | continue | 다음 반복으로 진행합니다: continue; |
| 112 | if | 조건에 따라 분기합니다: if (frame.Length == 0) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.ToString().Trim() |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.ToString() |
| 113 | return | 호출자에게 값 또는 제어를 반환합니다: return frame.ToString().Trim(); |
| 115 | if | 조건에 따라 분기합니다: if (b < 0x20 &#124;&#124; b > 0x7e &#124;&#124; frame.Length >= 256) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("Invalid Talon reply.") |
| 116 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("Invalid Talon reply."); |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: frame.Append((char)b) |
| 120 | finally | 종료 정리 구간입니다: finally |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: setReadTimeout(timeoutMs) |
| 122 | if | 조건에 따라 분기합니다: if (activeTimeout != timeoutMs) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadReply"]
 N0["L95 try"]
 M -->|포함| N0
 N1["L97 while"]
 N0 -->|포함| N1
 N2["L100 if"]
 N1 -->|포함| N2
 N3["L107 try"]
 N1 -->|포함| N3
 N4["L108 catch"]
 N3 -->|포함| N4
 N5["L110 if"]
 N1 -->|포함| N5
 N6["L112 if"]
 N5 -->|포함| N6
 N7["L115 if"]
 N1 -->|포함| N7
 N8["L120 finally"]
 N0 -->|포함| N8
 N9["L122 if"]
 N8 -->|포함| N9
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `RemainingMs` · L85–91

[Drilling.Common/Interface/Serial/CTalonLaser.cs:85–91](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L85-L91)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int RemainingMs() |
| 접근/수식자 | Private /  |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:281:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Serial/CTalonLaser.cs:99–99](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L99-L99) | RemainingMs | False |
| [Drilling.Common/Interface/Serial/CTalonLaser.cs:109–109](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L109-L109) | RemainingMs | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 87 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 89 | new TimeoutException | resolved | System.TimeoutException.TimeoutException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 88 | local-declaration | 지역 변수를 선언합니다: var remaining = timeoutMs - timer.ElapsedMilliseconds; |
| 88 | variable-initializer | 변수의 초기값을 지정합니다: remaining = timeoutMs - timer.ElapsedMilliseconds |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TimeoutException("Incomplete Talon reply.") |
| 89 | if | 조건에 따라 분기합니다: if (remaining <= 0) |
| 89 | throw | 예외를 발생/전달합니다: throw new TimeoutException("Incomplete Talon reply."); |
| 90 | return | 호출자에게 값 또는 제어를 반환합니다: return (int)remaining; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RemainingMs"]
 N0["L89 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExpectsResponse` · L126–129

[Drilling.Common/Interface/Serial/CTalonLaser.cs:126–129](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L126-L129)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CTalonLaser.ExpectsResponse(Drilling.Common.Interface.EN_TALON_COMMAND) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:281:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | Drilling.Common.Interface.EN_TALON_COMMAND | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CInterfaceManager.cs:998–998](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L998-L998) | CTalonLaser.ExpectsResponse | False |
| [Drilling.Common/Interface/CInterfaceManager.cs:1038–1038](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L1038-L1038) | CTalonLaser.ExpectsResponse | False |
| [Drilling.Common/Interface/Serial/CTalonLaser.cs:169–169](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L169-L169) | ExpectsResponse | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 128 | return | 호출자에게 값 또는 제어를 반환합니다: return command >= EN_TALON_COMMAND.GetDiodeCurrent && command <= EN_TALON_COMMAND.RequestStatusCode; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Build` · L131–165

[Drilling.Common/Interface/Serial/CTalonLaser.cs:131–165](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L131-L165)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CTalonLaser.Build(Drilling.Common.Interface.EN_TALON_COMMAND, double) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:281:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | Drilling.Common.Interface.EN_TALON_COMMAND | None | False /  |
| parameter | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CInterfaceManager.cs:974–974](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L974-L974) | CTalonLaser.Build | False |
| [Drilling.Common/Interface/CInterfaceManager.cs:1100–1100](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L1100-L1100) | CTalonLaser.Build | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 135 | parameter.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 133 | return | 호출자에게 값 또는 제어를 반환합니다: return command switch { EN_TALON_COMMAND.SetDiodeCurrent => $"C1:{parameter.ToString("F2", CultureInfo.InvariantCulture)}", EN_TALON_COMMAND.SetQsw => $"Q:{(int)parameter}", EN_TALON_COMMAND.SetEprf => $"EPRF:{(int)parameter}", EN |
| 133 | switch-expression | 값별 결과식을 선택합니다: command switch { EN_TALON_COMMAND.SetDiodeCurrent => $"C1:{parameter.ToString("F2", CultureInfo.InvariantCulture)}", EN_TALON_COMMAND.SetQsw => $"Q:{(int)parameter}", EN_TALON_COMMAND.SetEprf => $"EPRF:{(int)parameter}", EN_TALON_ |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameter.ToString("F2", CultureInfo.InvariantCulture) |
| 138 | conditional-expression | 조건에 따라 결과식을 선택합니다: parameter > 0 ? "ON" : "OFF" |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Build"]
 N0["L133 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Apply` · L167–296

[Drilling.Common/Interface/Serial/CTalonLaser.cs:167–296](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L167-L296)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.ST_TALON_STATUS Drilling.Common.Interface.CTalonLaser.Apply(Drilling.Common.Interface.EN_TALON_COMMAND, double, string, Drilling.Common.Interface.ST_TALON_STATUS, bool) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.Common.Interface.ST_TALON_STATUS |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:281:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | Drilling.Common.Interface.EN_TALON_COMMAND | None | False /  |
| parameter | double | None | False /  |
| response | string | None | False /  |
| current | Drilling.Common.Interface.ST_TALON_STATUS | None | False /  |
| simulation | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CInterfaceManager.cs:953–953](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L953-L953) | CTalonLaser.Apply | False |
| [Drilling.Common/Interface/CInterfaceManager.cs:988–988](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L988-L988) | CTalonLaser.Apply | False |
| [Drilling.Common/Interface/CInterfaceManager.cs:1045–1045](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L1045-L1045) | CTalonLaser.Apply | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 169 | ExpectsResponse | resolved | bool Drilling.Common.Interface.CTalonLaser.ExpectsResponse(Drilling.Common.Interface.EN_TALON_COMMAND) · Drilling.Common/Interface/Serial/CTalonLaser.cs:126 |
| 176 | CreateSimulationResponse | resolved | string Drilling.Common.Interface.CTalonLaser.CreateSimulationResponse(Drilling.Common.Interface.EN_TALON_COMMAND, double, Drilling.Common.Interface.ST_TALON_STATUS) · Drilling.Common/Interface/Serial/CTalonLaser.cs:298 |
| 176 | response.Trim | resolved | string string.Trim() |
| 177 | IsValidReply | resolved | bool Drilling.Common.Interface.CTalonLaser.IsValidReply(Drilling.Common.Interface.EN_TALON_COMMAND, string) · Drilling.Common/Interface/Serial/CTalonLaser.cs:324 |
| 216 | Math.Max | resolved | double System.Math.Max(double, double) |
| 228 | ReadDouble | resolved | double Drilling.Common.Interface.CTalonLaser.ReadDouble(string) · Drilling.Common/Interface/Serial/CTalonLaser.cs:356 |
| 232 | ReadInt | resolved | int Drilling.Common.Interface.CTalonLaser.ReadInt(string) · Drilling.Common/Interface/Serial/CTalonLaser.cs:357 |
| 236 | ReadDouble | resolved | double Drilling.Common.Interface.CTalonLaser.ReadDouble(string) · Drilling.Common/Interface/Serial/CTalonLaser.cs:356 |
| 240 | ReadDouble | resolved | double Drilling.Common.Interface.CTalonLaser.ReadDouble(string) · Drilling.Common/Interface/Serial/CTalonLaser.cs:356 |
| 244 | ReadDouble | resolved | double Drilling.Common.Interface.CTalonLaser.ReadDouble(string) · Drilling.Common/Interface/Serial/CTalonLaser.cs:356 |
| 248 | ReadDouble | resolved | double Drilling.Common.Interface.CTalonLaser.ReadDouble(string) · Drilling.Common/Interface/Serial/CTalonLaser.cs:356 |
| 252 | ReadDouble | resolved | double Drilling.Common.Interface.CTalonLaser.ReadDouble(string) · Drilling.Common/Interface/Serial/CTalonLaser.cs:356 |
| 256 | ReadBool | resolved | bool Drilling.Common.Interface.CTalonLaser.ReadBool(string) · Drilling.Common/Interface/Serial/CTalonLaser.cs:358 |
| 260 | ReadBool | resolved | bool Drilling.Common.Interface.CTalonLaser.ReadBool(string) · Drilling.Common/Interface/Serial/CTalonLaser.cs:358 |
| 264 | Math.Max | resolved | int System.Math.Max(int, int) |
| 264 | ReadInt | resolved | int Drilling.Common.Interface.CTalonLaser.ReadInt(string) · Drilling.Common/Interface/Serial/CTalonLaser.cs:357 |
| 268 | ReadDouble | resolved | double Drilling.Common.Interface.CTalonLaser.ReadDouble(string) · Drilling.Common/Interface/Serial/CTalonLaser.cs:356 |
| 272 | ReadInt | resolved | int Drilling.Common.Interface.CTalonLaser.ReadInt(string) · Drilling.Common/Interface/Serial/CTalonLaser.cs:357 |
| 276 | ReadDouble | resolved | double Drilling.Common.Interface.CTalonLaser.ReadDouble(string) · Drilling.Common/Interface/Serial/CTalonLaser.cs:356 |
| 280 | ReadInt | resolved | int Drilling.Common.Interface.CTalonLaser.ReadInt(string) · Drilling.Common/Interface/Serial/CTalonLaser.cs:357 |
| 292 | ReadInt | resolved | int Drilling.Common.Interface.CTalonLaser.ReadInt(string) · Drilling.Common/Interface/Serial/CTalonLaser.cs:357 |
| 292 | value.Split | resolved | string[] string.Split(params System.ReadOnlySpan<char>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExpectsResponse(command) |
| 169 | if | 조건에 따라 분기합니다: if (!simulation && !ExpectsResponse(command)) |
| 173 | assignment | 값을 대상에 대입합니다: LastError = EN_TALON_ERROR.InvalidResponse |
| 173 | conditional-expression | 조건에 따라 결과식을 선택합니다: response == "OK" ? current : current with { LastError = EN_TALON_ERROR.InvalidResponse } |
| 173 | return | 호출자에게 값 또는 제어를 반환합니다: return response == "OK" ? current : current with { LastError = EN_TALON_ERROR.InvalidResponse }; |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateSimulationResponse(command, parameter, current) |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: response.Trim() |
| 176 | conditional-expression | 조건에 따라 결과식을 선택합니다: simulation ? CreateSimulationResponse(command, parameter, current) : response.Trim() |
| 176 | local-declaration | 지역 변수를 선언합니다: var value = simulation ? CreateSimulationResponse(command, parameter, current) : response.Trim(); |
| 176 | variable-initializer | 변수의 초기값을 지정합니다: value = simulation ? CreateSimulationResponse(command, parameter, current) : response.Trim() |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsValidReply(command, value) |
| 177 | if | 조건에 따라 분기합니다: if (!simulation && !IsValidReply(command, value)) |
| 178 | assignment | 값을 대상에 대입합니다: LastError = EN_TALON_ERROR.InvalidResponse |
| 178 | return | 호출자에게 값 또는 제어를 반환합니다: return current with { LastError = EN_TALON_ERROR.InvalidResponse }; |
| 180 | local-declaration | 지역 변수를 선언합니다: var ok = current with { LastError = EN_TALON_ERROR.Ok }; |
| 180 | variable-initializer | 변수의 초기값을 지정합니다: ok = current with { LastError = EN_TALON_ERROR.Ok } |
| 182 | assignment | 값을 대상에 대입합니다: LastError = EN_TALON_ERROR.Ok |
| 184 | return | 호출자에게 값 또는 제어를 반환합니다: return command switch { EN_TALON_COMMAND.SetDiodeCurrent => ok with { DiodeCurrent = parameter }, EN_TALON_COMMAND.SetQsw => ok with { Qsw = (int)parameter }, EN_TALON_COMMAND.SetEprf => ok with { Eprf = (int)parameter }, EN_TALON |
| 184 | switch-expression | 값별 결과식을 선택합니다: command switch { EN_TALON_COMMAND.SetDiodeCurrent => ok with { DiodeCurrent = parameter }, EN_TALON_COMMAND.SetQsw => ok with { Qsw = (int)parameter }, EN_TALON_COMMAND.SetEprf => ok with { Eprf = (int)parameter }, EN_TALON_COMMAN |
| 188 | assignment | 값을 대상에 대입합니다: DiodeCurrent = parameter |
| 192 | assignment | 값을 대상에 대입합니다: Qsw = (int)parameter |
| 196 | assignment | 값을 대상에 대입합니다: Eprf = (int)parameter |
| 200 | assignment | 값을 대상에 대입합니다: LaserOn = parameter > 0 |
| 204 | assignment | 값을 대상에 대입합니다: ShutterOpen = parameter > 0 |
| 208 | assignment | 값을 대상에 대입합니다: GateOpen = parameter > 0 |
| 212 | assignment | 값을 대상에 대입합니다: ExtGateEnable = parameter > 0 |
| 216 | assignment | 값을 대상에 대입합니다: ShgReadBackCount = (uint)Math.Max(0, parameter) |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, parameter) |
| 220 | assignment | 값을 대상에 대입합니다: ShgAutoTuneActive = parameter > 0 |
| 224 | assignment | 값을 대상에 대입합니다: QMode = (int)parameter |
| 228 | assignment | 값을 대상에 대입합니다: DiodeCurrent = ReadDouble(value) |
| 228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(value) |
| 232 | assignment | 값을 대상에 대입합니다: Qsw = ReadInt(value) |
| 232 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(value) |
| 236 | assignment | 값을 대상에 대입합니다: Eprf = ReadDouble(value) |
| 236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(value) |
| 240 | assignment | 값을 대상에 대입합니다: DiodeTemp = ReadDouble(value) |
| 240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(value) |
| 244 | assignment | 값을 대상에 대입합니다: TowerTemp = ReadDouble(value) |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(value) |
| 248 | assignment | 값을 대상에 대입합니다: OutputPower = ReadDouble(value) |
| 248 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(value) |
| 252 | assignment | 값을 대상에 대입합니다: ShutterOpen = ReadDouble(value) > 0.5 |
| 252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(value) |
| 256 | assignment | 값을 대상에 대입합니다: GateOpen = ReadBool(value) |
| 256 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadBool(value) |
| 260 | assignment | 값을 대상에 대입합니다: ExtGateEnable = ReadBool(value) |
| 260 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadBool(value) |
| 264 | assignment | 값을 대상에 대입합니다: ShgReadBackCount = (uint)Math.Max(0, ReadInt(value)) |
| 264 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, ReadInt(value)) |
| 264 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(value) |
| 268 | assignment | 값을 대상에 대입합니다: ShgAutoTuneActive = ReadDouble(value) > 0.5 |
| 268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(value) |
| 272 | assignment | 값을 대상에 대입합니다: ThgSpot = ReadInt(value) |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(value) |
| 276 | assignment | 값을 대상에 대입합니다: ThgHour = ReadDouble(value) |
| 276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(value) |
| 280 | assignment | 값을 대상에 대입합니다: QMode = ReadInt(value) |
| 280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(value) |
| 284 | assignment | 값을 대상에 대입합니다: LaserOn = value == "1" |
| 288 | assignment | 값을 대상에 대입합니다: StatusMessage = value |
| 292 | assignment | 값을 대상에 대입합니다: StatusCode = ReadInt(value.Split(';', ',')[0]) |
| 292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(value.Split(';', ',')[0]) |
| 292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Split(';', ',') |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Apply"]
 N0["L169 if"]
 M -->|포함| N0
 N1["L177 if"]
 M -->|포함| N1
 N2["L184 switch-expression"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateSimulationResponse` · L298–322

[Drilling.Common/Interface/Serial/CTalonLaser.cs:298–322](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L298-L322)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CTalonLaser.CreateSimulationResponse(Drilling.Common.Interface.EN_TALON_COMMAND, double, Drilling.Common.Interface.ST_TALON_STATUS) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:281:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | Drilling.Common.Interface.EN_TALON_COMMAND | None | False /  |
| parameter | double | None | False /  |
| current | Drilling.Common.Interface.ST_TALON_STATUS | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Serial/CTalonLaser.cs:176–176](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L176-L176) | CreateSimulationResponse | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 302 | current.DiodeCurrent.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 303 | current.Qsw.ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 304 | current.Eprf.ToString | resolved | string double.ToString(System.IFormatProvider?) |
| 305 | (current.DiodeTemp <= 0 ? 24.6 : current.DiodeTemp).ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 306 | (current.TowerTemp <= 0 ? 24.2 : current.TowerTemp).ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 307 | current.OutputPower.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 311 | current.ShgReadBackCount.ToString | resolved | string uint.ToString(System.IFormatProvider?) |
| 313 | current.ThgSpot.ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 314 | current.ThgHour.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 315 | current.QMode.ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 318 | current.StatusCode.ToString | resolved | string int.ToString(System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 300 | return | 호출자에게 값 또는 제어를 반환합니다: return command switch { EN_TALON_COMMAND.GetDiodeCurrent => current.DiodeCurrent.ToString("F2", CultureInfo.InvariantCulture), EN_TALON_COMMAND.GetQsw => current.Qsw.ToString(CultureInfo.InvariantCulture), EN_TALON_COMMAND.GetEprf |
| 300 | switch-expression | 값별 결과식을 선택합니다: command switch { EN_TALON_COMMAND.GetDiodeCurrent => current.DiodeCurrent.ToString("F2", CultureInfo.InvariantCulture), EN_TALON_COMMAND.GetQsw => current.Qsw.ToString(CultureInfo.InvariantCulture), EN_TALON_COMMAND.GetEprf => cur |
| 302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: current.DiodeCurrent.ToString("F2", CultureInfo.InvariantCulture) |
| 303 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: current.Qsw.ToString(CultureInfo.InvariantCulture) |
| 304 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: current.Eprf.ToString(CultureInfo.InvariantCulture) |
| 305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (current.DiodeTemp <= 0 ? 24.6 : current.DiodeTemp).ToString("F1", CultureInfo.InvariantCulture) |
| 305 | conditional-expression | 조건에 따라 결과식을 선택합니다: current.DiodeTemp <= 0 ? 24.6 : current.DiodeTemp |
| 306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (current.TowerTemp <= 0 ? 24.2 : current.TowerTemp).ToString("F1", CultureInfo.InvariantCulture) |
| 306 | conditional-expression | 조건에 따라 결과식을 선택합니다: current.TowerTemp <= 0 ? 24.2 : current.TowerTemp |
| 307 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: current.OutputPower.ToString("F3", CultureInfo.InvariantCulture) |
| 308 | conditional-expression | 조건에 따라 결과식을 선택합니다: current.ShutterOpen ? "1" : "0" |
| 309 | conditional-expression | 조건에 따라 결과식을 선택합니다: current.GateOpen ? "1" : "0" |
| 310 | conditional-expression | 조건에 따라 결과식을 선택합니다: current.ExtGateEnable ? "1" : "0" |
| 311 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: current.ShgReadBackCount.ToString(CultureInfo.InvariantCulture) |
| 312 | conditional-expression | 조건에 따라 결과식을 선택합니다: current.ShgAutoTuneActive ? "1" : "0" |
| 313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: current.ThgSpot.ToString(CultureInfo.InvariantCulture) |
| 314 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: current.ThgHour.ToString("F1", CultureInfo.InvariantCulture) |
| 315 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: current.QMode.ToString(CultureInfo.InvariantCulture) |
| 316 | conditional-expression | 조건에 따라 결과식을 선택합니다: current.LaserOn ? "1" : "0" |
| 317 | conditional-expression | 조건에 따라 결과식을 선택합니다: current.LaserOn ? "Emission" : "Standby" |
| 318 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: current.StatusCode.ToString(CultureInfo.InvariantCulture) |
| 319 | conditional-expression | 조건에 따라 결과식을 선택합니다: parameter > 0 ? "Emission" : "Standby" |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CreateSimulationResponse"]
 N0["L300 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsValidReply` · L324–354

[Drilling.Common/Interface/Serial/CTalonLaser.cs:324–354](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L324-L354)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CTalonLaser.IsValidReply(Drilling.Common.Interface.EN_TALON_COMMAND, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:281:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | Drilling.Common.Interface.EN_TALON_COMMAND | None | False /  |
| value | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Serial/CTalonLaser.cs:177–177](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L177-L177) | IsValidReply | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 326 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 326 | value.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 332 | char.IsAsciiLetter | resolved | bool char.IsAsciiLetter(char) |
| 332 | value.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 334 | int.TryParse | resolved | bool int.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out int) |
| 334 | value.Split | resolved | string[] string.Split(params System.ReadOnlySpan<char>) |
| 336 | value.ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 343 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 344 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 350 | Math.Truncate | resolved | double System.Math.Truncate(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 326 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(value) |
| 326 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.StartsWith("ERR", StringComparison.OrdinalIgnoreCase) |
| 326 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(value) &#124;&#124; value.StartsWith("ERR", StringComparison.OrdinalIgnoreCase)) |
| 327 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 329 | switch | 값에 따라 분기합니다: switch (command) |
| 331 | case | 분기값/패턴의 구간입니다: case EN_TALON_COMMAND.RequestStatusString: |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: char.IsAsciiLetter(value[0]) |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Equals("OK", StringComparison.OrdinalIgnoreCase) |
| 332 | return | 호출자에게 값 또는 제어를 반환합니다: return char.IsAsciiLetter(value[0]) && !value.Equals("OK", StringComparison.OrdinalIgnoreCase); |
| 333 | case | 분기값/패턴의 구간입니다: case EN_TALON_COMMAND.RequestStatusCode: |
| 334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(value.Split(';', ',')[0], NumberStyles.None, CultureInfo.InvariantCulture, out _) |
| 334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Split(';', ',') |
| 334 | return | 호출자에게 값 또는 제어를 반환합니다: return int.TryParse(value.Split(';', ',')[0], NumberStyles.None, CultureInfo.InvariantCulture, out _); |
| 335 | case | 분기값/패턴의 구간입니다: case EN_TALON_COMMAND.GetGateOpenClose: |
| 336 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.ToUpperInvariant() |
| 336 | return | 호출자에게 값 또는 제어를 반환합니다: return value.ToUpperInvariant() is "OPEN" or "CLOSED" or "CLOSE" or "1" or "0"; |
| 337 | case | 분기값/패턴의 구간입니다: case EN_TALON_COMMAND.GetLaserOnOff: |
| 338 | case | 분기값/패턴의 구간입니다: case EN_TALON_COMMAND.GetShutterOpenClose: |
| 339 | case | 분기값/패턴의 구간입니다: case EN_TALON_COMMAND.GetExtGateEnableDisable: |
| 340 | case | 분기값/패턴의 구간입니다: case EN_TALON_COMMAND.GetShgAutotune: |
| 341 | return | 호출자에게 값 또는 제어를 반환합니다: return value is "0" or "1"; |
| 342 | case | 분기값/패턴의 구간입니다: default: |
| 343 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out var number) |
| 343 | if | 조건에 따라 분기합니다: if (!double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out var number) &#124;&#124; !double.IsFinite(number)) |
| 344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(number) |
| 344 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 345 | return | 호출자에게 값 또는 제어를 반환합니다: return command switch { EN_TALON_COMMAND.GetQMode => number is 0 or 1 or 2, EN_TALON_COMMAND.GetEprf => number is >= 0 and <= 500_000, EN_TALON_COMMAND.GetQsw or EN_TALON_COMMAND.GetThgSpot or EN_TALON_COMMAND.GetShg => number >=  |
| 345 | switch-expression | 값별 결과식을 선택합니다: command switch { EN_TALON_COMMAND.GetQMode => number is 0 or 1 or 2, EN_TALON_COMMAND.GetEprf => number is >= 0 and <= 500_000, EN_TALON_COMMAND.GetQsw or EN_TALON_COMMAND.GetThgSpot or EN_TALON_COMMAND.GetShg => number >= 0 && nu |
| 350 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Truncate(number) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["IsValidReply"]
 N0["L326 if"]
 M -->|포함| N0
 N1["L329 switch"]
 M -->|포함| N1
 N2["L343 if"]
 N1 -->|포함| N2
 N3["L345 switch-expression"]
 N1 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadDouble` · L356–356

[Drilling.Common/Interface/Serial/CTalonLaser.cs:356–356](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L356-L356)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Interface.CTalonLaser.ReadDouble(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:281:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Serial/CTalonLaser.cs:228–228](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L228-L228) | ReadDouble | False |
| [Drilling.Common/Interface/Serial/CTalonLaser.cs:236–236](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L236-L236) | ReadDouble | False |
| [Drilling.Common/Interface/Serial/CTalonLaser.cs:240–240](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L240-L240) | ReadDouble | False |
| [Drilling.Common/Interface/Serial/CTalonLaser.cs:244–244](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L244-L244) | ReadDouble | False |
| [Drilling.Common/Interface/Serial/CTalonLaser.cs:248–248](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L248-L248) | ReadDouble | False |
| [Drilling.Common/Interface/Serial/CTalonLaser.cs:252–252](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L252-L252) | ReadDouble | False |
| [Drilling.Common/Interface/Serial/CTalonLaser.cs:268–268](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L268-L268) | ReadDouble | False |
| [Drilling.Common/Interface/Serial/CTalonLaser.cs:276–276](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L276-L276) | ReadDouble | False |
| [Drilling.Common/Interface/Serial/CTalonLaser.cs:357–357](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L357-L357) | ReadDouble | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 356 | double.Parse | resolved | double double.Parse(string, System.Globalization.NumberStyles, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 356 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.Parse(value, NumberStyles.Float, CultureInfo.InvariantCulture) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadInt` · L357–357

[Drilling.Common/Interface/Serial/CTalonLaser.cs:357–357](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L357-L357)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Interface.CTalonLaser.ReadInt(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:281:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Serial/CTalonLaser.cs:232–232](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L232-L232) | ReadInt | False |
| [Drilling.Common/Interface/Serial/CTalonLaser.cs:264–264](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L264-L264) | ReadInt | False |
| [Drilling.Common/Interface/Serial/CTalonLaser.cs:272–272](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L272-L272) | ReadInt | False |
| [Drilling.Common/Interface/Serial/CTalonLaser.cs:280–280](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L280-L280) | ReadInt | False |
| [Drilling.Common/Interface/Serial/CTalonLaser.cs:292–292](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L292-L292) | ReadInt | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 357 | ReadDouble | resolved | double Drilling.Common.Interface.CTalonLaser.ReadDouble(string) · Drilling.Common/Interface/Serial/CTalonLaser.cs:356 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 357 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(value) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadBool` · L358–358

[Drilling.Common/Interface/Serial/CTalonLaser.cs:358–358](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L358-L358)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CTalonLaser.ReadBool(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:281:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Serial/CTalonLaser.cs:256–256](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L256-L256) | ReadBool | False |
| [Drilling.Common/Interface/Serial/CTalonLaser.cs:260–260](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L260-L260) | ReadBool | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 358 | value.Equals | resolved | bool string.Equals(string?, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Equals("OPEN", StringComparison.OrdinalIgnoreCase) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `SetDiodeCurrent` · L363–363

[Drilling.Common/Interface/Serial/CTalonLaser.cs:363–363](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L363-L363)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_TALON_COMMAND.SetDiodeCurrent |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_TALON_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:15328:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `SetQsw` · L364–364

[Drilling.Common/Interface/Serial/CTalonLaser.cs:364–364](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L364-L364)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_TALON_COMMAND.SetQsw |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_TALON_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:15328:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `SetEprf` · L365–365

[Drilling.Common/Interface/Serial/CTalonLaser.cs:365–365](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L365-L365)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_TALON_COMMAND.SetEprf |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_TALON_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:15328:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `SetLaserOnOff` · L366–366

[Drilling.Common/Interface/Serial/CTalonLaser.cs:366–366](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L366-L366)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_TALON_COMMAND.SetLaserOnOff |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_TALON_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:15328:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `SetShutterOpenClose` · L367–367

[Drilling.Common/Interface/Serial/CTalonLaser.cs:367–367](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L367-L367)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_TALON_COMMAND.SetShutterOpenClose |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_TALON_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:15328:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `SetGateOpenClose` · L368–368

[Drilling.Common/Interface/Serial/CTalonLaser.cs:368–368](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L368-L368)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_TALON_COMMAND.SetGateOpenClose |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_TALON_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:15328:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `SetExtGateEnableDisable` · L369–369

[Drilling.Common/Interface/Serial/CTalonLaser.cs:369–369](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L369-L369)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_TALON_COMMAND.SetExtGateEnableDisable |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_TALON_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:15328:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `SetShg` · L370–370

[Drilling.Common/Interface/Serial/CTalonLaser.cs:370–370](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L370-L370)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_TALON_COMMAND.SetShg |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_TALON_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:15328:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `SetShgAutotune` · L371–371

[Drilling.Common/Interface/Serial/CTalonLaser.cs:371–371](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L371-L371)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_TALON_COMMAND.SetShgAutotune |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_TALON_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:15328:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `SetQMode` · L372–372

[Drilling.Common/Interface/Serial/CTalonLaser.cs:372–372](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L372-L372)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_TALON_COMMAND.SetQMode |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_TALON_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:15328:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `GetDiodeCurrent` · L373–373

[Drilling.Common/Interface/Serial/CTalonLaser.cs:373–373](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L373-L373)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_TALON_COMMAND.GetDiodeCurrent |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_TALON_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:15328:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `GetQsw` · L374–374

[Drilling.Common/Interface/Serial/CTalonLaser.cs:374–374](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L374-L374)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_TALON_COMMAND.GetQsw |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_TALON_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:15328:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `GetEprf` · L375–375

[Drilling.Common/Interface/Serial/CTalonLaser.cs:375–375](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L375-L375)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_TALON_COMMAND.GetEprf |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_TALON_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:15328:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `GetShutterOpenClose` · L376–376

[Drilling.Common/Interface/Serial/CTalonLaser.cs:376–376](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L376-L376)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_TALON_COMMAND.GetShutterOpenClose |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_TALON_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:15328:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `GetGateOpenClose` · L377–377

[Drilling.Common/Interface/Serial/CTalonLaser.cs:377–377](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L377-L377)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_TALON_COMMAND.GetGateOpenClose |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_TALON_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:15328:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `GetExtGateEnableDisable` · L378–378

[Drilling.Common/Interface/Serial/CTalonLaser.cs:378–378](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L378-L378)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_TALON_COMMAND.GetExtGateEnableDisable |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_TALON_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:15328:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `GetOutputPower` · L379–379

[Drilling.Common/Interface/Serial/CTalonLaser.cs:379–379](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L379-L379)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_TALON_COMMAND.GetOutputPower |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_TALON_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:15328:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `GetShg` · L380–380

[Drilling.Common/Interface/Serial/CTalonLaser.cs:380–380](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L380-L380)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_TALON_COMMAND.GetShg |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_TALON_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:15328:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `GetShgAutotune` · L381–381

[Drilling.Common/Interface/Serial/CTalonLaser.cs:381–381](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L381-L381)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_TALON_COMMAND.GetShgAutotune |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_TALON_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:15328:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `GetThgSpot` · L382–382

[Drilling.Common/Interface/Serial/CTalonLaser.cs:382–382](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L382-L382)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_TALON_COMMAND.GetThgSpot |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_TALON_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:15328:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `GetThgHour` · L383–383

[Drilling.Common/Interface/Serial/CTalonLaser.cs:383–383](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L383-L383)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_TALON_COMMAND.GetThgHour |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_TALON_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:15328:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `GetQMode` · L384–384

[Drilling.Common/Interface/Serial/CTalonLaser.cs:384–384](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L384-L384)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_TALON_COMMAND.GetQMode |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_TALON_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:15328:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `GetDiodeTemp` · L385–385

[Drilling.Common/Interface/Serial/CTalonLaser.cs:385–385](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L385-L385)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_TALON_COMMAND.GetDiodeTemp |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_TALON_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:15328:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `GetTowerTemp` · L386–386

[Drilling.Common/Interface/Serial/CTalonLaser.cs:386–386](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L386-L386)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_TALON_COMMAND.GetTowerTemp |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_TALON_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:15328:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `GetLaserOnOff` · L387–387

[Drilling.Common/Interface/Serial/CTalonLaser.cs:387–387](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L387-L387)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_TALON_COMMAND.GetLaserOnOff |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_TALON_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:15328:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `RequestStatusString` · L388–388

[Drilling.Common/Interface/Serial/CTalonLaser.cs:388–388](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L388-L388)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_TALON_COMMAND.RequestStatusString |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_TALON_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:15328:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `RequestStatusCode` · L389–389

[Drilling.Common/Interface/Serial/CTalonLaser.cs:389–389](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L389-L389)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_TALON_COMMAND.RequestStatusCode |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_TALON_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:15328:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `RequestSave` · L390–390

[Drilling.Common/Interface/Serial/CTalonLaser.cs:390–390](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L390-L390)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_TALON_COMMAND.RequestSave |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_TALON_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:15328:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Ok` · L395–395

[Drilling.Common/Interface/Serial/CTalonLaser.cs:395–395](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L395-L395)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_TALON_ERROR.Ok |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_TALON_ERROR |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:15920:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Warning` · L396–396

[Drilling.Common/Interface/Serial/CTalonLaser.cs:396–396](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L396-L396)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_TALON_ERROR.Warning |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_TALON_ERROR |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:15920:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Error` · L397–397

[Drilling.Common/Interface/Serial/CTalonLaser.cs:397–397](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L397-L397)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_TALON_ERROR.Error |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_TALON_ERROR |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:15920:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Timeout` · L398–398

[Drilling.Common/Interface/Serial/CTalonLaser.cs:398–398](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L398-L398)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_TALON_ERROR.Timeout |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_TALON_ERROR |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:15920:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `InvalidResponse` · L399–399

[Drilling.Common/Interface/Serial/CTalonLaser.cs:399–399](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L399-L399)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_TALON_ERROR.InvalidResponse |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_TALON_ERROR |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:15920:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Talon` · L404–404

[Drilling.Common/Interface/Serial/CTalonLaser.cs:404–404](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L404-L404)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.ST_TALON_STATUS? Drilling.Common.Interface.ST_LASER_STATUS.Talon |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.Common.Interface.ST_TALON_STATUS? |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:16048:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Talon` · L404–404

[Drilling.Common/Interface/Serial/CTalonLaser.cs:404–404](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L404-L404)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.ST_TALON_STATUS? Drilling.Common.Interface.ST_LASER_STATUS.Talon.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.Common.Interface.ST_TALON_STATUS? |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:16048:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Talon` · L404–404

[Drilling.Common/Interface/Serial/CTalonLaser.cs:404–404](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L404-L404)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.ST_LASER_STATUS.Talon.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:16048:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | Drilling.Common.Interface.ST_TALON_STATUS? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Empty` · L427–427

[Drilling.Common/Interface/Serial/CTalonLaser.cs:427–427](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L427-L427)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.ST_TALON_STATUS Drilling.Common.Interface.ST_TALON_STATUS.Empty |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.Common.Interface.ST_TALON_STATUS |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:16207:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 427 | new | resolved | Drilling.Common.Interface.ST_TALON_STATUS.ST_TALON_STATUS(double, int, double, double, double, double, bool, bool, bool, bool, bool, int, double, int, uint, string, int, Drilling.Common.Interface.EN_TALON_ERROR) · Drilling.Common/Interface/Serial/CTalonLaser.cs:406 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 427 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(0.0, 0, 0, 0.0, 0.0, 0.0, false, false, false, false, false, 0, 0.0, 0, 0, "", 0, EN_TALON_ERROR.Ok) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Empty` · L427–427

[Drilling.Common/Interface/Serial/CTalonLaser.cs:427–427](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CTalonLaser.cs#L427-L427)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.ST_TALON_STATUS Drilling.Common.Interface.ST_TALON_STATUS.Empty.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.Common.Interface.ST_TALON_STATUS |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CTalonLaser.cs:16207:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/Drilling.Common/Interface/Serial/CTalonLaser.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
