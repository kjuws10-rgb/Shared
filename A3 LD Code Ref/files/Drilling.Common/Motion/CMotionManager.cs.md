# Drilling.Common/Motion/CMotionManager.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9 |
| 원본 SHA256 | ac8c60ee4133a69466ddba22813489d76b9456cabcb5bb2e99015d94ad9e770c |
| 파일 분류 | code |
| 원본 크기/행 | 80,646 bytes / 1,824 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs) |

## 파일의 역할과 읽는 순서

모션 인터페이스·제어 명령을 정의하거나 전달합니다. 문서 생성 과정에서는 축이나 장비를 움직이지 않았습니다.

![파일 관계도](../../../diagrams/files/4dedea330818cbc8c94c.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CMotionManager | ClassDeclaration | 13–1180 | CMotionManager |
| ST_PRE_CHECK_IO | RecordDeclaration | 1136–1136 | ST_PRE_CHECK_IO |
| ST_AXIS_STATE | ClassDeclaration | 1137–1166 | ST_AXIS_STATE |
| ST_IO_STATE | ClassDeclaration | 1168–1179 | ST_IO_STATE |
| EN_MANUAL_STAGE_AXIS | EnumDeclaration | 1182–1186 | EN_MANUAL_STAGE_AXIS |
| ST_MANUAL_STAGE_SIMULATION_AXIS | RecordDeclaration | 1188–1191 | ST_MANUAL_STAGE_SIMULATION_AXIS |
| CManualStageMotionSimulation | ClassDeclaration | 1194–1398 | CManualStageMotionSimulation |
| AxisState | ClassDeclaration | 1358–1366 | AxisState |
| MotionLease | ClassDeclaration | 1368–1397 | MotionLease: IDisposable |
| CMotionControllerTypeAttribute | ClassDeclaration | 1400–1409 | CMotionControllerTypeAttribute: Attribute |
| CMotionController | ClassDeclaration | 1411–1680 | CMotionController |
| EN_MOTION_COMMAND | EnumDeclaration | 1682–1696 | EN_MOTION_COMMAND |
| ST_IO_STATUS | RecordDeclaration | 1698–1698 | ST_IO_STATUS |
| ST_IO_DATA | RecordDeclaration | 1699–1699 | ST_IO_DATA |
| ST_MOTOR_AXIS_STATUS | RecordDeclaration | 1700–1717 | ST_MOTOR_AXIS_STATUS |
| ST_MOTOR_DATA | RecordDeclaration | 1718–1758 | ST_MOTOR_DATA |
| ST_MOTION_STATION_STATUS | RecordDeclaration | 1759–1759 | ST_MOTION_STATION_STATUS |
| ST_MOTION_CONTROLLER_STATUS | RecordDeclaration | 1760–1760 | ST_MOTION_CONTROLLER_STATUS |
| ST_MOTION_ABS_MOVE_REQUEST | RecordDeclaration | 1761–1761 | ST_MOTION_ABS_MOVE_REQUEST |
| CMotorFileBase | ClassDeclaration | 1762–1765 | CMotorFileBase |
| CTrapezoidalMotion | ClassDeclaration | 1768–1823 | CTrapezoidalMotion |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| DefaultControllerName | FieldDeclaration | L15–15 | string Drilling.Common.Motion.CMotionManager.DefaultControllerName |
| MotionControllerTypes | FieldDeclaration | L16–16 | System.Collections.Generic.IReadOnlyDictionary<string, System.Type> Drilling.Common.Motion.CMotionManager.MotionControllerTypes |
| _interfaceManager | FieldDeclaration | L17–17 | Drilling.Common.Interface.CInterfaceManager? Drilling.Common.Motion.CMotionManager._interfaceManager |
| _motors | FieldDeclaration | L18–18 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA> Drilling.Common.Motion.CMotionManager._motors |
| _axisData | FieldDeclaration | L19–19 | System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.ST_MOTOR_DATA> Drilling.Common.Motion.CMotionManager._axisData |
| _axes | FieldDeclaration | L20–20 | System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE> Drilling.Common.Motion.CMotionManager._axes |
| _io | FieldDeclaration | L21–21 | System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionManager.ST_IO_STATE> Drilling.Common.Motion.CMotionManager._io |
| _controllers | FieldDeclaration | L22–22 | System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionController> Drilling.Common.Motion.CMotionManager._controllers |
| _simulationMode | FieldDeclaration | L23–23 | bool Drilling.Common.Motion.CMotionManager._simulationMode |
| .ctor | ConstructorDeclaration | L24–26 | Drilling.Common.Motion.CMotionManager.CMotionManager(bool) |
| .ctor | ConstructorDeclaration | L28–71 | Drilling.Common.Motion.CMotionManager.CMotionManager(Drilling.Common.Interface.CInterfaceManager?, System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA>?, System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_IO_DATA>?, bool) |
| IsUse | LocalFunctionStatement | L33–36 | bool IsUse(Drilling.Common.Motion.ST_MOTOR_DATA) |
| SelectDictionaryKey | LocalFunctionStatement | L38–41 | string SelectDictionaryKey(Drilling.Common.Motion.ST_MOTOR_DATA) |
| SelectAxisControllerRequest | LocalFunctionStatement | L46–49 | (string DevType, int DevNo) SelectAxisControllerRequest(Drilling.Common.Motion.ST_MOTOR_DATA) |
| SelectIoControllerRequest | LocalFunctionStatement | L51–54 | (string DevType, int DevNo) SelectIoControllerRequest(Drilling.Common.Motion.CMotionManager.ST_IO_STATE) |
| SelectGroupKey | LocalFunctionStatement | L56–59 | string SelectGroupKey((string DevType, int DevNo)) |
| IsSimulation | PropertyDeclaration | L73–84 | bool Drilling.Common.Motion.CMotionManager.IsSimulation |
| get_IsSimulation | GetAccessorDeclaration | L75–83 | bool Drilling.Common.Motion.CMotionManager.IsSimulation.get |
| MatchesItem | LocalFunctionStatement | L77–80 | bool MatchesItem(Drilling.Common.Motion.CMotionController) |
| SetSimulationMode | MethodDeclaration | L86–94 | void Drilling.Common.Motion.CMotionManager.SetSimulationMode(bool) |
| Initialize | MethodDeclaration | L96–124 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.Initialize(System.Threading.CancellationToken) |
| SelectGroupKey | LocalFunctionStatement | L99–102 | string SelectGroupKey(Drilling.Common.Motion.ST_MOTOR_DATA) |
| Destroy | MethodDeclaration | L126–133 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.Destroy(System.Threading.CancellationToken) |
| RefreshStatus | MethodDeclaration | L135–144 | void Drilling.Common.Motion.CMotionManager.RefreshStatus(System.Threading.CancellationToken) |
| GetAxisStatus | MethodDeclaration | L146–151 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS> Drilling.Common.Motion.CMotionManager.GetAxisStatus(System.Threading.CancellationToken) |
| GetAxisStatusAsync | MethodDeclaration | L153–172 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS>> Drilling.Common.Motion.CMotionManager.GetAxisStatusAsync(System.Threading.CancellationToken) |
| GetCachedAxisStatus | MethodDeclaration | L174–205 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS> Drilling.Common.Motion.CMotionManager.GetCachedAxisStatus() |
| SelectDisplayOrder | LocalFunctionStatement | L177–180 | int SelectDisplayOrder(Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE) |
| BuildMotor | LocalFunctionStatement | L182–201 | Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS BuildMotor(Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE) |
| GetIoStatus | MethodDeclaration | L207–222 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_IO_STATUS> Drilling.Common.Motion.CMotionManager.GetIoStatus(System.Threading.CancellationToken) |
| SelectDisplayOrder | LocalFunctionStatement | L210–213 | int SelectDisplayOrder(Drilling.Common.Motion.CMotionManager.ST_IO_STATE) |
| BuildIo | LocalFunctionStatement | L215–218 | Drilling.Common.Motion.ST_IO_STATUS BuildIo(Drilling.Common.Motion.CMotionManager.ST_IO_STATE) |
| GetStationStatus | MethodDeclaration | L224–280 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTION_STATION_STATUS> Drilling.Common.Motion.CMotionManager.GetStationStatus(System.Threading.CancellationToken) |
| SelectAxisId | LocalFunctionStatement | L227–230 | string SelectAxisId(Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS) |
| SelectValue | LocalFunctionStatement | L233–236 | string SelectValue(Drilling.Common.Motion.ST_MOTOR_DATA) |
| SelectKey | LocalFunctionStatement | L238–241 | string SelectKey(System.Linq.IGrouping<string, Drilling.Common.Motion.ST_MOTOR_DATA>) |
| SelectMotor | LocalFunctionStatement | L243–246 | Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS? SelectMotor(Drilling.Common.Motion.ST_MOTOR_DATA) |
| MatchesMotor | LocalFunctionStatement | L248–251 | bool MatchesMotor(Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?) |
| SelectAxisId2 | LocalFunctionStatement | L253–256 | string SelectAxisId2(Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS) |
| SelectSystem | LocalFunctionStatement | L258–261 | string SelectSystem(Drilling.Common.Motion.ST_MOTOR_DATA) |
| MatchesItem | LocalFunctionStatement | L263–266 | bool MatchesItem(string) |
| IsAlarmOn | LocalFunctionStatement | L268–271 | bool IsAlarmOn(Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS) |
| BuildMOTION_STATION_STATUS | LocalFunctionStatement | L273–277 | Drilling.Common.Motion.ST_MOTION_STATION_STATUS BuildMOTION_STATION_STATUS(System.Linq.IGrouping<string, Drilling.Common.Motion.ST_MOTOR_DATA>) |
| GetControllerStatus | MethodDeclaration | L282–320 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS>> Drilling.Common.Motion.CMotionManager.GetControllerStatus(System.Threading.CancellationToken) |
| SelectValue | LocalFunctionStatement | L285–288 | string SelectValue(Drilling.Common.Motion.ST_MOTOR_DATA) |
| SelectItem | LocalFunctionStatement | L290–293 | string SelectItem(Drilling.Common.Motion.ST_MOTOR_DATA) |
| SelectAxis | LocalFunctionStatement | L295–298 | string SelectAxis(string) |
| BuildMOTION_CONTROLLER_STATUS | LocalFunctionStatement | L300–306 | Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS BuildMOTION_CONTROLLER_STATUS(System.Linq.IGrouping<string, Drilling.Common.Motion.ST_MOTOR_DATA>) |
| SelectDevType | LocalFunctionStatement | L308–311 | string SelectDevType(Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS) |
| SelectDevNo | LocalFunctionStatement | L313–316 | int SelectDevNo(Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS) |
| MoveAxis | MethodDeclaration | L322–325 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.MoveAxis(string, double, System.Threading.CancellationToken) |
| ServoOn | MethodDeclaration | L327–330 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.ServoOn(string, System.Threading.CancellationToken) |
| ServoOff | MethodDeclaration | L332–335 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.ServoOff(string, System.Threading.CancellationToken) |
| Home | MethodDeclaration | L337–340 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.Home(string, System.Threading.CancellationToken) |
| Move | MethodDeclaration | L342–345 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.Move(string, double, System.Threading.CancellationToken) |
| MoveRel | MethodDeclaration | L347–350 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.MoveRel(string, double, System.Threading.CancellationToken) |
| Stop | MethodDeclaration | L352–355 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.Stop(string, System.Threading.CancellationToken) |
| ResetAlarm | MethodDeclaration | L357–360 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.ResetAlarm(string, System.Threading.CancellationToken) |
| ExecuteAxisCommand | MethodDeclaration | L362–397 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.ExecuteAxisCommand(string, Drilling.Common.Motion.EN_MOTION_COMMAND, double, System.Threading.CancellationToken, double?) |
| StopMotion | MethodDeclaration | L399–402 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.StopMotion(string, System.Threading.CancellationToken) |
| SetOutput | MethodDeclaration | L404–425 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.SetOutput(string, bool, System.Threading.CancellationToken) |
| ExecuteMotionCommand | MethodDeclaration | L427–438 | System.Threading.Tasks.Task<Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT> Drilling.Common.Motion.CMotionManager.ExecuteMotionCommand(string, Drilling.Common.Motion.EN_MOTION_COMMAND, double, System.Threading.CancellationToken, double?) |
| ExecuteAbsoluteMoves | MethodDeclaration | L440–517 | System.Threading.Tasks.Task<Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT> Drilling.Common.Motion.CMotionManager.ExecuteAbsoluteMoves(System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTION_ABS_MOVE_REQUEST>, System.Threading.CancellationToken) |
| SelectAxisId | LocalFunctionStatement | L451–454 | string SelectAxisId(Drilling.Common.Motion.ST_MOTION_ABS_MOVE_REQUEST) |
| SetOutputCommand | MethodDeclaration | L519–532 | System.Threading.Tasks.Task<Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT> Drilling.Common.Motion.CMotionManager.SetOutputCommand(string, bool, System.Threading.CancellationToken) |
| GetMotionController | MethodDeclaration | L534–537 | Drilling.Common.Motion.CMotionController? Drilling.Common.Motion.CMotionManager.GetMotionController(string, int) |
| IsAxisSimulation | MethodDeclaration | L539–542 | bool Drilling.Common.Motion.CMotionManager.IsAxisSimulation(Drilling.Common.Motion.ST_MOTOR_DATA) |
| StopStartedAxes | MethodDeclaration | L544–565 | System.Threading.Tasks.Task<System.AggregateException?> Drilling.Common.Motion.CMotionManager.StopStartedAxes(System.Collections.Generic.IReadOnlyList<string>) |
| RefreshAxisStatus | MethodDeclaration | L567–585 | void Drilling.Common.Motion.CMotionManager.RefreshAxisStatus(System.Threading.CancellationToken) |
| ApplyPolledAxisStatus | MethodDeclaration | L587–595 | void Drilling.Common.Motion.CMotionManager.ApplyPolledAxisStatus(Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.CMotionController, Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?) |
| ApplyAxisStatus | MethodDeclaration | L597–617 | void Drilling.Common.Motion.CMotionManager.ApplyAxisStatus(Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS) |
| UpdateSimulatedAxisPositions | MethodDeclaration | L619–631 | void Drilling.Common.Motion.CMotionManager.UpdateSimulatedAxisPositions() |
| UpdateSimulatedAxisPosition | MethodDeclaration | L633–675 | void Drilling.Common.Motion.CMotionManager.UpdateSimulatedAxisPosition(Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE, long) |
| MarkAxisAlarm | MethodDeclaration | L677–684 | void Drilling.Common.Motion.CMotionManager.MarkAxisAlarm(string) |
| CreateMotionController | MethodDeclaration | L686–695 | Drilling.Common.Motion.CMotionController? Drilling.Common.Motion.CMotionManager.CreateMotionController(string, int) |
| ValidateAxisCommand | MethodDeclaration | L697–721 | void Drilling.Common.Motion.CMotionManager.ValidateAxisCommand(Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE, Drilling.Common.Motion.EN_MOTION_COMMAND, double, double?) |
| ValidateAxisCommandParameters | MethodDeclaration | L723–744 | void Drilling.Common.Motion.CMotionManager.ValidateAxisCommandParameters(Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.EN_MOTION_COMMAND, double, double?) |
| ValidatePreCheckIo | MethodDeclaration | L746–761 | void Drilling.Common.Motion.CMotionManager.ValidatePreCheckIo(Drilling.Common.Motion.ST_MOTOR_DATA) |
| SplitPreCheckIo | MethodDeclaration | L763–772 | System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CMotionManager.ST_PRE_CHECK_IO> Drilling.Common.Motion.CMotionManager.SplitPreCheckIo(string) |
| ApplyAxisCommand | MethodDeclaration | L774–850 | void Drilling.Common.Motion.CMotionManager.ApplyAxisCommand(string, Drilling.Common.Motion.EN_MOTION_COMMAND, double, double, bool) |
| UpdateAxisPosition | MethodDeclaration | L852–860 | void Drilling.Common.Motion.CMotionManager.UpdateAxisPosition(Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE, double) |
| NormalizeMotors | MethodDeclaration | L862–871 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA> Drilling.Common.Motion.CMotionManager.NormalizeMotors(System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA>?) |
| ShouldIncludeItem | LocalFunctionStatement | L864–867 | bool ShouldIncludeItem(Drilling.Common.Motion.ST_MOTOR_DATA) |
| CreateAxes | MethodDeclaration | L873–892 | System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE> Drilling.Common.Motion.CMotionManager.CreateAxes(System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA>) |
| IsUse | LocalFunctionStatement | L875–878 | bool IsUse(Drilling.Common.Motion.ST_MOTOR_DATA) |
| BuildAxis | LocalFunctionStatement | L880–884 | Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE BuildAxis(Drilling.Common.Motion.ST_MOTOR_DATA) |
| SelectAxisId | LocalFunctionStatement | L886–889 | string SelectAxisId(Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE) |
| CreateDefaultMotorData | MethodDeclaration | L894–897 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA> Drilling.Common.Motion.CMotionManager.CreateDefaultMotorData() |
| Motor | MethodDeclaration | L899–943 | Drilling.Common.Motion.ST_MOTOR_DATA Drilling.Common.Motion.CMotionManager.Motor(string, int, string, double, string) |
| GetInitialPosition | MethodDeclaration | L945–960 | double Drilling.Common.Motion.CMotionManager.GetInitialPosition(string) |
| NormalizeAxisId | MethodDeclaration | L962–965 | string Drilling.Common.Motion.CMotionManager.NormalizeAxisId(string) |
| NormalizeAddress | MethodDeclaration | L967–970 | string Drilling.Common.Motion.CMotionManager.NormalizeAddress(string) |
| GetIoChannelOrThrow | MethodDeclaration | L972–1020 | Drilling.Common.Motion.CMotionManager.ST_IO_STATE Drilling.Common.Motion.CMotionManager.GetIoChannelOrThrow(string) |
| ShouldIncludeItem | LocalFunctionStatement | L986–989 | bool ShouldIncludeItem(Drilling.Common.Motion.CMotionManager.ST_IO_STATE) |
| ShouldIncludeIo | LocalFunctionStatement | L998–1001 | bool ShouldIncludeIo(Drilling.Common.Motion.CMotionManager.ST_IO_STATE) |
| SelectDisplayOrder | LocalFunctionStatement | L1014–1017 | int SelectDisplayOrder(Drilling.Common.Motion.CMotionManager.ST_IO_STATE) |
| FormatIoReference | MethodDeclaration | L1022–1025 | string Drilling.Common.Motion.CMotionManager.FormatIoReference(Drilling.Common.Motion.CMotionManager.ST_IO_STATE) |
| NormalizeIoName | MethodDeclaration | L1027–1042 | string Drilling.Common.Motion.CMotionManager.NormalizeIoName(string) |
| SelectItem | LocalFunctionStatement | L1029–1032 | char SelectItem(char) |
| CreateIo | MethodDeclaration | L1044–1072 | System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionManager.ST_IO_STATE> Drilling.Common.Motion.CMotionManager.CreateIo(System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_IO_DATA>?) |
| IsUse | LocalFunctionStatement | L1046–1049 | bool IsUse(Drilling.Common.Motion.ST_IO_DATA) |
| BuildIo | LocalFunctionStatement | L1051–1064 | Drilling.Common.Motion.CMotionManager.ST_IO_STATE BuildIo(Drilling.Common.Motion.ST_IO_DATA) |
| SelectId | LocalFunctionStatement | L1066–1069 | string SelectId(Drilling.Common.Motion.CMotionManager.ST_IO_STATE) |
| NormalizeStationName | MethodDeclaration | L1074–1077 | string Drilling.Common.Motion.CMotionManager.NormalizeStationName(string) |
| GetControllerKey | MethodDeclaration | L1079–1082 | string Drilling.Common.Motion.CMotionManager.GetControllerKey(string, int) |
| LoadMotionControllerTypes | MethodDeclaration | L1084–1092 | System.Collections.Generic.IReadOnlyDictionary<string, System.Type> Drilling.Common.Motion.CMotionManager.LoadMotionControllerTypes() |
| ShouldIncludeItem | LocalFunctionStatement | L1086–1089 | bool ShouldIncludeItem(System.Type) |
| CreateMotionControllerNotRegisteredException | MethodDeclaration | L1094–1097 | System.InvalidOperationException Drilling.Common.Motion.CMotionManager.CreateMotionControllerNotRegisteredException(string, int) |
| NormalizeControllerName | MethodDeclaration | L1099–1102 | string Drilling.Common.Motion.CMotionManager.NormalizeControllerName(string) |
| FormatMotionCommand | MethodDeclaration | L1104–1118 | string Drilling.Common.Motion.CMotionManager.FormatMotionCommand(Drilling.Common.Motion.EN_MOTION_COMMAND) |
| FormatAggregateException | MethodDeclaration | L1120–1129 | string Drilling.Common.Motion.CMotionManager.FormatAggregateException(System.AggregateException) |
| IsOnText | MethodDeclaration | L1131–1134 | bool Drilling.Common.Motion.CMotionManager.IsOnText(string) |
| AxisId | PropertyDeclaration | L1151–1151 | string Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.AxisId |
| get_AxisId | GetAccessorDeclaration | L1151–1151 | string Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.AxisId.get |
| Name | PropertyDeclaration | L1152–1152 | string Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.Name |
| get_Name | GetAccessorDeclaration | L1152–1152 | string Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.Name.get |
| CurrentPosition | PropertyDeclaration | L1153–1153 | double Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.CurrentPosition |
| get_CurrentPosition | GetAccessorDeclaration | L1153–1153 | double Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.CurrentPosition.get |
| set_CurrentPosition | SetAccessorDeclaration | L1153–1153 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.CurrentPosition.set |
| TargetPosition | PropertyDeclaration | L1154–1154 | double Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.TargetPosition |
| get_TargetPosition | GetAccessorDeclaration | L1154–1154 | double Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.TargetPosition.get |
| set_TargetPosition | SetAccessorDeclaration | L1154–1154 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.TargetPosition.set |
| CommandPosition | PropertyDeclaration | L1155–1155 | double Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.CommandPosition |
| get_CommandPosition | GetAccessorDeclaration | L1155–1155 | double Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.CommandPosition.get |
| set_CommandPosition | SetAccessorDeclaration | L1155–1155 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.CommandPosition.set |
| FeedbackVelocity | PropertyDeclaration | L1156–1156 | double Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.FeedbackVelocity |
| get_FeedbackVelocity | GetAccessorDeclaration | L1156–1156 | double Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.FeedbackVelocity.get |
| set_FeedbackVelocity | SetAccessorDeclaration | L1156–1156 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.FeedbackVelocity.set |
| FeedbackAcceleration | PropertyDeclaration | L1157–1157 | double Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.FeedbackAcceleration |
| get_FeedbackAcceleration | GetAccessorDeclaration | L1157–1157 | double Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.FeedbackAcceleration.get |
| set_FeedbackAcceleration | SetAccessorDeclaration | L1157–1157 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.FeedbackAcceleration.set |
| SimulationLastTimestamp | PropertyDeclaration | L1158–1158 | long Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.SimulationLastTimestamp |
| get_SimulationLastTimestamp | GetAccessorDeclaration | L1158–1158 | long Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.SimulationLastTimestamp.get |
| set_SimulationLastTimestamp | SetAccessorDeclaration | L1158–1158 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.SimulationLastTimestamp.set |
| ServoOn | PropertyDeclaration | L1159–1159 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.ServoOn |
| get_ServoOn | GetAccessorDeclaration | L1159–1159 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.ServoOn.get |
| set_ServoOn | SetAccessorDeclaration | L1159–1159 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.ServoOn.set |
| HomeCompleted | PropertyDeclaration | L1160–1160 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.HomeCompleted |
| get_HomeCompleted | GetAccessorDeclaration | L1160–1160 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.HomeCompleted.get |
| set_HomeCompleted | SetAccessorDeclaration | L1160–1160 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.HomeCompleted.set |
| LimitPlusOn | PropertyDeclaration | L1161–1161 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.LimitPlusOn |
| get_LimitPlusOn | GetAccessorDeclaration | L1161–1161 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.LimitPlusOn.get |
| set_LimitPlusOn | SetAccessorDeclaration | L1161–1161 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.LimitPlusOn.set |
| LimitMinusOn | PropertyDeclaration | L1162–1162 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.LimitMinusOn |
| get_LimitMinusOn | GetAccessorDeclaration | L1162–1162 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.LimitMinusOn.get |
| set_LimitMinusOn | SetAccessorDeclaration | L1162–1162 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.LimitMinusOn.set |
| AlarmOn | PropertyDeclaration | L1163–1163 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.AlarmOn |
| get_AlarmOn | GetAccessorDeclaration | L1163–1163 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.AlarmOn.get |
| set_AlarmOn | SetAccessorDeclaration | L1163–1163 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.AlarmOn.set |
| StatusOffline | PropertyDeclaration | L1164–1164 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.StatusOffline |
| get_StatusOffline | GetAccessorDeclaration | L1164–1164 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.StatusOffline.get |
| set_StatusOffline | SetAccessorDeclaration | L1164–1164 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.StatusOffline.set |
| DisplayOrder | PropertyDeclaration | L1165–1165 | int Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.DisplayOrder |
| get_DisplayOrder | GetAccessorDeclaration | L1165–1165 | int Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.DisplayOrder.get |
| Id | PropertyDeclaration | L1170–1170 | string Drilling.Common.Motion.CMotionManager.ST_IO_STATE.Id |
| get_Id | GetAccessorDeclaration | L1170–1170 | string Drilling.Common.Motion.CMotionManager.ST_IO_STATE.Id.get |
| Address | PropertyDeclaration | L1171–1171 | string Drilling.Common.Motion.CMotionManager.ST_IO_STATE.Address |
| get_Address | GetAccessorDeclaration | L1171–1171 | string Drilling.Common.Motion.CMotionManager.ST_IO_STATE.Address.get |
| Name | PropertyDeclaration | L1172–1172 | string Drilling.Common.Motion.CMotionManager.ST_IO_STATE.Name |
| get_Name | GetAccessorDeclaration | L1172–1172 | string Drilling.Common.Motion.CMotionManager.ST_IO_STATE.Name.get |
| IsOn | PropertyDeclaration | L1173–1173 | bool Drilling.Common.Motion.CMotionManager.ST_IO_STATE.IsOn |
| get_IsOn | GetAccessorDeclaration | L1173–1173 | bool Drilling.Common.Motion.CMotionManager.ST_IO_STATE.IsOn.get |
| set_IsOn | SetAccessorDeclaration | L1173–1173 | void Drilling.Common.Motion.CMotionManager.ST_IO_STATE.IsOn.set |
| IsOutput | PropertyDeclaration | L1174–1174 | bool Drilling.Common.Motion.CMotionManager.ST_IO_STATE.IsOutput |
| get_IsOutput | GetAccessorDeclaration | L1174–1174 | bool Drilling.Common.Motion.CMotionManager.ST_IO_STATE.IsOutput.get |
| DevType | PropertyDeclaration | L1175–1175 | string Drilling.Common.Motion.CMotionManager.ST_IO_STATE.DevType |
| get_DevType | GetAccessorDeclaration | L1175–1175 | string Drilling.Common.Motion.CMotionManager.ST_IO_STATE.DevType.get |
| DevNo | PropertyDeclaration | L1176–1176 | int Drilling.Common.Motion.CMotionManager.ST_IO_STATE.DevNo |
| get_DevNo | GetAccessorDeclaration | L1176–1176 | int Drilling.Common.Motion.CMotionManager.ST_IO_STATE.DevNo.get |
| DisplayOrder | PropertyDeclaration | L1177–1177 | int Drilling.Common.Motion.CMotionManager.ST_IO_STATE.DisplayOrder |
| get_DisplayOrder | GetAccessorDeclaration | L1177–1177 | int Drilling.Common.Motion.CMotionManager.ST_IO_STATE.DisplayOrder.get |
| Description | PropertyDeclaration | L1178–1178 | string Drilling.Common.Motion.CMotionManager.ST_IO_STATE.Description |
| get_Description | GetAccessorDeclaration | L1178–1178 | string Drilling.Common.Motion.CMotionManager.ST_IO_STATE.Description.get |
| StageY | EnumMemberDeclaration | L1184–1184 | Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS.StageY |
| ReviewX | EnumMemberDeclaration | L1185–1185 | Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS.ReviewX |
| IsMoving | PropertyDeclaration | L1190–1190 | bool Drilling.Common.Motion.ST_MANUAL_STAGE_SIMULATION_AXIS.IsMoving |
| get_IsMoving | GetAccessorDeclaration | L1190–1190 | bool Drilling.Common.Motion.ST_MANUAL_STAGE_SIMULATION_AXIS.IsMoving.get |
| set_IsMoving | InitAccessorDeclaration | L1190–1190 | void Drilling.Common.Motion.ST_MANUAL_STAGE_SIMULATION_AXIS.IsMoving.init |
| MoveSpeed | FieldDeclaration | L1196–1196 | double Drilling.Common.Motion.CManualStageMotionSimulation.MoveSpeed |
| _sync | FieldDeclaration | L1197–1197 | object Drilling.Common.Motion.CManualStageMotionSimulation._sync |
| _clock | FieldDeclaration | L1198–1198 | System.Func<double> Drilling.Common.Motion.CManualStageMotionSimulation._clock |
| _axes | FieldDeclaration | L1199–1203 | System.Collections.Generic.Dictionary<Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, Drilling.Common.Motion.CManualStageMotionSimulation.AxisState> Drilling.Common.Motion.CManualStageMotionSimulation._axes |
| _updatedAt | FieldDeclaration | L1204–1204 | double? Drilling.Common.Motion.CManualStageMotionSimulation._updatedAt |
| _lease | FieldDeclaration | L1205–1205 | Drilling.Common.Motion.CManualStageMotionSimulation.MotionLease? Drilling.Common.Motion.CManualStageMotionSimulation._lease |
| IsReserved | PropertyDeclaration | L1206–1213 | bool Drilling.Common.Motion.CManualStageMotionSimulation.IsReserved |
| get_IsReserved | GetAccessorDeclaration | L1208–1212 | bool Drilling.Common.Motion.CManualStageMotionSimulation.IsReserved.get |
| AcquireExclusiveMotion | MethodDeclaration | L1215–1224 | Drilling.Common.Motion.CManualStageMotionSimulation.MotionLease Drilling.Common.Motion.CManualStageMotionSimulation.AcquireExclusiveMotion(bool) |
| GetSnapshot | MethodDeclaration | L1226–1233 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MANUAL_STAGE_SIMULATION_AXIS> Drilling.Common.Motion.CManualStageMotionSimulation.GetSnapshot() |
| Move | MethodDeclaration | L1235–1235 | void Drilling.Common.Motion.CManualStageMotionSimulation.Move(Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, double, bool, double) |
| MoveCore | MethodDeclaration | L1236–1258 | void Drilling.Common.Motion.CManualStageMotionSimulation.MoveCore(Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, double, bool, double, Drilling.Common.Motion.CManualStageMotionSimulation.MotionLease?, double?) |
| StartJog | MethodDeclaration | L1260–1278 | void Drilling.Common.Motion.CManualStageMotionSimulation.StartJog(Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, int) |
| Stop | MethodDeclaration | L1280–1292 | void Drilling.Common.Motion.CManualStageMotionSimulation.Stop() |
| StopJog | MethodDeclaration | L1294–1302 | void Drilling.Common.Motion.CManualStageMotionSimulation.StopJog() |
| Stop | MethodDeclaration | L1304–1313 | void Drilling.Common.Motion.CManualStageMotionSimulation.Stop(Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS) |
| Advance | MethodDeclaration | L1315–1356 | void Drilling.Common.Motion.CManualStageMotionSimulation.Advance() |
| Position | FieldDeclaration | L1360–1360 | double Drilling.Common.Motion.CManualStageMotionSimulation.AxisState.Position |
| Speed | FieldDeclaration | L1361–1361 | double Drilling.Common.Motion.CManualStageMotionSimulation.AxisState.Speed |
| Target | FieldDeclaration | L1362–1362 | double? Drilling.Common.Motion.CManualStageMotionSimulation.AxisState.Target |
| Profile | FieldDeclaration | L1363–1363 | Drilling.Common.Motion.CTrapezoidalMotion? Drilling.Common.Motion.CManualStageMotionSimulation.AxisState.Profile |
| ProfileStart | FieldDeclaration | L1364–1364 | double Drilling.Common.Motion.CManualStageMotionSimulation.AxisState.ProfileStart |
| ProfileOrigin | FieldDeclaration | L1365–1365 | double Drilling.Common.Motion.CManualStageMotionSimulation.AxisState.ProfileOrigin |
| _owner | FieldDeclaration | L1370–1370 | Drilling.Common.Motion.CManualStageMotionSimulation Drilling.Common.Motion.CManualStageMotionSimulation.MotionLease._owner |
| .ctor | ConstructorDeclaration | L1371–1371 | Drilling.Common.Motion.CManualStageMotionSimulation.MotionLease.MotionLease(Drilling.Common.Motion.CManualStageMotionSimulation) |
| Move | MethodDeclaration | L1372–1372 | void Drilling.Common.Motion.CManualStageMotionSimulation.MotionLease.Move(Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, double, double, double?) |
| SetReportedPosition | MethodDeclaration | L1374–1389 | void Drilling.Common.Motion.CManualStageMotionSimulation.MotionLease.SetReportedPosition(Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, double) |
| Dispose | MethodDeclaration | L1391–1396 | void Drilling.Common.Motion.CManualStageMotionSimulation.MotionLease.Dispose() |
| ControllerNames | PropertyDeclaration | L1403–1403 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Motion.CMotionControllerTypeAttribute.ControllerNames |
| get_ControllerNames | GetAccessorDeclaration | L1403–1403 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Motion.CMotionControllerTypeAttribute.ControllerNames.get |
| NormalizeControllerName | MethodDeclaration | L1405–1408 | string Drilling.Common.Motion.CMotionControllerTypeAttribute.NormalizeControllerName(string) |
| _interfaceManager | FieldDeclaration | L1413–1413 | Drilling.Common.Interface.CInterfaceManager? Drilling.Common.Motion.CMotionController._interfaceManager |
| Controller | PropertyDeclaration | L1414–1414 | string Drilling.Common.Motion.CMotionController.Controller |
| get_Controller | GetAccessorDeclaration | L1414–1414 | string Drilling.Common.Motion.CMotionController.Controller.get |
| DeviceNo | PropertyDeclaration | L1415–1415 | int Drilling.Common.Motion.CMotionController.DeviceNo |
| get_DeviceNo | GetAccessorDeclaration | L1415–1415 | int Drilling.Common.Motion.CMotionController.DeviceNo.get |
| PrimaryModule | PropertyDeclaration | L1417–1423 | Drilling.Common.Interface.EN_EQP_MODULE Drilling.Common.Motion.CMotionController.PrimaryModule |
| get_PrimaryModule | GetAccessorDeclaration | L1419–1422 | Drilling.Common.Interface.EN_EQP_MODULE Drilling.Common.Motion.CMotionController.PrimaryModule.get |
| CommandPrefix | PropertyDeclaration | L1425–1425 | string Drilling.Common.Motion.CMotionController.CommandPrefix |
| get_CommandPrefix | GetAccessorDeclaration | L1425–1425 | string Drilling.Common.Motion.CMotionController.CommandPrefix.get |
| IsSimulation | MethodDeclaration | L1427–1431 | bool Drilling.Common.Motion.CMotionController.IsSimulation() |
| IsStatusConnected | MethodDeclaration | L1433–1433 | bool Drilling.Common.Motion.CMotionController.IsStatusConnected() |
| Initialize | MethodDeclaration | L1435–1448 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionController.Initialize(System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA>, System.Threading.CancellationToken) |
| Destroy | MethodDeclaration | L1450–1463 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionController.Destroy(System.Threading.CancellationToken) |
| ExecuteAxisCommand | MethodDeclaration | L1465–1468 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionController.ExecuteAxisCommand(Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.EN_MOTION_COMMAND, double, System.Threading.CancellationToken, double?) |
| SetOutput | MethodDeclaration | L1470–1473 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionController.SetOutput(string, bool, System.Threading.CancellationToken) |
| ReadAxisStatus | MethodDeclaration | L1475–1476 | Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS? Drilling.Common.Motion.CMotionController.ReadAxisStatus(Drilling.Common.Motion.ST_MOTOR_DATA, System.Threading.CancellationToken) |
| ReadAxisStatusAsync | MethodDeclaration | L1478–1490 | System.Threading.Tasks.Task<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?> Drilling.Common.Motion.CMotionController.ReadAxisStatusAsync(Drilling.Common.Motion.ST_MOTOR_DATA, System.Threading.CancellationToken) |
| ReadIo | MethodDeclaration | L1492–1497 | System.Threading.Tasks.Task<bool?> Drilling.Common.Motion.CMotionController.ReadIo(string, bool, System.Threading.CancellationToken) |
| BuildAxisCommand | MethodDeclaration | L1499–1518 | string Drilling.Common.Motion.CMotionController.BuildAxisCommand(Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.EN_MOTION_COMMAND, double, double?) |
| FormatProtocolDouble | MethodDeclaration | L1520–1528 | string Drilling.Common.Motion.CMotionController.FormatProtocolDouble(double, string) |
| RequireSecondaryParameter | MethodDeclaration | L1530–1538 | double Drilling.Common.Motion.CMotionController.RequireSecondaryParameter(Drilling.Common.Motion.EN_MOTION_COMMAND, double?) |
| Send | MethodDeclaration | L1540–1594 | System.Threading.Tasks.Task<string> Drilling.Common.Motion.CMotionController.Send(string, System.Threading.CancellationToken) |
| ValidateResponse | MethodDeclaration | L1596–1609 | string Drilling.Common.Motion.CMotionController.ValidateResponse(string, string) |
| GetPriorityStopTimeoutMs | MethodDeclaration | L1611–1620 | int Drilling.Common.Motion.CMotionController.GetPriorityStopTimeoutMs(Drilling.Common.Interface.ST_INTERFACE_DATA) |
| MatchesItem | LocalFunctionStatement | L1613–1616 | bool MatchesItem(Drilling.Common.Interface.CInterfaceDevice) |
| IsPriorityXpsStopCommand | MethodDeclaration | L1622–1625 | bool Drilling.Common.Motion.CMotionController.IsPriorityXpsStopCommand(string) |
| TryParseAxisStatus | MethodDeclaration | L1627–1643 | Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS? Drilling.Common.Motion.CMotionController.TryParseAxisStatus(Drilling.Common.Motion.ST_MOTOR_DATA, string) |
| GetInterfaceData | MethodDeclaration | L1645–1679 | Drilling.Common.Interface.ST_INTERFACE_DATA? Drilling.Common.Motion.CMotionController.GetInterfaceData() |
| ShouldIncludeItem | LocalFunctionStatement | L1652–1655 | bool ShouldIncludeItem(Drilling.Common.Interface.ST_INTERFACE_DATA) |
| SelectNickName | LocalFunctionStatement | L1657–1660 | string SelectNickName(Drilling.Common.Interface.ST_INTERFACE_DATA) |
| MatchesNumber | LocalFunctionStatement | L1668–1671 | bool MatchesNumber(Drilling.Common.Interface.ST_INTERFACE_DATA) |
| SelectNickName2 | LocalFunctionStatement | L1673–1676 | string SelectNickName2(Drilling.Common.Interface.ST_INTERFACE_DATA) |
| ServoOn | EnumMemberDeclaration | L1684–1684 | Drilling.Common.Motion.EN_MOTION_COMMAND.ServoOn |
| ServoOff | EnumMemberDeclaration | L1685–1685 | Drilling.Common.Motion.EN_MOTION_COMMAND.ServoOff |
| Home | EnumMemberDeclaration | L1686–1686 | Drilling.Common.Motion.EN_MOTION_COMMAND.Home |
| MoveAbs | EnumMemberDeclaration | L1687–1687 | Drilling.Common.Motion.EN_MOTION_COMMAND.MoveAbs |
| MoveRel | EnumMemberDeclaration | L1688–1688 | Drilling.Common.Motion.EN_MOTION_COMMAND.MoveRel |
| Stop | EnumMemberDeclaration | L1689–1689 | Drilling.Common.Motion.EN_MOTION_COMMAND.Stop |
| ResetAlarm | EnumMemberDeclaration | L1690–1690 | Drilling.Common.Motion.EN_MOTION_COMMAND.ResetAlarm |
| SetProfile | EnumMemberDeclaration | L1691–1691 | Drilling.Common.Motion.EN_MOTION_COMMAND.SetProfile |
| JogPositive | EnumMemberDeclaration | L1692–1692 | Drilling.Common.Motion.EN_MOTION_COMMAND.JogPositive |
| JogNegative | EnumMemberDeclaration | L1693–1693 | Drilling.Common.Motion.EN_MOTION_COMMAND.JogNegative |
| JogStop | EnumMemberDeclaration | L1694–1694 | Drilling.Common.Motion.EN_MOTION_COMMAND.JogStop |
| Refresh | EnumMemberDeclaration | L1695–1695 | Drilling.Common.Motion.EN_MOTION_COMMAND.Refresh |
| IsOffline | PropertyDeclaration | L1716–1716 | bool Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS.IsOffline |
| get_IsOffline | GetAccessorDeclaration | L1716–1716 | bool Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS.IsOffline.get |
| set_IsOffline | InitAccessorDeclaration | L1716–1716 | void Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS.IsOffline.init |
| LoadAll | MethodDeclaration | L1764–1764 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA> Drilling.Common.Motion.CMotorFileBase.LoadAll(System.Threading.CancellationToken) |
| .ctor | ConstructorDeclaration | L1770–1785 | Drilling.Common.Motion.CTrapezoidalMotion.CTrapezoidalMotion(double, double, double, double?) |
| Distance | PropertyDeclaration | L1787–1787 | double Drilling.Common.Motion.CTrapezoidalMotion.Distance |
| get_Distance | GetAccessorDeclaration | L1787–1787 | double Drilling.Common.Motion.CTrapezoidalMotion.Distance.get |
| PeakSpeed | PropertyDeclaration | L1788–1788 | double Drilling.Common.Motion.CTrapezoidalMotion.PeakSpeed |
| get_PeakSpeed | GetAccessorDeclaration | L1788–1788 | double Drilling.Common.Motion.CTrapezoidalMotion.PeakSpeed.get |
| Acceleration | PropertyDeclaration | L1789–1789 | double Drilling.Common.Motion.CTrapezoidalMotion.Acceleration |
| get_Acceleration | GetAccessorDeclaration | L1789–1789 | double Drilling.Common.Motion.CTrapezoidalMotion.Acceleration.get |
| Deceleration | PropertyDeclaration | L1790–1790 | double Drilling.Common.Motion.CTrapezoidalMotion.Deceleration |
| get_Deceleration | GetAccessorDeclaration | L1790–1790 | double Drilling.Common.Motion.CTrapezoidalMotion.Deceleration.get |
| AccelerationDistance | PropertyDeclaration | L1791–1791 | double Drilling.Common.Motion.CTrapezoidalMotion.AccelerationDistance |
| get_AccelerationDistance | GetAccessorDeclaration | L1791–1791 | double Drilling.Common.Motion.CTrapezoidalMotion.AccelerationDistance.get |
| DecelerationDistance | PropertyDeclaration | L1792–1792 | double Drilling.Common.Motion.CTrapezoidalMotion.DecelerationDistance |
| get_DecelerationDistance | GetAccessorDeclaration | L1792–1792 | double Drilling.Common.Motion.CTrapezoidalMotion.DecelerationDistance.get |
| CruiseDistance | PropertyDeclaration | L1793–1793 | double Drilling.Common.Motion.CTrapezoidalMotion.CruiseDistance |
| get_CruiseDistance | GetAccessorDeclaration | L1793–1793 | double Drilling.Common.Motion.CTrapezoidalMotion.CruiseDistance.get |
| AccelerationTime | PropertyDeclaration | L1794–1794 | double Drilling.Common.Motion.CTrapezoidalMotion.AccelerationTime |
| get_AccelerationTime | GetAccessorDeclaration | L1794–1794 | double Drilling.Common.Motion.CTrapezoidalMotion.AccelerationTime.get |
| CruiseTime | PropertyDeclaration | L1795–1795 | double Drilling.Common.Motion.CTrapezoidalMotion.CruiseTime |
| get_CruiseTime | GetAccessorDeclaration | L1795–1795 | double Drilling.Common.Motion.CTrapezoidalMotion.CruiseTime.get |
| Duration | PropertyDeclaration | L1796–1796 | double Drilling.Common.Motion.CTrapezoidalMotion.Duration |
| get_Duration | GetAccessorDeclaration | L1796–1796 | double Drilling.Common.Motion.CTrapezoidalMotion.Duration.get |
| TimeAt | MethodDeclaration | L1798–1808 | double Drilling.Common.Motion.CTrapezoidalMotion.TimeAt(double) |
| At | MethodDeclaration | L1810–1822 | (double Position, double Speed) Drilling.Common.Motion.CTrapezoidalMotion.At(double) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `DefaultControllerName` · L15–15

[Drilling.Common/Motion/CMotionManager.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionManager.DefaultControllerName |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: DefaultControllerName = "XPS" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `MotionControllerTypes` · L16–16

[Drilling.Common/Motion/CMotionManager.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<string, System.Type> Drilling.Common.Motion.CMotionManager.MotionControllerTypes |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<string, System.Type> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 16 | LoadMotionControllerTypes | resolved | System.Collections.Generic.IReadOnlyDictionary<string, System.Type> Drilling.Common.Motion.CMotionManager.LoadMotionControllerTypes() · Drilling.Common/Motion/CMotionManager.cs:1084 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadMotionControllerTypes() |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: MotionControllerTypes = LoadMotionControllerTypes() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_interfaceManager` · L17–17

[Drilling.Common/Motion/CMotionManager.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.CInterfaceManager? Drilling.Common.Motion.CMotionManager._interfaceManager |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | Drilling.Common.Interface.CInterfaceManager? |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_motors` · L18–18

[Drilling.Common/Motion/CMotionManager.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L18-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA> Drilling.Common.Motion.CMotionManager._motors |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_axisData` · L19–19

[Drilling.Common/Motion/CMotionManager.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.ST_MOTOR_DATA> Drilling.Common.Motion.CMotionManager._axisData |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.ST_MOTOR_DATA> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_axes` · L20–20

[Drilling.Common/Motion/CMotionManager.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L20-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE> Drilling.Common.Motion.CMotionManager._axes |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_io` · L21–21

[Drilling.Common/Motion/CMotionManager.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L21-L21)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionManager.ST_IO_STATE> Drilling.Common.Motion.CMotionManager._io |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionManager.ST_IO_STATE> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_controllers` · L22–22

[Drilling.Common/Motion/CMotionManager.cs:22–22](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L22-L22)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionController> Drilling.Common.Motion.CMotionManager._controllers |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionController> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 22 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionController>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.OrdinalIgnoreCase) |
| 22 | variable-initializer | 변수의 초기값을 지정합니다: _controllers = new(StringComparer.OrdinalIgnoreCase) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_simulationMode` · L23–23

[Drilling.Common/Motion/CMotionManager.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L23-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CMotionManager._simulationMode |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L24–26

[Drilling.Common/Motion/CMotionManager.cs:24–26](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L24-L26)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.CMotionManager.CMotionManager(bool) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| isSimulation | bool | None | True / true |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L28–71

[Drilling.Common/Motion/CMotionManager.cs:28–71](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L28-L71)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.CMotionManager.CMotionManager(Drilling.Common.Interface.CInterfaceManager?, System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA>?, System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_IO_DATA>?, bool) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| interfaceManager | Drilling.Common.Interface.CInterfaceManager? | None | False /  |
| motors | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA>? | None | True / null |
| ioData | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_IO_DATA>? | None | True / null |
| isSimulation | bool | None | True / true |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Managers/CManager.cs:112–112](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Managers/CManager.cs#L112-L112) | new CMotionManager | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 32 | NormalizeMotors | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA> Drilling.Common.Motion.CMotionManager.NormalizeMotors(System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA>?) · Drilling.Common/Motion/CMotionManager.cs:862 |
| 43 | _motors.Where(IsUse).ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.ST_MOTOR_DATA> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_DATA>.ToDictionary<Drilling.Common.Motion.ST_MOTOR_DATA, string>(System.Func<Drilling.Common.Motion.ST_MOTOR_DATA, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 43 | _motors.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_DATA> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_DATA>.Where<Drilling.Common.Motion.ST_MOTOR_DATA>(System.Func<Drilling.Common.Motion.ST_MOTOR_DATA, bool>) |
| 44 | CreateAxes | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE> Drilling.Common.Motion.CMotionManager.CreateAxes(System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA>) · Drilling.Common/Motion/CMotionManager.cs:873 |
| 45 | CreateIo | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionManager.ST_IO_STATE> Drilling.Common.Motion.CMotionManager.CreateIo(System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_IO_DATA>?) · Drilling.Common/Motion/CMotionManager.cs:1044 |
| 61 | _axisData.Values.Select(SelectAxisControllerRequest).Concat(_io.Values.Select(SelectIoControllerRequest)).GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, (string DevType, int DevNo)>> System.Collections.Generic.IEnumerable<(string DevType, int DevNo)>.GroupBy<(string DevType, int DevNo), string>(System.Func<(string DevType, int DevNo), string>) |
| 61 | _axisData.Values.Select(SelectAxisControllerRequest).Concat | resolved | System.Collections.Generic.IEnumerable<(string DevType, int DevNo)> System.Collections.Generic.IEnumerable<(string DevType, int DevNo)>.Concat<(string DevType, int DevNo)>(System.Collections.Generic.IEnumerable<(string DevType, int DevNo)>) |
| 61 | _axisData.Values.Select | resolved | System.Collections.Generic.IEnumerable<(string DevType, int DevNo)> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_DATA>.Select<Drilling.Common.Motion.ST_MOTOR_DATA, (string DevType, int DevNo)>(System.Func<Drilling.Common.Motion.ST_MOTOR_DATA, (string DevType, int DevNo)>) |
| 61 | _io.Values.Select | resolved | System.Collections.Generic.IEnumerable<(string DevType, int DevNo)> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CMotionManager.ST_IO_STATE>.Select<Drilling.Common.Motion.CMotionManager.ST_IO_STATE, (string DevType, int DevNo)>(System.Func<Drilling.Common.Motion.CMotionManager.ST_IO_STATE, (string DevType, int DevNo)>) |
| 64 | group.First | resolved | (string DevType, int DevNo) System.Collections.Generic.IEnumerable<(string DevType, int DevNo)>.First<(string DevType, int DevNo)>() |
| 65 | CreateMotionController | resolved | Drilling.Common.Motion.CMotionController? Drilling.Common.Motion.CMotionManager.CreateMotionController(string, int) · Drilling.Common/Motion/CMotionManager.cs:686 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 30 | assignment | 값을 대상에 대입합니다: _interfaceManager = interfaceManager |
| 31 | assignment | 값을 대상에 대입합니다: _simulationMode = isSimulation |
| 32 | assignment | 값을 대상에 대입합니다: _motors = NormalizeMotors(motors) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeMotors(motors) |
| 43 | assignment | 값을 대상에 대입합니다: _axisData = _motors.Where(IsUse).ToDictionary(SelectDictionaryKey, StringComparer.OrdinalIgnoreCase) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _motors.Where(IsUse).ToDictionary(SelectDictionaryKey, StringComparer.OrdinalIgnoreCase) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _motors.Where(IsUse) |
| 44 | assignment | 값을 대상에 대입합니다: _axes = CreateAxes(_motors) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateAxes(_motors) |
| 45 | assignment | 값을 대상에 대입합니다: _io = CreateIo(ioData) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateIo(ioData) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axisData.Values.Select(SelectAxisControllerRequest).Concat(_io.Values.Select(SelectIoControllerRequest)).GroupBy(SelectGroupKey) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axisData.Values.Select(SelectAxisControllerRequest).Concat(_io.Values.Select(SelectIoControllerRequest)) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axisData.Values.Select(SelectAxisControllerRequest) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _io.Values.Select(SelectIoControllerRequest) |
| 61 | local-declaration | 지역 변수를 선언합니다: var controllerRequests = _axisData.Values.Select(SelectAxisControllerRequest).Concat(_io.Values.Select(SelectIoControllerRequest)).GroupBy(SelectGroupKey); |
| 61 | variable-initializer | 변수의 초기값을 지정합니다: controllerRequests = _axisData.Values.Select(SelectAxisControllerRequest).Concat(_io.Values.Select(SelectIoControllerRequest)).GroupBy(SelectGroupKey) |
| 62 | foreach | 컬렉션 요소를 순회합니다: foreach (var group in controllerRequests) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.First() |
| 64 | local-declaration | 지역 변수를 선언합니다: var controllerData = group.First(); |
| 64 | variable-initializer | 변수의 초기값을 지정합니다: controllerData = group.First() |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateMotionController(controllerData.DevType, controllerData.DevNo) |
| 65 | local-declaration | 지역 변수를 선언합니다: var controller = CreateMotionController(controllerData.DevType, controllerData.DevNo); |
| 65 | variable-initializer | 변수의 초기값을 지정합니다: controller = CreateMotionController(controllerData.DevType, controllerData.DevNo) |
| 66 | if | 조건에 따라 분기합니다: if (controller is not null) |
| 68 | assignment | 값을 대상에 대입합니다: _controllers[group.Key] = controller |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M[".ctor"]
 N0["L62 foreach"]
 M -->|포함| N0
 N1["L66 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `IsUse` · L33–36

[Drilling.Common/Motion/CMotionManager.cs:33–36](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L33-L36)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool IsUse(Drilling.Common.Motion.ST_MOTOR_DATA) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | Drilling.Common.Motion.ST_MOTOR_DATA | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 35 | return | 호출자에게 값 또는 제어를 반환합니다: return axis.Use; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectDictionaryKey` · L38–41

[Drilling.Common/Motion/CMotionManager.cs:38–41](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L38-L41)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectDictionaryKey(Drilling.Common.Motion.ST_MOTOR_DATA) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | Drilling.Common.Motion.ST_MOTOR_DATA | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 40 | NormalizeAxisId | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeAxisId(string) · Drilling.Common/Motion/CMotionManager.cs:962 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxisId(axis.Name) |
| 40 | return | 호출자에게 값 또는 제어를 반환합니다: return NormalizeAxisId(axis.Name); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectAxisControllerRequest` · L46–49

[Drilling.Common/Motion/CMotionManager.cs:46–49](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L46-L49)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (string DevType, int DevNo) SelectAxisControllerRequest(Drilling.Common.Motion.ST_MOTOR_DATA) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | (string DevType, int DevNo) |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | Drilling.Common.Motion.ST_MOTOR_DATA | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 48 | return | 호출자에게 값 또는 제어를 반환합니다: return (axis.DevType, axis.DevNo); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectIoControllerRequest` · L51–54

[Drilling.Common/Motion/CMotionManager.cs:51–54](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L51-L54)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (string DevType, int DevNo) SelectIoControllerRequest(Drilling.Common.Motion.CMotionManager.ST_IO_STATE) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | (string DevType, int DevNo) |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| channel | Drilling.Common.Motion.CMotionManager.ST_IO_STATE | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 53 | return | 호출자에게 값 또는 제어를 반환합니다: return (channel.DevType, channel.DevNo); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectGroupKey` · L56–59

[Drilling.Common/Motion/CMotionManager.cs:56–59](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L56-L59)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectGroupKey((string DevType, int DevNo)) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| item | (string DevType, int DevNo) | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 58 | GetControllerKey | resolved | string Drilling.Common.Motion.CMotionManager.GetControllerKey(string, int) · Drilling.Common/Motion/CMotionManager.cs:1079 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetControllerKey(item.DevType, item.DevNo) |
| 58 | return | 호출자에게 값 또는 제어를 반환합니다: return GetControllerKey(item.DevType, item.DevNo); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsSimulation` · L73–84

[Drilling.Common/Motion/CMotionManager.cs:73–84](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L73-L84)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CMotionManager.IsSimulation |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsSimulation` · L75–83

[Drilling.Common/Motion/CMotionManager.cs:75–83](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L75-L83)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CMotionManager.IsSimulation.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 82 | _controllers.Values.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CMotionController>.All<Drilling.Common.Motion.CMotionController>(System.Func<Drilling.Common.Motion.CMotionController, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _controllers.Values.All(MatchesItem) |
| 82 | return | 호출자에게 값 또는 제어를 반환합니다: return _simulationMode &#124;&#124; _controllers.Values.All(MatchesItem); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `MatchesItem` · L77–80

[Drilling.Common/Motion/CMotionManager.cs:77–80](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L77-L80)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool MatchesItem(Drilling.Common.Motion.CMotionController) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| controller | Drilling.Common.Motion.CMotionController | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 79 | controller.IsSimulation | resolved | bool Drilling.Common.Motion.CMotionController.IsSimulation() · Drilling.Common/Motion/CMotionManager.cs:1427 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.IsSimulation() |
| 79 | return | 호출자에게 값 또는 제어를 반환합니다: return controller.IsSimulation(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetSimulationMode` · L86–94

[Drilling.Common/Motion/CMotionManager.cs:86–94](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L86-L94)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CMotionManager.SetSimulationMode(bool) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| enabled | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Managers/CManager.cs:200–200](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Managers/CManager.cs#L200-L200) | _motionManager.SetSimulationMode | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 89 | Stopwatch.GetTimestamp | resolved | long System.Diagnostics.Stopwatch.GetTimestamp() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 88 | assignment | 값을 대상에 대입합니다: _simulationMode = enabled |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetTimestamp() |
| 89 | local-declaration | 지역 변수를 선언합니다: var timestamp = Stopwatch.GetTimestamp(); |
| 89 | variable-initializer | 변수의 초기값을 지정합니다: timestamp = Stopwatch.GetTimestamp() |
| 90 | foreach | 컬렉션 요소를 순회합니다: foreach (var axis in _axes.Values) |
| 92 | assignment | 값을 대상에 대입합니다: axis.SimulationLastTimestamp = timestamp |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetSimulationMode"]
 N0["L90 foreach"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Initialize` · L96–124

[Drilling.Common/Motion/CMotionManager.cs:96–124](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L96-L124)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.Initialize(System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Managers/CManager.cs:218–218](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Managers/CManager.cs#L218-L218) | _motionManager.Initialize | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 98 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 104 | _axisData.Values.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.Common.Motion.ST_MOTOR_DATA>> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_DATA>.GroupBy<Drilling.Common.Motion.ST_MOTOR_DATA, string>(System.Func<Drilling.Common.Motion.ST_MOTOR_DATA, string>) |
| 111 | group.First | resolved | Drilling.Common.Motion.ST_MOTOR_DATA System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_DATA>.First<Drilling.Common.Motion.ST_MOTOR_DATA>() |
| 112 | _controllers.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionController>.TryGetValue(string, out Drilling.Common.Motion.CMotionController) |
| 114 | CreateMotionControllerNotRegisteredException | resolved | System.InvalidOperationException Drilling.Common.Motion.CMotionManager.CreateMotionControllerNotRegisteredException(string, int) · Drilling.Common/Motion/CMotionManager.cs:1094 |
| 117 | controller.IsSimulation | resolved | bool Drilling.Common.Motion.CMotionController.IsSimulation() · Drilling.Common/Motion/CMotionManager.cs:1427 |
| 122 | controller.Initialize | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionController.Initialize(System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA>, System.Threading.CancellationToken) · Drilling.Common/Motion/CMotionManager.cs:1435 |
| 122 | group.ToArray | resolved | Drilling.Common.Motion.ST_MOTOR_DATA[] System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_DATA>.ToArray<Drilling.Common.Motion.ST_MOTOR_DATA>() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axisData.Values.GroupBy(SelectGroupKey) |
| 104 | foreach | 컬렉션 요소를 순회합니다: foreach (var group in _axisData.Values.GroupBy(SelectGroupKey)) |
| 106 | if | 조건에 따라 분기합니다: if (_simulationMode) |
| 108 | continue | 다음 반복으로 진행합니다: continue; |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.First() |
| 111 | local-declaration | 지역 변수를 선언합니다: var axis = group.First(); |
| 111 | variable-initializer | 변수의 초기값을 지정합니다: axis = group.First() |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _controllers.TryGetValue(group.Key, out var controller) |
| 112 | if | 조건에 따라 분기합니다: if (!_controllers.TryGetValue(group.Key, out var controller)) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateMotionControllerNotRegisteredException(axis.DevType, axis.DevNo) |
| 114 | throw | 예외를 발생/전달합니다: throw CreateMotionControllerNotRegisteredException(axis.DevType, axis.DevNo); |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.IsSimulation() |
| 117 | if | 조건에 따라 분기합니다: if (controller.IsSimulation()) |
| 119 | continue | 다음 반복으로 진행합니다: continue; |
| 122 | await | 비동기 완료를 기다립니다: await controller.Initialize(group.ToArray(), cancellationToken) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Initialize(group.ToArray(), cancellationToken) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.ToArray() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Initialize"]
 N0["L104 foreach"]
 M -->|포함| N0
 N1["L106 if"]
 N0 -->|포함| N1
 N2["L112 if"]
 N0 -->|포함| N2
 N3["L117 if"]
 N0 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectGroupKey` · L99–102

[Drilling.Common/Motion/CMotionManager.cs:99–102](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L99-L102)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectGroupKey(Drilling.Common.Motion.ST_MOTOR_DATA) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | Drilling.Common.Motion.ST_MOTOR_DATA | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 101 | GetControllerKey | resolved | string Drilling.Common.Motion.CMotionManager.GetControllerKey(string, int) · Drilling.Common/Motion/CMotionManager.cs:1079 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetControllerKey(axis.DevType, axis.DevNo) |
| 101 | return | 호출자에게 값 또는 제어를 반환합니다: return GetControllerKey(axis.DevType, axis.DevNo); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Destroy` · L126–133

[Drilling.Common/Motion/CMotionManager.cs:126–133](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L126-L133)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.Destroy(System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Managers/CManager.cs:239–239](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Managers/CManager.cs#L239-L239) | _motionManager.Destroy | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 128 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 131 | controller.Destroy | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionController.Destroy(System.Threading.CancellationToken) · Drilling.Common/Motion/CMotionManager.cs:1450 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 129 | foreach | 컬렉션 요소를 순회합니다: foreach (var controller in _controllers.Values) |
| 131 | await | 비동기 완료를 기다립니다: await controller.Destroy(cancellationToken) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Destroy(cancellationToken) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Destroy"]
 N0["L129 foreach"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshStatus` · L135–144

[Drilling.Common/Motion/CMotionManager.cs:135–144](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L135-L144)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CMotionManager.RefreshStatus(System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:149–149](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L149-L149) | RefreshStatus | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 137 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 143 | RefreshAxisStatus | resolved | void Drilling.Common.Motion.CMotionManager.RefreshAxisStatus(System.Threading.CancellationToken) · Drilling.Common/Motion/CMotionManager.cs:567 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 138 | if | 조건에 따라 분기합니다: if (_simulationMode) |
| 140 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshAxisStatus(cancellationToken) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RefreshStatus"]
 N0["L138 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetAxisStatus` · L146–151

[Drilling.Common/Motion/CMotionManager.cs:146–151](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L146-L151)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS> Drilling.Common.Motion.CMotionManager.GetAxisStatus(System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:226–226](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L226-L226) | GetAxisStatus | False |
| [Drilling.Common/Station/CStationProcess.cs:1405–1405](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Station/CStationProcess.cs#L1405-L1405) | _motionManager.GetAxisStatus | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:1240–1240](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L1240-L1240) | _motionManager.GetAxisStatus | False |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:188–188](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L188-L188) | motionManager.GetAxisStatus | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 148 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 149 | RefreshStatus | resolved | void Drilling.Common.Motion.CMotionManager.RefreshStatus(System.Threading.CancellationToken) · Drilling.Common/Motion/CMotionManager.cs:135 |
| 150 | GetCachedAxisStatus | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS> Drilling.Common.Motion.CMotionManager.GetCachedAxisStatus() · Drilling.Common/Motion/CMotionManager.cs:174 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshStatus(cancellationToken) |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetCachedAxisStatus() |
| 150 | return | 호출자에게 값 또는 제어를 반환합니다: return GetCachedAxisStatus(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetAxisStatusAsync` · L153–172

[Drilling.Common/Motion/CMotionManager.cs:153–172](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L153-L172)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS>> Drilling.Common.Motion.CMotionManager.GetAxisStatusAsync(System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS>> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 157 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 158 | _controllers.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionController>.TryGetValue(string, out Drilling.Common.Motion.CMotionController) |
| 158 | GetControllerKey | resolved | string Drilling.Common.Motion.CMotionManager.GetControllerKey(string, int) · Drilling.Common/Motion/CMotionManager.cs:1079 |
| 158 | controller.IsSimulation | resolved | bool Drilling.Common.Motion.CMotionController.IsSimulation() · Drilling.Common/Motion/CMotionManager.cs:1427 |
| 162 | ApplyPolledAxisStatus | resolved | void Drilling.Common.Motion.CMotionManager.ApplyPolledAxisStatus(Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.CMotionController, Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?) · Drilling.Common/Motion/CMotionManager.cs:587 |
| 162 | controller.ReadAxisStatusAsync(axisData, cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?> System.Threading.Tasks.Task<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?>.ConfigureAwait(bool) |
| 162 | controller.ReadAxisStatusAsync | resolved | System.Threading.Tasks.Task<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?> Drilling.Common.Motion.CMotionController.ReadAxisStatusAsync(Drilling.Common.Motion.ST_MOTOR_DATA, System.Threading.CancellationToken) · Drilling.Common/Motion/CMotionManager.cs:1478 |
| 166 | MarkAxisAlarm | resolved | void Drilling.Common.Motion.CMotionManager.MarkAxisAlarm(string) · Drilling.Common/Motion/CMotionManager.cs:677 |
| 170 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 171 | GetCachedAxisStatus | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS> Drilling.Common.Motion.CMotionManager.GetCachedAxisStatus() · Drilling.Common/Motion/CMotionManager.cs:174 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 155 | foreach | 컬렉션 요소를 순회합니다: foreach (var axisData in _axisData.Values) |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _controllers.TryGetValue(GetControllerKey(axisData.DevType, axisData.DevNo), out var controller) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetControllerKey(axisData.DevType, axisData.DevNo) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.IsSimulation() |
| 158 | if | 조건에 따라 분기합니다: if (_simulationMode &#124;&#124; !_controllers.TryGetValue(GetControllerKey(axisData.DevType, axisData.DevNo), out var controller) &#124;&#124; controller.IsSimulation()) |
| 159 | continue | 다음 반복으로 진행합니다: continue; |
| 160 | try | 예외 처리 범위입니다: try |
| 162 | await | 비동기 완료를 기다립니다: await controller.ReadAxisStatusAsync(axisData, cancellationToken).ConfigureAwait(false) |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ApplyPolledAxisStatus(axisData, controller, await controller.ReadAxisStatusAsync(axisData, cancellationToken).ConfigureAwait(false)) |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.ReadAxisStatusAsync(axisData, cancellationToken).ConfigureAwait(false) |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.ReadAxisStatusAsync(axisData, cancellationToken) |
| 164 | catch | 지정 예외를 처리합니다: catch (Exception exception) when (exception is InvalidOperationException or TimeoutException or IOException) |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MarkAxisAlarm(axisData.Name) |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetCachedAxisStatus() |
| 171 | return | 호출자에게 값 또는 제어를 반환합니다: return GetCachedAxisStatus(); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetAxisStatusAsync"]
 N0["L155 foreach"]
 M -->|포함| N0
 N1["L158 if"]
 N0 -->|포함| N1
 N2["L160 try"]
 N0 -->|포함| N2
 N3["L164 catch"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetCachedAxisStatus` · L174–205

[Drilling.Common/Motion/CMotionManager.cs:174–205](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L174-L205)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS> Drilling.Common.Motion.CMotionManager.GetCachedAxisStatus() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:150–150](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L150-L150) | GetCachedAxisStatus | False |
| [Drilling.Common/Motion/CMotionManager.cs:171–171](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L171-L171) | GetCachedAxisStatus | False |
| [Drilling.Common/Station/CStationProcess.cs:1405–1405](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Station/CStationProcess.cs#L1405-L1405) | _motionManager.GetCachedAxisStatus | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 176 | UpdateSimulatedAxisPositions | resolved | void Drilling.Common.Motion.CMotionManager.UpdateSimulatedAxisPositions() · Drilling.Common/Motion/CMotionManager.cs:619 |
| 203 | _axes.Values.OrderBy(SelectDisplayOrder).Select(BuildMotor).ToArray | resolved | Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS[] System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS>.ToArray<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS>() |
| 203 | _axes.Values.OrderBy(SelectDisplayOrder).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE>.Select<Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE, Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS>(System.Func<Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE, Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS>) |
| 203 | _axes.Values.OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE>.OrderBy<Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE, int>(System.Func<Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE, int>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateSimulatedAxisPositions() |
| 203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axes.Values.OrderBy(SelectDisplayOrder).Select(BuildMotor).ToArray() |
| 203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axes.Values.OrderBy(SelectDisplayOrder).Select(BuildMotor) |
| 203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axes.Values.OrderBy(SelectDisplayOrder) |
| 203 | local-declaration | 지역 변수를 선언합니다: var axes = _axes.Values.OrderBy(SelectDisplayOrder).Select(BuildMotor).ToArray(); |
| 203 | variable-initializer | 변수의 초기값을 지정합니다: axes = _axes.Values.OrderBy(SelectDisplayOrder).Select(BuildMotor).ToArray() |
| 204 | return | 호출자에게 값 또는 제어를 반환합니다: return axes; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectDisplayOrder` · L177–180

[Drilling.Common/Motion/CMotionManager.cs:177–180](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L177-L180)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int SelectDisplayOrder(Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 179 | return | 호출자에게 값 또는 제어를 반환합니다: return axis.DisplayOrder; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `BuildMotor` · L182–201

[Drilling.Common/Motion/CMotionManager.cs:182–201](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L182-L201)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS BuildMotor(Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 184 | _axisData.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.ST_MOTOR_DATA>.TryGetValue(string, out Drilling.Common.Motion.ST_MOTOR_DATA) |
| 184 | IsAxisSimulation | resolved | bool Drilling.Common.Motion.CMotionManager.IsAxisSimulation(Drilling.Common.Motion.ST_MOTOR_DATA) · Drilling.Common/Motion/CMotionManager.cs:539 |
| 185 | _controllers.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionController>.TryGetValue(string, out Drilling.Common.Motion.CMotionController) |
| 185 | GetControllerKey | resolved | string Drilling.Common.Motion.CMotionManager.GetControllerKey(string, int) · Drilling.Common/Motion/CMotionManager.cs:1079 |
| 185 | controller.IsStatusConnected | resolved | bool Drilling.Common.Motion.CMotionController.IsStatusConnected() · Drilling.Common/Motion/CMotionManager.cs:1433 |
| 186 | new ST_MOTOR_AXIS_STATUS | resolved | Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS.ST_MOTOR_AXIS_STATUS(string, string, double, double, double, bool, bool, bool, bool, bool, double, double, int) · Drilling.Common/Motion/CMotionManager.cs:1700 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axisData.TryGetValue(axis.AxisId, out var data) |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsAxisSimulation(data) |
| 184 | local-declaration | 지역 변수를 선언합니다: var offline = _axisData.TryGetValue(axis.AxisId, out var data) && !IsAxisSimulation(data) && (axis.StatusOffline &#124;&#124; !_controllers.TryGetValue(GetControllerKey(data.DevType, data.DevNo), out var controller) &#124;&#124; !controller.IsStatusC |
| 184 | variable-initializer | 변수의 초기값을 지정합니다: offline = _axisData.TryGetValue(axis.AxisId, out var data) && !IsAxisSimulation(data) && (axis.StatusOffline &#124;&#124; !_controllers.TryGetValue(GetControllerKey(data.DevType, data.DevNo), out var controller) &#124;&#124; !controller.IsStatusConne |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _controllers.TryGetValue(GetControllerKey(data.DevType, data.DevNo), out var controller) |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetControllerKey(data.DevType, data.DevNo) |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.IsStatusConnected() |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MOTOR_AXIS_STATUS( axis.AxisId, axis.Name, axis.CurrentPosition, axis.TargetPosition, axis.CommandPosition, !offline && axis.ServoOn, !offline && axis.HomeCompleted, axis.LimitPlusOn, axis.LimitMinusOn, offline &#124;&#124;… |
| 186 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_MOTOR_AXIS_STATUS( axis.AxisId, axis.Name, axis.CurrentPosition, axis.TargetPosition, axis.CommandPosition, !offline && axis.ServoOn, !offline && axis.HomeCompleted, axis.LimitPlusOn, axis.LimitMinusOn, offline &#124;&#124; ax |
| 197 | conditional-expression | 조건에 따라 결과식을 선택합니다: offline ? 0 : axis.FeedbackVelocity |
| 198 | conditional-expression | 조건에 따라 결과식을 선택합니다: offline ? 0 : axis.FeedbackAcceleration |
| 200 | assignment | 값을 대상에 대입합니다: IsOffline = offline |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetIoStatus` · L207–222

[Drilling.Common/Motion/CMotionManager.cs:207–222](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L207-L222)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_IO_STATUS> Drilling.Common.Motion.CMotionManager.GetIoStatus(System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_IO_STATUS> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 209 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 220 | _io.Values.OrderBy(SelectDisplayOrder).Select(BuildIo).ToArray | resolved | Drilling.Common.Motion.ST_IO_STATUS[] System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_IO_STATUS>.ToArray<Drilling.Common.Motion.ST_IO_STATUS>() |
| 220 | _io.Values.OrderBy(SelectDisplayOrder).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_IO_STATUS> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CMotionManager.ST_IO_STATE>.Select<Drilling.Common.Motion.CMotionManager.ST_IO_STATE, Drilling.Common.Motion.ST_IO_STATUS>(System.Func<Drilling.Common.Motion.CMotionManager.ST_IO_STATE, Drilling.Common.Motion.ST_IO_STATUS>) |
| 220 | _io.Values.OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Motion.CMotionManager.ST_IO_STATE> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CMotionManager.ST_IO_STATE>.OrderBy<Drilling.Common.Motion.CMotionManager.ST_IO_STATE, int>(System.Func<Drilling.Common.Motion.CMotionManager.ST_IO_STATE, int>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _io.Values.OrderBy(SelectDisplayOrder).Select(BuildIo).ToArray() |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _io.Values.OrderBy(SelectDisplayOrder).Select(BuildIo) |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _io.Values.OrderBy(SelectDisplayOrder) |
| 220 | local-declaration | 지역 변수를 선언합니다: var io = _io.Values.OrderBy(SelectDisplayOrder).Select(BuildIo).ToArray(); |
| 220 | variable-initializer | 변수의 초기값을 지정합니다: io = _io.Values.OrderBy(SelectDisplayOrder).Select(BuildIo).ToArray() |
| 221 | return | 호출자에게 값 또는 제어를 반환합니다: return io; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectDisplayOrder` · L210–213

[Drilling.Common/Motion/CMotionManager.cs:210–213](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L210-L213)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int SelectDisplayOrder(Drilling.Common.Motion.CMotionManager.ST_IO_STATE) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| channel | Drilling.Common.Motion.CMotionManager.ST_IO_STATE | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 212 | return | 호출자에게 값 또는 제어를 반환합니다: return channel.DisplayOrder; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `BuildIo` · L215–218

[Drilling.Common/Motion/CMotionManager.cs:215–218](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L215-L218)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.ST_IO_STATUS BuildIo(Drilling.Common.Motion.CMotionManager.ST_IO_STATE) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | Drilling.Common.Motion.ST_IO_STATUS |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| channel | Drilling.Common.Motion.CMotionManager.ST_IO_STATE | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 217 | new ST_IO_STATUS | resolved | Drilling.Common.Motion.ST_IO_STATUS.ST_IO_STATUS(string, string, string, bool, bool) · Drilling.Common/Motion/CMotionManager.cs:1698 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 217 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_IO_STATUS(channel.Id, channel.Address, channel.Name, channel.IsOn, channel.IsOutput) |
| 217 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_IO_STATUS(channel.Id, channel.Address, channel.Name, channel.IsOn, channel.IsOutput); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetStationStatus` · L224–280

[Drilling.Common/Motion/CMotionManager.cs:224–280](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L224-L280)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTION_STATION_STATUS> Drilling.Common.Motion.CMotionManager.GetStationStatus(System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTION_STATION_STATUS> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 226 | GetAxisStatus | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS> Drilling.Common.Motion.CMotionManager.GetAxisStatus(System.Threading.CancellationToken) · Drilling.Common/Motion/CMotionManager.cs:146 |
| 232 | axes.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS>.ToDictionary<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS, string>(System.Func<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 279 | _axisData.Values.GroupBy(SelectValue).OrderBy(SelectKey, StringComparer.OrdinalIgnoreCase).Select(BuildMOTION_STATION_STATUS).ToArray | resolved | Drilling.Common.Motion.ST_MOTION_STATION_STATUS[] System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTION_STATION_STATUS>.ToArray<Drilling.Common.Motion.ST_MOTION_STATION_STATUS>() |
| 279 | _axisData.Values.GroupBy(SelectValue).OrderBy(SelectKey, StringComparer.OrdinalIgnoreCase).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTION_STATION_STATUS> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.Common.Motion.ST_MOTOR_DATA>>.Select<System.Linq.IGrouping<string, Drilling.Common.Motion.ST_MOTOR_DATA>, Drilling.Common.Motion.ST_MOTION_STATION_STATUS>(System.Func<System.Linq.IGrouping<string, Drilling.Common.Motion.ST_MOTOR_DATA>, Drilling.Common.Motion.ST_MOTION_STATION_STATUS>) |
| 279 | _axisData.Values.GroupBy(SelectValue).OrderBy | resolved | System.Linq.IOrderedEnumerable<System.Linq.IGrouping<string, Drilling.Common.Motion.ST_MOTOR_DATA>> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.Common.Motion.ST_MOTOR_DATA>>.OrderBy<System.Linq.IGrouping<string, Drilling.Common.Motion.ST_MOTOR_DATA>, string>(System.Func<System.Linq.IGrouping<string, Drilling.Common.Motion.ST_MOTOR_DATA>, string>, System.Collections.Generic.IComparer<string>?) |
| 279 | _axisData.Values.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.Common.Motion.ST_MOTOR_DATA>> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_DATA>.GroupBy<Drilling.Common.Motion.ST_MOTOR_DATA, string>(System.Func<Drilling.Common.Motion.ST_MOTOR_DATA, string>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetAxisStatus(cancellationToken) |
| 226 | local-declaration | 지역 변수를 선언합니다: var axes = GetAxisStatus(cancellationToken); |
| 226 | variable-initializer | 변수의 초기값을 지정합니다: axes = GetAxisStatus(cancellationToken) |
| 232 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: axes.ToDictionary(SelectAxisId, StringComparer.OrdinalIgnoreCase) |
| 232 | local-declaration | 지역 변수를 선언합니다: var statusMap = axes.ToDictionary(SelectAxisId, StringComparer.OrdinalIgnoreCase); |
| 232 | variable-initializer | 변수의 초기값을 지정합니다: statusMap = axes.ToDictionary(SelectAxisId, StringComparer.OrdinalIgnoreCase) |
| 279 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axisData.Values.GroupBy(SelectValue).OrderBy(SelectKey, StringComparer.OrdinalIgnoreCase).Select(BuildMOTION_STATION_STATUS).ToArray() |
| 279 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axisData.Values.GroupBy(SelectValue).OrderBy(SelectKey, StringComparer.OrdinalIgnoreCase).Select(BuildMOTION_STATION_STATUS) |
| 279 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axisData.Values.GroupBy(SelectValue).OrderBy(SelectKey, StringComparer.OrdinalIgnoreCase) |
| 279 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axisData.Values.GroupBy(SelectValue) |
| 279 | return | 호출자에게 값 또는 제어를 반환합니다: return _axisData.Values.GroupBy(SelectValue).OrderBy(SelectKey, StringComparer.OrdinalIgnoreCase).Select(BuildMOTION_STATION_STATUS).ToArray(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectAxisId` · L227–230

[Drilling.Common/Motion/CMotionManager.cs:227–230](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L227-L230)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectAxisId(Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 229 | return | 호출자에게 값 또는 제어를 반환합니다: return axis.AxisId; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectValue` · L233–236

[Drilling.Common/Motion/CMotionManager.cs:233–236](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L233-L236)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectValue(Drilling.Common.Motion.ST_MOTOR_DATA) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | Drilling.Common.Motion.ST_MOTOR_DATA | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 235 | NormalizeStationName | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeStationName(string) · Drilling.Common/Motion/CMotionManager.cs:1074 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeStationName(axis.StationName) |
| 235 | return | 호출자에게 값 또는 제어를 반환합니다: return NormalizeStationName(axis.StationName); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectKey` · L238–241

[Drilling.Common/Motion/CMotionManager.cs:238–241](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L238-L241)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectKey(System.Linq.IGrouping<string, Drilling.Common.Motion.ST_MOTOR_DATA>) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| group | System.Linq.IGrouping<string, Drilling.Common.Motion.ST_MOTOR_DATA> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 240 | return | 호출자에게 값 또는 제어를 반환합니다: return group.Key; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectMotor` · L243–246

[Drilling.Common/Motion/CMotionManager.cs:243–246](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L243-L246)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS? SelectMotor(Drilling.Common.Motion.ST_MOTOR_DATA) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS? |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | Drilling.Common.Motion.ST_MOTOR_DATA | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 245 | statusMap.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS>.TryGetValue(string, out Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS) |
| 245 | NormalizeAxisId | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeAxisId(string) · Drilling.Common/Motion/CMotionManager.cs:962 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: statusMap.TryGetValue(NormalizeAxisId(axis.Name), out var status) |
| 245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxisId(axis.Name) |
| 245 | conditional-expression | 조건에 따라 결과식을 선택합니다: statusMap.TryGetValue(NormalizeAxisId(axis.Name), out var status) ? status : null |
| 245 | return | 호출자에게 값 또는 제어를 반환합니다: return statusMap.TryGetValue(NormalizeAxisId(axis.Name), out var status) ? status : null; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `MatchesMotor` · L248–251

[Drilling.Common/Motion/CMotionManager.cs:248–251](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L248-L251)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool MatchesMotor(Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| status | Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 250 | return | 호출자에게 값 또는 제어를 반환합니다: return status is not null; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectAxisId2` · L253–256

[Drilling.Common/Motion/CMotionManager.cs:253–256](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L253-L256)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectAxisId2(Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| status | Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 255 | return | 호출자에게 값 또는 제어를 반환합니다: return status.AxisId; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectSystem` · L258–261

[Drilling.Common/Motion/CMotionManager.cs:258–261](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L258-L261)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectSystem(Drilling.Common.Motion.ST_MOTOR_DATA) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | Drilling.Common.Motion.ST_MOTOR_DATA | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 260 | return | 호출자에게 값 또는 제어를 반환합니다: return axis.System; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `MatchesItem` · L263–266

[Drilling.Common/Motion/CMotionManager.cs:263–266](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L263-L266)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool MatchesItem(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| system | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 265 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 265 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(system) |
| 265 | return | 호출자에게 값 또는 제어를 반환합니다: return !string.IsNullOrWhiteSpace(system); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `IsAlarmOn` · L268–271

[Drilling.Common/Motion/CMotionManager.cs:268–271](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L268-L271)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool IsAlarmOn(Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 270 | return | 호출자에게 값 또는 제어를 반환합니다: return axis.AlarmOn; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `BuildMOTION_STATION_STATUS` · L273–277

[Drilling.Common/Motion/CMotionManager.cs:273–277](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L273-L277)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.ST_MOTION_STATION_STATUS BuildMOTION_STATION_STATUS(System.Linq.IGrouping<string, Drilling.Common.Motion.ST_MOTOR_DATA>) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | Drilling.Common.Motion.ST_MOTION_STATION_STATUS |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| group | System.Linq.IGrouping<string, Drilling.Common.Motion.ST_MOTOR_DATA> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 275 | group.Select(SelectMotor).Where(MatchesMotor).Cast<ST_MOTOR_AXIS_STATUS>().OrderBy(SelectAxisId2, StringComparer.OrdinalIgnoreCase).ToArray | resolved | Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS[] System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS>.ToArray<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS>() |
| 275 | group.Select(SelectMotor).Where(MatchesMotor).Cast<ST_MOTOR_AXIS_STATUS>().OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS>.OrderBy<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS, string>(System.Func<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS, string>, System.Collections.Generic.IComparer<string>?) |
| 275 | group.Select(SelectMotor).Where(MatchesMotor).Cast<ST_MOTOR_AXIS_STATUS> | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS> System.Collections.IEnumerable.Cast<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS>() |
| 275 | group.Select(SelectMotor).Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?>.Where<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?>(System.Func<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?, bool>) |
| 275 | group.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_DATA>.Select<Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?>(System.Func<Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?>) |
| 276 | new ST_MOTION_STATION_STATUS | resolved | Drilling.Common.Motion.ST_MOTION_STATION_STATUS.ST_MOTION_STATION_STATUS(string, string, bool, System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS>) · Drilling.Common/Motion/CMotionManager.cs:1759 |
| 276 | group.Select(SelectSystem).FirstOrDefault | resolved | string? System.Collections.Generic.IEnumerable<string>.FirstOrDefault<string>(System.Func<string, bool>) |
| 276 | group.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_DATA>.Select<Drilling.Common.Motion.ST_MOTOR_DATA, string>(System.Func<Drilling.Common.Motion.ST_MOTOR_DATA, string>) |
| 276 | stationAxes.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS>.Any<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS>(System.Func<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 275 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(SelectMotor).Where(MatchesMotor).Cast<ST_MOTOR_AXIS_STATUS>().OrderBy(SelectAxisId2, StringComparer.OrdinalIgnoreCase).ToArray() |
| 275 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(SelectMotor).Where(MatchesMotor).Cast<ST_MOTOR_AXIS_STATUS>().OrderBy(SelectAxisId2, StringComparer.OrdinalIgnoreCase) |
| 275 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(SelectMotor).Where(MatchesMotor).Cast<ST_MOTOR_AXIS_STATUS>() |
| 275 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(SelectMotor).Where(MatchesMotor) |
| 275 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(SelectMotor) |
| 275 | local-declaration | 지역 변수를 선언합니다: var stationAxes = group.Select(SelectMotor).Where(MatchesMotor).Cast<ST_MOTOR_AXIS_STATUS>().OrderBy(SelectAxisId2, StringComparer.OrdinalIgnoreCase).ToArray(); |
| 275 | variable-initializer | 변수의 초기값을 지정합니다: stationAxes = group.Select(SelectMotor).Where(MatchesMotor).Cast<ST_MOTOR_AXIS_STATUS>().OrderBy(SelectAxisId2, StringComparer.OrdinalIgnoreCase).ToArray() |
| 276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MOTION_STATION_STATUS(group.Key, group.Select(SelectSystem).FirstOrDefault(MatchesItem) ?? "", stationAxes.Any(IsAlarmOn), stationAxes) |
| 276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(SelectSystem).FirstOrDefault(MatchesItem) |
| 276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(SelectSystem) |
| 276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stationAxes.Any(IsAlarmOn) |
| 276 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_MOTION_STATION_STATUS(group.Key, group.Select(SelectSystem).FirstOrDefault(MatchesItem) ?? "", stationAxes.Any(IsAlarmOn), stationAxes); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetControllerStatus` · L282–320

[Drilling.Common/Motion/CMotionManager.cs:282–320](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L282-L320)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS>> Drilling.Common.Motion.CMotionManager.GetControllerStatus(System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS>> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 284 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 318 | _axisData.Values.GroupBy(SelectValue, StringComparer.OrdinalIgnoreCase).Select(BuildMOTION_CONTROLLER_STATUS).OrderBy(SelectDevType, StringComparer.OrdinalIgnoreCase).ThenBy(SelectDevNo).ToArray | resolved | Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS[] System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS>.ToArray<Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS>() |
| 318 | _axisData.Values.GroupBy(SelectValue, StringComparer.OrdinalIgnoreCase).Select(BuildMOTION_CONTROLLER_STATUS).OrderBy(SelectDevType, StringComparer.OrdinalIgnoreCase).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS> System.Linq.IOrderedEnumerable<Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS>.ThenBy<Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS, int>(System.Func<Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS, int>) |
| 318 | _axisData.Values.GroupBy(SelectValue, StringComparer.OrdinalIgnoreCase).Select(BuildMOTION_CONTROLLER_STATUS).OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS>.OrderBy<Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS, string>(System.Func<Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS, string>, System.Collections.Generic.IComparer<string>?) |
| 318 | _axisData.Values.GroupBy(SelectValue, StringComparer.OrdinalIgnoreCase).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.Common.Motion.ST_MOTOR_DATA>>.Select<System.Linq.IGrouping<string, Drilling.Common.Motion.ST_MOTOR_DATA>, Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS>(System.Func<System.Linq.IGrouping<string, Drilling.Common.Motion.ST_MOTOR_DATA>, Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS>) |
| 318 | _axisData.Values.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.Common.Motion.ST_MOTOR_DATA>> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_DATA>.GroupBy<Drilling.Common.Motion.ST_MOTOR_DATA, string>(System.Func<Drilling.Common.Motion.ST_MOTOR_DATA, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 319 | Task.FromResult<IReadOnlyList<ST_MOTION_CONTROLLER_STATUS>> | resolved | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS>> System.Threading.Tasks.Task.FromResult<System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS>>(System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 284 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 318 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axisData.Values.GroupBy(SelectValue, StringComparer.OrdinalIgnoreCase).Select(BuildMOTION_CONTROLLER_STATUS).OrderBy(SelectDevType, StringComparer.OrdinalIgnoreCase).ThenBy(SelectDevNo).ToArray() |
| 318 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axisData.Values.GroupBy(SelectValue, StringComparer.OrdinalIgnoreCase).Select(BuildMOTION_CONTROLLER_STATUS).OrderBy(SelectDevType, StringComparer.OrdinalIgnoreCase).ThenBy(SelectDevNo) |
| 318 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axisData.Values.GroupBy(SelectValue, StringComparer.OrdinalIgnoreCase).Select(BuildMOTION_CONTROLLER_STATUS).OrderBy(SelectDevType, StringComparer.OrdinalIgnoreCase) |
| 318 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axisData.Values.GroupBy(SelectValue, StringComparer.OrdinalIgnoreCase).Select(BuildMOTION_CONTROLLER_STATUS) |
| 318 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axisData.Values.GroupBy(SelectValue, StringComparer.OrdinalIgnoreCase) |
| 318 | local-declaration | 지역 변수를 선언합니다: var status = _axisData.Values.GroupBy(SelectValue, StringComparer.OrdinalIgnoreCase).Select(BuildMOTION_CONTROLLER_STATUS).OrderBy(SelectDevType, StringComparer.OrdinalIgnoreCase).ThenBy(SelectDevNo).ToArray(); |
| 318 | variable-initializer | 변수의 초기값을 지정합니다: status = _axisData.Values.GroupBy(SelectValue, StringComparer.OrdinalIgnoreCase).Select(BuildMOTION_CONTROLLER_STATUS).OrderBy(SelectDevType, StringComparer.OrdinalIgnoreCase).ThenBy(SelectDevNo).ToArray() |
| 319 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.FromResult<IReadOnlyList<ST_MOTION_CONTROLLER_STATUS>>(status) |
| 319 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.FromResult<IReadOnlyList<ST_MOTION_CONTROLLER_STATUS>>(status); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectValue` · L285–288

[Drilling.Common/Motion/CMotionManager.cs:285–288](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L285-L288)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectValue(Drilling.Common.Motion.ST_MOTOR_DATA) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | Drilling.Common.Motion.ST_MOTOR_DATA | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 287 | GetControllerKey | resolved | string Drilling.Common.Motion.CMotionManager.GetControllerKey(string, int) · Drilling.Common/Motion/CMotionManager.cs:1079 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 287 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetControllerKey(axis.DevType, axis.DevNo) |
| 287 | return | 호출자에게 값 또는 제어를 반환합니다: return GetControllerKey(axis.DevType, axis.DevNo); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectItem` · L290–293

[Drilling.Common/Motion/CMotionManager.cs:290–293](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L290-L293)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectItem(Drilling.Common.Motion.ST_MOTOR_DATA) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | Drilling.Common.Motion.ST_MOTOR_DATA | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 292 | NormalizeAxisId | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeAxisId(string) · Drilling.Common/Motion/CMotionManager.cs:962 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxisId(axis.Name) |
| 292 | return | 호출자에게 값 또는 제어를 반환합니다: return NormalizeAxisId(axis.Name); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectAxis` · L295–298

[Drilling.Common/Motion/CMotionManager.cs:295–298](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L295-L298)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectAxis(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 297 | return | 호출자에게 값 또는 제어를 반환합니다: return axis; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `BuildMOTION_CONTROLLER_STATUS` · L300–306

[Drilling.Common/Motion/CMotionManager.cs:300–306](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L300-L306)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS BuildMOTION_CONTROLLER_STATUS(System.Linq.IGrouping<string, Drilling.Common.Motion.ST_MOTOR_DATA>) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| group | System.Linq.IGrouping<string, Drilling.Common.Motion.ST_MOTOR_DATA> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 302 | group.First | resolved | Drilling.Common.Motion.ST_MOTOR_DATA System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_DATA>.First<Drilling.Common.Motion.ST_MOTOR_DATA>() |
| 303 | _controllers.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionController>.TryGetValue(string, out Drilling.Common.Motion.CMotionController) |
| 304 | group.Select(SelectItem).OrderBy(SelectAxis, StringComparer.OrdinalIgnoreCase).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 304 | group.Select(SelectItem).OrderBy | resolved | System.Linq.IOrderedEnumerable<string> System.Collections.Generic.IEnumerable<string>.OrderBy<string, string>(System.Func<string, string>, System.Collections.Generic.IComparer<string>?) |
| 304 | group.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_DATA>.Select<Drilling.Common.Motion.ST_MOTOR_DATA, string>(System.Func<Drilling.Common.Motion.ST_MOTOR_DATA, string>) |
| 305 | new ST_MOTION_CONTROLLER_STATUS | resolved | Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS.ST_MOTION_CONTROLLER_STATUS(string, int, bool, bool, int, System.Collections.Generic.IReadOnlyList<string>) · Drilling.Common/Motion/CMotionManager.cs:1760 |
| 305 | NormalizeControllerName | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeControllerName(string) · Drilling.Common/Motion/CMotionManager.cs:1099 |
| 305 | .IsSimulation | resolved | bool Drilling.Common.Motion.CMotionController.IsSimulation() · Drilling.Common/Motion/CMotionManager.cs:1427 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.First() |
| 302 | local-declaration | 지역 변수를 선언합니다: var first = group.First(); |
| 302 | variable-initializer | 변수의 초기값을 지정합니다: first = group.First() |
| 303 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _controllers.TryGetValue(group.Key, out var controller) |
| 303 | local-declaration | 지역 변수를 선언합니다: var registered = _controllers.TryGetValue(group.Key, out var controller); |
| 303 | variable-initializer | 변수의 초기값을 지정합니다: registered = _controllers.TryGetValue(group.Key, out var controller) |
| 304 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(SelectItem).OrderBy(SelectAxis, StringComparer.OrdinalIgnoreCase).ToArray() |
| 304 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(SelectItem).OrderBy(SelectAxis, StringComparer.OrdinalIgnoreCase) |
| 304 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(SelectItem) |
| 304 | local-declaration | 지역 변수를 선언합니다: var axes = group.Select(SelectItem).OrderBy(SelectAxis, StringComparer.OrdinalIgnoreCase).ToArray(); |
| 304 | variable-initializer | 변수의 초기값을 지정합니다: axes = group.Select(SelectItem).OrderBy(SelectAxis, StringComparer.OrdinalIgnoreCase).ToArray() |
| 305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MOTION_CONTROLLER_STATUS(NormalizeControllerName(first.DevType), first.DevNo, registered, controller?.IsSimulation() ?? true, axes.Length, axes) |
| 305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeControllerName(first.DevType) |
| 305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .IsSimulation() |
| 305 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_MOTION_CONTROLLER_STATUS(NormalizeControllerName(first.DevType), first.DevNo, registered, controller?.IsSimulation() ?? true, axes.Length, axes); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectDevType` · L308–311

[Drilling.Common/Motion/CMotionManager.cs:308–311](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L308-L311)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectDevType(Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| item | Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 310 | return | 호출자에게 값 또는 제어를 반환합니다: return item.DevType; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectDevNo` · L313–316

[Drilling.Common/Motion/CMotionManager.cs:313–316](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L313-L316)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int SelectDevNo(Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| item | Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 315 | return | 호출자에게 값 또는 제어를 반환합니다: return item.DevNo; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `MoveAxis` · L322–325

[Drilling.Common/Motion/CMotionManager.cs:322–325](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L322-L325)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.MoveAxis(string, double, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axisId | string | None | False /  |
| targetPosition | double | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 324 | Move | resolved | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.Move(string, double, System.Threading.CancellationToken) · Drilling.Common/Motion/CMotionManager.cs:342 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 324 | await | 비동기 완료를 기다립니다: await Move(axisId, targetPosition, cancellationToken) |
| 324 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Move(axisId, targetPosition, cancellationToken) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ServoOn` · L327–330

[Drilling.Common/Motion/CMotionManager.cs:327–330](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L327-L330)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.ServoOn(string, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axisId | string | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 329 | ExecuteAxisCommand | resolved | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.ExecuteAxisCommand(string, Drilling.Common.Motion.EN_MOTION_COMMAND, double, System.Threading.CancellationToken, double?) · Drilling.Common/Motion/CMotionManager.cs:362 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 329 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxisCommand(axisId, EN_MOTION_COMMAND.ServoOn, cancellationToken: cancellationToken) |
| 329 | return | 호출자에게 값 또는 제어를 반환합니다: return ExecuteAxisCommand(axisId, EN_MOTION_COMMAND.ServoOn, cancellationToken: cancellationToken); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ServoOff` · L332–335

[Drilling.Common/Motion/CMotionManager.cs:332–335](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L332-L335)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.ServoOff(string, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axisId | string | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 334 | ExecuteAxisCommand | resolved | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.ExecuteAxisCommand(string, Drilling.Common.Motion.EN_MOTION_COMMAND, double, System.Threading.CancellationToken, double?) · Drilling.Common/Motion/CMotionManager.cs:362 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxisCommand(axisId, EN_MOTION_COMMAND.ServoOff, cancellationToken: cancellationToken) |
| 334 | return | 호출자에게 값 또는 제어를 반환합니다: return ExecuteAxisCommand(axisId, EN_MOTION_COMMAND.ServoOff, cancellationToken: cancellationToken); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Home` · L337–340

[Drilling.Common/Motion/CMotionManager.cs:337–340](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L337-L340)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.Home(string, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axisId | string | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 339 | ExecuteAxisCommand | resolved | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.ExecuteAxisCommand(string, Drilling.Common.Motion.EN_MOTION_COMMAND, double, System.Threading.CancellationToken, double?) · Drilling.Common/Motion/CMotionManager.cs:362 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxisCommand(axisId, EN_MOTION_COMMAND.Home, cancellationToken: cancellationToken) |
| 339 | return | 호출자에게 값 또는 제어를 반환합니다: return ExecuteAxisCommand(axisId, EN_MOTION_COMMAND.Home, cancellationToken: cancellationToken); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Move` · L342–345

[Drilling.Common/Motion/CMotionManager.cs:342–345](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L342-L345)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.Move(string, double, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axisId | string | None | False /  |
| targetPosition | double | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:324–324](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L324-L324) | Move | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 344 | ExecuteAxisCommand | resolved | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.ExecuteAxisCommand(string, Drilling.Common.Motion.EN_MOTION_COMMAND, double, System.Threading.CancellationToken, double?) · Drilling.Common/Motion/CMotionManager.cs:362 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxisCommand(axisId, EN_MOTION_COMMAND.MoveAbs, targetPosition, cancellationToken) |
| 344 | return | 호출자에게 값 또는 제어를 반환합니다: return ExecuteAxisCommand(axisId, EN_MOTION_COMMAND.MoveAbs, targetPosition, cancellationToken); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `MoveRel` · L347–350

[Drilling.Common/Motion/CMotionManager.cs:347–350](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L347-L350)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.MoveRel(string, double, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axisId | string | None | False /  |
| distance | double | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 349 | ExecuteAxisCommand | resolved | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.ExecuteAxisCommand(string, Drilling.Common.Motion.EN_MOTION_COMMAND, double, System.Threading.CancellationToken, double?) · Drilling.Common/Motion/CMotionManager.cs:362 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 349 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxisCommand(axisId, EN_MOTION_COMMAND.MoveRel, distance, cancellationToken) |
| 349 | return | 호출자에게 값 또는 제어를 반환합니다: return ExecuteAxisCommand(axisId, EN_MOTION_COMMAND.MoveRel, distance, cancellationToken); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Stop` · L352–355

[Drilling.Common/Motion/CMotionManager.cs:352–355](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L352-L355)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.Stop(string, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axisId | string | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:401–401](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L401-L401) | Stop | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 354 | ExecuteAxisCommand | resolved | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.ExecuteAxisCommand(string, Drilling.Common.Motion.EN_MOTION_COMMAND, double, System.Threading.CancellationToken, double?) · Drilling.Common/Motion/CMotionManager.cs:362 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxisCommand(axisId, EN_MOTION_COMMAND.Stop, cancellationToken: cancellationToken) |
| 354 | return | 호출자에게 값 또는 제어를 반환합니다: return ExecuteAxisCommand(axisId, EN_MOTION_COMMAND.Stop, cancellationToken: cancellationToken); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResetAlarm` · L357–360

[Drilling.Common/Motion/CMotionManager.cs:357–360](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L357-L360)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.ResetAlarm(string, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axisId | string | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 359 | ExecuteAxisCommand | resolved | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.ExecuteAxisCommand(string, Drilling.Common.Motion.EN_MOTION_COMMAND, double, System.Threading.CancellationToken, double?) · Drilling.Common/Motion/CMotionManager.cs:362 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxisCommand(axisId, EN_MOTION_COMMAND.ResetAlarm, cancellationToken: cancellationToken) |
| 359 | return | 호출자에게 값 또는 제어를 반환합니다: return ExecuteAxisCommand(axisId, EN_MOTION_COMMAND.ResetAlarm, cancellationToken: cancellationToken); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteAxisCommand` · L362–397

[Drilling.Common/Motion/CMotionManager.cs:362–397](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L362-L397)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.ExecuteAxisCommand(string, Drilling.Common.Motion.EN_MOTION_COMMAND, double, System.Threading.CancellationToken, double?) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axisId | string | None | False /  |
| command | Drilling.Common.Motion.EN_MOTION_COMMAND | None | False /  |
| parameter | double | None | True / 0 |
| cancellationToken | System.Threading.CancellationToken | None | True / null |
| parameter2 | double? | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:329–329](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L329-L329) | ExecuteAxisCommand | False |
| [Drilling.Common/Motion/CMotionManager.cs:334–334](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L334-L334) | ExecuteAxisCommand | False |
| [Drilling.Common/Motion/CMotionManager.cs:339–339](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L339-L339) | ExecuteAxisCommand | False |
| [Drilling.Common/Motion/CMotionManager.cs:344–344](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L344-L344) | ExecuteAxisCommand | False |
| [Drilling.Common/Motion/CMotionManager.cs:349–349](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L349-L349) | ExecuteAxisCommand | False |
| [Drilling.Common/Motion/CMotionManager.cs:354–354](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L354-L354) | ExecuteAxisCommand | False |
| [Drilling.Common/Motion/CMotionManager.cs:359–359](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L359-L359) | ExecuteAxisCommand | False |
| [Drilling.Common/Motion/CMotionManager.cs:431–431](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L431-L431) | ExecuteAxisCommand | False |
| [Drilling.Common/Motion/CMotionManager.cs:489–489](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L489-L489) | ExecuteAxisCommand | False |
| [Drilling.Common/Motion/CMotionManager.cs:496–496](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L496-L496) | ExecuteAxisCommand | False |
| [Drilling.Common/Motion/CMotionManager.cs:551–551](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L551-L551) | ExecuteAxisCommand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 364 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 365 | NormalizeAxisId | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeAxisId(string) · Drilling.Common/Motion/CMotionManager.cs:962 |
| 366 | _axisData.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.ST_MOTOR_DATA>.TryGetValue(string, out Drilling.Common.Motion.ST_MOTOR_DATA) |
| 368 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 371 | _axes.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE>.TryGetValue(string, out Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE) |
| 373 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 376 | IsAxisSimulation | resolved | bool Drilling.Common.Motion.CMotionManager.IsAxisSimulation(Drilling.Common.Motion.ST_MOTOR_DATA) · Drilling.Common/Motion/CMotionManager.cs:539 |
| 379 | UpdateSimulatedAxisPosition | resolved | void Drilling.Common.Motion.CMotionManager.UpdateSimulatedAxisPosition(Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE, long) · Drilling.Common/Motion/CMotionManager.cs:633 |
| 379 | Stopwatch.GetTimestamp | resolved | long System.Diagnostics.Stopwatch.GetTimestamp() |
| 382 | ValidateAxisCommand | resolved | void Drilling.Common.Motion.CMotionManager.ValidateAxisCommand(Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE, Drilling.Common.Motion.EN_MOTION_COMMAND, double, double?) · Drilling.Common/Motion/CMotionManager.cs:697 |
| 385 | _controllers.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionController>.TryGetValue(string, out Drilling.Common.Motion.CMotionController) |
| 385 | GetControllerKey | resolved | string Drilling.Common.Motion.CMotionManager.GetControllerKey(string, int) · Drilling.Common/Motion/CMotionManager.cs:1079 |
| 387 | CreateMotionControllerNotRegisteredException | resolved | System.InvalidOperationException Drilling.Common.Motion.CMotionManager.CreateMotionControllerNotRegisteredException(string, int) · Drilling.Common/Motion/CMotionManager.cs:1094 |
| 390 | controller.IsSimulation | resolved | bool Drilling.Common.Motion.CMotionController.IsSimulation() · Drilling.Common/Motion/CMotionManager.cs:1427 |
| 392 | controller.ExecuteAxisCommand | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionController.ExecuteAxisCommand(Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.EN_MOTION_COMMAND, double, System.Threading.CancellationToken, double?) · Drilling.Common/Motion/CMotionManager.cs:1465 |
| 396 | ApplyAxisCommand | resolved | void Drilling.Common.Motion.CMotionManager.ApplyAxisCommand(string, Drilling.Common.Motion.EN_MOTION_COMMAND, double, double, bool) · Drilling.Common/Motion/CMotionManager.cs:774 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 364 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 365 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxisId(axisId) |
| 365 | local-declaration | 지역 변수를 선언합니다: var normalizedAxisId = NormalizeAxisId(axisId); |
| 365 | variable-initializer | 변수의 초기값을 지정합니다: normalizedAxisId = NormalizeAxisId(axisId) |
| 366 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axisData.TryGetValue(normalizedAxisId, out var axisData) |
| 366 | if | 조건에 따라 분기합니다: if (!_axisData.TryGetValue(normalizedAxisId, out var axisData)) |
| 368 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Motion axis was not registered in JHMI_MOTOR.csv: {axisId}") |
| 368 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Motion axis was not registered in JHMI_MOTOR.csv: {axisId}"); |
| 371 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axes.TryGetValue(normalizedAxisId, out var axisState) |
| 371 | if | 조건에 따라 분기합니다: if (!_axes.TryGetValue(normalizedAxisId, out var axisState)) |
| 373 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Motion axis state was not registered: {axisId}") |
| 373 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Motion axis state was not registered: {axisId}"); |
| 376 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsAxisSimulation(axisData) |
| 376 | local-declaration | 지역 변수를 선언합니다: var isSimulation = IsAxisSimulation(axisData); |
| 376 | variable-initializer | 변수의 초기값을 지정합니다: isSimulation = IsAxisSimulation(axisData) |
| 377 | if | 조건에 따라 분기합니다: if (isSimulation) |
| 379 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateSimulatedAxisPosition(axisData, axisState, Stopwatch.GetTimestamp()) |
| 379 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetTimestamp() |
| 382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateAxisCommand(axisData, axisState, command, parameter, parameter2) |
| 383 | if | 조건에 따라 분기합니다: if (!_simulationMode) |
| 385 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _controllers.TryGetValue(GetControllerKey(axisData.DevType, axisData.DevNo), out var controller) |
| 385 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetControllerKey(axisData.DevType, axisData.DevNo) |
| 385 | if | 조건에 따라 분기합니다: if (!_controllers.TryGetValue(GetControllerKey(axisData.DevType, axisData.DevNo), out var controller)) |
| 387 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateMotionControllerNotRegisteredException(axisData.DevType, axisData.DevNo) |
| 387 | throw | 예외를 발생/전달합니다: throw CreateMotionControllerNotRegisteredException(axisData.DevType, axisData.DevNo); |
| 390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.IsSimulation() |
| 390 | if | 조건에 따라 분기합니다: if (!controller.IsSimulation()) |
| 392 | await | 비동기 완료를 기다립니다: await controller.ExecuteAxisCommand(axisData, command, parameter, cancellationToken, parameter2) |
| 392 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.ExecuteAxisCommand(axisData, command, parameter, cancellationToken, parameter2) |
| 396 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ApplyAxisCommand(normalizedAxisId, command, parameter, parameter2 ?? 0.0, isSimulation) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteAxisCommand"]
 N0["L366 if"]
 M -->|포함| N0
 N1["L371 if"]
 M -->|포함| N1
 N2["L377 if"]
 M -->|포함| N2
 N3["L383 if"]
 M -->|포함| N3
 N4["L385 if"]
 N3 -->|포함| N4
 N5["L390 if"]
 N3 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `StopMotion` · L399–402

[Drilling.Common/Motion/CMotionManager.cs:399–402](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L399-L402)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.StopMotion(string, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axisId | string | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 401 | Stop | resolved | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.Stop(string, System.Threading.CancellationToken) · Drilling.Common/Motion/CMotionManager.cs:352 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 401 | await | 비동기 완료를 기다립니다: await Stop(axisId, cancellationToken) |
| 401 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stop(axisId, cancellationToken) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetOutput` · L404–425

[Drilling.Common/Motion/CMotionManager.cs:404–425](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L404-L425)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.SetOutput(string, bool, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| ioName | string | None | False /  |
| isOn | bool | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:525–525](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L525-L525) | SetOutput | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 406 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 407 | GetIoChannelOrThrow | resolved | Drilling.Common.Motion.CMotionManager.ST_IO_STATE Drilling.Common.Motion.CMotionManager.GetIoChannelOrThrow(string) · Drilling.Common/Motion/CMotionManager.cs:972 |
| 410 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 410 | FormatIoReference | resolved | string Drilling.Common.Motion.CMotionManager.FormatIoReference(Drilling.Common.Motion.CMotionManager.ST_IO_STATE) · Drilling.Common/Motion/CMotionManager.cs:1022 |
| 413 | GetMotionController | resolved | Drilling.Common.Motion.CMotionController? Drilling.Common.Motion.CMotionManager.GetMotionController(string, int) · Drilling.Common/Motion/CMotionManager.cs:534 |
| 416 | CreateMotionControllerNotRegisteredException | resolved | System.InvalidOperationException Drilling.Common.Motion.CMotionManager.CreateMotionControllerNotRegisteredException(string, int) · Drilling.Common/Motion/CMotionManager.cs:1094 |
| 419 | controller.IsSimulation | resolved | bool Drilling.Common.Motion.CMotionController.IsSimulation() · Drilling.Common/Motion/CMotionManager.cs:1427 |
| 421 | controller.SetOutput | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionController.SetOutput(string, bool, System.Threading.CancellationToken) · Drilling.Common/Motion/CMotionManager.cs:1470 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 406 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 407 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetIoChannelOrThrow(ioName) |
| 407 | local-declaration | 지역 변수를 선언합니다: var channel = GetIoChannelOrThrow(ioName); |
| 407 | variable-initializer | 변수의 초기값을 지정합니다: channel = GetIoChannelOrThrow(ioName) |
| 408 | if | 조건에 따라 분기합니다: if (!channel.IsOutput) |
| 410 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Motion IO is input only: {FormatIoReference(channel)}") |
| 410 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatIoReference(channel) |
| 410 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Motion IO is input only: {FormatIoReference(channel)}"); |
| 413 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetMotionController(channel.DevType, channel.DevNo) |
| 413 | local-declaration | 지역 변수를 선언합니다: var controller = GetMotionController(channel.DevType, channel.DevNo); |
| 413 | variable-initializer | 변수의 초기값을 지정합니다: controller = GetMotionController(channel.DevType, channel.DevNo) |
| 414 | if | 조건에 따라 분기합니다: if (!_simulationMode && controller is null) |
| 416 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateMotionControllerNotRegisteredException(channel.DevType, channel.DevNo) |
| 416 | throw | 예외를 발생/전달합니다: throw CreateMotionControllerNotRegisteredException(channel.DevType, channel.DevNo); |
| 419 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.IsSimulation() |
| 419 | if | 조건에 따라 분기합니다: if (!_simulationMode && controller is not null && !controller.IsSimulation()) |
| 421 | await | 비동기 완료를 기다립니다: await controller.SetOutput(channel.Address, isOn, cancellationToken) |
| 421 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.SetOutput(channel.Address, isOn, cancellationToken) |
| 424 | assignment | 값을 대상에 대입합니다: channel.IsOn = isOn |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetOutput"]
 N0["L408 if"]
 M -->|포함| N0
 N1["L414 if"]
 M -->|포함| N1
 N2["L419 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteMotionCommand` · L427–438

[Drilling.Common/Motion/CMotionManager.cs:427–438](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L427-L438)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT> Drilling.Common.Motion.CMotionManager.ExecuteMotionCommand(string, Drilling.Common.Motion.EN_MOTION_COMMAND, double, System.Threading.CancellationToken, double?) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axisId | string | None | False /  |
| command | Drilling.Common.Motion.EN_MOTION_COMMAND | None | False /  |
| parameter | double | None | True / 0 |
| cancellationToken | System.Threading.CancellationToken | None | True / null |
| parameter2 | double? | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:5110–5110](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L5110-L5110) | _motionManager.ExecuteMotionCommand | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:5197–5197](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L5197-L5197) | _motionManager.ExecuteMotionCommand | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:5244–5244](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L5244-L5244) | _motionManager.ExecuteMotionCommand | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:5274–5274](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L5274-L5274) | _motionManager.ExecuteMotionCommand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 431 | ExecuteAxisCommand | resolved | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.ExecuteAxisCommand(string, Drilling.Common.Motion.EN_MOTION_COMMAND, double, System.Threading.CancellationToken, double?) · Drilling.Common/Motion/CMotionManager.cs:362 |
| 432 | new ST_DEVICE_COMMAND_RESULT | resolved | Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT.ST_DEVICE_COMMAND_RESULT(bool, string) · Drilling.Common/Interface/CInterfaceManager.cs:3034 |
| 432 | FormatMotionCommand | resolved | string Drilling.Common.Motion.CMotionManager.FormatMotionCommand(Drilling.Common.Motion.EN_MOTION_COMMAND) · Drilling.Common/Motion/CMotionManager.cs:1104 |
| 436 | new ST_DEVICE_COMMAND_RESULT | resolved | Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT.ST_DEVICE_COMMAND_RESULT(bool, string) · Drilling.Common/Interface/CInterfaceManager.cs:3034 |
| 436 | FormatMotionCommand | resolved | string Drilling.Common.Motion.CMotionManager.FormatMotionCommand(Drilling.Common.Motion.EN_MOTION_COMMAND) · Drilling.Common/Motion/CMotionManager.cs:1104 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 429 | try | 예외 처리 범위입니다: try |
| 431 | await | 비동기 완료를 기다립니다: await ExecuteAxisCommand(axisId, command, parameter, cancellationToken, parameter2) |
| 431 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxisCommand(axisId, command, parameter, cancellationToken, parameter2) |
| 432 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_DEVICE_COMMAND_RESULT(true, $"Motion {axisId} {FormatMotionCommand(command)} OK.") |
| 432 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatMotionCommand(command) |
| 432 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_DEVICE_COMMAND_RESULT(true, $"Motion {axisId} {FormatMotionCommand(command)} OK."); |
| 434 | catch | 지정 예외를 처리합니다: catch (Exception exception) when (exception is InvalidOperationException or TimeoutException or IOException) |
| 436 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_DEVICE_COMMAND_RESULT(false, $"Motion {axisId} {FormatMotionCommand(command)} failed. {exception.Message}") |
| 436 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatMotionCommand(command) |
| 436 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_DEVICE_COMMAND_RESULT(false, $"Motion {axisId} {FormatMotionCommand(command)} failed. {exception.Message}"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteMotionCommand"]
 N0["L429 try"]
 M -->|포함| N0
 N1["L434 catch"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteAbsoluteMoves` · L440–517

[Drilling.Common/Motion/CMotionManager.cs:440–517](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L440-L517)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT> Drilling.Common.Motion.CMotionManager.ExecuteAbsoluteMoves(System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTION_ABS_MOVE_REQUEST>, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| requests | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTION_ABS_MOVE_REQUEST> | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:5150–5150](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L5150-L5150) | _motionManager.ExecuteAbsoluteMoves | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 442 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 445 | new ST_DEVICE_COMMAND_RESULT | resolved | Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT.ST_DEVICE_COMMAND_RESULT(bool, string) · Drilling.Common/Interface/CInterfaceManager.cs:3034 |
| 448 | new List<ST_MOTION_ABS_MOVE_REQUEST> | resolved | System.Collections.Generic.List<Drilling.Common.Motion.ST_MOTION_ABS_MOVE_REQUEST>.List(int) |
| 449 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 450 | new List<string> | resolved | System.Collections.Generic.List<string>.List(int) |
| 460 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 461 | NormalizeAxisId | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeAxisId(string) · Drilling.Common/Motion/CMotionManager.cs:962 |
| 462 | uniqueAxisIds.Add | resolved | bool System.Collections.Generic.HashSet<string>.Add(string) |
| 464 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 467 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 467 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 467 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 469 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 472 | _axisData.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.ST_MOTOR_DATA>.TryGetValue(string, out Drilling.Common.Motion.ST_MOTOR_DATA) |
| 472 | _axes.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE>.TryGetValue(string, out Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE) |
| 474 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 477 | IsAxisSimulation | resolved | bool Drilling.Common.Motion.CMotionManager.IsAxisSimulation(Drilling.Common.Motion.ST_MOTOR_DATA) · Drilling.Common/Motion/CMotionManager.cs:539 |
| 479 | UpdateSimulatedAxisPosition | resolved | void Drilling.Common.Motion.CMotionManager.UpdateSimulatedAxisPosition(Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE, long) · Drilling.Common/Motion/CMotionManager.cs:633 |
| 479 | Stopwatch.GetTimestamp | resolved | long System.Diagnostics.Stopwatch.GetTimestamp() |
| 482 | ValidateAxisCommand | resolved | void Drilling.Common.Motion.CMotionManager.ValidateAxisCommand(Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE, Drilling.Common.Motion.EN_MOTION_COMMAND, double, double?) · Drilling.Common/Motion/CMotionManager.cs:697 |
| 483 | normalizedRequests.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Motion.ST_MOTION_ABS_MOVE_REQUEST>.Add(Drilling.Common.Motion.ST_MOTION_ABS_MOVE_REQUEST) |
| 489 | ExecuteAxisCommand | resolved | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.ExecuteAxisCommand(string, Drilling.Common.Motion.EN_MOTION_COMMAND, double, System.Threading.CancellationToken, double?) · Drilling.Common/Motion/CMotionManager.cs:362 |
| 495 | startedAxisIds.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 496 | ExecuteAxisCommand | resolved | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.ExecuteAxisCommand(string, Drilling.Common.Motion.EN_MOTION_COMMAND, double, System.Threading.CancellationToken, double?) · Drilling.Common/Motion/CMotionManager.cs:362 |
| 499 | new ST_DEVICE_COMMAND_RESULT | resolved | Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT.ST_DEVICE_COMMAND_RESULT(bool, string) · Drilling.Common/Interface/CInterfaceManager.cs:3034 |
| 499 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 499 | normalizedRequests.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTION_ABS_MOVE_REQUEST>.Select<Drilling.Common.Motion.ST_MOTION_ABS_MOVE_REQUEST, string>(System.Func<Drilling.Common.Motion.ST_MOTION_ABS_MOVE_REQUEST, string>) |
| 503 | StopStartedAxes | resolved | System.Threading.Tasks.Task<System.AggregateException?> Drilling.Common.Motion.CMotionManager.StopStartedAxes(System.Collections.Generic.IReadOnlyList<string>) · Drilling.Common/Motion/CMotionManager.cs:544 |
| 506 | new AggregateException | resolved | System.AggregateException.AggregateException(string?, params System.Exception[]) |
| 513 | StopStartedAxes | resolved | System.Threading.Tasks.Task<System.AggregateException?> Drilling.Common.Motion.CMotionManager.StopStartedAxes(System.Collections.Generic.IReadOnlyList<string>) · Drilling.Common/Motion/CMotionManager.cs:544 |
| 514 | FormatAggregateException | resolved | string Drilling.Common.Motion.CMotionManager.FormatAggregateException(System.AggregateException) · Drilling.Common/Motion/CMotionManager.cs:1120 |
| 515 | new ST_DEVICE_COMMAND_RESULT | resolved | Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT.ST_DEVICE_COMMAND_RESULT(bool, string) · Drilling.Common/Interface/CInterfaceManager.cs:3034 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 442 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 443 | if | 조건에 따라 분기합니다: if (requests is null &#124;&#124; requests.Count == 0) |
| 445 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_DEVICE_COMMAND_RESULT(false, "XPS MULTI MOVE requires at least one axis.") |
| 445 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_DEVICE_COMMAND_RESULT(false, "XPS MULTI MOVE requires at least one axis."); |
| 448 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<ST_MOTION_ABS_MOVE_REQUEST>(requests.Count) |
| 448 | local-declaration | 지역 변수를 선언합니다: var normalizedRequests = new List<ST_MOTION_ABS_MOVE_REQUEST>(requests.Count); |
| 448 | variable-initializer | 변수의 초기값을 지정합니다: normalizedRequests = new List<ST_MOTION_ABS_MOVE_REQUEST>(requests.Count) |
| 449 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.OrdinalIgnoreCase) |
| 449 | local-declaration | 지역 변수를 선언합니다: var uniqueAxisIds = new HashSet<string>(StringComparer.OrdinalIgnoreCase); |
| 449 | variable-initializer | 변수의 초기값을 지정합니다: uniqueAxisIds = new HashSet<string>(StringComparer.OrdinalIgnoreCase) |
| 450 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<string>(requests.Count) |
| 450 | local-declaration | 지역 변수를 선언합니다: var startedAxisIds = new List<string>(requests.Count); |
| 450 | variable-initializer | 변수의 초기값을 지정합니다: startedAxisIds = new List<string>(requests.Count) |
| 456 | try | 예외 처리 범위입니다: try |
| 458 | foreach | 컬렉션 요소를 순회합니다: foreach (var request in requests) |
| 460 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 461 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxisId(request.AxisId) |
| 461 | local-declaration | 지역 변수를 선언합니다: var axisId = NormalizeAxisId(request.AxisId); |
| 461 | variable-initializer | 변수의 초기값을 지정합니다: axisId = NormalizeAxisId(request.AxisId) |
| 462 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: uniqueAxisIds.Add(axisId) |
| 462 | if | 조건에 따라 분기합니다: if (!uniqueAxisIds.Add(axisId)) |
| 464 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"XPS MULTI MOVE contains a duplicate axis: {axisId}") |
| 464 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"XPS MULTI MOVE contains a duplicate axis: {axisId}"); |
| 467 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(request.TargetPosition) |
| 467 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(request.Speed) |
| 467 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(request.Acceleration) |
| 467 | if | 조건에 따라 분기합니다: if (!double.IsFinite(request.TargetPosition) &#124;&#124; !double.IsFinite(request.Speed) &#124;&#124; !double.IsFinite(request.Acceleration) &#124;&#124; request.Speed <= 0.0 &#124;&#124; request.Acceleration <= 0.0) |
| 469 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"XPS MULTI MOVE values are invalid. Axis={axisId}, Target={request.TargetPosition}, Speed={request.Speed}, Acc={request.Acceleration}") |
| 469 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"XPS MULTI MOVE values are invalid. Axis={axisId}, Target={request.TargetPosition}, Speed={request.Speed}, Acc={request.Acceleration}"); |
| 472 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axisData.TryGetValue(axisId, out var axisData) |
| 472 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axes.TryGetValue(axisId, out var axisState) |
| 472 | if | 조건에 따라 분기합니다: if (!_axisData.TryGetValue(axisId, out var axisData) &#124;&#124; !_axes.TryGetValue(axisId, out var axisState)) |
| 474 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Motion axis was not registered in JHMI_MOTOR.csv: {request.AxisId}") |
| 474 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Motion axis was not registered in JHMI_MOTOR.csv: {request.AxisId}"); |
| 477 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsAxisSimulation(axisData) |
| 477 | if | 조건에 따라 분기합니다: if (IsAxisSimulation(axisData)) |
| 479 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateSimulatedAxisPosition(axisData, axisState, Stopwatch.GetTimestamp()) |
| 479 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetTimestamp() |
| 482 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateAxisCommand(axisData, axisState, EN_MOTION_COMMAND.MoveAbs, request.TargetPosition, parameter2: null) |
| 483 | assignment | 값을 대상에 대입합니다: AxisId = axisId |
| 483 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: normalizedRequests.Add(request with { AxisId = axisId }) |
| 487 | foreach | 컬렉션 요소를 순회합니다: foreach (var request in normalizedRequests) |
| 489 | await | 비동기 완료를 기다립니다: await ExecuteAxisCommand(request.AxisId, EN_MOTION_COMMAND.SetProfile, request.Speed, cancellationToken, request.Acceleration) |
| 489 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxisCommand(request.AxisId, EN_MOTION_COMMAND.SetProfile, request.Speed, cancellationToken, request.Acceleration) |
| 492 | foreach | 컬렉션 요소를 순회합니다: foreach (var request in normalizedRequests) |
| 495 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: startedAxisIds.Add(request.AxisId) |
| 496 | await | 비동기 완료를 기다립니다: await ExecuteAxisCommand(request.AxisId, EN_MOTION_COMMAND.MoveAbs, request.TargetPosition, cancellationToken) |
| 496 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxisCommand(request.AxisId, EN_MOTION_COMMAND.MoveAbs, request.TargetPosition, cancellationToken) |
| 499 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_DEVICE_COMMAND_RESULT(true, $"XPS MULTI ABS MOVE OK. Axes={string.Join(",", normalizedRequests.Select(SelectAxisId))}") |
| 499 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(",", normalizedRequests.Select(SelectAxisId)) |
| 499 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: normalizedRequests.Select(SelectAxisId) |
| 499 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_DEVICE_COMMAND_RESULT(true, $"XPS MULTI ABS MOVE OK. Axes={string.Join(",", normalizedRequests.Select(SelectAxisId))}"); |
| 501 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException cancellationException) |
| 503 | await | 비동기 완료를 기다립니다: await StopStartedAxes(startedAxisIds) |
| 503 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StopStartedAxes(startedAxisIds) |
| 503 | local-declaration | 지역 변수를 선언합니다: var stopFailure = await StopStartedAxes(startedAxisIds); |
| 503 | variable-initializer | 변수의 초기값을 지정합니다: stopFailure = await StopStartedAxes(startedAxisIds) |
| 504 | if | 조건에 따라 분기합니다: if (stopFailure is not null) |
| 506 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new AggregateException("XPS MULTI ABS MOVE was cancelled and one or more safety stops failed.", cancellationException, stopFailure) |
| 506 | throw | 예외를 발생/전달합니다: throw new AggregateException("XPS MULTI ABS MOVE was cancelled and one or more safety stops failed.", cancellationException, stopFailure); |
| 509 | throw | 예외를 발생/전달합니다: throw; |
| 511 | catch | 지정 예외를 처리합니다: catch (Exception exception) when (exception is InvalidOperationException or TimeoutException or IOException) |
| 513 | await | 비동기 완료를 기다립니다: await StopStartedAxes(startedAxisIds) |
| 513 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StopStartedAxes(startedAxisIds) |
| 513 | local-declaration | 지역 변수를 선언합니다: var stopFailure = await StopStartedAxes(startedAxisIds); |
| 513 | variable-initializer | 변수의 초기값을 지정합니다: stopFailure = await StopStartedAxes(startedAxisIds) |
| 514 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatAggregateException(stopFailure) |
| 514 | conditional-expression | 조건에 따라 결과식을 선택합니다: stopFailure is null ? "" : $" SAFETY STOP FAILED. {FormatAggregateException(stopFailure)}" |
| 514 | local-declaration | 지역 변수를 선언합니다: var stopFailureMessage = stopFailure is null ? "" : $" SAFETY STOP FAILED. {FormatAggregateException(stopFailure)}"; |
| 514 | variable-initializer | 변수의 초기값을 지정합니다: stopFailureMessage = stopFailure is null ? "" : $" SAFETY STOP FAILED. {FormatAggregateException(stopFailure)}" |
| 515 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_DEVICE_COMMAND_RESULT(false, $"XPS MULTI ABS MOVE failed. {exception.Message}{stopFailureMessage}") |
| 515 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_DEVICE_COMMAND_RESULT(false, $"XPS MULTI ABS MOVE failed. {exception.Message}{stopFailureMessage}"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteAbsoluteMoves"]
 N0["L443 if"]
 M -->|포함| N0
 N1["L456 try"]
 M -->|포함| N1
 N2["L458 foreach"]
 N1 -->|포함| N2
 N3["L462 if"]
 N2 -->|포함| N3
 N4["L467 if"]
 N2 -->|포함| N4
 N5["L472 if"]
 N2 -->|포함| N5
 N6["L477 if"]
 N2 -->|포함| N6
 N7["L487 foreach"]
 N1 -->|포함| N7
 N8["L492 foreach"]
 N1 -->|포함| N8
 N9["L501 catch"]
 N1 -->|포함| N9
 N10["L504 if"]
 N9 -->|포함| N10
 N11["L511 catch"]
 N1 -->|포함| N11
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectAxisId` · L451–454

[Drilling.Common/Motion/CMotionManager.cs:451–454](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L451-L454)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectAxisId(Drilling.Common.Motion.ST_MOTION_ABS_MOVE_REQUEST) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| request | Drilling.Common.Motion.ST_MOTION_ABS_MOVE_REQUEST | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 453 | return | 호출자에게 값 또는 제어를 반환합니다: return request.AxisId; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetOutputCommand` · L519–532

[Drilling.Common/Motion/CMotionManager.cs:519–532](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L519-L532)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT> Drilling.Common.Motion.CMotionManager.SetOutputCommand(string, bool, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| ioName | string | None | False /  |
| isOn | bool | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 524 | GetIoChannelOrThrow | resolved | Drilling.Common.Motion.CMotionManager.ST_IO_STATE Drilling.Common.Motion.CMotionManager.GetIoChannelOrThrow(string) · Drilling.Common/Motion/CMotionManager.cs:972 |
| 525 | SetOutput | resolved | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.SetOutput(string, bool, System.Threading.CancellationToken) · Drilling.Common/Motion/CMotionManager.cs:404 |
| 526 | new ST_DEVICE_COMMAND_RESULT | resolved | Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT.ST_DEVICE_COMMAND_RESULT(bool, string) · Drilling.Common/Interface/CInterfaceManager.cs:3034 |
| 526 | FormatIoReference | resolved | string Drilling.Common.Motion.CMotionManager.FormatIoReference(Drilling.Common.Motion.CMotionManager.ST_IO_STATE) · Drilling.Common/Motion/CMotionManager.cs:1022 |
| 530 | new ST_DEVICE_COMMAND_RESULT | resolved | Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT.ST_DEVICE_COMMAND_RESULT(bool, string) · Drilling.Common/Interface/CInterfaceManager.cs:3034 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 521 | conditional-expression | 조건에 따라 결과식을 선택합니다: isOn ? "ON" : "OFF" |
| 521 | local-declaration | 지역 변수를 선언합니다: var command = isOn ? "ON" : "OFF"; |
| 521 | variable-initializer | 변수의 초기값을 지정합니다: command = isOn ? "ON" : "OFF" |
| 522 | try | 예외 처리 범위입니다: try |
| 524 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetIoChannelOrThrow(ioName) |
| 524 | local-declaration | 지역 변수를 선언합니다: var channel = GetIoChannelOrThrow(ioName); |
| 524 | variable-initializer | 변수의 초기값을 지정합니다: channel = GetIoChannelOrThrow(ioName) |
| 525 | await | 비동기 완료를 기다립니다: await SetOutput(channel.Address, isOn, cancellationToken) |
| 525 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetOutput(channel.Address, isOn, cancellationToken) |
| 526 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_DEVICE_COMMAND_RESULT(true, $"Motion IO {FormatIoReference(channel)} {command} OK.") |
| 526 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatIoReference(channel) |
| 526 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_DEVICE_COMMAND_RESULT(true, $"Motion IO {FormatIoReference(channel)} {command} OK."); |
| 528 | catch | 지정 예외를 처리합니다: catch (Exception exception) when (exception is InvalidOperationException or TimeoutException or IOException) |
| 530 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_DEVICE_COMMAND_RESULT(false, $"Motion IO {ioName} {command} failed. {exception.Message}") |
| 530 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_DEVICE_COMMAND_RESULT(false, $"Motion IO {ioName} {command} failed. {exception.Message}"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetOutputCommand"]
 N0["L522 try"]
 M -->|포함| N0
 N1["L528 catch"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetMotionController` · L534–537

[Drilling.Common/Motion/CMotionManager.cs:534–537](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L534-L537)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.CMotionController? Drilling.Common.Motion.CMotionManager.GetMotionController(string, int) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Motion.CMotionController? |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| devType | string | None | False /  |
| devNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:413–413](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L413-L413) | GetMotionController | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 536 | _controllers.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionController>.TryGetValue(string, out Drilling.Common.Motion.CMotionController) |
| 536 | GetControllerKey | resolved | string Drilling.Common.Motion.CMotionManager.GetControllerKey(string, int) · Drilling.Common/Motion/CMotionManager.cs:1079 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 536 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _controllers.TryGetValue(GetControllerKey(devType, devNo), out var controller) |
| 536 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetControllerKey(devType, devNo) |
| 536 | conditional-expression | 조건에 따라 결과식을 선택합니다: _controllers.TryGetValue(GetControllerKey(devType, devNo), out var controller) ? controller : null |
| 536 | return | 호출자에게 값 또는 제어를 반환합니다: return _controllers.TryGetValue(GetControllerKey(devType, devNo), out var controller) ? controller : null; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsAxisSimulation` · L539–542

[Drilling.Common/Motion/CMotionManager.cs:539–542](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L539-L542)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CMotionManager.IsAxisSimulation(Drilling.Common.Motion.ST_MOTOR_DATA) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axisData | Drilling.Common.Motion.ST_MOTOR_DATA | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:184–184](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L184-L184) | IsAxisSimulation | False |
| [Drilling.Common/Motion/CMotionManager.cs:376–376](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L376-L376) | IsAxisSimulation | False |
| [Drilling.Common/Motion/CMotionManager.cs:477–477](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L477-L477) | IsAxisSimulation | False |
| [Drilling.Common/Motion/CMotionManager.cs:624–624](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L624-L624) | IsAxisSimulation | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 541 | _controllers.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionController>.TryGetValue(string, out Drilling.Common.Motion.CMotionController) |
| 541 | GetControllerKey | resolved | string Drilling.Common.Motion.CMotionManager.GetControllerKey(string, int) · Drilling.Common/Motion/CMotionManager.cs:1079 |
| 541 | controller.IsSimulation | resolved | bool Drilling.Common.Motion.CMotionController.IsSimulation() · Drilling.Common/Motion/CMotionManager.cs:1427 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 541 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _controllers.TryGetValue(GetControllerKey(axisData.DevType, axisData.DevNo), out var controller) |
| 541 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetControllerKey(axisData.DevType, axisData.DevNo) |
| 541 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.IsSimulation() |
| 541 | return | 호출자에게 값 또는 제어를 반환합니다: return _simulationMode &#124;&#124; (_controllers.TryGetValue(GetControllerKey(axisData.DevType, axisData.DevNo), out var controller) && controller.IsSimulation()); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `StopStartedAxes` · L544–565

[Drilling.Common/Motion/CMotionManager.cs:544–565](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L544-L565)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<System.AggregateException?> Drilling.Common.Motion.CMotionManager.StopStartedAxes(System.Collections.Generic.IReadOnlyList<string>) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task<System.AggregateException?> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axisIds | System.Collections.Generic.IReadOnlyList<string> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:503–503](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L503-L503) | StopStartedAxes | False |
| [Drilling.Common/Motion/CMotionManager.cs:513–513](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L513-L513) | StopStartedAxes | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 546 | new List<Exception> | resolved | System.Collections.Generic.List<System.Exception>.List() |
| 551 | ExecuteAxisCommand | resolved | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.ExecuteAxisCommand(string, Drilling.Common.Motion.EN_MOTION_COMMAND, double, System.Threading.CancellationToken, double?) · Drilling.Common/Motion/CMotionManager.cs:362 |
| 555 | _axes.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE>.TryGetValue(string, out Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE) |
| 555 | NormalizeAxisId | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeAxisId(string) · Drilling.Common/Motion/CMotionManager.cs:962 |
| 560 | failures.Add | resolved | void System.Collections.Generic.List<System.Exception>.Add(System.Exception) |
| 560 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?, System.Exception?) |
| 564 | new AggregateException | resolved | System.AggregateException.AggregateException(string?, System.Collections.Generic.IEnumerable<System.Exception>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 546 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<Exception>() |
| 546 | local-declaration | 지역 변수를 선언합니다: var failures = new List<Exception>(); |
| 546 | variable-initializer | 변수의 초기값을 지정합니다: failures = new List<Exception>() |
| 547 | foreach | 컬렉션 요소를 순회합니다: foreach (var axisId in axisIds) |
| 549 | try | 예외 처리 범위입니다: try |
| 551 | await | 비동기 완료를 기다립니다: await ExecuteAxisCommand(axisId, EN_MOTION_COMMAND.Stop, cancellationToken: CancellationToken.None) |
| 551 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxisCommand(axisId, EN_MOTION_COMMAND.Stop, cancellationToken: CancellationToken.None) |
| 553 | catch | 지정 예외를 처리합니다: catch (Exception exception) |
| 555 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axes.TryGetValue(NormalizeAxisId(axisId), out var axis) |
| 555 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxisId(axisId) |
| 555 | if | 조건에 따라 분기합니다: if (_axes.TryGetValue(NormalizeAxisId(axisId), out var axis)) |
| 557 | assignment | 값을 대상에 대입합니다: axis.AlarmOn = true |
| 560 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: failures.Add(new InvalidOperationException($"XPS safety stop failed. Axis={axisId}. {exception.Message}", exception)) |
| 560 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"XPS safety stop failed. Axis={axisId}. {exception.Message}", exception) |
| 564 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new AggregateException("One or more XPS safety stops failed.", failures) |
| 564 | conditional-expression | 조건에 따라 결과식을 선택합니다: failures.Count == 0 ? null : new AggregateException("One or more XPS safety stops failed.", failures) |
| 564 | return | 호출자에게 값 또는 제어를 반환합니다: return failures.Count == 0 ? null : new AggregateException("One or more XPS safety stops failed.", failures); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["StopStartedAxes"]
 N0["L547 foreach"]
 M -->|포함| N0
 N1["L549 try"]
 N0 -->|포함| N1
 N2["L553 catch"]
 N1 -->|포함| N2
 N3["L555 if"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshAxisStatus` · L567–585

[Drilling.Common/Motion/CMotionManager.cs:567–585](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L567-L585)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CMotionManager.RefreshAxisStatus(System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:143–143](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L143-L143) | RefreshAxisStatus | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 571 | _controllers.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionController>.TryGetValue(string, out Drilling.Common.Motion.CMotionController) |
| 571 | GetControllerKey | resolved | string Drilling.Common.Motion.CMotionManager.GetControllerKey(string, int) · Drilling.Common/Motion/CMotionManager.cs:1079 |
| 571 | controller.IsSimulation | resolved | bool Drilling.Common.Motion.CMotionController.IsSimulation() · Drilling.Common/Motion/CMotionManager.cs:1427 |
| 578 | ApplyPolledAxisStatus | resolved | void Drilling.Common.Motion.CMotionManager.ApplyPolledAxisStatus(Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.CMotionController, Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?) · Drilling.Common/Motion/CMotionManager.cs:587 |
| 578 | controller.ReadAxisStatus | resolved · 동적 구현 선택 가능 | Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS? Drilling.Common.Motion.CMotionController.ReadAxisStatus(Drilling.Common.Motion.ST_MOTOR_DATA, System.Threading.CancellationToken) · Drilling.Common/Motion/CMotionManager.cs:1475 |
| 582 | MarkAxisAlarm | resolved | void Drilling.Common.Motion.CMotionManager.MarkAxisAlarm(string) · Drilling.Common/Motion/CMotionManager.cs:677 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 569 | foreach | 컬렉션 요소를 순회합니다: foreach (var axisData in _axisData.Values) |
| 571 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _controllers.TryGetValue(GetControllerKey(axisData.DevType, axisData.DevNo), out var controller) |
| 571 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetControllerKey(axisData.DevType, axisData.DevNo) |
| 571 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.IsSimulation() |
| 571 | if | 조건에 따라 분기합니다: if (!_controllers.TryGetValue(GetControllerKey(axisData.DevType, axisData.DevNo), out var controller) &#124;&#124; controller.IsSimulation()) |
| 573 | continue | 다음 반복으로 진행합니다: continue; |
| 576 | try | 예외 처리 범위입니다: try |
| 578 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ApplyPolledAxisStatus(axisData, controller, controller.ReadAxisStatus(axisData, cancellationToken)) |
| 578 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.ReadAxisStatus(axisData, cancellationToken) |
| 580 | catch | 지정 예외를 처리합니다: catch (Exception exception) when (exception is InvalidOperationException or TimeoutException or IOException) |
| 582 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MarkAxisAlarm(axisData.Name) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RefreshAxisStatus"]
 N0["L569 foreach"]
 M -->|포함| N0
 N1["L571 if"]
 N0 -->|포함| N1
 N2["L576 try"]
 N0 -->|포함| N2
 N3["L580 catch"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ApplyPolledAxisStatus` · L587–595

[Drilling.Common/Motion/CMotionManager.cs:587–595](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L587-L595)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CMotionManager.ApplyPolledAxisStatus(Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.CMotionController, Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| data | Drilling.Common.Motion.ST_MOTOR_DATA | None | False /  |
| controller | Drilling.Common.Motion.CMotionController | None | False /  |
| status | Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:162–162](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L162-L162) | ApplyPolledAxisStatus | False |
| [Drilling.Common/Motion/CMotionManager.cs:578–578](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L578-L578) | ApplyPolledAxisStatus | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 590 | ApplyAxisStatus | resolved | void Drilling.Common.Motion.CMotionManager.ApplyAxisStatus(Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS) · Drilling.Common/Motion/CMotionManager.cs:597 |
| 591 | controller.IsStatusConnected | resolved | bool Drilling.Common.Motion.CMotionController.IsStatusConnected() · Drilling.Common/Motion/CMotionManager.cs:1433 |
| 591 | _axes.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE>.TryGetValue(string, out Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE) |
| 591 | NormalizeAxisId | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeAxisId(string) · Drilling.Common/Motion/CMotionManager.cs:962 |
| 594 | MarkAxisAlarm | resolved | void Drilling.Common.Motion.CMotionManager.MarkAxisAlarm(string) · Drilling.Common/Motion/CMotionManager.cs:677 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 589 | if | 조건에 따라 분기합니다: if (status is not null) |
| 590 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ApplyAxisStatus(status) |
| 591 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.IsStatusConnected() |
| 591 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axes.TryGetValue(NormalizeAxisId(data.Name), out var axis) |
| 591 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxisId(data.Name) |
| 591 | else | 앞 조건이 거짓인 경로입니다: else |
| 591 | if | 조건에 따라 분기합니다: if (!controller.IsStatusConnected() && _axes.TryGetValue(NormalizeAxisId(data.Name), out var axis)) |
| 592 | assignment | 값을 대상에 대입합니다: axis.StatusOffline = true |
| 593 | else | 앞 조건이 거짓인 경로입니다: else |
| 594 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MarkAxisAlarm(data.Name) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ApplyPolledAxisStatus"]
 N0["L589 if"]
 M -->|포함| N0
 N1["L591 else"]
 N0 -->|포함| N1
 N2["L591 if"]
 N0 -->|포함| N2
 N3["L593 else"]
 N1 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ApplyAxisStatus` · L597–617

[Drilling.Common/Motion/CMotionManager.cs:597–617](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L597-L617)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CMotionManager.ApplyAxisStatus(Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| status | Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:590–590](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L590-L590) | ApplyAxisStatus | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 599 | NormalizeAxisId | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeAxisId(string) · Drilling.Common/Motion/CMotionManager.cs:962 |
| 600 | _axes.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE>.TryGetValue(string, out Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE) |
| 616 | Stopwatch.GetTimestamp | resolved | long System.Diagnostics.Stopwatch.GetTimestamp() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 599 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxisId(status.AxisId) |
| 599 | local-declaration | 지역 변수를 선언합니다: var axisId = NormalizeAxisId(status.AxisId); |
| 599 | variable-initializer | 변수의 초기값을 지정합니다: axisId = NormalizeAxisId(status.AxisId) |
| 600 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axes.TryGetValue(axisId, out var axis) |
| 600 | if | 조건에 따라 분기합니다: if (!_axes.TryGetValue(axisId, out var axis)) |
| 602 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 605 | assignment | 값을 대상에 대입합니다: axis.CurrentPosition = status.CurrentPosition |
| 606 | assignment | 값을 대상에 대입합니다: axis.TargetPosition = status.TargetPosition |
| 607 | assignment | 값을 대상에 대입합니다: axis.CommandPosition = status.CommandPosition |
| 608 | assignment | 값을 대상에 대입합니다: axis.ServoOn = status.ServoOn |
| 609 | assignment | 값을 대상에 대입합니다: axis.HomeCompleted = status.HomeCompleted |
| 610 | assignment | 값을 대상에 대입합니다: axis.LimitPlusOn = status.LimitPlusOn |
| 611 | assignment | 값을 대상에 대입합니다: axis.LimitMinusOn = status.LimitMinusOn |
| 612 | assignment | 값을 대상에 대입합니다: axis.AlarmOn = status.AlarmOn |
| 613 | assignment | 값을 대상에 대입합니다: axis.StatusOffline = false |
| 614 | assignment | 값을 대상에 대입합니다: axis.FeedbackVelocity = status.FeedbackVelocity |
| 615 | assignment | 값을 대상에 대입합니다: axis.FeedbackAcceleration = status.FeedbackAcceleration |
| 616 | assignment | 값을 대상에 대입합니다: axis.SimulationLastTimestamp = Stopwatch.GetTimestamp() |
| 616 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetTimestamp() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ApplyAxisStatus"]
 N0["L600 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateSimulatedAxisPositions` · L619–631

[Drilling.Common/Motion/CMotionManager.cs:619–631](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L619-L631)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CMotionManager.UpdateSimulatedAxisPositions() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:176–176](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L176-L176) | UpdateSimulatedAxisPositions | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 621 | Stopwatch.GetTimestamp | resolved | long System.Diagnostics.Stopwatch.GetTimestamp() |
| 624 | IsAxisSimulation | resolved | bool Drilling.Common.Motion.CMotionManager.IsAxisSimulation(Drilling.Common.Motion.ST_MOTOR_DATA) · Drilling.Common/Motion/CMotionManager.cs:539 |
| 624 | _axes.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE>.TryGetValue(string, out Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE) |
| 624 | NormalizeAxisId | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeAxisId(string) · Drilling.Common/Motion/CMotionManager.cs:962 |
| 629 | UpdateSimulatedAxisPosition | resolved | void Drilling.Common.Motion.CMotionManager.UpdateSimulatedAxisPosition(Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE, long) · Drilling.Common/Motion/CMotionManager.cs:633 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 621 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetTimestamp() |
| 621 | local-declaration | 지역 변수를 선언합니다: var timestamp = Stopwatch.GetTimestamp(); |
| 621 | variable-initializer | 변수의 초기값을 지정합니다: timestamp = Stopwatch.GetTimestamp() |
| 622 | foreach | 컬렉션 요소를 순회합니다: foreach (var axisData in _axisData.Values) |
| 624 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsAxisSimulation(axisData) |
| 624 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axes.TryGetValue(NormalizeAxisId(axisData.Name), out var axisState) |
| 624 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxisId(axisData.Name) |
| 624 | if | 조건에 따라 분기합니다: if (!IsAxisSimulation(axisData) &#124;&#124; !_axes.TryGetValue(NormalizeAxisId(axisData.Name), out var axisState)) |
| 626 | continue | 다음 반복으로 진행합니다: continue; |
| 629 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateSimulatedAxisPosition(axisData, axisState, timestamp) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateSimulatedAxisPositions"]
 N0["L622 foreach"]
 M -->|포함| N0
 N1["L624 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateSimulatedAxisPosition` · L633–675

[Drilling.Common/Motion/CMotionManager.cs:633–675](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L633-L675)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CMotionManager.UpdateSimulatedAxisPosition(Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE, long) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axisData | Drilling.Common.Motion.ST_MOTOR_DATA | None | False /  |
| axis | Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE | None | False /  |
| timestamp | long | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:379–379](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L379-L379) | UpdateSimulatedAxisPosition | False |
| [Drilling.Common/Motion/CMotionManager.cs:479–479](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L479-L479) | UpdateSimulatedAxisPosition | False |
| [Drilling.Common/Motion/CMotionManager.cs:629–629](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L629-L629) | UpdateSimulatedAxisPosition | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 641 | Stopwatch.GetElapsedTime | resolved | System.TimeSpan System.Diagnostics.Stopwatch.GetElapsedTime(long, long) |
| 643 | Math.Abs | resolved | double System.Math.Abs(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 635 | if | 조건에 따라 분기합니다: if (axis.SimulationLastTimestamp <= 0) |
| 637 | assignment | 값을 대상에 대입합니다: axis.SimulationLastTimestamp = timestamp |
| 638 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 641 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetElapsedTime(axis.SimulationLastTimestamp, timestamp) |
| 641 | local-declaration | 지역 변수를 선언합니다: var elapsedSeconds = Stopwatch.GetElapsedTime(axis.SimulationLastTimestamp, timestamp).TotalSeconds; |
| 641 | variable-initializer | 변수의 초기값을 지정합니다: elapsedSeconds = Stopwatch.GetElapsedTime(axis.SimulationLastTimestamp, timestamp).TotalSeconds |
| 642 | assignment | 값을 대상에 대입합니다: axis.SimulationLastTimestamp = timestamp |
| 643 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(axis.FeedbackVelocity) |
| 643 | if | 조건에 따라 분기합니다: if (elapsedSeconds <= 0.0 &#124;&#124; Math.Abs(axis.FeedbackVelocity) <= double.Epsilon) |
| 645 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 648 | local-declaration | 지역 변수를 선언합니다: var nextPosition = axis.CurrentPosition + (axis.FeedbackVelocity * elapsedSeconds); |
| 648 | variable-initializer | 변수의 초기값을 지정합니다: nextPosition = axis.CurrentPosition + (axis.FeedbackVelocity * elapsedSeconds) |
| 649 | local-declaration | 지역 변수를 선언합니다: var hasSoftwareLimits = axisData.Min < axisData.Max; |
| 649 | variable-initializer | 변수의 초기값을 지정합니다: hasSoftwareLimits = axisData.Min < axisData.Max |
| 650 | if | 조건에 따라 분기합니다: if (hasSoftwareLimits && nextPosition > axisData.Max) |
| 652 | assignment | 값을 대상에 대입합니다: nextPosition = axisData.Max |
| 653 | assignment | 값을 대상에 대입합니다: axis.LimitPlusOn = true |
| 654 | assignment | 값을 대상에 대입합니다: axis.LimitMinusOn = false |
| 655 | assignment | 값을 대상에 대입합니다: axis.FeedbackVelocity = 0.0 |
| 656 | assignment | 값을 대상에 대입합니다: axis.FeedbackAcceleration = 0.0 |
| 658 | else | 앞 조건이 거짓인 경로입니다: else |
| 658 | if | 조건에 따라 분기합니다: if (hasSoftwareLimits && nextPosition < axisData.Min) |
| 660 | assignment | 값을 대상에 대입합니다: nextPosition = axisData.Min |
| 661 | assignment | 값을 대상에 대입합니다: axis.LimitPlusOn = false |
| 662 | assignment | 값을 대상에 대입합니다: axis.LimitMinusOn = true |
| 663 | assignment | 값을 대상에 대입합니다: axis.FeedbackVelocity = 0.0 |
| 664 | assignment | 값을 대상에 대입합니다: axis.FeedbackAcceleration = 0.0 |
| 666 | else | 앞 조건이 거짓인 경로입니다: else |
| 668 | assignment | 값을 대상에 대입합니다: axis.LimitPlusOn = false |
| 669 | assignment | 값을 대상에 대입합니다: axis.LimitMinusOn = false |
| 672 | assignment | 값을 대상에 대입합니다: axis.CurrentPosition = nextPosition |
| 673 | assignment | 값을 대상에 대입합니다: axis.TargetPosition = nextPosition |
| 674 | assignment | 값을 대상에 대입합니다: axis.CommandPosition = nextPosition |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateSimulatedAxisPosition"]
 N0["L635 if"]
 M -->|포함| N0
 N1["L643 if"]
 M -->|포함| N1
 N2["L650 if"]
 M -->|포함| N2
 N3["L658 else"]
 N2 -->|포함| N3
 N4["L658 if"]
 N2 -->|포함| N4
 N5["L666 else"]
 N3 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `MarkAxisAlarm` · L677–684

[Drilling.Common/Motion/CMotionManager.cs:677–684](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L677-L684)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CMotionManager.MarkAxisAlarm(string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axisId | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:166–166](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L166-L166) | MarkAxisAlarm | False |
| [Drilling.Common/Motion/CMotionManager.cs:582–582](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L582-L582) | MarkAxisAlarm | False |
| [Drilling.Common/Motion/CMotionManager.cs:594–594](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L594-L594) | MarkAxisAlarm | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 679 | NormalizeAxisId | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeAxisId(string) · Drilling.Common/Motion/CMotionManager.cs:962 |
| 680 | _axes.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE>.TryGetValue(string, out Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 679 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxisId(axisId) |
| 679 | local-declaration | 지역 변수를 선언합니다: var normalizedAxisId = NormalizeAxisId(axisId); |
| 679 | variable-initializer | 변수의 초기값을 지정합니다: normalizedAxisId = NormalizeAxisId(axisId) |
| 680 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axes.TryGetValue(normalizedAxisId, out var axis) |
| 680 | if | 조건에 따라 분기합니다: if (_axes.TryGetValue(normalizedAxisId, out var axis)) |
| 682 | assignment | 값을 대상에 대입합니다: axis.AlarmOn = true |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["MarkAxisAlarm"]
 N0["L680 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateMotionController` · L686–695

[Drilling.Common/Motion/CMotionManager.cs:686–695](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L686-L695)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.CMotionController? Drilling.Common.Motion.CMotionManager.CreateMotionController(string, int) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Motion.CMotionController? |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| controller | string | None | False /  |
| deviceNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L65-L65) | CreateMotionController | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 688 | NormalizeControllerName | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeControllerName(string) · Drilling.Common/Motion/CMotionManager.cs:1099 |
| 689 | MotionControllerTypes.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, System.Type>.TryGetValue(string, out System.Type) |
| 694 | Activator.CreateInstance | resolved | object? System.Activator.CreateInstance(System.Type, params object?[]?) |
| 694 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 688 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeControllerName(controller) |
| 688 | local-declaration | 지역 변수를 선언합니다: var controllerName = NormalizeControllerName(controller); |
| 688 | variable-initializer | 변수의 초기값을 지정합니다: controllerName = NormalizeControllerName(controller) |
| 689 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MotionControllerTypes.TryGetValue(controllerName, out var controllerType) |
| 689 | if | 조건에 따라 분기합니다: if (!MotionControllerTypes.TryGetValue(controllerName, out var controllerType)) |
| 691 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 694 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Activator.CreateInstance(controllerType, _interfaceManager, deviceNo) |
| 694 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Motion controller creation failed: {controllerName}") |
| 694 | return | 호출자에게 값 또는 제어를 반환합니다: return Activator.CreateInstance(controllerType, _interfaceManager, deviceNo) as CMotionController ?? throw new InvalidOperationException($"Motion controller creation failed: {controllerName}"); |
| 694 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Motion controller creation failed: {controllerName}") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CreateMotionController"]
 N0["L689 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValidateAxisCommand` · L697–721

[Drilling.Common/Motion/CMotionManager.cs:697–721](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L697-L721)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CMotionManager.ValidateAxisCommand(Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE, Drilling.Common.Motion.EN_MOTION_COMMAND, double, double?) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axisData | Drilling.Common.Motion.ST_MOTOR_DATA | None | False /  |
| axisState | Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE | None | False /  |
| command | Drilling.Common.Motion.EN_MOTION_COMMAND | None | False /  |
| parameter | double | None | False /  |
| parameter2 | double? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:382–382](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L382-L382) | ValidateAxisCommand | False |
| [Drilling.Common/Motion/CMotionManager.cs:482–482](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L482-L482) | ValidateAxisCommand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 699 | ValidateAxisCommandParameters | resolved | void Drilling.Common.Motion.CMotionManager.ValidateAxisCommandParameters(Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.EN_MOTION_COMMAND, double, double?) · Drilling.Common/Motion/CMotionManager.cs:723 |
| 705 | ValidatePreCheckIo | resolved | void Drilling.Common.Motion.CMotionManager.ValidatePreCheckIo(Drilling.Common.Motion.ST_MOTOR_DATA) · Drilling.Common/Motion/CMotionManager.cs:746 |
| 719 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 719 | NormalizeStationName | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeStationName(string) · Drilling.Common/Motion/CMotionManager.cs:1074 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 699 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateAxisCommandParameters(axisData, command, parameter, parameter2) |
| 700 | if | 조건에 따라 분기합니다: if (command is not (EN_MOTION_COMMAND.Home or EN_MOTION_COMMAND.MoveAbs or EN_MOTION_COMMAND.MoveRel or EN_MOTION_COMMAND.JogPositive or EN_MOTION_COMMAND.JogNegative)) |
| 702 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 705 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidatePreCheckIo(axisData) |
| 706 | if | 조건에 따라 분기합니다: if (command is EN_MOTION_COMMAND.JogPositive or EN_MOTION_COMMAND.JogNegative) |
| 708 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 711 | conditional-expression | 조건에 따라 결과식을 선택합니다: command == EN_MOTION_COMMAND.MoveRel ? axisState.CurrentPosition + parameter : parameter |
| 711 | local-declaration | 지역 변수를 선언합니다: var targetPosition = command == EN_MOTION_COMMAND.MoveRel ? axisState.CurrentPosition + parameter : parameter; |
| 711 | variable-initializer | 변수의 초기값을 지정합니다: targetPosition = command == EN_MOTION_COMMAND.MoveRel ? axisState.CurrentPosition + parameter : parameter |
| 712 | if | 조건에 따라 분기합니다: if (command == EN_MOTION_COMMAND.Home &#124;&#124; axisData.Min >= axisData.Max) |
| 714 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 717 | if | 조건에 따라 분기합니다: if (targetPosition < axisData.Min &#124;&#124; targetPosition > axisData.Max) |
| 719 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Motion target is out of range. Axis={axisData.Name}, Station={NormalizeStationName(axisData.StationName)}, Target={targetPosition:F3}, Range={axisData.Min:F3}~{axisData.Max:F3}") |
| 719 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeStationName(axisData.StationName) |
| 719 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Motion target is out of range. Axis={axisData.Name}, Station={NormalizeStationName(axisData.StationName)}, Target={targetPosition:F3}, Range={axisData.Min:F3}~{axisData.Max:F3}"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ValidateAxisCommand"]
 N0["L700 if"]
 M -->|포함| N0
 N1["L706 if"]
 M -->|포함| N1
 N2["L712 if"]
 M -->|포함| N2
 N3["L717 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValidateAxisCommandParameters` · L723–744

[Drilling.Common/Motion/CMotionManager.cs:723–744](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L723-L744)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CMotionManager.ValidateAxisCommandParameters(Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.EN_MOTION_COMMAND, double, double?) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axisData | Drilling.Common.Motion.ST_MOTOR_DATA | None | False /  |
| command | Drilling.Common.Motion.EN_MOTION_COMMAND | None | False /  |
| parameter | double | None | False /  |
| parameter2 | double? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:699–699](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L699-L699) | ValidateAxisCommandParameters | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 725 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 727 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 735 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 737 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 740 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 742 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 725 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(parameter) |
| 725 | if | 조건에 따라 분기합니다: if (command is (EN_MOTION_COMMAND.MoveAbs or EN_MOTION_COMMAND.MoveRel) && !double.IsFinite(parameter)) |
| 727 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Motion position must be finite. Axis={axisData.Name}") |
| 727 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Motion position must be finite. Axis={axisData.Name}"); |
| 730 | if | 조건에 따라 분기합니다: if (command is not (EN_MOTION_COMMAND.SetProfile or EN_MOTION_COMMAND.JogPositive or EN_MOTION_COMMAND.JogNegative)) |
| 732 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 735 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(parameter) |
| 735 | if | 조건에 따라 분기합니다: if (!double.IsFinite(parameter) &#124;&#124; parameter <= 0.0) |
| 737 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Motion velocity must be a finite value greater than 0. Axis={axisData.Name}") |
| 737 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Motion velocity must be a finite value greater than 0. Axis={axisData.Name}"); |
| 740 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(parameter2.Value) |
| 740 | if | 조건에 따라 분기합니다: if (!parameter2.HasValue &#124;&#124; !double.IsFinite(parameter2.Value) &#124;&#124; parameter2.Value <= 0.0) |
| 742 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Motion acceleration must be specified as a finite value greater than 0. Axis={axisData.Name}") |
| 742 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Motion acceleration must be specified as a finite value greater than 0. Axis={axisData.Name}"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ValidateAxisCommandParameters"]
 N0["L725 if"]
 M -->|포함| N0
 N1["L730 if"]
 M -->|포함| N1
 N2["L735 if"]
 M -->|포함| N2
 N3["L740 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValidatePreCheckIo` · L746–761

[Drilling.Common/Motion/CMotionManager.cs:746–761](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L746-L761)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CMotionManager.ValidatePreCheckIo(Drilling.Common.Motion.ST_MOTOR_DATA) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axisData | Drilling.Common.Motion.ST_MOTOR_DATA | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:705–705](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L705-L705) | ValidatePreCheckIo | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 748 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 753 | SplitPreCheckIo | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CMotionManager.ST_PRE_CHECK_IO> Drilling.Common.Motion.CMotionManager.SplitPreCheckIo(string) · Drilling.Common/Motion/CMotionManager.cs:763 |
| 755 | GetIoChannelOrThrow | resolved | Drilling.Common.Motion.CMotionManager.ST_IO_STATE Drilling.Common.Motion.CMotionManager.GetIoChannelOrThrow(string) · Drilling.Common/Motion/CMotionManager.cs:972 |
| 758 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 758 | FormatIoReference | resolved | string Drilling.Common.Motion.CMotionManager.FormatIoReference(Drilling.Common.Motion.CMotionManager.ST_IO_STATE) · Drilling.Common/Motion/CMotionManager.cs:1022 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 748 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(axisData.PreCheckIo) |
| 748 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(axisData.PreCheckIo)) |
| 750 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 753 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitPreCheckIo(axisData.PreCheckIo) |
| 753 | foreach | 컬렉션 요소를 순회합니다: foreach (var condition in SplitPreCheckIo(axisData.PreCheckIo)) |
| 755 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetIoChannelOrThrow(condition.IoName) |
| 755 | local-declaration | 지역 변수를 선언합니다: var channel = GetIoChannelOrThrow(condition.IoName); |
| 755 | variable-initializer | 변수의 초기값을 지정합니다: channel = GetIoChannelOrThrow(condition.IoName) |
| 756 | if | 조건에 따라 분기합니다: if (channel.IsOn != condition.ExpectedOn) |
| 758 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Motion pre-check IO failed. Axis={axisData.Name}, IO={FormatIoReference(channel)}, Expected={(condition.ExpectedOn ? "ON" : "OFF")}, Current={(channel.IsOn ? "ON" : "OFF")}") |
| 758 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatIoReference(channel) |
| 758 | conditional-expression | 조건에 따라 결과식을 선택합니다: condition.ExpectedOn ? "ON" : "OFF" |
| 758 | conditional-expression | 조건에 따라 결과식을 선택합니다: channel.IsOn ? "ON" : "OFF" |
| 758 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Motion pre-check IO failed. Axis={axisData.Name}, IO={FormatIoReference(channel)}, Expected={(condition.ExpectedOn ? "ON" : "OFF")}, Current={(channel.IsOn ? "ON" : "OFF")}"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ValidatePreCheckIo"]
 N0["L748 if"]
 M -->|포함| N0
 N1["L753 foreach"]
 M -->|포함| N1
 N2["L756 if"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SplitPreCheckIo` · L763–772

[Drilling.Common/Motion/CMotionManager.cs:763–772](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L763-L772)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CMotionManager.ST_PRE_CHECK_IO> Drilling.Common.Motion.CMotionManager.SplitPreCheckIo(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CMotionManager.ST_PRE_CHECK_IO> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| preCheckIo | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:753–753](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L753-L753) | SplitPreCheckIo | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 765 | preCheckIo.Split | resolved | string[] string.Split(char[]?, System.StringSplitOptions) |
| 767 | token.Split | resolved | string[] string.Split(char[]?, System.StringSplitOptions) |
| 768 | parts[0].Trim | resolved | string string.Trim() |
| 769 | IsOnText | resolved | bool Drilling.Common.Motion.CMotionManager.IsOnText(string) · Drilling.Common/Motion/CMotionManager.cs:1131 |
| 770 | new ST_PRE_CHECK_IO | resolved | Drilling.Common.Motion.CMotionManager.ST_PRE_CHECK_IO.ST_PRE_CHECK_IO(string, bool) · Drilling.Common/Motion/CMotionManager.cs:1136 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 765 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: preCheckIo.Split([';', ',', '&#124;'], StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries) |
| 765 | foreach | 컬렉션 요소를 순회합니다: foreach (var token in preCheckIo.Split([';', ',', '&#124;'], StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries)) |
| 767 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.Split(['=', ':'], StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries) |
| 767 | local-declaration | 지역 변수를 선언합니다: var parts = token.Split(['=', ':'], StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries); |
| 767 | variable-initializer | 변수의 초기값을 지정합니다: parts = token.Split(['=', ':'], StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries) |
| 768 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parts[0].Trim() |
| 768 | local-declaration | 지역 변수를 선언합니다: var ioName = parts[0].Trim(); |
| 768 | variable-initializer | 변수의 초기값을 지정합니다: ioName = parts[0].Trim() |
| 769 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsOnText(parts[1]) |
| 769 | local-declaration | 지역 변수를 선언합니다: var expectedOn = parts.Length < 2 &#124;&#124; IsOnText(parts[1]); |
| 769 | variable-initializer | 변수의 초기값을 지정합니다: expectedOn = parts.Length < 2 &#124;&#124; IsOnText(parts[1]) |
| 770 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_PRE_CHECK_IO(ioName, expectedOn) |
| 770 | yield | 열거값/종료를 전달합니다: yield return new ST_PRE_CHECK_IO(ioName, expectedOn); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SplitPreCheckIo"]
 N0["L765 foreach"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ApplyAxisCommand` · L774–850

[Drilling.Common/Motion/CMotionManager.cs:774–850](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L774-L850)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CMotionManager.ApplyAxisCommand(string, Drilling.Common.Motion.EN_MOTION_COMMAND, double, double, bool) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axisId | string | None | False /  |
| command | Drilling.Common.Motion.EN_MOTION_COMMAND | None | False /  |
| parameter | double | None | False /  |
| parameter2 | double | None | False /  |
| isSimulation | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:396–396](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L396-L396) | ApplyAxisCommand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 776 | _axes.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE>.TryGetValue(string, out Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE) |
| 792 | Stopwatch.GetTimestamp | resolved | long System.Diagnostics.Stopwatch.GetTimestamp() |
| 802 | Stopwatch.GetTimestamp | resolved | long System.Diagnostics.Stopwatch.GetTimestamp() |
| 805 | UpdateAxisPosition | resolved | void Drilling.Common.Motion.CMotionManager.UpdateAxisPosition(Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE, double) · Drilling.Common/Motion/CMotionManager.cs:852 |
| 808 | UpdateAxisPosition | resolved | void Drilling.Common.Motion.CMotionManager.UpdateAxisPosition(Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE, double) · Drilling.Common/Motion/CMotionManager.cs:852 |
| 811 | Math.Abs | resolved | double System.Math.Abs(double) |
| 812 | Math.Abs | resolved | double System.Math.Abs(double) |
| 817 | Stopwatch.GetTimestamp | resolved | long System.Diagnostics.Stopwatch.GetTimestamp() |
| 822 | Math.Abs | resolved | double System.Math.Abs(double) |
| 823 | Math.Abs | resolved | double System.Math.Abs(double) |
| 828 | Stopwatch.GetTimestamp | resolved | long System.Diagnostics.Stopwatch.GetTimestamp() |
| 837 | Stopwatch.GetTimestamp | resolved | long System.Diagnostics.Stopwatch.GetTimestamp() |
| 844 | Stopwatch.GetTimestamp | resolved | long System.Diagnostics.Stopwatch.GetTimestamp() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 776 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axes.TryGetValue(axisId, out var axis) |
| 776 | if | 조건에 따라 분기합니다: if (!_axes.TryGetValue(axisId, out var axis)) |
| 778 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 781 | switch | 값에 따라 분기합니다: switch (command) |
| 783 | case | 분기값/패턴의 구간입니다: case EN_MOTION_COMMAND.ServoOn: |
| 784 | assignment | 값을 대상에 대입합니다: axis.ServoOn = true |
| 785 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 786 | case | 분기값/패턴의 구간입니다: case EN_MOTION_COMMAND.ServoOff: |
| 787 | assignment | 값을 대상에 대입합니다: axis.ServoOn = false |
| 788 | assignment | 값을 대상에 대입합니다: axis.FeedbackVelocity = 0.0 |
| 789 | assignment | 값을 대상에 대입합니다: axis.FeedbackAcceleration = 0.0 |
| 790 | assignment | 값을 대상에 대입합니다: axis.CommandPosition = axis.CurrentPosition |
| 791 | assignment | 값을 대상에 대입합니다: axis.TargetPosition = axis.CurrentPosition |
| 792 | assignment | 값을 대상에 대입합니다: axis.SimulationLastTimestamp = Stopwatch.GetTimestamp() |
| 792 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetTimestamp() |
| 793 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 794 | case | 분기값/패턴의 구간입니다: case EN_MOTION_COMMAND.Home: |
| 795 | assignment | 값을 대상에 대입합니다: axis.CurrentPosition = 0.0 |
| 796 | assignment | 값을 대상에 대입합니다: axis.TargetPosition = 0.0 |
| 797 | assignment | 값을 대상에 대입합니다: axis.CommandPosition = 0.0 |
| 798 | assignment | 값을 대상에 대입합니다: axis.HomeCompleted = true |
| 799 | assignment | 값을 대상에 대입합니다: axis.AlarmOn = false |
| 800 | assignment | 값을 대상에 대입합니다: axis.FeedbackVelocity = 0.0 |
| 801 | assignment | 값을 대상에 대입합니다: axis.FeedbackAcceleration = 0.0 |
| 802 | assignment | 값을 대상에 대입합니다: axis.SimulationLastTimestamp = Stopwatch.GetTimestamp() |
| 802 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetTimestamp() |
| 803 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 804 | case | 분기값/패턴의 구간입니다: case EN_MOTION_COMMAND.MoveAbs: |
| 805 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateAxisPosition(axis, parameter) |
| 806 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 807 | case | 분기값/패턴의 구간입니다: case EN_MOTION_COMMAND.MoveRel: |
| 808 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateAxisPosition(axis, axis.CurrentPosition + parameter) |
| 809 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 810 | case | 분기값/패턴의 구간입니다: case EN_MOTION_COMMAND.JogPositive: |
| 811 | assignment | 값을 대상에 대입합니다: axis.FeedbackVelocity = Math.Abs(parameter) |
| 811 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(parameter) |
| 812 | assignment | 값을 대상에 대입합니다: axis.FeedbackAcceleration = Math.Abs(parameter2) |
| 812 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(parameter2) |
| 813 | assignment | 값을 대상에 대입합니다: axis.CommandPosition = axis.CurrentPosition |
| 814 | assignment | 값을 대상에 대입합니다: axis.TargetPosition = axis.CurrentPosition |
| 815 | if | 조건에 따라 분기합니다: if (isSimulation) |
| 817 | assignment | 값을 대상에 대입합니다: axis.SimulationLastTimestamp = Stopwatch.GetTimestamp() |
| 817 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetTimestamp() |
| 820 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 821 | case | 분기값/패턴의 구간입니다: case EN_MOTION_COMMAND.JogNegative: |
| 822 | assignment | 값을 대상에 대입합니다: axis.FeedbackVelocity = -Math.Abs(parameter) |
| 822 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(parameter) |
| 823 | assignment | 값을 대상에 대입합니다: axis.FeedbackAcceleration = Math.Abs(parameter2) |
| 823 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(parameter2) |
| 824 | assignment | 값을 대상에 대입합니다: axis.CommandPosition = axis.CurrentPosition |
| 825 | assignment | 값을 대상에 대입합니다: axis.TargetPosition = axis.CurrentPosition |
| 826 | if | 조건에 따라 분기합니다: if (isSimulation) |
| 828 | assignment | 값을 대상에 대입합니다: axis.SimulationLastTimestamp = Stopwatch.GetTimestamp() |
| 828 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetTimestamp() |
| 831 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 832 | case | 분기값/패턴의 구간입니다: case EN_MOTION_COMMAND.JogStop: |
| 833 | assignment | 값을 대상에 대입합니다: axis.FeedbackVelocity = 0.0 |
| 834 | assignment | 값을 대상에 대입합니다: axis.FeedbackAcceleration = 0.0 |
| 835 | assignment | 값을 대상에 대입합니다: axis.CommandPosition = axis.CurrentPosition |
| 836 | assignment | 값을 대상에 대입합니다: axis.TargetPosition = axis.CurrentPosition |
| 837 | assignment | 값을 대상에 대입합니다: axis.SimulationLastTimestamp = Stopwatch.GetTimestamp() |
| 837 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetTimestamp() |
| 838 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 839 | case | 분기값/패턴의 구간입니다: case EN_MOTION_COMMAND.Stop: |
| 840 | assignment | 값을 대상에 대입합니다: axis.CommandPosition = axis.CurrentPosition |
| 841 | assignment | 값을 대상에 대입합니다: axis.TargetPosition = axis.CurrentPosition |
| 842 | assignment | 값을 대상에 대입합니다: axis.FeedbackVelocity = 0.0 |
| 843 | assignment | 값을 대상에 대입합니다: axis.FeedbackAcceleration = 0.0 |
| 844 | assignment | 값을 대상에 대입합니다: axis.SimulationLastTimestamp = Stopwatch.GetTimestamp() |
| 844 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetTimestamp() |
| 845 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 846 | case | 분기값/패턴의 구간입니다: case EN_MOTION_COMMAND.ResetAlarm: |
| 847 | assignment | 값을 대상에 대입합니다: axis.AlarmOn = false |
| 848 | break | 해당 반복/분기 구간을 종료합니다: break; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ApplyAxisCommand"]
 N0["L776 if"]
 M -->|포함| N0
 N1["L781 switch"]
 M -->|포함| N1
 N2["L815 if"]
 N1 -->|포함| N2
 N3["L826 if"]
 N1 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateAxisPosition` · L852–860

[Drilling.Common/Motion/CMotionManager.cs:852–860](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L852-L860)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CMotionManager.UpdateAxisPosition(Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE | None | False /  |
| targetPosition | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:805–805](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L805-L805) | UpdateAxisPosition | False |
| [Drilling.Common/Motion/CMotionManager.cs:808–808](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L808-L808) | UpdateAxisPosition | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 859 | Stopwatch.GetTimestamp | resolved | long System.Diagnostics.Stopwatch.GetTimestamp() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 854 | assignment | 값을 대상에 대입합니다: axis.TargetPosition = targetPosition |
| 855 | assignment | 값을 대상에 대입합니다: axis.CommandPosition = targetPosition |
| 856 | assignment | 값을 대상에 대입합니다: axis.CurrentPosition = targetPosition |
| 857 | assignment | 값을 대상에 대입합니다: axis.FeedbackVelocity = 0.0 |
| 858 | assignment | 값을 대상에 대입합니다: axis.FeedbackAcceleration = 0.0 |
| 859 | assignment | 값을 대상에 대입합니다: axis.SimulationLastTimestamp = Stopwatch.GetTimestamp() |
| 859 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetTimestamp() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NormalizeMotors` · L862–871

[Drilling.Common/Motion/CMotionManager.cs:862–871](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L862-L871)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA> Drilling.Common.Motion.CMotionManager.NormalizeMotors(System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA>?) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| motors | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA>? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:32–32](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L32-L32) | NormalizeMotors | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 869 | .Where(ShouldIncludeItem).ToArray | resolved | Drilling.Common.Motion.ST_MOTOR_DATA[] System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_DATA>.ToArray<Drilling.Common.Motion.ST_MOTOR_DATA>() |
| 869 | .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_DATA> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_DATA>.Where<Drilling.Common.Motion.ST_MOTOR_DATA>(System.Func<Drilling.Common.Motion.ST_MOTOR_DATA, bool>) |
| 870 | CreateDefaultMotorData | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA> Drilling.Common.Motion.CMotionManager.CreateDefaultMotorData() · Drilling.Common/Motion/CMotionManager.cs:894 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 869 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Where(ShouldIncludeItem).ToArray() |
| 869 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Where(ShouldIncludeItem) |
| 869 | local-declaration | 지역 변수를 선언합니다: var loaded = motors?.Where(ShouldIncludeItem).ToArray(); |
| 869 | variable-initializer | 변수의 초기값을 지정합니다: loaded = motors?.Where(ShouldIncludeItem).ToArray() |
| 870 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateDefaultMotorData() |
| 870 | conditional-expression | 조건에 따라 결과식을 선택합니다: loaded is { Length: > 0 } ? loaded : CreateDefaultMotorData() |
| 870 | return | 호출자에게 값 또는 제어를 반환합니다: return loaded is { Length: > 0 } ? loaded : CreateDefaultMotorData(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ShouldIncludeItem` · L864–867

[Drilling.Common/Motion/CMotionManager.cs:864–867](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L864-L867)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool ShouldIncludeItem(Drilling.Common.Motion.ST_MOTOR_DATA) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | Drilling.Common.Motion.ST_MOTOR_DATA | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 866 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 866 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(axis.Name) |
| 866 | return | 호출자에게 값 또는 제어를 반환합니다: return !string.IsNullOrWhiteSpace(axis.Name); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateAxes` · L873–892

[Drilling.Common/Motion/CMotionManager.cs:873–892](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L873-L892)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE> Drilling.Common.Motion.CMotionManager.CreateAxes(System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| motors | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L44-L44) | CreateAxes | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 891 | motors.Where(IsUse).Select(BuildAxis).ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE>.ToDictionary<Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE, string>(System.Func<Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 891 | motors.Where(IsUse).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_DATA>.Select<Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE>(System.Func<Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE>) |
| 891 | motors.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_DATA> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_DATA>.Where<Drilling.Common.Motion.ST_MOTOR_DATA>(System.Func<Drilling.Common.Motion.ST_MOTOR_DATA, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 891 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: motors.Where(IsUse).Select(BuildAxis).ToDictionary(SelectAxisId, StringComparer.OrdinalIgnoreCase) |
| 891 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: motors.Where(IsUse).Select(BuildAxis) |
| 891 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: motors.Where(IsUse) |
| 891 | return | 호출자에게 값 또는 제어를 반환합니다: return motors.Where(IsUse).Select(BuildAxis).ToDictionary(SelectAxisId, StringComparer.OrdinalIgnoreCase); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `IsUse` · L875–878

[Drilling.Common/Motion/CMotionManager.cs:875–878](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L875-L878)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool IsUse(Drilling.Common.Motion.ST_MOTOR_DATA) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | Drilling.Common.Motion.ST_MOTOR_DATA | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 877 | return | 호출자에게 값 또는 제어를 반환합니다: return axis.Use; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `BuildAxis` · L880–884

[Drilling.Common/Motion/CMotionManager.cs:880–884](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L880-L884)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE BuildAxis(Drilling.Common.Motion.ST_MOTOR_DATA) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | Drilling.Common.Motion.ST_MOTOR_DATA | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 882 | GetInitialPosition | resolved | double Drilling.Common.Motion.CMotionManager.GetInitialPosition(string) · Drilling.Common/Motion/CMotionManager.cs:945 |
| 883 | new ST_AXIS_STATE | resolved | Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.ST_AXIS_STATE(string, string, double, double, double, bool, bool, bool, bool, bool, int) · Drilling.Common/Motion/CMotionManager.cs:1137 |
| 883 | NormalizeAxisId | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeAxisId(string) · Drilling.Common/Motion/CMotionManager.cs:962 |
| 883 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 882 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetInitialPosition(axis.Name) |
| 882 | local-declaration | 지역 변수를 선언합니다: var position = GetInitialPosition(axis.Name); |
| 882 | variable-initializer | 변수의 초기값을 지정합니다: position = GetInitialPosition(axis.Name) |
| 883 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_AXIS_STATE(NormalizeAxisId(axis.Name), string.IsNullOrWhiteSpace(axis.DisplayName) ? axis.Name : axis.DisplayName, position, position, position, true, true, false, false, false, axis.Axis) |
| 883 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxisId(axis.Name) |
| 883 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(axis.DisplayName) |
| 883 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(axis.DisplayName) ? axis.Name : axis.DisplayName |
| 883 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_AXIS_STATE(NormalizeAxisId(axis.Name), string.IsNullOrWhiteSpace(axis.DisplayName) ? axis.Name : axis.DisplayName, position, position, position, true, true, false, false, false, axis.Axis); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectAxisId` · L886–889

[Drilling.Common/Motion/CMotionManager.cs:886–889](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L886-L889)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectAxisId(Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 888 | return | 호출자에게 값 또는 제어를 반환합니다: return axis.AxisId; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateDefaultMotorData` · L894–897

[Drilling.Common/Motion/CMotionManager.cs:894–897](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L894-L897)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA> Drilling.Common.Motion.CMotionManager.CreateDefaultMotorData() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:870–870](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L870-L870) | CreateDefaultMotorData | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 896 | return | 호출자에게 값 또는 제어를 반환합니다: return[]; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Motor` · L899–943

[Drilling.Common/Motion/CMotionManager.cs:899–943](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L899-L943)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.ST_MOTOR_DATA Drilling.Common.Motion.CMotionManager.Motor(string, int, string, double, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.Common.Motion.ST_MOTOR_DATA |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| name | string | None | False /  |
| axis | int | None | False /  |
| displayName | string | None | False /  |
| initialPosition | double | None | False /  |
| unit | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 902 | new ST_MOTOR_DATA | resolved | Drilling.Common.Motion.ST_MOTOR_DATA.ST_MOTOR_DATA(string, bool, int, int, string, int, int, int, double, string, string, string, string, string, bool, bool, string, string, string, bool, double, double, double, double, double, double, double, string, double, double, double, double, double, int, int, string, string, double, string) · Drilling.Common/Motion/CMotionManager.cs:1718 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 901 | assignment | 값을 대상에 대입합니다: _ = initialPosition |
| 902 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MOTOR_DATA( name, true, axis, -1, DefaultControllerName, 0, 0, 0, 1000.0, "MOTION", "DRILLING", "", displayName, "", false, false, "", "", "CYAN", false, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, unit, 300.0, 300.0, 500.… |
| 902 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_MOTOR_DATA( name, true, axis, -1, DefaultControllerName, 0, 0, 0, 1000.0, "MOTION", "DRILLING", "", displayName, "", false, false, "", "", "CYAN", false, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, unit, 300.0, 300.0, 500.0,  |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetInitialPosition` · L945–960

[Drilling.Common/Motion/CMotionManager.cs:945–960](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L945-L960)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CMotionManager.GetInitialPosition(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axisName | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:882–882](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L882-L882) | GetInitialPosition | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 947 | NormalizeAxisId | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeAxisId(string) · Drilling.Common/Motion/CMotionManager.cs:962 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 947 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxisId(axisName) |
| 947 | return | 호출자에게 값 또는 제어를 반환합니다: return NormalizeAxisId(axisName) switch { "GX" => 12.340, "GY" => -8.960, "X" => 125.000, "Y" => -75.000, "Z" => 23.500, "THETA" => 0.002, "ATTENUATOR" => 55.000, "BET_MAG" => 1.000, "BET_DIV" => 1.000, _ => 0.0 }; |
| 947 | switch-expression | 값별 결과식을 선택합니다: NormalizeAxisId(axisName) switch { "GX" => 12.340, "GY" => -8.960, "X" => 125.000, "Y" => -75.000, "Z" => 23.500, "THETA" => 0.002, "ATTENUATOR" => 55.000, "BET_MAG" => 1.000, "BET_DIV" => 1.000, _ => 0.0 } |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetInitialPosition"]
 N0["L947 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NormalizeAxisId` · L962–965

[Drilling.Common/Motion/CMotionManager.cs:962–965](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L962-L965)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionManager.NormalizeAxisId(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axisId | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:40–40](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L40-L40) | NormalizeAxisId | False |
| [Drilling.Common/Motion/CMotionManager.cs:245–245](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L245-L245) | NormalizeAxisId | False |
| [Drilling.Common/Motion/CMotionManager.cs:292–292](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L292-L292) | NormalizeAxisId | False |
| [Drilling.Common/Motion/CMotionManager.cs:365–365](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L365-L365) | NormalizeAxisId | False |
| [Drilling.Common/Motion/CMotionManager.cs:461–461](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L461-L461) | NormalizeAxisId | False |
| [Drilling.Common/Motion/CMotionManager.cs:555–555](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L555-L555) | NormalizeAxisId | False |
| [Drilling.Common/Motion/CMotionManager.cs:591–591](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L591-L591) | NormalizeAxisId | False |
| [Drilling.Common/Motion/CMotionManager.cs:599–599](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L599-L599) | NormalizeAxisId | False |
| [Drilling.Common/Motion/CMotionManager.cs:624–624](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L624-L624) | NormalizeAxisId | False |
| [Drilling.Common/Motion/CMotionManager.cs:679–679](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L679-L679) | NormalizeAxisId | False |
| [Drilling.Common/Motion/CMotionManager.cs:883–883](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L883-L883) | NormalizeAxisId | False |
| [Drilling.Common/Motion/CMotionManager.cs:947–947](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L947-L947) | NormalizeAxisId | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 964 | axisId.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 964 | axisId.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 964 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: axisId.Trim().ToUpperInvariant() |
| 964 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: axisId.Trim() |
| 964 | return | 호출자에게 값 또는 제어를 반환합니다: return axisId.Trim().ToUpperInvariant(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NormalizeAddress` · L967–970

[Drilling.Common/Motion/CMotionManager.cs:967–970](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L967-L970)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionManager.NormalizeAddress(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| address | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:980–980](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L980-L980) | NormalizeAddress | False |
| [Drilling.Common/Motion/CMotionManager.cs:1055–1055](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1055-L1055) | NormalizeAddress | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 969 | address.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 969 | address.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 969 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: address.Trim().ToUpperInvariant() |
| 969 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: address.Trim() |
| 969 | return | 호출자에게 값 또는 제어를 반환합니다: return address.Trim().ToUpperInvariant(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetIoChannelOrThrow` · L972–1020

[Drilling.Common/Motion/CMotionManager.cs:972–1020](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L972-L1020)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.CMotionManager.ST_IO_STATE Drilling.Common.Motion.CMotionManager.GetIoChannelOrThrow(string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Motion.CMotionManager.ST_IO_STATE |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| ioName | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:407–407](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L407-L407) | GetIoChannelOrThrow | False |
| [Drilling.Common/Motion/CMotionManager.cs:524–524](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L524-L524) | GetIoChannelOrThrow | False |
| [Drilling.Common/Motion/CMotionManager.cs:755–755](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L755-L755) | GetIoChannelOrThrow | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 974 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 976 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 980 | NormalizeAddress | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeAddress(string) · Drilling.Common/Motion/CMotionManager.cs:967 |
| 981 | _io.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionManager.ST_IO_STATE>.TryGetValue(string, out Drilling.Common.Motion.CMotionManager.ST_IO_STATE) |
| 981 | NormalizeIoName | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeIoName(string) · Drilling.Common/Motion/CMotionManager.cs:1027 |
| 991 | _io.Values.Where(ShouldIncludeItem).ToArray | resolved | Drilling.Common.Motion.CMotionManager.ST_IO_STATE[] System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CMotionManager.ST_IO_STATE>.ToArray<Drilling.Common.Motion.CMotionManager.ST_IO_STATE>() |
| 991 | _io.Values.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CMotionManager.ST_IO_STATE> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CMotionManager.ST_IO_STATE>.Where<Drilling.Common.Motion.CMotionManager.ST_IO_STATE>(System.Func<Drilling.Common.Motion.CMotionManager.ST_IO_STATE, bool>) |
| 997 | NormalizeIoName | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeIoName(string) · Drilling.Common/Motion/CMotionManager.cs:1027 |
| 1003 | _io.Values.Where(ShouldIncludeIo).ToArray | resolved | Drilling.Common.Motion.CMotionManager.ST_IO_STATE[] System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CMotionManager.ST_IO_STATE>.ToArray<Drilling.Common.Motion.CMotionManager.ST_IO_STATE>() |
| 1003 | _io.Values.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CMotionManager.ST_IO_STATE> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CMotionManager.ST_IO_STATE>.Where<Drilling.Common.Motion.CMotionManager.ST_IO_STATE>(System.Func<Drilling.Common.Motion.CMotionManager.ST_IO_STATE, bool>) |
| 1011 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1011 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 1011 | matches.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CMotionManager.ST_IO_STATE>.Select<Drilling.Common.Motion.CMotionManager.ST_IO_STATE, string>(System.Func<Drilling.Common.Motion.CMotionManager.ST_IO_STATE, string>) |
| 1019 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1019 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 1019 | _io.Values.OrderBy(SelectDisplayOrder).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CMotionManager.ST_IO_STATE>.Select<Drilling.Common.Motion.CMotionManager.ST_IO_STATE, string>(System.Func<Drilling.Common.Motion.CMotionManager.ST_IO_STATE, string>) |
| 1019 | _io.Values.OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Motion.CMotionManager.ST_IO_STATE> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CMotionManager.ST_IO_STATE>.OrderBy<Drilling.Common.Motion.CMotionManager.ST_IO_STATE, int>(System.Func<Drilling.Common.Motion.CMotionManager.ST_IO_STATE, int>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 974 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(ioName) |
| 974 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(ioName)) |
| 976 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Motion IO name is empty.") |
| 976 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Motion IO name is empty."); |
| 980 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAddress(ioName) |
| 980 | local-declaration | 지역 변수를 선언합니다: var normalizedAddress = NormalizeAddress(ioName); |
| 980 | variable-initializer | 변수의 초기값을 지정합니다: normalizedAddress = NormalizeAddress(ioName) |
| 981 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _io.TryGetValue(NormalizeIoName(ioName), out var channel) |
| 981 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeIoName(ioName) |
| 981 | if | 조건에 따라 분기합니다: if (_io.TryGetValue(NormalizeIoName(ioName), out var channel)) |
| 983 | return | 호출자에게 값 또는 제어를 반환합니다: return channel; |
| 991 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _io.Values.Where(ShouldIncludeItem).ToArray() |
| 991 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _io.Values.Where(ShouldIncludeItem) |
| 991 | local-declaration | 지역 변수를 선언합니다: var addressMatches = _io.Values.Where(ShouldIncludeItem).ToArray(); |
| 991 | variable-initializer | 변수의 초기값을 지정합니다: addressMatches = _io.Values.Where(ShouldIncludeItem).ToArray() |
| 992 | if | 조건에 따라 분기합니다: if (addressMatches.Length == 1) |
| 994 | return | 호출자에게 값 또는 제어를 반환합니다: return addressMatches[0]; |
| 997 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeIoName(ioName) |
| 997 | local-declaration | 지역 변수를 선언합니다: var normalizedName = NormalizeIoName(ioName); |
| 997 | variable-initializer | 변수의 초기값을 지정합니다: normalizedName = NormalizeIoName(ioName) |
| 1003 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _io.Values.Where(ShouldIncludeIo).ToArray() |
| 1003 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _io.Values.Where(ShouldIncludeIo) |
| 1003 | local-declaration | 지역 변수를 선언합니다: var matches = _io.Values.Where(ShouldIncludeIo).ToArray(); |
| 1003 | variable-initializer | 변수의 초기값을 지정합니다: matches = _io.Values.Where(ShouldIncludeIo).ToArray() |
| 1004 | if | 조건에 따라 분기합니다: if (matches.Length == 1) |
| 1006 | return | 호출자에게 값 또는 제어를 반환합니다: return matches[0]; |
| 1009 | if | 조건에 따라 분기합니다: if (matches.Length > 1) |
| 1011 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Motion IO name is ambiguous: {ioName}. Matches={string.Join(", ", matches.Select(FormatIoReference))}") |
| 1011 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(", ", matches.Select(FormatIoReference)) |
| 1011 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: matches.Select(FormatIoReference) |
| 1011 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Motion IO name is ambiguous: {ioName}. Matches={string.Join(", ", matches.Select(FormatIoReference))}"); |
| 1019 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Motion IO was not registered: {ioName}. Available={string.Join(", ", _io.Values.OrderBy(SelectDisplayOrder).Select(FormatIoReference))}") |
| 1019 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(", ", _io.Values.OrderBy(SelectDisplayOrder).Select(FormatIoReference)) |
| 1019 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _io.Values.OrderBy(SelectDisplayOrder).Select(FormatIoReference) |
| 1019 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _io.Values.OrderBy(SelectDisplayOrder) |
| 1019 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Motion IO was not registered: {ioName}. Available={string.Join(", ", _io.Values.OrderBy(SelectDisplayOrder).Select(FormatIoReference))}"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetIoChannelOrThrow"]
 N0["L974 if"]
 M -->|포함| N0
 N1["L981 if"]
 M -->|포함| N1
 N2["L992 if"]
 M -->|포함| N2
 N3["L1004 if"]
 M -->|포함| N3
 N4["L1009 if"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ShouldIncludeItem` · L986–989

[Drilling.Common/Motion/CMotionManager.cs:986–989](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L986-L989)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool ShouldIncludeItem(Drilling.Common.Motion.CMotionManager.ST_IO_STATE) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| item | Drilling.Common.Motion.CMotionManager.ST_IO_STATE | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 988 | item.Address.Equals | resolved | bool string.Equals(string?, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 988 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Address.Equals(normalizedAddress, StringComparison.OrdinalIgnoreCase) |
| 988 | return | 호출자에게 값 또는 제어를 반환합니다: return item.Address.Equals(normalizedAddress, StringComparison.OrdinalIgnoreCase); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ShouldIncludeIo` · L998–1001

[Drilling.Common/Motion/CMotionManager.cs:998–1001](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L998-L1001)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool ShouldIncludeIo(Drilling.Common.Motion.CMotionManager.ST_IO_STATE) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| item | Drilling.Common.Motion.CMotionManager.ST_IO_STATE | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1000 | NormalizeIoName(item.Name).Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1000 | NormalizeIoName | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeIoName(string) · Drilling.Common/Motion/CMotionManager.cs:1027 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1000 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeIoName(item.Name).Equals(normalizedName, StringComparison.OrdinalIgnoreCase) |
| 1000 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeIoName(item.Name) |
| 1000 | return | 호출자에게 값 또는 제어를 반환합니다: return NormalizeIoName(item.Name).Equals(normalizedName, StringComparison.OrdinalIgnoreCase); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectDisplayOrder` · L1014–1017

[Drilling.Common/Motion/CMotionManager.cs:1014–1017](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1014-L1017)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int SelectDisplayOrder(Drilling.Common.Motion.CMotionManager.ST_IO_STATE) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| item | Drilling.Common.Motion.CMotionManager.ST_IO_STATE | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1016 | return | 호출자에게 값 또는 제어를 반환합니다: return item.DisplayOrder; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FormatIoReference` · L1022–1025

[Drilling.Common/Motion/CMotionManager.cs:1022–1025](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1022-L1025)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionManager.FormatIoReference(Drilling.Common.Motion.CMotionManager.ST_IO_STATE) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| channel | Drilling.Common.Motion.CMotionManager.ST_IO_STATE | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:410–410](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L410-L410) | FormatIoReference | False |
| [Drilling.Common/Motion/CMotionManager.cs:526–526](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L526-L526) | FormatIoReference | False |
| [Drilling.Common/Motion/CMotionManager.cs:758–758](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L758-L758) | FormatIoReference | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1024 | return | 호출자에게 값 또는 제어를 반환합니다: return $"{channel.Id}({channel.Address})"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NormalizeIoName` · L1027–1042

[Drilling.Common/Motion/CMotionManager.cs:1027–1042](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1027-L1042)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionManager.NormalizeIoName(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:981–981](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L981-L981) | NormalizeIoName | False |
| [Drilling.Common/Motion/CMotionManager.cs:997–997](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L997-L997) | NormalizeIoName | False |
| [Drilling.Common/Motion/CMotionManager.cs:1000–1000](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1000-L1000) | NormalizeIoName | False |
| [Drilling.Common/Motion/CMotionManager.cs:1054–1054](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1054-L1054) | NormalizeIoName | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1034 | value.Trim().ToUpperInvariant().Select(SelectItem).ToArray | resolved | char[] System.Collections.Generic.IEnumerable<char>.ToArray<char>() |
| 1034 | value.Trim().ToUpperInvariant().Select | resolved | System.Collections.Generic.IEnumerable<char> System.Collections.Generic.IEnumerable<char>.Select<char, char>(System.Func<char, char>) |
| 1034 | value.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 1034 | value.Trim | resolved | string string.Trim() |
| 1035 | new string | resolved | string.String(char[]?) |
| 1036 | compact.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 1038 | compact.Replace | resolved | string string.Replace(string, string?, System.StringComparison) |
| 1041 | compact.Trim | resolved | string string.Trim(char) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1034 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim().ToUpperInvariant().Select(SelectItem).ToArray() |
| 1034 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim().ToUpperInvariant().Select(SelectItem) |
| 1034 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim().ToUpperInvariant() |
| 1034 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim() |
| 1034 | local-declaration | 지역 변수를 선언합니다: var chars = value.Trim().ToUpperInvariant().Select(SelectItem).ToArray(); |
| 1034 | variable-initializer | 변수의 초기값을 지정합니다: chars = value.Trim().ToUpperInvariant().Select(SelectItem).ToArray() |
| 1035 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new string (chars) |
| 1035 | local-declaration | 지역 변수를 선언합니다: var compact = new string (chars); |
| 1035 | variable-initializer | 변수의 초기값을 지정합니다: compact = new string (chars) |
| 1036 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: compact.Contains("__", StringComparison.Ordinal) |
| 1036 | while | 조건을 먼저 확인하며 반복합니다: while (compact.Contains("__", StringComparison.Ordinal)) |
| 1038 | assignment | 값을 대상에 대입합니다: compact = compact.Replace("__", "_", StringComparison.Ordinal) |
| 1038 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: compact.Replace("__", "_", StringComparison.Ordinal) |
| 1041 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: compact.Trim('_') |
| 1041 | return | 호출자에게 값 또는 제어를 반환합니다: return compact.Trim('_'); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["NormalizeIoName"]
 N0["L1036 while"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectItem` · L1029–1032

[Drilling.Common/Motion/CMotionManager.cs:1029–1032](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1029-L1032)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | char SelectItem(char) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | char |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| ch | char | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1031 | char.IsLetterOrDigit | resolved | bool char.IsLetterOrDigit(char) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1031 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: char.IsLetterOrDigit(ch) |
| 1031 | conditional-expression | 조건에 따라 결과식을 선택합니다: char.IsLetterOrDigit(ch) ? ch : '_' |
| 1031 | return | 호출자에게 값 또는 제어를 반환합니다: return char.IsLetterOrDigit(ch) ? ch : '_'; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateIo` · L1044–1072

[Drilling.Common/Motion/CMotionManager.cs:1044–1072](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1044-L1072)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionManager.ST_IO_STATE> Drilling.Common.Motion.CMotionManager.CreateIo(System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_IO_DATA>?) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionManager.ST_IO_STATE> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| ioData | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_IO_DATA>? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:45–45](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L45-L45) | CreateIo | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1071 | (ioData ?? []).Where(IsUse).Select(BuildIo).ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionManager.ST_IO_STATE> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CMotionManager.ST_IO_STATE>.ToDictionary<Drilling.Common.Motion.CMotionManager.ST_IO_STATE, string>(System.Func<Drilling.Common.Motion.CMotionManager.ST_IO_STATE, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1071 | (ioData ?? []).Where(IsUse).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CMotionManager.ST_IO_STATE> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_IO_DATA>.Select<Drilling.Common.Motion.ST_IO_DATA, Drilling.Common.Motion.CMotionManager.ST_IO_STATE>(System.Func<Drilling.Common.Motion.ST_IO_DATA, Drilling.Common.Motion.CMotionManager.ST_IO_STATE>) |
| 1071 | (ioData ?? []).Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_IO_DATA> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_IO_DATA>.Where<Drilling.Common.Motion.ST_IO_DATA>(System.Func<Drilling.Common.Motion.ST_IO_DATA, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1071 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (ioData ?? []).Where(IsUse).Select(BuildIo).ToDictionary(SelectId, StringComparer.OrdinalIgnoreCase) |
| 1071 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (ioData ?? []).Where(IsUse).Select(BuildIo) |
| 1071 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (ioData ?? []).Where(IsUse) |
| 1071 | return | 호출자에게 값 또는 제어를 반환합니다: return (ioData ?? []).Where(IsUse).Select(BuildIo).ToDictionary(SelectId, StringComparer.OrdinalIgnoreCase); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `IsUse` · L1046–1049

[Drilling.Common/Motion/CMotionManager.cs:1046–1049](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1046-L1049)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool IsUse(Drilling.Common.Motion.ST_IO_DATA) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| channel | Drilling.Common.Motion.ST_IO_DATA | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1048 | return | 호출자에게 값 또는 제어를 반환합니다: return channel.Use; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `BuildIo` · L1051–1064

[Drilling.Common/Motion/CMotionManager.cs:1051–1064](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1051-L1064)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.CMotionManager.ST_IO_STATE BuildIo(Drilling.Common.Motion.ST_IO_DATA) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | Drilling.Common.Motion.CMotionManager.ST_IO_STATE |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| channel | Drilling.Common.Motion.ST_IO_DATA | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1053 | new ST_IO_STATE | resolved | Drilling.Common.Motion.CMotionManager.ST_IO_STATE.ST_IO_STATE(string, string, string, bool, bool, string, int, int, string) · Drilling.Common/Motion/CMotionManager.cs:1168 |
| 1054 | NormalizeIoName | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeIoName(string) · Drilling.Common/Motion/CMotionManager.cs:1027 |
| 1055 | NormalizeAddress | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeAddress(string) · Drilling.Common/Motion/CMotionManager.cs:967 |
| 1056 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1056 | channel.Name.Trim | resolved | string string.Trim() |
| 1059 | NormalizeControllerName | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeControllerName(string) · Drilling.Common/Motion/CMotionManager.cs:1099 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1053 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_IO_STATE( NormalizeIoName(channel.Id), NormalizeAddress(channel.Address), string.IsNullOrWhiteSpace(channel.Name) ? channel.Id : channel.Name.Trim(), channel.InitialState, channel.IsOutput, NormalizeControllerName… |
| 1053 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_IO_STATE( NormalizeIoName(channel.Id), NormalizeAddress(channel.Address), string.IsNullOrWhiteSpace(channel.Name) ? channel.Id : channel.Name.Trim(), channel.InitialState, channel.IsOutput, NormalizeControllerName(ch |
| 1054 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeIoName(channel.Id) |
| 1055 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAddress(channel.Address) |
| 1056 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(channel.Name) |
| 1056 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: channel.Name.Trim() |
| 1056 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(channel.Name) ? channel.Id : channel.Name.Trim() |
| 1059 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeControllerName(channel.DevType) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectId` · L1066–1069

[Drilling.Common/Motion/CMotionManager.cs:1066–1069](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1066-L1069)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectId(Drilling.Common.Motion.CMotionManager.ST_IO_STATE) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| channel | Drilling.Common.Motion.CMotionManager.ST_IO_STATE | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1068 | return | 호출자에게 값 또는 제어를 반환합니다: return channel.Id; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NormalizeStationName` · L1074–1077

[Drilling.Common/Motion/CMotionManager.cs:1074–1077](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1074-L1077)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionManager.NormalizeStationName(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| stationName | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:235–235](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L235-L235) | NormalizeStationName | False |
| [Drilling.Common/Motion/CMotionManager.cs:719–719](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L719-L719) | NormalizeStationName | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1076 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1076 | stationName.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 1076 | stationName.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1076 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(stationName) |
| 1076 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stationName.Trim().ToUpperInvariant() |
| 1076 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stationName.Trim() |
| 1076 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(stationName) ? "DRILLING" : stationName.Trim().ToUpperInvariant() |
| 1076 | return | 호출자에게 값 또는 제어를 반환합니다: return string.IsNullOrWhiteSpace(stationName) ? "DRILLING" : stationName.Trim().ToUpperInvariant(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetControllerKey` · L1079–1082

[Drilling.Common/Motion/CMotionManager.cs:1079–1082](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1079-L1082)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionManager.GetControllerKey(string, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| controller | string | None | False /  |
| deviceNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L58-L58) | GetControllerKey | False |
| [Drilling.Common/Motion/CMotionManager.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L101-L101) | GetControllerKey | False |
| [Drilling.Common/Motion/CMotionManager.cs:158–158](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L158-L158) | GetControllerKey | False |
| [Drilling.Common/Motion/CMotionManager.cs:185–185](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L185-L185) | GetControllerKey | False |
| [Drilling.Common/Motion/CMotionManager.cs:287–287](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L287-L287) | GetControllerKey | False |
| [Drilling.Common/Motion/CMotionManager.cs:385–385](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L385-L385) | GetControllerKey | False |
| [Drilling.Common/Motion/CMotionManager.cs:536–536](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L536-L536) | GetControllerKey | False |
| [Drilling.Common/Motion/CMotionManager.cs:541–541](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L541-L541) | GetControllerKey | False |
| [Drilling.Common/Motion/CMotionManager.cs:571–571](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L571-L571) | GetControllerKey | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1081 | NormalizeControllerName | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeControllerName(string) · Drilling.Common/Motion/CMotionManager.cs:1099 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1081 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeControllerName(controller) |
| 1081 | return | 호출자에게 값 또는 제어를 반환합니다: return $"{NormalizeControllerName(controller)}:{deviceNo}"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LoadMotionControllerTypes` · L1084–1092

[Drilling.Common/Motion/CMotionManager.cs:1084–1092](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1084-L1092)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<string, System.Type> Drilling.Common.Motion.CMotionManager.LoadMotionControllerTypes() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<string, System.Type> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L16-L16) | LoadMotionControllerTypes | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1091 | typeof(CMotionController).Assembly.GetTypes().Where(ShouldIncludeItem).Select(type => new { Type = type, Attribute = type.GetCustomAttribute<CMotionControllerTypeAttribute>() }).Where(item => item.Attribute is not null && item.Attribute.ControllerNames.Count > 0).SelectMany(item => item.Attribute!.ControllerNames.Select(controller => new { Controll… | resolved | System.Collections.Generic.Dictionary<string, System.Type> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, <anonymous type: string Controller, System.Type Type>>>.ToDictionary<System.Linq.IGrouping<string, <anonymous type: string Controller, System.Type Type>>, string, System.Type>(System.Func<System.Linq.IGrouping<string, <anonymous type: string Controller, System.Type Type>>, string>, System.Func<System.Linq.IGrouping<string, <anonymous type: string Controller, System.Type Type>>, System.Type>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1091 | typeof(CMotionController).Assembly.GetTypes().Where(ShouldIncludeItem).Select(type => new { Type = type, Attribute = type.GetCustomAttribute<CMotionControllerTypeAttribute>() }).Where(item => item.Attribute is not null && item.Attribute.ControllerNames.Count > 0).SelectMany(item => item.Attribute!.ControllerNames.Select(controller => new { Controll… | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, <anonymous type: string Controller, System.Type Type>>> System.Collections.Generic.IEnumerable<<anonymous type: string Controller, System.Type Type>>.GroupBy<<anonymous type: string Controller, System.Type Type>, string>(System.Func<<anonymous type: string Controller, System.Type Type>, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1091 | typeof(CMotionController).Assembly.GetTypes().Where(ShouldIncludeItem).Select(type => new { Type = type, Attribute = type.GetCustomAttribute<CMotionControllerTypeAttribute>() }).Where(item => item.Attribute is not null && item.Attribute.ControllerNames.Count > 0).SelectMany | resolved | System.Collections.Generic.IEnumerable<<anonymous type: string Controller, System.Type Type>> System.Collections.Generic.IEnumerable<<anonymous type: System.Type Type, Drilling.Common.Motion.CMotionControllerTypeAttribute? Attribute>>.SelectMany<<anonymous type: System.Type Type, Drilling.Common.Motion.CMotionControllerTypeAttribute? Attribute>, <anonymous type: string Controller, System.Type Type>>(System.Func<<anonymous type: System.Type Type, Drilling.Common.Motion.CMotionControllerTypeAttribute? Attribute>, System.Collections.Generic.IEnumerable<<anonymous type: string Controller, System.Type Type>>>) |
| 1091 | typeof(CMotionController).Assembly.GetTypes().Where(ShouldIncludeItem).Select(type => new { Type = type, Attribute = type.GetCustomAttribute<CMotionControllerTypeAttribute>() }).Where | resolved | System.Collections.Generic.IEnumerable<<anonymous type: System.Type Type, Drilling.Common.Motion.CMotionControllerTypeAttribute? Attribute>> System.Collections.Generic.IEnumerable<<anonymous type: System.Type Type, Drilling.Common.Motion.CMotionControllerTypeAttribute? Attribute>>.Where<<anonymous type: System.Type Type, Drilling.Common.Motion.CMotionControllerTypeAttribute? Attribute>>(System.Func<<anonymous type: System.Type Type, Drilling.Common.Motion.CMotionControllerTypeAttribute? Attribute>, bool>) |
| 1091 | typeof(CMotionController).Assembly.GetTypes().Where(ShouldIncludeItem).Select | resolved | System.Collections.Generic.IEnumerable<<anonymous type: System.Type Type, Drilling.Common.Motion.CMotionControllerTypeAttribute? Attribute>> System.Collections.Generic.IEnumerable<System.Type>.Select<System.Type, <anonymous type: System.Type Type, Drilling.Common.Motion.CMotionControllerTypeAttribute? Attribute>>(System.Func<System.Type, <anonymous type: System.Type Type, Drilling.Common.Motion.CMotionControllerTypeAttribute? Attribute>>) |
| 1091 | typeof(CMotionController).Assembly.GetTypes().Where | resolved | System.Collections.Generic.IEnumerable<System.Type> System.Collections.Generic.IEnumerable<System.Type>.Where<System.Type>(System.Func<System.Type, bool>) |
| 1091 | typeof(CMotionController).Assembly.GetTypes | resolved · 동적 구현 선택 가능 | System.Type[] System.Reflection.Assembly.GetTypes() |
| 1091 | type.GetCustomAttribute<CMotionControllerTypeAttribute> | resolved | Drilling.Common.Motion.CMotionControllerTypeAttribute? System.Reflection.MemberInfo.GetCustomAttribute<Drilling.Common.Motion.CMotionControllerTypeAttribute>() |
| 1091 | item.Attribute!.ControllerNames.Select | resolved | System.Collections.Generic.IEnumerable<<anonymous type: string Controller, System.Type Type>> System.Collections.Generic.IEnumerable<string>.Select<string, <anonymous type: string Controller, System.Type Type>>(System.Func<string, <anonymous type: string Controller, System.Type Type>>) |
| 1091 | NormalizeControllerName | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeControllerName(string) · Drilling.Common/Motion/CMotionManager.cs:1099 |
| 1091 | group.First | resolved | <anonymous type: string Controller, System.Type Type> System.Collections.Generic.IEnumerable<<anonymous type: string Controller, System.Type Type>>.First<<anonymous type: string Controller, System.Type Type>>() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1091 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CMotionController).Assembly.GetTypes().Where(ShouldIncludeItem).Select(type => new { Type = type, Attribute = type.GetCustomAttribute<CMotionControllerTypeAttribute>() }).Where(item => item.Attribute is not null &… |
| 1091 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CMotionController).Assembly.GetTypes().Where(ShouldIncludeItem).Select(type => new { Type = type, Attribute = type.GetCustomAttribute<CMotionControllerTypeAttribute>() }).Where(item => item.Attribute is not null &… |
| 1091 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CMotionController).Assembly.GetTypes().Where(ShouldIncludeItem).Select(type => new { Type = type, Attribute = type.GetCustomAttribute<CMotionControllerTypeAttribute>() }).Where(item => item.Attribute is not null &… |
| 1091 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CMotionController).Assembly.GetTypes().Where(ShouldIncludeItem).Select(type => new { Type = type, Attribute = type.GetCustomAttribute<CMotionControllerTypeAttribute>() }).Where(item => item.Attribute is not null &… |
| 1091 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CMotionController).Assembly.GetTypes().Where(ShouldIncludeItem).Select(type => new { Type = type, Attribute = type.GetCustomAttribute<CMotionControllerTypeAttribute>() }) |
| 1091 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CMotionController).Assembly.GetTypes().Where(ShouldIncludeItem) |
| 1091 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CMotionController).Assembly.GetTypes() |
| 1091 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: type.GetCustomAttribute<CMotionControllerTypeAttribute>() |
| 1091 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Attribute!.ControllerNames.Select(controller => new { Controller = NormalizeControllerName(controller), item.Type }) |
| 1091 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeControllerName(controller) |
| 1091 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.First() |
| 1091 | return | 호출자에게 값 또는 제어를 반환합니다: return typeof(CMotionController).Assembly.GetTypes().Where(ShouldIncludeItem).Select(type => new { Type = type, Attribute = type.GetCustomAttribute<CMotionControllerTypeAttribute>() }).Where(item => item.Attribute is not null && i |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ShouldIncludeItem` · L1086–1089

[Drilling.Common/Motion/CMotionManager.cs:1086–1089](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1086-L1089)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool ShouldIncludeItem(System.Type) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| type | System.Type | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1088 | typeof(CMotionController).IsAssignableFrom | resolved · 동적 구현 선택 가능 | bool System.Type.IsAssignableFrom(System.Type?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1088 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CMotionController).IsAssignableFrom(type) |
| 1088 | return | 호출자에게 값 또는 제어를 반환합니다: return !type.IsAbstract && typeof(CMotionController).IsAssignableFrom(type); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateMotionControllerNotRegisteredException` · L1094–1097

[Drilling.Common/Motion/CMotionManager.cs:1094–1097](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1094-L1097)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.InvalidOperationException Drilling.Common.Motion.CMotionManager.CreateMotionControllerNotRegisteredException(string, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.InvalidOperationException |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| controller | string | None | False /  |
| deviceNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:114–114](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L114-L114) | CreateMotionControllerNotRegisteredException | False |
| [Drilling.Common/Motion/CMotionManager.cs:387–387](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L387-L387) | CreateMotionControllerNotRegisteredException | False |
| [Drilling.Common/Motion/CMotionManager.cs:416–416](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L416-L416) | CreateMotionControllerNotRegisteredException | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1096 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1096 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Motion controller is not registered. DevType={controller}, DevNo={deviceNo}. Add a C*Motion.cs class with CMotionControllerType.") |
| 1096 | return | 호출자에게 값 또는 제어를 반환합니다: return new InvalidOperationException($"Motion controller is not registered. DevType={controller}, DevNo={deviceNo}. Add a C*Motion.cs class with CMotionControllerType."); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NormalizeControllerName` · L1099–1102

[Drilling.Common/Motion/CMotionManager.cs:1099–1102](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1099-L1102)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionManager.NormalizeControllerName(string) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:305–305](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L305-L305) | NormalizeControllerName | False |
| [Drilling.Common/Motion/CMotionManager.cs:688–688](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L688-L688) | NormalizeControllerName | False |
| [Drilling.Common/Motion/CMotionManager.cs:1059–1059](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1059-L1059) | NormalizeControllerName | False |
| [Drilling.Common/Motion/CMotionManager.cs:1081–1081](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1081-L1081) | NormalizeControllerName | False |
| [Drilling.Common/Motion/CMotionManager.cs:1091–1091](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1091-L1091) | NormalizeControllerName | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1101 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1101 | value.Trim().ToUpperInvariant().Replace | resolved | string string.Replace(string, string?, System.StringComparison) |
| 1101 | value.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 1101 | value.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(value) |
| 1101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim().ToUpperInvariant().Replace(" ", "", StringComparison.OrdinalIgnoreCase) |
| 1101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim().ToUpperInvariant() |
| 1101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim() |
| 1101 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(value) ? DefaultControllerName : value.Trim().ToUpperInvariant().Replace(" ", "", StringComparison.OrdinalIgnoreCase) |
| 1101 | return | 호출자에게 값 또는 제어를 반환합니다: return string.IsNullOrWhiteSpace(value) ? DefaultControllerName : value.Trim().ToUpperInvariant().Replace(" ", "", StringComparison.OrdinalIgnoreCase); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FormatMotionCommand` · L1104–1118

[Drilling.Common/Motion/CMotionManager.cs:1104–1118](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1104-L1118)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionManager.FormatMotionCommand(Drilling.Common.Motion.EN_MOTION_COMMAND) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | Drilling.Common.Motion.EN_MOTION_COMMAND | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:432–432](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L432-L432) | FormatMotionCommand | False |
| [Drilling.Common/Motion/CMotionManager.cs:436–436](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L436-L436) | FormatMotionCommand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1117 | command.ToString().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 1117 | command.ToString | resolved · 동적 구현 선택 가능 | string System.Enum.ToString() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1106 | return | 호출자에게 값 또는 제어를 반환합니다: return command switch { EN_MOTION_COMMAND.ServoOn => "SERVO ON", EN_MOTION_COMMAND.ServoOff => "SERVO OFF", EN_MOTION_COMMAND.MoveAbs => "ABS MOVE", EN_MOTION_COMMAND.MoveRel => "REL MOVE", EN_MOTION_COMMAND.ResetAlarm => "RESET A |
| 1106 | switch-expression | 값별 결과식을 선택합니다: command switch { EN_MOTION_COMMAND.ServoOn => "SERVO ON", EN_MOTION_COMMAND.ServoOff => "SERVO OFF", EN_MOTION_COMMAND.MoveAbs => "ABS MOVE", EN_MOTION_COMMAND.MoveRel => "REL MOVE", EN_MOTION_COMMAND.ResetAlarm => "RESET ALARM",  |
| 1117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.ToString().ToUpperInvariant() |
| 1117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.ToString() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FormatMotionCommand"]
 N0["L1106 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FormatAggregateException` · L1120–1129

[Drilling.Common/Motion/CMotionManager.cs:1120–1129](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1120-L1129)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionManager.FormatAggregateException(System.AggregateException) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| exception | System.AggregateException | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:514–514](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L514-L514) | FormatAggregateException | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1122 | new List<string> | resolved | System.Collections.Generic.List<string>.List() |
| 1123 | exception.Flatten | resolved | System.AggregateException System.AggregateException.Flatten() |
| 1125 | messages.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1128 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<string>() |
| 1122 | local-declaration | 지역 변수를 선언합니다: var messages = new List<string>(); |
| 1122 | variable-initializer | 변수의 초기값을 지정합니다: messages = new List<string>() |
| 1123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: exception.Flatten() |
| 1123 | foreach | 컬렉션 요소를 순회합니다: foreach (var innerException in exception.Flatten().InnerExceptions) |
| 1125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: messages.Add(innerException.Message) |
| 1128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(" &#124; ", messages) |
| 1128 | return | 호출자에게 값 또는 제어를 반환합니다: return string.Join(" &#124; ", messages); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FormatAggregateException"]
 N0["L1123 foreach"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsOnText` · L1131–1134

[Drilling.Common/Motion/CMotionManager.cs:1131–1134](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1131-L1134)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CMotionManager.IsOnText(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:769–769](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L769-L769) | IsOnText | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1133 | value.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 1133 | value.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim().ToUpperInvariant() |
| 1133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim() |
| 1133 | return | 호출자에게 값 또는 제어를 반환합니다: return value.Trim().ToUpperInvariant()is "1" or "ON" or "TRUE" or "YES"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `AxisId` · L1151–1151

[Drilling.Common/Motion/CMotionManager.cs:1151–1151](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1151-L1151)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.AxisId |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:49763:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_AxisId` · L1151–1151

[Drilling.Common/Motion/CMotionManager.cs:1151–1151](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1151-L1151)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.AxisId.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:49763:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Name` · L1152–1152

[Drilling.Common/Motion/CMotionManager.cs:1152–1152](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1152-L1152)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.Name |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:49763:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Name` · L1152–1152

[Drilling.Common/Motion/CMotionManager.cs:1152–1152](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1152-L1152)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.Name.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:49763:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CurrentPosition` · L1153–1153

[Drilling.Common/Motion/CMotionManager.cs:1153–1153](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1153-L1153)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.CurrentPosition |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:49763:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CurrentPosition` · L1153–1153

[Drilling.Common/Motion/CMotionManager.cs:1153–1153](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1153-L1153)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.CurrentPosition.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:49763:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_CurrentPosition` · L1153–1153

[Drilling.Common/Motion/CMotionManager.cs:1153–1153](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1153-L1153)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.CurrentPosition.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:49763:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `TargetPosition` · L1154–1154

[Drilling.Common/Motion/CMotionManager.cs:1154–1154](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1154-L1154)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.TargetPosition |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:49763:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_TargetPosition` · L1154–1154

[Drilling.Common/Motion/CMotionManager.cs:1154–1154](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1154-L1154)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.TargetPosition.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:49763:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_TargetPosition` · L1154–1154

[Drilling.Common/Motion/CMotionManager.cs:1154–1154](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1154-L1154)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.TargetPosition.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:49763:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CommandPosition` · L1155–1155

[Drilling.Common/Motion/CMotionManager.cs:1155–1155](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1155-L1155)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.CommandPosition |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:49763:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CommandPosition` · L1155–1155

[Drilling.Common/Motion/CMotionManager.cs:1155–1155](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1155-L1155)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.CommandPosition.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:49763:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_CommandPosition` · L1155–1155

[Drilling.Common/Motion/CMotionManager.cs:1155–1155](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1155-L1155)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.CommandPosition.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:49763:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `FeedbackVelocity` · L1156–1156

[Drilling.Common/Motion/CMotionManager.cs:1156–1156](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1156-L1156)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.FeedbackVelocity |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:49763:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_FeedbackVelocity` · L1156–1156

[Drilling.Common/Motion/CMotionManager.cs:1156–1156](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1156-L1156)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.FeedbackVelocity.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:49763:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_FeedbackVelocity` · L1156–1156

[Drilling.Common/Motion/CMotionManager.cs:1156–1156](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1156-L1156)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.FeedbackVelocity.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:49763:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `FeedbackAcceleration` · L1157–1157

[Drilling.Common/Motion/CMotionManager.cs:1157–1157](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1157-L1157)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.FeedbackAcceleration |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:49763:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_FeedbackAcceleration` · L1157–1157

[Drilling.Common/Motion/CMotionManager.cs:1157–1157](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1157-L1157)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.FeedbackAcceleration.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:49763:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_FeedbackAcceleration` · L1157–1157

[Drilling.Common/Motion/CMotionManager.cs:1157–1157](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1157-L1157)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.FeedbackAcceleration.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:49763:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `SimulationLastTimestamp` · L1158–1158

[Drilling.Common/Motion/CMotionManager.cs:1158–1158](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1158-L1158)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.SimulationLastTimestamp |
| 접근/수식자 | Public / public |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:49763:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1158 | Stopwatch.GetTimestamp | resolved | long System.Diagnostics.Stopwatch.GetTimestamp() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetTimestamp() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_SimulationLastTimestamp` · L1158–1158

[Drilling.Common/Motion/CMotionManager.cs:1158–1158](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1158-L1158)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.SimulationLastTimestamp.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:49763:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_SimulationLastTimestamp` · L1158–1158

[Drilling.Common/Motion/CMotionManager.cs:1158–1158](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1158-L1158)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.SimulationLastTimestamp.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:49763:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | long | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ServoOn` · L1159–1159

[Drilling.Common/Motion/CMotionManager.cs:1159–1159](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1159-L1159)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.ServoOn |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:49763:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ServoOn` · L1159–1159

[Drilling.Common/Motion/CMotionManager.cs:1159–1159](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1159-L1159)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.ServoOn.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:49763:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_ServoOn` · L1159–1159

[Drilling.Common/Motion/CMotionManager.cs:1159–1159](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1159-L1159)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.ServoOn.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:49763:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `HomeCompleted` · L1160–1160

[Drilling.Common/Motion/CMotionManager.cs:1160–1160](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1160-L1160)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.HomeCompleted |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:49763:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_HomeCompleted` · L1160–1160

[Drilling.Common/Motion/CMotionManager.cs:1160–1160](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1160-L1160)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.HomeCompleted.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:49763:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_HomeCompleted` · L1160–1160

[Drilling.Common/Motion/CMotionManager.cs:1160–1160](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1160-L1160)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.HomeCompleted.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:49763:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `LimitPlusOn` · L1161–1161

[Drilling.Common/Motion/CMotionManager.cs:1161–1161](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1161-L1161)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.LimitPlusOn |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:49763:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_LimitPlusOn` · L1161–1161

[Drilling.Common/Motion/CMotionManager.cs:1161–1161](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1161-L1161)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.LimitPlusOn.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:49763:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_LimitPlusOn` · L1161–1161

[Drilling.Common/Motion/CMotionManager.cs:1161–1161](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1161-L1161)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.LimitPlusOn.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:49763:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `LimitMinusOn` · L1162–1162

[Drilling.Common/Motion/CMotionManager.cs:1162–1162](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1162-L1162)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.LimitMinusOn |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:49763:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_LimitMinusOn` · L1162–1162

[Drilling.Common/Motion/CMotionManager.cs:1162–1162](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1162-L1162)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.LimitMinusOn.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:49763:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_LimitMinusOn` · L1162–1162

[Drilling.Common/Motion/CMotionManager.cs:1162–1162](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1162-L1162)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.LimitMinusOn.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:49763:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `AlarmOn` · L1163–1163

[Drilling.Common/Motion/CMotionManager.cs:1163–1163](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1163-L1163)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.AlarmOn |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:49763:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_AlarmOn` · L1163–1163

[Drilling.Common/Motion/CMotionManager.cs:1163–1163](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1163-L1163)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.AlarmOn.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:49763:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_AlarmOn` · L1163–1163

[Drilling.Common/Motion/CMotionManager.cs:1163–1163](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1163-L1163)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.AlarmOn.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:49763:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `StatusOffline` · L1164–1164

[Drilling.Common/Motion/CMotionManager.cs:1164–1164](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1164-L1164)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.StatusOffline |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:49763:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_StatusOffline` · L1164–1164

[Drilling.Common/Motion/CMotionManager.cs:1164–1164](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1164-L1164)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.StatusOffline.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:49763:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_StatusOffline` · L1164–1164

[Drilling.Common/Motion/CMotionManager.cs:1164–1164](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1164-L1164)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.StatusOffline.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:49763:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `DisplayOrder` · L1165–1165

[Drilling.Common/Motion/CMotionManager.cs:1165–1165](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1165-L1165)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.DisplayOrder |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:49763:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_DisplayOrder` · L1165–1165

[Drilling.Common/Motion/CMotionManager.cs:1165–1165](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1165-L1165)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.DisplayOrder.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:49763:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Id` · L1170–1170

[Drilling.Common/Motion/CMotionManager.cs:1170–1170](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1170-L1170)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionManager.ST_IO_STATE.Id |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:51171:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Id` · L1170–1170

[Drilling.Common/Motion/CMotionManager.cs:1170–1170](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1170-L1170)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionManager.ST_IO_STATE.Id.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:51171:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Address` · L1171–1171

[Drilling.Common/Motion/CMotionManager.cs:1171–1171](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1171-L1171)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionManager.ST_IO_STATE.Address |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:51171:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Address` · L1171–1171

[Drilling.Common/Motion/CMotionManager.cs:1171–1171](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1171-L1171)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionManager.ST_IO_STATE.Address.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:51171:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Name` · L1172–1172

[Drilling.Common/Motion/CMotionManager.cs:1172–1172](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1172-L1172)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionManager.ST_IO_STATE.Name |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:51171:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Name` · L1172–1172

[Drilling.Common/Motion/CMotionManager.cs:1172–1172](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1172-L1172)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionManager.ST_IO_STATE.Name.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:51171:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsOn` · L1173–1173

[Drilling.Common/Motion/CMotionManager.cs:1173–1173](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1173-L1173)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CMotionManager.ST_IO_STATE.IsOn |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:51171:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsOn` · L1173–1173

[Drilling.Common/Motion/CMotionManager.cs:1173–1173](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1173-L1173)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CMotionManager.ST_IO_STATE.IsOn.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:51171:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_IsOn` · L1173–1173

[Drilling.Common/Motion/CMotionManager.cs:1173–1173](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1173-L1173)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CMotionManager.ST_IO_STATE.IsOn.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:51171:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsOutput` · L1174–1174

[Drilling.Common/Motion/CMotionManager.cs:1174–1174](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1174-L1174)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CMotionManager.ST_IO_STATE.IsOutput |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:51171:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsOutput` · L1174–1174

[Drilling.Common/Motion/CMotionManager.cs:1174–1174](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1174-L1174)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CMotionManager.ST_IO_STATE.IsOutput.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:51171:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `DevType` · L1175–1175

[Drilling.Common/Motion/CMotionManager.cs:1175–1175](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1175-L1175)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionManager.ST_IO_STATE.DevType |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:51171:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_DevType` · L1175–1175

[Drilling.Common/Motion/CMotionManager.cs:1175–1175](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1175-L1175)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionManager.ST_IO_STATE.DevType.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:51171:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `DevNo` · L1176–1176

[Drilling.Common/Motion/CMotionManager.cs:1176–1176](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1176-L1176)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Motion.CMotionManager.ST_IO_STATE.DevNo |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:51171:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_DevNo` · L1176–1176

[Drilling.Common/Motion/CMotionManager.cs:1176–1176](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1176-L1176)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Motion.CMotionManager.ST_IO_STATE.DevNo.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:51171:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `DisplayOrder` · L1177–1177

[Drilling.Common/Motion/CMotionManager.cs:1177–1177](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1177-L1177)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Motion.CMotionManager.ST_IO_STATE.DisplayOrder |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:51171:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_DisplayOrder` · L1177–1177

[Drilling.Common/Motion/CMotionManager.cs:1177–1177](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1177-L1177)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Motion.CMotionManager.ST_IO_STATE.DisplayOrder.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:51171:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Description` · L1178–1178

[Drilling.Common/Motion/CMotionManager.cs:1178–1178](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1178-L1178)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionManager.ST_IO_STATE.Description |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:51171:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Description` · L1178–1178

[Drilling.Common/Motion/CMotionManager.cs:1178–1178](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1178-L1178)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionManager.ST_IO_STATE.Description.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:51171:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `StageY` · L1184–1184

[Drilling.Common/Motion/CMotionManager.cs:1184–1184](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1184-L1184)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS.StageY |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:51855:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `ReviewX` · L1185–1185

[Drilling.Common/Motion/CMotionManager.cs:1185–1185](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1185-L1185)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS.ReviewX |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:51855:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsMoving` · L1190–1190

[Drilling.Common/Motion/CMotionManager.cs:1190–1190](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1190-L1190)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.ST_MANUAL_STAGE_SIMULATION_AXIS.IsMoving |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:51943:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsMoving` · L1190–1190

[Drilling.Common/Motion/CMotionManager.cs:1190–1190](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1190-L1190)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.ST_MANUAL_STAGE_SIMULATION_AXIS.IsMoving.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:51943:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_IsMoving` · L1190–1190

[Drilling.Common/Motion/CMotionManager.cs:1190–1190](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1190-L1190)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.ST_MANUAL_STAGE_SIMULATION_AXIS.IsMoving.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:51943:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `MoveSpeed` · L1196–1196

[Drilling.Common/Motion/CMotionManager.cs:1196–1196](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1196-L1196)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CManualStageMotionSimulation.MoveSpeed |
| 접근/수식자 | Public / public, const |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:52209:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1196 | variable-initializer | 변수의 초기값을 지정합니다: MoveSpeed = 5.0 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sync` · L1197–1197

[Drilling.Common/Motion/CMotionManager.cs:1197–1197](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1197-L1197)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | object Drilling.Common.Motion.CManualStageMotionSimulation._sync |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | object |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:52209:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1197 | new | resolved | object.Object() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 1197 | variable-initializer | 변수의 초기값을 지정합니다: _sync = new() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_clock` · L1198–1198

[Drilling.Common/Motion/CMotionManager.cs:1198–1198](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1198-L1198)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<double> Drilling.Common.Motion.CManualStageMotionSimulation._clock |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Func<double> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:52209:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1198 | Stopwatch.GetTimestamp | resolved | long System.Diagnostics.Stopwatch.GetTimestamp() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetTimestamp() |
| 1198 | variable-initializer | 변수의 초기값을 지정합니다: _clock = elapsedSeconds ?? (() => (double)Stopwatch.GetTimestamp() / Stopwatch.Frequency) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_axes` · L1199–1203

[Drilling.Common/Motion/CMotionManager.cs:1199–1203](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1199-L1203)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, Drilling.Common.Motion.CManualStageMotionSimulation.AxisState> Drilling.Common.Motion.CManualStageMotionSimulation._axes |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.Dictionary<Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, Drilling.Common.Motion.CManualStageMotionSimulation.AxisState> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:52209:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1199 | new | resolved | System.Collections.Generic.Dictionary<Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, Drilling.Common.Motion.CManualStageMotionSimulation.AxisState>.Dictionary() |
| 1201 | new | resolved | Drilling.Common.Motion.CManualStageMotionSimulation.AxisState.AxisState() · Drilling.Common/Motion/CMotionManager.cs:1358 |
| 1202 | new | resolved | Drilling.Common.Motion.CManualStageMotionSimulation.AxisState.AxisState() · Drilling.Common/Motion/CMotionManager.cs:1358 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { [EN_MANUAL_STAGE_AXIS.StageY] = new(), [EN_MANUAL_STAGE_AXIS.ReviewX] = new() } |
| 1199 | variable-initializer | 변수의 초기값을 지정합니다: _axes = new() { [EN_MANUAL_STAGE_AXIS.StageY] = new(), [EN_MANUAL_STAGE_AXIS.ReviewX] = new() } |
| 1201 | assignment | 값을 대상에 대입합니다: [EN_MANUAL_STAGE_AXIS.StageY] = new() |
| 1201 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 1202 | assignment | 값을 대상에 대입합니다: [EN_MANUAL_STAGE_AXIS.ReviewX] = new() |
| 1202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_updatedAt` · L1204–1204

[Drilling.Common/Motion/CMotionManager.cs:1204–1204](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1204-L1204)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.Common.Motion.CManualStageMotionSimulation._updatedAt |
| 접근/수식자 | Private / private |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:52209:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lease` · L1205–1205

[Drilling.Common/Motion/CMotionManager.cs:1205–1205](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1205-L1205)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.CManualStageMotionSimulation.MotionLease? Drilling.Common.Motion.CManualStageMotionSimulation._lease |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Motion.CManualStageMotionSimulation.MotionLease? |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:52209:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsReserved` · L1206–1213

[Drilling.Common/Motion/CMotionManager.cs:1206–1213](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1206-L1213)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CManualStageMotionSimulation.IsReserved |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:52209:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsReserved` · L1208–1212

[Drilling.Common/Motion/CMotionManager.cs:1208–1212](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1208-L1212)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CManualStageMotionSimulation.IsReserved.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:52209:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1210 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_sync) |
| 1211 | return | 호출자에게 값 또는 제어를 반환합니다: return _lease is not null; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["get_IsReserved"]
 N0["L1210 lock"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AcquireExclusiveMotion` · L1215–1224

[Drilling.Common/Motion/CMotionManager.cs:1215–1224](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1215-L1224)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.CManualStageMotionSimulation.MotionLease Drilling.Common.Motion.CManualStageMotionSimulation.AcquireExclusiveMotion(bool) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.Common.Motion.CManualStageMotionSimulation.MotionLease |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:52209:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| allowStageYMoving | bool | None | True / false |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Station/CStageReviewSequences.cs:258–258](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Station/CStageReviewSequences.cs#L258-L258) | _motion.AcquireExclusiveMotion | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1219 | Advance | resolved | void Drilling.Common.Motion.CManualStageMotionSimulation.Advance() · Drilling.Common/Motion/CMotionManager.cs:1315 |
| 1220 | _axes.Where(pair => !allowStageYMoving &#124;&#124; pair.Key == EN_MANUAL_STAGE_AXIS.ReviewX).Any | resolved | bool System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, Drilling.Common.Motion.CManualStageMotionSimulation.AxisState>>.Any<System.Collections.Generic.KeyValuePair<Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, Drilling.Common.Motion.CManualStageMotionSimulation.AxisState>>(System.Func<System.Collections.Generic.KeyValuePair<Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, Drilling.Common.Motion.CManualStageMotionSimulation.AxisState>, bool>) |
| 1220 | _axes.Where | resolved | System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, Drilling.Common.Motion.CManualStageMotionSimulation.AxisState>> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, Drilling.Common.Motion.CManualStageMotionSimulation.AxisState>>.Where<System.Collections.Generic.KeyValuePair<Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, Drilling.Common.Motion.CManualStageMotionSimulation.AxisState>>(System.Func<System.Collections.Generic.KeyValuePair<Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, Drilling.Common.Motion.CManualStageMotionSimulation.AxisState>, bool>) |
| 1221 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1222 | new MotionLease | resolved | Drilling.Common.Motion.CManualStageMotionSimulation.MotionLease.MotionLease(Drilling.Common.Motion.CManualStageMotionSimulation) · Drilling.Common/Motion/CMotionManager.cs:1371 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1217 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_sync) |
| 1219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Advance() |
| 1220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axes.Where(pair => !allowStageYMoving &#124;&#124; pair.Key == EN_MANUAL_STAGE_AXIS.ReviewX).Any(pair => pair.Value.Speed != 0 &#124;&#124; pair.Value.Target.HasValue) |
| 1220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axes.Where(pair => !allowStageYMoving &#124;&#124; pair.Key == EN_MANUAL_STAGE_AXIS.ReviewX) |
| 1220 | if | 조건에 따라 분기합니다: if (_lease is not null &#124;&#124; _axes.Where(pair => !allowStageYMoving &#124;&#124; pair.Key == EN_MANUAL_STAGE_AXIS.ReviewX).Any(pair => pair.Value.Speed != 0 &#124;&#124; pair.Value.Target.HasValue)) |
| 1221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Stage가 사용 중입니다. 정지 후 다시 실행해 주세요.") |
| 1221 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Stage가 사용 중입니다. 정지 후 다시 실행해 주세요."); |
| 1222 | assignment | 값을 대상에 대입합니다: _lease = new MotionLease(this) |
| 1222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new MotionLease(this) |
| 1222 | return | 호출자에게 값 또는 제어를 반환합니다: return _lease = new MotionLease(this); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AcquireExclusiveMotion"]
 N0["L1217 lock"]
 M -->|포함| N0
 N1["L1220 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetSnapshot` · L1226–1233

[Drilling.Common/Motion/CMotionManager.cs:1226–1233](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1226-L1233)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MANUAL_STAGE_SIMULATION_AXIS> Drilling.Common.Motion.CManualStageMotionSimulation.GetSnapshot() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MANUAL_STAGE_SIMULATION_AXIS> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:52209:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CInterfaceManager.cs:2225–2225](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Interface/CInterfaceManager.cs#L2225-L2225) | GetStageMotionSimulation(deviceNo).GetSnapshot | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:193–193](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L193-L193) | _simulation.GetSnapshot | False |
| [Drilling.UI/Menu/Menus/CMenuManual.cs:7412–7412](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuManual.cs#L7412-L7412) | _simulation().GetSnapshot | False |
| [Drilling.UI/Menu/Menus/CMenuManual.cs:7446–7446](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuManual.cs#L7446-L7446) | _simulation().GetSnapshot | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1230 | Advance | resolved | void Drilling.Common.Motion.CManualStageMotionSimulation.Advance() · Drilling.Common/Motion/CMotionManager.cs:1315 |
| 1231 | _axes.Select(pair => new ST_MANUAL_STAGE_SIMULATION_AXIS(pair.Key, pair.Value.Position, pair.Value.Speed) { IsMoving = pair.Value.Target.HasValue &#124;&#124; pair.Value.Speed != 0 }).ToArray | resolved | Drilling.Common.Motion.ST_MANUAL_STAGE_SIMULATION_AXIS[] System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MANUAL_STAGE_SIMULATION_AXIS>.ToArray<Drilling.Common.Motion.ST_MANUAL_STAGE_SIMULATION_AXIS>() |
| 1231 | _axes.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MANUAL_STAGE_SIMULATION_AXIS> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, Drilling.Common.Motion.CManualStageMotionSimulation.AxisState>>.Select<System.Collections.Generic.KeyValuePair<Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, Drilling.Common.Motion.CManualStageMotionSimulation.AxisState>, Drilling.Common.Motion.ST_MANUAL_STAGE_SIMULATION_AXIS>(System.Func<System.Collections.Generic.KeyValuePair<Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, Drilling.Common.Motion.CManualStageMotionSimulation.AxisState>, Drilling.Common.Motion.ST_MANUAL_STAGE_SIMULATION_AXIS>) |
| 1231 | new ST_MANUAL_STAGE_SIMULATION_AXIS | resolved | Drilling.Common.Motion.ST_MANUAL_STAGE_SIMULATION_AXIS.ST_MANUAL_STAGE_SIMULATION_AXIS(Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, double, double) · Drilling.Common/Motion/CMotionManager.cs:1188 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1228 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_sync) |
| 1230 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Advance() |
| 1231 | assignment | 값을 대상에 대입합니다: IsMoving = pair.Value.Target.HasValue &#124;&#124; pair.Value.Speed != 0 |
| 1231 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axes.Select(pair => new ST_MANUAL_STAGE_SIMULATION_AXIS(pair.Key, pair.Value.Position, pair.Value.Speed) { IsMoving = pair.Value.Target.HasValue &#124;&#124; pair.Value.Speed != 0 }).ToArray() |
| 1231 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axes.Select(pair => new ST_MANUAL_STAGE_SIMULATION_AXIS(pair.Key, pair.Value.Position, pair.Value.Speed) { IsMoving = pair.Value.Target.HasValue &#124;&#124; pair.Value.Speed != 0 }) |
| 1231 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_STAGE_SIMULATION_AXIS(pair.Key, pair.Value.Position, pair.Value.Speed) { IsMoving = pair.Value.Target.HasValue &#124;&#124; pair.Value.Speed != 0 } |
| 1231 | return | 호출자에게 값 또는 제어를 반환합니다: return _axes.Select(pair => new ST_MANUAL_STAGE_SIMULATION_AXIS(pair.Key, pair.Value.Position, pair.Value.Speed) { IsMoving = pair.Value.Target.HasValue &#124;&#124; pair.Value.Speed != 0 }).ToArray(); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetSnapshot"]
 N0["L1228 lock"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Move` · L1235–1235

[Drilling.Common/Motion/CMotionManager.cs:1235–1235](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1235-L1235)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CManualStageMotionSimulation.Move(Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, double, bool, double) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:52209:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS | None | False /  |
| value | double | None | False /  |
| relative | bool | None | False /  |
| speed | double | None | True / 5 |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:226–226](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L226-L226) | _simulation.Move | False |
| [Drilling.UI/Menu/Menus/CMenuManual.cs:7455–7455](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuManual.cs#L7455-L7455) | _simulation!().Move | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1235 | MoveCore | resolved | void Drilling.Common.Motion.CManualStageMotionSimulation.MoveCore(Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, double, bool, double, Drilling.Common.Motion.CManualStageMotionSimulation.MotionLease?, double?) · Drilling.Common/Motion/CMotionManager.cs:1236 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MoveCore(axis, value, relative, speed, null) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `MoveCore` · L1236–1258

[Drilling.Common/Motion/CMotionManager.cs:1236–1258](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1236-L1258)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CManualStageMotionSimulation.MoveCore(Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, double, bool, double, Drilling.Common.Motion.CManualStageMotionSimulation.MotionLease?, double?) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:52209:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS | None | False /  |
| value | double | None | False /  |
| relative | bool | None | False /  |
| speed | double | None | False /  |
| owner | Drilling.Common.Motion.CManualStageMotionSimulation.MotionLease? | None | False /  |
| acceleration | double? | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:1235–1235](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1235-L1235) | MoveCore | False |
| [Drilling.Common/Motion/CMotionManager.cs:1372–1372](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1372-L1372) | _owner.MoveCore | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1238 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1239 | new ArgumentException | resolved | System.ArgumentException.ArgumentException(string?) |
| 1240 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1241 | new ArgumentException | resolved | System.ArgumentException.ArgumentException(string?) |
| 1244 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1245 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1246 | Advance | resolved | void Drilling.Common.Motion.CManualStageMotionSimulation.Advance() · Drilling.Common/Motion/CMotionManager.cs:1315 |
| 1249 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1250 | new ArgumentException | resolved | System.ArgumentException.ArgumentException(string?) |
| 1251 | new CTrapezoidalMotion | resolved | Drilling.Common.Motion.CTrapezoidalMotion.CTrapezoidalMotion(double, double, double, double?) · Drilling.Common/Motion/CMotionManager.cs:1770 |
| 1251 | Math.Abs | resolved | double System.Math.Abs(double) |
| 1253 | Math.Sign | resolved | int System.Math.Sign(double) |
| 1255 | _clock | resolved · 동적 구현 선택 가능 | double System.Func<double>.Invoke() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(value) |
| 1238 | if | 조건에 따라 분기합니다: if (!double.IsFinite(value)) |
| 1239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentException("이동값은 유한한 숫자로 입력해 주세요.") |
| 1239 | throw | 예외를 발생/전달합니다: throw new ArgumentException("이동값은 유한한 숫자로 입력해 주세요."); |
| 1240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(speed) |
| 1240 | if | 조건에 따라 분기합니다: if (!double.IsFinite(speed) &#124;&#124; speed <= 0) |
| 1241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentException("이동 속도는 0보다 큰 유한한 숫자로 입력해 주세요.") |
| 1241 | throw | 예외를 발생/전달합니다: throw new ArgumentException("이동 속도는 0보다 큰 유한한 숫자로 입력해 주세요."); |
| 1242 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_sync) |
| 1244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_lease, owner) |
| 1244 | if | 조건에 따라 분기합니다: if (!ReferenceEquals(_lease, owner)) |
| 1245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("MOF 실행 중에는 Stage 이동값을 변경할 수 없습니다.") |
| 1245 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("MOF 실행 중에는 Stage 이동값을 변경할 수 없습니다."); |
| 1246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Advance() |
| 1247 | local-declaration | 지역 변수를 선언합니다: var state = _axes[axis]; |
| 1247 | variable-initializer | 변수의 초기값을 지정합니다: state = _axes[axis] |
| 1248 | conditional-expression | 조건에 따라 결과식을 선택합니다: relative ? state.Position + value : value |
| 1248 | local-declaration | 지역 변수를 선언합니다: var target = relative ? state.Position + value : value; |
| 1248 | variable-initializer | 변수의 초기값을 지정합니다: target = relative ? state.Position + value : value |
| 1249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(target) |
| 1249 | if | 조건에 따라 분기합니다: if (!double.IsFinite(target)) |
| 1250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentException("계산된 목표 위치가 범위를 벗어났습니다.") |
| 1250 | throw | 예외를 발생/전달합니다: throw new ArgumentException("계산된 목표 위치가 범위를 벗어났습니다."); |
| 1251 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CTrapezoidalMotion(Math.Abs(target - state.Position), speed, acceleration.Value) |
| 1251 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(target - state.Position) |
| 1251 | conditional-expression | 조건에 따라 결과식을 선택합니다: acceleration.HasValue ? new CTrapezoidalMotion(Math.Abs(target - state.Position), speed, acceleration.Value) : null |
| 1251 | local-declaration | 지역 변수를 선언합니다: var profile = acceleration.HasValue ? new CTrapezoidalMotion(Math.Abs(target - state.Position), speed, acceleration.Value) : null; |
| 1251 | variable-initializer | 변수의 초기값을 지정합니다: profile = acceleration.HasValue ? new CTrapezoidalMotion(Math.Abs(target - state.Position), speed, acceleration.Value) : null |
| 1252 | assignment | 값을 대상에 대입합니다: state.Target = target == state.Position ? null : target |
| 1252 | conditional-expression | 조건에 따라 결과식을 선택합니다: target == state.Position ? null : target |
| 1253 | assignment | 값을 대상에 대입합니다: state.Speed = Math.Sign(target - state.Position) * speed |
| 1253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sign(target - state.Position) |
| 1254 | assignment | 값을 대상에 대입합니다: state.Profile = state.Target.HasValue ? profile : null |
| 1254 | conditional-expression | 조건에 따라 결과식을 선택합니다: state.Target.HasValue ? profile : null |
| 1255 | assignment | 값을 대상에 대입합니다: state.ProfileStart = _clock() |
| 1255 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _clock() |
| 1256 | assignment | 값을 대상에 대입합니다: state.ProfileOrigin = state.Position |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["MoveCore"]
 N0["L1238 if"]
 M -->|포함| N0
 N1["L1240 if"]
 M -->|포함| N1
 N2["L1242 lock"]
 M -->|포함| N2
 N3["L1244 if"]
 N2 -->|포함| N3
 N4["L1249 if"]
 N2 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `StartJog` · L1260–1278

[Drilling.Common/Motion/CMotionManager.cs:1260–1278](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1260-L1278)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CManualStageMotionSimulation.StartJog(Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, int) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:52209:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS | None | False /  |
| direction | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:246–246](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L246-L246) | _simulation.StartJog | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1263 | new ArgumentException | resolved | System.ArgumentException.ArgumentException(string?) |
| 1267 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1268 | Advance | resolved | void Drilling.Common.Motion.CManualStageMotionSimulation.Advance() · Drilling.Common/Motion/CMotionManager.cs:1315 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1262 | if | 조건에 따라 분기합니다: if (direction is not (-1 or 1)) |
| 1263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentException("JOG 방향을 확인해 주세요.") |
| 1263 | throw | 예외를 발생/전달합니다: throw new ArgumentException("JOG 방향을 확인해 주세요."); |
| 1264 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_sync) |
| 1266 | if | 조건에 따라 분기합니다: if (_lease is not null) |
| 1267 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("MOF 실행 중에는 JOG를 사용할 수 없습니다.") |
| 1267 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("MOF 실행 중에는 JOG를 사용할 수 없습니다."); |
| 1268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Advance() |
| 1269 | foreach | 컬렉션 요소를 순회합니다: foreach (var state in _axes.Values) |
| 1271 | assignment | 값을 대상에 대입합니다: state.Speed = 0 |
| 1272 | assignment | 값을 대상에 대입합니다: state.Target = null |
| 1273 | assignment | 값을 대상에 대입합니다: state.Profile = null |
| 1276 | assignment | 값을 대상에 대입합니다: _axes[axis].Speed = direction * MoveSpeed |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["StartJog"]
 N0["L1262 if"]
 M -->|포함| N0
 N1["L1264 lock"]
 M -->|포함| N1
 N2["L1266 if"]
 N1 -->|포함| N2
 N3["L1269 foreach"]
 N1 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Stop` · L1280–1292

[Drilling.Common/Motion/CMotionManager.cs:1280–1292](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1280-L1292)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CManualStageMotionSimulation.Stop() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:52209:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:254–254](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L254-L254) | _simulation.Stop | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1284 | Advance | resolved | void Drilling.Common.Motion.CManualStageMotionSimulation.Advance() · Drilling.Common/Motion/CMotionManager.cs:1315 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1282 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_sync) |
| 1284 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Advance() |
| 1285 | foreach | 컬렉션 요소를 순회합니다: foreach (var state in _axes.Values) |
| 1287 | assignment | 값을 대상에 대입합니다: state.Speed = 0 |
| 1288 | assignment | 값을 대상에 대입합니다: state.Target = null |
| 1289 | assignment | 값을 대상에 대입합니다: state.Profile = null |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Stop"]
 N0["L1282 lock"]
 M -->|포함| N0
 N1["L1285 foreach"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `StopJog` · L1294–1302

[Drilling.Common/Motion/CMotionManager.cs:1294–1302](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1294-L1302)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CManualStageMotionSimulation.StopJog() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:52209:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:151–151](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L151-L151) | _simulation.StopJog | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1298 | Advance | resolved | void Drilling.Common.Motion.CManualStageMotionSimulation.Advance() · Drilling.Common/Motion/CMotionManager.cs:1315 |
| 1299 | _axes.Values.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CManualStageMotionSimulation.AxisState> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CManualStageMotionSimulation.AxisState>.Where<Drilling.Common.Motion.CManualStageMotionSimulation.AxisState>(System.Func<Drilling.Common.Motion.CManualStageMotionSimulation.AxisState, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1296 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_sync) |
| 1298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Advance() |
| 1299 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axes.Values.Where(state => state.Target is null) |
| 1299 | foreach | 컬렉션 요소를 순회합니다: foreach (var state in _axes.Values.Where(state => state.Target is null)) |
| 1300 | assignment | 값을 대상에 대입합니다: state.Speed = 0 |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["StopJog"]
 N0["L1296 lock"]
 M -->|포함| N0
 N1["L1299 foreach"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Stop` · L1304–1313

[Drilling.Common/Motion/CMotionManager.cs:1304–1313](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1304-L1313)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CManualStageMotionSimulation.Stop(Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:52209:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Station/CStageReviewSequences.cs:497–497](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Station/CStageReviewSequences.cs#L497-L497) | .Stop | False |
| [Drilling.Common/Station/CStageReviewSequences.cs:499–499](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Station/CStageReviewSequences.cs#L499-L499) | .Stop | False |
| [Drilling.UI/Menu/Menus/CMenuManual.cs:7480–7480](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuManual.cs#L7480-L7480) | _simulation!().Stop | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1308 | Advance | resolved | void Drilling.Common.Motion.CManualStageMotionSimulation.Advance() · Drilling.Common/Motion/CMotionManager.cs:1315 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1306 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_sync) |
| 1308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Advance() |
| 1309 | assignment | 값을 대상에 대입합니다: _axes[axis].Speed = 0 |
| 1310 | assignment | 값을 대상에 대입합니다: _axes[axis].Target = null |
| 1311 | assignment | 값을 대상에 대입합니다: _axes[axis].Profile = null |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Stop"]
 N0["L1306 lock"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Advance` · L1315–1356

[Drilling.Common/Motion/CMotionManager.cs:1315–1356](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1315-L1356)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CManualStageMotionSimulation.Advance() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:52209:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:1219–1219](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1219-L1219) | Advance | False |
| [Drilling.Common/Motion/CMotionManager.cs:1230–1230](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1230-L1230) | Advance | False |
| [Drilling.Common/Motion/CMotionManager.cs:1246–1246](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1246-L1246) | Advance | False |
| [Drilling.Common/Motion/CMotionManager.cs:1268–1268](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1268-L1268) | Advance | False |
| [Drilling.Common/Motion/CMotionManager.cs:1284–1284](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1284-L1284) | Advance | False |
| [Drilling.Common/Motion/CMotionManager.cs:1298–1298](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1298-L1298) | Advance | False |
| [Drilling.Common/Motion/CMotionManager.cs:1308–1308](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1308-L1308) | Advance | False |
| [Drilling.Common/Motion/CMotionManager.cs:1382–1382](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1382-L1382) | _owner.Advance | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1317 | _clock | resolved · 동적 구현 선택 가능 | double System.Func<double>.Invoke() |
| 1318 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1324 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1325 | profile.At | resolved | (double Position, double Speed) Drilling.Common.Motion.CTrapezoidalMotion.At(double) · Drilling.Common/Motion/CMotionManager.cs:1810 |
| 1326 | Math.Sign | resolved | int System.Math.Sign(double) |
| 1348 | double.IsFinite | resolved | bool double.IsFinite(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1317 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _clock() |
| 1317 | local-declaration | 지역 변수를 선언합니다: var now = _clock(); |
| 1317 | variable-initializer | 변수의 초기값을 지정합니다: now = _clock() |
| 1318 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, now - _updatedAt.Value) |
| 1318 | conditional-expression | 조건에 따라 결과식을 선택합니다: _updatedAt.HasValue ? Math.Max(0, now - _updatedAt.Value) : 0 |
| 1318 | local-declaration | 지역 변수를 선언합니다: var seconds = _updatedAt.HasValue ? Math.Max(0, now - _updatedAt.Value) : 0; |
| 1318 | variable-initializer | 변수의 초기값을 지정합니다: seconds = _updatedAt.HasValue ? Math.Max(0, now - _updatedAt.Value) : 0 |
| 1319 | assignment | 값을 대상에 대입합니다: _updatedAt = now |
| 1320 | foreach | 컬렉션 요소를 순회합니다: foreach (var state in _axes.Values) |
| 1322 | if | 조건에 따라 분기합니다: if (state.Profile is { } profile && state.Target is { } profileTarget) |
| 1324 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, now - state.ProfileStart) |
| 1324 | local-declaration | 지역 변수를 선언합니다: var elapsed = Math.Max(0, now - state.ProfileStart); |
| 1324 | variable-initializer | 변수의 초기값을 지정합니다: elapsed = Math.Max(0, now - state.ProfileStart) |
| 1325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: profile.At(elapsed) |
| 1325 | local-declaration | 지역 변수를 선언합니다: var sample = profile.At(elapsed); |
| 1325 | variable-initializer | 변수의 초기값을 지정합니다: sample = profile.At(elapsed) |
| 1326 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sign(profileTarget - state.ProfileOrigin) |
| 1326 | local-declaration | 지역 변수를 선언합니다: var direction = Math.Sign(profileTarget - state.ProfileOrigin); |
| 1326 | variable-initializer | 변수의 초기값을 지정합니다: direction = Math.Sign(profileTarget - state.ProfileOrigin) |
| 1327 | assignment | 값을 대상에 대입합니다: state.Position = state.ProfileOrigin + direction * sample.Position |
| 1328 | assignment | 값을 대상에 대입합니다: state.Speed = direction * sample.Speed |
| 1329 | if | 조건에 따라 분기합니다: if (elapsed >= profile.Duration) |
| 1331 | assignment | 값을 대상에 대입합니다: state.Position = profileTarget |
| 1332 | assignment | 값을 대상에 대입합니다: state.Target = null |
| 1333 | assignment | 값을 대상에 대입합니다: state.Profile = null |
| 1336 | continue | 다음 반복으로 진행합니다: continue; |
| 1339 | if | 조건에 따라 분기합니다: if (state.Speed == 0) |
| 1340 | continue | 다음 반복으로 진행합니다: continue; |
| 1341 | local-declaration | 지역 변수를 선언합니다: var next = state.Position + state.Speed * seconds; |
| 1341 | variable-initializer | 변수의 초기값을 지정합니다: next = state.Position + state.Speed * seconds |
| 1342 | conditional-expression | 조건에 따라 결과식을 선택합니다: state.Speed > 0 ? next >= target : next <= target |
| 1342 | if | 조건에 따라 분기합니다: if (state.Target is { } target && (state.Speed > 0 ? next >= target : next <= target)) |
| 1344 | assignment | 값을 대상에 대입합니다: state.Position = target |
| 1345 | assignment | 값을 대상에 대입합니다: state.Speed = 0 |
| 1346 | assignment | 값을 대상에 대입합니다: state.Target = null |
| 1348 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(next) |
| 1348 | else | 앞 조건이 거짓인 경로입니다: else |
| 1348 | if | 조건에 따라 분기합니다: if (double.IsFinite(next)) |
| 1349 | assignment | 값을 대상에 대입합니다: state.Position = next |
| 1350 | else | 앞 조건이 거짓인 경로입니다: else |
| 1352 | assignment | 값을 대상에 대입합니다: state.Speed = 0 |
| 1353 | assignment | 값을 대상에 대입합니다: state.Target = null |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Advance"]
 N0["L1320 foreach"]
 M -->|포함| N0
 N1["L1322 if"]
 N0 -->|포함| N1
 N2["L1329 if"]
 N1 -->|포함| N2
 N3["L1339 if"]
 N0 -->|포함| N3
 N4["L1342 if"]
 N0 -->|포함| N4
 N5["L1348 else"]
 N4 -->|포함| N5
 N6["L1348 if"]
 N4 -->|포함| N6
 N7["L1350 else"]
 N5 -->|포함| N7
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Position` · L1360–1360

[Drilling.Common/Motion/CMotionManager.cs:1360–1360](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1360-L1360)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CManualStageMotionSimulation.AxisState.Position |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:58760:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Speed` · L1361–1361

[Drilling.Common/Motion/CMotionManager.cs:1361–1361](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1361-L1361)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CManualStageMotionSimulation.AxisState.Speed |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:58760:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Target` · L1362–1362

[Drilling.Common/Motion/CMotionManager.cs:1362–1362](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1362-L1362)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.Common.Motion.CManualStageMotionSimulation.AxisState.Target |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:58760:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Profile` · L1363–1363

[Drilling.Common/Motion/CMotionManager.cs:1363–1363](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1363-L1363)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.CTrapezoidalMotion? Drilling.Common.Motion.CManualStageMotionSimulation.AxisState.Profile |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.Common.Motion.CTrapezoidalMotion? |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:58760:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `ProfileStart` · L1364–1364

[Drilling.Common/Motion/CMotionManager.cs:1364–1364](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1364-L1364)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CManualStageMotionSimulation.AxisState.ProfileStart |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:58760:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `ProfileOrigin` · L1365–1365

[Drilling.Common/Motion/CMotionManager.cs:1365–1365](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1365-L1365)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CManualStageMotionSimulation.AxisState.ProfileOrigin |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:58760:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_owner` · L1370–1370

[Drilling.Common/Motion/CMotionManager.cs:1370–1370](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1370-L1370)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.CManualStageMotionSimulation Drilling.Common.Motion.CManualStageMotionSimulation.MotionLease._owner |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | Drilling.Common.Motion.CManualStageMotionSimulation |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:59063:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L1371–1371

[Drilling.Common/Motion/CMotionManager.cs:1371–1371](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1371-L1371)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.CManualStageMotionSimulation.MotionLease.MotionLease(Drilling.Common.Motion.CManualStageMotionSimulation) |
| 접근/수식자 | Internal / internal |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:59063:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| owner | Drilling.Common.Motion.CManualStageMotionSimulation | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:1222–1222](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1222-L1222) | new MotionLease | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1371 | assignment | 값을 대상에 대입합니다: _owner = owner |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Move` · L1372–1372

[Drilling.Common/Motion/CMotionManager.cs:1372–1372](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1372-L1372)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CManualStageMotionSimulation.MotionLease.Move(Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, double, double, double?) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:59063:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS | None | False /  |
| value | double | None | False /  |
| speed | double | None | False /  |
| acceleration | double? | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Station/CStageReviewSequences.cs:592–592](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Station/CStageReviewSequences.cs#L592-L592) | _lease!.Move | False |
| [Drilling.Common/Station/CStageReviewSequences.cs:594–594](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Station/CStageReviewSequences.cs#L594-L594) | _lease!.Move | False |
| [Drilling.Common/Station/CStageReviewSequences.cs:860–860](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Station/CStageReviewSequences.cs#L860-L860) | _lease!.Move | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1372 | _owner.MoveCore | resolved | void Drilling.Common.Motion.CManualStageMotionSimulation.MoveCore(Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, double, bool, double, Drilling.Common.Motion.CManualStageMotionSimulation.MotionLease?, double?) · Drilling.Common/Motion/CMotionManager.cs:1236 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1372 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _owner.MoveCore(axis, value, false, speed, this, acceleration) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetReportedPosition` · L1374–1389

[Drilling.Common/Motion/CMotionManager.cs:1374–1389](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1374-L1389)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CManualStageMotionSimulation.MotionLease.SetReportedPosition(Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, double) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:59063:ClassDeclaration |

원본 XML 주석:

````xml
/// <summary>Simulator-only authoritative Stage arrival, e.g. the next glass's DoReady arrival. No device command.</summary>
````

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS | None | False /  |
| position | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Station/CStageReviewSequences.cs:842–842](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Station/CStageReviewSequences.cs#L842-L842) | _lease!.SetReportedPosition | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1376 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1377 | new ArgumentOutOfRangeException | resolved | System.ArgumentOutOfRangeException.ArgumentOutOfRangeException(string?) |
| 1377 | nameof | unresolved | None |
| 1380 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1381 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1382 | _owner.Advance | resolved | void Drilling.Common.Motion.CManualStageMotionSimulation.Advance() · Drilling.Common/Motion/CMotionManager.cs:1315 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1376 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(position) |
| 1376 | if | 조건에 따라 분기합니다: if (!double.IsFinite(position)) |
| 1377 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentOutOfRangeException(nameof(position)) |
| 1377 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(position) |
| 1377 | throw | 예외를 발생/전달합니다: throw new ArgumentOutOfRangeException(nameof(position)); |
| 1378 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_owner._sync) |
| 1380 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_owner._lease, this) |
| 1380 | if | 조건에 따라 분기합니다: if (!ReferenceEquals(_owner._lease, this)) |
| 1381 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Stage 소유권이 없습니다.") |
| 1381 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Stage 소유권이 없습니다."); |
| 1382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _owner.Advance() |
| 1383 | local-declaration | 지역 변수를 선언합니다: var state = _owner._axes[axis]; |
| 1383 | variable-initializer | 변수의 초기값을 지정합니다: state = _owner._axes[axis] |
| 1384 | assignment | 값을 대상에 대입합니다: state.Position = position |
| 1385 | assignment | 값을 대상에 대입합니다: state.Target = null |
| 1386 | assignment | 값을 대상에 대입합니다: state.Speed = 0 |
| 1387 | assignment | 값을 대상에 대입합니다: state.Profile = null |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetReportedPosition"]
 N0["L1376 if"]
 M -->|포함| N0
 N1["L1378 lock"]
 M -->|포함| N1
 N2["L1380 if"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Dispose` · L1391–1396

[Drilling.Common/Motion/CMotionManager.cs:1391–1396](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1391-L1396)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CManualStageMotionSimulation.MotionLease.Dispose() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:59063:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Station/CStageReviewSequences.cs:507–507](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Station/CStageReviewSequences.cs#L507-L507) | .Dispose | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1394 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1393 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_owner._sync) |
| 1394 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_owner._lease, this) |
| 1394 | if | 조건에 따라 분기합니다: if (ReferenceEquals(_owner._lease, this)) |
| 1395 | assignment | 값을 대상에 대입합니다: _owner._lease = null |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Dispose"]
 N0["L1393 lock"]
 M -->|포함| N0
 N1["L1394 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ControllerNames` · L1403–1403

[Drilling.Common/Motion/CMotionManager.cs:1403–1403](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1403-L1403)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Motion.CMotionControllerTypeAttribute.ControllerNames |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:60564:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1403 | controllerNames.Where(name => !string.IsNullOrWhiteSpace(name)).Select(NormalizeControllerName).Distinct(StringComparer.OrdinalIgnoreCase).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1403 | controllerNames.Where(name => !string.IsNullOrWhiteSpace(name)).Select(NormalizeControllerName).Distinct | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Distinct<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1403 | controllerNames.Where(name => !string.IsNullOrWhiteSpace(name)).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Select<string, string>(System.Func<string, string>) |
| 1403 | controllerNames.Where | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Where<string>(System.Func<string, bool>) |
| 1403 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controllerNames.Where(name => !string.IsNullOrWhiteSpace(name)).Select(NormalizeControllerName).Distinct(StringComparer.OrdinalIgnoreCase).ToArray() |
| 1403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controllerNames.Where(name => !string.IsNullOrWhiteSpace(name)).Select(NormalizeControllerName).Distinct(StringComparer.OrdinalIgnoreCase) |
| 1403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controllerNames.Where(name => !string.IsNullOrWhiteSpace(name)).Select(NormalizeControllerName) |
| 1403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controllerNames.Where(name => !string.IsNullOrWhiteSpace(name)) |
| 1403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(name) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ControllerNames` · L1403–1403

[Drilling.Common/Motion/CMotionManager.cs:1403–1403](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1403-L1403)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Motion.CMotionControllerTypeAttribute.ControllerNames.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:60564:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NormalizeControllerName` · L1405–1408

[Drilling.Common/Motion/CMotionManager.cs:1405–1408](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1405-L1408)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionControllerTypeAttribute.NormalizeControllerName(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:60564:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1407 | value.Trim().ToUpperInvariant().Replace | resolved | string string.Replace(string, string?, System.StringComparison) |
| 1407 | value.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 1407 | value.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1407 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim().ToUpperInvariant().Replace(" ", "", StringComparison.OrdinalIgnoreCase) |
| 1407 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim().ToUpperInvariant() |
| 1407 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim() |
| 1407 | return | 호출자에게 값 또는 제어를 반환합니다: return value.Trim().ToUpperInvariant().Replace(" ", "", StringComparison.OrdinalIgnoreCase); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_interfaceManager` · L1413–1413

[Drilling.Common/Motion/CMotionManager.cs:1413–1413](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1413-L1413)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.CInterfaceManager? Drilling.Common.Motion.CMotionController._interfaceManager |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | Drilling.Common.Interface.CInterfaceManager? |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61166:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1413 | variable-initializer | 변수의 초기값을 지정합니다: _interfaceManager = interfaceManager |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Controller` · L1414–1414

[Drilling.Common/Motion/CMotionManager.cs:1414–1414](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1414-L1414)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionController.Controller |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61166:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1414 | controller.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 1414 | controller.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Trim().ToUpperInvariant() |
| 1414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Trim() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Controller` · L1414–1414

[Drilling.Common/Motion/CMotionManager.cs:1414–1414](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1414-L1414)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionController.Controller.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61166:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `DeviceNo` · L1415–1415

[Drilling.Common/Motion/CMotionManager.cs:1415–1415](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1415-L1415)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Motion.CMotionController.DeviceNo |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61166:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_DeviceNo` · L1415–1415

[Drilling.Common/Motion/CMotionManager.cs:1415–1415](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1415-L1415)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Motion.CMotionController.DeviceNo.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61166:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `PrimaryModule` · L1417–1423

[Drilling.Common/Motion/CMotionManager.cs:1417–1423](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1417-L1423)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_EQP_MODULE Drilling.Common.Motion.CMotionController.PrimaryModule |
| 접근/수식자 | Protected / protected, virtual |
| 반환/값 타입 | Drilling.Common.Interface.EN_EQP_MODULE |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61166:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_PrimaryModule` · L1419–1422

[Drilling.Common/Motion/CMotionManager.cs:1419–1422](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1419-L1422)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_EQP_MODULE Drilling.Common.Motion.CMotionController.PrimaryModule.get |
| 접근/수식자 | Protected / get |
| 반환/값 타입 | Drilling.Common.Interface.EN_EQP_MODULE |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61166:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1421 | return | 호출자에게 값 또는 제어를 반환합니다: return EN_EQP_MODULE.Motion; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CommandPrefix` · L1425–1425

[Drilling.Common/Motion/CMotionManager.cs:1425–1425](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1425-L1425)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionController.CommandPrefix |
| 접근/수식자 | Protected / protected, abstract |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61166:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CommandPrefix` · L1425–1425

[Drilling.Common/Motion/CMotionManager.cs:1425–1425](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1425-L1425)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionController.CommandPrefix.get |
| 접근/수식자 | Protected / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61166:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsSimulation` · L1427–1431

[Drilling.Common/Motion/CMotionManager.cs:1427–1431](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1427-L1431)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CMotionController.IsSimulation() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61166:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:79–79](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L79-L79) | controller.IsSimulation | False |
| [Drilling.Common/Motion/CMotionManager.cs:117–117](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L117-L117) | controller.IsSimulation | False |
| [Drilling.Common/Motion/CMotionManager.cs:158–158](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L158-L158) | controller.IsSimulation | False |
| [Drilling.Common/Motion/CMotionManager.cs:305–305](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L305-L305) | .IsSimulation | False |
| [Drilling.Common/Motion/CMotionManager.cs:390–390](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L390-L390) | controller.IsSimulation | False |
| [Drilling.Common/Motion/CMotionManager.cs:419–419](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L419-L419) | controller.IsSimulation | False |
| [Drilling.Common/Motion/CMotionManager.cs:541–541](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L541-L541) | controller.IsSimulation | False |
| [Drilling.Common/Motion/CMotionManager.cs:571–571](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L571-L571) | controller.IsSimulation | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1429 | GetInterfaceData | resolved | Drilling.Common.Interface.ST_INTERFACE_DATA? Drilling.Common.Motion.CMotionController.GetInterfaceData() · Drilling.Common/Motion/CMotionManager.cs:1645 |
| 1430 | .IsSimul | resolved | bool Drilling.Common.Interface.CInterfaceManager.IsSimul(Drilling.Common.Interface.EN_EQP_MODULE, int) · Drilling.Common/Interface/CInterfaceManager.cs:398 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1429 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetInterfaceData() |
| 1429 | local-declaration | 지역 변수를 선언합니다: var interfaceData = GetInterfaceData(); |
| 1429 | variable-initializer | 변수의 초기값을 지정합니다: interfaceData = GetInterfaceData() |
| 1430 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .IsSimul(interfaceData.Device, interfaceData.Number) |
| 1430 | return | 호출자에게 값 또는 제어를 반환합니다: return interfaceData is null &#124;&#124; _interfaceManager?.IsSimul(interfaceData.Device, interfaceData.Number) != false; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsStatusConnected` · L1433–1433

[Drilling.Common/Motion/CMotionManager.cs:1433–1433](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1433-L1433)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CMotionController.IsStatusConnected() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61166:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:185–185](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L185-L185) | controller.IsStatusConnected | False |
| [Drilling.Common/Motion/CMotionManager.cs:591–591](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L591-L591) | controller.IsStatusConnected | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1433 | GetInterfaceData | resolved | Drilling.Common.Interface.ST_INTERFACE_DATA? Drilling.Common.Motion.CMotionController.GetInterfaceData() · Drilling.Common/Motion/CMotionManager.cs:1645 |
| 1433 | .IsConnect | resolved | bool Drilling.Common.Interface.CInterfaceManager.IsConnect(Drilling.Common.Interface.EN_EQP_MODULE, int) · Drilling.Common/Interface/CInterfaceManager.cs:393 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1433 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetInterfaceData() |
| 1433 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .IsConnect(data.Device, data.Number) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Initialize` · L1435–1448

[Drilling.Common/Motion/CMotionManager.cs:1435–1448](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1435-L1448)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionController.Initialize(System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA>, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, virtual, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61166:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axes | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA> | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:122–122](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L122-L122) | controller.Initialize | True |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1437 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 1438 | GetInterfaceData | resolved | Drilling.Common.Interface.ST_INTERFACE_DATA? Drilling.Common.Motion.CMotionController.GetInterfaceData() · Drilling.Common/Motion/CMotionManager.cs:1645 |
| 1444 | _interfaceManager.IsConnect | resolved | bool Drilling.Common.Interface.CInterfaceManager.IsConnect(Drilling.Common.Interface.EN_EQP_MODULE, int) · Drilling.Common/Interface/CInterfaceManager.cs:393 |
| 1446 | _interfaceManager.Connect | resolved | System.Threading.Tasks.Task Drilling.Common.Interface.CInterfaceManager.Connect(Drilling.Common.Interface.EN_EQP_MODULE, int, bool, System.Threading.CancellationToken) · Drilling.Common/Interface/CInterfaceManager.cs:317 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1437 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 1438 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetInterfaceData() |
| 1438 | local-declaration | 지역 변수를 선언합니다: var interfaceData = GetInterfaceData(); |
| 1438 | variable-initializer | 변수의 초기값을 지정합니다: interfaceData = GetInterfaceData() |
| 1439 | if | 조건에 따라 분기합니다: if (_interfaceManager is null &#124;&#124; interfaceData is null) |
| 1441 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1444 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.IsConnect(interfaceData.Device, interfaceData.Number) |
| 1444 | if | 조건에 따라 분기합니다: if (!_interfaceManager.IsConnect(interfaceData.Device, interfaceData.Number)) |
| 1446 | await | 비동기 완료를 기다립니다: await _interfaceManager.Connect(interfaceData.Device, interfaceData.Number, cancellationToken: cancellationToken) |
| 1446 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.Connect(interfaceData.Device, interfaceData.Number, cancellationToken: cancellationToken) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Initialize"]
 N0["L1439 if"]
 M -->|포함| N0
 N1["L1444 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Destroy` · L1450–1463

[Drilling.Common/Motion/CMotionManager.cs:1450–1463](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1450-L1463)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionController.Destroy(System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, virtual, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61166:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:131–131](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L131-L131) | controller.Destroy | True |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1452 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 1453 | GetInterfaceData | resolved | Drilling.Common.Interface.ST_INTERFACE_DATA? Drilling.Common.Motion.CMotionController.GetInterfaceData() · Drilling.Common/Motion/CMotionManager.cs:1645 |
| 1459 | _interfaceManager.IsConnect | resolved | bool Drilling.Common.Interface.CInterfaceManager.IsConnect(Drilling.Common.Interface.EN_EQP_MODULE, int) · Drilling.Common/Interface/CInterfaceManager.cs:393 |
| 1461 | _interfaceManager.Disconnect | resolved | System.Threading.Tasks.Task Drilling.Common.Interface.CInterfaceManager.Disconnect(Drilling.Common.Interface.EN_EQP_MODULE, int, System.Threading.CancellationToken) · Drilling.Common/Interface/CInterfaceManager.cs:331 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1452 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 1453 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetInterfaceData() |
| 1453 | local-declaration | 지역 변수를 선언합니다: var interfaceData = GetInterfaceData(); |
| 1453 | variable-initializer | 변수의 초기값을 지정합니다: interfaceData = GetInterfaceData() |
| 1454 | if | 조건에 따라 분기합니다: if (_interfaceManager is null &#124;&#124; interfaceData is null) |
| 1456 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1459 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.IsConnect(interfaceData.Device, interfaceData.Number) |
| 1459 | if | 조건에 따라 분기합니다: if (_interfaceManager.IsConnect(interfaceData.Device, interfaceData.Number)) |
| 1461 | await | 비동기 완료를 기다립니다: await _interfaceManager.Disconnect(interfaceData.Device, interfaceData.Number, cancellationToken) |
| 1461 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.Disconnect(interfaceData.Device, interfaceData.Number, cancellationToken) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Destroy"]
 N0["L1454 if"]
 M -->|포함| N0
 N1["L1459 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteAxisCommand` · L1465–1468

[Drilling.Common/Motion/CMotionManager.cs:1465–1468](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1465-L1468)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionController.ExecuteAxisCommand(Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.EN_MOTION_COMMAND, double, System.Threading.CancellationToken, double?) |
| 접근/수식자 | Public / public, virtual, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61166:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | Drilling.Common.Motion.ST_MOTOR_DATA | None | False /  |
| command | Drilling.Common.Motion.EN_MOTION_COMMAND | None | False /  |
| parameter | double | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |
| parameter2 | double? | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:392–392](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L392-L392) | controller.ExecuteAxisCommand | True |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1467 | Send | resolved | System.Threading.Tasks.Task<string> Drilling.Common.Motion.CMotionController.Send(string, System.Threading.CancellationToken) · Drilling.Common/Motion/CMotionManager.cs:1540 |
| 1467 | BuildAxisCommand | resolved · 동적 구현 선택 가능 | string Drilling.Common.Motion.CMotionController.BuildAxisCommand(Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.EN_MOTION_COMMAND, double, double?) · Drilling.Common/Motion/CMotionManager.cs:1499 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1467 | await | 비동기 완료를 기다립니다: await Send(BuildAxisCommand(axis, command, parameter, parameter2), cancellationToken) |
| 1467 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(BuildAxisCommand(axis, command, parameter, parameter2), cancellationToken) |
| 1467 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildAxisCommand(axis, command, parameter, parameter2) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetOutput` · L1470–1473

[Drilling.Common/Motion/CMotionManager.cs:1470–1473](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1470-L1473)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionController.SetOutput(string, bool, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, virtual, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61166:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| address | string | None | False /  |
| isOn | bool | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:421–421](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L421-L421) | controller.SetOutput | True |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1472 | Send | resolved | System.Threading.Tasks.Task<string> Drilling.Common.Motion.CMotionController.Send(string, System.Threading.CancellationToken) · Drilling.Common/Motion/CMotionManager.cs:1540 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1472 | await | 비동기 완료를 기다립니다: await Send($"{CommandPrefix}:IO:{address}:{(isOn ? "ON" : "OFF")}", cancellationToken) |
| 1472 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send($"{CommandPrefix}:IO:{address}:{(isOn ? "ON" : "OFF")}", cancellationToken) |
| 1472 | conditional-expression | 조건에 따라 결과식을 선택합니다: isOn ? "ON" : "OFF" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadAxisStatus` · L1475–1476

[Drilling.Common/Motion/CMotionManager.cs:1475–1476](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1475-L1476)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS? Drilling.Common.Motion.CMotionController.ReadAxisStatus(Drilling.Common.Motion.ST_MOTOR_DATA, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, virtual |
| 반환/값 타입 | Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS? |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61166:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | Drilling.Common.Motion.ST_MOTOR_DATA | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:578–578](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L578-L578) | controller.ReadAxisStatus | True |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1476 | ReadAxisStatusAsync(axis, cancellationToken).GetAwaiter().GetResult | resolved | Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS? System.Runtime.CompilerServices.TaskAwaiter<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?>.GetResult() |
| 1476 | ReadAxisStatusAsync(axis, cancellationToken).GetAwaiter | resolved | System.Runtime.CompilerServices.TaskAwaiter<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?> System.Threading.Tasks.Task<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?>.GetAwaiter() |
| 1476 | ReadAxisStatusAsync | resolved | System.Threading.Tasks.Task<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?> Drilling.Common.Motion.CMotionController.ReadAxisStatusAsync(Drilling.Common.Motion.ST_MOTOR_DATA, System.Threading.CancellationToken) · Drilling.Common/Motion/CMotionManager.cs:1478 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1476 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadAxisStatusAsync(axis, cancellationToken).GetAwaiter().GetResult() |
| 1476 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadAxisStatusAsync(axis, cancellationToken).GetAwaiter() |
| 1476 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadAxisStatusAsync(axis, cancellationToken) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadAxisStatusAsync` · L1478–1490

[Drilling.Common/Motion/CMotionManager.cs:1478–1490](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1478-L1490)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?> Drilling.Common.Motion.CMotionController.ReadAxisStatusAsync(Drilling.Common.Motion.ST_MOTOR_DATA, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61166:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | Drilling.Common.Motion.ST_MOTOR_DATA | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:162–162](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L162-L162) | controller.ReadAxisStatusAsync | False |
| [Drilling.Common/Motion/CMotionManager.cs:1476–1476](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1476-L1476) | ReadAxisStatusAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1480 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 1481 | GetInterfaceData | resolved | Drilling.Common.Interface.ST_INTERFACE_DATA? Drilling.Common.Motion.CMotionController.GetInterfaceData() · Drilling.Common/Motion/CMotionManager.cs:1645 |
| 1482 | .IsConnect | resolved | bool Drilling.Common.Interface.CInterfaceManager.IsConnect(Drilling.Common.Interface.EN_EQP_MODULE, int) · Drilling.Common/Interface/CInterfaceManager.cs:393 |
| 1484 | BuildAxisCommand | resolved · 동적 구현 선택 가능 | string Drilling.Common.Motion.CMotionController.BuildAxisCommand(Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.EN_MOTION_COMMAND, double, double?) · Drilling.Common/Motion/CMotionManager.cs:1499 |
| 1485 | _interfaceManager.ExecuteFunction(data.Device, data.Number, command, cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<string> System.Threading.Tasks.Task<string>.ConfigureAwait(bool) |
| 1485 | _interfaceManager.ExecuteFunction | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<string> Drilling.Common.Interface.CInterfaceManager.ExecuteFunction(Drilling.Common.Interface.EN_EQP_MODULE, int, string, System.Threading.CancellationToken) · Drilling.Common/Interface/CInterfaceManager.cs:375 |
| 1486 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 1487 | _interfaceManager.IsConnect | resolved | bool Drilling.Common.Interface.CInterfaceManager.IsConnect(Drilling.Common.Interface.EN_EQP_MODULE, int) · Drilling.Common/Interface/CInterfaceManager.cs:393 |
| 1489 | TryParseAxisStatus | resolved · 동적 구현 선택 가능 | Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS? Drilling.Common.Motion.CMotionController.TryParseAxisStatus(Drilling.Common.Motion.ST_MOTOR_DATA, string) · Drilling.Common/Motion/CMotionManager.cs:1627 |
| 1489 | ValidateResponse | resolved | string Drilling.Common.Motion.CMotionController.ValidateResponse(string, string) · Drilling.Common/Motion/CMotionManager.cs:1596 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1480 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 1481 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetInterfaceData() |
| 1481 | local-declaration | 지역 변수를 선언합니다: var data = GetInterfaceData(); |
| 1481 | variable-initializer | 변수의 초기값을 지정합니다: data = GetInterfaceData() |
| 1482 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .IsConnect(data.Device, data.Number) |
| 1482 | if | 조건에 따라 분기합니다: if (data is null &#124;&#124; _interfaceManager?.IsConnect(data.Device, data.Number) != true) |
| 1483 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 1484 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildAxisCommand(axis, EN_MOTION_COMMAND.Refresh, 0.0) |
| 1484 | local-declaration | 지역 변수를 선언합니다: var command = BuildAxisCommand(axis, EN_MOTION_COMMAND.Refresh, 0.0); |
| 1484 | variable-initializer | 변수의 초기값을 지정합니다: command = BuildAxisCommand(axis, EN_MOTION_COMMAND.Refresh, 0.0) |
| 1485 | await | 비동기 완료를 기다립니다: await _interfaceManager.ExecuteFunction(data.Device, data.Number, command, cancellationToken).ConfigureAwait(false) |
| 1485 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.ExecuteFunction(data.Device, data.Number, command, cancellationToken).ConfigureAwait(false) |
| 1485 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.ExecuteFunction(data.Device, data.Number, command, cancellationToken) |
| 1485 | local-declaration | 지역 변수를 선언합니다: var response = await _interfaceManager.ExecuteFunction(data.Device, data.Number, command, cancellationToken).ConfigureAwait(false); |
| 1485 | variable-initializer | 변수의 초기값을 지정합니다: response = await _interfaceManager.ExecuteFunction(data.Device, data.Number, command, cancellationToken).ConfigureAwait(false) |
| 1486 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 1487 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.IsConnect(data.Device, data.Number) |
| 1487 | if | 조건에 따라 분기합니다: if (!_interfaceManager.IsConnect(data.Device, data.Number)) |
| 1488 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 1489 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryParseAxisStatus(axis, ValidateResponse(command, response)) |
| 1489 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateResponse(command, response) |
| 1489 | return | 호출자에게 값 또는 제어를 반환합니다: return TryParseAxisStatus(axis, ValidateResponse(command, response)); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadAxisStatusAsync"]
 N0["L1482 if"]
 M -->|포함| N0
 N1["L1487 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadIo` · L1492–1497

[Drilling.Common/Motion/CMotionManager.cs:1492–1497](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1492-L1497)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<bool?> Drilling.Common.Motion.CMotionController.ReadIo(string, bool, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, virtual, async |
| 반환/값 타입 | System.Threading.Tasks.Task<bool?> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61166:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| address | string | None | False /  |
| isOutput | bool | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1494 | Send | resolved | System.Threading.Tasks.Task<string> Drilling.Common.Motion.CMotionController.Send(string, System.Threading.CancellationToken) · Drilling.Common/Motion/CMotionManager.cs:1540 |
| 1495 | response.Split | resolved | string[] string.Split(char, System.StringSplitOptions) |
| 1496 | tokens[0].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1496 | tokens[1].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1496 | tokens[2].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1496 | tokens[3].Equals | resolved | bool string.Equals(string?, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1494 | await | 비동기 완료를 기다립니다: await Send($"{CommandPrefix}:IO:{address}:READ", cancellationToken) |
| 1494 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send($"{CommandPrefix}:IO:{address}:READ", cancellationToken) |
| 1494 | local-declaration | 지역 변수를 선언합니다: var response = await Send($"{CommandPrefix}:IO:{address}:READ", cancellationToken); |
| 1494 | variable-initializer | 변수의 초기값을 지정합니다: response = await Send($"{CommandPrefix}:IO:{address}:READ", cancellationToken) |
| 1495 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: response.Split(':', StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries) |
| 1495 | local-declaration | 지역 변수를 선언합니다: var tokens = response.Split(':', StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries); |
| 1495 | variable-initializer | 변수의 초기값을 지정합니다: tokens = response.Split(':', StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries) |
| 1496 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[0].Equals("OK", StringComparison.OrdinalIgnoreCase) |
| 1496 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[1].Equals("IO", StringComparison.OrdinalIgnoreCase) |
| 1496 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[2].Equals(address, StringComparison.OrdinalIgnoreCase) |
| 1496 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[3].Equals("ON", StringComparison.OrdinalIgnoreCase) |
| 1496 | conditional-expression | 조건에 따라 결과식을 선택합니다: tokens.Length >= 4 && tokens[0].Equals("OK", StringComparison.OrdinalIgnoreCase) && tokens[1].Equals("IO", StringComparison.OrdinalIgnoreCase) && tokens[2].Equals(address, StringComparison.OrdinalIgnoreCase) ? tokens[3].Equals("ON |
| 1496 | return | 호출자에게 값 또는 제어를 반환합니다: return tokens.Length >= 4 && tokens[0].Equals("OK", StringComparison.OrdinalIgnoreCase) && tokens[1].Equals("IO", StringComparison.OrdinalIgnoreCase) && tokens[2].Equals(address, StringComparison.OrdinalIgnoreCase) ? tokens[3].Equ |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildAxisCommand` · L1499–1518

[Drilling.Common/Motion/CMotionManager.cs:1499–1518](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1499-L1518)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionController.BuildAxisCommand(Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.EN_MOTION_COMMAND, double, double?) |
| 접근/수식자 | Protected / protected, virtual |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61166:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | Drilling.Common.Motion.ST_MOTOR_DATA | None | False /  |
| command | Drilling.Common.Motion.EN_MOTION_COMMAND | None | False /  |
| parameter | double | None | False /  |
| parameter2 | double? | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:1467–1467](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1467-L1467) | BuildAxisCommand | True |
| [Drilling.Common/Motion/CMotionManager.cs:1484–1484](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1484-L1484) | BuildAxisCommand | True |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1506 | FormatProtocolDouble | resolved | string Drilling.Common.Motion.CMotionController.FormatProtocolDouble(double, string) · Drilling.Common/Motion/CMotionManager.cs:1520 |
| 1507 | FormatProtocolDouble | resolved | string Drilling.Common.Motion.CMotionController.FormatProtocolDouble(double, string) · Drilling.Common/Motion/CMotionManager.cs:1520 |
| 1508 | FormatProtocolDouble | resolved | string Drilling.Common.Motion.CMotionController.FormatProtocolDouble(double, string) · Drilling.Common/Motion/CMotionManager.cs:1520 |
| 1508 | FormatProtocolDouble | resolved | string Drilling.Common.Motion.CMotionController.FormatProtocolDouble(double, string) · Drilling.Common/Motion/CMotionManager.cs:1520 |
| 1508 | RequireSecondaryParameter | resolved | double Drilling.Common.Motion.CMotionController.RequireSecondaryParameter(Drilling.Common.Motion.EN_MOTION_COMMAND, double?) · Drilling.Common/Motion/CMotionManager.cs:1530 |
| 1509 | FormatProtocolDouble | resolved | string Drilling.Common.Motion.CMotionController.FormatProtocolDouble(double, string) · Drilling.Common/Motion/CMotionManager.cs:1520 |
| 1509 | Math.Abs | resolved | double System.Math.Abs(double) |
| 1509 | FormatProtocolDouble | resolved | string Drilling.Common.Motion.CMotionController.FormatProtocolDouble(double, string) · Drilling.Common/Motion/CMotionManager.cs:1520 |
| 1509 | Math.Abs | resolved | double System.Math.Abs(double) |
| 1509 | RequireSecondaryParameter | resolved | double Drilling.Common.Motion.CMotionController.RequireSecondaryParameter(Drilling.Common.Motion.EN_MOTION_COMMAND, double?) · Drilling.Common/Motion/CMotionManager.cs:1530 |
| 1510 | FormatProtocolDouble | resolved | string Drilling.Common.Motion.CMotionController.FormatProtocolDouble(double, string) · Drilling.Common/Motion/CMotionManager.cs:1520 |
| 1510 | Math.Abs | resolved | double System.Math.Abs(double) |
| 1510 | FormatProtocolDouble | resolved | string Drilling.Common.Motion.CMotionController.FormatProtocolDouble(double, string) · Drilling.Common/Motion/CMotionManager.cs:1520 |
| 1510 | Math.Abs | resolved | double System.Math.Abs(double) |
| 1510 | RequireSecondaryParameter | resolved | double Drilling.Common.Motion.CMotionController.RequireSecondaryParameter(Drilling.Common.Motion.EN_MOTION_COMMAND, double?) · Drilling.Common/Motion/CMotionManager.cs:1530 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1501 | local-declaration | 지역 변수를 선언합니다: var commandText = command switch { EN_MOTION_COMMAND.ServoOn => "SERVO_ON", EN_MOTION_COMMAND.ServoOff => "SERVO_OFF", EN_MOTION_COMMAND.Home => "HOME", EN_MOTION_COMMAND.MoveAbs => $"MOVE_ABS:{FormatProtocolDouble(parameter, "F3" |
| 1501 | switch-expression | 값별 결과식을 선택합니다: command switch { EN_MOTION_COMMAND.ServoOn => "SERVO_ON", EN_MOTION_COMMAND.ServoOff => "SERVO_OFF", EN_MOTION_COMMAND.Home => "HOME", EN_MOTION_COMMAND.MoveAbs => $"MOVE_ABS:{FormatProtocolDouble(parameter, "F3")}", EN_MOTION_COM |
| 1501 | variable-initializer | 변수의 초기값을 지정합니다: commandText = command switch { EN_MOTION_COMMAND.ServoOn => "SERVO_ON", EN_MOTION_COMMAND.ServoOff => "SERVO_OFF", EN_MOTION_COMMAND.Home => "HOME", EN_MOTION_COMMAND.MoveAbs => $"MOVE_ABS:{FormatProtocolDouble(parameter, "F3")}", |
| 1506 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatProtocolDouble(parameter, "F3") |
| 1507 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatProtocolDouble(parameter, "F3") |
| 1508 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatProtocolDouble(parameter, "F3") |
| 1508 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatProtocolDouble(RequireSecondaryParameter(command, parameter2), "F3") |
| 1508 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RequireSecondaryParameter(command, parameter2) |
| 1509 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatProtocolDouble(Math.Abs(parameter), "F3") |
| 1509 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(parameter) |
| 1509 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatProtocolDouble(Math.Abs(RequireSecondaryParameter(command, parameter2)), "F3") |
| 1509 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(RequireSecondaryParameter(command, parameter2)) |
| 1509 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RequireSecondaryParameter(command, parameter2) |
| 1510 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatProtocolDouble(-Math.Abs(parameter), "F3") |
| 1510 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(parameter) |
| 1510 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatProtocolDouble(Math.Abs(RequireSecondaryParameter(command, parameter2)), "F3") |
| 1510 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(RequireSecondaryParameter(command, parameter2)) |
| 1510 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RequireSecondaryParameter(command, parameter2) |
| 1517 | return | 호출자에게 값 또는 제어를 반환합니다: return $"{CommandPrefix}:AXIS:{axis.Axis}:{axis.Name}:{commandText}"; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildAxisCommand"]
 N0["L1501 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FormatProtocolDouble` · L1520–1528

[Drilling.Common/Motion/CMotionManager.cs:1520–1528](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1520-L1528)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionController.FormatProtocolDouble(double, string) |
| 접근/수식자 | Protected / protected, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61166:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |
| format | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:1506–1506](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1506-L1506) | FormatProtocolDouble | False |
| [Drilling.Common/Motion/CMotionManager.cs:1507–1507](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1507-L1507) | FormatProtocolDouble | False |
| [Drilling.Common/Motion/CMotionManager.cs:1508–1508](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1508-L1508) | FormatProtocolDouble | False |
| [Drilling.Common/Motion/CMotionManager.cs:1508–1508](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1508-L1508) | FormatProtocolDouble | False |
| [Drilling.Common/Motion/CMotionManager.cs:1509–1509](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1509-L1509) | FormatProtocolDouble | False |
| [Drilling.Common/Motion/CMotionManager.cs:1509–1509](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1509-L1509) | FormatProtocolDouble | False |
| [Drilling.Common/Motion/CMotionManager.cs:1510–1510](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1510-L1510) | FormatProtocolDouble | False |
| [Drilling.Common/Motion/CMotionManager.cs:1510–1510](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1510-L1510) | FormatProtocolDouble | False |
| [Drilling.Common/Motion/XPS/CXpsMotion.cs:29–29](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/XPS/CXpsMotion.cs#L29-L29) | FormatProtocolDouble | False |
| [Drilling.Common/Motion/XPS/CXpsMotion.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/XPS/CXpsMotion.cs#L30-L30) | FormatProtocolDouble | False |
| [Drilling.Common/Motion/XPS/CXpsMotion.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/XPS/CXpsMotion.cs#L31-L31) | FormatProtocolDouble | False |
| [Drilling.Common/Motion/XPS/CXpsMotion.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/XPS/CXpsMotion.cs#L31-L31) | FormatProtocolDouble | False |
| [Drilling.Common/Motion/XPS/CXpsMotion.cs:32–32](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/XPS/CXpsMotion.cs#L32-L32) | FormatProtocolDouble | False |
| [Drilling.Common/Motion/XPS/CXpsMotion.cs:32–32](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/XPS/CXpsMotion.cs#L32-L32) | FormatProtocolDouble | False |
| [Drilling.Common/Motion/XPS/CXpsMotion.cs:33–33](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/XPS/CXpsMotion.cs#L33-L33) | FormatProtocolDouble | False |
| [Drilling.Common/Motion/XPS/CXpsMotion.cs:33–33](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/XPS/CXpsMotion.cs#L33-L33) | FormatProtocolDouble | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1522 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1524 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1527 | value.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1522 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(value) |
| 1522 | if | 조건에 따라 분기합니다: if (!double.IsFinite(value)) |
| 1524 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Motion command parameter must be finite.") |
| 1524 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Motion command parameter must be finite."); |
| 1527 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.ToString(format, CultureInfo.InvariantCulture) |
| 1527 | return | 호출자에게 값 또는 제어를 반환합니다: return value.ToString(format, CultureInfo.InvariantCulture); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FormatProtocolDouble"]
 N0["L1522 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RequireSecondaryParameter` · L1530–1538

[Drilling.Common/Motion/CMotionManager.cs:1530–1538](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1530-L1538)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CMotionController.RequireSecondaryParameter(Drilling.Common.Motion.EN_MOTION_COMMAND, double?) |
| 접근/수식자 | Protected / protected, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61166:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | Drilling.Common.Motion.EN_MOTION_COMMAND | None | False /  |
| parameter | double? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:1508–1508](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1508-L1508) | RequireSecondaryParameter | False |
| [Drilling.Common/Motion/CMotionManager.cs:1509–1509](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1509-L1509) | RequireSecondaryParameter | False |
| [Drilling.Common/Motion/CMotionManager.cs:1510–1510](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1510-L1510) | RequireSecondaryParameter | False |
| [Drilling.Common/Motion/XPS/CXpsMotion.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/XPS/CXpsMotion.cs#L31-L31) | RequireSecondaryParameter | False |
| [Drilling.Common/Motion/XPS/CXpsMotion.cs:32–32](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/XPS/CXpsMotion.cs#L32-L32) | RequireSecondaryParameter | False |
| [Drilling.Common/Motion/XPS/CXpsMotion.cs:33–33](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/XPS/CXpsMotion.cs#L33-L33) | RequireSecondaryParameter | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1534 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1532 | if | 조건에 따라 분기합니다: if (!parameter.HasValue) |
| 1534 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Motion {command} requires an acceleration parameter.") |
| 1534 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Motion {command} requires an acceleration parameter."); |
| 1537 | return | 호출자에게 값 또는 제어를 반환합니다: return parameter.Value; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RequireSecondaryParameter"]
 N0["L1532 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Send` · L1540–1594

[Drilling.Common/Motion/CMotionManager.cs:1540–1594](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1540-L1594)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<string> Drilling.Common.Motion.CMotionController.Send(string, System.Threading.CancellationToken) |
| 접근/수식자 | Protected / protected, async |
| 반환/값 타입 | System.Threading.Tasks.Task<string> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61166:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | string | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:1467–1467](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1467-L1467) | Send | False |
| [Drilling.Common/Motion/CMotionManager.cs:1472–1472](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1472-L1472) | Send | False |
| [Drilling.Common/Motion/CMotionManager.cs:1494–1494](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1494-L1494) | Send | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1542 | IsPriorityXpsStopCommand | resolved | bool Drilling.Common.Motion.CMotionController.IsPriorityXpsStopCommand(string) · Drilling.Common/Motion/CMotionManager.cs:1622 |
| 1545 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 1548 | GetInterfaceData | resolved | Drilling.Common.Interface.ST_INTERFACE_DATA? Drilling.Common.Motion.CMotionController.GetInterfaceData() · Drilling.Common/Motion/CMotionManager.cs:1645 |
| 1551 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1554 | _interfaceManager.IsConnect | resolved | bool Drilling.Common.Interface.CInterfaceManager.IsConnect(Drilling.Common.Interface.EN_EQP_MODULE, int) · Drilling.Common/Interface/CInterfaceManager.cs:393 |
| 1556 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1559 | _interfaceManager.IsConnect | resolved | bool Drilling.Common.Interface.CInterfaceManager.IsConnect(Drilling.Common.Interface.EN_EQP_MODULE, int) · Drilling.Common/Interface/CInterfaceManager.cs:393 |
| 1561 | _interfaceManager.Connect | resolved | System.Threading.Tasks.Task Drilling.Common.Interface.CInterfaceManager.Connect(Drilling.Common.Interface.EN_EQP_MODULE, int, bool, System.Threading.CancellationToken) · Drilling.Common/Interface/CInterfaceManager.cs:317 |
| 1564 | _interfaceManager.IsConnect | resolved | bool Drilling.Common.Interface.CInterfaceManager.IsConnect(Drilling.Common.Interface.EN_EQP_MODULE, int) · Drilling.Common/Interface/CInterfaceManager.cs:393 |
| 1566 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1574 | GetPriorityStopTimeoutMs | resolved | int Drilling.Common.Motion.CMotionController.GetPriorityStopTimeoutMs(Drilling.Common.Interface.ST_INTERFACE_DATA) · Drilling.Common/Motion/CMotionManager.cs:1611 |
| 1575 | new CancellationTokenSource | resolved | System.Threading.CancellationTokenSource.CancellationTokenSource(System.TimeSpan) |
| 1575 | TimeSpan.FromMilliseconds | resolved | System.TimeSpan System.TimeSpan.FromMilliseconds(long) |
| 1582 | _interfaceManager.ExecuteFunction | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<string> Drilling.Common.Interface.CInterfaceManager.ExecuteFunction(Drilling.Common.Interface.EN_EQP_MODULE, int, string, System.Threading.CancellationToken) · Drilling.Common/Interface/CInterfaceManager.cs:375 |
| 1586 | new TimeoutException | resolved | System.TimeoutException.TimeoutException(string?, System.Exception?) |
| 1590 | .Dispose | resolved | void System.Threading.CancellationTokenSource.Dispose() |
| 1593 | ValidateResponse | resolved | string Drilling.Common.Motion.CMotionController.ValidateResponse(string, string) · Drilling.Common/Motion/CMotionManager.cs:1596 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1542 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsPriorityXpsStopCommand(command) |
| 1542 | local-declaration | 지역 변수를 선언합니다: var isPriorityXpsStop = IsPriorityXpsStopCommand(command); |
| 1542 | variable-initializer | 변수의 초기값을 지정합니다: isPriorityXpsStop = IsPriorityXpsStopCommand(command) |
| 1543 | if | 조건에 따라 분기합니다: if (!isPriorityXpsStop) |
| 1545 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 1548 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetInterfaceData() |
| 1548 | local-declaration | 지역 변수를 선언합니다: var interfaceData = GetInterfaceData(); |
| 1548 | variable-initializer | 변수의 초기값을 지정합니다: interfaceData = GetInterfaceData() |
| 1549 | if | 조건에 따라 분기합니다: if (_interfaceManager is null &#124;&#124; interfaceData is null) |
| 1551 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"{Controller} motion interface is not registered.") |
| 1551 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"{Controller} motion interface is not registered."); |
| 1554 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.IsConnect(interfaceData.Device, interfaceData.Number) |
| 1554 | if | 조건에 따라 분기합니다: if (isPriorityXpsStop && !_interfaceManager.IsConnect(interfaceData.Device, interfaceData.Number)) |
| 1556 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"{Controller} priority stop failed because the interface is offline: " + $"{interfaceData.Device}[{interfaceData.Number}]/{interfaceData.NickName}") |
| 1556 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"{Controller} priority stop failed because the interface is offline: " + $"{interfaceData.Device}[{interfaceData.Number}]/{interfaceData.NickName}"); |
| 1559 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.IsConnect(interfaceData.Device, interfaceData.Number) |
| 1559 | if | 조건에 따라 분기합니다: if (!isPriorityXpsStop && !_interfaceManager.IsConnect(interfaceData.Device, interfaceData.Number)) |
| 1561 | await | 비동기 완료를 기다립니다: await _interfaceManager.Connect(interfaceData.Device, interfaceData.Number, cancellationToken: cancellationToken) |
| 1561 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.Connect(interfaceData.Device, interfaceData.Number, cancellationToken: cancellationToken) |
| 1564 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.IsConnect(interfaceData.Device, interfaceData.Number) |
| 1564 | if | 조건에 따라 분기합니다: if (!isPriorityXpsStop && !_interfaceManager.IsConnect(interfaceData.Device, interfaceData.Number)) |
| 1566 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"{Controller} motion interface is offline: {interfaceData.Device}[{interfaceData.Number}]/{interfaceData.NickName}") |
| 1566 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"{Controller} motion interface is offline: {interfaceData.Device}[{interfaceData.Number}]/{interfaceData.NickName}"); |
| 1569 | local-declaration | 지역 변수를 선언합니다: CancellationTokenSource? priorityStopTimeout = null; |
| 1569 | variable-initializer | 변수의 초기값을 지정합니다: priorityStopTimeout = null |
| 1570 | local-declaration | 지역 변수를 선언합니다: var commandCancellationToken = cancellationToken; |
| 1570 | variable-initializer | 변수의 초기값을 지정합니다: commandCancellationToken = cancellationToken |
| 1571 | local-declaration | 지역 변수를 선언합니다: var priorityStopTimeoutMs = 0; |
| 1571 | variable-initializer | 변수의 초기값을 지정합니다: priorityStopTimeoutMs = 0 |
| 1572 | if | 조건에 따라 분기합니다: if (isPriorityXpsStop) |
| 1574 | assignment | 값을 대상에 대입합니다: priorityStopTimeoutMs = GetPriorityStopTimeoutMs(interfaceData) |
| 1574 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetPriorityStopTimeoutMs(interfaceData) |
| 1575 | assignment | 값을 대상에 대입합니다: priorityStopTimeout = new CancellationTokenSource(TimeSpan.FromMilliseconds(priorityStopTimeoutMs)) |
| 1575 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CancellationTokenSource(TimeSpan.FromMilliseconds(priorityStopTimeoutMs)) |
| 1575 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromMilliseconds(priorityStopTimeoutMs) |
| 1576 | assignment | 값을 대상에 대입합니다: commandCancellationToken = priorityStopTimeout.Token |
| 1579 | local-declaration | 지역 변수를 선언합니다: string response; |
| 1580 | try | 예외 처리 범위입니다: try |
| 1582 | assignment | 값을 대상에 대입합니다: response = await _interfaceManager.ExecuteFunction(interfaceData.Device, interfaceData.Number, command, commandCancellationToken) |
| 1582 | await | 비동기 완료를 기다립니다: await _interfaceManager.ExecuteFunction(interfaceData.Device, interfaceData.Number, command, commandCancellationToken) |
| 1582 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.ExecuteFunction(interfaceData.Device, interfaceData.Number, command, commandCancellationToken) |
| 1584 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException exception) when (isPriorityXpsStop && priorityStopTimeout?.IsCancellationRequested == true) |
| 1586 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TimeoutException($"{Controller} priority stop timed out after {priorityStopTimeoutMs} ms: {command}", exception) |
| 1586 | throw | 예외를 발생/전달합니다: throw new TimeoutException($"{Controller} priority stop timed out after {priorityStopTimeoutMs} ms: {command}", exception); |
| 1588 | finally | 종료 정리 구간입니다: finally |
| 1590 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Dispose() |
| 1593 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateResponse(command, response) |
| 1593 | return | 호출자에게 값 또는 제어를 반환합니다: return ValidateResponse(command, response); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Send"]
 N0["L1543 if"]
 M -->|포함| N0
 N1["L1549 if"]
 M -->|포함| N1
 N2["L1554 if"]
 M -->|포함| N2
 N3["L1559 if"]
 M -->|포함| N3
 N4["L1564 if"]
 M -->|포함| N4
 N5["L1572 if"]
 M -->|포함| N5
 N6["L1580 try"]
 M -->|포함| N6
 N7["L1584 catch"]
 N6 -->|포함| N7
 N8["L1588 finally"]
 N6 -->|포함| N8
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValidateResponse` · L1596–1609

[Drilling.Common/Motion/CMotionManager.cs:1596–1609](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1596-L1609)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionController.ValidateResponse(string, string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61166:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | string | None | False /  |
| response | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:1489–1489](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1489-L1489) | ValidateResponse | False |
| [Drilling.Common/Motion/CMotionManager.cs:1593–1593](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1593-L1593) | ValidateResponse | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1598 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1600 | new TimeoutException | resolved | System.TimeoutException.TimeoutException(string?) |
| 1603 | response.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 1605 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1598 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(response) |
| 1598 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(response)) |
| 1600 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TimeoutException($"{Controller} motion command timeout: {command}") |
| 1600 | throw | 예외를 발생/전달합니다: throw new TimeoutException($"{Controller} motion command timeout: {command}"); |
| 1603 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: response.StartsWith("ERR", StringComparison.OrdinalIgnoreCase) |
| 1603 | if | 조건에 따라 분기합니다: if (response.StartsWith("ERR", StringComparison.OrdinalIgnoreCase)) |
| 1605 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"{Controller} motion command failed. Command={command}, Response={response}") |
| 1605 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"{Controller} motion command failed. Command={command}, Response={response}"); |
| 1608 | return | 호출자에게 값 또는 제어를 반환합니다: return response; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ValidateResponse"]
 N0["L1598 if"]
 M -->|포함| N0
 N1["L1603 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetPriorityStopTimeoutMs` · L1611–1620

[Drilling.Common/Motion/CMotionManager.cs:1611–1620](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1611-L1620)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Motion.CMotionController.GetPriorityStopTimeoutMs(Drilling.Common.Interface.ST_INTERFACE_DATA) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61166:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| interfaceData | Drilling.Common.Interface.ST_INTERFACE_DATA | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:1574–1574](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1574-L1574) | GetPriorityStopTimeoutMs | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1618 | .Devices.FirstOrDefault | resolved | Drilling.Common.Interface.CInterfaceDevice? System.Collections.Generic.IEnumerable<Drilling.Common.Interface.CInterfaceDevice>.FirstOrDefault<Drilling.Common.Interface.CInterfaceDevice>(System.Func<Drilling.Common.Interface.CInterfaceDevice, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1618 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Devices.FirstOrDefault(MatchesItem) |
| 1618 | local-declaration | 지역 변수를 선언합니다: var configuredTimeoutMs = _interfaceManager?.Devices.FirstOrDefault(MatchesItem)?.ConnectOption.TimeoutMs ?? 0; |
| 1618 | variable-initializer | 변수의 초기값을 지정합니다: configuredTimeoutMs = _interfaceManager?.Devices.FirstOrDefault(MatchesItem)?.ConnectOption.TimeoutMs ?? 0 |
| 1619 | conditional-expression | 조건에 따라 결과식을 선택합니다: configuredTimeoutMs > 0 ? configuredTimeoutMs : 5000 |
| 1619 | return | 호출자에게 값 또는 제어를 반환합니다: return configuredTimeoutMs > 0 ? configuredTimeoutMs : 5000; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `MatchesItem` · L1613–1616

[Drilling.Common/Motion/CMotionManager.cs:1613–1616](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1613-L1616)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool MatchesItem(Drilling.Common.Interface.CInterfaceDevice) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61166:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| device | Drilling.Common.Interface.CInterfaceDevice | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1615 | return | 호출자에게 값 또는 제어를 반환합니다: return device.Data.Device == interfaceData.Device && device.Data.Number == interfaceData.Number && device.Data.InterfaceType == interfaceData.InterfaceType; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsPriorityXpsStopCommand` · L1622–1625

[Drilling.Common/Motion/CMotionManager.cs:1622–1625](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1622-L1625)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CMotionController.IsPriorityXpsStopCommand(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61166:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:1542–1542](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1542-L1542) | IsPriorityXpsStopCommand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1624 | command.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 1624 | command.EndsWith | resolved | bool string.EndsWith(string, System.StringComparison) |
| 1624 | command.EndsWith | resolved | bool string.EndsWith(string, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1624 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.StartsWith("XPS:AXIS:", StringComparison.OrdinalIgnoreCase) |
| 1624 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.EndsWith(":JOG_STOP", StringComparison.OrdinalIgnoreCase) |
| 1624 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.EndsWith(":STOP", StringComparison.OrdinalIgnoreCase) |
| 1624 | return | 호출자에게 값 또는 제어를 반환합니다: return command.StartsWith("XPS:AXIS:", StringComparison.OrdinalIgnoreCase) && (command.EndsWith(":JOG_STOP", StringComparison.OrdinalIgnoreCase) &#124;&#124; command.EndsWith(":STOP", StringComparison.OrdinalIgnoreCase)); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryParseAxisStatus` · L1627–1643

[Drilling.Common/Motion/CMotionManager.cs:1627–1643](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1627-L1643)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS? Drilling.Common.Motion.CMotionController.TryParseAxisStatus(Drilling.Common.Motion.ST_MOTOR_DATA, string) |
| 접근/수식자 | Protected / protected, virtual |
| 반환/값 타입 | Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS? |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61166:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | Drilling.Common.Motion.ST_MOTOR_DATA | None | False /  |
| response | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:1489–1489](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1489-L1489) | TryParseAxisStatus | True |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1629 | response.Split | resolved | string[] string.Split(char, System.StringSplitOptions) |
| 1630 | tokens[0].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1630 | tokens[1].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1635 | tokens[3].ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 1636 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 1636 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1641 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1641 | axis.Axis.ToString | resolved · 동적 구현 선택 가능 | string int.ToString() |
| 1641 | axis.Name.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 1641 | axis.Name.Trim | resolved | string string.Trim() |
| 1642 | new ST_MOTOR_AXIS_STATUS | resolved | Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS.ST_MOTOR_AXIS_STATUS(string, string, double, double, double, bool, bool, bool, bool, bool, double, double, int) · Drilling.Common/Motion/CMotionManager.cs:1700 |
| 1642 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1629 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: response.Split(':', StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries) |
| 1629 | local-declaration | 지역 변수를 선언합니다: var tokens = response.Split(':', StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries); |
| 1629 | variable-initializer | 변수의 초기값을 지정합니다: tokens = response.Split(':', StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries) |
| 1630 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[0].Equals("OK", StringComparison.OrdinalIgnoreCase) |
| 1630 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[1].Equals("AXIS", StringComparison.OrdinalIgnoreCase) |
| 1630 | if | 조건에 따라 분기합니다: if (tokens.Length < 5 &#124;&#124; !tokens[0].Equals("OK", StringComparison.OrdinalIgnoreCase) &#124;&#124; !tokens[1].Equals("AXIS", StringComparison.OrdinalIgnoreCase)) |
| 1632 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 1635 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[3].ToUpperInvariant() |
| 1635 | local-declaration | 지역 변수를 선언합니다: var command = tokens[3].ToUpperInvariant(); |
| 1635 | variable-initializer | 변수의 초기값을 지정합니다: command = tokens[3].ToUpperInvariant() |
| 1636 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(tokens[4], NumberStyles.Float, CultureInfo.InvariantCulture, out var position) |
| 1636 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(position) |
| 1636 | if | 조건에 따라 분기합니다: if (command != "FPOS" &#124;&#124; !double.TryParse(tokens[4], NumberStyles.Float, CultureInfo.InvariantCulture, out var position) &#124;&#124; !double.IsFinite(position)) |
| 1638 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 1641 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(axis.Name) |
| 1641 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: axis.Axis.ToString() |
| 1641 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: axis.Name.Trim().ToUpperInvariant() |
| 1641 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: axis.Name.Trim() |
| 1641 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(axis.Name) ? axis.Axis.ToString() : axis.Name.Trim().ToUpperInvariant() |
| 1641 | local-declaration | 지역 변수를 선언합니다: var axisId = string.IsNullOrWhiteSpace(axis.Name) ? axis.Axis.ToString() : axis.Name.Trim().ToUpperInvariant(); |
| 1641 | variable-initializer | 변수의 초기값을 지정합니다: axisId = string.IsNullOrWhiteSpace(axis.Name) ? axis.Axis.ToString() : axis.Name.Trim().ToUpperInvariant() |
| 1642 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MOTOR_AXIS_STATUS(axisId, string.IsNullOrWhiteSpace(axis.DisplayName) ? axisId : axis.DisplayName, position, position, position, true, true, false, false, false, AxisNo: axis.Axis) |
| 1642 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(axis.DisplayName) |
| 1642 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(axis.DisplayName) ? axisId : axis.DisplayName |
| 1642 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_MOTOR_AXIS_STATUS(axisId, string.IsNullOrWhiteSpace(axis.DisplayName) ? axisId : axis.DisplayName, position, position, position, true, true, false, false, false, AxisNo: axis.Axis); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryParseAxisStatus"]
 N0["L1630 if"]
 M -->|포함| N0
 N1["L1636 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetInterfaceData` · L1645–1679

[Drilling.Common/Motion/CMotionManager.cs:1645–1679](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1645-L1679)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.ST_INTERFACE_DATA? Drilling.Common.Motion.CMotionController.GetInterfaceData() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Interface.ST_INTERFACE_DATA? |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61166:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:1429–1429](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1429-L1429) | GetInterfaceData | False |
| [Drilling.Common/Motion/CMotionManager.cs:1433–1433](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1433-L1433) | GetInterfaceData | False |
| [Drilling.Common/Motion/CMotionManager.cs:1438–1438](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1438-L1438) | GetInterfaceData | False |
| [Drilling.Common/Motion/CMotionManager.cs:1453–1453](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1453-L1453) | GetInterfaceData | False |
| [Drilling.Common/Motion/CMotionManager.cs:1481–1481](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1481-L1481) | GetInterfaceData | False |
| [Drilling.Common/Motion/CMotionManager.cs:1548–1548](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1548-L1548) | GetInterfaceData | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1662 | _interfaceManager.GetInterfaceList(PrimaryModule).Where(ShouldIncludeItem).OrderBy(SelectNickName, StringComparer.OrdinalIgnoreCase).FirstOrDefault | resolved | Drilling.Common.Interface.ST_INTERFACE_DATA? System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_INTERFACE_DATA>.FirstOrDefault<Drilling.Common.Interface.ST_INTERFACE_DATA>() |
| 1662 | _interfaceManager.GetInterfaceList(PrimaryModule).Where(ShouldIncludeItem).OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Interface.ST_INTERFACE_DATA> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_INTERFACE_DATA>.OrderBy<Drilling.Common.Interface.ST_INTERFACE_DATA, string>(System.Func<Drilling.Common.Interface.ST_INTERFACE_DATA, string>, System.Collections.Generic.IComparer<string>?) |
| 1662 | _interfaceManager.GetInterfaceList(PrimaryModule).Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_INTERFACE_DATA> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_INTERFACE_DATA>.Where<Drilling.Common.Interface.ST_INTERFACE_DATA>(System.Func<Drilling.Common.Interface.ST_INTERFACE_DATA, bool>) |
| 1662 | _interfaceManager.GetInterfaceList | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_INTERFACE_DATA> Drilling.Common.Interface.CInterfaceManager.GetInterfaceList(Drilling.Common.Interface.EN_EQP_MODULE?) · Drilling.Common/Interface/CInterfaceManager.cs:497 |
| 1678 | _interfaceManager.GetInterfaceList(EN_EQP_MODULE.Motion).Where(MatchesNumber).OrderBy(SelectNickName2, StringComparer.OrdinalIgnoreCase).FirstOrDefault | resolved | Drilling.Common.Interface.ST_INTERFACE_DATA? System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_INTERFACE_DATA>.FirstOrDefault<Drilling.Common.Interface.ST_INTERFACE_DATA>() |
| 1678 | _interfaceManager.GetInterfaceList(EN_EQP_MODULE.Motion).Where(MatchesNumber).OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Interface.ST_INTERFACE_DATA> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_INTERFACE_DATA>.OrderBy<Drilling.Common.Interface.ST_INTERFACE_DATA, string>(System.Func<Drilling.Common.Interface.ST_INTERFACE_DATA, string>, System.Collections.Generic.IComparer<string>?) |
| 1678 | _interfaceManager.GetInterfaceList(EN_EQP_MODULE.Motion).Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_INTERFACE_DATA> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_INTERFACE_DATA>.Where<Drilling.Common.Interface.ST_INTERFACE_DATA>(System.Func<Drilling.Common.Interface.ST_INTERFACE_DATA, bool>) |
| 1678 | _interfaceManager.GetInterfaceList | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_INTERFACE_DATA> Drilling.Common.Interface.CInterfaceManager.GetInterfaceList(Drilling.Common.Interface.EN_EQP_MODULE?) · Drilling.Common/Interface/CInterfaceManager.cs:497 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1647 | if | 조건에 따라 분기합니다: if (_interfaceManager is null) |
| 1649 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 1662 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.GetInterfaceList(PrimaryModule).Where(ShouldIncludeItem).OrderBy(SelectNickName, StringComparer.OrdinalIgnoreCase).FirstOrDefault() |
| 1662 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.GetInterfaceList(PrimaryModule).Where(ShouldIncludeItem).OrderBy(SelectNickName, StringComparer.OrdinalIgnoreCase) |
| 1662 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.GetInterfaceList(PrimaryModule).Where(ShouldIncludeItem) |
| 1662 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.GetInterfaceList(PrimaryModule) |
| 1662 | local-declaration | 지역 변수를 선언합니다: var primary = _interfaceManager.GetInterfaceList(PrimaryModule).Where(ShouldIncludeItem).OrderBy(SelectNickName, StringComparer.OrdinalIgnoreCase).FirstOrDefault(); |
| 1662 | variable-initializer | 변수의 초기값을 지정합니다: primary = _interfaceManager.GetInterfaceList(PrimaryModule).Where(ShouldIncludeItem).OrderBy(SelectNickName, StringComparer.OrdinalIgnoreCase).FirstOrDefault() |
| 1663 | if | 조건에 따라 분기합니다: if (primary is not null) |
| 1665 | return | 호출자에게 값 또는 제어를 반환합니다: return primary; |
| 1678 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.GetInterfaceList(EN_EQP_MODULE.Motion).Where(MatchesNumber).OrderBy(SelectNickName2, StringComparer.OrdinalIgnoreCase).FirstOrDefault() |
| 1678 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.GetInterfaceList(EN_EQP_MODULE.Motion).Where(MatchesNumber).OrderBy(SelectNickName2, StringComparer.OrdinalIgnoreCase) |
| 1678 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.GetInterfaceList(EN_EQP_MODULE.Motion).Where(MatchesNumber) |
| 1678 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.GetInterfaceList(EN_EQP_MODULE.Motion) |
| 1678 | return | 호출자에게 값 또는 제어를 반환합니다: return _interfaceManager.GetInterfaceList(EN_EQP_MODULE.Motion).Where(MatchesNumber).OrderBy(SelectNickName2, StringComparer.OrdinalIgnoreCase).FirstOrDefault(); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetInterfaceData"]
 N0["L1647 if"]
 M -->|포함| N0
 N1["L1663 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ShouldIncludeItem` · L1652–1655

[Drilling.Common/Motion/CMotionManager.cs:1652–1655](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1652-L1655)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool ShouldIncludeItem(Drilling.Common.Interface.ST_INTERFACE_DATA) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61166:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| data | Drilling.Common.Interface.ST_INTERFACE_DATA | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1654 | return | 호출자에게 값 또는 제어를 반환합니다: return data.Number == DeviceNo; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectNickName` · L1657–1660

[Drilling.Common/Motion/CMotionManager.cs:1657–1660](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1657-L1660)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectNickName(Drilling.Common.Interface.ST_INTERFACE_DATA) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61166:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| data | Drilling.Common.Interface.ST_INTERFACE_DATA | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1659 | return | 호출자에게 값 또는 제어를 반환합니다: return data.NickName; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `MatchesNumber` · L1668–1671

[Drilling.Common/Motion/CMotionManager.cs:1668–1671](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1668-L1671)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool MatchesNumber(Drilling.Common.Interface.ST_INTERFACE_DATA) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61166:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| data | Drilling.Common.Interface.ST_INTERFACE_DATA | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1670 | return | 호출자에게 값 또는 제어를 반환합니다: return data.Number == DeviceNo; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectNickName2` · L1673–1676

[Drilling.Common/Motion/CMotionManager.cs:1673–1676](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1673-L1676)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectNickName2(Drilling.Common.Interface.ST_INTERFACE_DATA) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61166:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| data | Drilling.Common.Interface.ST_INTERFACE_DATA | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1675 | return | 호출자에게 값 또는 제어를 반환합니다: return data.NickName; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `ServoOn` · L1684–1684

[Drilling.Common/Motion/CMotionManager.cs:1684–1684](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1684-L1684)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.EN_MOTION_COMMAND.ServoOn |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Motion.EN_MOTION_COMMAND |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:74516:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `ServoOff` · L1685–1685

[Drilling.Common/Motion/CMotionManager.cs:1685–1685](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1685-L1685)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.EN_MOTION_COMMAND.ServoOff |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Motion.EN_MOTION_COMMAND |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:74516:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Home` · L1686–1686

[Drilling.Common/Motion/CMotionManager.cs:1686–1686](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1686-L1686)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.EN_MOTION_COMMAND.Home |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Motion.EN_MOTION_COMMAND |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:74516:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `MoveAbs` · L1687–1687

[Drilling.Common/Motion/CMotionManager.cs:1687–1687](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1687-L1687)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.EN_MOTION_COMMAND.MoveAbs |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Motion.EN_MOTION_COMMAND |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:74516:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `MoveRel` · L1688–1688

[Drilling.Common/Motion/CMotionManager.cs:1688–1688](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1688-L1688)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.EN_MOTION_COMMAND.MoveRel |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Motion.EN_MOTION_COMMAND |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:74516:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Stop` · L1689–1689

[Drilling.Common/Motion/CMotionManager.cs:1689–1689](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1689-L1689)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.EN_MOTION_COMMAND.Stop |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Motion.EN_MOTION_COMMAND |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:74516:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `ResetAlarm` · L1690–1690

[Drilling.Common/Motion/CMotionManager.cs:1690–1690](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1690-L1690)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.EN_MOTION_COMMAND.ResetAlarm |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Motion.EN_MOTION_COMMAND |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:74516:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `SetProfile` · L1691–1691

[Drilling.Common/Motion/CMotionManager.cs:1691–1691](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1691-L1691)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.EN_MOTION_COMMAND.SetProfile |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Motion.EN_MOTION_COMMAND |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:74516:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `JogPositive` · L1692–1692

[Drilling.Common/Motion/CMotionManager.cs:1692–1692](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1692-L1692)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.EN_MOTION_COMMAND.JogPositive |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Motion.EN_MOTION_COMMAND |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:74516:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `JogNegative` · L1693–1693

[Drilling.Common/Motion/CMotionManager.cs:1693–1693](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1693-L1693)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.EN_MOTION_COMMAND.JogNegative |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Motion.EN_MOTION_COMMAND |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:74516:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `JogStop` · L1694–1694

[Drilling.Common/Motion/CMotionManager.cs:1694–1694](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1694-L1694)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.EN_MOTION_COMMAND.JogStop |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Motion.EN_MOTION_COMMAND |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:74516:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Refresh` · L1695–1695

[Drilling.Common/Motion/CMotionManager.cs:1695–1695](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1695-L1695)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.EN_MOTION_COMMAND.Refresh |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Motion.EN_MOTION_COMMAND |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:74516:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsOffline` · L1716–1716

[Drilling.Common/Motion/CMotionManager.cs:1716–1716](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1716-L1716)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS.IsOffline |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:75084:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsOffline` · L1716–1716

[Drilling.Common/Motion/CMotionManager.cs:1716–1716](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1716-L1716)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS.IsOffline.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:75084:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_IsOffline` · L1716–1716

[Drilling.Common/Motion/CMotionManager.cs:1716–1716](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1716-L1716)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS.IsOffline.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:75084:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LoadAll` · L1764–1764

[Drilling.Common/Motion/CMotionManager.cs:1764–1764](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1764-L1764)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA> Drilling.Common.Motion.CMotorFileBase.LoadAll(System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, abstract |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:77121:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Managers/CManager.cs:509–509](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Managers/CManager.cs#L509-L509) | _motorFile.LoadAll | False |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L1770–1785

[Drilling.Common/Motion/CMotionManager.cs:1770–1785](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1770-L1785)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.CTrapezoidalMotion.CTrapezoidalMotion(double, double, double, double?) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:77380:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| distance | double | None | False /  |
| speed | double | None | False /  |
| acceleration | double | None | False /  |
| deceleration | double? | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:1251–1251](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1251-L1251) | new CTrapezoidalMotion | False |
| [Drilling.Common/Review/CZeroDefenceRecipePlan.cs:187–187](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CZeroDefenceRecipePlan.cs#L187-L187) | new CTrapezoidalMotion | False |
| [Drilling.Common/Review/CZeroDefenceRecipePlan.cs:188–188](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CZeroDefenceRecipePlan.cs#L188-L188) | new CTrapezoidalMotion | False |
| [Drilling.Common/Review/CZeroDefenceRecipePlan.cs:217–217](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CZeroDefenceRecipePlan.cs#L217-L217) | new CTrapezoidalMotion | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1773 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1773 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1773 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1773 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1774 | new ArgumentException | resolved | System.ArgumentException.ArgumentException(string?) |
| 1778 | Math.Min | resolved | double System.Math.Min(double, double) |
| 1778 | Math.Sqrt | resolved | double System.Math.Sqrt(double) |
| 1781 | Math.Max | resolved | double System.Math.Max(double, double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1772 | local-declaration | 지역 변수를 선언합니다: var dec = deceleration ?? acceleration; |
| 1772 | variable-initializer | 변수의 초기값을 지정합니다: dec = deceleration ?? acceleration |
| 1773 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(distance) |
| 1773 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(speed) |
| 1773 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(acceleration) |
| 1773 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(dec) |
| 1773 | if | 조건에 따라 분기합니다: if (!double.IsFinite(distance) &#124;&#124; distance < 0 &#124;&#124; !double.IsFinite(speed) &#124;&#124; speed <= 0 &#124;&#124; !double.IsFinite(acceleration) &#124;&#124; acceleration <= 0 &#124;&#124; !double.IsFinite(dec) &#124;&#124; dec <= 0) |
| 1774 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentException("이동 거리·속도·가감속 값을 확인해 주세요.") |
| 1774 | throw | 예외를 발생/전달합니다: throw new ArgumentException("이동 거리·속도·가감속 값을 확인해 주세요."); |
| 1775 | assignment | 값을 대상에 대입합니다: Distance = distance |
| 1776 | assignment | 값을 대상에 대입합니다: Acceleration = acceleration |
| 1777 | assignment | 값을 대상에 대입합니다: Deceleration = dec |
| 1778 | assignment | 값을 대상에 대입합니다: PeakSpeed = Math.Min(speed, Math.Sqrt(2 * distance / (1 / acceleration + 1 / dec))) |
| 1778 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(speed, Math.Sqrt(2 * distance / (1 / acceleration + 1 / dec))) |
| 1778 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sqrt(2 * distance / (1 / acceleration + 1 / dec)) |
| 1779 | assignment | 값을 대상에 대입합니다: AccelerationDistance = PeakSpeed * PeakSpeed / (2 * acceleration) |
| 1780 | assignment | 값을 대상에 대입합니다: DecelerationDistance = PeakSpeed * PeakSpeed / (2 * dec) |
| 1781 | assignment | 값을 대상에 대입합니다: CruiseDistance = Math.Max(0, distance - AccelerationDistance - DecelerationDistance) |
| 1781 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, distance - AccelerationDistance - DecelerationDistance) |
| 1782 | assignment | 값을 대상에 대입합니다: AccelerationTime = PeakSpeed / acceleration |
| 1783 | assignment | 값을 대상에 대입합니다: CruiseTime = PeakSpeed == 0 ? 0 : CruiseDistance / PeakSpeed |
| 1783 | conditional-expression | 조건에 따라 결과식을 선택합니다: PeakSpeed == 0 ? 0 : CruiseDistance / PeakSpeed |
| 1784 | assignment | 값을 대상에 대입합니다: Duration = AccelerationTime + CruiseTime + PeakSpeed / dec |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M[".ctor"]
 N0["L1773 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Distance` · L1787–1787

[Drilling.Common/Motion/CMotionManager.cs:1787–1787](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1787-L1787)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CTrapezoidalMotion.Distance |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:77380:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Distance` · L1787–1787

[Drilling.Common/Motion/CMotionManager.cs:1787–1787](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1787-L1787)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CTrapezoidalMotion.Distance.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:77380:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `PeakSpeed` · L1788–1788

[Drilling.Common/Motion/CMotionManager.cs:1788–1788](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1788-L1788)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CTrapezoidalMotion.PeakSpeed |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:77380:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_PeakSpeed` · L1788–1788

[Drilling.Common/Motion/CMotionManager.cs:1788–1788](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1788-L1788)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CTrapezoidalMotion.PeakSpeed.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:77380:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Acceleration` · L1789–1789

[Drilling.Common/Motion/CMotionManager.cs:1789–1789](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1789-L1789)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CTrapezoidalMotion.Acceleration |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:77380:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Acceleration` · L1789–1789

[Drilling.Common/Motion/CMotionManager.cs:1789–1789](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1789-L1789)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CTrapezoidalMotion.Acceleration.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:77380:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Deceleration` · L1790–1790

[Drilling.Common/Motion/CMotionManager.cs:1790–1790](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1790-L1790)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CTrapezoidalMotion.Deceleration |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:77380:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Deceleration` · L1790–1790

[Drilling.Common/Motion/CMotionManager.cs:1790–1790](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1790-L1790)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CTrapezoidalMotion.Deceleration.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:77380:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `AccelerationDistance` · L1791–1791

[Drilling.Common/Motion/CMotionManager.cs:1791–1791](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1791-L1791)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CTrapezoidalMotion.AccelerationDistance |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:77380:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_AccelerationDistance` · L1791–1791

[Drilling.Common/Motion/CMotionManager.cs:1791–1791](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1791-L1791)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CTrapezoidalMotion.AccelerationDistance.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:77380:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `DecelerationDistance` · L1792–1792

[Drilling.Common/Motion/CMotionManager.cs:1792–1792](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1792-L1792)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CTrapezoidalMotion.DecelerationDistance |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:77380:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_DecelerationDistance` · L1792–1792

[Drilling.Common/Motion/CMotionManager.cs:1792–1792](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1792-L1792)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CTrapezoidalMotion.DecelerationDistance.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:77380:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CruiseDistance` · L1793–1793

[Drilling.Common/Motion/CMotionManager.cs:1793–1793](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1793-L1793)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CTrapezoidalMotion.CruiseDistance |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:77380:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CruiseDistance` · L1793–1793

[Drilling.Common/Motion/CMotionManager.cs:1793–1793](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1793-L1793)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CTrapezoidalMotion.CruiseDistance.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:77380:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `AccelerationTime` · L1794–1794

[Drilling.Common/Motion/CMotionManager.cs:1794–1794](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1794-L1794)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CTrapezoidalMotion.AccelerationTime |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:77380:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_AccelerationTime` · L1794–1794

[Drilling.Common/Motion/CMotionManager.cs:1794–1794](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1794-L1794)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CTrapezoidalMotion.AccelerationTime.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:77380:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CruiseTime` · L1795–1795

[Drilling.Common/Motion/CMotionManager.cs:1795–1795](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1795-L1795)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CTrapezoidalMotion.CruiseTime |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:77380:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CruiseTime` · L1795–1795

[Drilling.Common/Motion/CMotionManager.cs:1795–1795](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1795-L1795)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CTrapezoidalMotion.CruiseTime.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:77380:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Duration` · L1796–1796

[Drilling.Common/Motion/CMotionManager.cs:1796–1796](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1796-L1796)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CTrapezoidalMotion.Duration |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:77380:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Duration` · L1796–1796

[Drilling.Common/Motion/CMotionManager.cs:1796–1796](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1796-L1796)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CTrapezoidalMotion.Duration.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:77380:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TimeAt` · L1798–1808

[Drilling.Common/Motion/CMotionManager.cs:1798–1808](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1798-L1808)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CTrapezoidalMotion.TimeAt(double) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:77380:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| distance | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/CZeroDefenceRecipePlan.cs:200–200](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CZeroDefenceRecipePlan.cs#L200-L200) | stage.TimeAt | False |
| [Drilling.Common/Review/CZeroDefenceRecipePlan.cs:201–201](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Review/CZeroDefenceRecipePlan.cs#L201-L201) | stage.TimeAt | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1800 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1801 | new ArgumentOutOfRangeException | resolved | System.ArgumentOutOfRangeException.ArgumentOutOfRangeException(string?, string?) |
| 1801 | nameof | unresolved | None |
| 1802 | Math.Clamp | resolved | double System.Math.Clamp(double, double, double) |
| 1804 | Math.Sqrt | resolved | double System.Math.Sqrt(double) |
| 1807 | Math.Sqrt | resolved | double System.Math.Sqrt(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1800 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(distance) |
| 1800 | if | 조건에 따라 분기합니다: if (!double.IsFinite(distance) &#124;&#124; distance < -1e-8 &#124;&#124; distance > Distance + 1e-8) |
| 1801 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentOutOfRangeException(nameof(distance), "MCC 이동 구간 밖입니다.") |
| 1801 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(distance) |
| 1801 | throw | 예외를 발생/전달합니다: throw new ArgumentOutOfRangeException(nameof(distance), "MCC 이동 구간 밖입니다."); |
| 1802 | assignment | 값을 대상에 대입합니다: distance = Math.Clamp(distance, 0, Distance) |
| 1802 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(distance, 0, Distance) |
| 1803 | if | 조건에 따라 분기합니다: if (distance <= AccelerationDistance) |
| 1804 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sqrt(2 * distance / Acceleration) |
| 1804 | return | 호출자에게 값 또는 제어를 반환합니다: return Math.Sqrt(2 * distance / Acceleration); |
| 1805 | if | 조건에 따라 분기합니다: if (distance <= AccelerationDistance + CruiseDistance) |
| 1806 | return | 호출자에게 값 또는 제어를 반환합니다: return AccelerationTime + (distance - AccelerationDistance) / PeakSpeed; |
| 1807 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sqrt(2 * (Distance - distance) / Deceleration) |
| 1807 | return | 호출자에게 값 또는 제어를 반환합니다: return Duration - Math.Sqrt(2 * (Distance - distance) / Deceleration); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TimeAt"]
 N0["L1800 if"]
 M -->|포함| N0
 N1["L1803 if"]
 M -->|포함| N1
 N2["L1805 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `At` · L1810–1822

[Drilling.Common/Motion/CMotionManager.cs:1810–1822](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1810-L1822)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (double Position, double Speed) Drilling.Common.Motion.CTrapezoidalMotion.At(double) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | (double Position, double Speed) |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:77380:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| seconds | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:1325–1325](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.Common/Motion/CMotionManager.cs#L1325-L1325) | profile.At | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1812 | if | 조건에 따라 분기합니다: if (seconds >= Duration) |
| 1813 | return | 호출자에게 값 또는 제어를 반환합니다: return (Distance, 0); |
| 1814 | if | 조건에 따라 분기합니다: if (seconds <= 0) |
| 1815 | return | 호출자에게 값 또는 제어를 반환합니다: return (0, 0); |
| 1816 | if | 조건에 따라 분기합니다: if (seconds < AccelerationTime) |
| 1817 | return | 호출자에게 값 또는 제어를 반환합니다: return (0.5 * Acceleration * seconds * seconds, Acceleration * seconds); |
| 1818 | if | 조건에 따라 분기합니다: if (seconds < AccelerationTime + CruiseTime) |
| 1819 | return | 호출자에게 값 또는 제어를 반환합니다: return (AccelerationDistance + PeakSpeed * (seconds - AccelerationTime), PeakSpeed); |
| 1820 | local-declaration | 지역 변수를 선언합니다: var left = Duration - seconds; |
| 1820 | variable-initializer | 변수의 초기값을 지정합니다: left = Duration - seconds |
| 1821 | return | 호출자에게 값 또는 제어를 반환합니다: return (Distance - 0.5 * Deceleration * left * left, Deceleration * left); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["At"]
 N0["L1812 if"]
 M -->|포함| N0
 N1["L1814 if"]
 M -->|포함| N1
 N2["L1816 if"]
 M -->|포함| N2
 N3["L1818 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.Common/Motion/CMotionManager.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
