# Drilling.Common/Interface/Serial/CBeamExpander.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 543678f2c0c5632cfffefca3a42214eb50f93a8c |
| 원본 SHA256 | f8df6455c74ec633b7b1104e8a349d1dc6e3cd3f893804092a0da3d0f0da1943 |
| 파일 분류 | code |
| 원본 크기/행 | 19,554 bytes / 500 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs) |

## 파일의 역할과 읽는 순서

외부 통신과 장치 인터페이스를 연결합니다. 요청 생성·전송·수신·장치 실행을 같은 의미로 합치지 않습니다.

![파일 관계도](../../../../diagrams/files/a4bfddc62b0618c04a3f.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CBeamExpander | ClassDeclaration | 12–449 | CBeamExpander: CSerialComm(data, option) |
| EN_BET_COMMAND | EnumDeclaration | 451–463 | EN_BET_COMMAND |
| EN_BET_ERROR | EnumDeclaration | 465–472 | EN_BET_ERROR |
| ST_BET_STATUS | RecordDeclaration | 474–489 | ST_BET_STATUS |
| ST_BET_TABLE_DATA | RecordDeclaration | 490–500 | ST_BET_TABLE_DATA |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| CommandAckTimeoutMs | FieldDeclaration | L16–16 | int Drilling.Common.Interface.CBeamExpander.CommandAckTimeoutMs |
| AxisSettleTimeoutMs | FieldDeclaration | L17–17 | int Drilling.Common.Interface.CBeamExpander.AxisSettleTimeoutMs |
| AxisSettleTolerance | FieldDeclaration | L18–18 | double Drilling.Common.Interface.CBeamExpander.AxisSettleTolerance |
| MoveTimeoutPrefix | FieldDeclaration | L19–19 | string Drilling.Common.Interface.CBeamExpander.MoveTimeoutPrefix |
| ResponseQuietTimeoutMs | FieldDeclaration | L20–20 | int Drilling.Common.Interface.CBeamExpander.ResponseQuietTimeoutMs |
| ResponsePollIntervalMs | FieldDeclaration | L21–21 | int Drilling.Common.Interface.CBeamExpander.ResponsePollIntervalMs |
| MaxResponseLength | FieldDeclaration | L22–22 | int Drilling.Common.Interface.CBeamExpander.MaxResponseLength |
| Build | MethodDeclaration | L23–37 | string Drilling.Common.Interface.CBeamExpander.Build(Drilling.Common.Interface.EN_BET_COMMAND, double, double) |
| BuildLogText | MethodDeclaration | L39–47 | string Drilling.Common.Interface.CBeamExpander.BuildLogText(Drilling.Common.Interface.EN_BET_COMMAND, double, double) |
| IsSuccessResponse | MethodDeclaration | L49–52 | bool Drilling.Common.Interface.CBeamExpander.IsSuccessResponse(string) |
| Apply | MethodDeclaration | L54–133 | Drilling.Common.Interface.ST_BET_STATUS Drilling.Common.Interface.CBeamExpander.Apply(Drilling.Common.Interface.EN_BET_COMMAND, double, double, string, Drilling.Common.Interface.ST_BET_STATUS, bool) |
| Execute | MethodDeclaration | L135–146 | System.Threading.Tasks.Task<string> Drilling.Common.Interface.CBeamExpander.Execute(string, System.Threading.CancellationToken) |
| ExecuteBeamExpander | MethodDeclaration | L148–179 | System.Threading.Tasks.Task<string> Drilling.Common.Interface.CBeamExpander.ExecuteBeamExpander(string, System.Threading.CancellationToken) |
| SelectValue | LocalFunctionStatement | L161–164 | string SelectValue() |
| ExecuteCommand | MethodDeclaration | L181–210 | string Drilling.Common.Interface.CBeamExpander.ExecuteCommand(string, System.Threading.CancellationToken) |
| SendMove | MethodDeclaration | L212–219 | string Drilling.Common.Interface.CBeamExpander.SendMove(double, double, System.Threading.CancellationToken) |
| MoveAxis | MethodDeclaration | L221–249 | string Drilling.Common.Interface.CBeamExpander.MoveAxis(bool, int, System.Threading.CancellationToken) |
| SendAndWaitAck | MethodDeclaration | L251–265 | void Drilling.Common.Interface.CBeamExpander.SendAndWaitAck(string, System.Threading.CancellationToken) |
| SendPolling | MethodDeclaration | L267–275 | string Drilling.Common.Interface.CBeamExpander.SendPolling(string, System.Threading.CancellationToken) |
| PollPosition | MethodDeclaration | L277–291 | string Drilling.Common.Interface.CBeamExpander.PollPosition(string, long, System.Threading.CancellationToken) |
| NormalizeAckWriteCommand | MethodDeclaration | L293–297 | string Drilling.Common.Interface.CBeamExpander.NormalizeAckWriteCommand(string) |
| NormalizePollingWriteCommand | MethodDeclaration | L299–307 | string Drilling.Common.Interface.CBeamExpander.NormalizePollingWriteCommand(string) |
| IsPollingCommand | MethodDeclaration | L309–313 | bool Drilling.Common.Interface.CBeamExpander.IsPollingCommand(string) |
| NormalizePollingCommand | MethodDeclaration | L315–329 | string Drilling.Common.Interface.CBeamExpander.NormalizePollingCommand(string) |
| ReadDeviceResponse | MethodDeclaration | L331–360 | string Drilling.Common.Interface.CBeamExpander.ReadDeviceResponse(long, System.Threading.CancellationToken) |
| WaitUntilNextPoll | MethodDeclaration | L362–368 | void Drilling.Common.Interface.CBeamExpander.WaitUntilNextPoll(long, int, System.Threading.CancellationToken) |
| ToMotorStep | MethodDeclaration | L370–373 | int Drilling.Common.Interface.CBeamExpander.ToMotorStep(double) |
| CreateSimulationResponse | MethodDeclaration | L375–384 | string Drilling.Common.Interface.CBeamExpander.CreateSimulationResponse(Drilling.Common.Interface.EN_BET_COMMAND, double, double, Drilling.Common.Interface.ST_BET_STATUS) |
| ReadError | MethodDeclaration | L386–403 | Drilling.Common.Interface.EN_BET_ERROR Drilling.Common.Interface.CBeamExpander.ReadError(string) |
| ReadTaggedDouble | MethodDeclaration | L405–410 | double Drilling.Common.Interface.CBeamExpander.ReadTaggedDouble(string, string, double) |
| TryReadBeamPosition | MethodDeclaration | L412–448 | bool Drilling.Common.Interface.CBeamExpander.TryReadBeamPosition(string, out double, string?) |
| MatchesChar | LocalFunctionStatement | L434–437 | bool MatchesChar(char) |
| InitMotor | EnumMemberDeclaration | L453–453 | Drilling.Common.Interface.EN_BET_COMMAND.InitMotor |
| MoveManual | EnumMemberDeclaration | L454–454 | Drilling.Common.Interface.EN_BET_COMMAND.MoveManual |
| MoveMagnification | EnumMemberDeclaration | L455–455 | Drilling.Common.Interface.EN_BET_COMMAND.MoveMagnification |
| MoveDivergence | EnumMemberDeclaration | L456–456 | Drilling.Common.Interface.EN_BET_COMMAND.MoveDivergence |
| MoveTable | EnumMemberDeclaration | L457–457 | Drilling.Common.Interface.EN_BET_COMMAND.MoveTable |
| Stop | EnumMemberDeclaration | L458–458 | Drilling.Common.Interface.EN_BET_COMMAND.Stop |
| ResetAlarm | EnumMemberDeclaration | L459–459 | Drilling.Common.Interface.EN_BET_COMMAND.ResetAlarm |
| Refresh | EnumMemberDeclaration | L460–460 | Drilling.Common.Interface.EN_BET_COMMAND.Refresh |
| PollMagnificationPosition | EnumMemberDeclaration | L461–461 | Drilling.Common.Interface.EN_BET_COMMAND.PollMagnificationPosition |
| PollDivergencePosition | EnumMemberDeclaration | L462–462 | Drilling.Common.Interface.EN_BET_COMMAND.PollDivergencePosition |
| Ok | EnumMemberDeclaration | L467–467 | Drilling.Common.Interface.EN_BET_ERROR.Ok |
| Error | EnumMemberDeclaration | L468–468 | Drilling.Common.Interface.EN_BET_ERROR.Error |
| Timeout | EnumMemberDeclaration | L469–469 | Drilling.Common.Interface.EN_BET_ERROR.Timeout |
| InvalidResponse | EnumMemberDeclaration | L470–470 | Drilling.Common.Interface.EN_BET_ERROR.InvalidResponse |
| NotSupported | EnumMemberDeclaration | L471–471 | Drilling.Common.Interface.EN_BET_ERROR.NotSupported |
| DefaultRowBeamSize | FieldDeclaration | L492–492 | double Drilling.Common.Interface.ST_BET_TABLE_DATA.DefaultRowBeamSize |
| SpotSize | PropertyDeclaration | L493–499 | double Drilling.Common.Interface.ST_BET_TABLE_DATA.SpotSize |
| get_SpotSize | GetAccessorDeclaration | L495–498 | double Drilling.Common.Interface.ST_BET_TABLE_DATA.SpotSize.get |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `CommandAckTimeoutMs` · L16–16

[Drilling.Common/Interface/Serial/CBeamExpander.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L16-L16)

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

[Drilling.Common/Interface/Serial/CBeamExpander.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L17-L17)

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

[Drilling.Common/Interface/Serial/CBeamExpander.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L18-L18)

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

[Drilling.Common/Interface/Serial/CBeamExpander.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L19-L19)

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

### FieldDeclaration `ResponseQuietTimeoutMs` · L20–20

[Drilling.Common/Interface/Serial/CBeamExpander.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L20-L20)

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
| 20 | variable-initializer | 변수의 초기값을 지정합니다: ResponseQuietTimeoutMs = 50 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `ResponsePollIntervalMs` · L21–21

[Drilling.Common/Interface/Serial/CBeamExpander.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L21-L21)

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
| 21 | variable-initializer | 변수의 초기값을 지정합니다: ResponsePollIntervalMs = 5 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `MaxResponseLength` · L22–22

[Drilling.Common/Interface/Serial/CBeamExpander.cs:22–22](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L22-L22)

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
| 22 | variable-initializer | 변수의 초기값을 지정합니다: MaxResponseLength = 128 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Build` · L23–37

[Drilling.Common/Interface/Serial/CBeamExpander.cs:23–37](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L23-L37)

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
| [Drilling.Common/Interface/CInterfaceManager.cs:1378–1378](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CInterfaceManager.cs#L1378-L1378) | CBeamExpander.Build | False |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:46–46](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L46-L46) | Build | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 28 | string.Join | resolved | string string.Join(string?, params System.ReadOnlySpan<string?>) |
| 28 | magnification.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 28 | divergence.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 29 | ToMotorStep(magnification).ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 29 | ToMotorStep | resolved | int Drilling.Common.Interface.CBeamExpander.ToMotorStep(double) · Drilling.Common/Interface/Serial/CBeamExpander.cs:370 |
| 30 | ToMotorStep(divergence).ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 30 | ToMotorStep | resolved | int Drilling.Common.Interface.CBeamExpander.ToMotorStep(double) · Drilling.Common/Interface/Serial/CBeamExpander.cs:370 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 25 | return | 호출자에게 값 또는 제어를 반환합니다: return command switch { EN_BET_COMMAND.InitMotor => "#I:", EN_BET_COMMAND.MoveManual => string.Join(":", "MOVE", magnification.ToString("F3", CultureInfo.InvariantCulture), divergence.ToString("F3", CultureInfo.InvariantCulture)), |
| 25 | switch-expression | 값별 결과식을 선택합니다: command switch { EN_BET_COMMAND.InitMotor => "#I:", EN_BET_COMMAND.MoveManual => string.Join(":", "MOVE", magnification.ToString("F3", CultureInfo.InvariantCulture), divergence.ToString("F3", CultureInfo.InvariantCulture)), EN_BET |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(":", "MOVE", magnification.ToString("F3", CultureInfo.InvariantCulture), divergence.ToString("F3", CultureInfo.InvariantCulture)) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: magnification.ToString("F3", CultureInfo.InvariantCulture) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: divergence.ToString("F3", CultureInfo.InvariantCulture) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToMotorStep(magnification).ToString(CultureInfo.InvariantCulture) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToMotorStep(magnification) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToMotorStep(divergence).ToString(CultureInfo.InvariantCulture) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToMotorStep(divergence) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Build"]
 N0["L25 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildLogText` · L39–47

[Drilling.Common/Interface/Serial/CBeamExpander.cs:39–47](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L39-L47)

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
| [Drilling.Common/Interface/CInterfaceManager.cs:1379–1379](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CInterfaceManager.cs#L1379-L1379) | CBeamExpander.BuildLogText | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 43 | string.Join | resolved | string string.Join(string?, params System.ReadOnlySpan<string?>) |
| 43 | ToMotorStep(divergence).ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 43 | ToMotorStep | resolved | int Drilling.Common.Interface.CBeamExpander.ToMotorStep(double) · Drilling.Common/Interface/Serial/CBeamExpander.cs:370 |
| 43 | ToMotorStep(magnification).ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 43 | ToMotorStep | resolved | int Drilling.Common.Interface.CBeamExpander.ToMotorStep(double) · Drilling.Common/Interface/Serial/CBeamExpander.cs:370 |
| 44 | ToMotorStep(magnification).ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 44 | ToMotorStep | resolved | int Drilling.Common.Interface.CBeamExpander.ToMotorStep(double) · Drilling.Common/Interface/Serial/CBeamExpander.cs:370 |
| 45 | ToMotorStep(divergence).ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 45 | ToMotorStep | resolved | int Drilling.Common.Interface.CBeamExpander.ToMotorStep(double) · Drilling.Common/Interface/Serial/CBeamExpander.cs:370 |
| 46 | Build | resolved | string Drilling.Common.Interface.CBeamExpander.Build(Drilling.Common.Interface.EN_BET_COMMAND, double, double) · Drilling.Common/Interface/Serial/CBeamExpander.cs:23 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 41 | return | 호출자에게 값 또는 제어를 반환합니다: return command switch { EN_BET_COMMAND.MoveManual => string.Join(" / ", $"#1:{ToMotorStep(divergence).ToString(CultureInfo.InvariantCulture)}", $"#2:{ToMotorStep(magnification).ToString(CultureInfo.InvariantCulture)}"), EN_BET_COM |
| 41 | switch-expression | 값별 결과식을 선택합니다: command switch { EN_BET_COMMAND.MoveManual => string.Join(" / ", $"#1:{ToMotorStep(divergence).ToString(CultureInfo.InvariantCulture)}", $"#2:{ToMotorStep(magnification).ToString(CultureInfo.InvariantCulture)}"), EN_BET_COMMAND.Mo |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(" / ", $"#1:{ToMotorStep(divergence).ToString(CultureInfo.InvariantCulture)}", $"#2:{ToMotorStep(magnification).ToString(CultureInfo.InvariantCulture)}") |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToMotorStep(divergence).ToString(CultureInfo.InvariantCulture) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToMotorStep(divergence) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToMotorStep(magnification).ToString(CultureInfo.InvariantCulture) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToMotorStep(magnification) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToMotorStep(magnification).ToString(CultureInfo.InvariantCulture) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToMotorStep(magnification) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToMotorStep(divergence).ToString(CultureInfo.InvariantCulture) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToMotorStep(divergence) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Build(command, magnification, divergence) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildLogText"]
 N0["L41 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsSuccessResponse` · L49–52

[Drilling.Common/Interface/Serial/CBeamExpander.cs:49–52](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L49-L52)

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
| [Drilling.Common/Interface/CInterfaceManager.cs:1423–1423](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CInterfaceManager.cs#L1423-L1423) | CBeamExpander.IsSuccessResponse | False |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:57–57](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L57-L57) | IsSuccessResponse | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 51 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 51 | response.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(response) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: response.StartsWith("ERR:", StringComparison.OrdinalIgnoreCase) |
| 51 | return | 호출자에게 값 또는 제어를 반환합니다: return !string.IsNullOrWhiteSpace(response) && !response.StartsWith("ERR:", StringComparison.OrdinalIgnoreCase); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Apply` · L54–133

[Drilling.Common/Interface/Serial/CBeamExpander.cs:54–133](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L54-L133)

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
| [Drilling.Common/Interface/CInterfaceManager.cs:1393–1393](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CInterfaceManager.cs#L1393-L1393) | CBeamExpander.Apply | False |
| [Drilling.Common/Interface/CInterfaceManager.cs:1420–1420](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CInterfaceManager.cs#L1420-L1420) | CBeamExpander.Apply | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 56 | CreateSimulationResponse | resolved | string Drilling.Common.Interface.CBeamExpander.CreateSimulationResponse(Drilling.Common.Interface.EN_BET_COMMAND, double, double, Drilling.Common.Interface.ST_BET_STATUS) · Drilling.Common/Interface/Serial/CBeamExpander.cs:375 |
| 56 | response.Trim | resolved | string string.Trim() |
| 57 | IsSuccessResponse | resolved | bool Drilling.Common.Interface.CBeamExpander.IsSuccessResponse(string) · Drilling.Common/Interface/Serial/CBeamExpander.cs:49 |
| 62 | ReadError | resolved | Drilling.Common.Interface.EN_BET_ERROR Drilling.Common.Interface.CBeamExpander.ReadError(string) · Drilling.Common/Interface/Serial/CBeamExpander.cs:386 |
| 121 | ReadTaggedDouble | resolved | double Drilling.Common.Interface.CBeamExpander.ReadTaggedDouble(string, string, double) · Drilling.Common/Interface/Serial/CBeamExpander.cs:405 |
| 122 | ReadTaggedDouble | resolved | double Drilling.Common.Interface.CBeamExpander.ReadTaggedDouble(string, string, double) · Drilling.Common/Interface/Serial/CBeamExpander.cs:405 |
| 127 | ReadTaggedDouble | resolved | double Drilling.Common.Interface.CBeamExpander.ReadTaggedDouble(string, string, double) · Drilling.Common/Interface/Serial/CBeamExpander.cs:405 |
| 128 | ReadTaggedDouble | resolved | double Drilling.Common.Interface.CBeamExpander.ReadTaggedDouble(string, string, double) · Drilling.Common/Interface/Serial/CBeamExpander.cs:405 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateSimulationResponse(command, magnification, divergence, current) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: response.Trim() |
| 56 | conditional-expression | 조건에 따라 결과식을 선택합니다: simulation ? CreateSimulationResponse(command, magnification, divergence, current) : response.Trim() |
| 56 | local-declaration | 지역 변수를 선언합니다: var value = simulation ? CreateSimulationResponse(command, magnification, divergence, current) : response.Trim(); |
| 56 | variable-initializer | 변수의 초기값을 지정합니다: value = simulation ? CreateSimulationResponse(command, magnification, divergence, current) : response.Trim() |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsSuccessResponse(value) |
| 57 | if | 조건에 따라 분기합니다: if (!simulation && !IsSuccessResponse(value)) |
| 59 | return | 호출자에게 값 또는 제어를 반환합니다: return current with { CommOk = false, LastError = ReadError(value), UpdatedAt = DateTimeOffset.Now }; |
| 61 | assignment | 값을 대상에 대입합니다: CommOk = false |
| 62 | assignment | 값을 대상에 대입합니다: LastError = ReadError(value) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadError(value) |
| 63 | assignment | 값을 대상에 대입합니다: UpdatedAt = DateTimeOffset.Now |
| 67 | local-declaration | 지역 변수를 선언합니다: var ok = current with { CommOk = true, LastError = EN_BET_ERROR.Ok, UpdatedAt = DateTimeOffset.Now }; |
| 67 | variable-initializer | 변수의 초기값을 지정합니다: ok = current with { CommOk = true, LastError = EN_BET_ERROR.Ok, UpdatedAt = DateTimeOffset.Now } |
| 69 | assignment | 값을 대상에 대입합니다: CommOk = true |
| 70 | assignment | 값을 대상에 대입합니다: LastError = EN_BET_ERROR.Ok |
| 71 | assignment | 값을 대상에 대입합니다: UpdatedAt = DateTimeOffset.Now |
| 73 | return | 호출자에게 값 또는 제어를 반환합니다: return command switch { EN_BET_COMMAND.InitMotor => ok with { IsMoving = false, MagHomeCompleted = true, DivHomeCompleted = true, LastCommand = "INIT" }, EN_BET_COMMAND.MoveManual => ok with { CurrentMagnification = simulation ? m |
| 73 | switch-expression | 값별 결과식을 선택합니다: command switch { EN_BET_COMMAND.InitMotor => ok with { IsMoving = false, MagHomeCompleted = true, DivHomeCompleted = true, LastCommand = "INIT" }, EN_BET_COMMAND.MoveManual => ok with { CurrentMagnification = simulation ? magnific |
| 77 | assignment | 값을 대상에 대입합니다: IsMoving = false |
| 78 | assignment | 값을 대상에 대입합니다: MagHomeCompleted = true |
| 79 | assignment | 값을 대상에 대입합니다: DivHomeCompleted = true |
| 80 | assignment | 값을 대상에 대입합니다: LastCommand = "INIT" |
| 84 | assignment | 값을 대상에 대입합니다: CurrentMagnification = simulation ? magnification : ok.CurrentMagnification |
| 84 | conditional-expression | 조건에 따라 결과식을 선택합니다: simulation ? magnification : ok.CurrentMagnification |
| 85 | assignment | 값을 대상에 대입합니다: TargetMagnification = magnification |
| 86 | assignment | 값을 대상에 대입합니다: CurrentDivergence = simulation ? divergence : ok.CurrentDivergence |
| 86 | conditional-expression | 조건에 따라 결과식을 선택합니다: simulation ? divergence : ok.CurrentDivergence |
| 87 | assignment | 값을 대상에 대입합니다: TargetDivergence = divergence |
| 88 | assignment | 값을 대상에 대입합니다: MagnificationAxisPosition = simulation ? magnification : ok.MagnificationAxisPosition |
| 88 | conditional-expression | 조건에 따라 결과식을 선택합니다: simulation ? magnification : ok.MagnificationAxisPosition |
| 89 | assignment | 값을 대상에 대입합니다: DivergenceAxisPosition = simulation ? divergence : ok.DivergenceAxisPosition |
| 89 | conditional-expression | 조건에 따라 결과식을 선택합니다: simulation ? divergence : ok.DivergenceAxisPosition |
| 90 | assignment | 값을 대상에 대입합니다: IsMoving = false |
| 91 | assignment | 값을 대상에 대입합니다: LastCommand = "MOVE" |
| 95 | assignment | 값을 대상에 대입합니다: CurrentMagnification = simulation ? magnification : ok.CurrentMagnification |
| 95 | conditional-expression | 조건에 따라 결과식을 선택합니다: simulation ? magnification : ok.CurrentMagnification |
| 96 | assignment | 값을 대상에 대입합니다: TargetMagnification = magnification |
| 97 | assignment | 값을 대상에 대입합니다: MagnificationAxisPosition = simulation ? magnification : ok.MagnificationAxisPosition |
| 97 | conditional-expression | 조건에 따라 결과식을 선택합니다: simulation ? magnification : ok.MagnificationAxisPosition |
| 98 | assignment | 값을 대상에 대입합니다: IsMoving = false |
| 99 | assignment | 값을 대상에 대입합니다: LastCommand = "MOVE MAG" |
| 103 | assignment | 값을 대상에 대입합니다: CurrentDivergence = simulation ? divergence : ok.CurrentDivergence |
| 103 | conditional-expression | 조건에 따라 결과식을 선택합니다: simulation ? divergence : ok.CurrentDivergence |
| 104 | assignment | 값을 대상에 대입합니다: TargetDivergence = divergence |
| 105 | assignment | 값을 대상에 대입합니다: DivergenceAxisPosition = simulation ? divergence : ok.DivergenceAxisPosition |
| 105 | conditional-expression | 조건에 따라 결과식을 선택합니다: simulation ? divergence : ok.DivergenceAxisPosition |
| 106 | assignment | 값을 대상에 대입합니다: IsMoving = false |
| 107 | assignment | 값을 대상에 대입합니다: LastCommand = "MOVE DIV" |
| 111 | assignment | 값을 대상에 대입합니다: IsMoving = false |
| 112 | assignment | 값을 대상에 대입합니다: LastCommand = "STOP" |
| 116 | assignment | 값을 대상에 대입합니다: AlarmOn = false |
| 117 | assignment | 값을 대상에 대입합니다: LastCommand = "RESET" |
| 121 | assignment | 값을 대상에 대입합니다: CurrentMagnification = ReadTaggedDouble(value, "M2", ok.CurrentMagnification) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadTaggedDouble(value, "M2", ok.CurrentMagnification) |
| 122 | assignment | 값을 대상에 대입합니다: MagnificationAxisPosition = ReadTaggedDouble(value, "M2", ok.MagnificationAxisPosition) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadTaggedDouble(value, "M2", ok.MagnificationAxisPosition) |
| 123 | assignment | 값을 대상에 대입합니다: IsMoving = false |
| 127 | assignment | 값을 대상에 대입합니다: CurrentDivergence = ReadTaggedDouble(value, "M1", ok.CurrentDivergence) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadTaggedDouble(value, "M1", ok.CurrentDivergence) |
| 128 | assignment | 값을 대상에 대입합니다: DivergenceAxisPosition = ReadTaggedDouble(value, "M1", ok.DivergenceAxisPosition) |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadTaggedDouble(value, "M1", ok.DivergenceAxisPosition) |
| 129 | assignment | 값을 대상에 대입합니다: IsMoving = false |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Apply"]
 N0["L57 if"]
 M -->|포함| N0
 N1["L73 switch-expression"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Execute` · L135–146

[Drilling.Common/Interface/Serial/CBeamExpander.cs:135–146](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L135-L146)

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
| 137 | SerialLock.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 140 | ExecuteBeamExpander | resolved | System.Threading.Tasks.Task<string> Drilling.Common.Interface.CBeamExpander.ExecuteBeamExpander(string, System.Threading.CancellationToken) · Drilling.Common/Interface/Serial/CBeamExpander.cs:148 |
| 144 | SerialLock.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 137 | await | 비동기 완료를 기다립니다: await SerialLock.WaitAsync(cancellationToken) |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SerialLock.WaitAsync(cancellationToken) |
| 138 | try | 예외 처리 범위입니다: try |
| 140 | await | 비동기 완료를 기다립니다: await ExecuteBeamExpander(function, cancellationToken) |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteBeamExpander(function, cancellationToken) |
| 140 | return | 호출자에게 값 또는 제어를 반환합니다: return await ExecuteBeamExpander(function, cancellationToken); |
| 142 | finally | 종료 정리 구간입니다: finally |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SerialLock.Release() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Execute"]
 N0["L138 try"]
 M -->|포함| N0
 N1["L142 finally"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteBeamExpander` · L148–179

[Drilling.Common/Interface/Serial/CBeamExpander.cs:148–179](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L148-L179)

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
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:140–140](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L140-L140) | ExecuteBeamExpander | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 152 | Connect | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task Drilling.Common.Interface.CSerialComm.Connect(System.Threading.CancellationToken) · Drilling.Common/Interface/Serial/CSerialComm.cs:32 |
| 168 | Task.Run | resolved | System.Threading.Tasks.Task<string> System.Threading.Tasks.Task.Run<string>(System.Func<string>, System.Threading.CancellationToken) |
| 169 | LastReceived.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 170 | SetResponseState | resolved | void Drilling.Common.Interface.CSerialComm.SetResponseState(string) · Drilling.Common/Interface/Serial/CSerialComm.cs:206 |
| 175 | CloseSerialPort | resolved | void Drilling.Common.Interface.CSerialComm.CloseSerialPort() · Drilling.Common/Interface/Serial/CSerialComm.cs:363 |
| 176 | SetError | resolved | void Drilling.Common.Interface.CSerialComm.SetError(System.Exception) · Drilling.Common/Interface/Serial/CSerialComm.cs:192 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 150 | if | 조건에 따라 분기합니다: if (SerialPort is null &#124;&#124; !SerialPort.IsOpen) |
| 152 | await | 비동기 완료를 기다립니다: await Connect(cancellationToken) |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Connect(cancellationToken) |
| 155 | if | 조건에 따라 분기합니다: if (SerialPort is null &#124;&#124; !SerialPort.IsOpen) |
| 157 | return | 호출자에게 값 또는 제어를 반환합니다: return ""; |
| 160 | assignment | 값을 대상에 대입합니다: LastSent = function |
| 166 | try | 예외 처리 범위입니다: try |
| 168 | assignment | 값을 대상에 대입합니다: LastReceived = await Task.Run(SelectValue, cancellationToken) |
| 168 | await | 비동기 완료를 기다립니다: await Task.Run(SelectValue, cancellationToken) |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(SelectValue, cancellationToken) |
| 169 | assignment | 값을 대상에 대입합니다: LastError = LastReceived.StartsWith("ERR:", StringComparison.OrdinalIgnoreCase) ? LastReceived : "" |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LastReceived.StartsWith("ERR:", StringComparison.OrdinalIgnoreCase) |
| 169 | conditional-expression | 조건에 따라 결과식을 선택합니다: LastReceived.StartsWith("ERR:", StringComparison.OrdinalIgnoreCase) ? LastReceived : "" |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetResponseState(LastReceived) |
| 171 | return | 호출자에게 값 또는 제어를 반환합니다: return LastReceived; |
| 173 | catch | 지정 예외를 처리합니다: catch (Exception ex) when (ex is IOException or InvalidOperationException or TimeoutException or UnauthorizedAccessException or ObjectDisposedException) |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CloseSerialPort() |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetError(ex) |
| 177 | return | 호출자에게 값 또는 제어를 반환합니다: return ""; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteBeamExpander"]
 N0["L150 if"]
 M -->|포함| N0
 N1["L155 if"]
 M -->|포함| N1
 N2["L166 try"]
 M -->|포함| N2
 N3["L173 catch"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectValue` · L161–164

[Drilling.Common/Interface/Serial/CBeamExpander.cs:161–164](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L161-L164)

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
| 163 | ExecuteCommand | resolved | string Drilling.Common.Interface.CBeamExpander.ExecuteCommand(string, System.Threading.CancellationToken) · Drilling.Common/Interface/Serial/CBeamExpander.cs:181 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteCommand(function, cancellationToken) |
| 163 | return | 호출자에게 값 또는 제어를 반환합니다: return ExecuteCommand(function, cancellationToken); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteCommand` · L181–210

[Drilling.Common/Interface/Serial/CBeamExpander.cs:181–210](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L181-L210)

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
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:163–163](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L163-L163) | ExecuteCommand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 183 | function.Split | resolved | string[] string.Split(char, System.StringSplitOptions) |
| 184 | function.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 184 | function.Trim | resolved | string string.Trim() |
| 187 | SendAndWaitAck | resolved | void Drilling.Common.Interface.CBeamExpander.SendAndWaitAck(string, System.Threading.CancellationToken) · Drilling.Common/Interface/Serial/CBeamExpander.cs:251 |
| 191 | text.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 191 | text.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 193 | NormalizeAckWriteCommand | resolved | string Drilling.Common.Interface.CBeamExpander.NormalizeAckWriteCommand(string) · Drilling.Common/Interface/Serial/CBeamExpander.cs:293 |
| 194 | int.TryParse | resolved | bool int.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out int) |
| 197 | MoveAxis | resolved | string Drilling.Common.Interface.CBeamExpander.MoveAxis(bool, int, System.Threading.CancellationToken) · Drilling.Common/Interface/Serial/CBeamExpander.cs:221 |
| 200 | IsPollingCommand | resolved | bool Drilling.Common.Interface.CBeamExpander.IsPollingCommand(string) · Drilling.Common/Interface/Serial/CBeamExpander.cs:309 |
| 202 | SendPolling | resolved | string Drilling.Common.Interface.CBeamExpander.SendPolling(string, System.Threading.CancellationToken) · Drilling.Common/Interface/Serial/CBeamExpander.cs:267 |
| 205 | parts[0].ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 207 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 207 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 207 | SendMove | resolved | string Drilling.Common.Interface.CBeamExpander.SendMove(double, double, System.Threading.CancellationToken) · Drilling.Common/Interface/Serial/CBeamExpander.cs:212 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: function.Split(':', StringSplitOptions.RemoveEmptyEntries &#124; StringSplitOptions.TrimEntries) |
| 183 | local-declaration | 지역 변수를 선언합니다: var parts = function.Split(':', StringSplitOptions.RemoveEmptyEntries &#124; StringSplitOptions.TrimEntries); |
| 183 | variable-initializer | 변수의 초기값을 지정합니다: parts = function.Split(':', StringSplitOptions.RemoveEmptyEntries &#124; StringSplitOptions.TrimEntries) |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: function.Trim().ToUpperInvariant() |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: function.Trim() |
| 184 | local-declaration | 지역 변수를 선언합니다: var text = function.Trim().ToUpperInvariant(); |
| 184 | variable-initializer | 변수의 초기값을 지정합니다: text = function.Trim().ToUpperInvariant() |
| 185 | if | 조건에 따라 분기합니다: if (text is "#I:" or "#I:!" or "#0:" or "#0:!") |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SendAndWaitAck(text, token) |
| 188 | return | 호출자에게 값 또는 제어를 반환합니다: return "OK"; |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.StartsWith("#1:", StringComparison.Ordinal) |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.StartsWith("#2:", StringComparison.Ordinal) |
| 191 | if | 조건에 따라 분기합니다: if (text.StartsWith("#1:", StringComparison.Ordinal) &#124;&#124; text.StartsWith("#2:", StringComparison.Ordinal)) |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAckWriteCommand(text) |
| 193 | local-declaration | 지역 변수를 선언합니다: var value = NormalizeAckWriteCommand(text)[3..]; |
| 193 | variable-initializer | 변수의 초기값을 지정합니다: value = NormalizeAckWriteCommand(text)[3..] |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(value, NumberStyles.Integer, CultureInfo.InvariantCulture, out var target) |
| 194 | if | 조건에 따라 분기합니다: if (!int.TryParse(value, NumberStyles.Integer, CultureInfo.InvariantCulture, out var target) &#124;&#124; target is < 0 or > 4500) |
| 196 | return | 호출자에게 값 또는 제어를 반환합니다: return "ERR:-2"; |
| 197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MoveAxis(text[1] == '1', target, token) |
| 197 | return | 호출자에게 값 또는 제어를 반환합니다: return MoveAxis(text[1] == '1', target, token); |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsPollingCommand(text) |
| 200 | if | 조건에 따라 분기합니다: if (IsPollingCommand(text)) |
| 202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SendPolling(text, token) |
| 202 | return | 호출자에게 값 또는 제어를 반환합니다: return SendPolling(text, token); |
| 205 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parts[0].ToUpperInvariant() |
| 205 | conditional-expression | 조건에 따라 결과식을 선택합니다: parts.Length > 0 ? parts[0].ToUpperInvariant() switch { "MOVE" when parts.Length >= 3 && double.TryParse(parts[1], NumberStyles.Float, CultureInfo.InvariantCulture, out var mag) && double.TryParse(parts[2], NumberStyles.Float, Cul |
| 205 | return | 호출자에게 값 또는 제어를 반환합니다: return parts.Length > 0 ? parts[0].ToUpperInvariant() switch { "MOVE" when parts.Length >= 3 && double.TryParse(parts[1], NumberStyles.Float, CultureInfo.InvariantCulture, out var mag) && double.TryParse(parts[2], NumberStyles.Flo |
| 205 | switch-expression | 값별 결과식을 선택합니다: parts[0].ToUpperInvariant() switch { "MOVE" when parts.Length >= 3 && double.TryParse(parts[1], NumberStyles.Float, CultureInfo.InvariantCulture, out var mag) && double.TryParse(parts[2], NumberStyles.Float, CultureInfo.InvariantC |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(parts[1], NumberStyles.Float, CultureInfo.InvariantCulture, out var mag) |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(parts[2], NumberStyles.Float, CultureInfo.InvariantCulture, out var div) |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SendMove(mag, div, token) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteCommand"]
 N0["L185 if"]
 M -->|포함| N0
 N1["L191 if"]
 M -->|포함| N1
 N2["L194 if"]
 N1 -->|포함| N2
 N3["L200 if"]
 M -->|포함| N3
 N4["L205 switch-expression"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SendMove` · L212–219

[Drilling.Common/Interface/Serial/CBeamExpander.cs:212–219](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L212-L219)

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
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:207–207](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L207-L207) | SendMove | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 214 | ToMotorStep | resolved | int Drilling.Common.Interface.CBeamExpander.ToMotorStep(double) · Drilling.Common/Interface/Serial/CBeamExpander.cs:370 |
| 215 | ToMotorStep | resolved | int Drilling.Common.Interface.CBeamExpander.ToMotorStep(double) · Drilling.Common/Interface/Serial/CBeamExpander.cs:370 |
| 216 | FormattableString.Invariant | resolved | string System.FormattableString.Invariant(System.FormattableString) |
| 217 | MoveAxis | resolved | string Drilling.Common.Interface.CBeamExpander.MoveAxis(bool, int, System.Threading.CancellationToken) · Drilling.Common/Interface/Serial/CBeamExpander.cs:221 |
| 218 | MoveAxis | resolved | string Drilling.Common.Interface.CBeamExpander.MoveAxis(bool, int, System.Threading.CancellationToken) · Drilling.Common/Interface/Serial/CBeamExpander.cs:221 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToMotorStep(divergence) |
| 214 | local-declaration | 지역 변수를 선언합니다: var divTarget = ToMotorStep(divergence); |
| 214 | variable-initializer | 변수의 초기값을 지정합니다: divTarget = ToMotorStep(divergence) |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToMotorStep(magnification) |
| 215 | local-declaration | 지역 변수를 선언합니다: var magTarget = ToMotorStep(magnification); |
| 215 | variable-initializer | 변수의 초기값을 지정합니다: magTarget = ToMotorStep(magnification) |
| 216 | assignment | 값을 대상에 대입합니다: LastSent = FormattableString.Invariant($"#1:{divTarget} / #2:{magTarget}") |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormattableString.Invariant($"#1:{divTarget} / #2:{magTarget}") |
| 217 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MoveAxis(true, divTarget, token) |
| 217 | local-declaration | 지역 변수를 선언합니다: var result = MoveAxis(true, divTarget, token); |
| 217 | variable-initializer | 변수의 초기값을 지정합니다: result = MoveAxis(true, divTarget, token) |
| 218 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MoveAxis(false, magTarget, token) |
| 218 | conditional-expression | 조건에 따라 결과식을 선택합니다: result == "OK" ? MoveAxis(false, magTarget, token) : result |
| 218 | return | 호출자에게 값 또는 제어를 반환합니다: return result == "OK" ? MoveAxis(false, magTarget, token) : result; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `MoveAxis` · L221–249

[Drilling.Common/Interface/Serial/CBeamExpander.cs:221–249](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L221-L249)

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
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:197–197](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L197-L197) | MoveAxis | False |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:217–217](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L217-L217) | MoveAxis | False |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:218–218](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L218-L218) | MoveAxis | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 223 | target.ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 226 | SendAndWaitAck | resolved | void Drilling.Common.Interface.CBeamExpander.SendAndWaitAck(string, System.Threading.CancellationToken) · Drilling.Common/Interface/Serial/CBeamExpander.cs:251 |
| 232 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 233 | PollPosition | resolved | string Drilling.Common.Interface.CBeamExpander.PollPosition(string, long, System.Threading.CancellationToken) · Drilling.Common/Interface/Serial/CBeamExpander.cs:277 |
| 234 | TryReadBeamPosition | resolved | bool Drilling.Common.Interface.CBeamExpander.TryReadBeamPosition(string, out double, string?) · Drilling.Common/Interface/Serial/CBeamExpander.cs:412 |
| 237 | Math.Abs | resolved | double System.Math.Abs(double) |
| 241 | WaitUntilNextPoll | resolved | void Drilling.Common.Interface.CBeamExpander.WaitUntilNextPoll(long, int, System.Threading.CancellationToken) · Drilling.Common/Interface/Serial/CBeamExpander.cs:362 |
| 244 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 246 | .ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 248 | FormattableString.Invariant | resolved | string System.FormattableString.Invariant(System.FormattableString) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: target.ToString(CultureInfo.InvariantCulture) |
| 223 | conditional-expression | 조건에 따라 결과식을 선택합니다: divergence ? "#1:" : "#2:" |
| 223 | local-declaration | 지역 변수를 선언합니다: var command = (divergence ? "#1:" : "#2:") + target.ToString(CultureInfo.InvariantCulture); |
| 223 | variable-initializer | 변수의 초기값을 지정합니다: command = (divergence ? "#1:" : "#2:") + target.ToString(CultureInfo.InvariantCulture) |
| 224 | conditional-expression | 조건에 따라 결과식을 선택합니다: divergence ? "#7:" : "#8:" |
| 224 | local-declaration | 지역 변수를 선언합니다: var poll = divergence ? "#7:" : "#8:"; |
| 224 | variable-initializer | 변수의 초기값을 지정합니다: poll = divergence ? "#7:" : "#8:" |
| 225 | local-declaration | 지역 변수를 선언합니다: var expiresAt = Environment.TickCount64 + AxisSettleTimeoutMs; |
| 225 | variable-initializer | 변수의 초기값을 지정합니다: expiresAt = Environment.TickCount64 + AxisSettleTimeoutMs |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SendAndWaitAck(command, token) |
| 229 | local-declaration | 지역 변수를 선언합니다: double? last = null; |
| 229 | variable-initializer | 변수의 초기값을 지정합니다: last = null |
| 230 | while | 조건을 먼저 확인하며 반복합니다: while (Environment.TickCount64 < expiresAt) |
| 232 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 233 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PollPosition(poll, expiresAt, token) |
| 233 | local-declaration | 지역 변수를 선언합니다: var response = PollPosition(poll, expiresAt, token); |
| 233 | variable-initializer | 변수의 초기값을 지정합니다: response = PollPosition(poll, expiresAt, token) |
| 234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryReadBeamPosition(response, out var position, poll) |
| 234 | if | 조건에 따라 분기합니다: if (Environment.TickCount64 < expiresAt && TryReadBeamPosition(response, out var position, poll)) |
| 236 | assignment | 값을 대상에 대입합니다: last = position |
| 237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(position - target) |
| 237 | if | 조건에 따라 분기합니다: if (Math.Abs(position - target) <= AxisSettleTolerance) |
| 238 | return | 호출자에게 값 또는 제어를 반환합니다: return "OK"; |
| 241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WaitUntilNextPoll(expiresAt, ResponseQuietTimeoutMs, token) |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 245 | conditional-expression | 조건에 따라 결과식을 선택합니다: divergence ? "DIV" : "MAG" |
| 245 | local-declaration | 지역 변수를 선언합니다: var axis = divergence ? "DIV" : "MAG"; |
| 245 | variable-initializer | 변수의 초기값을 지정합니다: axis = divergence ? "DIV" : "MAG" |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString("G", CultureInfo.InvariantCulture) |
| 246 | local-declaration | 지역 변수를 선언합니다: var actual = last?.ToString("G", CultureInfo.InvariantCulture) ?? "N/A"; |
| 246 | variable-initializer | 변수의 초기값을 지정합니다: actual = last?.ToString("G", CultureInfo.InvariantCulture) ?? "N/A" |
| 248 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormattableString.Invariant($"{MoveTimeoutPrefix}{axis} target={target}, last={actual}, tolerance=±{AxisSettleTolerance} step, timeout={AxisSettleTimeoutMs} ms") |
| 248 | return | 호출자에게 값 또는 제어를 반환합니다: return FormattableString.Invariant($"{MoveTimeoutPrefix}{axis} target={target}, last={actual}, tolerance=±{AxisSettleTolerance} step, timeout={AxisSettleTimeoutMs} ms"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["MoveAxis"]
 N0["L230 while"]
 M -->|포함| N0
 N1["L234 if"]
 N0 -->|포함| N1
 N2["L237 if"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SendAndWaitAck` · L251–265

[Drilling.Common/Interface/Serial/CBeamExpander.cs:251–265](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L251-L265)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CBeamExpander.SendAndWaitAck(string, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:301:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | string | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:187–187](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L187-L187) | SendAndWaitAck | False |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:226–226](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L226-L226) | SendAndWaitAck | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 253 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 254 | SerialPort!.DiscardInBuffer | unresolved | None |
| 255 | SerialPort.DiscardOutBuffer | unresolved | None |
| 256 | SerialPort.Write | unresolved | None |
| 256 | NormalizeAckWriteCommand | resolved | string Drilling.Common.Interface.CBeamExpander.NormalizeAckWriteCommand(string) · Drilling.Common/Interface/Serial/CBeamExpander.cs:293 |
| 260 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 261 | SerialPort.ReadExisting().Contains | unresolved | None |
| 261 | SerialPort.ReadExisting | unresolved | None |
| 263 | WaitUntilNextPoll | resolved | void Drilling.Common.Interface.CBeamExpander.WaitUntilNextPoll(long, int, System.Threading.CancellationToken) · Drilling.Common/Interface/Serial/CBeamExpander.cs:362 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SerialPort!.DiscardInBuffer() |
| 255 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SerialPort.DiscardOutBuffer() |
| 256 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SerialPort.Write(NormalizeAckWriteCommand(command)) |
| 256 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAckWriteCommand(command) |
| 257 | local-declaration | 지역 변수를 선언합니다: var expiresAt = Environment.TickCount64 + CommandAckTimeoutMs; |
| 257 | variable-initializer | 변수의 초기값을 지정합니다: expiresAt = Environment.TickCount64 + CommandAckTimeoutMs |
| 258 | while | 조건을 먼저 확인하며 반복합니다: while (Environment.TickCount64 < expiresAt) |
| 260 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 261 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SerialPort.ReadExisting().Contains('!') |
| 261 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SerialPort.ReadExisting() |
| 261 | if | 조건에 따라 분기합니다: if (SerialPort.BytesToRead > 0 && SerialPort.ReadExisting().Contains('!')) |
| 262 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WaitUntilNextPoll(expiresAt, ResponsePollIntervalMs, token) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SendAndWaitAck"]
 N0["L258 while"]
 M -->|포함| N0
 N1["L261 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SendPolling` · L267–275

[Drilling.Common/Interface/Serial/CBeamExpander.cs:267–275](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L267-L275)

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
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:202–202](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L202-L202) | SendPolling | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 269 | NormalizePollingWriteCommand | resolved | string Drilling.Common.Interface.CBeamExpander.NormalizePollingWriteCommand(string) · Drilling.Common/Interface/Serial/CBeamExpander.cs:299 |
| 271 | PollPosition | resolved | string Drilling.Common.Interface.CBeamExpander.PollPosition(string, long, System.Threading.CancellationToken) · Drilling.Common/Interface/Serial/CBeamExpander.cs:277 |
| 272 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 274 | TryReadBeamPosition | resolved | bool Drilling.Common.Interface.CBeamExpander.TryReadBeamPosition(string, out double, string?) · Drilling.Common/Interface/Serial/CBeamExpander.cs:412 |
| 274 | position.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 269 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizePollingWriteCommand(command) |
| 269 | local-declaration | 지역 변수를 선언합니다: var poll = NormalizePollingWriteCommand(command); |
| 269 | variable-initializer | 변수의 초기값을 지정합니다: poll = NormalizePollingWriteCommand(command) |
| 270 | conditional-expression | 조건에 따라 결과식을 선택합니다: poll == "#7:" ? "M1" : "M2" |
| 270 | local-declaration | 지역 변수를 선언합니다: var tag = poll == "#7:" ? "M1" : "M2"; |
| 270 | variable-initializer | 변수의 초기값을 지정합니다: tag = poll == "#7:" ? "M1" : "M2" |
| 271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PollPosition(poll, long.MaxValue, token) |
| 271 | local-declaration | 지역 변수를 선언합니다: var response = PollPosition(poll, long.MaxValue, token); |
| 271 | variable-initializer | 변수의 초기값을 지정합니다: response = PollPosition(poll, long.MaxValue, token) |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(response) |
| 272 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(response)) |
| 273 | return | 호출자에게 값 또는 제어를 반환합니다: return "ERR:-1"; |
| 274 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryReadBeamPosition(response, out var position) |
| 274 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: position.ToString("F3", CultureInfo.InvariantCulture) |
| 274 | conditional-expression | 조건에 따라 결과식을 선택합니다: TryReadBeamPosition(response, out var position) ? $"{tag}:{position.ToString("F3", CultureInfo.InvariantCulture)}" : "ERR:-2" |
| 274 | return | 호출자에게 값 또는 제어를 반환합니다: return TryReadBeamPosition(response, out var position) ? $"{tag}:{position.ToString("F3", CultureInfo.InvariantCulture)}" : "ERR:-2"; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SendPolling"]
 N0["L272 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PollPosition` · L277–291

[Drilling.Common/Interface/Serial/CBeamExpander.cs:277–291](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L277-L291)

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
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:233–233](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L233-L233) | PollPosition | False |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:271–271](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L271-L271) | PollPosition | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 279 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 280 | SerialPort!.DiscardInBuffer | unresolved | None |
| 281 | SerialPort.DiscardOutBuffer | unresolved | None |
| 282 | SerialPort.Write | unresolved | None |
| 285 | ReadDeviceResponse | resolved | string Drilling.Common.Interface.CBeamExpander.ReadDeviceResponse(long, System.Threading.CancellationToken) · Drilling.Common/Interface/Serial/CBeamExpander.cs:331 |
| 289 | SerialPort.ReadExisting | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 279 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SerialPort!.DiscardInBuffer() |
| 281 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SerialPort.DiscardOutBuffer() |
| 282 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SerialPort.Write(command) |
| 283 | try | 예외 처리 범위입니다: try |
| 285 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDeviceResponse(expiresAt, token) |
| 285 | return | 호출자에게 값 또는 제어를 반환합니다: return ReadDeviceResponse(expiresAt, token); |
| 287 | catch | 지정 예외를 처리합니다: catch (TimeoutException) |
| 289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SerialPort.ReadExisting() |
| 289 | return | 호출자에게 값 또는 제어를 반환합니다: return SerialPort.ReadExisting(); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["PollPosition"]
 N0["L283 try"]
 M -->|포함| N0
 N1["L287 catch"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NormalizeAckWriteCommand` · L293–297

[Drilling.Common/Interface/Serial/CBeamExpander.cs:293–297](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L293-L297)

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
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:193–193](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L193-L193) | NormalizeAckWriteCommand | False |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:256–256](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L256-L256) | NormalizeAckWriteCommand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 295 | command.Trim | resolved | string string.Trim() |
| 296 | text.EndsWith | resolved | bool string.EndsWith(char) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.Trim() |
| 295 | local-declaration | 지역 변수를 선언합니다: var text = command.Trim(); |
| 295 | variable-initializer | 변수의 초기값을 지정합니다: text = command.Trim() |
| 296 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.EndsWith('!') |
| 296 | conditional-expression | 조건에 따라 결과식을 선택합니다: text.EndsWith('!') ? text[..^1] : text |
| 296 | return | 호출자에게 값 또는 제어를 반환합니다: return text.EndsWith('!') ? text[..^1] : text; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NormalizePollingWriteCommand` · L299–307

[Drilling.Common/Interface/Serial/CBeamExpander.cs:299–307](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L299-L307)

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
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:269–269](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L269-L269) | NormalizePollingWriteCommand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 301 | NormalizePollingCommand | resolved | string Drilling.Common.Interface.CBeamExpander.NormalizePollingCommand(string) · Drilling.Common/Interface/Serial/CBeamExpander.cs:315 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizePollingCommand(command) |
| 301 | return | 호출자에게 값 또는 제어를 반환합니다: return NormalizePollingCommand(command) switch { "7" => "#7:", "8" => "#8:", _ => command }; |
| 301 | switch-expression | 값별 결과식을 선택합니다: NormalizePollingCommand(command) switch { "7" => "#7:", "8" => "#8:", _ => command } |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["NormalizePollingWriteCommand"]
 N0["L301 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsPollingCommand` · L309–313

[Drilling.Common/Interface/Serial/CBeamExpander.cs:309–313](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L309-L313)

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
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:200–200](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L200-L200) | IsPollingCommand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 311 | NormalizePollingCommand | resolved | string Drilling.Common.Interface.CBeamExpander.NormalizePollingCommand(string) · Drilling.Common/Interface/Serial/CBeamExpander.cs:315 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 311 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizePollingCommand(command) |
| 311 | local-declaration | 지역 변수를 선언합니다: var normalized = NormalizePollingCommand(command); |
| 311 | variable-initializer | 변수의 초기값을 지정합니다: normalized = NormalizePollingCommand(command) |
| 312 | return | 호출자에게 값 또는 제어를 반환합니다: return normalized is "7" or "8"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NormalizePollingCommand` · L315–329

[Drilling.Common/Interface/Serial/CBeamExpander.cs:315–329](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L315-L329)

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
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:301–301](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L301-L301) | NormalizePollingCommand | False |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:311–311](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L311-L311) | NormalizePollingCommand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 317 | command.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 317 | command.Trim | resolved | string string.Trim() |
| 318 | text.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 323 | text.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 317 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.Trim().ToUpperInvariant() |
| 317 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.Trim() |
| 317 | local-declaration | 지역 변수를 선언합니다: var text = command.Trim().ToUpperInvariant(); |
| 317 | variable-initializer | 변수의 초기값을 지정합니다: text = command.Trim().ToUpperInvariant() |
| 318 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.StartsWith("#7:", StringComparison.Ordinal) |
| 318 | if | 조건에 따라 분기합니다: if (text.StartsWith("#7:", StringComparison.Ordinal)) |
| 320 | return | 호출자에게 값 또는 제어를 반환합니다: return "7"; |
| 323 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.StartsWith("#8:", StringComparison.Ordinal) |
| 323 | if | 조건에 따라 분기합니다: if (text.StartsWith("#8:", StringComparison.Ordinal)) |
| 325 | return | 호출자에게 값 또는 제어를 반환합니다: return "8"; |
| 328 | return | 호출자에게 값 또는 제어를 반환합니다: return ""; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["NormalizePollingCommand"]
 N0["L318 if"]
 M -->|포함| N0
 N1["L323 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadDeviceResponse` · L331–360

[Drilling.Common/Interface/Serial/CBeamExpander.cs:331–360](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L331-L360)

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
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:285–285](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L285-L285) | ReadDeviceResponse | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 333 | new StringBuilder | resolved | System.Text.StringBuilder.StringBuilder() |
| 334 | Math.Min | candidate | OverloadResolutionFailure |
| 337 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 339 | WaitUntilNextPoll | candidate | OverloadResolutionFailure |
| 342 | SerialPort.ReadChar | unresolved | None |
| 353 | builder.Append | resolved | System.Text.StringBuilder System.Text.StringBuilder.Append(char) |
| 356 | Math.Min | resolved | long System.Math.Min(long, long) |
| 359 | builder.ToString | resolved · 동적 구현 선택 가능 | string System.Text.StringBuilder.ToString() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StringBuilder() |
| 333 | local-declaration | 지역 변수를 선언합니다: var builder = new StringBuilder(); |
| 333 | variable-initializer | 변수의 초기값을 지정합니다: builder = new StringBuilder() |
| 334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(expiresAt, Environment.TickCount64 + SerialPort!.ReadTimeout) |
| 334 | local-declaration | 지역 변수를 선언합니다: var waitUntil = Math.Min(expiresAt, Environment.TickCount64 + SerialPort!.ReadTimeout); |
| 334 | variable-initializer | 변수의 초기값을 지정합니다: waitUntil = Math.Min(expiresAt, Environment.TickCount64 + SerialPort!.ReadTimeout) |
| 335 | while | 조건을 먼저 확인하며 반복합니다: while (builder.Length < MaxResponseLength) |
| 337 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 338 | while | 조건을 먼저 확인하며 반복합니다: while (SerialPort.BytesToRead == 0 && Environment.TickCount64 < waitUntil) |
| 339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WaitUntilNextPoll(waitUntil, ResponsePollIntervalMs, token) |
| 340 | if | 조건에 따라 분기합니다: if (Environment.TickCount64 >= expiresAt &#124;&#124; SerialPort.BytesToRead == 0) |
| 341 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 342 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SerialPort.ReadChar() |
| 342 | local-declaration | 지역 변수를 선언합니다: var value = SerialPort.ReadChar(); |
| 342 | variable-initializer | 변수의 초기값을 지정합니다: value = SerialPort.ReadChar() |
| 343 | if | 조건에 따라 분기합니다: if (value < 0) |
| 344 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 345 | local-declaration | 지역 변수를 선언합니다: var character = (char)value; |
| 345 | variable-initializer | 변수의 초기값을 지정합니다: character = (char)value |
| 346 | if | 조건에 따라 분기합니다: if (character is '\r' or '\n') |
| 348 | if | 조건에 따라 분기합니다: if (builder.Length > 0) |
| 349 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 350 | continue | 다음 반복으로 진행합니다: continue; |
| 353 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: builder.Append(character) |
| 354 | if | 조건에 따라 분기합니다: if (character == '!') |
| 355 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 356 | assignment | 값을 대상에 대입합니다: waitUntil = Math.Min(expiresAt, Environment.TickCount64 + ResponseQuietTimeoutMs) |
| 356 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(expiresAt, Environment.TickCount64 + ResponseQuietTimeoutMs) |
| 359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: builder.ToString() |
| 359 | return | 호출자에게 값 또는 제어를 반환합니다: return builder.ToString(); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadDeviceResponse"]
 N0["L335 while"]
 M -->|포함| N0
 N1["L338 while"]
 N0 -->|포함| N1
 N2["L340 if"]
 N0 -->|포함| N2
 N3["L343 if"]
 N0 -->|포함| N3
 N4["L346 if"]
 N0 -->|포함| N4
 N5["L348 if"]
 N4 -->|포함| N5
 N6["L354 if"]
 N0 -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `WaitUntilNextPoll` · L362–368

[Drilling.Common/Interface/Serial/CBeamExpander.cs:362–368](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L362-L368)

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
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:241–241](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L241-L241) | WaitUntilNextPoll | False |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:263–263](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L263-L263) | WaitUntilNextPoll | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 364 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 365 | Math.Min | resolved | long System.Math.Min(long, long) |
| 367 | Thread.Sleep | resolved | void System.Threading.Thread.Sleep(int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 364 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 365 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(intervalMs, expiresAt - Environment.TickCount64) |
| 365 | local-declaration | 지역 변수를 선언합니다: var delay = (int)Math.Min(intervalMs, expiresAt - Environment.TickCount64); |
| 365 | variable-initializer | 변수의 초기값을 지정합니다: delay = (int)Math.Min(intervalMs, expiresAt - Environment.TickCount64) |
| 366 | if | 조건에 따라 분기합니다: if (delay > 0) |
| 367 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Thread.Sleep(delay) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["WaitUntilNextPoll"]
 N0["L366 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ToMotorStep` · L370–373

[Drilling.Common/Interface/Serial/CBeamExpander.cs:370–373](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L370-L373)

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
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:29–29](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L29-L29) | ToMotorStep | False |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L30-L30) | ToMotorStep | False |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:43–43](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L43-L43) | ToMotorStep | False |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:43–43](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L43-L43) | ToMotorStep | False |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L44-L44) | ToMotorStep | False |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:45–45](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L45-L45) | ToMotorStep | False |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:214–214](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L214-L214) | ToMotorStep | False |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:215–215](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L215-L215) | ToMotorStep | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 372 | Math.Clamp | resolved | int System.Math.Clamp(int, int, int) |
| 372 | Math.Round | resolved | double System.Math.Round(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 372 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp((int)Math.Round(value), 0, 4500) |
| 372 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Round(value) |
| 372 | return | 호출자에게 값 또는 제어를 반환합니다: return Math.Clamp((int)Math.Round(value), 0, 4500); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateSimulationResponse` · L375–384

[Drilling.Common/Interface/Serial/CBeamExpander.cs:375–384](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L375-L384)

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
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:56–56](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L56-L56) | CreateSimulationResponse | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 379 | current.CurrentMagnification.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 380 | current.CurrentDivergence.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 381 | magnification.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 381 | divergence.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 377 | return | 호출자에게 값 또는 제어를 반환합니다: return command switch { EN_BET_COMMAND.PollMagnificationPosition or EN_BET_COMMAND.Refresh => $"M2:{current.CurrentMagnification.ToString("F3", CultureInfo.InvariantCulture)}", EN_BET_COMMAND.PollDivergencePosition => $"M1:{curren |
| 377 | switch-expression | 값별 결과식을 선택합니다: command switch { EN_BET_COMMAND.PollMagnificationPosition or EN_BET_COMMAND.Refresh => $"M2:{current.CurrentMagnification.ToString("F3", CultureInfo.InvariantCulture)}", EN_BET_COMMAND.PollDivergencePosition => $"M1:{current.Curre |
| 379 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: current.CurrentMagnification.ToString("F3", CultureInfo.InvariantCulture) |
| 380 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: current.CurrentDivergence.ToString("F3", CultureInfo.InvariantCulture) |
| 381 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: magnification.ToString("F3", CultureInfo.InvariantCulture) |
| 381 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: divergence.ToString("F3", CultureInfo.InvariantCulture) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CreateSimulationResponse"]
 N0["L377 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadError` · L386–403

[Drilling.Common/Interface/Serial/CBeamExpander.cs:386–403](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L386-L403)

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
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L62-L62) | ReadError | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 388 | response.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 390 | response.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 391 | int.TryParse | resolved | bool int.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 388 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: response.StartsWith(MoveTimeoutPrefix, StringComparison.Ordinal) |
| 388 | if | 조건에 따라 분기합니다: if (response.StartsWith(MoveTimeoutPrefix, StringComparison.Ordinal)) |
| 389 | return | 호출자에게 값 또는 제어를 반환합니다: return EN_BET_ERROR.Timeout; |
| 390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: response.StartsWith("ERR:", StringComparison.OrdinalIgnoreCase) |
| 390 | conditional-expression | 조건에 따라 결과식을 선택합니다: response.StartsWith("ERR:", StringComparison.OrdinalIgnoreCase) ? response[4..] : "" |
| 390 | local-declaration | 지역 변수를 선언합니다: var value = response.StartsWith("ERR:", StringComparison.OrdinalIgnoreCase) ? response[4..] : ""; |
| 390 | variable-initializer | 변수의 초기값을 지정합니다: value = response.StartsWith("ERR:", StringComparison.OrdinalIgnoreCase) ? response[4..] : "" |
| 391 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(value, NumberStyles.Integer, CultureInfo.InvariantCulture, out var code) |
| 391 | if | 조건에 따라 분기합니다: if (!int.TryParse(value, NumberStyles.Integer, CultureInfo.InvariantCulture, out var code)) |
| 393 | return | 호출자에게 값 또는 제어를 반환합니다: return EN_BET_ERROR.Error; |
| 396 | return | 호출자에게 값 또는 제어를 반환합니다: return code switch { -99 => EN_BET_ERROR.NotSupported, -2 => EN_BET_ERROR.InvalidResponse, -1 => EN_BET_ERROR.Timeout, _ => EN_BET_ERROR.Error }; |
| 396 | switch-expression | 값별 결과식을 선택합니다: code switch { -99 => EN_BET_ERROR.NotSupported, -2 => EN_BET_ERROR.InvalidResponse, -1 => EN_BET_ERROR.Timeout, _ => EN_BET_ERROR.Error } |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadError"]
 N0["L388 if"]
 M -->|포함| N0
 N1["L391 if"]
 M -->|포함| N1
 N2["L396 switch-expression"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadTaggedDouble` · L405–410

[Drilling.Common/Interface/Serial/CBeamExpander.cs:405–410](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L405-L410)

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
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:121–121](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L121-L121) | ReadTaggedDouble | False |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:122–122](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L122-L122) | ReadTaggedDouble | False |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:127–127](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L127-L127) | ReadTaggedDouble | False |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:128–128](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L128-L128) | ReadTaggedDouble | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 408 | response.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 409 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 407 | local-declaration | 지역 변수를 선언합니다: var prefix = $"{tag}:"; |
| 407 | variable-initializer | 변수의 초기값을 지정합니다: prefix = $"{tag}:" |
| 408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: response.StartsWith(prefix, StringComparison.OrdinalIgnoreCase) |
| 408 | conditional-expression | 조건에 따라 결과식을 선택합니다: response.StartsWith(prefix, StringComparison.OrdinalIgnoreCase) ? response[prefix.Length..] : response |
| 408 | local-declaration | 지역 변수를 선언합니다: var value = response.StartsWith(prefix, StringComparison.OrdinalIgnoreCase) ? response[prefix.Length..] : response; |
| 408 | variable-initializer | 변수의 초기값을 지정합니다: value = response.StartsWith(prefix, StringComparison.OrdinalIgnoreCase) ? response[prefix.Length..] : response |
| 409 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out var result) |
| 409 | conditional-expression | 조건에 따라 결과식을 선택합니다: double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out var result) ? result : defaultValue |
| 409 | return | 호출자에게 값 또는 제어를 반환합니다: return double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out var result) ? result : defaultValue; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryReadBeamPosition` · L412–448

[Drilling.Common/Interface/Serial/CBeamExpander.cs:412–448](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L412-L448)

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
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:234–234](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L234-L234) | TryReadBeamPosition | False |
| [Drilling.Common/Interface/Serial/CBeamExpander.cs:274–274](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L274-L274) | TryReadBeamPosition | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 414 | response.Trim | resolved | string string.Trim() |
| 415 | text.IndexOf | resolved | int string.IndexOf(char, System.StringComparison) |
| 421 | text.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 422 | text.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 428 | value.EndsWith | resolved | bool string.EndsWith(char) |
| 430 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 431 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 439 | new string | resolved | string.String(char[]?) |
| 439 | value.TakeWhile(MatchesChar).ToArray | resolved | char[] System.Collections.Generic.IEnumerable<char>.ToArray<char>() |
| 439 | value.TakeWhile | resolved | System.Collections.Generic.IEnumerable<char> System.Collections.Generic.IEnumerable<char>.TakeWhile<char>(System.Func<char, bool>) |
| 440 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 440 | double.IsFinite | resolved | bool double.IsFinite(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: response.Trim() |
| 414 | local-declaration | 지역 변수를 선언합니다: var text = response.Trim(); |
| 414 | variable-initializer | 변수의 초기값을 지정합니다: text = response.Trim() |
| 415 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.IndexOf(':', StringComparison.Ordinal) |
| 415 | local-declaration | 지역 변수를 선언합니다: var colonIndex = text.IndexOf(':', StringComparison.Ordinal); |
| 415 | variable-initializer | 변수의 초기값을 지정합니다: colonIndex = text.IndexOf(':', StringComparison.Ordinal) |
| 416 | conditional-expression | 조건에 따라 결과식을 선택합니다: colonIndex >= 0 ? text[(colonIndex + 1)..] : text |
| 416 | local-declaration | 지역 변수를 선언합니다: var value = colonIndex >= 0 ? text[(colonIndex + 1)..] : text; |
| 416 | variable-initializer | 변수의 초기값을 지정합니다: value = colonIndex >= 0 ? text[(colonIndex + 1)..] : text |
| 417 | if | 조건에 따라 분기합니다: if (poll is not null) |
| 420 | conditional-expression | 조건에 따라 결과식을 선택합니다: poll == "#7:" ? "M1:" : "M2:" |
| 420 | local-declaration | 지역 변수를 선언합니다: var tag = poll == "#7:" ? "M1:" : "M2:"; |
| 420 | variable-initializer | 변수의 초기값을 지정합니다: tag = poll == "#7:" ? "M1:" : "M2:" |
| 421 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.StartsWith(poll, StringComparison.Ordinal) |
| 421 | if | 조건에 따라 분기합니다: if (colonIndex >= 0 && !text.StartsWith(poll, StringComparison.Ordinal) && !text.StartsWith(tag, StringComparison.OrdinalIgnoreCase)) |
| 422 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.StartsWith(tag, StringComparison.OrdinalIgnoreCase) |
| 424 | assignment | 값을 대상에 대입합니다: position = 0 |
| 425 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 428 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.EndsWith('!') |
| 428 | if | 조건에 따라 분기합니다: if (value.EndsWith('!')) |
| 429 | assignment | 값을 대상에 대입합니다: value = value[..^1] |
| 430 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out position) |
| 430 | return | 호출자에게 값 또는 제어를 반환합니다: return double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out position) && double.IsFinite(position); |
| 431 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(position) |
| 439 | assignment | 값을 대상에 대입합니다: value = new string (value.TakeWhile(MatchesChar).ToArray()) |
| 439 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new string (value.TakeWhile(MatchesChar).ToArray()) |
| 439 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.TakeWhile(MatchesChar).ToArray() |
| 439 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.TakeWhile(MatchesChar) |
| 440 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out var step) |
| 440 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(step) |
| 440 | if | 조건에 따라 분기합니다: if (!double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out var step) &#124;&#124; !double.IsFinite(step)) |
| 442 | assignment | 값을 대상에 대입합니다: position = 0.0 |
| 443 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 446 | assignment | 값을 대상에 대입합니다: position = step |
| 447 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryReadBeamPosition"]
 N0["L417 if"]
 M -->|포함| N0
 N1["L421 if"]
 N0 -->|포함| N1
 N2["L428 if"]
 N0 -->|포함| N2
 N3["L440 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `MatchesChar` · L434–437

[Drilling.Common/Interface/Serial/CBeamExpander.cs:434–437](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L434-L437)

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
| 436 | char.IsDigit | resolved | bool char.IsDigit(char) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 436 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: char.IsDigit(character) |
| 436 | return | 호출자에게 값 또는 제어를 반환합니다: return char.IsDigit(character) &#124;&#124; character == '-' &#124;&#124; character == '+' &#124;&#124; character == '.'; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `InitMotor` · L453–453

[Drilling.Common/Interface/Serial/CBeamExpander.cs:453–453](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L453-L453)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_BET_COMMAND.InitMotor |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_BET_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:18352:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `MoveManual` · L454–454

[Drilling.Common/Interface/Serial/CBeamExpander.cs:454–454](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L454-L454)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_BET_COMMAND.MoveManual |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_BET_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:18352:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `MoveMagnification` · L455–455

[Drilling.Common/Interface/Serial/CBeamExpander.cs:455–455](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L455-L455)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_BET_COMMAND.MoveMagnification |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_BET_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:18352:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `MoveDivergence` · L456–456

[Drilling.Common/Interface/Serial/CBeamExpander.cs:456–456](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L456-L456)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_BET_COMMAND.MoveDivergence |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_BET_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:18352:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `MoveTable` · L457–457

[Drilling.Common/Interface/Serial/CBeamExpander.cs:457–457](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L457-L457)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_BET_COMMAND.MoveTable |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_BET_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:18352:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Stop` · L458–458

[Drilling.Common/Interface/Serial/CBeamExpander.cs:458–458](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L458-L458)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_BET_COMMAND.Stop |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_BET_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:18352:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `ResetAlarm` · L459–459

[Drilling.Common/Interface/Serial/CBeamExpander.cs:459–459](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L459-L459)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_BET_COMMAND.ResetAlarm |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_BET_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:18352:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Refresh` · L460–460

[Drilling.Common/Interface/Serial/CBeamExpander.cs:460–460](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L460-L460)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_BET_COMMAND.Refresh |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_BET_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:18352:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `PollMagnificationPosition` · L461–461

[Drilling.Common/Interface/Serial/CBeamExpander.cs:461–461](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L461-L461)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_BET_COMMAND.PollMagnificationPosition |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_BET_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:18352:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `PollDivergencePosition` · L462–462

[Drilling.Common/Interface/Serial/CBeamExpander.cs:462–462](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L462-L462)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_BET_COMMAND.PollDivergencePosition |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_BET_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:18352:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Ok` · L467–467

[Drilling.Common/Interface/Serial/CBeamExpander.cs:467–467](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L467-L467)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_BET_ERROR.Ok |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_BET_ERROR |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:18584:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Error` · L468–468

[Drilling.Common/Interface/Serial/CBeamExpander.cs:468–468](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L468-L468)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_BET_ERROR.Error |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_BET_ERROR |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:18584:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Timeout` · L469–469

[Drilling.Common/Interface/Serial/CBeamExpander.cs:469–469](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L469-L469)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_BET_ERROR.Timeout |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_BET_ERROR |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:18584:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `InvalidResponse` · L470–470

[Drilling.Common/Interface/Serial/CBeamExpander.cs:470–470](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L470-L470)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_BET_ERROR.InvalidResponse |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_BET_ERROR |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:18584:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `NotSupported` · L471–471

[Drilling.Common/Interface/Serial/CBeamExpander.cs:471–471](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L471-L471)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_BET_ERROR.NotSupported |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_BET_ERROR |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:18584:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `DefaultRowBeamSize` · L492–492

[Drilling.Common/Interface/Serial/CBeamExpander.cs:492–492](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L492-L492)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Interface.ST_BET_TABLE_DATA.DefaultRowBeamSize |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:19209:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 492 | variable-initializer | 변수의 초기값을 지정합니다: DefaultRowBeamSize = 32.64 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `SpotSize` · L493–499

[Drilling.Common/Interface/Serial/CBeamExpander.cs:493–499](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L493-L499)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Interface.ST_BET_TABLE_DATA.SpotSize |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:19209:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_SpotSize` · L495–498

[Drilling.Common/Interface/Serial/CBeamExpander.cs:495–498](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/Serial/CBeamExpander.cs#L495-L498)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Interface.ST_BET_TABLE_DATA.SpotSize.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Interface/Serial/CBeamExpander.cs:19209:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 497 | conditional-expression | 조건에 따라 결과식을 선택합니다: Magnification == 0.0 ? 0.001 : (DefaultRowBeamSize / Magnification) / 1000.0 |
| 497 | return | 호출자에게 값 또는 제어를 반환합니다: return Magnification == 0.0 ? 0.001 : (DefaultRowBeamSize / Magnification) / 1000.0; |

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
