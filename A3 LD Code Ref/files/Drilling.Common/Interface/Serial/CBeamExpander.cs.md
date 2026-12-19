# Drilling.Common/Interface/Serial/CBeamExpander.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | f5126ea4caf51660a4c20e40aceaacddb32e705d |
| 원본 SHA256 | 634f06abf5dc68f99b2afb086b3945ab0806b29ddee27fdfb6f75f739fbd7762 |
| 파일 분류 | code |
| 원본 크기/행 | 20,503 bytes / 519 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs) |

## 파일의 역할과 읽는 순서

외부 통신과 장치 인터페이스를 연결합니다. 요청 생성·전송·수신·장치 실행을 같은 의미로 합치지 않습니다.

![파일 관계도](../../../../diagrams/files/a4bfddc62b0618c04a3f.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CBeamExpander | ClassDeclaration | 12–468 | CBeamExpander: CSerialComm(data, option) |
| EN_BET_COMMAND | EnumDeclaration | 470–482 | EN_BET_COMMAND |
| EN_BET_ERROR | EnumDeclaration | 484–491 | EN_BET_ERROR |
| ST_BET_STATUS | RecordDeclaration | 493–508 | ST_BET_STATUS |
| ST_BET_TABLE_DATA | RecordDeclaration | 509–519 | ST_BET_TABLE_DATA |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| CommandAckTimeoutMs | FieldDeclaration | L16–16 | int Drilling.Common.Interface.CBeamExpander.CommandAckTimeoutMs |
| AxisSettleTimeoutMs | FieldDeclaration | L17–17 | int Drilling.Common.Interface.CBeamExpander.AxisSettleTimeoutMs |
| AxisSettleTolerance | FieldDeclaration | L18–18 | double Drilling.Common.Interface.CBeamExpander.AxisSettleTolerance |
| MoveTimeoutPrefix | FieldDeclaration | L19–19 | string Drilling.Common.Interface.CBeamExpander.MoveTimeoutPrefix |
| AckTimeoutPrefix | FieldDeclaration | L20–20 | string Drilling.Common.Interface.CBeamExpander.AckTimeoutPrefix |
| ResponseQuietTimeoutMs | FieldDeclaration | L21–21 | int Drilling.Common.Interface.CBeamExpander.ResponseQuietTimeoutMs |
| ResponsePollIntervalMs | FieldDeclaration | L22–22 | int Drilling.Common.Interface.CBeamExpander.ResponsePollIntervalMs |
| MaxResponseLength | FieldDeclaration | L23–23 | int Drilling.Common.Interface.CBeamExpander.MaxResponseLength |
| Build | MethodDeclaration | L24–38 | string Drilling.Common.Interface.CBeamExpander.Build(Drilling.Common.Interface.EN_BET_COMMAND, double, double) |
| BuildLogText | MethodDeclaration | L40–48 | string Drilling.Common.Interface.CBeamExpander.BuildLogText(Drilling.Common.Interface.EN_BET_COMMAND, double, double) |
| IsSuccessResponse | MethodDeclaration | L50–53 | bool Drilling.Common.Interface.CBeamExpander.IsSuccessResponse(string) |
| Apply | MethodDeclaration | L55–134 | Drilling.Common.Interface.ST_BET_STATUS Drilling.Common.Interface.CBeamExpander.Apply(Drilling.Common.Interface.EN_BET_COMMAND, double, double, string, Drilling.Common.Interface.ST_BET_STATUS, bool) |
| Execute | MethodDeclaration | L136–147 | System.Threading.Tasks.Task<string> Drilling.Common.Interface.CBeamExpander.Execute(string, System.Threading.CancellationToken) |
| ExecuteBeamExpander | MethodDeclaration | L149–180 | System.Threading.Tasks.Task<string> Drilling.Common.Interface.CBeamExpander.ExecuteBeamExpander(string, System.Threading.CancellationToken) |
| SelectValue | LocalFunctionStatement | L162–165 | string SelectValue() |
| ExecuteCommand | MethodDeclaration | L182–214 | string Drilling.Common.Interface.CBeamExpander.ExecuteCommand(string, System.Threading.CancellationToken) |
| SendMove | MethodDeclaration | L216–223 | string Drilling.Common.Interface.CBeamExpander.SendMove(double, double, System.Threading.CancellationToken) |
| MoveAxis | MethodDeclaration | L225–253 | string Drilling.Common.Interface.CBeamExpander.MoveAxis(bool, int, System.Threading.CancellationToken) |
| SendAndWaitAck | MethodDeclaration | L255–283 | bool Drilling.Common.Interface.CBeamExpander.SendAndWaitAck(string, System.Threading.CancellationToken, bool) |
| SendPolling | MethodDeclaration | L285–293 | string Drilling.Common.Interface.CBeamExpander.SendPolling(string, System.Threading.CancellationToken) |
| PollPosition | MethodDeclaration | L295–309 | string Drilling.Common.Interface.CBeamExpander.PollPosition(string, long, System.Threading.CancellationToken) |
| NormalizeAckWriteCommand | MethodDeclaration | L311–315 | string Drilling.Common.Interface.CBeamExpander.NormalizeAckWriteCommand(string) |
| NormalizePollingWriteCommand | MethodDeclaration | L317–325 | string Drilling.Common.Interface.CBeamExpander.NormalizePollingWriteCommand(string) |
| IsPollingCommand | MethodDeclaration | L327–331 | bool Drilling.Common.Interface.CBeamExpander.IsPollingCommand(string) |
| NormalizePollingCommand | MethodDeclaration | L333–347 | string Drilling.Common.Interface.CBeamExpander.NormalizePollingCommand(string) |
| ReadDeviceResponse | MethodDeclaration | L349–378 | string Drilling.Common.Interface.CBeamExpander.ReadDeviceResponse(long, System.Threading.CancellationToken) |
| WaitUntilNextPoll | MethodDeclaration | L380–386 | void Drilling.Common.Interface.CBeamExpander.WaitUntilNextPoll(long, int, System.Threading.CancellationToken) |
| ToMotorStep | MethodDeclaration | L388–391 | int Drilling.Common.Interface.CBeamExpander.ToMotorStep(double) |
| CreateSimulationResponse | MethodDeclaration | L393–402 | string Drilling.Common.Interface.CBeamExpander.CreateSimulationResponse(Drilling.Common.Interface.EN_BET_COMMAND, double, double, Drilling.Common.Interface.ST_BET_STATUS) |
| ReadError | MethodDeclaration | L404–422 | Drilling.Common.Interface.EN_BET_ERROR Drilling.Common.Interface.CBeamExpander.ReadError(string) |
| ReadTaggedDouble | MethodDeclaration | L424–429 | double Drilling.Common.Interface.CBeamExpander.ReadTaggedDouble(string, string, double) |
| TryReadBeamPosition | MethodDeclaration | L431–467 | bool Drilling.Common.Interface.CBeamExpander.TryReadBeamPosition(string, out double, string?) |
| MatchesChar | LocalFunctionStatement | L453–456 | bool MatchesChar(char) |
| InitMotor | EnumMemberDeclaration | L472–472 | Drilling.Common.Interface.EN_BET_COMMAND.InitMotor |
| MoveManual | EnumMemberDeclaration | L473–473 | Drilling.Common.Interface.EN_BET_COMMAND.MoveManual |
| MoveMagnification | EnumMemberDeclaration | L474–474 | Drilling.Common.Interface.EN_BET_COMMAND.MoveMagnification |
| MoveDivergence | EnumMemberDeclaration | L475–475 | Drilling.Common.Interface.EN_BET_COMMAND.MoveDivergence |
| MoveTable | EnumMemberDeclaration | L476–476 | Drilling.Common.Interface.EN_BET_COMMAND.MoveTable |
| Stop | EnumMemberDeclaration | L477–477 | Drilling.Common.Interface.EN_BET_COMMAND.Stop |
| ResetAlarm | EnumMemberDeclaration | L478–478 | Drilling.Common.Interface.EN_BET_COMMAND.ResetAlarm |
| Refresh | EnumMemberDeclaration | L479–479 | Drilling.Common.Interface.EN_BET_COMMAND.Refresh |
| PollMagnificationPosition | EnumMemberDeclaration | L480–480 | Drilling.Common.Interface.EN_BET_COMMAND.PollMagnificationPosition |
| PollDivergencePosition | EnumMemberDeclaration | L481–481 | Drilling.Common.Interface.EN_BET_COMMAND.PollDivergencePosition |
| Ok | EnumMemberDeclaration | L486–486 | Drilling.Common.Interface.EN_BET_ERROR.Ok |
| Error | EnumMemberDeclaration | L487–487 | Drilling.Common.Interface.EN_BET_ERROR.Error |
| Timeout | EnumMemberDeclaration | L488–488 | Drilling.Common.Interface.EN_BET_ERROR.Timeout |
| InvalidResponse | EnumMemberDeclaration | L489–489 | Drilling.Common.Interface.EN_BET_ERROR.InvalidResponse |
| NotSupported | EnumMemberDeclaration | L490–490 | Drilling.Common.Interface.EN_BET_ERROR.NotSupported |
| DefaultRowBeamSize | FieldDeclaration | L511–511 | double Drilling.Common.Interface.ST_BET_TABLE_DATA.DefaultRowBeamSize |
| SpotSize | PropertyDeclaration | L512–518 | double Drilling.Common.Interface.ST_BET_TABLE_DATA.SpotSize |
| get_SpotSize | GetAccessorDeclaration | L514–517 | double Drilling.Common.Interface.ST_BET_TABLE_DATA.SpotSize.get |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `CommandAckTimeoutMs` · L16–16

[Drilling.Common/Interface/Serial/CBeamExpander.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Interface.CBeamExpander.CommandAckTimeoutMs |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:301:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: CommandAckTimeoutMs = 500 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `AxisSettleTimeoutMs` · L17–17

[Drilling.Common/Interface/Serial/CBeamExpander.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Interface.CBeamExpander.AxisSettleTimeoutMs |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:301:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 17 | variable-initializer | 변수의 초기값을 지정합니다: AxisSettleTimeoutMs = 30000 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `AxisSettleTolerance` · L18–18

[Drilling.Common/Interface/Serial/CBeamExpander.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L18-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Interface.CBeamExpander.AxisSettleTolerance |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:301:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 18 | variable-initializer | 변수의 초기값을 지정합니다: AxisSettleTolerance = 1 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `MoveTimeoutPrefix` · L19–19

[Drilling.Common/Interface/Serial/CBeamExpander.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CBeamExpander.MoveTimeoutPrefix |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:301:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 19 | variable-initializer | 변수의 초기값을 지정합니다: MoveTimeoutPrefix = "ERR:BET_MOVE_TIMEOUT:" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `AckTimeoutPrefix` · L20–20

[Drilling.Common/Interface/Serial/CBeamExpander.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L20-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CBeamExpander.AckTimeoutPrefix |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:301:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 20 | variable-initializer | 변수의 초기값을 지정합니다: AckTimeoutPrefix = "ERR:BET_ACK_TIMEOUT:" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `ResponseQuietTimeoutMs` · L21–21

[Drilling.Common/Interface/Serial/CBeamExpander.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L21-L21)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Interface.CBeamExpander.ResponseQuietTimeoutMs |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:301:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 21 | variable-initializer | 변수의 초기값을 지정합니다: ResponseQuietTimeoutMs = 50 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `ResponsePollIntervalMs` · L22–22

[Drilling.Common/Interface/Serial/CBeamExpander.cs:22–22](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L22-L22)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Interface.CBeamExpander.ResponsePollIntervalMs |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:301:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 22 | variable-initializer | 변수의 초기값을 지정합니다: ResponsePollIntervalMs = 5 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `MaxResponseLength` · L23–23

[Drilling.Common/Interface/Serial/CBeamExpander.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L23-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Interface.CBeamExpander.MaxResponseLength |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:301:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 23 | variable-initializer | 변수의 초기값을 지정합니다: MaxResponseLength = 128 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Build` · L24–38

[Drilling.Common/Interface/Serial/CBeamExpander.cs:24–38](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L24-L38)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CBeamExpander.Build(Drilling.Common.Interface.EN_BET_COMMAND, double, double) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:301:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | Drilling.Common.Interface.EN_BET_COMMAND | None | False /  |
| magnification | double | None | True / 0 |
| divergence | double | None | True / 0 |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CInterfaceManager.cs:1412–1412](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L1412-L1412) | CBeamExpander.Build | False |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:47–47](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L47-L47) | Build | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 29 | string.Join | resolved | string string.Join(string?, params System.ReadOnlySpan<string?>) |
| 29 | magnification.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 29 | divergence.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 30 | ToMotorStep(magnification).ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 30 | ToMotorStep | resolved | int Drilling.Common.Interface.CBeamExpander.ToMotorStep(double) · Drilling.Common/Interface/Serial/CBeamExpander.cs:388 |
| 31 | ToMotorStep(divergence).ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 31 | ToMotorStep | resolved | int Drilling.Common.Interface.CBeamExpander.ToMotorStep(double) · Drilling.Common/Interface/Serial/CBeamExpander.cs:388 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 26 | return | 호출자에게 값 또는 제어를 반환합니다: return command switch { EN_BET_COMMAND.InitMotor => "#I:", EN_BET_COMMAND.MoveManual => string.Join(":", "MOVE", magnification.ToString("F3", CultureInfo.InvariantCulture), divergence.ToString("F3", CultureInfo.InvariantCulture)), |
| 26 | switch-expression | 값별 결과식을 선택합니다: command switch { EN_BET_COMMAND.InitMotor => "#I:", EN_BET_COMMAND.MoveManual => string.Join(":", "MOVE", magnification.ToString("F3", CultureInfo.InvariantCulture), divergence.ToString("F3", CultureInfo.InvariantCulture)), EN_BET |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(":", "MOVE", magnification.ToString("F3", CultureInfo.InvariantCulture), divergence.ToString("F3", CultureInfo.InvariantCulture)) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: magnification.ToString("F3", CultureInfo.InvariantCulture) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: divergence.ToString("F3", CultureInfo.InvariantCulture) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToMotorStep(magnification).ToString(CultureInfo.InvariantCulture) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToMotorStep(magnification) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToMotorStep(divergence).ToString(CultureInfo.InvariantCulture) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToMotorStep(divergence) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Build"]
 N0["L26 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildLogText` · L40–48

[Drilling.Common/Interface/Serial/CBeamExpander.cs:40–48](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L40-L48)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CBeamExpander.BuildLogText(Drilling.Common.Interface.EN_BET_COMMAND, double, double) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:301:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | Drilling.Common.Interface.EN_BET_COMMAND | None | False /  |
| magnification | double | None | True / 0 |
| divergence | double | None | True / 0 |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CInterfaceManager.cs:1413–1413](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L1413-L1413) | CBeamExpander.BuildLogText | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 44 | string.Join | resolved | string string.Join(string?, params System.ReadOnlySpan<string?>) |
| 44 | ToMotorStep(divergence).ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 44 | ToMotorStep | resolved | int Drilling.Common.Interface.CBeamExpander.ToMotorStep(double) · Drilling.Common/Interface/Serial/CBeamExpander.cs:388 |
| 44 | ToMotorStep(magnification).ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 44 | ToMotorStep | resolved | int Drilling.Common.Interface.CBeamExpander.ToMotorStep(double) · Drilling.Common/Interface/Serial/CBeamExpander.cs:388 |
| 45 | ToMotorStep(magnification).ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 45 | ToMotorStep | resolved | int Drilling.Common.Interface.CBeamExpander.ToMotorStep(double) · Drilling.Common/Interface/Serial/CBeamExpander.cs:388 |
| 46 | ToMotorStep(divergence).ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 46 | ToMotorStep | resolved | int Drilling.Common.Interface.CBeamExpander.ToMotorStep(double) · Drilling.Common/Interface/Serial/CBeamExpander.cs:388 |
| 47 | Build | resolved | string Drilling.Common.Interface.CBeamExpander.Build(Drilling.Common.Interface.EN_BET_COMMAND, double, double) · Drilling.Common/Interface/Serial/CBeamExpander.cs:24 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 42 | return | 호출자에게 값 또는 제어를 반환합니다: return command switch { EN_BET_COMMAND.MoveManual => string.Join(" / ", $"#1:{ToMotorStep(divergence).ToString(CultureInfo.InvariantCulture)}", $"#2:{ToMotorStep(magnification).ToString(CultureInfo.InvariantCulture)}"), EN_BET_COM |
| 42 | switch-expression | 값별 결과식을 선택합니다: command switch { EN_BET_COMMAND.MoveManual => string.Join(" / ", $"#1:{ToMotorStep(divergence).ToString(CultureInfo.InvariantCulture)}", $"#2:{ToMotorStep(magnification).ToString(CultureInfo.InvariantCulture)}"), EN_BET_COMMAND.Mo |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(" / ", $"#1:{ToMotorStep(divergence).ToString(CultureInfo.InvariantCulture)}", $"#2:{ToMotorStep(magnification).ToString(CultureInfo.InvariantCulture)}") |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToMotorStep(divergence).ToString(CultureInfo.InvariantCulture) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToMotorStep(divergence) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToMotorStep(magnification).ToString(CultureInfo.InvariantCulture) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToMotorStep(magnification) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToMotorStep(magnification).ToString(CultureInfo.InvariantCulture) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToMotorStep(magnification) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToMotorStep(divergence).ToString(CultureInfo.InvariantCulture) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToMotorStep(divergence) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Build(command, magnification, divergence) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildLogText"]
 N0["L42 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsSuccessResponse` · L50–53

[Drilling.Common/Interface/Serial/CBeamExpander.cs:50–53](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L50-L53)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CBeamExpander.IsSuccessResponse(string) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:301:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| response | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CInterfaceManager.cs:1457–1457](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L1457-L1457) | CBeamExpander.IsSuccessResponse | False |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L58-L58) | IsSuccessResponse | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 52 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 52 | response.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(response) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: response.StartsWith("ERR:", StringComparison.OrdinalIgnoreCase) |
| 52 | return | 호출자에게 값 또는 제어를 반환합니다: return !string.IsNullOrWhiteSpace(response) && !response.StartsWith("ERR:", StringComparison.OrdinalIgnoreCase); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Apply` · L55–134

[Drilling.Common/Interface/Serial/CBeamExpander.cs:55–134](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L55-L134)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.ST_BET_STATUS Drilling.Common.Interface.CBeamExpander.Apply(Drilling.Common.Interface.EN_BET_COMMAND, double, double, string, Drilling.Common.Interface.ST_BET_STATUS, bool) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.Common.Interface.ST_BET_STATUS |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:301:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | Drilling.Common.Interface.EN_BET_COMMAND | None | False /  |
| magnification | double | None | False /  |
| divergence | double | None | False /  |
| response | string | None | False /  |
| current | Drilling.Common.Interface.ST_BET_STATUS | None | False /  |
| simulation | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CInterfaceManager.cs:1427–1427](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L1427-L1427) | CBeamExpander.Apply | False |
| [Drilling.Common/Interface/CInterfaceManager.cs:1454–1454](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CInterfaceManager.cs#L1454-L1454) | CBeamExpander.Apply | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 57 | CreateSimulationResponse | resolved | string Drilling.Common.Interface.CBeamExpander.CreateSimulationResponse(Drilling.Common.Interface.EN_BET_COMMAND, double, double, Drilling.Common.Interface.ST_BET_STATUS) · Drilling.Common/Interface/Serial/CBeamExpander.cs:393 |
| 57 | response.Trim | resolved | string string.Trim() |
| 58 | IsSuccessResponse | resolved | bool Drilling.Common.Interface.CBeamExpander.IsSuccessResponse(string) · Drilling.Common/Interface/Serial/CBeamExpander.cs:50 |
| 63 | ReadError | resolved | Drilling.Common.Interface.EN_BET_ERROR Drilling.Common.Interface.CBeamExpander.ReadError(string) · Drilling.Common/Interface/Serial/CBeamExpander.cs:404 |
| 122 | ReadTaggedDouble | resolved | double Drilling.Common.Interface.CBeamExpander.ReadTaggedDouble(string, string, double) · Drilling.Common/Interface/Serial/CBeamExpander.cs:424 |
| 123 | ReadTaggedDouble | resolved | double Drilling.Common.Interface.CBeamExpander.ReadTaggedDouble(string, string, double) · Drilling.Common/Interface/Serial/CBeamExpander.cs:424 |
| 128 | ReadTaggedDouble | resolved | double Drilling.Common.Interface.CBeamExpander.ReadTaggedDouble(string, string, double) · Drilling.Common/Interface/Serial/CBeamExpander.cs:424 |
| 129 | ReadTaggedDouble | resolved | double Drilling.Common.Interface.CBeamExpander.ReadTaggedDouble(string, string, double) · Drilling.Common/Interface/Serial/CBeamExpander.cs:424 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateSimulationResponse(command, magnification, divergence, current) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: response.Trim() |
| 57 | conditional-expression | 조건에 따라 결과식을 선택합니다: simulation ? CreateSimulationResponse(command, magnification, divergence, current) : response.Trim() |
| 57 | local-declaration | 지역 변수를 선언합니다: var value = simulation ? CreateSimulationResponse(command, magnification, divergence, current) : response.Trim(); |
| 57 | variable-initializer | 변수의 초기값을 지정합니다: value = simulation ? CreateSimulationResponse(command, magnification, divergence, current) : response.Trim() |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsSuccessResponse(value) |
| 58 | if | 조건에 따라 분기합니다: if (!simulation && !IsSuccessResponse(value)) |
| 60 | return | 호출자에게 값 또는 제어를 반환합니다: return current with { CommOk = false, LastError = ReadError(value), UpdatedAt = DateTimeOffset.Now }; |
| 62 | assignment | 값을 대상에 대입합니다: CommOk = false |
| 63 | assignment | 값을 대상에 대입합니다: LastError = ReadError(value) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadError(value) |
| 64 | assignment | 값을 대상에 대입합니다: UpdatedAt = DateTimeOffset.Now |
| 68 | local-declaration | 지역 변수를 선언합니다: var ok = current with { CommOk = true, LastError = EN_BET_ERROR.Ok, UpdatedAt = DateTimeOffset.Now }; |
| 68 | variable-initializer | 변수의 초기값을 지정합니다: ok = current with { CommOk = true, LastError = EN_BET_ERROR.Ok, UpdatedAt = DateTimeOffset.Now } |
| 70 | assignment | 값을 대상에 대입합니다: CommOk = true |
| 71 | assignment | 값을 대상에 대입합니다: LastError = EN_BET_ERROR.Ok |
| 72 | assignment | 값을 대상에 대입합니다: UpdatedAt = DateTimeOffset.Now |
| 74 | return | 호출자에게 값 또는 제어를 반환합니다: return command switch { EN_BET_COMMAND.InitMotor => ok with { IsMoving = false, MagHomeCompleted = true, DivHomeCompleted = true, LastCommand = "INIT" }, EN_BET_COMMAND.MoveManual => ok with { CurrentMagnification = simulation ? m |
| 74 | switch-expression | 값별 결과식을 선택합니다: command switch { EN_BET_COMMAND.InitMotor => ok with { IsMoving = false, MagHomeCompleted = true, DivHomeCompleted = true, LastCommand = "INIT" }, EN_BET_COMMAND.MoveManual => ok with { CurrentMagnification = simulation ? magnific |
| 78 | assignment | 값을 대상에 대입합니다: IsMoving = false |
| 79 | assignment | 값을 대상에 대입합니다: MagHomeCompleted = true |
| 80 | assignment | 값을 대상에 대입합니다: DivHomeCompleted = true |
| 81 | assignment | 값을 대상에 대입합니다: LastCommand = "INIT" |
| 85 | assignment | 값을 대상에 대입합니다: CurrentMagnification = simulation ? magnification : ok.CurrentMagnification |
| 85 | conditional-expression | 조건에 따라 결과식을 선택합니다: simulation ? magnification : ok.CurrentMagnification |
| 86 | assignment | 값을 대상에 대입합니다: TargetMagnification = magnification |
| 87 | assignment | 값을 대상에 대입합니다: CurrentDivergence = simulation ? divergence : ok.CurrentDivergence |
| 87 | conditional-expression | 조건에 따라 결과식을 선택합니다: simulation ? divergence : ok.CurrentDivergence |
| 88 | assignment | 값을 대상에 대입합니다: TargetDivergence = divergence |
| 89 | assignment | 값을 대상에 대입합니다: MagnificationAxisPosition = simulation ? magnification : ok.MagnificationAxisPosition |
| 89 | conditional-expression | 조건에 따라 결과식을 선택합니다: simulation ? magnification : ok.MagnificationAxisPosition |
| 90 | assignment | 값을 대상에 대입합니다: DivergenceAxisPosition = simulation ? divergence : ok.DivergenceAxisPosition |
| 90 | conditional-expression | 조건에 따라 결과식을 선택합니다: simulation ? divergence : ok.DivergenceAxisPosition |
| 91 | assignment | 값을 대상에 대입합니다: IsMoving = false |
| 92 | assignment | 값을 대상에 대입합니다: LastCommand = "MOVE" |
| 96 | assignment | 값을 대상에 대입합니다: CurrentMagnification = simulation ? magnification : ok.CurrentMagnification |
| 96 | conditional-expression | 조건에 따라 결과식을 선택합니다: simulation ? magnification : ok.CurrentMagnification |
| 97 | assignment | 값을 대상에 대입합니다: TargetMagnification = magnification |
| 98 | assignment | 값을 대상에 대입합니다: MagnificationAxisPosition = simulation ? magnification : ok.MagnificationAxisPosition |
| 98 | conditional-expression | 조건에 따라 결과식을 선택합니다: simulation ? magnification : ok.MagnificationAxisPosition |
| 99 | assignment | 값을 대상에 대입합니다: IsMoving = false |
| 100 | assignment | 값을 대상에 대입합니다: LastCommand = "MOVE MAG" |
| 104 | assignment | 값을 대상에 대입합니다: CurrentDivergence = simulation ? divergence : ok.CurrentDivergence |
| 104 | conditional-expression | 조건에 따라 결과식을 선택합니다: simulation ? divergence : ok.CurrentDivergence |
| 105 | assignment | 값을 대상에 대입합니다: TargetDivergence = divergence |
| 106 | assignment | 값을 대상에 대입합니다: DivergenceAxisPosition = simulation ? divergence : ok.DivergenceAxisPosition |
| 106 | conditional-expression | 조건에 따라 결과식을 선택합니다: simulation ? divergence : ok.DivergenceAxisPosition |
| 107 | assignment | 값을 대상에 대입합니다: IsMoving = false |
| 108 | assignment | 값을 대상에 대입합니다: LastCommand = "MOVE DIV" |
| 112 | assignment | 값을 대상에 대입합니다: IsMoving = false |
| 113 | assignment | 값을 대상에 대입합니다: LastCommand = "STOP" |
| 117 | assignment | 값을 대상에 대입합니다: AlarmOn = false |
| 118 | assignment | 값을 대상에 대입합니다: LastCommand = "RESET" |
| 122 | assignment | 값을 대상에 대입합니다: CurrentMagnification = ReadTaggedDouble(value, "M2", ok.CurrentMagnification) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadTaggedDouble(value, "M2", ok.CurrentMagnification) |
| 123 | assignment | 값을 대상에 대입합니다: MagnificationAxisPosition = ReadTaggedDouble(value, "M2", ok.MagnificationAxisPosition) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadTaggedDouble(value, "M2", ok.MagnificationAxisPosition) |
| 124 | assignment | 값을 대상에 대입합니다: IsMoving = false |
| 128 | assignment | 값을 대상에 대입합니다: CurrentDivergence = ReadTaggedDouble(value, "M1", ok.CurrentDivergence) |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadTaggedDouble(value, "M1", ok.CurrentDivergence) |
| 129 | assignment | 값을 대상에 대입합니다: DivergenceAxisPosition = ReadTaggedDouble(value, "M1", ok.DivergenceAxisPosition) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadTaggedDouble(value, "M1", ok.DivergenceAxisPosition) |
| 130 | assignment | 값을 대상에 대입합니다: IsMoving = false |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Apply"]
 N0["L58 if"]
 M -->|포함| N0
 N1["L74 switch-expression"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Execute` · L136–147

[Drilling.Common/Interface/Serial/CBeamExpander.cs:136–147](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L136-L147)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<string> Drilling.Common.Interface.CBeamExpander.Execute(string, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override, async |
| 반환/값 타입 | System.Threading.Tasks.Task<string> |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:301:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| function | string | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 138 | SerialLock.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 141 | ExecuteBeamExpander | resolved | System.Threading.Tasks.Task<string> Drilling.Common.Interface.CBeamExpander.ExecuteBeamExpander(string, System.Threading.CancellationToken) · Drilling.Common/Interface/Serial/CBeamExpander.cs:149 |
| 145 | SerialLock.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 138 | await | 비동기 완료를 기다립니다: await SerialLock.WaitAsync(cancellationToken) |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SerialLock.WaitAsync(cancellationToken) |
| 139 | try | 예외 처리 범위입니다: try |
| 141 | await | 비동기 완료를 기다립니다: await ExecuteBeamExpander(function, cancellationToken) |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteBeamExpander(function, cancellationToken) |
| 141 | return | 호출자에게 값 또는 제어를 반환합니다: return await ExecuteBeamExpander(function, cancellationToken); |
| 143 | finally | 종료 정리 구간입니다: finally |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SerialLock.Release() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Execute"]
 N0["L139 try"]
 M -->|포함| N0
 N1["L143 finally"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteBeamExpander` · L149–180

[Drilling.Common/Interface/Serial/CBeamExpander.cs:149–180](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L149-L180)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<string> Drilling.Common.Interface.CBeamExpander.ExecuteBeamExpander(string, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task<string> |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:301:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| function | string | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:141–141](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L141-L141) | ExecuteBeamExpander | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 153 | Connect | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task Drilling.Common.Interface.CSerialComm.Connect(System.Threading.CancellationToken) · Drilling.Common/Interface/Serial/CSerialComm.cs:32 |
| 169 | Task.Run | resolved | System.Threading.Tasks.Task<string> System.Threading.Tasks.Task.Run<string>(System.Func<string>, System.Threading.CancellationToken) |
| 170 | LastReceived.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 171 | SetResponseState | resolved | void Drilling.Common.Interface.CSerialComm.SetResponseState(string) · Drilling.Common/Interface/Serial/CSerialComm.cs:206 |
| 176 | CloseSerialPort | resolved | void Drilling.Common.Interface.CSerialComm.CloseSerialPort() · Drilling.Common/Interface/Serial/CSerialComm.cs:363 |
| 177 | SetError | resolved | void Drilling.Common.Interface.CSerialComm.SetError(System.Exception) · Drilling.Common/Interface/Serial/CSerialComm.cs:192 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 151 | if | 조건에 따라 분기합니다: if (SerialPort is null &#124;&#124; !SerialPort.IsOpen) |
| 153 | await | 비동기 완료를 기다립니다: await Connect(cancellationToken) |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Connect(cancellationToken) |
| 156 | if | 조건에 따라 분기합니다: if (SerialPort is null &#124;&#124; !SerialPort.IsOpen) |
| 158 | return | 호출자에게 값 또는 제어를 반환합니다: return ""; |
| 161 | assignment | 값을 대상에 대입합니다: LastSent = function |
| 167 | try | 예외 처리 범위입니다: try |
| 169 | assignment | 값을 대상에 대입합니다: LastReceived = await Task.Run(SelectValue, cancellationToken) |
| 169 | await | 비동기 완료를 기다립니다: await Task.Run(SelectValue, cancellationToken) |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(SelectValue, cancellationToken) |
| 170 | assignment | 값을 대상에 대입합니다: LastError = LastReceived.StartsWith("ERR:", StringComparison.OrdinalIgnoreCase) ? LastReceived : "" |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LastReceived.StartsWith("ERR:", StringComparison.OrdinalIgnoreCase) |
| 170 | conditional-expression | 조건에 따라 결과식을 선택합니다: LastReceived.StartsWith("ERR:", StringComparison.OrdinalIgnoreCase) ? LastReceived : "" |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetResponseState(LastReceived) |
| 172 | return | 호출자에게 값 또는 제어를 반환합니다: return LastReceived; |
| 174 | catch | 지정 예외를 처리합니다: catch (Exception ex) when (ex is IOException or InvalidOperationException or TimeoutException or UnauthorizedAccessException or ObjectDisposedException) |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CloseSerialPort() |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetError(ex) |
| 178 | return | 호출자에게 값 또는 제어를 반환합니다: return ""; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteBeamExpander"]
 N0["L151 if"]
 M -->|포함| N0
 N1["L156 if"]
 M -->|포함| N1
 N2["L167 try"]
 M -->|포함| N2
 N3["L174 catch"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectValue` · L162–165

[Drilling.Common/Interface/Serial/CBeamExpander.cs:162–165](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L162-L165)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectValue() |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:301:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 164 | ExecuteCommand | resolved | string Drilling.Common.Interface.CBeamExpander.ExecuteCommand(string, System.Threading.CancellationToken) · Drilling.Common/Interface/Serial/CBeamExpander.cs:182 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteCommand(function, cancellationToken) |
| 164 | return | 호출자에게 값 또는 제어를 반환합니다: return ExecuteCommand(function, cancellationToken); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteCommand` · L182–214

[Drilling.Common/Interface/Serial/CBeamExpander.cs:182–214](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L182-L214)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CBeamExpander.ExecuteCommand(string, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:301:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| function | string | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:164–164](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L164-L164) | ExecuteCommand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 184 | function.Split | resolved | string[] string.Split(char, System.StringSplitOptions) |
| 185 | function.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 185 | function.Trim | resolved | string string.Trim() |
| 188 | SendAndWaitAck | resolved | bool Drilling.Common.Interface.CBeamExpander.SendAndWaitAck(string, System.Threading.CancellationToken, bool) · Drilling.Common/Interface/Serial/CBeamExpander.cs:255 |
| 195 | text.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 195 | text.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 197 | NormalizeAckWriteCommand | resolved | string Drilling.Common.Interface.CBeamExpander.NormalizeAckWriteCommand(string) · Drilling.Common/Interface/Serial/CBeamExpander.cs:311 |
| 198 | int.TryParse | resolved | bool int.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out int) |
| 201 | MoveAxis | resolved | string Drilling.Common.Interface.CBeamExpander.MoveAxis(bool, int, System.Threading.CancellationToken) · Drilling.Common/Interface/Serial/CBeamExpander.cs:225 |
| 204 | IsPollingCommand | resolved | bool Drilling.Common.Interface.CBeamExpander.IsPollingCommand(string) · Drilling.Common/Interface/Serial/CBeamExpander.cs:327 |
| 206 | SendPolling | resolved | string Drilling.Common.Interface.CBeamExpander.SendPolling(string, System.Threading.CancellationToken) · Drilling.Common/Interface/Serial/CBeamExpander.cs:285 |
| 209 | parts[0].ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 211 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 211 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 211 | SendMove | resolved | string Drilling.Common.Interface.CBeamExpander.SendMove(double, double, System.Threading.CancellationToken) · Drilling.Common/Interface/Serial/CBeamExpander.cs:216 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: function.Split(':', StringSplitOptions.RemoveEmptyEntries &#124; StringSplitOptions.TrimEntries) |
| 184 | local-declaration | 지역 변수를 선언합니다: var parts = function.Split(':', StringSplitOptions.RemoveEmptyEntries &#124; StringSplitOptions.TrimEntries); |
| 184 | variable-initializer | 변수의 초기값을 지정합니다: parts = function.Split(':', StringSplitOptions.RemoveEmptyEntries &#124; StringSplitOptions.TrimEntries) |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: function.Trim().ToUpperInvariant() |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: function.Trim() |
| 185 | local-declaration | 지역 변수를 선언합니다: var text = function.Trim().ToUpperInvariant(); |
| 185 | variable-initializer | 변수의 초기값을 지정합니다: text = function.Trim().ToUpperInvariant() |
| 186 | if | 조건에 따라 분기합니다: if (text is "#I:" or "#I:!" or "#0:" or "#0:!") |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SendAndWaitAck(text, token, requireStandaloneAck: true) |
| 188 | if | 조건에 따라 분기합니다: if (SendAndWaitAck(text, token, requireStandaloneAck: true)) |
| 189 | return | 호출자에게 값 또는 제어를 반환합니다: return "OK"; |
| 191 | conditional-expression | 조건에 따라 결과식을 선택합니다: text[1] == 'I' ? "INIT" : "RESET" |
| 191 | local-declaration | 지역 변수를 선언합니다: var name = text[1] == 'I' ? "INIT" : "RESET"; |
| 191 | variable-initializer | 변수의 초기값을 지정합니다: name = text[1] == 'I' ? "INIT" : "RESET" |
| 192 | return | 호출자에게 값 또는 제어를 반환합니다: return $"{AckTimeoutPrefix}{name} timeout={CommandAckTimeoutMs} ms"; |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.StartsWith("#1:", StringComparison.Ordinal) |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.StartsWith("#2:", StringComparison.Ordinal) |
| 195 | if | 조건에 따라 분기합니다: if (text.StartsWith("#1:", StringComparison.Ordinal) &#124;&#124; text.StartsWith("#2:", StringComparison.Ordinal)) |
| 197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAckWriteCommand(text) |
| 197 | local-declaration | 지역 변수를 선언합니다: var value = NormalizeAckWriteCommand(text)[3..]; |
| 197 | variable-initializer | 변수의 초기값을 지정합니다: value = NormalizeAckWriteCommand(text)[3..] |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(value, NumberStyles.Integer, CultureInfo.InvariantCulture, out var target) |
| 198 | if | 조건에 따라 분기합니다: if (!int.TryParse(value, NumberStyles.Integer, CultureInfo.InvariantCulture, out var target) &#124;&#124; target is < 0 or > 4500) |
| 200 | return | 호출자에게 값 또는 제어를 반환합니다: return "ERR:-2"; |
| 201 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MoveAxis(text[1] == '1', target, token) |
| 201 | return | 호출자에게 값 또는 제어를 반환합니다: return MoveAxis(text[1] == '1', target, token); |
| 204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsPollingCommand(text) |
| 204 | if | 조건에 따라 분기합니다: if (IsPollingCommand(text)) |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SendPolling(text, token) |
| 206 | return | 호출자에게 값 또는 제어를 반환합니다: return SendPolling(text, token); |
| 209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parts[0].ToUpperInvariant() |
| 209 | conditional-expression | 조건에 따라 결과식을 선택합니다: parts.Length > 0 ? parts[0].ToUpperInvariant() switch { "MOVE" when parts.Length >= 3 && double.TryParse(parts[1], NumberStyles.Float, CultureInfo.InvariantCulture, out var mag) && double.TryParse(parts[2], NumberStyles.Float, Cul |
| 209 | return | 호출자에게 값 또는 제어를 반환합니다: return parts.Length > 0 ? parts[0].ToUpperInvariant() switch { "MOVE" when parts.Length >= 3 && double.TryParse(parts[1], NumberStyles.Float, CultureInfo.InvariantCulture, out var mag) && double.TryParse(parts[2], NumberStyles.Flo |
| 209 | switch-expression | 값별 결과식을 선택합니다: parts[0].ToUpperInvariant() switch { "MOVE" when parts.Length >= 3 && double.TryParse(parts[1], NumberStyles.Float, CultureInfo.InvariantCulture, out var mag) && double.TryParse(parts[2], NumberStyles.Float, CultureInfo.InvariantC |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(parts[1], NumberStyles.Float, CultureInfo.InvariantCulture, out var mag) |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(parts[2], NumberStyles.Float, CultureInfo.InvariantCulture, out var div) |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SendMove(mag, div, token) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteCommand"]
 N0["L186 if"]
 M -->|포함| N0
 N1["L188 if"]
 N0 -->|포함| N1
 N2["L195 if"]
 M -->|포함| N2
 N3["L198 if"]
 N2 -->|포함| N3
 N4["L204 if"]
 M -->|포함| N4
 N5["L209 switch-expression"]
 M -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SendMove` · L216–223

[Drilling.Common/Interface/Serial/CBeamExpander.cs:216–223](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L216-L223)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CBeamExpander.SendMove(double, double, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:301:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| magnification | double | None | False /  |
| divergence | double | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:211–211](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L211-L211) | SendMove | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 218 | ToMotorStep | resolved | int Drilling.Common.Interface.CBeamExpander.ToMotorStep(double) · Drilling.Common/Interface/Serial/CBeamExpander.cs:388 |
| 219 | ToMotorStep | resolved | int Drilling.Common.Interface.CBeamExpander.ToMotorStep(double) · Drilling.Common/Interface/Serial/CBeamExpander.cs:388 |
| 220 | FormattableString.Invariant | resolved | string System.FormattableString.Invariant(System.FormattableString) |
| 221 | MoveAxis | resolved | string Drilling.Common.Interface.CBeamExpander.MoveAxis(bool, int, System.Threading.CancellationToken) · Drilling.Common/Interface/Serial/CBeamExpander.cs:225 |
| 222 | MoveAxis | resolved | string Drilling.Common.Interface.CBeamExpander.MoveAxis(bool, int, System.Threading.CancellationToken) · Drilling.Common/Interface/Serial/CBeamExpander.cs:225 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 218 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToMotorStep(divergence) |
| 218 | local-declaration | 지역 변수를 선언합니다: var divTarget = ToMotorStep(divergence); |
| 218 | variable-initializer | 변수의 초기값을 지정합니다: divTarget = ToMotorStep(divergence) |
| 219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToMotorStep(magnification) |
| 219 | local-declaration | 지역 변수를 선언합니다: var magTarget = ToMotorStep(magnification); |
| 219 | variable-initializer | 변수의 초기값을 지정합니다: magTarget = ToMotorStep(magnification) |
| 220 | assignment | 값을 대상에 대입합니다: LastSent = FormattableString.Invariant($"#1:{divTarget} / #2:{magTarget}") |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormattableString.Invariant($"#1:{divTarget} / #2:{magTarget}") |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MoveAxis(true, divTarget, token) |
| 221 | local-declaration | 지역 변수를 선언합니다: var result = MoveAxis(true, divTarget, token); |
| 221 | variable-initializer | 변수의 초기값을 지정합니다: result = MoveAxis(true, divTarget, token) |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MoveAxis(false, magTarget, token) |
| 222 | conditional-expression | 조건에 따라 결과식을 선택합니다: result == "OK" ? MoveAxis(false, magTarget, token) : result |
| 222 | return | 호출자에게 값 또는 제어를 반환합니다: return result == "OK" ? MoveAxis(false, magTarget, token) : result; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `MoveAxis` · L225–253

[Drilling.Common/Interface/Serial/CBeamExpander.cs:225–253](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L225-L253)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CBeamExpander.MoveAxis(bool, int, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:301:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| divergence | bool | None | False /  |
| target | int | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:201–201](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L201-L201) | MoveAxis | False |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:221–221](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L221-L221) | MoveAxis | False |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:222–222](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L222-L222) | MoveAxis | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 227 | target.ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 230 | SendAndWaitAck | resolved | bool Drilling.Common.Interface.CBeamExpander.SendAndWaitAck(string, System.Threading.CancellationToken, bool) · Drilling.Common/Interface/Serial/CBeamExpander.cs:255 |
| 236 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 237 | PollPosition | resolved | string Drilling.Common.Interface.CBeamExpander.PollPosition(string, long, System.Threading.CancellationToken) · Drilling.Common/Interface/Serial/CBeamExpander.cs:295 |
| 238 | TryReadBeamPosition | resolved | bool Drilling.Common.Interface.CBeamExpander.TryReadBeamPosition(string, out double, string?) · Drilling.Common/Interface/Serial/CBeamExpander.cs:431 |
| 241 | Math.Abs | resolved | double System.Math.Abs(double) |
| 245 | WaitUntilNextPoll | resolved | void Drilling.Common.Interface.CBeamExpander.WaitUntilNextPoll(long, int, System.Threading.CancellationToken) · Drilling.Common/Interface/Serial/CBeamExpander.cs:380 |
| 248 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 250 | .ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 252 | FormattableString.Invariant | resolved | string System.FormattableString.Invariant(System.FormattableString) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: target.ToString(CultureInfo.InvariantCulture) |
| 227 | conditional-expression | 조건에 따라 결과식을 선택합니다: divergence ? "#1:" : "#2:" |
| 227 | local-declaration | 지역 변수를 선언합니다: var command = (divergence ? "#1:" : "#2:") + target.ToString(CultureInfo.InvariantCulture); |
| 227 | variable-initializer | 변수의 초기값을 지정합니다: command = (divergence ? "#1:" : "#2:") + target.ToString(CultureInfo.InvariantCulture) |
| 228 | conditional-expression | 조건에 따라 결과식을 선택합니다: divergence ? "#7:" : "#8:" |
| 228 | local-declaration | 지역 변수를 선언합니다: var poll = divergence ? "#7:" : "#8:"; |
| 228 | variable-initializer | 변수의 초기값을 지정합니다: poll = divergence ? "#7:" : "#8:" |
| 229 | local-declaration | 지역 변수를 선언합니다: var expiresAt = Environment.TickCount64 + AxisSettleTimeoutMs; |
| 229 | variable-initializer | 변수의 초기값을 지정합니다: expiresAt = Environment.TickCount64 + AxisSettleTimeoutMs |
| 230 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SendAndWaitAck(command, token) |
| 233 | local-declaration | 지역 변수를 선언합니다: double? last = null; |
| 233 | variable-initializer | 변수의 초기값을 지정합니다: last = null |
| 234 | while | 조건을 먼저 확인하며 반복합니다: while (Environment.TickCount64 < expiresAt) |
| 236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PollPosition(poll, expiresAt, token) |
| 237 | local-declaration | 지역 변수를 선언합니다: var response = PollPosition(poll, expiresAt, token); |
| 237 | variable-initializer | 변수의 초기값을 지정합니다: response = PollPosition(poll, expiresAt, token) |
| 238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryReadBeamPosition(response, out var position, poll) |
| 238 | if | 조건에 따라 분기합니다: if (Environment.TickCount64 < expiresAt && TryReadBeamPosition(response, out var position, poll)) |
| 240 | assignment | 값을 대상에 대입합니다: last = position |
| 241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(position - target) |
| 241 | if | 조건에 따라 분기합니다: if (Math.Abs(position - target) <= AxisSettleTolerance) |
| 242 | return | 호출자에게 값 또는 제어를 반환합니다: return "OK"; |
| 245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WaitUntilNextPoll(expiresAt, ResponseQuietTimeoutMs, token) |
| 248 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 249 | conditional-expression | 조건에 따라 결과식을 선택합니다: divergence ? "DIV" : "MAG" |
| 249 | local-declaration | 지역 변수를 선언합니다: var axis = divergence ? "DIV" : "MAG"; |
| 249 | variable-initializer | 변수의 초기값을 지정합니다: axis = divergence ? "DIV" : "MAG" |
| 250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString("G", CultureInfo.InvariantCulture) |
| 250 | local-declaration | 지역 변수를 선언합니다: var actual = last?.ToString("G", CultureInfo.InvariantCulture) ?? "N/A"; |
| 250 | variable-initializer | 변수의 초기값을 지정합니다: actual = last?.ToString("G", CultureInfo.InvariantCulture) ?? "N/A" |
| 252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormattableString.Invariant($"{MoveTimeoutPrefix}{axis} target={target}, last={actual}, tolerance=±{AxisSettleTolerance} step, timeout={AxisSettleTimeoutMs} ms") |
| 252 | return | 호출자에게 값 또는 제어를 반환합니다: return FormattableString.Invariant($"{MoveTimeoutPrefix}{axis} target={target}, last={actual}, tolerance=±{AxisSettleTolerance} step, timeout={AxisSettleTimeoutMs} ms"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["MoveAxis"]
 N0["L234 while"]
 M -->|포함| N0
 N1["L238 if"]
 N0 -->|포함| N1
 N2["L241 if"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SendAndWaitAck` · L255–283

[Drilling.Common/Interface/Serial/CBeamExpander.cs:255–283](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L255-L283)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CBeamExpander.SendAndWaitAck(string, System.Threading.CancellationToken, bool) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:301:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | string | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |
| requireStandaloneAck | bool | None | True / false |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:188–188](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L188-L188) | SendAndWaitAck | False |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:230–230](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L230-L230) | SendAndWaitAck | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 257 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 258 | SerialPort!.DiscardInBuffer | unresolved | None |
| 259 | SerialPort.DiscardOutBuffer | unresolved | None |
| 260 | SerialPort.Write | unresolved | None |
| 260 | NormalizeAckWriteCommand | resolved | string Drilling.Common.Interface.CBeamExpander.NormalizeAckWriteCommand(string) · Drilling.Common/Interface/Serial/CBeamExpander.cs:311 |
| 265 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 269 | SerialPort.ReadExisting | unresolved | None |
| 275 | char.IsWhiteSpace | candidate | OverloadResolutionFailure |
| 279 | WaitUntilNextPoll | resolved | void Drilling.Common.Interface.CBeamExpander.WaitUntilNextPoll(long, int, System.Threading.CancellationToken) · Drilling.Common/Interface/Serial/CBeamExpander.cs:380 |
| 281 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 258 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SerialPort!.DiscardInBuffer() |
| 259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SerialPort.DiscardOutBuffer() |
| 260 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SerialPort.Write(NormalizeAckWriteCommand(command)) |
| 260 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAckWriteCommand(command) |
| 261 | local-declaration | 지역 변수를 선언합니다: var expiresAt = Environment.TickCount64 + CommandAckTimeoutMs; |
| 261 | variable-initializer | 변수의 초기값을 지정합니다: expiresAt = Environment.TickCount64 + CommandAckTimeoutMs |
| 262 | local-declaration | 지역 변수를 선언합니다: var hasPayload = false; |
| 262 | variable-initializer | 변수의 초기값을 지정합니다: hasPayload = false |
| 263 | while | 조건을 먼저 확인하며 반복합니다: while (Environment.TickCount64 < expiresAt) |
| 265 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 266 | if | 조건에 따라 분기합니다: if (SerialPort.BytesToRead > 0) |
| 269 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SerialPort.ReadExisting() |
| 269 | foreach | 컬렉션 요소를 순회합니다: foreach (var ch in SerialPort.ReadExisting()) |
| 271 | if | 조건에 따라 분기합니다: if (ch == '!' && (!requireStandaloneAck &#124;&#124; !hasPayload)) |
| 272 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 273 | if | 조건에 따라 분기합니다: if (ch is '\r' or '\n' or '!') |
| 274 | assignment | 값을 대상에 대입합니다: hasPayload = false |
| 275 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: char.IsWhiteSpace(ch) |
| 275 | else | 앞 조건이 거짓인 경로입니다: else |
| 275 | if | 조건에 따라 분기합니다: if (!char.IsWhiteSpace(ch)) |
| 276 | assignment | 값을 대상에 대입합니다: hasPayload = true |
| 279 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WaitUntilNextPoll(expiresAt, ResponsePollIntervalMs, token) |
| 281 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 282 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SendAndWaitAck"]
 N0["L263 while"]
 M -->|포함| N0
 N1["L266 if"]
 N0 -->|포함| N1
 N2["L269 foreach"]
 N1 -->|포함| N2
 N3["L271 if"]
 N2 -->|포함| N3
 N4["L273 if"]
 N2 -->|포함| N4
 N5["L275 else"]
 N4 -->|포함| N5
 N6["L275 if"]
 N4 -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SendPolling` · L285–293

[Drilling.Common/Interface/Serial/CBeamExpander.cs:285–293](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L285-L293)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CBeamExpander.SendPolling(string, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:301:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | string | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:206–206](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L206-L206) | SendPolling | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 287 | NormalizePollingWriteCommand | resolved | string Drilling.Common.Interface.CBeamExpander.NormalizePollingWriteCommand(string) · Drilling.Common/Interface/Serial/CBeamExpander.cs:317 |
| 289 | PollPosition | resolved | string Drilling.Common.Interface.CBeamExpander.PollPosition(string, long, System.Threading.CancellationToken) · Drilling.Common/Interface/Serial/CBeamExpander.cs:295 |
| 290 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 292 | TryReadBeamPosition | resolved | bool Drilling.Common.Interface.CBeamExpander.TryReadBeamPosition(string, out double, string?) · Drilling.Common/Interface/Serial/CBeamExpander.cs:431 |
| 292 | position.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 287 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizePollingWriteCommand(command) |
| 287 | local-declaration | 지역 변수를 선언합니다: var poll = NormalizePollingWriteCommand(command); |
| 287 | variable-initializer | 변수의 초기값을 지정합니다: poll = NormalizePollingWriteCommand(command) |
| 288 | conditional-expression | 조건에 따라 결과식을 선택합니다: poll == "#7:" ? "M1" : "M2" |
| 288 | local-declaration | 지역 변수를 선언합니다: var tag = poll == "#7:" ? "M1" : "M2"; |
| 288 | variable-initializer | 변수의 초기값을 지정합니다: tag = poll == "#7:" ? "M1" : "M2" |
| 289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PollPosition(poll, long.MaxValue, token) |
| 289 | local-declaration | 지역 변수를 선언합니다: var response = PollPosition(poll, long.MaxValue, token); |
| 289 | variable-initializer | 변수의 초기값을 지정합니다: response = PollPosition(poll, long.MaxValue, token) |
| 290 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(response) |
| 290 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(response)) |
| 291 | return | 호출자에게 값 또는 제어를 반환합니다: return "ERR:-1"; |
| 292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryReadBeamPosition(response, out var position) |
| 292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: position.ToString("F3", CultureInfo.InvariantCulture) |
| 292 | conditional-expression | 조건에 따라 결과식을 선택합니다: TryReadBeamPosition(response, out var position) ? $"{tag}:{position.ToString("F3", CultureInfo.InvariantCulture)}" : "ERR:-2" |
| 292 | return | 호출자에게 값 또는 제어를 반환합니다: return TryReadBeamPosition(response, out var position) ? $"{tag}:{position.ToString("F3", CultureInfo.InvariantCulture)}" : "ERR:-2"; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SendPolling"]
 N0["L290 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PollPosition` · L295–309

[Drilling.Common/Interface/Serial/CBeamExpander.cs:295–309](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L295-L309)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CBeamExpander.PollPosition(string, long, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:301:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | string | None | False /  |
| expiresAt | long | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:237–237](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L237-L237) | PollPosition | False |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:289–289](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L289-L289) | PollPosition | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 297 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 298 | SerialPort!.DiscardInBuffer | unresolved | None |
| 299 | SerialPort.DiscardOutBuffer | unresolved | None |
| 300 | SerialPort.Write | unresolved | None |
| 303 | ReadDeviceResponse | resolved | string Drilling.Common.Interface.CBeamExpander.ReadDeviceResponse(long, System.Threading.CancellationToken) · Drilling.Common/Interface/Serial/CBeamExpander.cs:349 |
| 307 | SerialPort.ReadExisting | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 297 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SerialPort!.DiscardInBuffer() |
| 299 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SerialPort.DiscardOutBuffer() |
| 300 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SerialPort.Write(command) |
| 301 | try | 예외 처리 범위입니다: try |
| 303 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDeviceResponse(expiresAt, token) |
| 303 | return | 호출자에게 값 또는 제어를 반환합니다: return ReadDeviceResponse(expiresAt, token); |
| 305 | catch | 지정 예외를 처리합니다: catch (TimeoutException) |
| 307 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SerialPort.ReadExisting() |
| 307 | return | 호출자에게 값 또는 제어를 반환합니다: return SerialPort.ReadExisting(); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["PollPosition"]
 N0["L301 try"]
 M -->|포함| N0
 N1["L305 catch"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NormalizeAckWriteCommand` · L311–315

[Drilling.Common/Interface/Serial/CBeamExpander.cs:311–315](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L311-L315)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CBeamExpander.NormalizeAckWriteCommand(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:301:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:197–197](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L197-L197) | NormalizeAckWriteCommand | False |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:260–260](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L260-L260) | NormalizeAckWriteCommand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 313 | command.Trim | resolved | string string.Trim() |
| 314 | text.EndsWith | resolved | bool string.EndsWith(char) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.Trim() |
| 313 | local-declaration | 지역 변수를 선언합니다: var text = command.Trim(); |
| 313 | variable-initializer | 변수의 초기값을 지정합니다: text = command.Trim() |
| 314 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.EndsWith('!') |
| 314 | conditional-expression | 조건에 따라 결과식을 선택합니다: text.EndsWith('!') ? text[..^1] : text |
| 314 | return | 호출자에게 값 또는 제어를 반환합니다: return text.EndsWith('!') ? text[..^1] : text; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NormalizePollingWriteCommand` · L317–325

[Drilling.Common/Interface/Serial/CBeamExpander.cs:317–325](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L317-L325)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CBeamExpander.NormalizePollingWriteCommand(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:301:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:287–287](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L287-L287) | NormalizePollingWriteCommand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 319 | NormalizePollingCommand | resolved | string Drilling.Common.Interface.CBeamExpander.NormalizePollingCommand(string) · Drilling.Common/Interface/Serial/CBeamExpander.cs:333 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 319 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizePollingCommand(command) |
| 319 | return | 호출자에게 값 또는 제어를 반환합니다: return NormalizePollingCommand(command) switch { "7" => "#7:", "8" => "#8:", _ => command }; |
| 319 | switch-expression | 값별 결과식을 선택합니다: NormalizePollingCommand(command) switch { "7" => "#7:", "8" => "#8:", _ => command } |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["NormalizePollingWriteCommand"]
 N0["L319 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsPollingCommand` · L327–331

[Drilling.Common/Interface/Serial/CBeamExpander.cs:327–331](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L327-L331)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CBeamExpander.IsPollingCommand(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:301:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:204–204](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L204-L204) | IsPollingCommand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 329 | NormalizePollingCommand | resolved | string Drilling.Common.Interface.CBeamExpander.NormalizePollingCommand(string) · Drilling.Common/Interface/Serial/CBeamExpander.cs:333 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 329 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizePollingCommand(command) |
| 329 | local-declaration | 지역 변수를 선언합니다: var normalized = NormalizePollingCommand(command); |
| 329 | variable-initializer | 변수의 초기값을 지정합니다: normalized = NormalizePollingCommand(command) |
| 330 | return | 호출자에게 값 또는 제어를 반환합니다: return normalized is "7" or "8"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NormalizePollingCommand` · L333–347

[Drilling.Common/Interface/Serial/CBeamExpander.cs:333–347](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L333-L347)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CBeamExpander.NormalizePollingCommand(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:301:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:319–319](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L319-L319) | NormalizePollingCommand | False |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:329–329](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L329-L329) | NormalizePollingCommand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 335 | command.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 335 | command.Trim | resolved | string string.Trim() |
| 336 | text.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 341 | text.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 335 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.Trim().ToUpperInvariant() |
| 335 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.Trim() |
| 335 | local-declaration | 지역 변수를 선언합니다: var text = command.Trim().ToUpperInvariant(); |
| 335 | variable-initializer | 변수의 초기값을 지정합니다: text = command.Trim().ToUpperInvariant() |
| 336 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.StartsWith("#7:", StringComparison.Ordinal) |
| 336 | if | 조건에 따라 분기합니다: if (text.StartsWith("#7:", StringComparison.Ordinal)) |
| 338 | return | 호출자에게 값 또는 제어를 반환합니다: return "7"; |
| 341 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.StartsWith("#8:", StringComparison.Ordinal) |
| 341 | if | 조건에 따라 분기합니다: if (text.StartsWith("#8:", StringComparison.Ordinal)) |
| 343 | return | 호출자에게 값 또는 제어를 반환합니다: return "8"; |
| 346 | return | 호출자에게 값 또는 제어를 반환합니다: return ""; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["NormalizePollingCommand"]
 N0["L336 if"]
 M -->|포함| N0
 N1["L341 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadDeviceResponse` · L349–378

[Drilling.Common/Interface/Serial/CBeamExpander.cs:349–378](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L349-L378)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CBeamExpander.ReadDeviceResponse(long, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:301:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| expiresAt | long | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:303–303](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L303-L303) | ReadDeviceResponse | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 351 | new StringBuilder | resolved | System.Text.StringBuilder.StringBuilder() |
| 352 | Math.Min | candidate | OverloadResolutionFailure |
| 355 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 357 | WaitUntilNextPoll | candidate | OverloadResolutionFailure |
| 360 | SerialPort.ReadChar | unresolved | None |
| 371 | builder.Append | resolved | System.Text.StringBuilder System.Text.StringBuilder.Append(char) |
| 374 | Math.Min | resolved | long System.Math.Min(long, long) |
| 377 | builder.ToString | resolved · 동적 구현 선택 가능 | string System.Text.StringBuilder.ToString() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 351 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StringBuilder() |
| 351 | local-declaration | 지역 변수를 선언합니다: var builder = new StringBuilder(); |
| 351 | variable-initializer | 변수의 초기값을 지정합니다: builder = new StringBuilder() |
| 352 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(expiresAt, Environment.TickCount64 + SerialPort!.ReadTimeout) |
| 352 | local-declaration | 지역 변수를 선언합니다: var waitUntil = Math.Min(expiresAt, Environment.TickCount64 + SerialPort!.ReadTimeout); |
| 352 | variable-initializer | 변수의 초기값을 지정합니다: waitUntil = Math.Min(expiresAt, Environment.TickCount64 + SerialPort!.ReadTimeout) |
| 353 | while | 조건을 먼저 확인하며 반복합니다: while (builder.Length < MaxResponseLength) |
| 355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 356 | while | 조건을 먼저 확인하며 반복합니다: while (SerialPort.BytesToRead == 0 && Environment.TickCount64 < waitUntil) |
| 357 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WaitUntilNextPoll(waitUntil, ResponsePollIntervalMs, token) |
| 358 | if | 조건에 따라 분기합니다: if (Environment.TickCount64 >= expiresAt &#124;&#124; SerialPort.BytesToRead == 0) |
| 359 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 360 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SerialPort.ReadChar() |
| 360 | local-declaration | 지역 변수를 선언합니다: var value = SerialPort.ReadChar(); |
| 360 | variable-initializer | 변수의 초기값을 지정합니다: value = SerialPort.ReadChar() |
| 361 | if | 조건에 따라 분기합니다: if (value < 0) |
| 362 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 363 | local-declaration | 지역 변수를 선언합니다: var character = (char)value; |
| 363 | variable-initializer | 변수의 초기값을 지정합니다: character = (char)value |
| 364 | if | 조건에 따라 분기합니다: if (character is '\r' or '\n') |
| 366 | if | 조건에 따라 분기합니다: if (builder.Length > 0) |
| 367 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 368 | continue | 다음 반복으로 진행합니다: continue; |
| 371 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: builder.Append(character) |
| 372 | if | 조건에 따라 분기합니다: if (character == '!') |
| 373 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 374 | assignment | 값을 대상에 대입합니다: waitUntil = Math.Min(expiresAt, Environment.TickCount64 + ResponseQuietTimeoutMs) |
| 374 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(expiresAt, Environment.TickCount64 + ResponseQuietTimeoutMs) |
| 377 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: builder.ToString() |
| 377 | return | 호출자에게 값 또는 제어를 반환합니다: return builder.ToString(); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadDeviceResponse"]
 N0["L353 while"]
 M -->|포함| N0
 N1["L356 while"]
 N0 -->|포함| N1
 N2["L358 if"]
 N0 -->|포함| N2
 N3["L361 if"]
 N0 -->|포함| N3
 N4["L364 if"]
 N0 -->|포함| N4
 N5["L366 if"]
 N4 -->|포함| N5
 N6["L372 if"]
 N0 -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `WaitUntilNextPoll` · L380–386

[Drilling.Common/Interface/Serial/CBeamExpander.cs:380–386](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L380-L386)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CBeamExpander.WaitUntilNextPoll(long, int, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:301:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| expiresAt | long | None | False /  |
| intervalMs | int | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:245–245](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L245-L245) | WaitUntilNextPoll | False |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:279–279](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L279-L279) | WaitUntilNextPoll | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 382 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 383 | Math.Min | resolved | long System.Math.Min(long, long) |
| 385 | Thread.Sleep | resolved | void System.Threading.Thread.Sleep(int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 383 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(intervalMs, expiresAt - Environment.TickCount64) |
| 383 | local-declaration | 지역 변수를 선언합니다: var delay = (int)Math.Min(intervalMs, expiresAt - Environment.TickCount64); |
| 383 | variable-initializer | 변수의 초기값을 지정합니다: delay = (int)Math.Min(intervalMs, expiresAt - Environment.TickCount64) |
| 384 | if | 조건에 따라 분기합니다: if (delay > 0) |
| 385 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Thread.Sleep(delay) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["WaitUntilNextPoll"]
 N0["L384 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ToMotorStep` · L388–391

[Drilling.Common/Interface/Serial/CBeamExpander.cs:388–391](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L388-L391)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Interface.CBeamExpander.ToMotorStep(double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:301:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L30-L30) | ToMotorStep | False |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L31-L31) | ToMotorStep | False |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L44-L44) | ToMotorStep | False |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L44-L44) | ToMotorStep | False |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:45–45](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L45-L45) | ToMotorStep | False |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:46–46](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L46-L46) | ToMotorStep | False |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:218–218](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L218-L218) | ToMotorStep | False |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:219–219](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L219-L219) | ToMotorStep | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 390 | Math.Clamp | resolved | int System.Math.Clamp(int, int, int) |
| 390 | Math.Round | resolved | double System.Math.Round(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp((int)Math.Round(value), 0, 4500) |
| 390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Round(value) |
| 390 | return | 호출자에게 값 또는 제어를 반환합니다: return Math.Clamp((int)Math.Round(value), 0, 4500); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateSimulationResponse` · L393–402

[Drilling.Common/Interface/Serial/CBeamExpander.cs:393–402](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L393-L402)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CBeamExpander.CreateSimulationResponse(Drilling.Common.Interface.EN_BET_COMMAND, double, double, Drilling.Common.Interface.ST_BET_STATUS) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:301:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | Drilling.Common.Interface.EN_BET_COMMAND | None | False /  |
| magnification | double | None | False /  |
| divergence | double | None | False /  |
| current | Drilling.Common.Interface.ST_BET_STATUS | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:57–57](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L57-L57) | CreateSimulationResponse | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 397 | current.CurrentMagnification.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 398 | current.CurrentDivergence.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 399 | magnification.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 399 | divergence.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 395 | return | 호출자에게 값 또는 제어를 반환합니다: return command switch { EN_BET_COMMAND.PollMagnificationPosition or EN_BET_COMMAND.Refresh => $"M2:{current.CurrentMagnification.ToString("F3", CultureInfo.InvariantCulture)}", EN_BET_COMMAND.PollDivergencePosition => $"M1:{curren |
| 395 | switch-expression | 값별 결과식을 선택합니다: command switch { EN_BET_COMMAND.PollMagnificationPosition or EN_BET_COMMAND.Refresh => $"M2:{current.CurrentMagnification.ToString("F3", CultureInfo.InvariantCulture)}", EN_BET_COMMAND.PollDivergencePosition => $"M1:{current.Curre |
| 397 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: current.CurrentMagnification.ToString("F3", CultureInfo.InvariantCulture) |
| 398 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: current.CurrentDivergence.ToString("F3", CultureInfo.InvariantCulture) |
| 399 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: magnification.ToString("F3", CultureInfo.InvariantCulture) |
| 399 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: divergence.ToString("F3", CultureInfo.InvariantCulture) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CreateSimulationResponse"]
 N0["L395 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadError` · L404–422

[Drilling.Common/Interface/Serial/CBeamExpander.cs:404–422](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L404-L422)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_BET_ERROR Drilling.Common.Interface.CBeamExpander.ReadError(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.Common.Interface.EN_BET_ERROR |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:301:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| response | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L63-L63) | ReadError | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 406 | response.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 407 | response.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 409 | response.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 410 | int.TryParse | resolved | bool int.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 406 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: response.StartsWith(MoveTimeoutPrefix, StringComparison.Ordinal) |
| 406 | if | 조건에 따라 분기합니다: if (response.StartsWith(MoveTimeoutPrefix, StringComparison.Ordinal) &#124;&#124; response.StartsWith(AckTimeoutPrefix, StringComparison.Ordinal)) |
| 407 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: response.StartsWith(AckTimeoutPrefix, StringComparison.Ordinal) |
| 408 | return | 호출자에게 값 또는 제어를 반환합니다: return EN_BET_ERROR.Timeout; |
| 409 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: response.StartsWith("ERR:", StringComparison.OrdinalIgnoreCase) |
| 409 | conditional-expression | 조건에 따라 결과식을 선택합니다: response.StartsWith("ERR:", StringComparison.OrdinalIgnoreCase) ? response[4..] : "" |
| 409 | local-declaration | 지역 변수를 선언합니다: var value = response.StartsWith("ERR:", StringComparison.OrdinalIgnoreCase) ? response[4..] : ""; |
| 409 | variable-initializer | 변수의 초기값을 지정합니다: value = response.StartsWith("ERR:", StringComparison.OrdinalIgnoreCase) ? response[4..] : "" |
| 410 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(value, NumberStyles.Integer, CultureInfo.InvariantCulture, out var code) |
| 410 | if | 조건에 따라 분기합니다: if (!int.TryParse(value, NumberStyles.Integer, CultureInfo.InvariantCulture, out var code)) |
| 412 | return | 호출자에게 값 또는 제어를 반환합니다: return EN_BET_ERROR.Error; |
| 415 | return | 호출자에게 값 또는 제어를 반환합니다: return code switch { -99 => EN_BET_ERROR.NotSupported, -2 => EN_BET_ERROR.InvalidResponse, -1 => EN_BET_ERROR.Timeout, _ => EN_BET_ERROR.Error }; |
| 415 | switch-expression | 값별 결과식을 선택합니다: code switch { -99 => EN_BET_ERROR.NotSupported, -2 => EN_BET_ERROR.InvalidResponse, -1 => EN_BET_ERROR.Timeout, _ => EN_BET_ERROR.Error } |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadError"]
 N0["L406 if"]
 M -->|포함| N0
 N1["L410 if"]
 M -->|포함| N1
 N2["L415 switch-expression"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadTaggedDouble` · L424–429

[Drilling.Common/Interface/Serial/CBeamExpander.cs:424–429](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L424-L429)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Interface.CBeamExpander.ReadTaggedDouble(string, string, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:301:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| response | string | None | False /  |
| tag | string | None | False /  |
| defaultValue | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:122–122](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L122-L122) | ReadTaggedDouble | False |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:123–123](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L123-L123) | ReadTaggedDouble | False |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:128–128](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L128-L128) | ReadTaggedDouble | False |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:129–129](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L129-L129) | ReadTaggedDouble | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 427 | response.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 428 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 426 | local-declaration | 지역 변수를 선언합니다: var prefix = $"{tag}:"; |
| 426 | variable-initializer | 변수의 초기값을 지정합니다: prefix = $"{tag}:" |
| 427 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: response.StartsWith(prefix, StringComparison.OrdinalIgnoreCase) |
| 427 | conditional-expression | 조건에 따라 결과식을 선택합니다: response.StartsWith(prefix, StringComparison.OrdinalIgnoreCase) ? response[prefix.Length..] : response |
| 427 | local-declaration | 지역 변수를 선언합니다: var value = response.StartsWith(prefix, StringComparison.OrdinalIgnoreCase) ? response[prefix.Length..] : response; |
| 427 | variable-initializer | 변수의 초기값을 지정합니다: value = response.StartsWith(prefix, StringComparison.OrdinalIgnoreCase) ? response[prefix.Length..] : response |
| 428 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out var result) |
| 428 | conditional-expression | 조건에 따라 결과식을 선택합니다: double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out var result) ? result : defaultValue |
| 428 | return | 호출자에게 값 또는 제어를 반환합니다: return double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out var result) ? result : defaultValue; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryReadBeamPosition` · L431–467

[Drilling.Common/Interface/Serial/CBeamExpander.cs:431–467](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L431-L467)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CBeamExpander.TryReadBeamPosition(string, out double, string?) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:301:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| response | string | None | False /  |
| position | double | Out | False /  |
| poll | string? | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:238–238](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L238-L238) | TryReadBeamPosition | False |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:292–292](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L292-L292) | TryReadBeamPosition | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 433 | response.Trim | resolved | string string.Trim() |
| 434 | text.IndexOf | resolved | int string.IndexOf(char, System.StringComparison) |
| 440 | text.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 441 | text.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 447 | value.EndsWith | resolved | bool string.EndsWith(char) |
| 449 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 450 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 458 | new string | resolved | string.String(char[]?) |
| 458 | value.TakeWhile(MatchesChar).ToArray | resolved | char[] System.Collections.Generic.IEnumerable<char>.ToArray<char>() |
| 458 | value.TakeWhile | resolved | System.Collections.Generic.IEnumerable<char> System.Collections.Generic.IEnumerable<char>.TakeWhile<char>(System.Func<char, bool>) |
| 459 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 459 | double.IsFinite | resolved | bool double.IsFinite(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 433 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: response.Trim() |
| 433 | local-declaration | 지역 변수를 선언합니다: var text = response.Trim(); |
| 433 | variable-initializer | 변수의 초기값을 지정합니다: text = response.Trim() |
| 434 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.IndexOf(':', StringComparison.Ordinal) |
| 434 | local-declaration | 지역 변수를 선언합니다: var colonIndex = text.IndexOf(':', StringComparison.Ordinal); |
| 434 | variable-initializer | 변수의 초기값을 지정합니다: colonIndex = text.IndexOf(':', StringComparison.Ordinal) |
| 435 | conditional-expression | 조건에 따라 결과식을 선택합니다: colonIndex >= 0 ? text[(colonIndex + 1)..] : text |
| 435 | local-declaration | 지역 변수를 선언합니다: var value = colonIndex >= 0 ? text[(colonIndex + 1)..] : text; |
| 435 | variable-initializer | 변수의 초기값을 지정합니다: value = colonIndex >= 0 ? text[(colonIndex + 1)..] : text |
| 436 | if | 조건에 따라 분기합니다: if (poll is not null) |
| 439 | conditional-expression | 조건에 따라 결과식을 선택합니다: poll == "#7:" ? "M1:" : "M2:" |
| 439 | local-declaration | 지역 변수를 선언합니다: var tag = poll == "#7:" ? "M1:" : "M2:"; |
| 439 | variable-initializer | 변수의 초기값을 지정합니다: tag = poll == "#7:" ? "M1:" : "M2:" |
| 440 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.StartsWith(poll, StringComparison.Ordinal) |
| 440 | if | 조건에 따라 분기합니다: if (colonIndex >= 0 && !text.StartsWith(poll, StringComparison.Ordinal) && !text.StartsWith(tag, StringComparison.OrdinalIgnoreCase)) |
| 441 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.StartsWith(tag, StringComparison.OrdinalIgnoreCase) |
| 443 | assignment | 값을 대상에 대입합니다: position = 0 |
| 444 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 447 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.EndsWith('!') |
| 447 | if | 조건에 따라 분기합니다: if (value.EndsWith('!')) |
| 448 | assignment | 값을 대상에 대입합니다: value = value[..^1] |
| 449 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out position) |
| 449 | return | 호출자에게 값 또는 제어를 반환합니다: return double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out position) && double.IsFinite(position); |
| 450 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(position) |
| 458 | assignment | 값을 대상에 대입합니다: value = new string (value.TakeWhile(MatchesChar).ToArray()) |
| 458 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new string (value.TakeWhile(MatchesChar).ToArray()) |
| 458 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.TakeWhile(MatchesChar).ToArray() |
| 458 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.TakeWhile(MatchesChar) |
| 459 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out var step) |
| 459 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(step) |
| 459 | if | 조건에 따라 분기합니다: if (!double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out var step) &#124;&#124; !double.IsFinite(step)) |
| 461 | assignment | 값을 대상에 대입합니다: position = 0.0 |
| 462 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 465 | assignment | 값을 대상에 대입합니다: position = step |
| 466 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryReadBeamPosition"]
 N0["L436 if"]
 M -->|포함| N0
 N1["L440 if"]
 N0 -->|포함| N1
 N2["L447 if"]
 N0 -->|포함| N2
 N3["L459 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `MatchesChar` · L453–456

[Drilling.Common/Interface/Serial/CBeamExpander.cs:453–456](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L453-L456)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool MatchesChar(char) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:301:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| character | char | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 455 | char.IsDigit | resolved | bool char.IsDigit(char) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 455 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: char.IsDigit(character) |
| 455 | return | 호출자에게 값 또는 제어를 반환합니다: return char.IsDigit(character) &#124;&#124; character == '-' &#124;&#124; character == '+' &#124;&#124; character == '.'; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `InitMotor` · L472–472

[Drilling.Common/Interface/Serial/CBeamExpander.cs:472–472](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L472-L472)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_BET_COMMAND.InitMotor |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_BET_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:19301:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `MoveManual` · L473–473

[Drilling.Common/Interface/Serial/CBeamExpander.cs:473–473](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L473-L473)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_BET_COMMAND.MoveManual |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_BET_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:19301:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `MoveMagnification` · L474–474

[Drilling.Common/Interface/Serial/CBeamExpander.cs:474–474](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L474-L474)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_BET_COMMAND.MoveMagnification |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_BET_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:19301:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `MoveDivergence` · L475–475

[Drilling.Common/Interface/Serial/CBeamExpander.cs:475–475](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L475-L475)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_BET_COMMAND.MoveDivergence |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_BET_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:19301:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `MoveTable` · L476–476

[Drilling.Common/Interface/Serial/CBeamExpander.cs:476–476](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L476-L476)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_BET_COMMAND.MoveTable |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_BET_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:19301:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Stop` · L477–477

[Drilling.Common/Interface/Serial/CBeamExpander.cs:477–477](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L477-L477)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_BET_COMMAND.Stop |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_BET_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:19301:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `ResetAlarm` · L478–478

[Drilling.Common/Interface/Serial/CBeamExpander.cs:478–478](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L478-L478)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_BET_COMMAND.ResetAlarm |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_BET_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:19301:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Refresh` · L479–479

[Drilling.Common/Interface/Serial/CBeamExpander.cs:479–479](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L479-L479)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_BET_COMMAND.Refresh |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_BET_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:19301:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `PollMagnificationPosition` · L480–480

[Drilling.Common/Interface/Serial/CBeamExpander.cs:480–480](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L480-L480)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_BET_COMMAND.PollMagnificationPosition |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_BET_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:19301:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `PollDivergencePosition` · L481–481

[Drilling.Common/Interface/Serial/CBeamExpander.cs:481–481](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L481-L481)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_BET_COMMAND.PollDivergencePosition |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_BET_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:19301:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Ok` · L486–486

[Drilling.Common/Interface/Serial/CBeamExpander.cs:486–486](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L486-L486)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_BET_ERROR.Ok |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_BET_ERROR |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:19533:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Error` · L487–487

[Drilling.Common/Interface/Serial/CBeamExpander.cs:487–487](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L487-L487)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_BET_ERROR.Error |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_BET_ERROR |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:19533:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Timeout` · L488–488

[Drilling.Common/Interface/Serial/CBeamExpander.cs:488–488](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L488-L488)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_BET_ERROR.Timeout |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_BET_ERROR |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:19533:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `InvalidResponse` · L489–489

[Drilling.Common/Interface/Serial/CBeamExpander.cs:489–489](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L489-L489)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_BET_ERROR.InvalidResponse |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_BET_ERROR |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:19533:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `NotSupported` · L490–490

[Drilling.Common/Interface/Serial/CBeamExpander.cs:490–490](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L490-L490)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_BET_ERROR.NotSupported |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_BET_ERROR |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:19533:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `DefaultRowBeamSize` · L511–511

[Drilling.Common/Interface/Serial/CBeamExpander.cs:511–511](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L511-L511)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Interface.ST_BET_TABLE_DATA.DefaultRowBeamSize |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:20158:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 511 | variable-initializer | 변수의 초기값을 지정합니다: DefaultRowBeamSize = 32.64 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `SpotSize` · L512–518

[Drilling.Common/Interface/Serial/CBeamExpander.cs:512–518](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L512-L518)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Interface.ST_BET_TABLE_DATA.SpotSize |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:20158:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_SpotSize` · L514–517

[Drilling.Common/Interface/Serial/CBeamExpander.cs:514–517](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/Serial/CBeamExpander.cs#L514-L517)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Interface.ST_BET_TABLE_DATA.SpotSize.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:20158:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 516 | conditional-expression | 조건에 따라 결과식을 선택합니다: Magnification == 0.0 ? 0.001 : (DefaultRowBeamSize / Magnification) / 1000.0 |
| 516 | return | 호출자에게 값 또는 제어를 반환합니다: return Magnification == 0.0 ? 0.001 : (DefaultRowBeamSize / Magnification) / 1000.0; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/Drilling.Common/Interface/Serial/CBeamExpander.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
