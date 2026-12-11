# Drilling.Common/Interface/Serial/CPowerMeter.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 9864b096b93ac57652014d5b64393d6f3bd50097 |
| 원본 SHA256 | 216686ff7781406df15e78760fa99c476b3224135175c866c367b71afbcfab21 |
| 파일 분류 | code |
| 원본 크기/행 | 17,474 bytes / 443 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs) |

## 파일의 역할과 읽는 순서

외부 통신과 장치 인터페이스를 연결합니다. 요청 생성·전송·수신·장치 실행을 같은 의미로 합치지 않습니다.

![파일 관계도](../../../../diagrams/files/2f8e561df70334f54cbc.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CPowerMeter | ClassDeclaration | 13–420 | CPowerMeter: CSerialComm(data, option) |
| EN_POWER_METER_COMMAND | EnumDeclaration | 422–434 | EN_POWER_METER_COMMAND |
| EN_POWER_METER_ERROR | EnumDeclaration | 436–443 | EN_POWER_METER_ERROR |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| ResponsePollIntervalMs | FieldDeclaration | L17–17 | int Drilling.Common.Interface.CPowerMeter.ResponsePollIntervalMs |
| MaxResponseLength | FieldDeclaration | L18–18 | int Drilling.Common.Interface.CPowerMeter.MaxResponseLength |
| DiagnosticTailLength | FieldDeclaration | L19–19 | int Drilling.Common.Interface.CPowerMeter.DiagnosticTailLength |
| MaxReadAttempts | FieldDeclaration | L20–20 | int Drilling.Common.Interface.CPowerMeter.MaxReadAttempts |
| _responseRecoveryRequired | FieldDeclaration | L21–21 | bool Drilling.Common.Interface.CPowerMeter._responseRecoveryRequired |
| CommandNewLine | PropertyDeclaration | L22–28 | string Drilling.Common.Interface.CPowerMeter.CommandNewLine |
| get_CommandNewLine | GetAccessorDeclaration | L24–27 | string Drilling.Common.Interface.CPowerMeter.CommandNewLine.get |
| FormatCommand | MethodDeclaration | L30–33 | string Drilling.Common.Interface.CPowerMeter.FormatCommand(string) |
| ConfigureSerialPort | MethodDeclaration | L35–38 | void Drilling.Common.Interface.CPowerMeter.ConfigureSerialPort(SerialPort) |
| Execute | MethodDeclaration | L40–85 | System.Threading.Tasks.Task<string> Drilling.Common.Interface.CPowerMeter.Execute(string, System.Threading.CancellationToken) |
| ExecuteWithReceiveRetry | MethodDeclaration | L87–137 | System.Threading.Tasks.Task<string> Drilling.Common.Interface.CPowerMeter.ExecuteWithReceiveRetry(string, System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task<(string Response, string? Error)>>, System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task>, System.Threading.CancellationToken) |
| ReadResponse | MethodDeclaration | L139–165 | (string Response, string? Error) Drilling.Common.Interface.CPowerMeter.ReadResponse(System.Threading.CancellationToken) |
| ReadNextByte | LocalFunctionStatement | L143–162 | int ReadNextByte() |
| ReadResponseFrame | MethodDeclaration | L167–257 | (string Response, string? Error) Drilling.Common.Interface.CPowerMeter.ReadResponseFrame(System.Func<int>) |
| Fail | LocalFunctionStatement | L176–184 | (string Response, string Error) Fail(string) |
| IsNoResponseCommand | MethodDeclaration | L259–262 | bool Drilling.Common.Interface.CPowerMeter.IsNoResponseCommand(string) |
| Build | MethodDeclaration | L264–279 | string Drilling.Common.Interface.CPowerMeter.Build(Drilling.Common.Interface.EN_POWER_METER_COMMAND, double) |
| IsSuccessResponse | MethodDeclaration | L281–284 | bool Drilling.Common.Interface.CPowerMeter.IsSuccessResponse(string) |
| Apply | MethodDeclaration | L286–334 | Drilling.Common.Managers.ST_POWER_METER_STATUS Drilling.Common.Interface.CPowerMeter.Apply(Drilling.Common.Interface.EN_POWER_METER_COMMAND, double, string, Drilling.Common.Managers.ST_POWER_METER_STATUS, bool, double?) |
| ApplyPowerValue | MethodDeclaration | L336–352 | Drilling.Common.Managers.ST_POWER_METER_STATUS Drilling.Common.Interface.CPowerMeter.ApplyPowerValue(Drilling.Common.Managers.ST_POWER_METER_STATUS, double) |
| IsIdentityReply | MethodDeclaration | L354–356 | bool Drilling.Common.Interface.CPowerMeter.IsIdentityReply(string) |
| ApplyBeamPosition | MethodDeclaration | L358–371 | Drilling.Common.Managers.ST_POWER_METER_STATUS Drilling.Common.Interface.CPowerMeter.ApplyBeamPosition(Drilling.Common.Managers.ST_POWER_METER_STATUS, string) |
| CreateSimulationResponse | MethodDeclaration | L373–386 | string Drilling.Common.Interface.CPowerMeter.CreateSimulationResponse(Drilling.Common.Interface.EN_POWER_METER_COMMAND, double, Drilling.Common.Managers.ST_POWER_METER_STATUS, double?) |
| ReadWaveLengthNm | MethodDeclaration | L388–392 | double Drilling.Common.Interface.CPowerMeter.ReadWaveLengthNm(string) |
| ToMeter | MethodDeclaration | L394–397 | double Drilling.Common.Interface.CPowerMeter.ToMeter(double) |
| TryReadPower | MethodDeclaration | L399–402 | bool Drilling.Common.Interface.CPowerMeter.TryReadPower(string, out double) |
| ReadDouble | MethodDeclaration | L404–408 | double Drilling.Common.Interface.CPowerMeter.ReadDouble(string) |
| ReadLeadingNumber | MethodDeclaration | L410–419 | string Drilling.Common.Interface.CPowerMeter.ReadLeadingNumber(string) |
| MatchesChar | LocalFunctionStatement | L412–415 | bool MatchesChar(char) |
| ReadPower | EnumMemberDeclaration | L424–424 | Drilling.Common.Interface.EN_POWER_METER_COMMAND.ReadPower |
| QueryHardwareDescription | EnumMemberDeclaration | L425–425 | Drilling.Common.Interface.EN_POWER_METER_COMMAND.QueryHardwareDescription |
| QuerySerialNumber | EnumMemberDeclaration | L426–426 | Drilling.Common.Interface.EN_POWER_METER_COMMAND.QuerySerialNumber |
| QueryWaveLength | EnumMemberDeclaration | L427–427 | Drilling.Common.Interface.EN_POWER_METER_COMMAND.QueryWaveLength |
| SetWaveLength | EnumMemberDeclaration | L428–428 | Drilling.Common.Interface.EN_POWER_METER_COMMAND.SetWaveLength |
| QueryBeamPosition | EnumMemberDeclaration | L429–429 | Drilling.Common.Interface.EN_POWER_METER_COMMAND.QueryBeamPosition |
| StartStreaming | EnumMemberDeclaration | L430–430 | Drilling.Common.Interface.EN_POWER_METER_COMMAND.StartStreaming |
| StopStreaming | EnumMemberDeclaration | L431–431 | Drilling.Common.Interface.EN_POWER_METER_COMMAND.StopStreaming |
| Reset | EnumMemberDeclaration | L432–432 | Drilling.Common.Interface.EN_POWER_METER_COMMAND.Reset |
| Refresh | EnumMemberDeclaration | L433–433 | Drilling.Common.Interface.EN_POWER_METER_COMMAND.Refresh |
| Ok | EnumMemberDeclaration | L438–438 | Drilling.Common.Interface.EN_POWER_METER_ERROR.Ok |
| Error | EnumMemberDeclaration | L439–439 | Drilling.Common.Interface.EN_POWER_METER_ERROR.Error |
| Timeout | EnumMemberDeclaration | L440–440 | Drilling.Common.Interface.EN_POWER_METER_ERROR.Timeout |
| InvalidResponse | EnumMemberDeclaration | L441–441 | Drilling.Common.Interface.EN_POWER_METER_ERROR.InvalidResponse |
| NotSupported | EnumMemberDeclaration | L442–442 | Drilling.Common.Interface.EN_POWER_METER_ERROR.NotSupported |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `ResponsePollIntervalMs` · L17–17

[Drilling.Common/Interface/Serial/CPowerMeter.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Interface.CPowerMeter.ResponsePollIntervalMs |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CPowerMeter.cs:325:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 17 | variable-initializer | 변수의 초기값을 지정합니다: ResponsePollIntervalMs = 10 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `MaxResponseLength` · L18–18

[Drilling.Common/Interface/Serial/CPowerMeter.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L18-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Interface.CPowerMeter.MaxResponseLength |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CPowerMeter.cs:325:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 18 | variable-initializer | 변수의 초기값을 지정합니다: MaxResponseLength = 512 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `DiagnosticTailLength` · L19–19

[Drilling.Common/Interface/Serial/CPowerMeter.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Interface.CPowerMeter.DiagnosticTailLength |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CPowerMeter.cs:325:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 19 | variable-initializer | 변수의 초기값을 지정합니다: DiagnosticTailLength = 32 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `MaxReadAttempts` · L20–20

[Drilling.Common/Interface/Serial/CPowerMeter.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L20-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Interface.CPowerMeter.MaxReadAttempts |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CPowerMeter.cs:325:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 20 | variable-initializer | 변수의 초기값을 지정합니다: MaxReadAttempts = 3 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_responseRecoveryRequired` · L21–21

[Drilling.Common/Interface/Serial/CPowerMeter.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L21-L21)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CPowerMeter._responseRecoveryRequired |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CPowerMeter.cs:325:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CommandNewLine` · L22–28

[Drilling.Common/Interface/Serial/CPowerMeter.cs:22–28](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L22-L28)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CPowerMeter.CommandNewLine |
| 접근/수식자 | Protected / protected, override |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CPowerMeter.cs:325:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CommandNewLine` · L24–27

[Drilling.Common/Interface/Serial/CPowerMeter.cs:24–27](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L24-L27)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CPowerMeter.CommandNewLine.get |
| 접근/수식자 | Protected / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CPowerMeter.cs:325:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 26 | return | 호출자에게 값 또는 제어를 반환합니다: return "\r"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FormatCommand` · L30–33

[Drilling.Common/Interface/Serial/CPowerMeter.cs:30–33](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L30-L33)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CPowerMeter.FormatCommand(string) |
| 접근/수식자 | Protected / protected, override |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CPowerMeter.cs:325:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| function | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Serial/CPowerMeter.cs:55–55](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L55-L55) | FormatCommand | True |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 32 | function.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: function.Trim() |
| 32 | return | 호출자에게 값 또는 제어를 반환합니다: return function.Trim(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ConfigureSerialPort` · L35–38

[Drilling.Common/Interface/Serial/CPowerMeter.cs:35–38](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L35-L38)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CPowerMeter.ConfigureSerialPort(SerialPort) |
| 접근/수식자 | Protected / protected, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CPowerMeter.cs:325:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| serialPort | SerialPort | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 37 | assignment | 값을 대상에 대입합니다: serialPort.RtsEnable = true |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Execute` · L40–85

[Drilling.Common/Interface/Serial/CPowerMeter.cs:40–85](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L40-L85)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<string> Drilling.Common.Interface.CPowerMeter.Execute(string, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override, async |
| 반환/값 타입 | System.Threading.Tasks.Task<string> |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CPowerMeter.cs:325:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| function | string | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 42 | SerialLock.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 47 | Connect | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task Drilling.Common.Interface.CSerialComm.Connect(System.Threading.CancellationToken) · Drilling.Common/Interface/Serial/CSerialComm.cs:32 |
| 55 | FormatCommand | resolved · 동적 구현 선택 가능 | string Drilling.Common.Interface.CPowerMeter.FormatCommand(string) · Drilling.Common/Interface/Serial/CPowerMeter.cs:30 |
| 58 | ExecuteWithReceiveRetry | candidate | OverloadResolutionFailure |
| 60 | SerialPort.DiscardInBuffer | unresolved | None |
| 61 | SerialPort.Write | unresolved | None |
| 62 | IsNoResponseCommand | resolved | bool Drilling.Common.Interface.CPowerMeter.IsNoResponseCommand(string) · Drilling.Common/Interface/Serial/CPowerMeter.cs:259 |
| 63 | Task.Run | resolved | System.Threading.Tasks.Task<(string Response, string? Error)> System.Threading.Tasks.Task.Run<(string Response, string? Error)>(System.Func<(string Response, string? Error)>, System.Threading.CancellationToken) |
| 63 | ReadResponse | resolved | (string Response, string? Error) Drilling.Common.Interface.CPowerMeter.ReadResponse(System.Threading.CancellationToken) · Drilling.Common/Interface/Serial/CPowerMeter.cs:139 |
| 68 | Task.Delay | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Delay(int, System.Threading.CancellationToken) |
| 68 | Math.Max | resolved | int System.Math.Max(int, int) |
| 69 | SerialPort.DiscardInBuffer | unresolved | None |
| 75 | CloseSerialPort | resolved | void Drilling.Common.Interface.CSerialComm.CloseSerialPort() · Drilling.Common/Interface/Serial/CSerialComm.cs:363 |
| 77 | SetError | resolved | void Drilling.Common.Interface.CSerialComm.SetError(string) · Drilling.Common/Interface/Serial/CSerialComm.cs:199 |
| 77 | ex.GetType | resolved | System.Type System.Exception.GetType() |
| 83 | SerialLock.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 42 | await | 비동기 완료를 기다립니다: await SerialLock.WaitAsync(cancellationToken) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SerialLock.WaitAsync(cancellationToken) |
| 43 | try | 예외 처리 범위입니다: try |
| 45 | if | 조건에 따라 분기합니다: if (SerialPort is null &#124;&#124; !SerialPort.IsOpen) |
| 47 | await | 비동기 완료를 기다립니다: await Connect(cancellationToken) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Connect(cancellationToken) |
| 50 | if | 조건에 따라 분기합니다: if (SerialPort is null &#124;&#124; !SerialPort.IsOpen) |
| 52 | return | 호출자에게 값 또는 제어를 반환합니다: return ""; |
| 55 | assignment | 값을 대상에 대입합니다: LastSent = FormatCommand(function) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatCommand(function) |
| 56 | try | 예외 처리 범위입니다: try |
| 58 | await | 비동기 완료를 기다립니다: await ExecuteWithReceiveRetry(LastSent, async token => { SerialPort.DiscardInBuffer(); SerialPort.Write(LastSent + CommandNewLine); if (IsNoResponseCommand(LastSent)) return ("OK", null); return await Task.Run(() => ReadResponse(t |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteWithReceiveRetry(LastSent, async token => { SerialPort.DiscardInBuffer(); SerialPort.Write(LastSent + CommandNewLine); if (IsNoResponseCommand(LastSent)) return ("OK", null); return await Task.Run(() => ReadRespon… |
| 58 | return | 호출자에게 값 또는 제어를 반환합니다: return await ExecuteWithReceiveRetry(LastSent, async token => { SerialPort.DiscardInBuffer(); SerialPort.Write(LastSent + CommandNewLine); if (IsNoResponseCommand(LastSent)) return ("OK", null); return await Task.Run(() => ReadRes |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SerialPort.DiscardInBuffer() |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SerialPort.Write(LastSent + CommandNewLine) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsNoResponseCommand(LastSent) |
| 62 | if | 조건에 따라 분기합니다: if (IsNoResponseCommand(LastSent)) |
| 62 | return | 호출자에게 값 또는 제어를 반환합니다: return ("OK", null); |
| 63 | await | 비동기 완료를 기다립니다: await Task.Run(() => ReadResponse(token), token) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => ReadResponse(token), token) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadResponse(token) |
| 63 | return | 호출자에게 값 또는 제어를 반환합니다: return await Task.Run(() => ReadResponse(token), token); |
| 68 | await | 비동기 완료를 기다립니다: await Task.Delay(Math.Max(500, Option.TimeoutMs), token) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(Math.Max(500, Option.TimeoutMs), token) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(500, Option.TimeoutMs) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SerialPort.DiscardInBuffer() |
| 72 | catch | 지정 예외를 처리합니다: catch (Exception ex) when (ex is IOException or UnauthorizedAccessException or InvalidOperationException) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CloseSerialPort() |
| 76 | assignment | 값을 대상에 대입합니다: LastReceived = "" |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetError($"PowerMeter I/O failed on {Option.SerialPort} for {LastSent}: {ex.GetType().Name}: {ex.Message}") |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ex.GetType() |
| 78 | return | 호출자에게 값 또는 제어를 반환합니다: return ""; |
| 81 | finally | 종료 정리 구간입니다: finally |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SerialLock.Release() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Execute"]
 N0["L43 try"]
 M -->|포함| N0
 N1["L45 if"]
 N0 -->|포함| N1
 N2["L50 if"]
 N0 -->|포함| N2
 N3["L56 try"]
 N0 -->|포함| N3
 N4["L62 if"]
 N3 -->|포함| N4
 N5["L72 catch"]
 N3 -->|포함| N5
 N6["L81 finally"]
 N0 -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteWithReceiveRetry` · L87–137

[Drilling.Common/Interface/Serial/CPowerMeter.cs:87–137](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L87-L137)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<string> Drilling.Common.Interface.CPowerMeter.ExecuteWithReceiveRetry(string, System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task<(string Response, string? Error)>>, System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task>, System.Threading.CancellationToken) |
| 접근/수식자 | Internal / internal, async |
| 반환/값 타입 | System.Threading.Tasks.Task<string> |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CPowerMeter.cs:325:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | string | None | False /  |
| exchange | System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task<(string Response, string? Error)>> | None | False /  |
| recover | System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task> | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 92 | command.Trim().ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 92 | command.Trim | resolved | string string.Trim() |
| 98 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 104 | recover | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task>.Invoke(System.Threading.CancellationToken) |
| 107 | exchange | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<(string Response, string? Error)> System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task<(string Response, string? Error)>>.Invoke(System.Threading.CancellationToken) |
| 115 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 119 | SetState | resolved | void Drilling.Common.Interface.CCommBase.SetState(Drilling.Common.Interface.EN_COMM_STATE) · Drilling.Common/Interface/CComm.cs:114 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.Trim().ToLowerInvariant() |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.Trim() |
| 92 | conditional-expression | 조건에 따라 결과식을 선택합니다: command.Trim().ToLowerInvariant() is "pw?" or "*ind" or "msn?" or "wv?" or "pos" ? MaxReadAttempts : 1 |
| 92 | local-declaration | 지역 변수를 선언합니다: var attempts = command.Trim().ToLowerInvariant() is "pw?" or "*ind" or "msn?" or "wv?" or "pos" ? MaxReadAttempts : 1; |
| 92 | variable-initializer | 변수의 초기값을 지정합니다: attempts = command.Trim().ToLowerInvariant() is "pw?" or "*ind" or "msn?" or "wv?" or "pos" ? MaxReadAttempts : 1 |
| 94 | try | 예외 처리 범위입니다: try |
| 96 | variable-initializer | 변수의 초기값을 지정합니다: attempt = 1 |
| 96 | for | 초기화·조건·증감이 있는 반복입니다: for (var attempt = 1; attempt <= attempts; attempt++) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 99 | local-declaration | 지역 변수를 선언합니다: (string Response, string? Error) frame; |
| 100 | try | 예외 처리 범위입니다: try |
| 102 | if | 조건에 따라 분기합니다: if (_responseRecoveryRequired) |
| 104 | await | 비동기 완료를 기다립니다: await recover(token) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: recover(token) |
| 105 | assignment | 값을 대상에 대입합니다: _responseRecoveryRequired = false |
| 107 | assignment | 값을 대상에 대입합니다: frame = await exchange(token) |
| 107 | await | 비동기 완료를 기다립니다: await exchange(token) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: exchange(token) |
| 109 | catch | 지정 예외를 처리합니다: catch (TimeoutException error) |
| 112 | assignment | 값을 대상에 대입합니다: frame = ("", error.Message) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(frame.Response) |
| 115 | if | 조건에 따라 분기합니다: if (frame.Error is null && !string.IsNullOrWhiteSpace(frame.Response)) |
| 117 | assignment | 값을 대상에 대입합니다: LastReceived = frame.Response |
| 118 | assignment | 값을 대상에 대입합니다: LastError = "" |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetState(EN_COMM_STATE.Online) |
| 120 | return | 호출자에게 값 또는 제어를 반환합니다: return LastReceived; |
| 123 | assignment | 값을 대상에 대입합니다: _responseRecoveryRequired = true |
| 124 | assignment | 값을 대상에 대입합니다: LastReceived = "" |
| 126 | assignment | 값을 대상에 대입합니다: LastError = $"PowerMeter RX failed on {Option.SerialPort} for {command} (attempt {attempt}/{attempts}): {frame.Error ?? "Empty reply"}" |
| 128 | return | 호출자에게 값 또는 제어를 반환합니다: return ""; |
| 130 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) when (token.IsCancellationRequested) |
| 132 | assignment | 값을 대상에 대입합니다: _responseRecoveryRequired = true |
| 133 | assignment | 값을 대상에 대입합니다: LastReceived = "" |
| 134 | assignment | 값을 대상에 대입합니다: LastError = "PowerMeter command canceled." |
| 135 | throw | 예외를 발생/전달합니다: throw; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteWithReceiveRetry"]
 N0["L94 try"]
 M -->|포함| N0
 N1["L96 for"]
 N0 -->|포함| N1
 N2["L100 try"]
 N1 -->|포함| N2
 N3["L102 if"]
 N2 -->|포함| N3
 N4["L109 catch"]
 N2 -->|포함| N4
 N5["L115 if"]
 N1 -->|포함| N5
 N6["L130 catch"]
 N0 -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadResponse` · L139–165

[Drilling.Common/Interface/Serial/CPowerMeter.cs:139–165](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L139-L165)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (string Response, string? Error) Drilling.Common.Interface.CPowerMeter.ReadResponse(System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | (string Response, string? Error) |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CPowerMeter.cs:325:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Serial/CPowerMeter.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L63-L63) | ReadResponse | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 141 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 142 | Math.Max | candidate | OverloadResolutionFailure |
| 164 | ReadResponseFrame | resolved | (string Response, string? Error) Drilling.Common.Interface.CPowerMeter.ReadResponseFrame(System.Func<int>) · Drilling.Common/Interface/Serial/CPowerMeter.cs:167 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Serial port is not open.") |
| 141 | local-declaration | 지역 변수를 선언합니다: var port = SerialPort ?? throw new InvalidOperationException("Serial port is not open."); |
| 141 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Serial port is not open.") |
| 141 | variable-initializer | 변수의 초기값을 지정합니다: port = SerialPort ?? throw new InvalidOperationException("Serial port is not open.") |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(500, port.ReadTimeout) |
| 142 | local-declaration | 지역 변수를 선언합니다: var deadline = Environment.TickCount64 + Math.Max(500, port.ReadTimeout); |
| 142 | variable-initializer | 변수의 초기값을 지정합니다: deadline = Environment.TickCount64 + Math.Max(500, port.ReadTimeout) |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadResponseFrame(ReadNextByte) |
| 164 | return | 호출자에게 값 또는 제어를 반환합니다: return ReadResponseFrame(ReadNextByte); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ReadNextByte` · L143–162

[Drilling.Common/Interface/Serial/CPowerMeter.cs:143–162](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L143-L162)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int ReadNextByte() |
| 접근/수식자 | Private /  |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CPowerMeter.cs:325:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 147 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 150 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 155 | port.ReadByte | unresolved | None |
| 158 | Thread.Sleep | resolved | void System.Threading.Thread.Sleep(int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 145 | while | 조건을 먼저 확인하며 반복합니다: while (Environment.TickCount64 < deadline) |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 148 | if | 조건에 따라 분기합니다: if (!port.IsOpen) |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Serial port is closed.") |
| 150 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Serial port is closed."); |
| 153 | if | 조건에 따라 분기합니다: if (port.BytesToRead > 0) |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: port.ReadByte() |
| 155 | return | 호출자에게 값 또는 제어를 반환합니다: return port.ReadByte(); |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Thread.Sleep(ResponsePollIntervalMs) |
| 161 | return | 호출자에게 값 또는 제어를 반환합니다: return -1; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadNextByte"]
 N0["L145 while"]
 M -->|포함| N0
 N1["L148 if"]
 N0 -->|포함| N1
 N2["L153 if"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadResponseFrame` · L167–257

[Drilling.Common/Interface/Serial/CPowerMeter.cs:167–257](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L167-L257)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (string Response, string? Error) Drilling.Common.Interface.CPowerMeter.ReadResponseFrame(System.Func<int>) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | (string Response, string? Error) |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CPowerMeter.cs:325:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| readNextByte | System.Func<int> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Serial/CPowerMeter.cs:164–164](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L164-L164) | ReadResponseFrame | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 169 | new StringBuilder | resolved | System.Text.StringBuilder.StringBuilder() |
| 188 | readNextByte | resolved · 동적 구현 선택 가능 | int System.Func<int>.Invoke() |
| 191 | Fail | resolved | (string Response, string Error) Fail(string) · Drilling.Common/Interface/Serial/CPowerMeter.cs:176 |
| 212 | Fail | resolved | (string Response, string Error) Fail(string) · Drilling.Common/Interface/Serial/CPowerMeter.cs:176 |
| 220 | Fail | resolved | (string Response, string Error) Fail(string) · Drilling.Common/Interface/Serial/CPowerMeter.cs:176 |
| 224 | Fail | resolved | (string Response, string Error) Fail(string) · Drilling.Common/Interface/Serial/CPowerMeter.cs:176 |
| 238 | Fail | resolved | (string Response, string Error) Fail(string) · Drilling.Common/Interface/Serial/CPowerMeter.cs:176 |
| 239 | response.ToString().Trim | resolved | string string.Trim() |
| 239 | response.ToString | resolved · 동적 구현 선택 가능 | string System.Text.StringBuilder.ToString() |
| 251 | Fail | resolved | (string Response, string Error) Fail(string) · Drilling.Common/Interface/Serial/CPowerMeter.cs:176 |
| 253 | Fail | resolved | (string Response, string Error) Fail(string) · Drilling.Common/Interface/Serial/CPowerMeter.cs:176 |
| 255 | response.Append | resolved | System.Text.StringBuilder System.Text.StringBuilder.Append(char) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StringBuilder() |
| 169 | local-declaration | 지역 변수를 선언합니다: var response = new StringBuilder(); |
| 169 | variable-initializer | 변수의 초기값을 지정합니다: response = new StringBuilder() |
| 170 | local-declaration | 지역 변수를 선언합니다: var rxTail = new byte[DiagnosticTailLength]; |
| 170 | variable-initializer | 변수의 초기값을 지정합니다: rxTail = new byte[DiagnosticTailLength] |
| 171 | local-declaration | 지역 변수를 선언합니다: var rxCount = 0; |
| 171 | variable-initializer | 변수의 초기값을 지정합니다: rxCount = 0 |
| 172 | local-declaration | 지역 변수를 선언합니다: var streamLength = 0; |
| 172 | variable-initializer | 변수의 초기값을 지정합니다: streamLength = 0 |
| 173 | local-declaration | 지역 변수를 선언합니다: var streamSawCr = false; |
| 173 | variable-initializer | 변수의 초기값을 지정합니다: streamSawCr = false |
| 174 | local-declaration | 지역 변수를 선언합니다: var skippedStreamFrames = 0; |
| 174 | variable-initializer | 변수의 초기값을 지정합니다: skippedStreamFrames = 0 |
| 186 | while | 조건을 먼저 확인하며 반복합니다: while (true) |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: readNextByte() |
| 188 | local-declaration | 지역 변수를 선언합니다: var value = readNextByte(); |
| 188 | variable-initializer | 변수의 초기값을 지정합니다: value = readNextByte() |
| 189 | if | 조건에 따라 분기합니다: if (value < 0) |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fail(response.Length == 0 ? "Timeout waiting for reply" : "Timeout before reply CR") |
| 191 | conditional-expression | 조건에 따라 결과식을 선택합니다: response.Length == 0 ? "Timeout waiting for reply" : "Timeout before reply CR" |
| 191 | return | 호출자에게 값 또는 제어를 반환합니다: return Fail(response.Length == 0 ? "Timeout waiting for reply" : "Timeout before reply CR"); |
| 194 | assignment | 값을 대상에 대입합니다: rxTail[rxCount++ % rxTail.Length] = (byte)value |
| 197 | if | 조건에 따라 분기합니다: if ((value & 0x80) != 0) |
| 199 | local-declaration | 지역 변수를 선언합니다: var payload = value & 0x7F; |
| 199 | variable-initializer | 변수의 초기값을 지정합니다: payload = value & 0x7F |
| 200 | if | 조건에 따라 분기합니다: if (payload == '\n' && streamSawCr) |
| 202 | assignment | 값을 대상에 대입합니다: streamSawCr = false |
| 203 | assignment | 값을 대상에 대입합니다: streamLength = 0 |
| 206 | else | 앞 조건이 거짓인 경로입니다: else |
| 206 | if | 조건에 따라 분기합니다: if (payload == '\n' && streamLength == 0 && response.Length == 0) |
| 210 | else | 앞 조건이 거짓인 경로입니다: else |
| 210 | if | 조건에 따라 분기합니다: if (streamSawCr) |
| 212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fail($"Expected tagged LF after tagged CR, got 0x{value:X2}") |
| 212 | return | 호출자에게 값 또는 제어를 반환합니다: return Fail($"Expected tagged LF after tagged CR, got 0x{value:X2}"); |
| 214 | else | 앞 조건이 거짓인 경로입니다: else |
| 214 | if | 조건에 따라 분기합니다: if (payload == '\r') |
| 216 | assignment | 값을 대상에 대입합니다: streamSawCr = true |
| 218 | else | 앞 조건이 거짓인 경로입니다: else |
| 218 | if | 조건에 따라 분기합니다: if (payload is < ' ' or > '~') |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fail($"Invalid tagged stream byte 0x{value:X2}") |
| 220 | return | 호출자에게 값 또는 제어를 반환합니다: return Fail($"Invalid tagged stream byte 0x{value:X2}"); |
| 222 | else | 앞 조건이 거짓인 경로입니다: else |
| 222 | if | 조건에 따라 분기합니다: if (streamLength >= MaxResponseLength) |
| 224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fail($"Tagged stream exceeds {MaxResponseLength} bytes") |
| 224 | return | 호출자에게 값 또는 제어를 반환합니다: return Fail($"Tagged stream exceeds {MaxResponseLength} bytes"); |
| 226 | else | 앞 조건이 거짓인 경로입니다: else |
| 230 | continue | 다음 반복으로 진행합니다: continue; |
| 233 | if | 조건에 따라 분기합니다: if (value == '\r') |
| 235 | if | 조건에 따라 분기합니다: if (response.Length > 0) |
| 237 | if | 조건에 따라 분기합니다: if (streamSawCr &#124;&#124; streamLength > 0) |
| 238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fail("Incomplete tagged stream at reply CR") |
| 238 | return | 호출자에게 값 또는 제어를 반환합니다: return Fail("Incomplete tagged stream at reply CR"); |
| 239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: response.ToString().Trim() |
| 239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: response.ToString() |
| 239 | return | 호출자에게 값 또는 제어를 반환합니다: return (response.ToString().Trim(), null); |
| 242 | continue | 다음 반복으로 진행합니다: continue; |
| 245 | if | 조건에 따라 분기합니다: if (value == '\n' && response.Length == 0) |
| 247 | continue | 다음 반복으로 진행합니다: continue; |
| 250 | if | 조건에 따라 분기합니다: if (value is < ' ' or > '~') |
| 251 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fail($"Invalid ASCII reply byte 0x{value:X2}") |
| 251 | return | 호출자에게 값 또는 제어를 반환합니다: return Fail($"Invalid ASCII reply byte 0x{value:X2}"); |
| 252 | if | 조건에 따라 분기합니다: if (response.Length >= MaxResponseLength) |
| 253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fail($"Reply exceeds {MaxResponseLength} bytes") |
| 253 | return | 호출자에게 값 또는 제어를 반환합니다: return Fail($"Reply exceeds {MaxResponseLength} bytes"); |
| 255 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: response.Append((char)value) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadResponseFrame"]
 N0["L186 while"]
 M -->|포함| N0
 N1["L189 if"]
 N0 -->|포함| N1
 N2["L197 if"]
 N0 -->|포함| N2
 N3["L200 if"]
 N2 -->|포함| N3
 N4["L206 else"]
 N3 -->|포함| N4
 N5["L206 if"]
 N3 -->|포함| N5
 N6["L210 else"]
 N4 -->|포함| N6
 N7["L210 if"]
 N4 -->|포함| N7
 N8["L214 else"]
 N6 -->|포함| N8
 N9["L214 if"]
 N6 -->|포함| N9
 N10["L218 else"]
 N8 -->|포함| N10
 N11["L218 if"]
 N8 -->|포함| N11
 N12["L222 else"]
 N10 -->|포함| N12
 N13["L222 if"]
 N10 -->|포함| N13
 N14["L226 else"]
 N12 -->|포함| N14
 N15["L233 if"]
 N0 -->|포함| N15
 N16["L235 if"]
 N15 -->|포함| N16
 N17["L237 if"]
 N16 -->|포함| N17
 N18["L245 if"]
 N0 -->|포함| N18
 N19["L250 if"]
 N0 -->|포함| N19
 N20["L252 if"]
 N0 -->|포함| N20
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Fail` · L176–184

[Drilling.Common/Interface/Serial/CPowerMeter.cs:176–184](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L176-L184)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (string Response, string Error) Fail(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | (string Response, string Error) |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CPowerMeter.cs:325:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| reason | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Serial/CPowerMeter.cs:191–191](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L191-L191) | Fail | False |
| [Drilling.Common/Interface/Serial/CPowerMeter.cs:212–212](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L212-L212) | Fail | False |
| [Drilling.Common/Interface/Serial/CPowerMeter.cs:220–220](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L220-L220) | Fail | False |
| [Drilling.Common/Interface/Serial/CPowerMeter.cs:224–224](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L224-L224) | Fail | False |
| [Drilling.Common/Interface/Serial/CPowerMeter.cs:238–238](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L238-L238) | Fail | False |
| [Drilling.Common/Interface/Serial/CPowerMeter.cs:251–251](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L251-L251) | Fail | False |
| [Drilling.Common/Interface/Serial/CPowerMeter.cs:253–253](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L253-L253) | Fail | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 178 | Math.Min | resolved | int System.Math.Min(int, int) |
| 183 | Convert.ToHexString | resolved | string System.Convert.ToHexString(System.ReadOnlySpan<byte>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(rxCount, rxTail.Length) |
| 178 | local-declaration | 지역 변수를 선언합니다: var length = Math.Min(rxCount, rxTail.Length); |
| 178 | variable-initializer | 변수의 초기값을 지정합니다: length = Math.Min(rxCount, rxTail.Length) |
| 179 | local-declaration | 지역 변수를 선언합니다: Span<byte> tail = stackalloc byte[length]; |
| 179 | variable-initializer | 변수의 초기값을 지정합니다: tail = stackalloc byte[length] |
| 180 | variable-initializer | 변수의 초기값을 지정합니다: i = 0 |
| 180 | for | 초기화·조건·증감이 있는 반복입니다: for (var i = 0; i < length; i++) |
| 181 | assignment | 값을 대상에 대입합니다: tail[i] = rxTail[(rxCount - length + i) % rxTail.Length] |
| 182 | return | 호출자에게 값 또는 제어를 반환합니다: return ("", $"{reason}; ReplyBytes={response.Length}; RxBytes={rxCount}; SkippedStreamFrames={skippedStreamFrames}; " + $"PendingStreamBytes={streamLength}; StreamCR={streamSawCr}; RxTailHex={Convert.ToHexString(tail)}"); |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(tail) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Fail"]
 N0["L180 for"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsNoResponseCommand` · L259–262

[Drilling.Common/Interface/Serial/CPowerMeter.cs:259–262](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L259-L262)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CPowerMeter.IsNoResponseCommand(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CPowerMeter.cs:325:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Serial/CPowerMeter.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L62-L62) | IsNoResponseCommand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 261 | command.Trim().ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 261 | command.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 261 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.Trim().ToLowerInvariant() |
| 261 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.Trim() |
| 261 | return | 호출자에게 값 또는 제어를 반환합니다: return command.Trim().ToLowerInvariant()is "*rst" or "dst" or "dsp"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Build` · L264–279

[Drilling.Common/Interface/Serial/CPowerMeter.cs:264–279](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L264-L279)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CPowerMeter.Build(Drilling.Common.Interface.EN_POWER_METER_COMMAND, double) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CPowerMeter.cs:325:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | Drilling.Common.Interface.EN_POWER_METER_COMMAND | None | False /  |
| parameter | double | None | True / 0 |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CInterfaceManager.cs:1496–1496](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/CInterfaceManager.cs#L1496-L1496) | CPowerMeter.Build | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 272 | ToMeter(parameter).ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 272 | ToMeter | resolved | double Drilling.Common.Interface.CPowerMeter.ToMeter(double) · Drilling.Common/Interface/Serial/CPowerMeter.cs:394 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 266 | return | 호출자에게 값 또는 제어를 반환합니다: return command switch { EN_POWER_METER_COMMAND.ReadPower => "pw?", EN_POWER_METER_COMMAND.QueryHardwareDescription => "*ind", EN_POWER_METER_COMMAND.QuerySerialNumber => "msn?", EN_POWER_METER_COMMAND.QueryWaveLength => "wv?", EN_ |
| 266 | switch-expression | 값별 결과식을 선택합니다: command switch { EN_POWER_METER_COMMAND.ReadPower => "pw?", EN_POWER_METER_COMMAND.QueryHardwareDescription => "*ind", EN_POWER_METER_COMMAND.QuerySerialNumber => "msn?", EN_POWER_METER_COMMAND.QueryWaveLength => "wv?", EN_POWER_M |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToMeter(parameter).ToString("F8", CultureInfo.InvariantCulture) |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToMeter(parameter) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Build"]
 N0["L266 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsSuccessResponse` · L281–284

[Drilling.Common/Interface/Serial/CPowerMeter.cs:281–284](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L281-L284)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CPowerMeter.IsSuccessResponse(string) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CPowerMeter.cs:325:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| response | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Serial/CPowerMeter.cs:294–294](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L294-L294) | IsSuccessResponse | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 283 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 283 | response.Trim().StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 283 | response.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 283 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(response) |
| 283 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: response.Trim().StartsWith("ERR", StringComparison.OrdinalIgnoreCase) |
| 283 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: response.Trim() |
| 283 | return | 호출자에게 값 또는 제어를 반환합니다: return !string.IsNullOrWhiteSpace(response) && !response.Trim().StartsWith("ERR", StringComparison.OrdinalIgnoreCase); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Apply` · L286–334

[Drilling.Common/Interface/Serial/CPowerMeter.cs:286–334](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L286-L334)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Managers.ST_POWER_METER_STATUS Drilling.Common.Interface.CPowerMeter.Apply(Drilling.Common.Interface.EN_POWER_METER_COMMAND, double, string, Drilling.Common.Managers.ST_POWER_METER_STATUS, bool, double?) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.Common.Managers.ST_POWER_METER_STATUS |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CPowerMeter.cs:325:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | Drilling.Common.Interface.EN_POWER_METER_COMMAND | None | False /  |
| parameter | double | None | False /  |
| response | string | None | False /  |
| current | Drilling.Common.Managers.ST_POWER_METER_STATUS | None | False /  |
| simulation | bool | None | False /  |
| simulationPower | double? | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CInterfaceManager.cs:1511–1511](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/CInterfaceManager.cs#L1511-L1511) | CPowerMeter.Apply | False |
| [Drilling.Common/Interface/CInterfaceManager.cs:1530–1530](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/CInterfaceManager.cs#L1530-L1530) | CPowerMeter.Apply | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 288 | CreateSimulationResponse | resolved | string Drilling.Common.Interface.CPowerMeter.CreateSimulationResponse(Drilling.Common.Interface.EN_POWER_METER_COMMAND, double, Drilling.Common.Managers.ST_POWER_METER_STATUS, double?) · Drilling.Common/Interface/Serial/CPowerMeter.cs:373 |
| 288 | response.Trim | resolved | string string.Trim() |
| 291 | command.ToString().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 291 | command.ToString | resolved · 동적 구현 선택 가능 | string System.Enum.ToString() |
| 294 | IsSuccessResponse | resolved | bool Drilling.Common.Interface.CPowerMeter.IsSuccessResponse(string) · Drilling.Common/Interface/Serial/CPowerMeter.cs:281 |
| 301 | TryReadPower | resolved | bool Drilling.Common.Interface.CPowerMeter.TryReadPower(string, out double) · Drilling.Common/Interface/Serial/CPowerMeter.cs:399 |
| 301 | ApplyPowerValue | resolved | Drilling.Common.Managers.ST_POWER_METER_STATUS Drilling.Common.Interface.CPowerMeter.ApplyPowerValue(Drilling.Common.Managers.ST_POWER_METER_STATUS, double) · Drilling.Common/Interface/Serial/CPowerMeter.cs:336 |
| 302 | IsIdentityReply | resolved | bool Drilling.Common.Interface.CPowerMeter.IsIdentityReply(string) · Drilling.Common/Interface/Serial/CPowerMeter.cs:354 |
| 302 | char.IsAsciiLetter | resolved | bool char.IsAsciiLetter(char) |
| 305 | IsIdentityReply | resolved | bool Drilling.Common.Interface.CPowerMeter.IsIdentityReply(string) · Drilling.Common/Interface/Serial/CPowerMeter.cs:354 |
| 305 | value.Any | resolved | bool System.Collections.Generic.IEnumerable<char>.Any<char>(System.Func<char, bool>) |
| 306 | value.All | resolved | bool System.Collections.Generic.IEnumerable<char>.All<char>(System.Func<char, bool>) |
| 306 | char.IsAsciiLetterOrDigit | resolved | bool char.IsAsciiLetterOrDigit(char) |
| 311 | ReadWaveLengthNm | resolved | double Drilling.Common.Interface.CPowerMeter.ReadWaveLengthNm(string) · Drilling.Common/Interface/Serial/CPowerMeter.cs:388 |
| 317 | ApplyBeamPosition | resolved | Drilling.Common.Managers.ST_POWER_METER_STATUS Drilling.Common.Interface.CPowerMeter.ApplyBeamPosition(Drilling.Common.Managers.ST_POWER_METER_STATUS, string) · Drilling.Common/Interface/Serial/CPowerMeter.cs:358 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 288 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateSimulationResponse(command, parameter, current, simulationPower) |
| 288 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: response.Trim() |
| 288 | conditional-expression | 조건에 따라 결과식을 선택합니다: simulation ? CreateSimulationResponse(command, parameter, current, simulationPower) : response.Trim() |
| 288 | local-declaration | 지역 변수를 선언합니다: var value = simulation ? CreateSimulationResponse(command, parameter, current, simulationPower) : response.Trim(); |
| 288 | variable-initializer | 변수의 초기값을 지정합니다: value = simulation ? CreateSimulationResponse(command, parameter, current, simulationPower) : response.Trim() |
| 289 | local-declaration | 지역 변수를 선언합니다: var ok = current with { LastCommand = command.ToString().ToUpperInvariant(), LastError = EN_POWER_METER_ERROR.Ok }; |
| 289 | variable-initializer | 변수의 초기값을 지정합니다: ok = current with { LastCommand = command.ToString().ToUpperInvariant(), LastError = EN_POWER_METER_ERROR.Ok } |
| 291 | assignment | 값을 대상에 대입합니다: LastCommand = command.ToString().ToUpperInvariant() |
| 291 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.ToString().ToUpperInvariant() |
| 291 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.ToString() |
| 292 | assignment | 값을 대상에 대입합니다: LastError = EN_POWER_METER_ERROR.Ok |
| 294 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsSuccessResponse(value) |
| 294 | if | 조건에 따라 분기합니다: if (!IsSuccessResponse(value)) |
| 296 | assignment | 값을 대상에 대입합니다: LastError = EN_POWER_METER_ERROR.InvalidResponse |
| 296 | return | 호출자에게 값 또는 제어를 반환합니다: return ok with { LastError = EN_POWER_METER_ERROR.InvalidResponse }; |
| 299 | return | 호출자에게 값 또는 제어를 반환합니다: return command switch { EN_POWER_METER_COMMAND.ReadPower => TryReadPower(value, out var power) ? ApplyPowerValue(ok, power) : ok with { LastError = EN_POWER_METER_ERROR.InvalidResponse }, EN_POWER_METER_COMMAND.QueryHardwareDescri |
| 299 | switch-expression | 값별 결과식을 선택합니다: command switch { EN_POWER_METER_COMMAND.ReadPower => TryReadPower(value, out var power) ? ApplyPowerValue(ok, power) : ok with { LastError = EN_POWER_METER_ERROR.InvalidResponse }, EN_POWER_METER_COMMAND.QueryHardwareDescription = |
| 301 | assignment | 값을 대상에 대입합니다: LastError = EN_POWER_METER_ERROR.InvalidResponse |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryReadPower(value, out var power) |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ApplyPowerValue(ok, power) |
| 301 | conditional-expression | 조건에 따라 결과식을 선택합니다: TryReadPower(value, out var power) ? ApplyPowerValue(ok, power) : ok with { LastError = EN_POWER_METER_ERROR.InvalidResponse } |
| 302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsIdentityReply(value) |
| 302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: char.IsAsciiLetter(value[0]) |
| 302 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsIdentityReply(value) && char.IsAsciiLetter(value[0]) ? ok with { ModelName = value } : ok with { LastError = EN_POWER_METER_ERROR.InvalidResponse } |
| 303 | assignment | 값을 대상에 대입합니다: ModelName = value |
| 304 | assignment | 값을 대상에 대입합니다: LastError = EN_POWER_METER_ERROR.InvalidResponse |
| 305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsIdentityReply(value) |
| 305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Any(char.IsAsciiLetterOrDigit) |
| 305 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsIdentityReply(value) && value.Any(char.IsAsciiLetterOrDigit) && value.All(c => char.IsAsciiLetterOrDigit(c) &#124;&#124; c is '-' or '_' or '.' or '/') ? ok with { SerialNumber = value } : ok with { LastError = EN_POWER_METER_ERROR.Invali |
| 306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.All(c => char.IsAsciiLetterOrDigit(c) &#124;&#124; c is '-' or '_' or '.' or '/') |
| 306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: char.IsAsciiLetterOrDigit(c) |
| 307 | assignment | 값을 대상에 대입합니다: SerialNumber = value |
| 308 | assignment | 값을 대상에 대입합니다: LastError = EN_POWER_METER_ERROR.InvalidResponse |
| 311 | assignment | 값을 대상에 대입합니다: WaveLengthNm = ReadWaveLengthNm(value) |
| 311 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadWaveLengthNm(value) |
| 315 | assignment | 값을 대상에 대입합니다: WaveLengthNm = parameter |
| 317 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ApplyBeamPosition(ok, value) |
| 320 | assignment | 값을 대상에 대입합니다: IsMeasuring = true |
| 324 | assignment | 값을 대상에 대입합니다: IsMeasuring = false |
| 328 | assignment | 값을 대상에 대입합니다: Unit = ok.Unit |
| 329 | assignment | 값을 대상에 대입합니다: MeasuredAt = DateTimeOffset.Now |
| 330 | assignment | 값을 대상에 대입합니다: LastCommand = "RESET" |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Apply"]
 N0["L294 if"]
 M -->|포함| N0
 N1["L299 switch-expression"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ApplyPowerValue` · L336–352

[Drilling.Common/Interface/Serial/CPowerMeter.cs:336–352](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L336-L352)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Managers.ST_POWER_METER_STATUS Drilling.Common.Interface.CPowerMeter.ApplyPowerValue(Drilling.Common.Managers.ST_POWER_METER_STATUS, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.Common.Managers.ST_POWER_METER_STATUS |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CPowerMeter.cs:325:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| current | Drilling.Common.Managers.ST_POWER_METER_STATUS | None | False /  |
| power | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Serial/CPowerMeter.cs:301–301](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L301-L301) | ApplyPowerValue | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 340 | Math.Min | resolved | double System.Math.Min(double, double) |
| 341 | Math.Max | resolved | double System.Math.Max(double, double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 338 | local-declaration | 지역 변수를 선언합니다: var sampleCount = current.SampleCount + 1; |
| 338 | variable-initializer | 변수의 초기값을 지정합니다: sampleCount = current.SampleCount + 1 |
| 339 | conditional-expression | 조건에 따라 결과식을 선택합니다: current.SampleCount <= 0 ? power : ((current.AveragePower * current.SampleCount) + power) / sampleCount |
| 339 | local-declaration | 지역 변수를 선언합니다: var average = current.SampleCount <= 0 ? power : ((current.AveragePower * current.SampleCount) + power) / sampleCount; |
| 339 | variable-initializer | 변수의 초기값을 지정합니다: average = current.SampleCount <= 0 ? power : ((current.AveragePower * current.SampleCount) + power) / sampleCount |
| 340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(current.MinPower, power) |
| 340 | conditional-expression | 조건에 따라 결과식을 선택합니다: current.SampleCount <= 0 ? power : Math.Min(current.MinPower, power) |
| 340 | local-declaration | 지역 변수를 선언합니다: var min = current.SampleCount <= 0 ? power : Math.Min(current.MinPower, power); |
| 340 | variable-initializer | 변수의 초기값을 지정합니다: min = current.SampleCount <= 0 ? power : Math.Min(current.MinPower, power) |
| 341 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(current.MaxPower, power) |
| 341 | conditional-expression | 조건에 따라 결과식을 선택합니다: current.SampleCount <= 0 ? power : Math.Max(current.MaxPower, power) |
| 341 | local-declaration | 지역 변수를 선언합니다: var max = current.SampleCount <= 0 ? power : Math.Max(current.MaxPower, power); |
| 341 | variable-initializer | 변수의 초기값을 지정합니다: max = current.SampleCount <= 0 ? power : Math.Max(current.MaxPower, power) |
| 342 | return | 호출자에게 값 또는 제어를 반환합니다: return current with { MeasuredPower = power, AveragePower = average, MinPower = min, MaxPower = max, SampleCount = sampleCount, MeasuredAt = DateTimeOffset.Now, Unit = "W" }; |
| 344 | assignment | 값을 대상에 대입합니다: MeasuredPower = power |
| 345 | assignment | 값을 대상에 대입합니다: AveragePower = average |
| 346 | assignment | 값을 대상에 대입합니다: MinPower = min |
| 347 | assignment | 값을 대상에 대입합니다: MaxPower = max |
| 348 | assignment | 값을 대상에 대입합니다: SampleCount = sampleCount |
| 349 | assignment | 값을 대상에 대입합니다: MeasuredAt = DateTimeOffset.Now |
| 350 | assignment | 값을 대상에 대입합니다: Unit = "W" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsIdentityReply` · L354–356

[Drilling.Common/Interface/Serial/CPowerMeter.cs:354–356](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L354-L356)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CPowerMeter.IsIdentityReply(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CPowerMeter.cs:325:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Serial/CPowerMeter.cs:302–302](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L302-L302) | IsIdentityReply | False |
| [Drilling.Common/Interface/Serial/CPowerMeter.cs:305–305](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L305-L305) | IsIdentityReply | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 355 | value.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 356 | value.All | resolved | bool System.Collections.Generic.IEnumerable<char>.All<char>(System.Func<char, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Equals("OK", StringComparison.OrdinalIgnoreCase) |
| 356 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.All(c => c is >= ' ' and <= '~' and not '?') |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ApplyBeamPosition` · L358–371

[Drilling.Common/Interface/Serial/CPowerMeter.cs:358–371](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L358-L371)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Managers.ST_POWER_METER_STATUS Drilling.Common.Interface.CPowerMeter.ApplyBeamPosition(Drilling.Common.Managers.ST_POWER_METER_STATUS, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.Common.Managers.ST_POWER_METER_STATUS |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CPowerMeter.cs:325:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| current | Drilling.Common.Managers.ST_POWER_METER_STATUS | None | False /  |
| value | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Serial/CPowerMeter.cs:317–317](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L317-L317) | ApplyBeamPosition | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 360 | value.Split | resolved | string[] string.Split(char[]?, System.StringSplitOptions) |
| 368 | ReadDouble | resolved | double Drilling.Common.Interface.CPowerMeter.ReadDouble(string) · Drilling.Common/Interface/Serial/CPowerMeter.cs:404 |
| 369 | ReadDouble | resolved | double Drilling.Common.Interface.CPowerMeter.ReadDouble(string) · Drilling.Common/Interface/Serial/CPowerMeter.cs:404 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 360 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Split([',', ';', ' '], StringSplitOptions.RemoveEmptyEntries &#124; StringSplitOptions.TrimEntries) |
| 360 | local-declaration | 지역 변수를 선언합니다: var parts = value.Split([',', ';', ' '], StringSplitOptions.RemoveEmptyEntries &#124; StringSplitOptions.TrimEntries); |
| 360 | variable-initializer | 변수의 초기값을 지정합니다: parts = value.Split([',', ';', ' '], StringSplitOptions.RemoveEmptyEntries &#124; StringSplitOptions.TrimEntries) |
| 361 | if | 조건에 따라 분기합니다: if (parts.Length < 2) |
| 363 | return | 호출자에게 값 또는 제어를 반환합니다: return current; |
| 366 | return | 호출자에게 값 또는 제어를 반환합니다: return current with { BeamPositionX = ReadDouble(parts[0]), BeamPositionY = ReadDouble(parts[1]) }; |
| 368 | assignment | 값을 대상에 대입합니다: BeamPositionX = ReadDouble(parts[0]) |
| 368 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(parts[0]) |
| 369 | assignment | 값을 대상에 대입합니다: BeamPositionY = ReadDouble(parts[1]) |
| 369 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(parts[1]) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ApplyBeamPosition"]
 N0["L361 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateSimulationResponse` · L373–386

[Drilling.Common/Interface/Serial/CPowerMeter.cs:373–386](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L373-L386)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CPowerMeter.CreateSimulationResponse(Drilling.Common.Interface.EN_POWER_METER_COMMAND, double, Drilling.Common.Managers.ST_POWER_METER_STATUS, double?) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CPowerMeter.cs:325:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | Drilling.Common.Interface.EN_POWER_METER_COMMAND | None | False /  |
| parameter | double | None | False /  |
| current | Drilling.Common.Managers.ST_POWER_METER_STATUS | None | False /  |
| simulationPower | double? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Serial/CPowerMeter.cs:288–288](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L288-L288) | CreateSimulationResponse | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 378 | power.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 379 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 380 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 381 | ToMeter(current.WaveLengthNm).ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 381 | ToMeter | resolved | double Drilling.Common.Interface.CPowerMeter.ToMeter(double) · Drilling.Common/Interface/Serial/CPowerMeter.cs:394 |
| 382 | ToMeter(parameter).ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 382 | ToMeter | resolved | double Drilling.Common.Interface.CPowerMeter.ToMeter(double) · Drilling.Common/Interface/Serial/CPowerMeter.cs:394 |
| 383 | current.BeamPositionX.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 383 | current.BeamPositionY.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 375 | conditional-expression | 조건에 따라 결과식을 선택합니다: current.MeasuredPower <= 0.0 ? 1.204 : current.MeasuredPower + 0.003 |
| 375 | local-declaration | 지역 변수를 선언합니다: var power = simulationPower ?? (current.MeasuredPower <= 0.0 ? 1.204 : current.MeasuredPower + 0.003); |
| 375 | variable-initializer | 변수의 초기값을 지정합니다: power = simulationPower ?? (current.MeasuredPower <= 0.0 ? 1.204 : current.MeasuredPower + 0.003) |
| 376 | return | 호출자에게 값 또는 제어를 반환합니다: return command switch { EN_POWER_METER_COMMAND.ReadPower => power.ToString("F4", CultureInfo.InvariantCulture), EN_POWER_METER_COMMAND.QueryHardwareDescription => string.IsNullOrWhiteSpace(current.ModelName) ? "PowerMax" : current |
| 376 | switch-expression | 값별 결과식을 선택합니다: command switch { EN_POWER_METER_COMMAND.ReadPower => power.ToString("F4", CultureInfo.InvariantCulture), EN_POWER_METER_COMMAND.QueryHardwareDescription => string.IsNullOrWhiteSpace(current.ModelName) ? "PowerMax" : current.ModelN |
| 378 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: power.ToString("F4", CultureInfo.InvariantCulture) |
| 379 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(current.ModelName) |
| 379 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(current.ModelName) ? "PowerMax" : current.ModelName |
| 380 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(current.SerialNumber) |
| 380 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(current.SerialNumber) ? "PM_SIM_0000" : current.SerialNumber |
| 381 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToMeter(current.WaveLengthNm).ToString("0.########E+0", CultureInfo.InvariantCulture) |
| 381 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToMeter(current.WaveLengthNm) |
| 382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToMeter(parameter).ToString("0.########E+0", CultureInfo.InvariantCulture) |
| 382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToMeter(parameter) |
| 383 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: current.BeamPositionX.ToString("F3", CultureInfo.InvariantCulture) |
| 383 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: current.BeamPositionY.ToString("F3", CultureInfo.InvariantCulture) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CreateSimulationResponse"]
 N0["L376 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadWaveLengthNm` · L388–392

[Drilling.Common/Interface/Serial/CPowerMeter.cs:388–392](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L388-L392)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Interface.CPowerMeter.ReadWaveLengthNm(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CPowerMeter.cs:325:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Serial/CPowerMeter.cs:311–311](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L311-L311) | ReadWaveLengthNm | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 390 | ReadDouble | resolved | double Drilling.Common.Interface.CPowerMeter.ReadDouble(string) · Drilling.Common/Interface/Serial/CPowerMeter.cs:404 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(value) |
| 390 | local-declaration | 지역 변수를 선언합니다: var number = ReadDouble(value); |
| 390 | variable-initializer | 변수의 초기값을 지정합니다: number = ReadDouble(value) |
| 391 | conditional-expression | 조건에 따라 결과식을 선택합니다: number < 0.01 ? number * 1_000_000_000.0 : number |
| 391 | return | 호출자에게 값 또는 제어를 반환합니다: return number < 0.01 ? number * 1_000_000_000.0 : number; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ToMeter` · L394–397

[Drilling.Common/Interface/Serial/CPowerMeter.cs:394–397](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L394-L397)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Interface.CPowerMeter.ToMeter(double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CPowerMeter.cs:325:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| waveLengthNm | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Serial/CPowerMeter.cs:272–272](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L272-L272) | ToMeter | False |
| [Drilling.Common/Interface/Serial/CPowerMeter.cs:381–381](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L381-L381) | ToMeter | False |
| [Drilling.Common/Interface/Serial/CPowerMeter.cs:382–382](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L382-L382) | ToMeter | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 396 | conditional-expression | 조건에 따라 결과식을 선택합니다: waveLengthNm <= 0.0 ? 355e-9 : waveLengthNm * 1e-9 |
| 396 | return | 호출자에게 값 또는 제어를 반환합니다: return waveLengthNm <= 0.0 ? 355e-9 : waveLengthNm * 1e-9; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryReadPower` · L399–402

[Drilling.Common/Interface/Serial/CPowerMeter.cs:399–402](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L399-L402)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CPowerMeter.TryReadPower(string, out double) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CPowerMeter.cs:325:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |
| power | double | Out | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:395–395](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/CPowerMeasureRun.cs#L395-L395) | CPowerMeter.TryReadPower | False |
| [Drilling.Common/Interface/Serial/CPowerMeter.cs:301–301](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L301-L301) | TryReadPower | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 401 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 401 | value.Trim | resolved | string string.Trim() |
| 401 | double.IsFinite | resolved | bool double.IsFinite(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 401 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(value.Trim(), NumberStyles.Float, CultureInfo.InvariantCulture, out power) |
| 401 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim() |
| 401 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(power) |
| 401 | return | 호출자에게 값 또는 제어를 반환합니다: return double.TryParse(value.Trim(), NumberStyles.Float, CultureInfo.InvariantCulture, out power) && double.IsFinite(power) && power >= 0; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadDouble` · L404–408

[Drilling.Common/Interface/Serial/CPowerMeter.cs:404–408](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L404-L408)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Interface.CPowerMeter.ReadDouble(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CPowerMeter.cs:325:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Serial/CPowerMeter.cs:368–368](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L368-L368) | ReadDouble | False |
| [Drilling.Common/Interface/Serial/CPowerMeter.cs:369–369](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L369-L369) | ReadDouble | False |
| [Drilling.Common/Interface/Serial/CPowerMeter.cs:390–390](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L390-L390) | ReadDouble | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 406 | ReadLeadingNumber | resolved | string Drilling.Common.Interface.CPowerMeter.ReadLeadingNumber(string) · Drilling.Common/Interface/Serial/CPowerMeter.cs:410 |
| 407 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 406 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadLeadingNumber(value) |
| 406 | local-declaration | 지역 변수를 선언합니다: var normalized = ReadLeadingNumber(value); |
| 406 | variable-initializer | 변수의 초기값을 지정합니다: normalized = ReadLeadingNumber(value) |
| 407 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(normalized, NumberStyles.Float, CultureInfo.InvariantCulture, out var result) |
| 407 | conditional-expression | 조건에 따라 결과식을 선택합니다: double.TryParse(normalized, NumberStyles.Float, CultureInfo.InvariantCulture, out var result) ? result : 0.0 |
| 407 | return | 호출자에게 값 또는 제어를 반환합니다: return double.TryParse(normalized, NumberStyles.Float, CultureInfo.InvariantCulture, out var result) ? result : 0.0; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadLeadingNumber` · L410–419

[Drilling.Common/Interface/Serial/CPowerMeter.cs:410–419](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L410-L419)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CPowerMeter.ReadLeadingNumber(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CPowerMeter.cs:325:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Serial/CPowerMeter.cs:406–406](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L406-L406) | ReadLeadingNumber | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 417 | value.Trim().TakeWhile(MatchesChar).ToArray | resolved | char[] System.Collections.Generic.IEnumerable<char>.ToArray<char>() |
| 417 | value.Trim().TakeWhile | resolved | System.Collections.Generic.IEnumerable<char> System.Collections.Generic.IEnumerable<char>.TakeWhile<char>(System.Func<char, bool>) |
| 417 | value.Trim | resolved | string string.Trim() |
| 418 | new string | resolved | string.String(char[]?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 417 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim().TakeWhile(MatchesChar).ToArray() |
| 417 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim().TakeWhile(MatchesChar) |
| 417 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim() |
| 417 | local-declaration | 지역 변수를 선언합니다: var chars = value.Trim().TakeWhile(MatchesChar).ToArray(); |
| 417 | variable-initializer | 변수의 초기값을 지정합니다: chars = value.Trim().TakeWhile(MatchesChar).ToArray() |
| 418 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new string (chars) |
| 418 | conditional-expression | 조건에 따라 결과식을 선택합니다: chars.Length == 0 ? "0" : new string (chars) |
| 418 | return | 호출자에게 값 또는 제어를 반환합니다: return chars.Length == 0 ? "0" : new string (chars); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `MatchesChar` · L412–415

[Drilling.Common/Interface/Serial/CPowerMeter.cs:412–415](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L412-L415)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool MatchesChar(char) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CPowerMeter.cs:325:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| character | char | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 414 | char.IsDigit | resolved | bool char.IsDigit(char) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: char.IsDigit(character) |
| 414 | return | 호출자에게 값 또는 제어를 반환합니다: return char.IsDigit(character) &#124;&#124; character == '-' &#124;&#124; character == '+' &#124;&#124; character == '.' &#124;&#124; character == 'E' &#124;&#124; character == 'e'; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `ReadPower` · L424–424

[Drilling.Common/Interface/Serial/CPowerMeter.cs:424–424](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L424-L424)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_POWER_METER_COMMAND.ReadPower |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_POWER_METER_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CPowerMeter.cs:17085:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `QueryHardwareDescription` · L425–425

[Drilling.Common/Interface/Serial/CPowerMeter.cs:425–425](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L425-L425)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_POWER_METER_COMMAND.QueryHardwareDescription |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_POWER_METER_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CPowerMeter.cs:17085:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `QuerySerialNumber` · L426–426

[Drilling.Common/Interface/Serial/CPowerMeter.cs:426–426](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L426-L426)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_POWER_METER_COMMAND.QuerySerialNumber |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_POWER_METER_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CPowerMeter.cs:17085:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `QueryWaveLength` · L427–427

[Drilling.Common/Interface/Serial/CPowerMeter.cs:427–427](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L427-L427)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_POWER_METER_COMMAND.QueryWaveLength |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_POWER_METER_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CPowerMeter.cs:17085:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `SetWaveLength` · L428–428

[Drilling.Common/Interface/Serial/CPowerMeter.cs:428–428](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L428-L428)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_POWER_METER_COMMAND.SetWaveLength |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_POWER_METER_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CPowerMeter.cs:17085:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `QueryBeamPosition` · L429–429

[Drilling.Common/Interface/Serial/CPowerMeter.cs:429–429](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L429-L429)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_POWER_METER_COMMAND.QueryBeamPosition |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_POWER_METER_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CPowerMeter.cs:17085:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `StartStreaming` · L430–430

[Drilling.Common/Interface/Serial/CPowerMeter.cs:430–430](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L430-L430)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_POWER_METER_COMMAND.StartStreaming |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_POWER_METER_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CPowerMeter.cs:17085:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `StopStreaming` · L431–431

[Drilling.Common/Interface/Serial/CPowerMeter.cs:431–431](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L431-L431)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_POWER_METER_COMMAND.StopStreaming |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_POWER_METER_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CPowerMeter.cs:17085:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Reset` · L432–432

[Drilling.Common/Interface/Serial/CPowerMeter.cs:432–432](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L432-L432)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_POWER_METER_COMMAND.Reset |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_POWER_METER_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CPowerMeter.cs:17085:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Refresh` · L433–433

[Drilling.Common/Interface/Serial/CPowerMeter.cs:433–433](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L433-L433)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_POWER_METER_COMMAND.Refresh |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_POWER_METER_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CPowerMeter.cs:17085:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Ok` · L438–438

[Drilling.Common/Interface/Serial/CPowerMeter.cs:438–438](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L438-L438)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_POWER_METER_ERROR.Ok |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_POWER_METER_ERROR |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CPowerMeter.cs:17332:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Error` · L439–439

[Drilling.Common/Interface/Serial/CPowerMeter.cs:439–439](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L439-L439)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_POWER_METER_ERROR.Error |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_POWER_METER_ERROR |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CPowerMeter.cs:17332:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Timeout` · L440–440

[Drilling.Common/Interface/Serial/CPowerMeter.cs:440–440](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L440-L440)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_POWER_METER_ERROR.Timeout |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_POWER_METER_ERROR |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CPowerMeter.cs:17332:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `InvalidResponse` · L441–441

[Drilling.Common/Interface/Serial/CPowerMeter.cs:441–441](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L441-L441)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_POWER_METER_ERROR.InvalidResponse |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_POWER_METER_ERROR |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CPowerMeter.cs:17332:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `NotSupported` · L442–442

[Drilling.Common/Interface/Serial/CPowerMeter.cs:442–442](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/Serial/CPowerMeter.cs#L442-L442)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_POWER_METER_ERROR.NotSupported |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_POWER_METER_ERROR |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CPowerMeter.cs:17332:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/Drilling.Common/Interface/Serial/CPowerMeter.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
