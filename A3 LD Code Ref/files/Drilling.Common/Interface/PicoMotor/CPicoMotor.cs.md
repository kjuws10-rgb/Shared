# Drilling.Common/Interface/PicoMotor/CPicoMotor.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 9864b096b93ac57652014d5b64393d6f3bd50097 |
| 원본 SHA256 | cff22f9b7ad427dacbcc1dbcab57d0c66020abbf43c91740975b2d0a423e28e8 |
| 파일 분류 | code |
| 원본 크기/행 | 40,375 bytes / 1,028 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs) |

## 파일의 역할과 읽는 순서

외부 통신과 장치 인터페이스를 연결합니다. 요청 생성·전송·수신·장치 실행을 같은 의미로 합치지 않습니다.

![파일 관계도](../../../../diagrams/files/5dc22b366ad2a8d20cd6.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CPicoMotor | ClassDeclaration | 6–60 | CPicoMotor |
| EN_PICO_MOTOR_COMMAND | EnumDeclaration | 62–79 | EN_PICO_MOTOR_COMMAND |
| EN_PICO_MOTOR_ERROR | EnumDeclaration | 81–101 | EN_PICO_MOTOR_ERROR |
| ST_PICO_MOTOR_STATUS | RecordDeclaration | 103–125 | ST_PICO_MOTOR_STATUS |
| CPicoMotorCommandSession | ClassDeclaration | 127–407 | CPicoMotorCommandSession |
| CPicoMotorService | ClassDeclaration | 409–1027 | CPicoMotorService |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| StepPerMillimeter | FieldDeclaration | L8–8 | int Drilling.Common.Interface.CPicoMotor.StepPerMillimeter |
| BuildAxisCommand | MethodDeclaration | L9–18 | string Drilling.Common.Interface.CPicoMotor.BuildAxisCommand(int, string, long?, bool) |
| BuildAxisCommand | MethodDeclaration | L20–24 | string Drilling.Common.Interface.CPicoMotor.BuildAxisCommand(int, string, string) |
| BuildGlobalCommand | MethodDeclaration | L26–29 | string Drilling.Common.Interface.CPicoMotor.BuildGlobalCommand(string, bool) |
| MillimeterToStep | MethodDeclaration | L31–34 | long Drilling.Common.Interface.CPicoMotor.MillimeterToStep(double) |
| StepToMillimeter | MethodDeclaration | L36–39 | double Drilling.Common.Interface.CPicoMotor.StepToMillimeter(long) |
| TryParseLong | MethodDeclaration | L41–44 | bool Drilling.Common.Interface.CPicoMotor.TryParseLong(string, out long) |
| TryParseInt | MethodDeclaration | L46–49 | bool Drilling.Common.Interface.CPicoMotor.TryParseInt(string, out int) |
| NormalizeResponse | MethodDeclaration | L51–54 | string Drilling.Common.Interface.CPicoMotor.NormalizeResponse(string) |
| ToError | MethodDeclaration | L56–59 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR Drilling.Common.Interface.CPicoMotor.ToError(int) |
| Connect | EnumMemberDeclaration | L64–64 | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND.Connect |
| Disconnect | EnumMemberDeclaration | L65–65 | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND.Disconnect |
| SelectMotor | EnumMemberDeclaration | L66–66 | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND.SelectMotor |
| SetVelocity | EnumMemberDeclaration | L67–67 | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND.SetVelocity |
| SetAcceleration | EnumMemberDeclaration | L68–68 | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND.SetAcceleration |
| StopMotion | EnumMemberDeclaration | L69–69 | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND.StopMotion |
| Home | EnumMemberDeclaration | L70–70 | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND.Home |
| JogNegative | EnumMemberDeclaration | L71–71 | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND.JogNegative |
| JogPositive | EnumMemberDeclaration | L72–72 | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND.JogPositive |
| MoveRelativeNegative | EnumMemberDeclaration | L73–73 | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND.MoveRelativeNegative |
| MoveRelativePositive | EnumMemberDeclaration | L74–74 | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND.MoveRelativePositive |
| MoveAbsolute | EnumMemberDeclaration | L75–75 | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND.MoveAbsolute |
| AllMotorStart | EnumMemberDeclaration | L76–76 | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND.AllMotorStart |
| AllMotorStop | EnumMemberDeclaration | L77–77 | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND.AllMotorStop |
| Refresh | EnumMemberDeclaration | L78–78 | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND.Refresh |
| Ok | EnumMemberDeclaration | L83–83 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR.Ok |
| Error | EnumMemberDeclaration | L84–84 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR.Error |
| OverTemp | EnumMemberDeclaration | L85–85 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR.OverTemp |
| CommandNotExist | EnumMemberDeclaration | L86–86 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR.CommandNotExist |
| ParameterOutOfRange | EnumMemberDeclaration | L87–87 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR.ParameterOutOfRange |
| AxisNoOutOfRange | EnumMemberDeclaration | L88–88 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR.AxisNoOutOfRange |
| EepromWriteFail | EnumMemberDeclaration | L89–89 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR.EepromWriteFail |
| EepromReadFail | EnumMemberDeclaration | L90–90 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR.EepromReadFail |
| AxisNoMissing | EnumMemberDeclaration | L91–91 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR.AxisNoMissing |
| CommandParameterMissing | EnumMemberDeclaration | L92–92 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR.CommandParameterMissing |
| Rs485ExtFault | EnumMemberDeclaration | L93–93 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR.Rs485ExtFault |
| Rs485CrcFault | EnumMemberDeclaration | L94–94 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR.Rs485CrcFault |
| ControllerNoOutOfRange | EnumMemberDeclaration | L95–95 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR.ControllerNoOutOfRange |
| ScanInProgress | EnumMemberDeclaration | L96–96 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR.ScanInProgress |
| Timeout | EnumMemberDeclaration | L97–97 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR.Timeout |
| InvalidResponse | EnumMemberDeclaration | L98–98 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR.InvalidResponse |
| Offline | EnumMemberDeclaration | L99–99 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR.Offline |
| NotSupported | EnumMemberDeclaration | L100–100 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR.NotSupported |
| Empty | PropertyDeclaration | L124–124 | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS Drilling.Common.Interface.ST_PICO_MOTOR_STATUS.Empty |
| get_Empty | GetAccessorDeclaration | L124–124 | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS Drilling.Common.Interface.ST_PICO_MOTOR_STATUS.Empty.get |
| _syncRoot | FieldDeclaration | L129–129 | object Drilling.Common.Interface.CPicoMotorCommandSession._syncRoot |
| _cmdLib | FieldDeclaration | L130–130 | CmdLib8742? Drilling.Common.Interface.CPicoMotorCommandSession._cmdLib |
| _deviceKey | FieldDeclaration | L131–131 | string Drilling.Common.Interface.CPicoMotorCommandSession._deviceKey |
| IsConnected | PropertyDeclaration | L132–138 | bool Drilling.Common.Interface.CPicoMotorCommandSession.IsConnected |
| get_IsConnected | GetAccessorDeclaration | L134–137 | bool Drilling.Common.Interface.CPicoMotorCommandSession.IsConnected.get |
| DeviceKey | PropertyDeclaration | L140–146 | string Drilling.Common.Interface.CPicoMotorCommandSession.DeviceKey |
| get_DeviceKey | GetAccessorDeclaration | L142–145 | string Drilling.Common.Interface.CPicoMotorCommandSession.DeviceKey.get |
| Connect | MethodDeclaration | L148–175 | bool Drilling.Common.Interface.CPicoMotorCommandSession.Connect(int) |
| Disconnect | MethodDeclaration | L177–196 | void Drilling.Common.Interface.CPicoMotorCommandSession.Disconnect() |
| GetIdentification | MethodDeclaration | L198–207 | string Drilling.Common.Interface.CPicoMotorCommandSession.GetIdentification() |
| MatchesCmdlib8742 | LocalFunctionStatement | L201–204 | bool MatchesCmdlib8742(CmdLib8742) |
| GetPositionStep | MethodDeclaration | L209–219 | int Drilling.Common.Interface.CPicoMotorCommandSession.GetPositionStep(int) |
| MatchesCmdlib8742 | LocalFunctionStatement | L212–215 | bool MatchesCmdlib8742(CmdLib8742) |
| GetVelocityStep | MethodDeclaration | L221–231 | int Drilling.Common.Interface.CPicoMotorCommandSession.GetVelocityStep(int) |
| MatchesCmdlib8742 | LocalFunctionStatement | L224–227 | bool MatchesCmdlib8742(CmdLib8742) |
| GetAccelerationStep | MethodDeclaration | L233–243 | int Drilling.Common.Interface.CPicoMotorCommandSession.GetAccelerationStep(int) |
| MatchesCmdlib8742 | LocalFunctionStatement | L236–239 | bool MatchesCmdlib8742(CmdLib8742) |
| GetMotionDone | MethodDeclaration | L245–255 | bool Drilling.Common.Interface.CPicoMotorCommandSession.GetMotionDone(int) |
| MatchesCmdlib8742 | LocalFunctionStatement | L248–251 | bool MatchesCmdlib8742(CmdLib8742) |
| GetErrorCode | MethodDeclaration | L257–267 | int Drilling.Common.Interface.CPicoMotorCommandSession.GetErrorCode() |
| MatchesCmdlib8742 | LocalFunctionStatement | L260–263 | bool MatchesCmdlib8742(CmdLib8742) |
| GetHomePositionStep | MethodDeclaration | L269–279 | long Drilling.Common.Interface.CPicoMotorCommandSession.GetHomePositionStep(int) |
| MatchesCmdlib8742 | LocalFunctionStatement | L272–275 | bool MatchesCmdlib8742(CmdLib8742) |
| SetVelocity | MethodDeclaration | L281–289 | void Drilling.Common.Interface.CPicoMotorCommandSession.SetVelocity(int, int) |
| MatchesCmdlib8742 | LocalFunctionStatement | L283–286 | bool MatchesCmdlib8742(CmdLib8742) |
| SetAcceleration | MethodDeclaration | L291–299 | void Drilling.Common.Interface.CPicoMotorCommandSession.SetAcceleration(int, int) |
| MatchesCmdlib8742 | LocalFunctionStatement | L293–296 | bool MatchesCmdlib8742(CmdLib8742) |
| StopMotion | MethodDeclaration | L301–309 | void Drilling.Common.Interface.CPicoMotorCommandSession.StopMotion(int) |
| MatchesCmdlib8742 | LocalFunctionStatement | L303–306 | bool MatchesCmdlib8742(CmdLib8742) |
| AbortMotion | MethodDeclaration | L311–319 | void Drilling.Common.Interface.CPicoMotorCommandSession.AbortMotion() |
| MatchesCmdlib8742 | LocalFunctionStatement | L313–316 | bool MatchesCmdlib8742(CmdLib8742) |
| MoveHome | MethodDeclaration | L321–325 | void Drilling.Common.Interface.CPicoMotorCommandSession.MoveHome(int) |
| JogNegative | MethodDeclaration | L327–335 | void Drilling.Common.Interface.CPicoMotorCommandSession.JogNegative(int) |
| MatchesCmdlib8742 | LocalFunctionStatement | L329–332 | bool MatchesCmdlib8742(CmdLib8742) |
| JogPositive | MethodDeclaration | L337–345 | void Drilling.Common.Interface.CPicoMotorCommandSession.JogPositive(int) |
| MatchesCmdlib8742 | LocalFunctionStatement | L339–342 | bool MatchesCmdlib8742(CmdLib8742) |
| RelativeMove | MethodDeclaration | L347–355 | void Drilling.Common.Interface.CPicoMotorCommandSession.RelativeMove(int, long) |
| MatchesCmdlib8742 | LocalFunctionStatement | L349–352 | bool MatchesCmdlib8742(CmdLib8742) |
| AbsoluteMove | MethodDeclaration | L357–365 | void Drilling.Common.Interface.CPicoMotorCommandSession.AbsoluteMove(int, long) |
| MatchesCmdlib8742 | LocalFunctionStatement | L359–362 | bool MatchesCmdlib8742(CmdLib8742) |
| Dispose | MethodDeclaration | L367–370 | void Drilling.Common.Interface.CPicoMotorCommandSession.Dispose() |
| Execute | MethodDeclaration | L372–383 | bool Drilling.Common.Interface.CPicoMotorCommandSession.Execute(System.Func<CmdLib8742, bool>) |
| ExecuteOrThrow | MethodDeclaration | L385–391 | void Drilling.Common.Interface.CPicoMotorCommandSession.ExecuteOrThrow(System.Func<CmdLib8742, bool>, string) |
| ClampMotorNo | MethodDeclaration | L393–396 | int Drilling.Common.Interface.CPicoMotorCommandSession.ClampMotorNo(int) |
| ToInt32Step | MethodDeclaration | L398–406 | int Drilling.Common.Interface.CPicoMotorCommandSession.ToInt32Step(long) |
| _syncRoot | FieldDeclaration | L411–411 | object Drilling.Common.Interface.CPicoMotorService._syncRoot |
| _sessions | FieldDeclaration | L412–412 | System.Collections.Generic.Dictionary<int, Drilling.Common.Interface.CPicoMotorCommandSession> Drilling.Common.Interface.CPicoMotorService._sessions |
| _statuses | FieldDeclaration | L413–413 | System.Collections.Generic.Dictionary<int, Drilling.Common.Interface.ST_PICO_MOTOR_STATUS> Drilling.Common.Interface.CPicoMotorService._statuses |
| _allMoveTokens | FieldDeclaration | L414–414 | System.Collections.Generic.Dictionary<int, System.Threading.CancellationTokenSource> Drilling.Common.Interface.CPicoMotorService._allMoveTokens |
| _motionTokens | FieldDeclaration | L415–415 | System.Collections.Generic.Dictionary<int, System.Threading.CancellationTokenSource> Drilling.Common.Interface.CPicoMotorService._motionTokens |
| SimulationIntervalMs | FieldDeclaration | L416–416 | int Drilling.Common.Interface.CPicoMotorService.SimulationIntervalMs |
| GetStatus | MethodDeclaration | L417–423 | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS Drilling.Common.Interface.CPicoMotorService.GetStatus(int) |
| Refresh | MethodDeclaration | L425–471 | System.Threading.Tasks.Task<Drilling.Common.Interface.ST_PICO_MOTOR_STATUS> Drilling.Common.Interface.CPicoMotorService.Refresh(int, bool, System.Threading.CancellationToken) |
| SelectStatus | LocalFunctionStatement | L437–468 | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS SelectStatus() |
| Execute | MethodDeclaration | L473–540 | System.Threading.Tasks.Task<Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT> Drilling.Common.Interface.CPicoMotorService.Execute(int, bool, Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND, int, double, System.Threading.CancellationToken) |
| ExecuteLiveCallback | LocalFunctionStatement | L476–479 | void ExecuteLiveCallback() |
| ExecuteAllMove | MethodDeclaration | L542–638 | System.Threading.Tasks.Task<Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT> Drilling.Common.Interface.CPicoMotorService.ExecuteAllMove(int, bool, System.Collections.Generic.IReadOnlyCollection<int>, double, int, System.Threading.CancellationToken) |
| ShouldIncludeItem | LocalFunctionStatement | L544–547 | bool ShouldIncludeItem(int) |
| SelectValue | LocalFunctionStatement | L549–552 | int SelectValue(int) |
| GeneratedMoveCallback | LocalFunctionStatement | L598–605 | void GeneratedMoveCallback() |
| CancelAllMove | MethodDeclaration | L640–647 | void Drilling.Common.Interface.CPicoMotorService.CancelAllMove(int) |
| CancelMotion | MethodDeclaration | L649–658 | void Drilling.Common.Interface.CPicoMotorService.CancelMotion(int) |
| IsMoveCommand | MethodDeclaration | L660–663 | bool Drilling.Common.Interface.CPicoMotorService.IsMoveCommand(Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND) |
| ValidateSimulationMove | MethodDeclaration | L665–688 | bool Drilling.Common.Interface.CPicoMotorService.ValidateSimulationMove(int, out Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT) |
| SimulateAllMotorMoveByDelta | MethodDeclaration | L690–734 | System.Threading.Tasks.Task Drilling.Common.Interface.CPicoMotorService.SimulateAllMotorMoveByDelta(int, System.Collections.Generic.IReadOnlyList<int>, double, System.Threading.CancellationToken) |
| SelectMotorNo | LocalFunctionStatement | L693–696 | int SelectMotorNo(int) |
| SelectValue | LocalFunctionStatement | L698–701 | double SelectValue(int) |
| WaitAllMotorsDone | MethodDeclaration | L736–760 | System.Threading.Tasks.Task Drilling.Common.Interface.CPicoMotorService.WaitAllMotorsDone(Drilling.Common.Interface.CPicoMotorCommandSession, System.Collections.Generic.IReadOnlyList<int>, System.Threading.CancellationToken) |
| Matches | LocalFunctionStatement | L739–742 | bool Matches() |
| GetSimulationStepDistance | MethodDeclaration | L762–765 | double Drilling.Common.Interface.CPicoMotorService.GetSimulationStepDistance(Drilling.Common.Interface.ST_PICO_MOTOR_STATUS) |
| Disconnect | MethodDeclaration | L767–779 | void Drilling.Common.Interface.CPicoMotorService.Disconnect(int) |
| DisconnectAll | MethodDeclaration | L781–796 | void Drilling.Common.Interface.CPicoMotorService.DisconnectAll() |
| Dispose | MethodDeclaration | L798–801 | void Drilling.Common.Interface.CPicoMotorService.Dispose() |
| ExecuteLive | MethodDeclaration | L803–870 | void Drilling.Common.Interface.CPicoMotorService.ExecuteLive(int, Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND, int, double) |
| ExecuteSimulation | MethodDeclaration | L872–909 | void Drilling.Common.Interface.CPicoMotorService.ExecuteSimulation(int, Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND, int, double) |
| ExecuteSimulationPositionMove | MethodDeclaration | L911–970 | System.Threading.Tasks.Task Drilling.Common.Interface.CPicoMotorService.ExecuteSimulationPositionMove(int, Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND, int, double, System.Threading.CancellationToken) |
| GetSession | MethodDeclaration | L972–986 | Drilling.Common.Interface.CPicoMotorCommandSession Drilling.Common.Interface.CPicoMotorService.GetSession(int, bool) |
| SetStatus | MethodDeclaration | L988–992 | void Drilling.Common.Interface.CPicoMotorService.SetStatus(int, Drilling.Common.Interface.ST_PICO_MOTOR_STATUS) |
| GetPosition | MethodDeclaration | L994–1003 | double Drilling.Common.Interface.CPicoMotorService.GetPosition(Drilling.Common.Interface.ST_PICO_MOTOR_STATUS, int) |
| SetPosition | MethodDeclaration | L1005–1026 | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS Drilling.Common.Interface.CPicoMotorService.SetPosition(Drilling.Common.Interface.ST_PICO_MOTOR_STATUS, int, double) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `StepPerMillimeter` · L8–8

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:8–8](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L8-L8)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Interface.CPicoMotor.StepPerMillimeter |
| 접근/수식자 | Public / public, const |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:110:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 8 | variable-initializer | 변수의 초기값을 지정합니다: StepPerMillimeter = 50000 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildAxisCommand` · L9–18

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:9–18](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L9-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CPicoMotor.BuildAxisCommand(int, string, long?, bool) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:110:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| motorNo | int | None | False /  |
| command | string | None | False /  |
| value | long? | None | True / null |
| isQuery | bool | None | True / false |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 11 | Math.Clamp | resolved | int System.Math.Clamp(int, int, int) |
| 17 | value.Value.ToString | resolved | string long.ToString(System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(motorNo, 1, 4) |
| 11 | local-declaration | 지역 변수를 선언합니다: var axis = Math.Clamp(motorNo, 1, 4); |
| 11 | variable-initializer | 변수의 초기값을 지정합니다: axis = Math.Clamp(motorNo, 1, 4) |
| 12 | if | 조건에 따라 분기합니다: if (isQuery) |
| 14 | return | 호출자에게 값 또는 제어를 반환합니다: return $"{axis}{command}?\n"; |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Value.ToString(CultureInfo.InvariantCulture) |
| 17 | conditional-expression | 조건에 따라 결과식을 선택합니다: value is null ? $"{axis}{command}\n" : $"{axis}{command}{value.Value.ToString(CultureInfo.InvariantCulture)}\n" |
| 17 | return | 호출자에게 값 또는 제어를 반환합니다: return value is null ? $"{axis}{command}\n" : $"{axis}{command}{value.Value.ToString(CultureInfo.InvariantCulture)}\n"; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildAxisCommand"]
 N0["L12 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildAxisCommand` · L20–24

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:20–24](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L20-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CPicoMotor.BuildAxisCommand(int, string, string) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:110:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| motorNo | int | None | False /  |
| command | string | None | False /  |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 22 | Math.Clamp | resolved | int System.Math.Clamp(int, int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(motorNo, 1, 4) |
| 22 | local-declaration | 지역 변수를 선언합니다: var axis = Math.Clamp(motorNo, 1, 4); |
| 22 | variable-initializer | 변수의 초기값을 지정합니다: axis = Math.Clamp(motorNo, 1, 4) |
| 23 | return | 호출자에게 값 또는 제어를 반환합니다: return $"{axis}{command}{value}\n"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildGlobalCommand` · L26–29

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:26–29](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L26-L29)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CPicoMotor.BuildGlobalCommand(string, bool) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:110:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | string | None | False /  |
| isQuery | bool | None | True / false |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 28 | conditional-expression | 조건에 따라 결과식을 선택합니다: isQuery ? $"{command}?\n" : $"{command}\n" |
| 28 | return | 호출자에게 값 또는 제어를 반환합니다: return isQuery ? $"{command}?\n" : $"{command}\n"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `MillimeterToStep` · L31–34

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:31–34](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L31-L34)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.Common.Interface.CPicoMotor.MillimeterToStep(double) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:110:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:485–485](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L485-L485) | CPicoMotor.MillimeterToStep | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:597–597](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L597-L597) | CPicoMotor.MillimeterToStep | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:828–828](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L828-L828) | CPicoMotor.MillimeterToStep | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:831–831](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L831-L831) | CPicoMotor.MillimeterToStep | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:850–850](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L850-L850) | CPicoMotor.MillimeterToStep | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:853–853](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L853-L853) | CPicoMotor.MillimeterToStep | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:856–856](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L856-L856) | CPicoMotor.MillimeterToStep | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 33 | Convert.ToInt64 | resolved | long System.Convert.ToInt64(double) |
| 33 | Math.Round | resolved | double System.Math.Round(double, System.MidpointRounding) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToInt64(Math.Round(value * StepPerMillimeter, MidpointRounding.AwayFromZero)) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Round(value * StepPerMillimeter, MidpointRounding.AwayFromZero) |
| 33 | return | 호출자에게 값 또는 제어를 반환합니다: return Convert.ToInt64(Math.Round(value * StepPerMillimeter, MidpointRounding.AwayFromZero)); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `StepToMillimeter` · L36–39

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:36–39](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L36-L39)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Interface.CPicoMotor.StepToMillimeter(long) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:110:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | long | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:453–453](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L453-L453) | CPicoMotor.StepToMillimeter | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:454–454](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L454-L454) | CPicoMotor.StepToMillimeter | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:455–455](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L455-L455) | CPicoMotor.StepToMillimeter | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:456–456](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L456-L456) | CPicoMotor.StepToMillimeter | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:458–458](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L458-L458) | CPicoMotor.StepToMillimeter | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:459–459](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L459-L459) | CPicoMotor.StepToMillimeter | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:894–894](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L894-L894) | CPicoMotor.StepToMillimeter | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:926–926](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L926-L926) | CPicoMotor.StepToMillimeter | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:6604–6604](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L6604-L6604) | CPicoMotor.StepToMillimeter | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 38 | return | 호출자에게 값 또는 제어를 반환합니다: return value / (double)StepPerMillimeter; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryParseLong` · L41–44

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:41–44](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L41-L44)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CPicoMotor.TryParseLong(string, out long) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:110:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| response | string | None | False /  |
| value | long | Out | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 43 | long.TryParse | resolved | bool long.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out long) |
| 43 | NormalizeResponse | resolved | string Drilling.Common.Interface.CPicoMotor.NormalizeResponse(string) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:51 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: long.TryParse(NormalizeResponse(response), NumberStyles.Integer, CultureInfo.InvariantCulture, out value) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeResponse(response) |
| 43 | return | 호출자에게 값 또는 제어를 반환합니다: return long.TryParse(NormalizeResponse(response), NumberStyles.Integer, CultureInfo.InvariantCulture, out value); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryParseInt` · L46–49

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:46–49](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L46-L49)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CPicoMotor.TryParseInt(string, out int) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:110:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| response | string | None | False /  |
| value | int | Out | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 48 | int.TryParse | resolved | bool int.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out int) |
| 48 | NormalizeResponse | resolved | string Drilling.Common.Interface.CPicoMotor.NormalizeResponse(string) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:51 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(NormalizeResponse(response), NumberStyles.Integer, CultureInfo.InvariantCulture, out value) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeResponse(response) |
| 48 | return | 호출자에게 값 또는 제어를 반환합니다: return int.TryParse(NormalizeResponse(response), NumberStyles.Integer, CultureInfo.InvariantCulture, out value); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NormalizeResponse` · L51–54

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:51–54](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L51-L54)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CPicoMotor.NormalizeResponse(string) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:110:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| response | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:43–43](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L43-L43) | NormalizeResponse | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:48–48](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L48-L48) | NormalizeResponse | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:266–266](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L266-L266) | CPicoMotor.NormalizeResponse | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:278–278](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L278-L278) | CPicoMotor.NormalizeResponse | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 53 | response.Trim().TrimEnd('\0').Trim | resolved | string string.Trim() |
| 53 | response.Trim().TrimEnd | resolved | string string.TrimEnd(char) |
| 53 | response.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: response.Trim().TrimEnd('\0').Trim() |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: response.Trim().TrimEnd('\0') |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: response.Trim() |
| 53 | return | 호출자에게 값 또는 제어를 반환합니다: return response.Trim().TrimEnd('\0').Trim(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ToError` · L56–59

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:56–59](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L56-L59)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR Drilling.Common.Interface.CPicoMotor.ToError(int) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:110:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| errorCode | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:463–463](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L463-L463) | CPicoMotor.ToError | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 58 | Enum.IsDefined | resolved | bool System.Enum.IsDefined(System.Type, object) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enum.IsDefined(typeof(EN_PICO_MOTOR_ERROR), errorCode) |
| 58 | conditional-expression | 조건에 따라 결과식을 선택합니다: Enum.IsDefined(typeof(EN_PICO_MOTOR_ERROR), errorCode) ? (EN_PICO_MOTOR_ERROR)errorCode : EN_PICO_MOTOR_ERROR.Error |
| 58 | return | 호출자에게 값 또는 제어를 반환합니다: return Enum.IsDefined(typeof(EN_PICO_MOTOR_ERROR), errorCode) ? (EN_PICO_MOTOR_ERROR)errorCode : EN_PICO_MOTOR_ERROR.Error; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Connect` · L64–64

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:64–64](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L64-L64)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND.Connect |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:2182:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Disconnect` · L65–65

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L65-L65)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND.Disconnect |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:2182:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `SelectMotor` · L66–66

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L66-L66)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND.SelectMotor |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:2182:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `SetVelocity` · L67–67

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:67–67](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L67-L67)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND.SetVelocity |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:2182:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `SetAcceleration` · L68–68

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:68–68](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L68-L68)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND.SetAcceleration |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:2182:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `StopMotion` · L69–69

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:69–69](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L69-L69)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND.StopMotion |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:2182:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Home` · L70–70

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:70–70](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L70-L70)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND.Home |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:2182:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `JogNegative` · L71–71

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:71–71](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L71-L71)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND.JogNegative |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:2182:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `JogPositive` · L72–72

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:72–72](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L72-L72)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND.JogPositive |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:2182:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `MoveRelativeNegative` · L73–73

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:73–73](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L73-L73)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND.MoveRelativeNegative |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:2182:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `MoveRelativePositive` · L74–74

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:74–74](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L74-L74)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND.MoveRelativePositive |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:2182:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `MoveAbsolute` · L75–75

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:75–75](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L75-L75)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND.MoveAbsolute |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:2182:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `AllMotorStart` · L76–76

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L76-L76)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND.AllMotorStart |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:2182:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `AllMotorStop` · L77–77

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L77-L77)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND.AllMotorStop |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:2182:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Refresh` · L78–78

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:78–78](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L78-L78)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND.Refresh |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:2182:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Ok` · L83–83

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:83–83](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L83-L83)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR.Ok |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:2575:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Error` · L84–84

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:84–84](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L84-L84)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR.Error |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:2575:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `OverTemp` · L85–85

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:85–85](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L85-L85)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR.OverTemp |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:2575:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `CommandNotExist` · L86–86

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:86–86](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L86-L86)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR.CommandNotExist |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:2575:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `ParameterOutOfRange` · L87–87

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:87–87](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L87-L87)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR.ParameterOutOfRange |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:2575:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `AxisNoOutOfRange` · L88–88

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:88–88](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L88-L88)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR.AxisNoOutOfRange |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:2575:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `EepromWriteFail` · L89–89

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:89–89](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L89-L89)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR.EepromWriteFail |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:2575:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `EepromReadFail` · L90–90

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:90–90](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L90-L90)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR.EepromReadFail |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:2575:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `AxisNoMissing` · L91–91

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L91-L91)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR.AxisNoMissing |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:2575:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `CommandParameterMissing` · L92–92

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L92-L92)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR.CommandParameterMissing |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:2575:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Rs485ExtFault` · L93–93

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L93-L93)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR.Rs485ExtFault |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:2575:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Rs485CrcFault` · L94–94

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L94-L94)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR.Rs485CrcFault |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:2575:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `ControllerNoOutOfRange` · L95–95

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:95–95](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L95-L95)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR.ControllerNoOutOfRange |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:2575:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `ScanInProgress` · L96–96

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:96–96](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L96-L96)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR.ScanInProgress |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:2575:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Timeout` · L97–97

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:97–97](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L97-L97)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR.Timeout |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:2575:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `InvalidResponse` · L98–98

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:98–98](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L98-L98)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR.InvalidResponse |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:2575:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Offline` · L99–99

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:99–99](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L99-L99)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR.Offline |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:2575:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `NotSupported` · L100–100

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:100–100](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L100-L100)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR.NotSupported |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:2575:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Empty` · L124–124

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:124–124](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L124-L124)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS Drilling.Common.Interface.ST_PICO_MOTOR_STATUS.Empty |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:3143:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 124 | new | resolved | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS.ST_PICO_MOTOR_STATUS(bool, string, int, double, double, double, double, long, double, double, string, int, int, int, double, bool, Drilling.Common.Interface.EN_PICO_MOTOR_ERROR, System.DateTimeOffset?) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:103 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(false, "8742", 1, 0.0, 0.0, 0.0, 0.0, 0, 0.0, 0.0, "IDLE", 0, 0, 0, 0.0, true, EN_PICO_MOTOR_ERROR.Ok, null) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Empty` · L124–124

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:124–124](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L124-L124)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS Drilling.Common.Interface.ST_PICO_MOTOR_STATUS.Empty.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:3143:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_syncRoot` · L129–129

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:129–129](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L129-L129)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | object Drilling.Common.Interface.CPicoMotorCommandSession._syncRoot |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | object |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:4017:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 129 | new | resolved | object.Object() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 129 | variable-initializer | 변수의 초기값을 지정합니다: _syncRoot = new() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_cmdLib` · L130–130

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:130–130](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L130-L130)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | CmdLib8742? Drilling.Common.Interface.CPicoMotorCommandSession._cmdLib |
| 접근/수식자 | Private / private |
| 반환/값 타입 | CmdLib8742? |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:4017:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_deviceKey` · L131–131

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:131–131](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L131-L131)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CPicoMotorCommandSession._deviceKey |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:4017:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 131 | variable-initializer | 변수의 초기값을 지정합니다: _deviceKey = string.Empty |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsConnected` · L132–138

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:132–138](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L132-L138)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CPicoMotorCommandSession.IsConnected |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:4017:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsConnected` · L134–137

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:134–137](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L134-L137)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CPicoMotorCommandSession.IsConnected.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:4017:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 136 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(_deviceKey) |
| 136 | return | 호출자에게 값 또는 제어를 반환합니다: return _cmdLib is not null && !string.IsNullOrWhiteSpace(_deviceKey); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `DeviceKey` · L140–146

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:140–146](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L140-L146)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CPicoMotorCommandSession.DeviceKey |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:4017:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_DeviceKey` · L142–145

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:142–145](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L142-L145)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CPicoMotorCommandSession.DeviceKey.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:4017:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 144 | return | 호출자에게 값 또는 제어를 반환합니다: return _deviceKey; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Connect` · L148–175

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:148–175](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L148-L175)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CPicoMotorCommandSession.Connect(int) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:4017:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| discoveryDelayMs | int | None | True / 5000 |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:808–808](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L808-L808) | session.Connect | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 158 | new CmdLib8742 | unresolved | None |
| 159 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 161 | cmdLib.Shutdown | unresolved | None |
| 165 | cmdLib.Open | unresolved | None |
| 167 | cmdLib.Shutdown | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 150 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_syncRoot) |
| 152 | if | 조건에 따라 분기합니다: if (IsConnected) |
| 154 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 157 | local-declaration | 지역 변수를 선언합니다: var deviceKey = string.Empty; |
| 157 | variable-initializer | 변수의 초기값을 지정합니다: deviceKey = string.Empty |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CmdLib8742(false, discoveryDelayMs, ref deviceKey) |
| 158 | local-declaration | 지역 변수를 선언합니다: var cmdLib = new CmdLib8742(false, discoveryDelayMs, ref deviceKey); |
| 158 | variable-initializer | 변수의 초기값을 지정합니다: cmdLib = new CmdLib8742(false, discoveryDelayMs, ref deviceKey) |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(deviceKey) |
| 159 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(deviceKey)) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cmdLib.Shutdown() |
| 162 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cmdLib.Open(deviceKey) |
| 165 | if | 조건에 따라 분기합니다: if (!cmdLib.Open(deviceKey)) |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cmdLib.Shutdown() |
| 168 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 171 | assignment | 값을 대상에 대입합니다: _cmdLib = cmdLib |
| 172 | assignment | 값을 대상에 대입합니다: _deviceKey = deviceKey |
| 173 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Connect"]
 N0["L150 lock"]
 M -->|포함| N0
 N1["L152 if"]
 N0 -->|포함| N1
 N2["L159 if"]
 N0 -->|포함| N2
 N3["L165 if"]
 N0 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Disconnect` · L177–196

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:177–196](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L177-L196)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CPicoMotorCommandSession.Disconnect() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:4017:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:369–369](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L369-L369) | Disconnect | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:817–817](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L817-L817) | session.Disconnect | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 187 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 189 | _cmdLib.Close | unresolved | None |
| 192 | _cmdLib.Shutdown | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 179 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_syncRoot) |
| 181 | if | 조건에 따라 분기합니다: if (_cmdLib is null) |
| 183 | assignment | 값을 대상에 대입합니다: _deviceKey = string.Empty |
| 184 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(_deviceKey) |
| 187 | if | 조건에 따라 분기합니다: if (!string.IsNullOrWhiteSpace(_deviceKey)) |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cmdLib.Close(_deviceKey) |
| 192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cmdLib.Shutdown() |
| 193 | assignment | 값을 대상에 대입합니다: _cmdLib = null |
| 194 | assignment | 값을 대상에 대입합니다: _deviceKey = string.Empty |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Disconnect"]
 N0["L179 lock"]
 M -->|포함| N0
 N1["L181 if"]
 N0 -->|포함| N1
 N2["L187 if"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetIdentification` · L198–207

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:198–207](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L198-L207)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CPicoMotorCommandSession.GetIdentification() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:4017:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:447–447](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L447-L447) | session.GetIdentification | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 206 | Execute | resolved | bool Drilling.Common.Interface.CPicoMotorCommandSession.Execute(System.Func<CmdLib8742, bool>) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:372 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 200 | local-declaration | 지역 변수를 선언합니다: var id = string.Empty; |
| 200 | variable-initializer | 변수의 초기값을 지정합니다: id = string.Empty |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Execute(MatchesCmdlib8742) |
| 206 | conditional-expression | 조건에 따라 결과식을 선택합니다: Execute(MatchesCmdlib8742) ? id : string.Empty |
| 206 | return | 호출자에게 값 또는 제어를 반환합니다: return Execute(MatchesCmdlib8742) ? id : string.Empty; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `MatchesCmdlib8742` · L201–204

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:201–204](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L201-L204)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool MatchesCmdlib8742(CmdLib8742) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:4017:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | CmdLib8742 | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 203 | command.GetIdentification | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.GetIdentification(_deviceKey, ref id) |
| 203 | return | 호출자에게 값 또는 제어를 반환합니다: return command.GetIdentification(_deviceKey, ref id); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetPositionStep` · L209–219

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:209–219](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L209-L219)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Interface.CPicoMotorCommandSession.GetPositionStep(int) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:4017:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| motorNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:453–453](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L453-L453) | session.GetPositionStep | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:454–454](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L454-L454) | session.GetPositionStep | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:455–455](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L455-L455) | session.GetPositionStep | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:456–456](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L456-L456) | session.GetPositionStep | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 217 | ExecuteOrThrow | resolved | void Drilling.Common.Interface.CPicoMotorCommandSession.ExecuteOrThrow(System.Func<CmdLib8742, bool>, string) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:385 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 211 | local-declaration | 지역 변수를 선언합니다: var position = 0; |
| 211 | variable-initializer | 변수의 초기값을 지정합니다: position = 0 |
| 217 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteOrThrow(MatchesCmdlib8742, "GetPosition") |
| 218 | return | 호출자에게 값 또는 제어를 반환합니다: return position; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `MatchesCmdlib8742` · L212–215

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:212–215](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L212-L215)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool MatchesCmdlib8742(CmdLib8742) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:4017:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | CmdLib8742 | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 214 | command.GetPosition | unresolved | None |
| 214 | ClampMotorNo | resolved | int Drilling.Common.Interface.CPicoMotorCommandSession.ClampMotorNo(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:393 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.GetPosition(_deviceKey, ClampMotorNo(motorNo), ref position) |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClampMotorNo(motorNo) |
| 214 | return | 호출자에게 값 또는 제어를 반환합니다: return command.GetPosition(_deviceKey, ClampMotorNo(motorNo), ref position); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetVelocityStep` · L221–231

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:221–231](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L221-L231)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Interface.CPicoMotorCommandSession.GetVelocityStep(int) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:4017:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| motorNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:458–458](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L458-L458) | session.GetVelocityStep | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 229 | ExecuteOrThrow | resolved | void Drilling.Common.Interface.CPicoMotorCommandSession.ExecuteOrThrow(System.Func<CmdLib8742, bool>, string) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:385 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 223 | local-declaration | 지역 변수를 선언합니다: var velocity = 0; |
| 223 | variable-initializer | 변수의 초기값을 지정합니다: velocity = 0 |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteOrThrow(MatchesCmdlib8742, "GetVelocity") |
| 230 | return | 호출자에게 값 또는 제어를 반환합니다: return velocity; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `MatchesCmdlib8742` · L224–227

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:224–227](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L224-L227)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool MatchesCmdlib8742(CmdLib8742) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:4017:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | CmdLib8742 | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 226 | command.GetVelocity | unresolved | None |
| 226 | ClampMotorNo | resolved | int Drilling.Common.Interface.CPicoMotorCommandSession.ClampMotorNo(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:393 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.GetVelocity(_deviceKey, ClampMotorNo(motorNo), ref velocity) |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClampMotorNo(motorNo) |
| 226 | return | 호출자에게 값 또는 제어를 반환합니다: return command.GetVelocity(_deviceKey, ClampMotorNo(motorNo), ref velocity); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetAccelerationStep` · L233–243

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:233–243](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L233-L243)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Interface.CPicoMotorCommandSession.GetAccelerationStep(int) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:4017:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| motorNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:459–459](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L459-L459) | session.GetAccelerationStep | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 241 | ExecuteOrThrow | resolved | void Drilling.Common.Interface.CPicoMotorCommandSession.ExecuteOrThrow(System.Func<CmdLib8742, bool>, string) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:385 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 235 | local-declaration | 지역 변수를 선언합니다: var acceleration = 0; |
| 235 | variable-initializer | 변수의 초기값을 지정합니다: acceleration = 0 |
| 241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteOrThrow(MatchesCmdlib8742, "GetAcceleration") |
| 242 | return | 호출자에게 값 또는 제어를 반환합니다: return acceleration; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `MatchesCmdlib8742` · L236–239

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:236–239](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L236-L239)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool MatchesCmdlib8742(CmdLib8742) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:4017:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | CmdLib8742 | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 238 | command.GetAcceleration | unresolved | None |
| 238 | ClampMotorNo | resolved | int Drilling.Common.Interface.CPicoMotorCommandSession.ClampMotorNo(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:393 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.GetAcceleration(_deviceKey, ClampMotorNo(motorNo), ref acceleration) |
| 238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClampMotorNo(motorNo) |
| 238 | return | 호출자에게 값 또는 제어를 반환합니다: return command.GetAcceleration(_deviceKey, ClampMotorNo(motorNo), ref acceleration); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetMotionDone` · L245–255

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:245–255](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L245-L255)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CPicoMotorCommandSession.GetMotionDone(int) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:4017:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| motorNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:460–460](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L460-L460) | session.GetMotionDone | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 253 | ExecuteOrThrow | resolved | void Drilling.Common.Interface.CPicoMotorCommandSession.ExecuteOrThrow(System.Func<CmdLib8742, bool>, string) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:385 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 247 | local-declaration | 지역 변수를 선언합니다: var isDone = false; |
| 247 | variable-initializer | 변수의 초기값을 지정합니다: isDone = false |
| 253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteOrThrow(MatchesCmdlib8742, "GetMotionDone") |
| 254 | return | 호출자에게 값 또는 제어를 반환합니다: return isDone; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `MatchesCmdlib8742` · L248–251

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:248–251](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L248-L251)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool MatchesCmdlib8742(CmdLib8742) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:4017:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | CmdLib8742 | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 250 | command.GetMotionDone | unresolved | None |
| 250 | ClampMotorNo | resolved | int Drilling.Common.Interface.CPicoMotorCommandSession.ClampMotorNo(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:393 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.GetMotionDone(_deviceKey, ClampMotorNo(motorNo), ref isDone) |
| 250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClampMotorNo(motorNo) |
| 250 | return | 호출자에게 값 또는 제어를 반환합니다: return command.GetMotionDone(_deviceKey, ClampMotorNo(motorNo), ref isDone); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetErrorCode` · L257–267

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:257–267](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L257-L267)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Interface.CPicoMotorCommandSession.GetErrorCode() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:4017:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:448–448](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L448-L448) | session.GetErrorCode | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 265 | ExecuteOrThrow | resolved | void Drilling.Common.Interface.CPicoMotorCommandSession.ExecuteOrThrow(System.Func<CmdLib8742, bool>, string) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:385 |
| 266 | int.TryParse | resolved | bool int.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out int) |
| 266 | CPicoMotor.NormalizeResponse | resolved | string Drilling.Common.Interface.CPicoMotor.NormalizeResponse(string) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:51 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 259 | local-declaration | 지역 변수를 선언합니다: var error = string.Empty; |
| 259 | variable-initializer | 변수의 초기값을 지정합니다: error = string.Empty |
| 265 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteOrThrow(MatchesCmdlib8742, "GetErrorNum") |
| 266 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(CPicoMotor.NormalizeResponse(error), NumberStyles.Integer, CultureInfo.InvariantCulture, out var errorCode) |
| 266 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CPicoMotor.NormalizeResponse(error) |
| 266 | conditional-expression | 조건에 따라 결과식을 선택합니다: int.TryParse(CPicoMotor.NormalizeResponse(error), NumberStyles.Integer, CultureInfo.InvariantCulture, out var errorCode) ? errorCode : (int)EN_PICO_MOTOR_ERROR.InvalidResponse |
| 266 | return | 호출자에게 값 또는 제어를 반환합니다: return int.TryParse(CPicoMotor.NormalizeResponse(error), NumberStyles.Integer, CultureInfo.InvariantCulture, out var errorCode) ? errorCode : (int)EN_PICO_MOTOR_ERROR.InvalidResponse; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `MatchesCmdlib8742` · L260–263

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:260–263](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L260-L263)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool MatchesCmdlib8742(CmdLib8742) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:4017:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | CmdLib8742 | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 262 | command.GetErrorNum | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 262 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.GetErrorNum(_deviceKey, ref error) |
| 262 | return | 호출자에게 값 또는 제어를 반환합니다: return command.GetErrorNum(_deviceKey, ref error); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetHomePositionStep` · L269–279

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:269–279](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L269-L279)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.Common.Interface.CPicoMotorCommandSession.GetHomePositionStep(int) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:4017:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| motorNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:323–323](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L323-L323) | GetHomePositionStep | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:457–457](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L457-L457) | session.GetHomePositionStep | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 277 | ExecuteOrThrow | resolved | void Drilling.Common.Interface.CPicoMotorCommandSession.ExecuteOrThrow(System.Func<CmdLib8742, bool>, string) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:385 |
| 278 | long.TryParse | resolved | bool long.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out long) |
| 278 | CPicoMotor.NormalizeResponse | resolved | string Drilling.Common.Interface.CPicoMotor.NormalizeResponse(string) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:51 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 271 | local-declaration | 지역 변수를 선언합니다: var home = string.Empty; |
| 271 | variable-initializer | 변수의 초기값을 지정합니다: home = string.Empty |
| 277 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteOrThrow(MatchesCmdlib8742, "GetHomePosition") |
| 278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: long.TryParse(CPicoMotor.NormalizeResponse(home), NumberStyles.Integer, CultureInfo.InvariantCulture, out var homeStep) |
| 278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CPicoMotor.NormalizeResponse(home) |
| 278 | conditional-expression | 조건에 따라 결과식을 선택합니다: long.TryParse(CPicoMotor.NormalizeResponse(home), NumberStyles.Integer, CultureInfo.InvariantCulture, out var homeStep) ? homeStep : 0L |
| 278 | return | 호출자에게 값 또는 제어를 반환합니다: return long.TryParse(CPicoMotor.NormalizeResponse(home), NumberStyles.Integer, CultureInfo.InvariantCulture, out var homeStep) ? homeStep : 0L; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `MatchesCmdlib8742` · L272–275

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:272–275](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L272-L275)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool MatchesCmdlib8742(CmdLib8742) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:4017:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | CmdLib8742 | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 274 | command.Query | unresolved | None |
| 274 | ClampMotorNo | resolved | int Drilling.Common.Interface.CPicoMotorCommandSession.ClampMotorNo(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:393 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 274 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.Query(_deviceKey, $"{ClampMotorNo(motorNo)}DH?", ref home) |
| 274 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClampMotorNo(motorNo) |
| 274 | return | 호출자에게 값 또는 제어를 반환합니다: return command.Query(_deviceKey, $"{ClampMotorNo(motorNo)}DH?", ref home); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetVelocity` · L281–289

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:281–289](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L281-L289)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CPicoMotorCommandSession.SetVelocity(int, int) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:4017:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| motorNo | int | None | False /  |
| velocityStep | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:828–828](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L828-L828) | live.SetVelocity | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 288 | ExecuteOrThrow | resolved | void Drilling.Common.Interface.CPicoMotorCommandSession.ExecuteOrThrow(System.Func<CmdLib8742, bool>, string) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:385 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 288 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteOrThrow(MatchesCmdlib8742, "SetVelocity") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `MatchesCmdlib8742` · L283–286

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:283–286](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L283-L286)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool MatchesCmdlib8742(CmdLib8742) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:4017:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | CmdLib8742 | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 285 | command.SetVelocity | unresolved | None |
| 285 | ClampMotorNo | resolved | int Drilling.Common.Interface.CPicoMotorCommandSession.ClampMotorNo(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:393 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 285 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.SetVelocity(_deviceKey, ClampMotorNo(motorNo), velocityStep) |
| 285 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClampMotorNo(motorNo) |
| 285 | return | 호출자에게 값 또는 제어를 반환합니다: return command.SetVelocity(_deviceKey, ClampMotorNo(motorNo), velocityStep); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetAcceleration` · L291–299

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:291–299](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L291-L299)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CPicoMotorCommandSession.SetAcceleration(int, int) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:4017:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| motorNo | int | None | False /  |
| accelerationStep | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:831–831](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L831-L831) | live.SetAcceleration | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 298 | ExecuteOrThrow | resolved | void Drilling.Common.Interface.CPicoMotorCommandSession.ExecuteOrThrow(System.Func<CmdLib8742, bool>, string) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:385 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteOrThrow(MatchesCmdlib8742, "SetAcceleration") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `MatchesCmdlib8742` · L293–296

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:293–296](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L293-L296)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool MatchesCmdlib8742(CmdLib8742) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:4017:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | CmdLib8742 | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 295 | command.SetAcceleration | unresolved | None |
| 295 | ClampMotorNo | resolved | int Drilling.Common.Interface.CPicoMotorCommandSession.ClampMotorNo(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:393 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.SetAcceleration(_deviceKey, ClampMotorNo(motorNo), accelerationStep) |
| 295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClampMotorNo(motorNo) |
| 295 | return | 호출자에게 값 또는 제어를 반환합니다: return command.SetAcceleration(_deviceKey, ClampMotorNo(motorNo), accelerationStep); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `StopMotion` · L301–309

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:301–309](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L301-L309)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CPicoMotorCommandSession.StopMotion(int) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:4017:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| motorNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:834–834](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L834-L834) | live.StopMotion | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 308 | ExecuteOrThrow | resolved | void Drilling.Common.Interface.CPicoMotorCommandSession.ExecuteOrThrow(System.Func<CmdLib8742, bool>, string) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:385 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteOrThrow(MatchesCmdlib8742, "StopMotion") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `MatchesCmdlib8742` · L303–306

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:303–306](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L303-L306)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool MatchesCmdlib8742(CmdLib8742) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:4017:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | CmdLib8742 | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 305 | command.StopMotion | unresolved | None |
| 305 | ClampMotorNo | resolved | int Drilling.Common.Interface.CPicoMotorCommandSession.ClampMotorNo(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:393 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.StopMotion(_deviceKey, ClampMotorNo(motorNo)) |
| 305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClampMotorNo(motorNo) |
| 305 | return | 호출자에게 값 또는 제어를 반환합니다: return command.StopMotion(_deviceKey, ClampMotorNo(motorNo)); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AbortMotion` · L311–319

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:311–319](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L311-L319)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CPicoMotorCommandSession.AbortMotion() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:4017:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:837–837](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L837-L837) | live.AbortMotion | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 318 | ExecuteOrThrow | resolved | void Drilling.Common.Interface.CPicoMotorCommandSession.ExecuteOrThrow(System.Func<CmdLib8742, bool>, string) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:385 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 318 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteOrThrow(MatchesCmdlib8742, "AbortMotion") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `MatchesCmdlib8742` · L313–316

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:313–316](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L313-L316)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool MatchesCmdlib8742(CmdLib8742) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:4017:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | CmdLib8742 | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 315 | command.AbortMotion | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 315 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.AbortMotion(_deviceKey) |
| 315 | return | 호출자에게 값 또는 제어를 반환합니다: return command.AbortMotion(_deviceKey); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `MoveHome` · L321–325

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:321–325](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L321-L325)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CPicoMotorCommandSession.MoveHome(int) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:4017:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| motorNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:841–841](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L841-L841) | live.MoveHome | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 323 | GetHomePositionStep | resolved | long Drilling.Common.Interface.CPicoMotorCommandSession.GetHomePositionStep(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:269 |
| 324 | AbsoluteMove | resolved | void Drilling.Common.Interface.CPicoMotorCommandSession.AbsoluteMove(int, long) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:357 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 323 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetHomePositionStep(motorNo) |
| 323 | local-declaration | 지역 변수를 선언합니다: var homeStep = GetHomePositionStep(motorNo); |
| 323 | variable-initializer | 변수의 초기값을 지정합니다: homeStep = GetHomePositionStep(motorNo) |
| 324 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AbsoluteMove(motorNo, homeStep) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `JogNegative` · L327–335

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:327–335](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L327-L335)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CPicoMotorCommandSession.JogNegative(int) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:4017:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| motorNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:844–844](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L844-L844) | live.JogNegative | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 334 | ExecuteOrThrow | resolved | void Drilling.Common.Interface.CPicoMotorCommandSession.ExecuteOrThrow(System.Func<CmdLib8742, bool>, string) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:385 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteOrThrow(MatchesCmdlib8742, "JogNegative") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `MatchesCmdlib8742` · L329–332

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:329–332](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L329-L332)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool MatchesCmdlib8742(CmdLib8742) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:4017:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | CmdLib8742 | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 331 | command.JogNegative | unresolved | None |
| 331 | ClampMotorNo | resolved | int Drilling.Common.Interface.CPicoMotorCommandSession.ClampMotorNo(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:393 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 331 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.JogNegative(_deviceKey, ClampMotorNo(motorNo)) |
| 331 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClampMotorNo(motorNo) |
| 331 | return | 호출자에게 값 또는 제어를 반환합니다: return command.JogNegative(_deviceKey, ClampMotorNo(motorNo)); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `JogPositive` · L337–345

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:337–345](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L337-L345)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CPicoMotorCommandSession.JogPositive(int) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:4017:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| motorNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:847–847](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L847-L847) | live.JogPositive | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 344 | ExecuteOrThrow | resolved | void Drilling.Common.Interface.CPicoMotorCommandSession.ExecuteOrThrow(System.Func<CmdLib8742, bool>, string) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:385 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteOrThrow(MatchesCmdlib8742, "JogPositive") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `MatchesCmdlib8742` · L339–342

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:339–342](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L339-L342)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool MatchesCmdlib8742(CmdLib8742) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:4017:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | CmdLib8742 | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 341 | command.JogPositive | unresolved | None |
| 341 | ClampMotorNo | resolved | int Drilling.Common.Interface.CPicoMotorCommandSession.ClampMotorNo(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:393 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 341 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.JogPositive(_deviceKey, ClampMotorNo(motorNo)) |
| 341 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClampMotorNo(motorNo) |
| 341 | return | 호출자에게 값 또는 제어를 반환합니다: return command.JogPositive(_deviceKey, ClampMotorNo(motorNo)); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RelativeMove` · L347–355

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:347–355](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L347-L355)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CPicoMotorCommandSession.RelativeMove(int, long) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:4017:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| motorNo | int | None | False /  |
| step | long | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:603–603](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L603-L603) | session.RelativeMove | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:850–850](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L850-L850) | live.RelativeMove | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:853–853](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L853-L853) | live.RelativeMove | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 354 | ExecuteOrThrow | resolved | void Drilling.Common.Interface.CPicoMotorCommandSession.ExecuteOrThrow(System.Func<CmdLib8742, bool>, string) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:385 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteOrThrow(MatchesCmdlib8742, "RelativeMove") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `MatchesCmdlib8742` · L349–352

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:349–352](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L349-L352)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool MatchesCmdlib8742(CmdLib8742) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:4017:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | CmdLib8742 | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 351 | command.RelativeMove | unresolved | None |
| 351 | ClampMotorNo | resolved | int Drilling.Common.Interface.CPicoMotorCommandSession.ClampMotorNo(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:393 |
| 351 | ToInt32Step | resolved | int Drilling.Common.Interface.CPicoMotorCommandSession.ToInt32Step(long) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:398 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 351 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.RelativeMove(_deviceKey, ClampMotorNo(motorNo), ToInt32Step(step)) |
| 351 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClampMotorNo(motorNo) |
| 351 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToInt32Step(step) |
| 351 | return | 호출자에게 값 또는 제어를 반환합니다: return command.RelativeMove(_deviceKey, ClampMotorNo(motorNo), ToInt32Step(step)); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AbsoluteMove` · L357–365

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:357–365](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L357-L365)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CPicoMotorCommandSession.AbsoluteMove(int, long) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:4017:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| motorNo | int | None | False /  |
| step | long | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:324–324](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L324-L324) | AbsoluteMove | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:856–856](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L856-L856) | live.AbsoluteMove | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 364 | ExecuteOrThrow | resolved | void Drilling.Common.Interface.CPicoMotorCommandSession.ExecuteOrThrow(System.Func<CmdLib8742, bool>, string) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:385 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 364 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteOrThrow(MatchesCmdlib8742, "AbsoluteMove") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `MatchesCmdlib8742` · L359–362

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:359–362](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L359-L362)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool MatchesCmdlib8742(CmdLib8742) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:4017:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | CmdLib8742 | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 361 | command.AbsoluteMove | unresolved | None |
| 361 | ClampMotorNo | resolved | int Drilling.Common.Interface.CPicoMotorCommandSession.ClampMotorNo(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:393 |
| 361 | ToInt32Step | resolved | int Drilling.Common.Interface.CPicoMotorCommandSession.ToInt32Step(long) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:398 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 361 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.AbsoluteMove(_deviceKey, ClampMotorNo(motorNo), ToInt32Step(step)) |
| 361 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClampMotorNo(motorNo) |
| 361 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToInt32Step(step) |
| 361 | return | 호출자에게 값 또는 제어를 반환합니다: return command.AbsoluteMove(_deviceKey, ClampMotorNo(motorNo), ToInt32Step(step)); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Dispose` · L367–370

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:367–370](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L367-L370)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CPicoMotorCommandSession.Dispose() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:4017:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:776–776](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L776-L776) | session.Dispose | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:790–790](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L790-L790) | session.Dispose | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 369 | Disconnect | resolved | void Drilling.Common.Interface.CPicoMotorCommandSession.Disconnect() · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:177 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 369 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Disconnect() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Execute` · L372–383

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:372–383](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L372-L383)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CPicoMotorCommandSession.Execute(System.Func<CmdLib8742, bool>) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:4017:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| action | System.Func<CmdLib8742, bool> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:206–206](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L206-L206) | Execute | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:387–387](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L387-L387) | Execute | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 376 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 381 | action | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 374 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_syncRoot) |
| 376 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(_deviceKey) |
| 376 | if | 조건에 따라 분기합니다: if (_cmdLib is null &#124;&#124; string.IsNullOrWhiteSpace(_deviceKey)) |
| 378 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 381 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: action(_cmdLib) |
| 381 | return | 호출자에게 값 또는 제어를 반환합니다: return action(_cmdLib); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Execute"]
 N0["L374 lock"]
 M -->|포함| N0
 N1["L376 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteOrThrow` · L385–391

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:385–391](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L385-L391)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CPicoMotorCommandSession.ExecuteOrThrow(System.Func<CmdLib8742, bool>, string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:4017:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| action | System.Func<CmdLib8742, bool> | None | False /  |
| commandName | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:217–217](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L217-L217) | ExecuteOrThrow | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:229–229](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L229-L229) | ExecuteOrThrow | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:241–241](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L241-L241) | ExecuteOrThrow | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:253–253](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L253-L253) | ExecuteOrThrow | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:265–265](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L265-L265) | ExecuteOrThrow | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:277–277](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L277-L277) | ExecuteOrThrow | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:288–288](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L288-L288) | ExecuteOrThrow | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:298–298](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L298-L298) | ExecuteOrThrow | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:308–308](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L308-L308) | ExecuteOrThrow | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:318–318](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L318-L318) | ExecuteOrThrow | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:334–334](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L334-L334) | ExecuteOrThrow | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:344–344](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L344-L344) | ExecuteOrThrow | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:354–354](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L354-L354) | ExecuteOrThrow | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:364–364](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L364-L364) | ExecuteOrThrow | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 387 | Execute | resolved | bool Drilling.Common.Interface.CPicoMotorCommandSession.Execute(System.Func<CmdLib8742, bool>) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:372 |
| 389 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 387 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Execute(action) |
| 387 | if | 조건에 따라 분기합니다: if (!Execute(action)) |
| 389 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"PicoMotor CmdLib command failed. Command={commandName}") |
| 389 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"PicoMotor CmdLib command failed. Command={commandName}"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteOrThrow"]
 N0["L387 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ClampMotorNo` · L393–396

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:393–396](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L393-L396)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Interface.CPicoMotorCommandSession.ClampMotorNo(int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:4017:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| motorNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:214–214](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L214-L214) | ClampMotorNo | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:226–226](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L226-L226) | ClampMotorNo | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:238–238](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L238-L238) | ClampMotorNo | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:250–250](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L250-L250) | ClampMotorNo | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:274–274](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L274-L274) | ClampMotorNo | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:285–285](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L285-L285) | ClampMotorNo | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:295–295](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L295-L295) | ClampMotorNo | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:305–305](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L305-L305) | ClampMotorNo | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:331–331](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L331-L331) | ClampMotorNo | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:341–341](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L341-L341) | ClampMotorNo | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:351–351](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L351-L351) | ClampMotorNo | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:361–361](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L361-L361) | ClampMotorNo | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 395 | Math.Clamp | resolved | int System.Math.Clamp(int, int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 395 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(motorNo, 1, 4) |
| 395 | return | 호출자에게 값 또는 제어를 반환합니다: return Math.Clamp(motorNo, 1, 4); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ToInt32Step` · L398–406

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:398–406](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L398-L406)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Interface.CPicoMotorCommandSession.ToInt32Step(long) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:4017:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| step | long | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:351–351](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L351-L351) | ToInt32Step | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:361–361](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L361-L361) | ToInt32Step | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 400 | return | 호출자에게 값 또는 제어를 반환합니다: return step switch { > int.MaxValue => int.MaxValue, < int.MinValue => int.MinValue, _ => (int)step }; |
| 400 | switch-expression | 값별 결과식을 선택합니다: step switch { > int.MaxValue => int.MaxValue, < int.MinValue => int.MinValue, _ => (int)step } |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ToInt32Step"]
 N0["L400 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_syncRoot` · L411–411

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:411–411](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L411-L411)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | object Drilling.Common.Interface.CPicoMotorService._syncRoot |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | object |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:12615:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 411 | new | resolved | object.Object() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 411 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 411 | variable-initializer | 변수의 초기값을 지정합니다: _syncRoot = new() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sessions` · L412–412

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:412–412](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L412-L412)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<int, Drilling.Common.Interface.CPicoMotorCommandSession> Drilling.Common.Interface.CPicoMotorService._sessions |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.Dictionary<int, Drilling.Common.Interface.CPicoMotorCommandSession> |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:12615:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 412 | variable-initializer | 변수의 초기값을 지정합니다: _sessions = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_statuses` · L413–413

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:413–413](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L413-L413)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<int, Drilling.Common.Interface.ST_PICO_MOTOR_STATUS> Drilling.Common.Interface.CPicoMotorService._statuses |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.Dictionary<int, Drilling.Common.Interface.ST_PICO_MOTOR_STATUS> |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:12615:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 413 | variable-initializer | 변수의 초기값을 지정합니다: _statuses = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_allMoveTokens` · L414–414

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:414–414](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L414-L414)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<int, System.Threading.CancellationTokenSource> Drilling.Common.Interface.CPicoMotorService._allMoveTokens |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.Dictionary<int, System.Threading.CancellationTokenSource> |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:12615:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 414 | variable-initializer | 변수의 초기값을 지정합니다: _allMoveTokens = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_motionTokens` · L415–415

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:415–415](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L415-L415)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<int, System.Threading.CancellationTokenSource> Drilling.Common.Interface.CPicoMotorService._motionTokens |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.Dictionary<int, System.Threading.CancellationTokenSource> |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:12615:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 415 | variable-initializer | 변수의 초기값을 지정합니다: _motionTokens = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `SimulationIntervalMs` · L416–416

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:416–416](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L416-L416)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Interface.CPicoMotorService.SimulationIntervalMs |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:12615:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 416 | variable-initializer | 변수의 초기값을 지정합니다: SimulationIntervalMs = 100 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetStatus` · L417–423

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:417–423](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L417-L423)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS Drilling.Common.Interface.CPicoMotorService.GetStatus(int) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:12615:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| number | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CInterfaceManager.cs:1599–1599](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/CInterfaceManager.cs#L1599-L1599) | _picoMotorService.GetStatus | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:430–430](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L430-L430) | GetStatus | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:443–443](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L443-L443) | GetStatus | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:537–537](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L537-L537) | GetStatus | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:565–565](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L565-L565) | GetStatus | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:612–612](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L612-L612) | GetStatus | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:619–619](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L619-L619) | GetStatus | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:624–624](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L624-L624) | GetStatus | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:667–667](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L667-L667) | GetStatus | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:692–692](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L692-L692) | GetStatus | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:707–707](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L707-L707) | GetStatus | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:810–810](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L810-L810) | GetStatus | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:818–818](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L818-L818) | GetStatus | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:860–860](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L860-L860) | GetStatus | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:874–874](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L874-L874) | GetStatus | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:922–922](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L922-L922) | GetStatus | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:940–940](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L940-L940) | GetStatus | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:957–957](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L957-L957) | GetStatus | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 421 | _statuses.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<int, Drilling.Common.Interface.ST_PICO_MOTOR_STATUS>.TryGetValue(int, out Drilling.Common.Interface.ST_PICO_MOTOR_STATUS) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 419 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_syncRoot) |
| 421 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _statuses.TryGetValue(number, out var status) |
| 421 | conditional-expression | 조건에 따라 결과식을 선택합니다: _statuses.TryGetValue(number, out var status) ? status : ST_PICO_MOTOR_STATUS.Empty |
| 421 | return | 호출자에게 값 또는 제어를 반환합니다: return _statuses.TryGetValue(number, out var status) ? status : ST_PICO_MOTOR_STATUS.Empty; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetStatus"]
 N0["L419 lock"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Refresh` · L425–471

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:425–471](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L425-L471)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.Common.Interface.ST_PICO_MOTOR_STATUS> Drilling.Common.Interface.CPicoMotorService.Refresh(int, bool, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.Common.Interface.ST_PICO_MOTOR_STATUS> |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:12615:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| number | int | None | False /  |
| simulation | bool | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CInterfaceManager.cs:1595–1595](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/CInterfaceManager.cs#L1595-L1595) | _picoMotorService.Refresh | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:523–523](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L523-L523) | Refresh | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:609–609](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L609-L609) | Refresh | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 427 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 430 | GetStatus | resolved | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS Drilling.Common.Interface.CPicoMotorService.GetStatus(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:417 |
| 470 | Task.Run | resolved | System.Threading.Tasks.Task<Drilling.Common.Interface.ST_PICO_MOTOR_STATUS> System.Threading.Tasks.Task.Run<Drilling.Common.Interface.ST_PICO_MOTOR_STATUS>(System.Func<Drilling.Common.Interface.ST_PICO_MOTOR_STATUS>, System.Threading.CancellationToken) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 427 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 428 | if | 조건에 따라 분기합니다: if (simulation) |
| 430 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetStatus(number) |
| 430 | return | 호출자에게 값 또는 제어를 반환합니다: return GetStatus(number)with { CommOk = true, UpdatedAt = DateTimeOffset.Now }; |
| 432 | assignment | 값을 대상에 대입합니다: CommOk = true |
| 433 | assignment | 값을 대상에 대입합니다: UpdatedAt = DateTimeOffset.Now |
| 470 | await | 비동기 완료를 기다립니다: await Task.Run(SelectStatus, cancellationToken) |
| 470 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(SelectStatus, cancellationToken) |
| 470 | return | 호출자에게 값 또는 제어를 반환합니다: return await Task.Run(SelectStatus, cancellationToken); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Refresh"]
 N0["L428 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectStatus` · L437–468

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:437–468](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L437-L468)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS SelectStatus() |
| 접근/수식자 | Private /  |
| 반환/값 타입 | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:12615:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 439 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 442 | _sessions.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<int, Drilling.Common.Interface.CPicoMotorCommandSession>.TryGetValue(int, out Drilling.Common.Interface.CPicoMotorCommandSession) |
| 443 | GetStatus | resolved | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS Drilling.Common.Interface.CPicoMotorService.GetStatus(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:417 |
| 446 | Math.Clamp | resolved | int System.Math.Clamp(int, int, int) |
| 447 | session.GetIdentification | resolved | string Drilling.Common.Interface.CPicoMotorCommandSession.GetIdentification() · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:198 |
| 448 | session.GetErrorCode | resolved | int Drilling.Common.Interface.CPicoMotorCommandSession.GetErrorCode() · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:257 |
| 452 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 453 | CPicoMotor.StepToMillimeter | resolved | double Drilling.Common.Interface.CPicoMotor.StepToMillimeter(long) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:36 |
| 453 | session.GetPositionStep | resolved | int Drilling.Common.Interface.CPicoMotorCommandSession.GetPositionStep(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:209 |
| 454 | CPicoMotor.StepToMillimeter | resolved | double Drilling.Common.Interface.CPicoMotor.StepToMillimeter(long) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:36 |
| 454 | session.GetPositionStep | resolved | int Drilling.Common.Interface.CPicoMotorCommandSession.GetPositionStep(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:209 |
| 455 | CPicoMotor.StepToMillimeter | resolved | double Drilling.Common.Interface.CPicoMotor.StepToMillimeter(long) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:36 |
| 455 | session.GetPositionStep | resolved | int Drilling.Common.Interface.CPicoMotorCommandSession.GetPositionStep(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:209 |
| 456 | CPicoMotor.StepToMillimeter | resolved | double Drilling.Common.Interface.CPicoMotor.StepToMillimeter(long) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:36 |
| 456 | session.GetPositionStep | resolved | int Drilling.Common.Interface.CPicoMotorCommandSession.GetPositionStep(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:209 |
| 457 | session.GetHomePositionStep | resolved | long Drilling.Common.Interface.CPicoMotorCommandSession.GetHomePositionStep(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:269 |
| 458 | CPicoMotor.StepToMillimeter | resolved | double Drilling.Common.Interface.CPicoMotor.StepToMillimeter(long) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:36 |
| 458 | session.GetVelocityStep | resolved | int Drilling.Common.Interface.CPicoMotorCommandSession.GetVelocityStep(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:221 |
| 459 | CPicoMotor.StepToMillimeter | resolved | double Drilling.Common.Interface.CPicoMotor.StepToMillimeter(long) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:36 |
| 459 | session.GetAccelerationStep | resolved | int Drilling.Common.Interface.CPicoMotorCommandSession.GetAccelerationStep(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:233 |
| 460 | session.GetMotionDone | resolved | bool Drilling.Common.Interface.CPicoMotorCommandSession.GetMotionDone(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:245 |
| 463 | CPicoMotor.ToError | resolved | Drilling.Common.Interface.EN_PICO_MOTOR_ERROR Drilling.Common.Interface.CPicoMotor.ToError(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:56 |
| 466 | SetStatus | resolved | void Drilling.Common.Interface.CPicoMotorService.SetStatus(int, Drilling.Common.Interface.ST_PICO_MOTOR_STATUS) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:988 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 439 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 440 | local-declaration | 지역 변수를 선언합니다: CPicoMotorCommandSession? session; |
| 441 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_syncRoot) |
| 442 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _sessions.TryGetValue(number, out session) |
| 443 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetStatus(number) |
| 443 | local-declaration | 지역 변수를 선언합니다: var before = GetStatus(number); |
| 443 | variable-initializer | 변수의 초기값을 지정합니다: before = GetStatus(number) |
| 444 | if | 조건에 따라 분기합니다: if (session is not { IsConnected: true }) |
| 445 | assignment | 값을 대상에 대입합니다: IsConnected = false |
| 445 | assignment | 값을 대상에 대입합니다: CommOk = false |
| 445 | assignment | 값을 대상에 대입합니다: MotionState = "OFFLINE" |
| 445 | assignment | 값을 대상에 대입합니다: LastError = EN_PICO_MOTOR_ERROR.Offline |
| 445 | return | 호출자에게 값 또는 제어를 반환합니다: return before with { IsConnected = false, CommOk = false, MotionState = "OFFLINE", LastError = EN_PICO_MOTOR_ERROR.Offline }; |
| 446 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(before.SelectedMotorNo, 1, 4) |
| 446 | local-declaration | 지역 변수를 선언합니다: var motorNo = Math.Clamp(before.SelectedMotorNo, 1, 4); |
| 446 | variable-initializer | 변수의 초기값을 지정합니다: motorNo = Math.Clamp(before.SelectedMotorNo, 1, 4) |
| 447 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.GetIdentification() |
| 447 | local-declaration | 지역 변수를 선언합니다: var identification = session.GetIdentification(); |
| 447 | variable-initializer | 변수의 초기값을 지정합니다: identification = session.GetIdentification() |
| 448 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.GetErrorCode() |
| 448 | local-declaration | 지역 변수를 선언합니다: var errorCode = session.GetErrorCode(); |
| 448 | variable-initializer | 변수의 초기값을 지정합니다: errorCode = session.GetErrorCode() |
| 449 | local-declaration | 지역 변수를 선언합니다: var status = before with { IsConnected = true, Controller = string.IsNullOrWhiteSpace(identification) ? "8742" : identification, Motor1Position = CPicoMotor.StepToMillimeter(session.GetPositionStep(1)), Motor2Position = CPicoMotor |
| 449 | variable-initializer | 변수의 초기값을 지정합니다: status = before with { IsConnected = true, Controller = string.IsNullOrWhiteSpace(identification) ? "8742" : identification, Motor1Position = CPicoMotor.StepToMillimeter(session.GetPositionStep(1)), Motor2Position = CPicoMotor.Ste |
| 451 | assignment | 값을 대상에 대입합니다: IsConnected = true |
| 452 | assignment | 값을 대상에 대입합니다: Controller = string.IsNullOrWhiteSpace(identification) ? "8742" : identification |
| 452 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(identification) |
| 452 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(identification) ? "8742" : identification |
| 453 | assignment | 값을 대상에 대입합니다: Motor1Position = CPicoMotor.StepToMillimeter(session.GetPositionStep(1)) |
| 453 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CPicoMotor.StepToMillimeter(session.GetPositionStep(1)) |
| 453 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.GetPositionStep(1) |
| 454 | assignment | 값을 대상에 대입합니다: Motor2Position = CPicoMotor.StepToMillimeter(session.GetPositionStep(2)) |
| 454 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CPicoMotor.StepToMillimeter(session.GetPositionStep(2)) |
| 454 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.GetPositionStep(2) |
| 455 | assignment | 값을 대상에 대입합니다: Motor3Position = CPicoMotor.StepToMillimeter(session.GetPositionStep(3)) |
| 455 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CPicoMotor.StepToMillimeter(session.GetPositionStep(3)) |
| 455 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.GetPositionStep(3) |
| 456 | assignment | 값을 대상에 대입합니다: Motor4Position = CPicoMotor.StepToMillimeter(session.GetPositionStep(4)) |
| 456 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CPicoMotor.StepToMillimeter(session.GetPositionStep(4)) |
| 456 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.GetPositionStep(4) |
| 457 | assignment | 값을 대상에 대입합니다: HomePosition = session.GetHomePositionStep(motorNo) |
| 457 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.GetHomePositionStep(motorNo) |
| 458 | assignment | 값을 대상에 대입합니다: CurrentVelocity = CPicoMotor.StepToMillimeter(session.GetVelocityStep(motorNo)) |
| 458 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CPicoMotor.StepToMillimeter(session.GetVelocityStep(motorNo)) |
| 458 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.GetVelocityStep(motorNo) |
| 459 | assignment | 값을 대상에 대입합니다: CurrentAcceleration = CPicoMotor.StepToMillimeter(session.GetAccelerationStep(motorNo)) |
| 459 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CPicoMotor.StepToMillimeter(session.GetAccelerationStep(motorNo)) |
| 459 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.GetAccelerationStep(motorNo) |
| 460 | assignment | 값을 대상에 대입합니다: MotionState = session.GetMotionDone(motorNo) ? "IDLE" : "MOVING" |
| 460 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.GetMotionDone(motorNo) |
| 460 | conditional-expression | 조건에 따라 결과식을 선택합니다: session.GetMotionDone(motorNo) ? "IDLE" : "MOVING" |
| 461 | assignment | 값을 대상에 대입합니다: ErrorCode = errorCode |
| 462 | assignment | 값을 대상에 대입합니다: CommOk = true |
| 463 | assignment | 값을 대상에 대입합니다: LastError = CPicoMotor.ToError(errorCode) |
| 463 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CPicoMotor.ToError(errorCode) |
| 464 | assignment | 값을 대상에 대입합니다: UpdatedAt = DateTimeOffset.Now |
| 466 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetStatus(number, status) |
| 467 | return | 호출자에게 값 또는 제어를 반환합니다: return status; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SelectStatus"]
 N0["L441 lock"]
 M -->|포함| N0
 N1["L444 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Execute` · L473–540

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:473–540](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L473-L540)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT> Drilling.Common.Interface.CPicoMotorService.Execute(int, bool, Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND, int, double, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT> |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:12615:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| number | int | None | False /  |
| simulation | bool | None | False /  |
| command | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND | None | False /  |
| motorNo | int | None | False /  |
| parameter | double | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CInterfaceManager.cs:1647–1647](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/CInterfaceManager.cs#L1647-L1647) | _picoMotorService.Execute | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 475 | Math.Clamp | resolved | int System.Math.Clamp(int, int, int) |
| 485 | CPicoMotor.MillimeterToStep | resolved | long Drilling.Common.Interface.CPicoMotor.MillimeterToStep(double) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:31 |
| 488 | new ST_DEVICE_COMMAND_RESULT | resolved | Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT.ST_DEVICE_COMMAND_RESULT(bool, string) · Drilling.Common/Interface/CInterfaceManager.cs:3044 |
| 494 | CancelAllMove | resolved | void Drilling.Common.Interface.CPicoMotorService.CancelAllMove(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:640 |
| 495 | CancelMotion | resolved | void Drilling.Common.Interface.CPicoMotorService.CancelMotion(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:649 |
| 499 | CancelMotion | resolved | void Drilling.Common.Interface.CPicoMotorService.CancelMotion(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:649 |
| 504 | IsMoveCommand | resolved | bool Drilling.Common.Interface.CPicoMotorService.IsMoveCommand(Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:660 |
| 504 | ValidateSimulationMove | resolved | bool Drilling.Common.Interface.CPicoMotorService.ValidateSimulationMove(int, out Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:665 |
| 511 | ExecuteSimulationPositionMove | resolved | System.Threading.Tasks.Task Drilling.Common.Interface.CPicoMotorService.ExecuteSimulationPositionMove(int, Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND, int, double, System.Threading.CancellationToken) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:911 |
| 515 | ExecuteSimulation | resolved | void Drilling.Common.Interface.CPicoMotorService.ExecuteSimulation(int, Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND, int, double) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:872 |
| 518 | new ST_DEVICE_COMMAND_RESULT | resolved | Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT.ST_DEVICE_COMMAND_RESULT(bool, string) · Drilling.Common/Interface/CInterfaceManager.cs:3044 |
| 523 | Refresh | resolved | System.Threading.Tasks.Task<Drilling.Common.Interface.ST_PICO_MOTOR_STATUS> Drilling.Common.Interface.CPicoMotorService.Refresh(int, bool, System.Threading.CancellationToken) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:425 |
| 525 | new ST_DEVICE_COMMAND_RESULT | resolved | Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT.ST_DEVICE_COMMAND_RESULT(bool, string) · Drilling.Common/Interface/CInterfaceManager.cs:3044 |
| 525 | status.LastError.ToString().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 525 | status.LastError.ToString | resolved · 동적 구현 선택 가능 | string System.Enum.ToString() |
| 528 | Task.Run | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Run(System.Action, System.Threading.CancellationToken) |
| 529 | new ST_DEVICE_COMMAND_RESULT | resolved | Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT.ST_DEVICE_COMMAND_RESULT(bool, string) · Drilling.Common/Interface/CInterfaceManager.cs:3044 |
| 533 | new ST_DEVICE_COMMAND_RESULT | resolved | Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT.ST_DEVICE_COMMAND_RESULT(bool, string) · Drilling.Common/Interface/CInterfaceManager.cs:3044 |
| 537 | SetStatus | resolved | void Drilling.Common.Interface.CPicoMotorService.SetStatus(int, Drilling.Common.Interface.ST_PICO_MOTOR_STATUS) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:988 |
| 537 | GetStatus | resolved | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS Drilling.Common.Interface.CPicoMotorService.GetStatus(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:417 |
| 538 | new ST_DEVICE_COMMAND_RESULT | resolved | Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT.ST_DEVICE_COMMAND_RESULT(bool, string) · Drilling.Common/Interface/CInterfaceManager.cs:3044 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 475 | assignment | 값을 대상에 대입합니다: motorNo = Math.Clamp(motorNo, 1, 4) |
| 475 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(motorNo, 1, 4) |
| 481 | try | 예외 처리 범위입니다: try |
| 483 | if | 조건에 따라 분기합니다: if (command is EN_PICO_MOTOR_COMMAND.SetVelocity or EN_PICO_MOTOR_COMMAND.SetAcceleration) |
| 485 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CPicoMotor.MillimeterToStep(parameter) |
| 485 | local-declaration | 지역 변수를 선언합니다: var stepValue = CPicoMotor.MillimeterToStep(parameter); |
| 485 | variable-initializer | 변수의 초기값을 지정합니다: stepValue = CPicoMotor.MillimeterToStep(parameter) |
| 486 | if | 조건에 따라 분기합니다: if (parameter < 0.0 &#124;&#124; stepValue > int.MaxValue) |
| 488 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_DEVICE_COMMAND_RESULT(false, $"PICO_MOTOR {command} value is out of range.") |
| 488 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_DEVICE_COMMAND_RESULT(false, $"PICO_MOTOR {command} value is out of range."); |
| 492 | if | 조건에 따라 분기합니다: if (command == EN_PICO_MOTOR_COMMAND.AllMotorStop) |
| 494 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelAllMove(number) |
| 495 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelMotion(number) |
| 497 | else | 앞 조건이 거짓인 경로입니다: else |
| 497 | if | 조건에 따라 분기합니다: if (command == EN_PICO_MOTOR_COMMAND.StopMotion) |
| 499 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelMotion(number) |
| 502 | if | 조건에 따라 분기합니다: if (simulation) |
| 504 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsMoveCommand(command) |
| 504 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateSimulationMove(number, out var validationError) |
| 504 | if | 조건에 따라 분기합니다: if (IsMoveCommand(command) && !ValidateSimulationMove(number, out var validationError)) |
| 506 | return | 호출자에게 값 또는 제어를 반환합니다: return validationError; |
| 509 | if | 조건에 따라 분기합니다: if (command is EN_PICO_MOTOR_COMMAND.Home or EN_PICO_MOTOR_COMMAND.MoveRelativeNegative or EN_PICO_MOTOR_COMMAND.MoveRelativePositive or EN_PICO_MOTOR_COMMAND.MoveAbsolute) |
| 511 | await | 비동기 완료를 기다립니다: await ExecuteSimulationPositionMove(number, command, motorNo, parameter, cancellationToken) |
| 511 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteSimulationPositionMove(number, command, motorNo, parameter, cancellationToken) |
| 513 | else | 앞 조건이 거짓인 경로입니다: else |
| 515 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteSimulation(number, command, motorNo, parameter) |
| 518 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_DEVICE_COMMAND_RESULT(true, $"SIM:PICO_MOTOR:{command}:MOTOR={motorNo}:VALUE={parameter:0.###}") |
| 518 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_DEVICE_COMMAND_RESULT(true, $"SIM:PICO_MOTOR:{command}:MOTOR={motorNo}:VALUE={parameter:0.###}"); |
| 521 | if | 조건에 따라 분기합니다: if (command == EN_PICO_MOTOR_COMMAND.Refresh) |
| 523 | await | 비동기 완료를 기다립니다: await Refresh(number, false, cancellationToken) |
| 523 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh(number, false, cancellationToken) |
| 523 | local-declaration | 지역 변수를 선언합니다: var status = await Refresh(number, false, cancellationToken); |
| 523 | variable-initializer | 변수의 초기값을 지정합니다: status = await Refresh(number, false, cancellationToken) |
| 524 | if | 조건에 따라 분기합니다: if (!status.CommOk) |
| 525 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_DEVICE_COMMAND_RESULT(false, $"PICO_MOTOR {command}: {status.LastError.ToString().ToUpperInvariant()}") |
| 525 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: status.LastError.ToString().ToUpperInvariant() |
| 525 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: status.LastError.ToString() |
| 525 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_DEVICE_COMMAND_RESULT(false, $"PICO_MOTOR {command}: {status.LastError.ToString().ToUpperInvariant()}"); |
| 527 | else | 앞 조건이 거짓인 경로입니다: else |
| 528 | await | 비동기 완료를 기다립니다: await Task.Run(ExecuteLiveCallback, cancellationToken) |
| 528 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(ExecuteLiveCallback, cancellationToken) |
| 529 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_DEVICE_COMMAND_RESULT(true, $"PICO_MOTOR {command} OK. MOTOR={motorNo}") |
| 529 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_DEVICE_COMMAND_RESULT(true, $"PICO_MOTOR {command} OK. MOTOR={motorNo}"); |
| 531 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) |
| 533 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_DEVICE_COMMAND_RESULT(false, "PICO_MOTOR command canceled.") |
| 533 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_DEVICE_COMMAND_RESULT(false, "PICO_MOTOR command canceled."); |
| 535 | catch | 지정 예외를 처리합니다: catch (Exception ex) |
| 537 | assignment | 값을 대상에 대입합니다: CommOk = false |
| 537 | assignment | 값을 대상에 대입합니다: LastError = EN_PICO_MOTOR_ERROR.Error |
| 537 | assignment | 값을 대상에 대입합니다: UpdatedAt = DateTimeOffset.Now |
| 537 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetStatus(number, GetStatus(number)with { CommOk = false, LastError = EN_PICO_MOTOR_ERROR.Error, UpdatedAt = DateTimeOffset.Now }) |
| 537 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetStatus(number) |
| 538 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_DEVICE_COMMAND_RESULT(false, $"PICO_MOTOR {command} failed: {ex.Message}") |
| 538 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_DEVICE_COMMAND_RESULT(false, $"PICO_MOTOR {command} failed: {ex.Message}"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Execute"]
 N0["L481 try"]
 M -->|포함| N0
 N1["L483 if"]
 N0 -->|포함| N1
 N2["L486 if"]
 N1 -->|포함| N2
 N3["L492 if"]
 N0 -->|포함| N3
 N4["L497 else"]
 N3 -->|포함| N4
 N5["L497 if"]
 N3 -->|포함| N5
 N6["L502 if"]
 N0 -->|포함| N6
 N7["L504 if"]
 N6 -->|포함| N7
 N8["L509 if"]
 N6 -->|포함| N8
 N9["L513 else"]
 N8 -->|포함| N9
 N10["L521 if"]
 N0 -->|포함| N10
 N11["L524 if"]
 N10 -->|포함| N11
 N12["L527 else"]
 N10 -->|포함| N12
 N13["L531 catch"]
 N0 -->|포함| N13
 N14["L535 catch"]
 N0 -->|포함| N14
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ExecuteLiveCallback` · L476–479

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:476–479](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L476-L479)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void ExecuteLiveCallback() |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:12615:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 478 | ExecuteLive | resolved | void Drilling.Common.Interface.CPicoMotorService.ExecuteLive(int, Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND, int, double) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:803 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 478 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteLive(number, command, motorNo, parameter) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteAllMove` · L542–638

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:542–638](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L542-L638)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT> Drilling.Common.Interface.CPicoMotorService.ExecuteAllMove(int, bool, System.Collections.Generic.IReadOnlyCollection<int>, double, int, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT> |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:12615:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| number | int | None | False /  |
| simulation | bool | None | False /  |
| motorNos | System.Collections.Generic.IReadOnlyCollection<int> | None | False /  |
| positionMm | double | None | False /  |
| count | int | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CInterfaceManager.cs:1690–1690](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/CInterfaceManager.cs#L1690-L1690) | _picoMotorService.ExecuteAllMove | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 554 | motorNos.Where(ShouldIncludeItem).Distinct().OrderBy(SelectValue).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 554 | motorNos.Where(ShouldIncludeItem).Distinct().OrderBy | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.OrderBy<int, int>(System.Func<int, int>) |
| 554 | motorNos.Where(ShouldIncludeItem).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 554 | motorNos.Where | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Where<int>(System.Func<int, bool>) |
| 557 | new ST_DEVICE_COMMAND_RESULT | resolved | Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT.ST_DEVICE_COMMAND_RESULT(bool, string) · Drilling.Common/Interface/CInterfaceManager.cs:3044 |
| 562 | new ST_DEVICE_COMMAND_RESULT | resolved | Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT.ST_DEVICE_COMMAND_RESULT(bool, string) · Drilling.Common/Interface/CInterfaceManager.cs:3044 |
| 565 | GetStatus | resolved | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS Drilling.Common.Interface.CPicoMotorService.GetStatus(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:417 |
| 568 | new ST_DEVICE_COMMAND_RESULT | resolved | Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT.ST_DEVICE_COMMAND_RESULT(bool, string) · Drilling.Common/Interface/CInterfaceManager.cs:3044 |
| 571 | ValidateSimulationMove | resolved | bool Drilling.Common.Interface.CPicoMotorService.ValidateSimulationMove(int, out Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:665 |
| 576 | CancelAllMove | resolved | void Drilling.Common.Interface.CPicoMotorService.CancelAllMove(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:640 |
| 577 | CancellationTokenSource.CreateLinkedTokenSource | resolved | System.Threading.CancellationTokenSource System.Threading.CancellationTokenSource.CreateLinkedTokenSource(System.Threading.CancellationToken) |
| 583 | Math.Clamp | resolved | int System.Math.Clamp(int, int, int) |
| 584 | SetStatus | resolved | void Drilling.Common.Interface.CPicoMotorService.SetStatus(int, Drilling.Common.Interface.ST_PICO_MOTOR_STATUS) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:988 |
| 589 | linked.Token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 592 | SimulateAllMotorMoveByDelta | resolved | System.Threading.Tasks.Task Drilling.Common.Interface.CPicoMotorService.SimulateAllMotorMoveByDelta(int, System.Collections.Generic.IReadOnlyList<int>, double, System.Threading.CancellationToken) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:690 |
| 596 | GetSession | resolved | Drilling.Common.Interface.CPicoMotorCommandSession Drilling.Common.Interface.CPicoMotorService.GetSession(int, bool) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:972 |
| 597 | CPicoMotor.MillimeterToStep | resolved | long Drilling.Common.Interface.CPicoMotor.MillimeterToStep(double) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:31 |
| 607 | Task.Run | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Run(System.Action, System.Threading.CancellationToken) |
| 608 | WaitAllMotorsDone | resolved | System.Threading.Tasks.Task Drilling.Common.Interface.CPicoMotorService.WaitAllMotorsDone(Drilling.Common.Interface.CPicoMotorCommandSession, System.Collections.Generic.IReadOnlyList<int>, System.Threading.CancellationToken) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:736 |
| 609 | Refresh | resolved | System.Threading.Tasks.Task<Drilling.Common.Interface.ST_PICO_MOTOR_STATUS> Drilling.Common.Interface.CPicoMotorService.Refresh(int, bool, System.Threading.CancellationToken) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:425 |
| 612 | SetStatus | resolved | void Drilling.Common.Interface.CPicoMotorService.SetStatus(int, Drilling.Common.Interface.ST_PICO_MOTOR_STATUS) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:988 |
| 612 | GetStatus | resolved | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS Drilling.Common.Interface.CPicoMotorService.GetStatus(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:417 |
| 615 | new ST_DEVICE_COMMAND_RESULT | resolved | Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT.ST_DEVICE_COMMAND_RESULT(bool, string) · Drilling.Common/Interface/CInterfaceManager.cs:3044 |
| 619 | SetStatus | resolved | void Drilling.Common.Interface.CPicoMotorService.SetStatus(int, Drilling.Common.Interface.ST_PICO_MOTOR_STATUS) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:988 |
| 619 | GetStatus | resolved | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS Drilling.Common.Interface.CPicoMotorService.GetStatus(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:417 |
| 620 | new ST_DEVICE_COMMAND_RESULT | resolved | Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT.ST_DEVICE_COMMAND_RESULT(bool, string) · Drilling.Common/Interface/CInterfaceManager.cs:3044 |
| 624 | SetStatus | resolved | void Drilling.Common.Interface.CPicoMotorService.SetStatus(int, Drilling.Common.Interface.ST_PICO_MOTOR_STATUS) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:988 |
| 624 | GetStatus | resolved | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS Drilling.Common.Interface.CPicoMotorService.GetStatus(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:417 |
| 625 | new ST_DEVICE_COMMAND_RESULT | resolved | Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT.ST_DEVICE_COMMAND_RESULT(bool, string) · Drilling.Common/Interface/CInterfaceManager.cs:3044 |
| 631 | _allMoveTokens.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<int, System.Threading.CancellationTokenSource>.TryGetValue(int, out System.Threading.CancellationTokenSource) |
| 631 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 633 | _allMoveTokens.Remove | resolved | bool System.Collections.Generic.Dictionary<int, System.Threading.CancellationTokenSource>.Remove(int) |
| 634 | token.Dispose | resolved | void System.Threading.CancellationTokenSource.Dispose() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 554 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: motorNos.Where(ShouldIncludeItem).Distinct().OrderBy(SelectValue).ToArray() |
| 554 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: motorNos.Where(ShouldIncludeItem).Distinct().OrderBy(SelectValue) |
| 554 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: motorNos.Where(ShouldIncludeItem).Distinct() |
| 554 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: motorNos.Where(ShouldIncludeItem) |
| 554 | local-declaration | 지역 변수를 선언합니다: var motors = motorNos.Where(ShouldIncludeItem).Distinct().OrderBy(SelectValue).ToArray(); |
| 554 | variable-initializer | 변수의 초기값을 지정합니다: motors = motorNos.Where(ShouldIncludeItem).Distinct().OrderBy(SelectValue).ToArray() |
| 555 | if | 조건에 따라 분기합니다: if (motors.Length == 0) |
| 557 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_DEVICE_COMMAND_RESULT(false, "PICO_MOTOR all move requires at least one selected motor.") |
| 557 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_DEVICE_COMMAND_RESULT(false, "PICO_MOTOR all move requires at least one selected motor."); |
| 560 | if | 조건에 따라 분기합니다: if (count <= 0) |
| 562 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_DEVICE_COMMAND_RESULT(false, "PICO_MOTOR all move count must be greater than zero.") |
| 562 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_DEVICE_COMMAND_RESULT(false, "PICO_MOTOR all move count must be greater than zero."); |
| 565 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetStatus(number) |
| 565 | local-declaration | 지역 변수를 선언합니다: var before = GetStatus(number); |
| 565 | variable-initializer | 변수의 초기값을 지정합니다: before = GetStatus(number) |
| 566 | if | 조건에 따라 분기합니다: if (!before.IsConnected) |
| 568 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_DEVICE_COMMAND_RESULT(false, "PICO_MOTOR is disconnected. Connect first.") |
| 568 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_DEVICE_COMMAND_RESULT(false, "PICO_MOTOR is disconnected. Connect first."); |
| 571 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateSimulationMove(number, out var validationError) |
| 571 | if | 조건에 따라 분기합니다: if (simulation && !ValidateSimulationMove(number, out var validationError)) |
| 573 | return | 호출자에게 값 또는 제어를 반환합니다: return validationError; |
| 576 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelAllMove(number) |
| 577 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancellationTokenSource.CreateLinkedTokenSource(cancellationToken) |
| 577 | local-declaration | 지역 변수를 선언합니다: var linked = CancellationTokenSource.CreateLinkedTokenSource(cancellationToken); |
| 577 | variable-initializer | 변수의 초기값을 지정합니다: linked = CancellationTokenSource.CreateLinkedTokenSource(cancellationToken) |
| 578 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_syncRoot) |
| 580 | assignment | 값을 대상에 대입합니다: _allMoveTokens[number] = linked |
| 583 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(before.SelectedMotorNo, 1, 4) |
| 583 | local-declaration | 지역 변수를 선언합니다: var selectedMotorNo = Math.Clamp(before.SelectedMotorNo, 1, 4); |
| 583 | variable-initializer | 변수의 초기값을 지정합니다: selectedMotorNo = Math.Clamp(before.SelectedMotorNo, 1, 4) |
| 584 | assignment | 값을 대상에 대입합니다: SelectedMotorNo = selectedMotorNo |
| 584 | assignment | 값을 대상에 대입합니다: MotionState = "ALL MOVE" |
| 584 | assignment | 값을 대상에 대입합니다: AllMoveCurrentCount = 0 |
| 584 | assignment | 값을 대상에 대입합니다: AllMoveSetCount = count |
| 584 | assignment | 값을 대상에 대입합니다: AllMovePosition = positionMm |
| 584 | assignment | 값을 대상에 대입합니다: CommOk = true |
| 584 | assignment | 값을 대상에 대입합니다: LastError = EN_PICO_MOTOR_ERROR.Ok |
| 584 | assignment | 값을 대상에 대입합니다: UpdatedAt = DateTimeOffset.Now |
| 584 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetStatus(number, before with { SelectedMotorNo = selectedMotorNo, MotionState = "ALL MOVE", AllMoveCurrentCount = 0, AllMoveSetCount = count, AllMovePosition = positionMm, CommOk = true, LastError = EN_PICO_MOTOR_ERROR.… |
| 585 | try | 예외 처리 범위입니다: try |
| 587 | variable-initializer | 변수의 초기값을 지정합니다: current = 1 |
| 587 | for | 초기화·조건·증감이 있는 반복입니다: for (var current = 1; current <= count; current++) |
| 589 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: linked.Token.ThrowIfCancellationRequested() |
| 590 | if | 조건에 따라 분기합니다: if (simulation) |
| 592 | await | 비동기 완료를 기다립니다: await SimulateAllMotorMoveByDelta(number, motors, positionMm, linked.Token) |
| 592 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SimulateAllMotorMoveByDelta(number, motors, positionMm, linked.Token) |
| 594 | else | 앞 조건이 거짓인 경로입니다: else |
| 596 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetSession(number, requireConnected: true) |
| 596 | local-declaration | 지역 변수를 선언합니다: var session = GetSession(number, requireConnected: true); |
| 596 | variable-initializer | 변수의 초기값을 지정합니다: session = GetSession(number, requireConnected: true) |
| 597 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CPicoMotor.MillimeterToStep(positionMm) |
| 597 | local-declaration | 지역 변수를 선언합니다: var moveStep = CPicoMotor.MillimeterToStep(positionMm); |
| 597 | variable-initializer | 변수의 초기값을 지정합니다: moveStep = CPicoMotor.MillimeterToStep(positionMm) |
| 607 | await | 비동기 완료를 기다립니다: await Task.Run(GeneratedMoveCallback, linked.Token) |
| 607 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(GeneratedMoveCallback, linked.Token) |
| 608 | await | 비동기 완료를 기다립니다: await WaitAllMotorsDone(session, motors, linked.Token) |
| 608 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WaitAllMotorsDone(session, motors, linked.Token) |
| 609 | await | 비동기 완료를 기다립니다: await Refresh(number, false, linked.Token) |
| 609 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh(number, false, linked.Token) |
| 612 | assignment | 값을 대상에 대입합니다: SelectedMotorNo = selectedMotorNo |
| 612 | assignment | 값을 대상에 대입합니다: MotionState = current == count ? "IDLE" : "ALL MOVE" |
| 612 | assignment | 값을 대상에 대입합니다: AllMoveCurrentCount = current |
| 612 | assignment | 값을 대상에 대입합니다: AllMoveSetCount = count |
| 612 | assignment | 값을 대상에 대입합니다: AllMovePosition = positionMm |
| 612 | assignment | 값을 대상에 대입합니다: UpdatedAt = DateTimeOffset.Now |
| 612 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetStatus(number, GetStatus(number)with { SelectedMotorNo = selectedMotorNo, MotionState = current == count ? "IDLE" : "ALL MOVE", AllMoveCurrentCount = current, AllMoveSetCount = count, AllMovePosition = positionMm, Upd… |
| 612 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetStatus(number) |
| 612 | conditional-expression | 조건에 따라 결과식을 선택합니다: current == count ? "IDLE" : "ALL MOVE" |
| 615 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_DEVICE_COMMAND_RESULT(true, "PICO_MOTOR all move completed.") |
| 615 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_DEVICE_COMMAND_RESULT(true, "PICO_MOTOR all move completed."); |
| 617 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) |
| 619 | assignment | 값을 대상에 대입합니다: SelectedMotorNo = selectedMotorNo |
| 619 | assignment | 값을 대상에 대입합니다: MotionState = "IDLE" |
| 619 | assignment | 값을 대상에 대입합니다: UpdatedAt = DateTimeOffset.Now |
| 619 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetStatus(number, GetStatus(number)with { SelectedMotorNo = selectedMotorNo, MotionState = "IDLE", UpdatedAt = DateTimeOffset.Now }) |
| 619 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetStatus(number) |
| 620 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_DEVICE_COMMAND_RESULT(true, "PICO_MOTOR all move stopped.") |
| 620 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_DEVICE_COMMAND_RESULT(true, "PICO_MOTOR all move stopped."); |
| 622 | catch | 지정 예외를 처리합니다: catch (TimeoutException ex) |
| 624 | assignment | 값을 대상에 대입합니다: SelectedMotorNo = selectedMotorNo |
| 624 | assignment | 값을 대상에 대입합니다: MotionState = "IDLE" |
| 624 | assignment | 값을 대상에 대입합니다: CommOk = false |
| 624 | assignment | 값을 대상에 대입합니다: LastError = EN_PICO_MOTOR_ERROR.Timeout |
| 624 | assignment | 값을 대상에 대입합니다: UpdatedAt = DateTimeOffset.Now |
| 624 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetStatus(number, GetStatus(number)with { SelectedMotorNo = selectedMotorNo, MotionState = "IDLE", CommOk = false, LastError = EN_PICO_MOTOR_ERROR.Timeout, UpdatedAt = DateTimeOffset.Now }) |
| 624 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetStatus(number) |
| 625 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_DEVICE_COMMAND_RESULT(false, ex.Message) |
| 625 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_DEVICE_COMMAND_RESULT(false, ex.Message); |
| 627 | finally | 종료 정리 구간입니다: finally |
| 629 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_syncRoot) |
| 631 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _allMoveTokens.TryGetValue(number, out var token) |
| 631 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(token, linked) |
| 631 | if | 조건에 따라 분기합니다: if (_allMoveTokens.TryGetValue(number, out var token) && ReferenceEquals(token, linked)) |
| 633 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _allMoveTokens.Remove(number) |
| 634 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.Dispose() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteAllMove"]
 N0["L555 if"]
 M -->|포함| N0
 N1["L560 if"]
 M -->|포함| N1
 N2["L566 if"]
 M -->|포함| N2
 N3["L571 if"]
 M -->|포함| N3
 N4["L578 lock"]
 M -->|포함| N4
 N5["L585 try"]
 M -->|포함| N5
 N6["L587 for"]
 N5 -->|포함| N6
 N7["L590 if"]
 N6 -->|포함| N7
 N8["L594 else"]
 N7 -->|포함| N8
 N9["L617 catch"]
 N5 -->|포함| N9
 N10["L622 catch"]
 N5 -->|포함| N10
 N11["L627 finally"]
 N5 -->|포함| N11
 N12["L629 lock"]
 N11 -->|포함| N12
 N13["L631 if"]
 N12 -->|포함| N13
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ShouldIncludeItem` · L544–547

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:544–547](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L544-L547)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool ShouldIncludeItem(int) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:12615:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 546 | return | 호출자에게 값 또는 제어를 반환합니다: return value is >= 1 and <= 4; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectValue` · L549–552

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:549–552](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L549-L552)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int SelectValue(int) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:12615:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 551 | return | 호출자에게 값 또는 제어를 반환합니다: return value; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `GeneratedMoveCallback` · L598–605

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:598–605](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L598-L605)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void GeneratedMoveCallback() |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:12615:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 602 | linked.Token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 603 | session.RelativeMove | resolved | void Drilling.Common.Interface.CPicoMotorCommandSession.RelativeMove(int, long) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:347 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 600 | foreach | 컬렉션 요소를 순회합니다: foreach (var motorNo in motors) |
| 602 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: linked.Token.ThrowIfCancellationRequested() |
| 603 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.RelativeMove(motorNo, moveStep) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GeneratedMoveCallback"]
 N0["L600 foreach"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CancelAllMove` · L640–647

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:640–647](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L640-L647)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CPicoMotorService.CancelAllMove(int) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:12615:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| number | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:494–494](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L494-L494) | CancelAllMove | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:576–576](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L576-L576) | CancelAllMove | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:838–838](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L838-L838) | CancelAllMove | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 644 | _allMoveTokens.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<int, System.Threading.CancellationTokenSource>.TryGetValue(int, out System.Threading.CancellationTokenSource) |
| 645 | token.Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 642 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_syncRoot) |
| 644 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _allMoveTokens.TryGetValue(number, out var token) |
| 644 | if | 조건에 따라 분기합니다: if (_allMoveTokens.TryGetValue(number, out var token)) |
| 645 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.Cancel() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CancelAllMove"]
 N0["L642 lock"]
 M -->|포함| N0
 N1["L644 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CancelMotion` · L649–658

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:649–658](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L649-L658)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CPicoMotorService.CancelMotion(int) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:12615:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| number | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:495–495](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L495-L495) | CancelMotion | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:499–499](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L499-L499) | CancelMotion | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:913–913](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L913-L913) | CancelMotion | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 653 | _motionTokens.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<int, System.Threading.CancellationTokenSource>.TryGetValue(int, out System.Threading.CancellationTokenSource) |
| 655 | token.Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 651 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_syncRoot) |
| 653 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _motionTokens.TryGetValue(number, out var token) |
| 653 | if | 조건에 따라 분기합니다: if (_motionTokens.TryGetValue(number, out var token)) |
| 655 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.Cancel() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CancelMotion"]
 N0["L651 lock"]
 M -->|포함| N0
 N1["L653 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsMoveCommand` · L660–663

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:660–663](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L660-L663)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CPicoMotorService.IsMoveCommand(Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:12615:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:504–504](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L504-L504) | IsMoveCommand | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 662 | return | 호출자에게 값 또는 제어를 반환합니다: return command is EN_PICO_MOTOR_COMMAND.Home or EN_PICO_MOTOR_COMMAND.JogNegative or EN_PICO_MOTOR_COMMAND.JogPositive or EN_PICO_MOTOR_COMMAND.MoveRelativeNegative or EN_PICO_MOTOR_COMMAND.MoveRelativePositive or EN_PICO_MOTOR_CO |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValidateSimulationMove` · L665–688

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:665–688](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L665-L688)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CPicoMotorService.ValidateSimulationMove(int, out Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:12615:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| number | int | None | False /  |
| error | Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT | Out | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:504–504](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L504-L504) | ValidateSimulationMove | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:571–571](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L571-L571) | ValidateSimulationMove | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 667 | GetStatus | resolved | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS Drilling.Common.Interface.CPicoMotorService.GetStatus(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:417 |
| 670 | new ST_DEVICE_COMMAND_RESULT | resolved | Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT.ST_DEVICE_COMMAND_RESULT(bool, string) · Drilling.Common/Interface/CInterfaceManager.cs:3044 |
| 676 | new ST_DEVICE_COMMAND_RESULT | resolved | Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT.ST_DEVICE_COMMAND_RESULT(bool, string) · Drilling.Common/Interface/CInterfaceManager.cs:3044 |
| 682 | new ST_DEVICE_COMMAND_RESULT | resolved | Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT.ST_DEVICE_COMMAND_RESULT(bool, string) · Drilling.Common/Interface/CInterfaceManager.cs:3044 |
| 686 | new ST_DEVICE_COMMAND_RESULT | resolved | Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT.ST_DEVICE_COMMAND_RESULT(bool, string) · Drilling.Common/Interface/CInterfaceManager.cs:3044 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 667 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetStatus(number) |
| 667 | local-declaration | 지역 변수를 선언합니다: var status = GetStatus(number); |
| 667 | variable-initializer | 변수의 초기값을 지정합니다: status = GetStatus(number) |
| 668 | if | 조건에 따라 분기합니다: if (!status.IsConnected) |
| 670 | assignment | 값을 대상에 대입합니다: error = new ST_DEVICE_COMMAND_RESULT(false, "PICO_MOTOR is disconnected. Connect first.") |
| 670 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_DEVICE_COMMAND_RESULT(false, "PICO_MOTOR is disconnected. Connect first.") |
| 671 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 674 | if | 조건에 따라 분기합니다: if (status.CurrentVelocity <= 0.0) |
| 676 | assignment | 값을 대상에 대입합니다: error = new ST_DEVICE_COMMAND_RESULT(false, "PICO_MOTOR velocity must be greater than 0 before move.") |
| 676 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_DEVICE_COMMAND_RESULT(false, "PICO_MOTOR velocity must be greater than 0 before move.") |
| 677 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 680 | if | 조건에 따라 분기합니다: if (status.CurrentAcceleration <= 0.0) |
| 682 | assignment | 값을 대상에 대입합니다: error = new ST_DEVICE_COMMAND_RESULT(false, "PICO_MOTOR acceleration must be greater than 0 before move.") |
| 682 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_DEVICE_COMMAND_RESULT(false, "PICO_MOTOR acceleration must be greater than 0 before move.") |
| 683 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 686 | assignment | 값을 대상에 대입합니다: error = new ST_DEVICE_COMMAND_RESULT(true, string.Empty) |
| 686 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_DEVICE_COMMAND_RESULT(true, string.Empty) |
| 687 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ValidateSimulationMove"]
 N0["L668 if"]
 M -->|포함| N0
 N1["L674 if"]
 M -->|포함| N1
 N2["L680 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SimulateAllMotorMoveByDelta` · L690–734

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:690–734](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L690-L734)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Interface.CPicoMotorService.SimulateAllMotorMoveByDelta(int, System.Collections.Generic.IReadOnlyList<int>, double, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:12615:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| number | int | None | False /  |
| motorNos | System.Collections.Generic.IReadOnlyList<int> | None | False /  |
| deltaPosition | double | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:592–592](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L592-L592) | SimulateAllMotorMoveByDelta | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 692 | GetStatus | resolved | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS Drilling.Common.Interface.CPicoMotorService.GetStatus(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:417 |
| 703 | motorNos.ToDictionary | resolved | System.Collections.Generic.Dictionary<int, double> System.Collections.Generic.IEnumerable<int>.ToDictionary<int, int, double>(System.Func<int, int>, System.Func<int, double>) |
| 706 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 707 | GetStatus | resolved | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS Drilling.Common.Interface.CPicoMotorService.GetStatus(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:417 |
| 710 | GetSimulationStepDistance | resolved | double Drilling.Common.Interface.CPicoMotorService.GetSimulationStepDistance(Drilling.Common.Interface.ST_PICO_MOTOR_STATUS) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:762 |
| 713 | GetPosition | resolved | double Drilling.Common.Interface.CPicoMotorService.GetPosition(Drilling.Common.Interface.ST_PICO_MOTOR_STATUS, int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:994 |
| 715 | Math.Abs | resolved | double System.Math.Abs(double) |
| 717 | SetPosition | resolved | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS Drilling.Common.Interface.CPicoMotorService.SetPosition(Drilling.Common.Interface.ST_PICO_MOTOR_STATUS, int, double) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:1005 |
| 722 | Math.Abs | resolved | double System.Math.Abs(double) |
| 722 | Math.Sign | resolved | int System.Math.Sign(double) |
| 723 | SetPosition | resolved | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS Drilling.Common.Interface.CPicoMotorService.SetPosition(Drilling.Common.Interface.ST_PICO_MOTOR_STATUS, int, double) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:1005 |
| 726 | SetStatus | resolved | void Drilling.Common.Interface.CPicoMotorService.SetStatus(int, Drilling.Common.Interface.ST_PICO_MOTOR_STATUS) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:988 |
| 732 | Task.Delay | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Delay(int, System.Threading.CancellationToken) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 692 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetStatus(number) |
| 692 | local-declaration | 지역 변수를 선언합니다: var start = GetStatus(number); |
| 692 | variable-initializer | 변수의 초기값을 지정합니다: start = GetStatus(number) |
| 703 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: motorNos.ToDictionary(SelectMotorNo, SelectValue) |
| 703 | local-declaration | 지역 변수를 선언합니다: var targets = motorNos.ToDictionary(SelectMotorNo, SelectValue); |
| 703 | variable-initializer | 변수의 초기값을 지정합니다: targets = motorNos.ToDictionary(SelectMotorNo, SelectValue) |
| 704 | while | 조건을 먼저 확인하며 반복합니다: while (true) |
| 706 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 707 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetStatus(number) |
| 707 | local-declaration | 지역 변수를 선언합니다: var status = GetStatus(number); |
| 707 | variable-initializer | 변수의 초기값을 지정합니다: status = GetStatus(number) |
| 708 | local-declaration | 지역 변수를 선언합니다: var next = status; |
| 708 | variable-initializer | 변수의 초기값을 지정합니다: next = status |
| 709 | local-declaration | 지역 변수를 선언합니다: var completed = true; |
| 709 | variable-initializer | 변수의 초기값을 지정합니다: completed = true |
| 710 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetSimulationStepDistance(status) |
| 710 | local-declaration | 지역 변수를 선언합니다: var stepDistance = GetSimulationStepDistance(status); |
| 710 | variable-initializer | 변수의 초기값을 지정합니다: stepDistance = GetSimulationStepDistance(status) |
| 711 | foreach | 컬렉션 요소를 순회합니다: foreach (var motorNo in motorNos) |
| 713 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetPosition(next, motorNo) |
| 713 | local-declaration | 지역 변수를 선언합니다: var current = GetPosition(next, motorNo); |
| 713 | variable-initializer | 변수의 초기값을 지정합니다: current = GetPosition(next, motorNo) |
| 714 | local-declaration | 지역 변수를 선언합니다: var distance = targets[motorNo] - current; |
| 714 | variable-initializer | 변수의 초기값을 지정합니다: distance = targets[motorNo] - current |
| 715 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(distance) |
| 715 | if | 조건에 따라 분기합니다: if (Math.Abs(distance) <= 0.000001) |
| 717 | assignment | 값을 대상에 대입합니다: next = SetPosition(next, motorNo, targets[motorNo]) |
| 717 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetPosition(next, motorNo, targets[motorNo]) |
| 718 | continue | 다음 반복으로 진행합니다: continue; |
| 721 | assignment | 값을 대상에 대입합니다: completed = false |
| 722 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(distance) |
| 722 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sign(distance) |
| 722 | conditional-expression | 조건에 따라 결과식을 선택합니다: Math.Abs(distance) <= stepDistance ? targets[motorNo] : current + (Math.Sign(distance) * stepDistance) |
| 722 | local-declaration | 지역 변수를 선언합니다: var position = Math.Abs(distance) <= stepDistance ? targets[motorNo] : current + (Math.Sign(distance) * stepDistance); |
| 722 | variable-initializer | 변수의 초기값을 지정합니다: position = Math.Abs(distance) <= stepDistance ? targets[motorNo] : current + (Math.Sign(distance) * stepDistance) |
| 723 | assignment | 값을 대상에 대입합니다: next = SetPosition(next, motorNo, position) |
| 723 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetPosition(next, motorNo, position) |
| 726 | assignment | 값을 대상에 대입합니다: MotionState = completed ? "IDLE" : "ALL MOVE" |
| 726 | assignment | 값을 대상에 대입합니다: UpdatedAt = DateTimeOffset.Now |
| 726 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetStatus(number, next with { MotionState = completed ? "IDLE" : "ALL MOVE", UpdatedAt = DateTimeOffset.Now }) |
| 726 | conditional-expression | 조건에 따라 결과식을 선택합니다: completed ? "IDLE" : "ALL MOVE" |
| 727 | if | 조건에 따라 분기합니다: if (completed) |
| 729 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 732 | await | 비동기 완료를 기다립니다: await Task.Delay(SimulationIntervalMs, cancellationToken) |
| 732 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(SimulationIntervalMs, cancellationToken) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SimulateAllMotorMoveByDelta"]
 N0["L704 while"]
 M -->|포함| N0
 N1["L711 foreach"]
 N0 -->|포함| N1
 N2["L715 if"]
 N1 -->|포함| N2
 N3["L727 if"]
 N0 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectMotorNo` · L693–696

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:693–696](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L693-L696)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int SelectMotorNo(int) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:12615:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| motorNo | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 695 | return | 호출자에게 값 또는 제어를 반환합니다: return motorNo; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectValue` · L698–701

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:698–701](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L698-L701)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double SelectValue(int) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:12615:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| motorNo | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 700 | GetPosition | resolved | double Drilling.Common.Interface.CPicoMotorService.GetPosition(Drilling.Common.Interface.ST_PICO_MOTOR_STATUS, int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:994 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 700 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetPosition(start, motorNo) |
| 700 | return | 호출자에게 값 또는 제어를 반환합니다: return GetPosition(start, motorNo) + deltaPosition; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `WaitAllMotorsDone` · L736–760

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:736–760](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L736-L760)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Interface.CPicoMotorService.WaitAllMotorsDone(Drilling.Common.Interface.CPicoMotorCommandSession, System.Collections.Generic.IReadOnlyList<int>, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:12615:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| session | Drilling.Common.Interface.CPicoMotorCommandSession | None | False /  |
| motorNos | System.Collections.Generic.IReadOnlyList<int> | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:608–608](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L608-L608) | WaitAllMotorsDone | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 738 | DateTimeOffset.UtcNow.AddSeconds | resolved | System.DateTimeOffset System.DateTimeOffset.AddSeconds(double) |
| 746 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 747 | Task.Run | resolved | System.Threading.Tasks.Task<bool> System.Threading.Tasks.Task.Run<bool>(System.Func<bool>, System.Threading.CancellationToken) |
| 755 | new TimeoutException | resolved | System.TimeoutException.TimeoutException(string?) |
| 758 | Task.Delay | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Delay(int, System.Threading.CancellationToken) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 738 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.UtcNow.AddSeconds(120) |
| 738 | local-declaration | 지역 변수를 선언합니다: var timeoutAt = DateTimeOffset.UtcNow.AddSeconds(120); |
| 738 | variable-initializer | 변수의 초기값을 지정합니다: timeoutAt = DateTimeOffset.UtcNow.AddSeconds(120) |
| 744 | while | 조건을 먼저 확인하며 반복합니다: while (true) |
| 746 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 747 | await | 비동기 완료를 기다립니다: await Task.Run(Matches, cancellationToken) |
| 747 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(Matches, cancellationToken) |
| 747 | local-declaration | 지역 변수를 선언합니다: var completed = await Task.Run(Matches, cancellationToken); |
| 747 | variable-initializer | 변수의 초기값을 지정합니다: completed = await Task.Run(Matches, cancellationToken) |
| 748 | if | 조건에 따라 분기합니다: if (completed) |
| 750 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 753 | if | 조건에 따라 분기합니다: if (DateTimeOffset.UtcNow >= timeoutAt) |
| 755 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TimeoutException("PICO_MOTOR all move completion timeout.") |
| 755 | throw | 예외를 발생/전달합니다: throw new TimeoutException("PICO_MOTOR all move completion timeout."); |
| 758 | await | 비동기 완료를 기다립니다: await Task.Delay(50, cancellationToken) |
| 758 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(50, cancellationToken) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["WaitAllMotorsDone"]
 N0["L744 while"]
 M -->|포함| N0
 N1["L748 if"]
 N0 -->|포함| N1
 N2["L753 if"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Matches` · L739–742

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:739–742](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L739-L742)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Matches() |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:12615:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 741 | motorNos.All | resolved | bool System.Collections.Generic.IEnumerable<int>.All<int>(System.Func<int, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 741 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: motorNos.All(session.GetMotionDone) |
| 741 | return | 호출자에게 값 또는 제어를 반환합니다: return motorNos.All(session.GetMotionDone); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetSimulationStepDistance` · L762–765

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:762–765](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L762-L765)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Interface.CPicoMotorService.GetSimulationStepDistance(Drilling.Common.Interface.ST_PICO_MOTOR_STATUS) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:12615:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| status | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:710–710](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L710-L710) | GetSimulationStepDistance | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:898–898](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L898-L898) | GetSimulationStepDistance | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:899–899](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L899-L899) | GetSimulationStepDistance | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:949–949](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L949-L949) | GetSimulationStepDistance | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 764 | Math.Max | resolved | double System.Math.Max(double, double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 764 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0.000001, status.CurrentVelocity * SimulationIntervalMs / 1000.0) |
| 764 | return | 호출자에게 값 또는 제어를 반환합니다: return Math.Max(0.000001, status.CurrentVelocity * SimulationIntervalMs / 1000.0); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Disconnect` · L767–779

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:767–779](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L767-L779)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CPicoMotorService.Disconnect(int) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:12615:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| number | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CInterfaceManager.cs:2160–2160](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/CInterfaceManager.cs#L2160-L2160) | _picoMotorService.Disconnect | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 771 | _allMoveTokens.Remove | resolved | bool System.Collections.Generic.Dictionary<int, System.Threading.CancellationTokenSource>.Remove(int, out System.Threading.CancellationTokenSource) |
| 772 | allMove.Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |
| 773 | _motionTokens.Remove | resolved | bool System.Collections.Generic.Dictionary<int, System.Threading.CancellationTokenSource>.Remove(int, out System.Threading.CancellationTokenSource) |
| 774 | motion.Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |
| 775 | _sessions.Remove | resolved | bool System.Collections.Generic.Dictionary<int, Drilling.Common.Interface.CPicoMotorCommandSession>.Remove(int, out Drilling.Common.Interface.CPicoMotorCommandSession) |
| 776 | session.Dispose | resolved | void Drilling.Common.Interface.CPicoMotorCommandSession.Dispose() · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:367 |
| 777 | _statuses.Remove | resolved | bool System.Collections.Generic.Dictionary<int, Drilling.Common.Interface.ST_PICO_MOTOR_STATUS>.Remove(int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 769 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_syncRoot) |
| 771 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _allMoveTokens.Remove(number, out var allMove) |
| 771 | if | 조건에 따라 분기합니다: if (_allMoveTokens.Remove(number, out var allMove)) |
| 772 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: allMove.Cancel() |
| 773 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _motionTokens.Remove(number, out var motion) |
| 773 | if | 조건에 따라 분기합니다: if (_motionTokens.Remove(number, out var motion)) |
| 774 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: motion.Cancel() |
| 775 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _sessions.Remove(number, out var session) |
| 775 | if | 조건에 따라 분기합니다: if (_sessions.Remove(number, out var session)) |
| 776 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Dispose() |
| 777 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _statuses.Remove(number) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Disconnect"]
 N0["L769 lock"]
 M -->|포함| N0
 N1["L771 if"]
 N0 -->|포함| N1
 N2["L773 if"]
 N0 -->|포함| N2
 N3["L775 if"]
 N0 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DisconnectAll` · L781–796

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:781–796](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L781-L796)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CPicoMotorService.DisconnectAll() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:12615:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CInterfaceManager.cs:205–205](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/CInterfaceManager.cs#L205-L205) | _picoMotorService.DisconnectAll | False |
| [Drilling.Common/Interface/CInterfaceManager.cs:270–270](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/CInterfaceManager.cs#L270-L270) | _picoMotorService.DisconnectAll | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:800–800](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L800-L800) | DisconnectAll | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 786 | token.Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |
| 788 | token.Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |
| 790 | session.Dispose | resolved | void Drilling.Common.Interface.CPicoMotorCommandSession.Dispose() · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:367 |
| 791 | _allMoveTokens.Clear | resolved | void System.Collections.Generic.Dictionary<int, System.Threading.CancellationTokenSource>.Clear() |
| 792 | _motionTokens.Clear | resolved | void System.Collections.Generic.Dictionary<int, System.Threading.CancellationTokenSource>.Clear() |
| 793 | _sessions.Clear | resolved | void System.Collections.Generic.Dictionary<int, Drilling.Common.Interface.CPicoMotorCommandSession>.Clear() |
| 794 | _statuses.Clear | resolved | void System.Collections.Generic.Dictionary<int, Drilling.Common.Interface.ST_PICO_MOTOR_STATUS>.Clear() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 783 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_syncRoot) |
| 785 | foreach | 컬렉션 요소를 순회합니다: foreach (var token in _allMoveTokens.Values) |
| 786 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.Cancel() |
| 787 | foreach | 컬렉션 요소를 순회합니다: foreach (var token in _motionTokens.Values) |
| 788 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.Cancel() |
| 789 | foreach | 컬렉션 요소를 순회합니다: foreach (var session in _sessions.Values) |
| 790 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Dispose() |
| 791 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _allMoveTokens.Clear() |
| 792 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _motionTokens.Clear() |
| 793 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _sessions.Clear() |
| 794 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _statuses.Clear() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DisconnectAll"]
 N0["L783 lock"]
 M -->|포함| N0
 N1["L785 foreach"]
 N0 -->|포함| N1
 N2["L787 foreach"]
 N0 -->|포함| N2
 N3["L789 foreach"]
 N0 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Dispose` · L798–801

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:798–801](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L798-L801)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CPicoMotorService.Dispose() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:12615:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 800 | DisconnectAll | resolved | void Drilling.Common.Interface.CPicoMotorService.DisconnectAll() · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:781 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 800 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisconnectAll() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteLive` · L803–870

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:803–870](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L803-L870)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CPicoMotorService.ExecuteLive(int, Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND, int, double) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:12615:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| number | int | None | False /  |
| command | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND | None | False /  |
| motorNo | int | None | False /  |
| parameter | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:478–478](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L478-L478) | ExecuteLive | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 807 | GetSession | resolved | Drilling.Common.Interface.CPicoMotorCommandSession Drilling.Common.Interface.CPicoMotorService.GetSession(int, bool) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:972 |
| 808 | session.Connect | resolved | bool Drilling.Common.Interface.CPicoMotorCommandSession.Connect(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:148 |
| 809 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 810 | SetStatus | resolved | void Drilling.Common.Interface.CPicoMotorService.SetStatus(int, Drilling.Common.Interface.ST_PICO_MOTOR_STATUS) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:988 |
| 810 | GetStatus | resolved | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS Drilling.Common.Interface.CPicoMotorService.GetStatus(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:417 |
| 816 | _sessions.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<int, Drilling.Common.Interface.CPicoMotorCommandSession>.TryGetValue(int, out Drilling.Common.Interface.CPicoMotorCommandSession) |
| 817 | session.Disconnect | resolved | void Drilling.Common.Interface.CPicoMotorCommandSession.Disconnect() · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:177 |
| 818 | SetStatus | resolved | void Drilling.Common.Interface.CPicoMotorService.SetStatus(int, Drilling.Common.Interface.ST_PICO_MOTOR_STATUS) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:988 |
| 818 | GetStatus | resolved | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS Drilling.Common.Interface.CPicoMotorService.GetStatus(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:417 |
| 822 | GetSession | resolved | Drilling.Common.Interface.CPicoMotorCommandSession Drilling.Common.Interface.CPicoMotorService.GetSession(int, bool) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:972 |
| 828 | live.SetVelocity | resolved | void Drilling.Common.Interface.CPicoMotorCommandSession.SetVelocity(int, int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:281 |
| 828 | CPicoMotor.MillimeterToStep | resolved | long Drilling.Common.Interface.CPicoMotor.MillimeterToStep(double) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:31 |
| 831 | live.SetAcceleration | resolved | void Drilling.Common.Interface.CPicoMotorCommandSession.SetAcceleration(int, int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:291 |
| 831 | CPicoMotor.MillimeterToStep | resolved | long Drilling.Common.Interface.CPicoMotor.MillimeterToStep(double) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:31 |
| 834 | live.StopMotion | resolved | void Drilling.Common.Interface.CPicoMotorCommandSession.StopMotion(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:301 |
| 837 | live.AbortMotion | resolved | void Drilling.Common.Interface.CPicoMotorCommandSession.AbortMotion() · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:311 |
| 838 | CancelAllMove | resolved | void Drilling.Common.Interface.CPicoMotorService.CancelAllMove(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:640 |
| 841 | live.MoveHome | resolved | void Drilling.Common.Interface.CPicoMotorCommandSession.MoveHome(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:321 |
| 844 | live.JogNegative | resolved | void Drilling.Common.Interface.CPicoMotorCommandSession.JogNegative(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:327 |
| 847 | live.JogPositive | resolved | void Drilling.Common.Interface.CPicoMotorCommandSession.JogPositive(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:337 |
| 850 | live.RelativeMove | resolved | void Drilling.Common.Interface.CPicoMotorCommandSession.RelativeMove(int, long) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:347 |
| 850 | CPicoMotor.MillimeterToStep | resolved | long Drilling.Common.Interface.CPicoMotor.MillimeterToStep(double) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:31 |
| 853 | live.RelativeMove | resolved | void Drilling.Common.Interface.CPicoMotorCommandSession.RelativeMove(int, long) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:347 |
| 853 | CPicoMotor.MillimeterToStep | resolved | long Drilling.Common.Interface.CPicoMotor.MillimeterToStep(double) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:31 |
| 856 | live.AbsoluteMove | resolved | void Drilling.Common.Interface.CPicoMotorCommandSession.AbsoluteMove(int, long) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:357 |
| 856 | CPicoMotor.MillimeterToStep | resolved | long Drilling.Common.Interface.CPicoMotor.MillimeterToStep(double) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:31 |
| 860 | GetStatus | resolved | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS Drilling.Common.Interface.CPicoMotorService.GetStatus(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:417 |
| 861 | SetStatus | resolved | void Drilling.Common.Interface.CPicoMotorService.SetStatus(int, Drilling.Common.Interface.ST_PICO_MOTOR_STATUS) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:988 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 805 | if | 조건에 따라 분기합니다: if (command == EN_PICO_MOTOR_COMMAND.Connect) |
| 807 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetSession(number, requireConnected: false) |
| 807 | local-declaration | 지역 변수를 선언합니다: var session = GetSession(number, requireConnected: false); |
| 807 | variable-initializer | 변수의 초기값을 지정합니다: session = GetSession(number, requireConnected: false) |
| 808 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Connect() |
| 808 | if | 조건에 따라 분기합니다: if (!session.Connect()) |
| 809 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("CmdLib device discovery/open failed.") |
| 809 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("CmdLib device discovery/open failed."); |
| 810 | assignment | 값을 대상에 대입합니다: IsConnected = true |
| 810 | assignment | 값을 대상에 대입합니다: CommOk = true |
| 810 | assignment | 값을 대상에 대입합니다: UpdatedAt = DateTimeOffset.Now |
| 810 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetStatus(number, GetStatus(number)with { IsConnected = true, CommOk = true, UpdatedAt = DateTimeOffset.Now }) |
| 810 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetStatus(number) |
| 811 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 814 | if | 조건에 따라 분기합니다: if (command == EN_PICO_MOTOR_COMMAND.Disconnect) |
| 816 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _sessions.TryGetValue(number, out var session) |
| 816 | if | 조건에 따라 분기합니다: if (_sessions.TryGetValue(number, out var session)) |
| 817 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Disconnect() |
| 818 | assignment | 값을 대상에 대입합니다: IsConnected = false |
| 818 | assignment | 값을 대상에 대입합니다: MotionState = "IDLE" |
| 818 | assignment | 값을 대상에 대입합니다: UpdatedAt = DateTimeOffset.Now |
| 818 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetStatus(number, GetStatus(number)with { IsConnected = false, MotionState = "IDLE", UpdatedAt = DateTimeOffset.Now }) |
| 818 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetStatus(number) |
| 819 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 822 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetSession(number, requireConnected: true) |
| 822 | local-declaration | 지역 변수를 선언합니다: var live = GetSession(number, requireConnected: true); |
| 822 | variable-initializer | 변수의 초기값을 지정합니다: live = GetSession(number, requireConnected: true) |
| 823 | switch | 값에 따라 분기합니다: switch (command) |
| 825 | case | 분기값/패턴의 구간입니다: case EN_PICO_MOTOR_COMMAND.SelectMotor: |
| 826 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 827 | case | 분기값/패턴의 구간입니다: case EN_PICO_MOTOR_COMMAND.SetVelocity: |
| 828 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: live.SetVelocity(motorNo, checked((int)CPicoMotor.MillimeterToStep(parameter))) |
| 828 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CPicoMotor.MillimeterToStep(parameter) |
| 829 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 830 | case | 분기값/패턴의 구간입니다: case EN_PICO_MOTOR_COMMAND.SetAcceleration: |
| 831 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: live.SetAcceleration(motorNo, checked((int)CPicoMotor.MillimeterToStep(parameter))) |
| 831 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CPicoMotor.MillimeterToStep(parameter) |
| 832 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 833 | case | 분기값/패턴의 구간입니다: case EN_PICO_MOTOR_COMMAND.StopMotion: |
| 834 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: live.StopMotion(motorNo) |
| 835 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 836 | case | 분기값/패턴의 구간입니다: case EN_PICO_MOTOR_COMMAND.AllMotorStop: |
| 837 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: live.AbortMotion() |
| 838 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelAllMove(number) |
| 839 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 840 | case | 분기값/패턴의 구간입니다: case EN_PICO_MOTOR_COMMAND.Home: |
| 841 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: live.MoveHome(motorNo) |
| 842 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 843 | case | 분기값/패턴의 구간입니다: case EN_PICO_MOTOR_COMMAND.JogNegative: |
| 844 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: live.JogNegative(motorNo) |
| 845 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 846 | case | 분기값/패턴의 구간입니다: case EN_PICO_MOTOR_COMMAND.JogPositive: |
| 847 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: live.JogPositive(motorNo) |
| 848 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 849 | case | 분기값/패턴의 구간입니다: case EN_PICO_MOTOR_COMMAND.MoveRelativeNegative: |
| 850 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: live.RelativeMove(motorNo, -CPicoMotor.MillimeterToStep(parameter)) |
| 850 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CPicoMotor.MillimeterToStep(parameter) |
| 851 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 852 | case | 분기값/패턴의 구간입니다: case EN_PICO_MOTOR_COMMAND.MoveRelativePositive: |
| 853 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: live.RelativeMove(motorNo, CPicoMotor.MillimeterToStep(parameter)) |
| 853 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CPicoMotor.MillimeterToStep(parameter) |
| 854 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 855 | case | 분기값/패턴의 구간입니다: case EN_PICO_MOTOR_COMMAND.MoveAbsolute: |
| 856 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: live.AbsoluteMove(motorNo, CPicoMotor.MillimeterToStep(parameter)) |
| 856 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CPicoMotor.MillimeterToStep(parameter) |
| 857 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 860 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetStatus(number) |
| 860 | local-declaration | 지역 변수를 선언합니다: var status = GetStatus(number); |
| 860 | variable-initializer | 변수의 초기값을 지정합니다: status = GetStatus(number) |
| 861 | assignment | 값을 대상에 대입합니다: SelectedMotorNo = motorNo |
| 861 | assignment | 값을 대상에 대입합니다: CurrentVelocity = command == EN_PICO_MOTOR_COMMAND.SetVelocity ? parameter : status.CurrentVelocity |
| 861 | assignment | 값을 대상에 대입합니다: CurrentAcceleration = command == EN_PICO_MOTOR_COMMAND.SetAcceleration ? parameter : status.CurrentAcceleration |
| 861 | conditional-expression | 조건에 따라 결과식을 선택합니다: command == EN_PICO_MOTOR_COMMAND.SetVelocity ? parameter : status.CurrentVelocity |
| 861 | conditional-expression | 조건에 따라 결과식을 선택합니다: command == EN_PICO_MOTOR_COMMAND.SetAcceleration ? parameter : status.CurrentAcceleration |
| 861 | assignment | 값을 대상에 대입합니다: MotionState = command switch { EN_PICO_MOTOR_COMMAND.StopMotion or EN_PICO_MOTOR_COMMAND.AllMotorStop => "IDLE", EN_PICO_MOTOR_COMMAND.Home => "HOME", EN_PICO_MOTOR_COMMAND.JogNegative or EN_PICO_MOTOR_COMMAND.JogPositive => "JOG" |
| 861 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetStatus(number, status with { SelectedMotorNo = motorNo, CurrentVelocity = command == EN_PICO_MOTOR_COMMAND.SetVelocity ? parameter : status.CurrentVelocity, CurrentAcceleration = command == EN_PICO_MOTOR_COMMAND.SetAc… |
| 861 | switch-expression | 값별 결과식을 선택합니다: command switch { EN_PICO_MOTOR_COMMAND.StopMotion or EN_PICO_MOTOR_COMMAND.AllMotorStop => "IDLE", EN_PICO_MOTOR_COMMAND.Home => "HOME", EN_PICO_MOTOR_COMMAND.JogNegative or EN_PICO_MOTOR_COMMAND.JogPositive => "JOG", EN_PICO_MOTO |
| 869 | assignment | 값을 대상에 대입합니다: CommOk = true |
| 869 | assignment | 값을 대상에 대입합니다: LastError = EN_PICO_MOTOR_ERROR.Ok |
| 869 | assignment | 값을 대상에 대입합니다: UpdatedAt = DateTimeOffset.Now |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteLive"]
 N0["L805 if"]
 M -->|포함| N0
 N1["L808 if"]
 N0 -->|포함| N1
 N2["L814 if"]
 M -->|포함| N2
 N3["L816 if"]
 N2 -->|포함| N3
 N4["L823 switch"]
 M -->|포함| N4
 N5["L861 switch-expression"]
 M -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteSimulation` · L872–909

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:872–909](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L872-L909)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CPicoMotorService.ExecuteSimulation(int, Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND, int, double) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:12615:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| number | int | None | False /  |
| command | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND | None | False /  |
| motorNo | int | None | False /  |
| parameter | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:515–515](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L515-L515) | ExecuteSimulation | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 874 | GetStatus | resolved | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS Drilling.Common.Interface.CPicoMotorService.GetStatus(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:417 |
| 875 | GetPosition | resolved | double Drilling.Common.Interface.CPicoMotorService.GetPosition(Drilling.Common.Interface.ST_PICO_MOTOR_STATUS, int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:994 |
| 894 | SetPosition | resolved | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS Drilling.Common.Interface.CPicoMotorService.SetPosition(Drilling.Common.Interface.ST_PICO_MOTOR_STATUS, int, double) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:1005 |
| 894 | CPicoMotor.StepToMillimeter | resolved | double Drilling.Common.Interface.CPicoMotor.StepToMillimeter(long) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:36 |
| 895 | SetPosition | resolved | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS Drilling.Common.Interface.CPicoMotorService.SetPosition(Drilling.Common.Interface.ST_PICO_MOTOR_STATUS, int, double) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:1005 |
| 896 | SetPosition | resolved | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS Drilling.Common.Interface.CPicoMotorService.SetPosition(Drilling.Common.Interface.ST_PICO_MOTOR_STATUS, int, double) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:1005 |
| 897 | SetPosition | resolved | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS Drilling.Common.Interface.CPicoMotorService.SetPosition(Drilling.Common.Interface.ST_PICO_MOTOR_STATUS, int, double) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:1005 |
| 898 | SetPosition | resolved | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS Drilling.Common.Interface.CPicoMotorService.SetPosition(Drilling.Common.Interface.ST_PICO_MOTOR_STATUS, int, double) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:1005 |
| 898 | GetSimulationStepDistance | resolved | double Drilling.Common.Interface.CPicoMotorService.GetSimulationStepDistance(Drilling.Common.Interface.ST_PICO_MOTOR_STATUS) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:762 |
| 899 | SetPosition | resolved | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS Drilling.Common.Interface.CPicoMotorService.SetPosition(Drilling.Common.Interface.ST_PICO_MOTOR_STATUS, int, double) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:1005 |
| 899 | GetSimulationStepDistance | resolved | double Drilling.Common.Interface.CPicoMotorService.GetSimulationStepDistance(Drilling.Common.Interface.ST_PICO_MOTOR_STATUS) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:762 |
| 908 | SetStatus | resolved | void Drilling.Common.Interface.CPicoMotorService.SetStatus(int, Drilling.Common.Interface.ST_PICO_MOTOR_STATUS) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:988 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 874 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetStatus(number) |
| 874 | local-declaration | 지역 변수를 선언합니다: var status = GetStatus(number); |
| 874 | variable-initializer | 변수의 초기값을 지정합니다: status = GetStatus(number) |
| 875 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetPosition(status, motorNo) |
| 875 | local-declaration | 지역 변수를 선언합니다: var position = GetPosition(status, motorNo); |
| 875 | variable-initializer | 변수의 초기값을 지정합니다: position = GetPosition(status, motorNo) |
| 876 | assignment | 값을 대상에 대입합니다: status = command switch { EN_PICO_MOTOR_COMMAND.Connect => status with { IsConnected = true }, EN_PICO_MOTOR_COMMAND.Disconnect => status with { IsConnected = false }, EN_PICO_MOTOR_COMMAND.SetVelocity => status with { CurrentVelo |
| 876 | switch-expression | 값별 결과식을 선택합니다: command switch { EN_PICO_MOTOR_COMMAND.Connect => status with { IsConnected = true }, EN_PICO_MOTOR_COMMAND.Disconnect => status with { IsConnected = false }, EN_PICO_MOTOR_COMMAND.SetVelocity => status with { CurrentVelocity = pa |
| 880 | assignment | 값을 대상에 대입합니다: IsConnected = true |
| 884 | assignment | 값을 대상에 대입합니다: IsConnected = false |
| 888 | assignment | 값을 대상에 대입합니다: CurrentVelocity = parameter |
| 892 | assignment | 값을 대상에 대입합니다: CurrentAcceleration = parameter |
| 894 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetPosition(status, motorNo, CPicoMotor.StepToMillimeter(status.HomePosition)) |
| 894 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CPicoMotor.StepToMillimeter(status.HomePosition) |
| 895 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetPosition(status, motorNo, position - parameter) |
| 896 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetPosition(status, motorNo, position + parameter) |
| 897 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetPosition(status, motorNo, parameter) |
| 898 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetPosition(status, motorNo, position - GetSimulationStepDistance(status)) |
| 898 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetSimulationStepDistance(status) |
| 899 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetPosition(status, motorNo, position + GetSimulationStepDistance(status)) |
| 899 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetSimulationStepDistance(status) |
| 902 | local-declaration | 지역 변수를 선언합니다: var motionState = command switch { EN_PICO_MOTOR_COMMAND.JogNegative or EN_PICO_MOTOR_COMMAND.JogPositive => "JOG", EN_PICO_MOTOR_COMMAND.StopMotion or EN_PICO_MOTOR_COMMAND.AllMotorStop or EN_PICO_MOTOR_COMMAND.Disconnect => "IDL |
| 902 | switch-expression | 값별 결과식을 선택합니다: command switch { EN_PICO_MOTOR_COMMAND.JogNegative or EN_PICO_MOTOR_COMMAND.JogPositive => "JOG", EN_PICO_MOTOR_COMMAND.StopMotion or EN_PICO_MOTOR_COMMAND.AllMotorStop or EN_PICO_MOTOR_COMMAND.Disconnect => "IDLE", _ => status.Mo |
| 902 | variable-initializer | 변수의 초기값을 지정합니다: motionState = command switch { EN_PICO_MOTOR_COMMAND.JogNegative or EN_PICO_MOTOR_COMMAND.JogPositive => "JOG", EN_PICO_MOTOR_COMMAND.StopMotion or EN_PICO_MOTOR_COMMAND.AllMotorStop or EN_PICO_MOTOR_COMMAND.Disconnect => "IDLE",  |
| 908 | assignment | 값을 대상에 대입합니다: SelectedMotorNo = motorNo |
| 908 | assignment | 값을 대상에 대입합니다: MotionState = motionState |
| 908 | assignment | 값을 대상에 대입합니다: CommOk = true |
| 908 | assignment | 값을 대상에 대입합니다: LastError = EN_PICO_MOTOR_ERROR.Ok |
| 908 | assignment | 값을 대상에 대입합니다: UpdatedAt = DateTimeOffset.Now |
| 908 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetStatus(number, status with { SelectedMotorNo = motorNo, MotionState = motionState, CommOk = true, LastError = EN_PICO_MOTOR_ERROR.Ok, UpdatedAt = DateTimeOffset.Now }) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteSimulation"]
 N0["L876 switch-expression"]
 M -->|포함| N0
 N1["L902 switch-expression"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteSimulationPositionMove` · L911–970

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:911–970](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L911-L970)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Interface.CPicoMotorService.ExecuteSimulationPositionMove(int, Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND, int, double, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:12615:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| number | int | None | False /  |
| command | Drilling.Common.Interface.EN_PICO_MOTOR_COMMAND | None | False /  |
| motorNo | int | None | False /  |
| parameter | double | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:511–511](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L511-L511) | ExecuteSimulationPositionMove | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 913 | CancelMotion | resolved | void Drilling.Common.Interface.CPicoMotorService.CancelMotion(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:649 |
| 914 | CancellationTokenSource.CreateLinkedTokenSource | resolved | System.Threading.CancellationTokenSource System.Threading.CancellationTokenSource.CreateLinkedTokenSource(System.Threading.CancellationToken) |
| 922 | GetStatus | resolved | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS Drilling.Common.Interface.CPicoMotorService.GetStatus(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:417 |
| 923 | GetPosition | resolved | double Drilling.Common.Interface.CPicoMotorService.GetPosition(Drilling.Common.Interface.ST_PICO_MOTOR_STATUS, int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:994 |
| 926 | CPicoMotor.StepToMillimeter | resolved | double Drilling.Common.Interface.CPicoMotor.StepToMillimeter(long) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:36 |
| 927 | Math.Abs | resolved | double System.Math.Abs(double) |
| 928 | Math.Abs | resolved | double System.Math.Abs(double) |
| 939 | linked.Token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 940 | GetStatus | resolved | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS Drilling.Common.Interface.CPicoMotorService.GetStatus(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:417 |
| 941 | GetPosition | resolved | double Drilling.Common.Interface.CPicoMotorService.GetPosition(Drilling.Common.Interface.ST_PICO_MOTOR_STATUS, int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:994 |
| 943 | Math.Abs | resolved | double System.Math.Abs(double) |
| 945 | SetStatus | resolved | void Drilling.Common.Interface.CPicoMotorService.SetStatus(int, Drilling.Common.Interface.ST_PICO_MOTOR_STATUS) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:988 |
| 945 | SetPosition | resolved | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS Drilling.Common.Interface.CPicoMotorService.SetPosition(Drilling.Common.Interface.ST_PICO_MOTOR_STATUS, int, double) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:1005 |
| 949 | GetSimulationStepDistance | resolved | double Drilling.Common.Interface.CPicoMotorService.GetSimulationStepDistance(Drilling.Common.Interface.ST_PICO_MOTOR_STATUS) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:762 |
| 950 | Math.Abs | resolved | double System.Math.Abs(double) |
| 950 | Math.Sign | resolved | int System.Math.Sign(double) |
| 951 | SetStatus | resolved | void Drilling.Common.Interface.CPicoMotorService.SetStatus(int, Drilling.Common.Interface.ST_PICO_MOTOR_STATUS) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:988 |
| 951 | SetPosition | resolved | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS Drilling.Common.Interface.CPicoMotorService.SetPosition(Drilling.Common.Interface.ST_PICO_MOTOR_STATUS, int, double) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:1005 |
| 952 | Task.Delay | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Delay(int, System.Threading.CancellationToken) |
| 957 | SetStatus | resolved | void Drilling.Common.Interface.CPicoMotorService.SetStatus(int, Drilling.Common.Interface.ST_PICO_MOTOR_STATUS) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:988 |
| 957 | GetStatus | resolved | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS Drilling.Common.Interface.CPicoMotorService.GetStatus(int) · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:417 |
| 963 | _motionTokens.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<int, System.Threading.CancellationTokenSource>.TryGetValue(int, out System.Threading.CancellationTokenSource) |
| 963 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 965 | _motionTokens.Remove | resolved | bool System.Collections.Generic.Dictionary<int, System.Threading.CancellationTokenSource>.Remove(int) |
| 966 | token.Dispose | resolved | void System.Threading.CancellationTokenSource.Dispose() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 913 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancelMotion(number) |
| 914 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancellationTokenSource.CreateLinkedTokenSource(cancellationToken) |
| 914 | local-declaration | 지역 변수를 선언합니다: var linked = CancellationTokenSource.CreateLinkedTokenSource(cancellationToken); |
| 914 | variable-initializer | 변수의 초기값을 지정합니다: linked = CancellationTokenSource.CreateLinkedTokenSource(cancellationToken) |
| 915 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_syncRoot) |
| 917 | assignment | 값을 대상에 대입합니다: _motionTokens[number] = linked |
| 920 | try | 예외 처리 범위입니다: try |
| 922 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetStatus(number) |
| 922 | local-declaration | 지역 변수를 선언합니다: var status = GetStatus(number); |
| 922 | variable-initializer | 변수의 초기값을 지정합니다: status = GetStatus(number) |
| 923 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetPosition(status, motorNo) |
| 923 | local-declaration | 지역 변수를 선언합니다: var start = GetPosition(status, motorNo); |
| 923 | variable-initializer | 변수의 초기값을 지정합니다: start = GetPosition(status, motorNo) |
| 924 | local-declaration | 지역 변수를 선언합니다: var target = command switch { EN_PICO_MOTOR_COMMAND.Home => CPicoMotor.StepToMillimeter(status.HomePosition), EN_PICO_MOTOR_COMMAND.MoveRelativeNegative => start - Math.Abs(parameter), EN_PICO_MOTOR_COMMAND.MoveRelativePositive => |
| 924 | switch-expression | 값별 결과식을 선택합니다: command switch { EN_PICO_MOTOR_COMMAND.Home => CPicoMotor.StepToMillimeter(status.HomePosition), EN_PICO_MOTOR_COMMAND.MoveRelativeNegative => start - Math.Abs(parameter), EN_PICO_MOTOR_COMMAND.MoveRelativePositive => start + Math |
| 924 | variable-initializer | 변수의 초기값을 지정합니다: target = command switch { EN_PICO_MOTOR_COMMAND.Home => CPicoMotor.StepToMillimeter(status.HomePosition), EN_PICO_MOTOR_COMMAND.MoveRelativeNegative => start - Math.Abs(parameter), EN_PICO_MOTOR_COMMAND.MoveRelativePositive => sta |
| 926 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CPicoMotor.StepToMillimeter(status.HomePosition) |
| 927 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(parameter) |
| 928 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(parameter) |
| 931 | local-declaration | 지역 변수를 선언합니다: var motionState = command switch { EN_PICO_MOTOR_COMMAND.Home => "HOME", EN_PICO_MOTOR_COMMAND.MoveAbsolute => "ABS MOVE", _ => "REL MOVE" }; |
| 931 | switch-expression | 값별 결과식을 선택합니다: command switch { EN_PICO_MOTOR_COMMAND.Home => "HOME", EN_PICO_MOTOR_COMMAND.MoveAbsolute => "ABS MOVE", _ => "REL MOVE" } |
| 931 | variable-initializer | 변수의 초기값을 지정합니다: motionState = command switch { EN_PICO_MOTOR_COMMAND.Home => "HOME", EN_PICO_MOTOR_COMMAND.MoveAbsolute => "ABS MOVE", _ => "REL MOVE" } |
| 937 | while | 조건을 먼저 확인하며 반복합니다: while (true) |
| 939 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: linked.Token.ThrowIfCancellationRequested() |
| 940 | assignment | 값을 대상에 대입합니다: status = GetStatus(number) |
| 940 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetStatus(number) |
| 941 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetPosition(status, motorNo) |
| 941 | local-declaration | 지역 변수를 선언합니다: var current = GetPosition(status, motorNo); |
| 941 | variable-initializer | 변수의 초기값을 지정합니다: current = GetPosition(status, motorNo) |
| 942 | local-declaration | 지역 변수를 선언합니다: var distance = target - current; |
| 942 | variable-initializer | 변수의 초기값을 지정합니다: distance = target - current |
| 943 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(distance) |
| 943 | if | 조건에 따라 분기합니다: if (Math.Abs(distance) <= 0.000001) |
| 945 | assignment | 값을 대상에 대입합니다: SelectedMotorNo = motorNo |
| 945 | assignment | 값을 대상에 대입합니다: MotionState = "IDLE" |
| 945 | assignment | 값을 대상에 대입합니다: UpdatedAt = DateTimeOffset.Now |
| 945 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetStatus(number, SetPosition(status, motorNo, target)with { SelectedMotorNo = motorNo, MotionState = "IDLE", UpdatedAt = DateTimeOffset.Now }) |
| 945 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetPosition(status, motorNo, target) |
| 946 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 949 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetSimulationStepDistance(status) |
| 949 | local-declaration | 지역 변수를 선언합니다: var stepDistance = GetSimulationStepDistance(status); |
| 949 | variable-initializer | 변수의 초기값을 지정합니다: stepDistance = GetSimulationStepDistance(status) |
| 950 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(distance) |
| 950 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sign(distance) |
| 950 | conditional-expression | 조건에 따라 결과식을 선택합니다: Math.Abs(distance) <= stepDistance ? target : current + (Math.Sign(distance) * stepDistance) |
| 950 | local-declaration | 지역 변수를 선언합니다: var position = Math.Abs(distance) <= stepDistance ? target : current + (Math.Sign(distance) * stepDistance); |
| 950 | variable-initializer | 변수의 초기값을 지정합니다: position = Math.Abs(distance) <= stepDistance ? target : current + (Math.Sign(distance) * stepDistance) |
| 951 | assignment | 값을 대상에 대입합니다: SelectedMotorNo = motorNo |
| 951 | assignment | 값을 대상에 대입합니다: MotionState = motionState |
| 951 | assignment | 값을 대상에 대입합니다: CommOk = true |
| 951 | assignment | 값을 대상에 대입합니다: UpdatedAt = DateTimeOffset.Now |
| 951 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetStatus(number, SetPosition(status, motorNo, position)with { SelectedMotorNo = motorNo, MotionState = motionState, CommOk = true, UpdatedAt = DateTimeOffset.Now }) |
| 951 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetPosition(status, motorNo, position) |
| 952 | await | 비동기 완료를 기다립니다: await Task.Delay(SimulationIntervalMs, linked.Token) |
| 952 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(SimulationIntervalMs, linked.Token) |
| 955 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) when (!cancellationToken.IsCancellationRequested) |
| 957 | assignment | 값을 대상에 대입합니다: MotionState = "IDLE" |
| 957 | assignment | 값을 대상에 대입합니다: UpdatedAt = DateTimeOffset.Now |
| 957 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetStatus(number, GetStatus(number)with { MotionState = "IDLE", UpdatedAt = DateTimeOffset.Now }) |
| 957 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetStatus(number) |
| 959 | finally | 종료 정리 구간입니다: finally |
| 961 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_syncRoot) |
| 963 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _motionTokens.TryGetValue(number, out var token) |
| 963 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(token, linked) |
| 963 | if | 조건에 따라 분기합니다: if (_motionTokens.TryGetValue(number, out var token) && ReferenceEquals(token, linked)) |
| 965 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _motionTokens.Remove(number) |
| 966 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.Dispose() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteSimulationPositionMove"]
 N0["L915 lock"]
 M -->|포함| N0
 N1["L920 try"]
 M -->|포함| N1
 N2["L924 switch-expression"]
 N1 -->|포함| N2
 N3["L931 switch-expression"]
 N1 -->|포함| N3
 N4["L937 while"]
 N1 -->|포함| N4
 N5["L943 if"]
 N4 -->|포함| N5
 N6["L955 catch"]
 N1 -->|포함| N6
 N7["L959 finally"]
 N1 -->|포함| N7
 N8["L961 lock"]
 N7 -->|포함| N8
 N9["L963 if"]
 N8 -->|포함| N9
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetSession` · L972–986

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:972–986](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L972-L986)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.CPicoMotorCommandSession Drilling.Common.Interface.CPicoMotorService.GetSession(int, bool) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Interface.CPicoMotorCommandSession |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:12615:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| number | int | None | False /  |
| requireConnected | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:596–596](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L596-L596) | GetSession | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:807–807](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L807-L807) | GetSession | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:822–822](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L822-L822) | GetSession | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 976 | _sessions.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<int, Drilling.Common.Interface.CPicoMotorCommandSession>.TryGetValue(int, out Drilling.Common.Interface.CPicoMotorCommandSession) |
| 978 | new CPicoMotorCommandSession | resolved | Drilling.Common.Interface.CPicoMotorCommandSession.CPicoMotorCommandSession() · Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:127 |
| 983 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 974 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_syncRoot) |
| 976 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _sessions.TryGetValue(number, out var session) |
| 976 | if | 조건에 따라 분기합니다: if (!_sessions.TryGetValue(number, out var session)) |
| 978 | assignment | 값을 대상에 대입합니다: session = new CPicoMotorCommandSession() |
| 978 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CPicoMotorCommandSession() |
| 979 | assignment | 값을 대상에 대입합니다: _sessions[number] = session |
| 982 | if | 조건에 따라 분기합니다: if (requireConnected && !session.IsConnected) |
| 983 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("PicoMotor is not connected.") |
| 983 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("PicoMotor is not connected."); |
| 984 | return | 호출자에게 값 또는 제어를 반환합니다: return session; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetSession"]
 N0["L974 lock"]
 M -->|포함| N0
 N1["L976 if"]
 N0 -->|포함| N1
 N2["L982 if"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetStatus` · L988–992

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:988–992](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L988-L992)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CPicoMotorService.SetStatus(int, Drilling.Common.Interface.ST_PICO_MOTOR_STATUS) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:12615:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| number | int | None | False /  |
| status | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:466–466](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L466-L466) | SetStatus | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:537–537](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L537-L537) | SetStatus | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:584–584](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L584-L584) | SetStatus | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:612–612](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L612-L612) | SetStatus | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:619–619](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L619-L619) | SetStatus | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:624–624](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L624-L624) | SetStatus | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:726–726](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L726-L726) | SetStatus | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:810–810](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L810-L810) | SetStatus | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:818–818](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L818-L818) | SetStatus | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:861–869](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L861-L869) | SetStatus | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:908–908](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L908-L908) | SetStatus | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:945–945](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L945-L945) | SetStatus | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:951–951](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L951-L951) | SetStatus | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:957–957](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L957-L957) | SetStatus | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 990 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_syncRoot) |
| 991 | assignment | 값을 대상에 대입합니다: _statuses[number] = status |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetStatus"]
 N0["L990 lock"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetPosition` · L994–1003

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:994–1003](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L994-L1003)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Interface.CPicoMotorService.GetPosition(Drilling.Common.Interface.ST_PICO_MOTOR_STATUS, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:12615:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| status | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS | None | False /  |
| motorNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:700–700](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L700-L700) | GetPosition | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:713–713](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L713-L713) | GetPosition | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:875–875](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L875-L875) | GetPosition | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:923–923](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L923-L923) | GetPosition | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:941–941](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L941-L941) | GetPosition | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 996 | return | 호출자에게 값 또는 제어를 반환합니다: return motorNo switch { 1 => status.Motor1Position, 2 => status.Motor2Position, 3 => status.Motor3Position, _ => status.Motor4Position }; |
| 996 | switch-expression | 값별 결과식을 선택합니다: motorNo switch { 1 => status.Motor1Position, 2 => status.Motor2Position, 3 => status.Motor3Position, _ => status.Motor4Position } |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetPosition"]
 N0["L996 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetPosition` · L1005–1026

[Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:1005–1026](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L1005-L1026)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS Drilling.Common.Interface.CPicoMotorService.SetPosition(Drilling.Common.Interface.ST_PICO_MOTOR_STATUS, int, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS |
| 소속 타입 | source:Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:12615:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| status | Drilling.Common.Interface.ST_PICO_MOTOR_STATUS | None | False /  |
| motorNo | int | None | False /  |
| value | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:717–717](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L717-L717) | SetPosition | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:723–723](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L723-L723) | SetPosition | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:894–894](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L894-L894) | SetPosition | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:895–895](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L895-L895) | SetPosition | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:896–896](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L896-L896) | SetPosition | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:897–897](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L897-L897) | SetPosition | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:898–898](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L898-L898) | SetPosition | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:899–899](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L899-L899) | SetPosition | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:945–945](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L945-L945) | SetPosition | False |
| [Drilling.Common/Interface/PicoMotor/CPicoMotor.cs:951–951](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs#L951-L951) | SetPosition | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1007 | return | 호출자에게 값 또는 제어를 반환합니다: return motorNo switch { 1 => status with { Motor1Position = value }, 2 => status with { Motor2Position = value }, 3 => status with { Motor3Position = value }, _ => status with { Motor4Position = value } }; |
| 1007 | switch-expression | 값별 결과식을 선택합니다: motorNo switch { 1 => status with { Motor1Position = value }, 2 => status with { Motor2Position = value }, 3 => status with { Motor3Position = value }, _ => status with { Motor4Position = value } } |
| 1011 | assignment | 값을 대상에 대입합니다: Motor1Position = value |
| 1015 | assignment | 값을 대상에 대입합니다: Motor2Position = value |
| 1019 | assignment | 값을 대상에 대입합니다: Motor3Position = value |
| 1023 | assignment | 값을 대상에 대입합니다: Motor4Position = value |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetPosition"]
 N0["L1007 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/Drilling.Common/Interface/PicoMotor/CPicoMotor.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
