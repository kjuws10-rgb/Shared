# Drilling.Common/Motion/CMotionManager.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c685e8bb1d4a6561222c2760cabffde8882a1e21 |
| 원본 SHA256 | f29f2eb09c536f57fe9c4fcd7b8250ba8e4a8b1fee17a7d1d20d4a9bb58c24b4 |
| 파일 분류 | code |
| 원본 크기/행 | 82,219 bytes / 1,849 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs) |

## 파일의 역할과 읽는 순서

모션 인터페이스·제어 명령을 정의하거나 전달합니다. 문서 생성 과정에서는 축이나 장비를 움직이지 않았습니다.

![파일 관계도](../../../diagrams/files/4dedea330818cbc8c94c.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CMotionManager | ClassDeclaration | 13–1190 | CMotionManager |
| ST_PRE_CHECK_IO | RecordDeclaration | 1146–1146 | ST_PRE_CHECK_IO |
| ST_AXIS_STATE | ClassDeclaration | 1147–1176 | ST_AXIS_STATE |
| ST_IO_STATE | ClassDeclaration | 1178–1189 | ST_IO_STATE |
| EN_MANUAL_STAGE_AXIS | EnumDeclaration | 1192–1196 | EN_MANUAL_STAGE_AXIS |
| ST_MANUAL_STAGE_SIMULATION_AXIS | RecordDeclaration | 1198–1201 | ST_MANUAL_STAGE_SIMULATION_AXIS |
| CManualStageMotionSimulation | ClassDeclaration | 1204–1408 | CManualStageMotionSimulation |
| AxisState | ClassDeclaration | 1368–1376 | AxisState |
| MotionLease | ClassDeclaration | 1378–1407 | MotionLease: IDisposable |
| CMotionControllerTypeAttribute | ClassDeclaration | 1410–1419 | CMotionControllerTypeAttribute: Attribute |
| CMotionController | ClassDeclaration | 1421–1705 | CMotionController |
| EN_MOTION_COMMAND | EnumDeclaration | 1707–1721 | EN_MOTION_COMMAND |
| ST_IO_STATUS | RecordDeclaration | 1723–1723 | ST_IO_STATUS |
| ST_IO_DATA | RecordDeclaration | 1724–1724 | ST_IO_DATA |
| ST_MOTOR_AXIS_STATUS | RecordDeclaration | 1725–1742 | ST_MOTOR_AXIS_STATUS |
| ST_MOTOR_DATA | RecordDeclaration | 1743–1783 | ST_MOTOR_DATA |
| ST_MOTION_STATION_STATUS | RecordDeclaration | 1784–1784 | ST_MOTION_STATION_STATUS |
| ST_MOTION_CONTROLLER_STATUS | RecordDeclaration | 1785–1785 | ST_MOTION_CONTROLLER_STATUS |
| ST_MOTION_ABS_MOVE_REQUEST | RecordDeclaration | 1786–1786 | ST_MOTION_ABS_MOVE_REQUEST |
| CMotorFileBase | ClassDeclaration | 1787–1790 | CMotorFileBase |
| CTrapezoidalMotion | ClassDeclaration | 1793–1848 | CTrapezoidalMotion |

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
| GetXpsProfileLimits | MethodDeclaration | L175–182 | (double Speed, double Acceleration) Drilling.Common.Motion.CMotionManager.GetXpsProfileLimits(string) |
| GetCachedAxisStatus | MethodDeclaration | L184–215 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS> Drilling.Common.Motion.CMotionManager.GetCachedAxisStatus() |
| SelectDisplayOrder | LocalFunctionStatement | L187–190 | int SelectDisplayOrder(Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE) |
| BuildMotor | LocalFunctionStatement | L192–211 | Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS BuildMotor(Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE) |
| GetIoStatus | MethodDeclaration | L217–232 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_IO_STATUS> Drilling.Common.Motion.CMotionManager.GetIoStatus(System.Threading.CancellationToken) |
| SelectDisplayOrder | LocalFunctionStatement | L220–223 | int SelectDisplayOrder(Drilling.Common.Motion.CMotionManager.ST_IO_STATE) |
| BuildIo | LocalFunctionStatement | L225–228 | Drilling.Common.Motion.ST_IO_STATUS BuildIo(Drilling.Common.Motion.CMotionManager.ST_IO_STATE) |
| GetStationStatus | MethodDeclaration | L234–290 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTION_STATION_STATUS> Drilling.Common.Motion.CMotionManager.GetStationStatus(System.Threading.CancellationToken) |
| SelectAxisId | LocalFunctionStatement | L237–240 | string SelectAxisId(Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS) |
| SelectValue | LocalFunctionStatement | L243–246 | string SelectValue(Drilling.Common.Motion.ST_MOTOR_DATA) |
| SelectKey | LocalFunctionStatement | L248–251 | string SelectKey(System.Linq.IGrouping<string, Drilling.Common.Motion.ST_MOTOR_DATA>) |
| SelectMotor | LocalFunctionStatement | L253–256 | Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS? SelectMotor(Drilling.Common.Motion.ST_MOTOR_DATA) |
| MatchesMotor | LocalFunctionStatement | L258–261 | bool MatchesMotor(Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?) |
| SelectAxisId2 | LocalFunctionStatement | L263–266 | string SelectAxisId2(Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS) |
| SelectSystem | LocalFunctionStatement | L268–271 | string SelectSystem(Drilling.Common.Motion.ST_MOTOR_DATA) |
| MatchesItem | LocalFunctionStatement | L273–276 | bool MatchesItem(string) |
| IsAlarmOn | LocalFunctionStatement | L278–281 | bool IsAlarmOn(Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS) |
| BuildMOTION_STATION_STATUS | LocalFunctionStatement | L283–287 | Drilling.Common.Motion.ST_MOTION_STATION_STATUS BuildMOTION_STATION_STATUS(System.Linq.IGrouping<string, Drilling.Common.Motion.ST_MOTOR_DATA>) |
| GetControllerStatus | MethodDeclaration | L292–330 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS>> Drilling.Common.Motion.CMotionManager.GetControllerStatus(System.Threading.CancellationToken) |
| SelectValue | LocalFunctionStatement | L295–298 | string SelectValue(Drilling.Common.Motion.ST_MOTOR_DATA) |
| SelectItem | LocalFunctionStatement | L300–303 | string SelectItem(Drilling.Common.Motion.ST_MOTOR_DATA) |
| SelectAxis | LocalFunctionStatement | L305–308 | string SelectAxis(string) |
| BuildMOTION_CONTROLLER_STATUS | LocalFunctionStatement | L310–316 | Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS BuildMOTION_CONTROLLER_STATUS(System.Linq.IGrouping<string, Drilling.Common.Motion.ST_MOTOR_DATA>) |
| SelectDevType | LocalFunctionStatement | L318–321 | string SelectDevType(Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS) |
| SelectDevNo | LocalFunctionStatement | L323–326 | int SelectDevNo(Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS) |
| MoveAxis | MethodDeclaration | L332–335 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.MoveAxis(string, double, System.Threading.CancellationToken) |
| ServoOn | MethodDeclaration | L337–340 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.ServoOn(string, System.Threading.CancellationToken) |
| ServoOff | MethodDeclaration | L342–345 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.ServoOff(string, System.Threading.CancellationToken) |
| Home | MethodDeclaration | L347–350 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.Home(string, System.Threading.CancellationToken) |
| Move | MethodDeclaration | L352–355 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.Move(string, double, System.Threading.CancellationToken) |
| MoveRel | MethodDeclaration | L357–360 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.MoveRel(string, double, System.Threading.CancellationToken) |
| Stop | MethodDeclaration | L362–365 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.Stop(string, System.Threading.CancellationToken) |
| ResetAlarm | MethodDeclaration | L367–370 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.ResetAlarm(string, System.Threading.CancellationToken) |
| ExecuteAxisCommand | MethodDeclaration | L372–407 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.ExecuteAxisCommand(string, Drilling.Common.Motion.EN_MOTION_COMMAND, double, System.Threading.CancellationToken, double?) |
| StopMotion | MethodDeclaration | L409–412 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.StopMotion(string, System.Threading.CancellationToken) |
| SetOutput | MethodDeclaration | L414–435 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.SetOutput(string, bool, System.Threading.CancellationToken) |
| ExecuteMotionCommand | MethodDeclaration | L437–448 | System.Threading.Tasks.Task<Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT> Drilling.Common.Motion.CMotionManager.ExecuteMotionCommand(string, Drilling.Common.Motion.EN_MOTION_COMMAND, double, System.Threading.CancellationToken, double?) |
| ExecuteAbsoluteMoves | MethodDeclaration | L450–527 | System.Threading.Tasks.Task<Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT> Drilling.Common.Motion.CMotionManager.ExecuteAbsoluteMoves(System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTION_ABS_MOVE_REQUEST>, System.Threading.CancellationToken) |
| SelectAxisId | LocalFunctionStatement | L461–464 | string SelectAxisId(Drilling.Common.Motion.ST_MOTION_ABS_MOVE_REQUEST) |
| SetOutputCommand | MethodDeclaration | L529–542 | System.Threading.Tasks.Task<Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT> Drilling.Common.Motion.CMotionManager.SetOutputCommand(string, bool, System.Threading.CancellationToken) |
| GetMotionController | MethodDeclaration | L544–547 | Drilling.Common.Motion.CMotionController? Drilling.Common.Motion.CMotionManager.GetMotionController(string, int) |
| IsAxisSimulation | MethodDeclaration | L549–552 | bool Drilling.Common.Motion.CMotionManager.IsAxisSimulation(Drilling.Common.Motion.ST_MOTOR_DATA) |
| StopStartedAxes | MethodDeclaration | L554–575 | System.Threading.Tasks.Task<System.AggregateException?> Drilling.Common.Motion.CMotionManager.StopStartedAxes(System.Collections.Generic.IReadOnlyList<string>) |
| RefreshAxisStatus | MethodDeclaration | L577–595 | void Drilling.Common.Motion.CMotionManager.RefreshAxisStatus(System.Threading.CancellationToken) |
| ApplyPolledAxisStatus | MethodDeclaration | L597–605 | void Drilling.Common.Motion.CMotionManager.ApplyPolledAxisStatus(Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.CMotionController, Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?) |
| ApplyAxisStatus | MethodDeclaration | L607–627 | void Drilling.Common.Motion.CMotionManager.ApplyAxisStatus(Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS) |
| UpdateSimulatedAxisPositions | MethodDeclaration | L629–641 | void Drilling.Common.Motion.CMotionManager.UpdateSimulatedAxisPositions() |
| UpdateSimulatedAxisPosition | MethodDeclaration | L643–685 | void Drilling.Common.Motion.CMotionManager.UpdateSimulatedAxisPosition(Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE, long) |
| MarkAxisAlarm | MethodDeclaration | L687–694 | void Drilling.Common.Motion.CMotionManager.MarkAxisAlarm(string) |
| CreateMotionController | MethodDeclaration | L696–705 | Drilling.Common.Motion.CMotionController? Drilling.Common.Motion.CMotionManager.CreateMotionController(string, int) |
| ValidateAxisCommand | MethodDeclaration | L707–731 | void Drilling.Common.Motion.CMotionManager.ValidateAxisCommand(Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE, Drilling.Common.Motion.EN_MOTION_COMMAND, double, double?) |
| ValidateAxisCommandParameters | MethodDeclaration | L733–754 | void Drilling.Common.Motion.CMotionManager.ValidateAxisCommandParameters(Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.EN_MOTION_COMMAND, double, double?) |
| ValidatePreCheckIo | MethodDeclaration | L756–771 | void Drilling.Common.Motion.CMotionManager.ValidatePreCheckIo(Drilling.Common.Motion.ST_MOTOR_DATA) |
| SplitPreCheckIo | MethodDeclaration | L773–782 | System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CMotionManager.ST_PRE_CHECK_IO> Drilling.Common.Motion.CMotionManager.SplitPreCheckIo(string) |
| ApplyAxisCommand | MethodDeclaration | L784–860 | void Drilling.Common.Motion.CMotionManager.ApplyAxisCommand(string, Drilling.Common.Motion.EN_MOTION_COMMAND, double, double, bool) |
| UpdateAxisPosition | MethodDeclaration | L862–870 | void Drilling.Common.Motion.CMotionManager.UpdateAxisPosition(Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE, double) |
| NormalizeMotors | MethodDeclaration | L872–881 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA> Drilling.Common.Motion.CMotionManager.NormalizeMotors(System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA>?) |
| ShouldIncludeItem | LocalFunctionStatement | L874–877 | bool ShouldIncludeItem(Drilling.Common.Motion.ST_MOTOR_DATA) |
| CreateAxes | MethodDeclaration | L883–902 | System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE> Drilling.Common.Motion.CMotionManager.CreateAxes(System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA>) |
| IsUse | LocalFunctionStatement | L885–888 | bool IsUse(Drilling.Common.Motion.ST_MOTOR_DATA) |
| BuildAxis | LocalFunctionStatement | L890–894 | Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE BuildAxis(Drilling.Common.Motion.ST_MOTOR_DATA) |
| SelectAxisId | LocalFunctionStatement | L896–899 | string SelectAxisId(Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE) |
| CreateDefaultMotorData | MethodDeclaration | L904–907 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA> Drilling.Common.Motion.CMotionManager.CreateDefaultMotorData() |
| Motor | MethodDeclaration | L909–953 | Drilling.Common.Motion.ST_MOTOR_DATA Drilling.Common.Motion.CMotionManager.Motor(string, int, string, double, string) |
| GetInitialPosition | MethodDeclaration | L955–970 | double Drilling.Common.Motion.CMotionManager.GetInitialPosition(string) |
| NormalizeAxisId | MethodDeclaration | L972–975 | string Drilling.Common.Motion.CMotionManager.NormalizeAxisId(string) |
| NormalizeAddress | MethodDeclaration | L977–980 | string Drilling.Common.Motion.CMotionManager.NormalizeAddress(string) |
| GetIoChannelOrThrow | MethodDeclaration | L982–1030 | Drilling.Common.Motion.CMotionManager.ST_IO_STATE Drilling.Common.Motion.CMotionManager.GetIoChannelOrThrow(string) |
| ShouldIncludeItem | LocalFunctionStatement | L996–999 | bool ShouldIncludeItem(Drilling.Common.Motion.CMotionManager.ST_IO_STATE) |
| ShouldIncludeIo | LocalFunctionStatement | L1008–1011 | bool ShouldIncludeIo(Drilling.Common.Motion.CMotionManager.ST_IO_STATE) |
| SelectDisplayOrder | LocalFunctionStatement | L1024–1027 | int SelectDisplayOrder(Drilling.Common.Motion.CMotionManager.ST_IO_STATE) |
| FormatIoReference | MethodDeclaration | L1032–1035 | string Drilling.Common.Motion.CMotionManager.FormatIoReference(Drilling.Common.Motion.CMotionManager.ST_IO_STATE) |
| NormalizeIoName | MethodDeclaration | L1037–1052 | string Drilling.Common.Motion.CMotionManager.NormalizeIoName(string) |
| SelectItem | LocalFunctionStatement | L1039–1042 | char SelectItem(char) |
| CreateIo | MethodDeclaration | L1054–1082 | System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionManager.ST_IO_STATE> Drilling.Common.Motion.CMotionManager.CreateIo(System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_IO_DATA>?) |
| IsUse | LocalFunctionStatement | L1056–1059 | bool IsUse(Drilling.Common.Motion.ST_IO_DATA) |
| BuildIo | LocalFunctionStatement | L1061–1074 | Drilling.Common.Motion.CMotionManager.ST_IO_STATE BuildIo(Drilling.Common.Motion.ST_IO_DATA) |
| SelectId | LocalFunctionStatement | L1076–1079 | string SelectId(Drilling.Common.Motion.CMotionManager.ST_IO_STATE) |
| NormalizeStationName | MethodDeclaration | L1084–1087 | string Drilling.Common.Motion.CMotionManager.NormalizeStationName(string) |
| GetControllerKey | MethodDeclaration | L1089–1092 | string Drilling.Common.Motion.CMotionManager.GetControllerKey(string, int) |
| LoadMotionControllerTypes | MethodDeclaration | L1094–1102 | System.Collections.Generic.IReadOnlyDictionary<string, System.Type> Drilling.Common.Motion.CMotionManager.LoadMotionControllerTypes() |
| ShouldIncludeItem | LocalFunctionStatement | L1096–1099 | bool ShouldIncludeItem(System.Type) |
| CreateMotionControllerNotRegisteredException | MethodDeclaration | L1104–1107 | System.InvalidOperationException Drilling.Common.Motion.CMotionManager.CreateMotionControllerNotRegisteredException(string, int) |
| NormalizeControllerName | MethodDeclaration | L1109–1112 | string Drilling.Common.Motion.CMotionManager.NormalizeControllerName(string) |
| FormatMotionCommand | MethodDeclaration | L1114–1128 | string Drilling.Common.Motion.CMotionManager.FormatMotionCommand(Drilling.Common.Motion.EN_MOTION_COMMAND) |
| FormatAggregateException | MethodDeclaration | L1130–1139 | string Drilling.Common.Motion.CMotionManager.FormatAggregateException(System.AggregateException) |
| IsOnText | MethodDeclaration | L1141–1144 | bool Drilling.Common.Motion.CMotionManager.IsOnText(string) |
| AxisId | PropertyDeclaration | L1161–1161 | string Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.AxisId |
| get_AxisId | GetAccessorDeclaration | L1161–1161 | string Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.AxisId.get |
| Name | PropertyDeclaration | L1162–1162 | string Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.Name |
| get_Name | GetAccessorDeclaration | L1162–1162 | string Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.Name.get |
| CurrentPosition | PropertyDeclaration | L1163–1163 | double Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.CurrentPosition |
| get_CurrentPosition | GetAccessorDeclaration | L1163–1163 | double Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.CurrentPosition.get |
| set_CurrentPosition | SetAccessorDeclaration | L1163–1163 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.CurrentPosition.set |
| TargetPosition | PropertyDeclaration | L1164–1164 | double Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.TargetPosition |
| get_TargetPosition | GetAccessorDeclaration | L1164–1164 | double Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.TargetPosition.get |
| set_TargetPosition | SetAccessorDeclaration | L1164–1164 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.TargetPosition.set |
| CommandPosition | PropertyDeclaration | L1165–1165 | double Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.CommandPosition |
| get_CommandPosition | GetAccessorDeclaration | L1165–1165 | double Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.CommandPosition.get |
| set_CommandPosition | SetAccessorDeclaration | L1165–1165 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.CommandPosition.set |
| FeedbackVelocity | PropertyDeclaration | L1166–1166 | double Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.FeedbackVelocity |
| get_FeedbackVelocity | GetAccessorDeclaration | L1166–1166 | double Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.FeedbackVelocity.get |
| set_FeedbackVelocity | SetAccessorDeclaration | L1166–1166 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.FeedbackVelocity.set |
| FeedbackAcceleration | PropertyDeclaration | L1167–1167 | double Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.FeedbackAcceleration |
| get_FeedbackAcceleration | GetAccessorDeclaration | L1167–1167 | double Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.FeedbackAcceleration.get |
| set_FeedbackAcceleration | SetAccessorDeclaration | L1167–1167 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.FeedbackAcceleration.set |
| SimulationLastTimestamp | PropertyDeclaration | L1168–1168 | long Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.SimulationLastTimestamp |
| get_SimulationLastTimestamp | GetAccessorDeclaration | L1168–1168 | long Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.SimulationLastTimestamp.get |
| set_SimulationLastTimestamp | SetAccessorDeclaration | L1168–1168 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.SimulationLastTimestamp.set |
| ServoOn | PropertyDeclaration | L1169–1169 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.ServoOn |
| get_ServoOn | GetAccessorDeclaration | L1169–1169 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.ServoOn.get |
| set_ServoOn | SetAccessorDeclaration | L1169–1169 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.ServoOn.set |
| HomeCompleted | PropertyDeclaration | L1170–1170 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.HomeCompleted |
| get_HomeCompleted | GetAccessorDeclaration | L1170–1170 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.HomeCompleted.get |
| set_HomeCompleted | SetAccessorDeclaration | L1170–1170 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.HomeCompleted.set |
| LimitPlusOn | PropertyDeclaration | L1171–1171 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.LimitPlusOn |
| get_LimitPlusOn | GetAccessorDeclaration | L1171–1171 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.LimitPlusOn.get |
| set_LimitPlusOn | SetAccessorDeclaration | L1171–1171 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.LimitPlusOn.set |
| LimitMinusOn | PropertyDeclaration | L1172–1172 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.LimitMinusOn |
| get_LimitMinusOn | GetAccessorDeclaration | L1172–1172 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.LimitMinusOn.get |
| set_LimitMinusOn | SetAccessorDeclaration | L1172–1172 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.LimitMinusOn.set |
| AlarmOn | PropertyDeclaration | L1173–1173 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.AlarmOn |
| get_AlarmOn | GetAccessorDeclaration | L1173–1173 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.AlarmOn.get |
| set_AlarmOn | SetAccessorDeclaration | L1173–1173 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.AlarmOn.set |
| StatusOffline | PropertyDeclaration | L1174–1174 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.StatusOffline |
| get_StatusOffline | GetAccessorDeclaration | L1174–1174 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.StatusOffline.get |
| set_StatusOffline | SetAccessorDeclaration | L1174–1174 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.StatusOffline.set |
| DisplayOrder | PropertyDeclaration | L1175–1175 | int Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.DisplayOrder |
| get_DisplayOrder | GetAccessorDeclaration | L1175–1175 | int Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.DisplayOrder.get |
| Id | PropertyDeclaration | L1180–1180 | string Drilling.Common.Motion.CMotionManager.ST_IO_STATE.Id |
| get_Id | GetAccessorDeclaration | L1180–1180 | string Drilling.Common.Motion.CMotionManager.ST_IO_STATE.Id.get |
| Address | PropertyDeclaration | L1181–1181 | string Drilling.Common.Motion.CMotionManager.ST_IO_STATE.Address |
| get_Address | GetAccessorDeclaration | L1181–1181 | string Drilling.Common.Motion.CMotionManager.ST_IO_STATE.Address.get |
| Name | PropertyDeclaration | L1182–1182 | string Drilling.Common.Motion.CMotionManager.ST_IO_STATE.Name |
| get_Name | GetAccessorDeclaration | L1182–1182 | string Drilling.Common.Motion.CMotionManager.ST_IO_STATE.Name.get |
| IsOn | PropertyDeclaration | L1183–1183 | bool Drilling.Common.Motion.CMotionManager.ST_IO_STATE.IsOn |
| get_IsOn | GetAccessorDeclaration | L1183–1183 | bool Drilling.Common.Motion.CMotionManager.ST_IO_STATE.IsOn.get |
| set_IsOn | SetAccessorDeclaration | L1183–1183 | void Drilling.Common.Motion.CMotionManager.ST_IO_STATE.IsOn.set |
| IsOutput | PropertyDeclaration | L1184–1184 | bool Drilling.Common.Motion.CMotionManager.ST_IO_STATE.IsOutput |
| get_IsOutput | GetAccessorDeclaration | L1184–1184 | bool Drilling.Common.Motion.CMotionManager.ST_IO_STATE.IsOutput.get |
| DevType | PropertyDeclaration | L1185–1185 | string Drilling.Common.Motion.CMotionManager.ST_IO_STATE.DevType |
| get_DevType | GetAccessorDeclaration | L1185–1185 | string Drilling.Common.Motion.CMotionManager.ST_IO_STATE.DevType.get |
| DevNo | PropertyDeclaration | L1186–1186 | int Drilling.Common.Motion.CMotionManager.ST_IO_STATE.DevNo |
| get_DevNo | GetAccessorDeclaration | L1186–1186 | int Drilling.Common.Motion.CMotionManager.ST_IO_STATE.DevNo.get |
| DisplayOrder | PropertyDeclaration | L1187–1187 | int Drilling.Common.Motion.CMotionManager.ST_IO_STATE.DisplayOrder |
| get_DisplayOrder | GetAccessorDeclaration | L1187–1187 | int Drilling.Common.Motion.CMotionManager.ST_IO_STATE.DisplayOrder.get |
| Description | PropertyDeclaration | L1188–1188 | string Drilling.Common.Motion.CMotionManager.ST_IO_STATE.Description |
| get_Description | GetAccessorDeclaration | L1188–1188 | string Drilling.Common.Motion.CMotionManager.ST_IO_STATE.Description.get |
| StageY | EnumMemberDeclaration | L1194–1194 | Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS.StageY |
| ReviewX | EnumMemberDeclaration | L1195–1195 | Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS.ReviewX |
| IsMoving | PropertyDeclaration | L1200–1200 | bool Drilling.Common.Motion.ST_MANUAL_STAGE_SIMULATION_AXIS.IsMoving |
| get_IsMoving | GetAccessorDeclaration | L1200–1200 | bool Drilling.Common.Motion.ST_MANUAL_STAGE_SIMULATION_AXIS.IsMoving.get |
| set_IsMoving | InitAccessorDeclaration | L1200–1200 | void Drilling.Common.Motion.ST_MANUAL_STAGE_SIMULATION_AXIS.IsMoving.init |
| MoveSpeed | FieldDeclaration | L1206–1206 | double Drilling.Common.Motion.CManualStageMotionSimulation.MoveSpeed |
| _sync | FieldDeclaration | L1207–1207 | object Drilling.Common.Motion.CManualStageMotionSimulation._sync |
| _clock | FieldDeclaration | L1208–1208 | System.Func<double> Drilling.Common.Motion.CManualStageMotionSimulation._clock |
| _axes | FieldDeclaration | L1209–1213 | System.Collections.Generic.Dictionary<Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, Drilling.Common.Motion.CManualStageMotionSimulation.AxisState> Drilling.Common.Motion.CManualStageMotionSimulation._axes |
| _updatedAt | FieldDeclaration | L1214–1214 | double? Drilling.Common.Motion.CManualStageMotionSimulation._updatedAt |
| _lease | FieldDeclaration | L1215–1215 | Drilling.Common.Motion.CManualStageMotionSimulation.MotionLease? Drilling.Common.Motion.CManualStageMotionSimulation._lease |
| IsReserved | PropertyDeclaration | L1216–1223 | bool Drilling.Common.Motion.CManualStageMotionSimulation.IsReserved |
| get_IsReserved | GetAccessorDeclaration | L1218–1222 | bool Drilling.Common.Motion.CManualStageMotionSimulation.IsReserved.get |
| AcquireExclusiveMotion | MethodDeclaration | L1225–1234 | Drilling.Common.Motion.CManualStageMotionSimulation.MotionLease Drilling.Common.Motion.CManualStageMotionSimulation.AcquireExclusiveMotion(bool) |
| GetSnapshot | MethodDeclaration | L1236–1243 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MANUAL_STAGE_SIMULATION_AXIS> Drilling.Common.Motion.CManualStageMotionSimulation.GetSnapshot() |
| Move | MethodDeclaration | L1245–1245 | void Drilling.Common.Motion.CManualStageMotionSimulation.Move(Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, double, bool, double) |
| MoveCore | MethodDeclaration | L1246–1268 | void Drilling.Common.Motion.CManualStageMotionSimulation.MoveCore(Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, double, bool, double, Drilling.Common.Motion.CManualStageMotionSimulation.MotionLease?, double?) |
| StartJog | MethodDeclaration | L1270–1288 | void Drilling.Common.Motion.CManualStageMotionSimulation.StartJog(Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, int) |
| Stop | MethodDeclaration | L1290–1302 | void Drilling.Common.Motion.CManualStageMotionSimulation.Stop() |
| StopJog | MethodDeclaration | L1304–1312 | void Drilling.Common.Motion.CManualStageMotionSimulation.StopJog() |
| Stop | MethodDeclaration | L1314–1323 | void Drilling.Common.Motion.CManualStageMotionSimulation.Stop(Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS) |
| Advance | MethodDeclaration | L1325–1366 | void Drilling.Common.Motion.CManualStageMotionSimulation.Advance() |
| Position | FieldDeclaration | L1370–1370 | double Drilling.Common.Motion.CManualStageMotionSimulation.AxisState.Position |
| Speed | FieldDeclaration | L1371–1371 | double Drilling.Common.Motion.CManualStageMotionSimulation.AxisState.Speed |
| Target | FieldDeclaration | L1372–1372 | double? Drilling.Common.Motion.CManualStageMotionSimulation.AxisState.Target |
| Profile | FieldDeclaration | L1373–1373 | Drilling.Common.Motion.CTrapezoidalMotion? Drilling.Common.Motion.CManualStageMotionSimulation.AxisState.Profile |
| ProfileStart | FieldDeclaration | L1374–1374 | double Drilling.Common.Motion.CManualStageMotionSimulation.AxisState.ProfileStart |
| ProfileOrigin | FieldDeclaration | L1375–1375 | double Drilling.Common.Motion.CManualStageMotionSimulation.AxisState.ProfileOrigin |
| _owner | FieldDeclaration | L1380–1380 | Drilling.Common.Motion.CManualStageMotionSimulation Drilling.Common.Motion.CManualStageMotionSimulation.MotionLease._owner |
| .ctor | ConstructorDeclaration | L1381–1381 | Drilling.Common.Motion.CManualStageMotionSimulation.MotionLease.MotionLease(Drilling.Common.Motion.CManualStageMotionSimulation) |
| Move | MethodDeclaration | L1382–1382 | void Drilling.Common.Motion.CManualStageMotionSimulation.MotionLease.Move(Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, double, double, double?) |
| SetReportedPosition | MethodDeclaration | L1384–1399 | void Drilling.Common.Motion.CManualStageMotionSimulation.MotionLease.SetReportedPosition(Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, double) |
| Dispose | MethodDeclaration | L1401–1406 | void Drilling.Common.Motion.CManualStageMotionSimulation.MotionLease.Dispose() |
| ControllerNames | PropertyDeclaration | L1413–1413 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Motion.CMotionControllerTypeAttribute.ControllerNames |
| get_ControllerNames | GetAccessorDeclaration | L1413–1413 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Motion.CMotionControllerTypeAttribute.ControllerNames.get |
| NormalizeControllerName | MethodDeclaration | L1415–1418 | string Drilling.Common.Motion.CMotionControllerTypeAttribute.NormalizeControllerName(string) |
| _interfaceManager | FieldDeclaration | L1423–1423 | Drilling.Common.Interface.CInterfaceManager? Drilling.Common.Motion.CMotionController._interfaceManager |
| Controller | PropertyDeclaration | L1424–1424 | string Drilling.Common.Motion.CMotionController.Controller |
| get_Controller | GetAccessorDeclaration | L1424–1424 | string Drilling.Common.Motion.CMotionController.Controller.get |
| DeviceNo | PropertyDeclaration | L1425–1425 | int Drilling.Common.Motion.CMotionController.DeviceNo |
| get_DeviceNo | GetAccessorDeclaration | L1425–1425 | int Drilling.Common.Motion.CMotionController.DeviceNo.get |
| PrimaryModule | PropertyDeclaration | L1427–1433 | Drilling.Common.Interface.EN_EQP_MODULE Drilling.Common.Motion.CMotionController.PrimaryModule |
| get_PrimaryModule | GetAccessorDeclaration | L1429–1432 | Drilling.Common.Interface.EN_EQP_MODULE Drilling.Common.Motion.CMotionController.PrimaryModule.get |
| CommandPrefix | PropertyDeclaration | L1435–1435 | string Drilling.Common.Motion.CMotionController.CommandPrefix |
| get_CommandPrefix | GetAccessorDeclaration | L1435–1435 | string Drilling.Common.Motion.CMotionController.CommandPrefix.get |
| IsSimulation | MethodDeclaration | L1437–1441 | bool Drilling.Common.Motion.CMotionController.IsSimulation() |
| IsStatusConnected | MethodDeclaration | L1443–1443 | bool Drilling.Common.Motion.CMotionController.IsStatusConnected() |
| Initialize | MethodDeclaration | L1445–1458 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionController.Initialize(System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA>, System.Threading.CancellationToken) |
| Destroy | MethodDeclaration | L1460–1473 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionController.Destroy(System.Threading.CancellationToken) |
| ExecuteAxisCommand | MethodDeclaration | L1475–1478 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionController.ExecuteAxisCommand(Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.EN_MOTION_COMMAND, double, System.Threading.CancellationToken, double?) |
| SetOutput | MethodDeclaration | L1480–1483 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionController.SetOutput(string, bool, System.Threading.CancellationToken) |
| ReadAxisStatus | MethodDeclaration | L1485–1491 | Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS? Drilling.Common.Motion.CMotionController.ReadAxisStatus(Drilling.Common.Motion.ST_MOTOR_DATA, System.Threading.CancellationToken) |
| ReadAxisStatusAsync | MethodDeclaration | L1493–1512 | System.Threading.Tasks.Task<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?> Drilling.Common.Motion.CMotionController.ReadAxisStatusAsync(Drilling.Common.Motion.ST_MOTOR_DATA, System.Threading.CancellationToken) |
| ReadIo | MethodDeclaration | L1514–1519 | System.Threading.Tasks.Task<bool?> Drilling.Common.Motion.CMotionController.ReadIo(string, bool, System.Threading.CancellationToken) |
| BuildAxisCommand | MethodDeclaration | L1521–1540 | string Drilling.Common.Motion.CMotionController.BuildAxisCommand(Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.EN_MOTION_COMMAND, double, double?) |
| FormatProtocolDouble | MethodDeclaration | L1542–1550 | string Drilling.Common.Motion.CMotionController.FormatProtocolDouble(double, string) |
| RequireSecondaryParameter | MethodDeclaration | L1552–1560 | double Drilling.Common.Motion.CMotionController.RequireSecondaryParameter(Drilling.Common.Motion.EN_MOTION_COMMAND, double?) |
| Send | MethodDeclaration | L1562–1619 | System.Threading.Tasks.Task<string> Drilling.Common.Motion.CMotionController.Send(string, System.Threading.CancellationToken) |
| ValidateResponse | MethodDeclaration | L1621–1634 | string Drilling.Common.Motion.CMotionController.ValidateResponse(string, string) |
| GetPriorityStopTimeoutMs | MethodDeclaration | L1636–1645 | int Drilling.Common.Motion.CMotionController.GetPriorityStopTimeoutMs(Drilling.Common.Interface.ST_INTERFACE_DATA) |
| MatchesItem | LocalFunctionStatement | L1638–1641 | bool MatchesItem(Drilling.Common.Interface.CInterfaceDevice) |
| IsPriorityXpsStopCommand | MethodDeclaration | L1647–1650 | bool Drilling.Common.Motion.CMotionController.IsPriorityXpsStopCommand(string) |
| TryParseAxisStatus | MethodDeclaration | L1652–1668 | Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS? Drilling.Common.Motion.CMotionController.TryParseAxisStatus(Drilling.Common.Motion.ST_MOTOR_DATA, string) |
| GetInterfaceData | MethodDeclaration | L1670–1704 | Drilling.Common.Interface.ST_INTERFACE_DATA? Drilling.Common.Motion.CMotionController.GetInterfaceData() |
| ShouldIncludeItem | LocalFunctionStatement | L1677–1680 | bool ShouldIncludeItem(Drilling.Common.Interface.ST_INTERFACE_DATA) |
| SelectNickName | LocalFunctionStatement | L1682–1685 | string SelectNickName(Drilling.Common.Interface.ST_INTERFACE_DATA) |
| MatchesNumber | LocalFunctionStatement | L1693–1696 | bool MatchesNumber(Drilling.Common.Interface.ST_INTERFACE_DATA) |
| SelectNickName2 | LocalFunctionStatement | L1698–1701 | string SelectNickName2(Drilling.Common.Interface.ST_INTERFACE_DATA) |
| ServoOn | EnumMemberDeclaration | L1709–1709 | Drilling.Common.Motion.EN_MOTION_COMMAND.ServoOn |
| ServoOff | EnumMemberDeclaration | L1710–1710 | Drilling.Common.Motion.EN_MOTION_COMMAND.ServoOff |
| Home | EnumMemberDeclaration | L1711–1711 | Drilling.Common.Motion.EN_MOTION_COMMAND.Home |
| MoveAbs | EnumMemberDeclaration | L1712–1712 | Drilling.Common.Motion.EN_MOTION_COMMAND.MoveAbs |
| MoveRel | EnumMemberDeclaration | L1713–1713 | Drilling.Common.Motion.EN_MOTION_COMMAND.MoveRel |
| Stop | EnumMemberDeclaration | L1714–1714 | Drilling.Common.Motion.EN_MOTION_COMMAND.Stop |
| ResetAlarm | EnumMemberDeclaration | L1715–1715 | Drilling.Common.Motion.EN_MOTION_COMMAND.ResetAlarm |
| SetProfile | EnumMemberDeclaration | L1716–1716 | Drilling.Common.Motion.EN_MOTION_COMMAND.SetProfile |
| JogPositive | EnumMemberDeclaration | L1717–1717 | Drilling.Common.Motion.EN_MOTION_COMMAND.JogPositive |
| JogNegative | EnumMemberDeclaration | L1718–1718 | Drilling.Common.Motion.EN_MOTION_COMMAND.JogNegative |
| JogStop | EnumMemberDeclaration | L1719–1719 | Drilling.Common.Motion.EN_MOTION_COMMAND.JogStop |
| Refresh | EnumMemberDeclaration | L1720–1720 | Drilling.Common.Motion.EN_MOTION_COMMAND.Refresh |
| IsOffline | PropertyDeclaration | L1741–1741 | bool Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS.IsOffline |
| get_IsOffline | GetAccessorDeclaration | L1741–1741 | bool Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS.IsOffline.get |
| set_IsOffline | InitAccessorDeclaration | L1741–1741 | void Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS.IsOffline.init |
| LoadAll | MethodDeclaration | L1789–1789 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA> Drilling.Common.Motion.CMotorFileBase.LoadAll(System.Threading.CancellationToken) |
| .ctor | ConstructorDeclaration | L1795–1810 | Drilling.Common.Motion.CTrapezoidalMotion.CTrapezoidalMotion(double, double, double, double?) |
| Distance | PropertyDeclaration | L1812–1812 | double Drilling.Common.Motion.CTrapezoidalMotion.Distance |
| get_Distance | GetAccessorDeclaration | L1812–1812 | double Drilling.Common.Motion.CTrapezoidalMotion.Distance.get |
| PeakSpeed | PropertyDeclaration | L1813–1813 | double Drilling.Common.Motion.CTrapezoidalMotion.PeakSpeed |
| get_PeakSpeed | GetAccessorDeclaration | L1813–1813 | double Drilling.Common.Motion.CTrapezoidalMotion.PeakSpeed.get |
| Acceleration | PropertyDeclaration | L1814–1814 | double Drilling.Common.Motion.CTrapezoidalMotion.Acceleration |
| get_Acceleration | GetAccessorDeclaration | L1814–1814 | double Drilling.Common.Motion.CTrapezoidalMotion.Acceleration.get |
| Deceleration | PropertyDeclaration | L1815–1815 | double Drilling.Common.Motion.CTrapezoidalMotion.Deceleration |
| get_Deceleration | GetAccessorDeclaration | L1815–1815 | double Drilling.Common.Motion.CTrapezoidalMotion.Deceleration.get |
| AccelerationDistance | PropertyDeclaration | L1816–1816 | double Drilling.Common.Motion.CTrapezoidalMotion.AccelerationDistance |
| get_AccelerationDistance | GetAccessorDeclaration | L1816–1816 | double Drilling.Common.Motion.CTrapezoidalMotion.AccelerationDistance.get |
| DecelerationDistance | PropertyDeclaration | L1817–1817 | double Drilling.Common.Motion.CTrapezoidalMotion.DecelerationDistance |
| get_DecelerationDistance | GetAccessorDeclaration | L1817–1817 | double Drilling.Common.Motion.CTrapezoidalMotion.DecelerationDistance.get |
| CruiseDistance | PropertyDeclaration | L1818–1818 | double Drilling.Common.Motion.CTrapezoidalMotion.CruiseDistance |
| get_CruiseDistance | GetAccessorDeclaration | L1818–1818 | double Drilling.Common.Motion.CTrapezoidalMotion.CruiseDistance.get |
| AccelerationTime | PropertyDeclaration | L1819–1819 | double Drilling.Common.Motion.CTrapezoidalMotion.AccelerationTime |
| get_AccelerationTime | GetAccessorDeclaration | L1819–1819 | double Drilling.Common.Motion.CTrapezoidalMotion.AccelerationTime.get |
| CruiseTime | PropertyDeclaration | L1820–1820 | double Drilling.Common.Motion.CTrapezoidalMotion.CruiseTime |
| get_CruiseTime | GetAccessorDeclaration | L1820–1820 | double Drilling.Common.Motion.CTrapezoidalMotion.CruiseTime.get |
| Duration | PropertyDeclaration | L1821–1821 | double Drilling.Common.Motion.CTrapezoidalMotion.Duration |
| get_Duration | GetAccessorDeclaration | L1821–1821 | double Drilling.Common.Motion.CTrapezoidalMotion.Duration.get |
| TimeAt | MethodDeclaration | L1823–1833 | double Drilling.Common.Motion.CTrapezoidalMotion.TimeAt(double) |
| At | MethodDeclaration | L1835–1847 | (double Position, double Speed) Drilling.Common.Motion.CTrapezoidalMotion.At(double) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `DefaultControllerName` · L15–15

[Drilling.Common/Motion/CMotionManager.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L15-L15)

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

[Drilling.Common/Motion/CMotionManager.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L16-L16)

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
| 16 | LoadMotionControllerTypes | resolved | System.Collections.Generic.IReadOnlyDictionary<string, System.Type> Drilling.Common.Motion.CMotionManager.LoadMotionControllerTypes() · Drilling.Common/Motion/CMotionManager.cs:1094 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadMotionControllerTypes() |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: MotionControllerTypes = LoadMotionControllerTypes() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_interfaceManager` · L17–17

[Drilling.Common/Motion/CMotionManager.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.CInterfaceManager? Drilling.Common.Motion.CMotionManager._interfaceManager |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | Drilling.Common.Interface.CInterfaceManager? |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_motors` · L18–18

[Drilling.Common/Motion/CMotionManager.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L18-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA> Drilling.Common.Motion.CMotionManager._motors |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_axisData` · L19–19

[Drilling.Common/Motion/CMotionManager.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.ST_MOTOR_DATA> Drilling.Common.Motion.CMotionManager._axisData |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.ST_MOTOR_DATA> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_axes` · L20–20

[Drilling.Common/Motion/CMotionManager.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L20-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE> Drilling.Common.Motion.CMotionManager._axes |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_io` · L21–21

[Drilling.Common/Motion/CMotionManager.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L21-L21)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionManager.ST_IO_STATE> Drilling.Common.Motion.CMotionManager._io |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionManager.ST_IO_STATE> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_controllers` · L22–22

[Drilling.Common/Motion/CMotionManager.cs:22–22](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L22-L22)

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

[Drilling.Common/Motion/CMotionManager.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L23-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CMotionManager._simulationMode |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L24–26

[Drilling.Common/Motion/CMotionManager.cs:24–26](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L24-L26)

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

[Drilling.Common/Motion/CMotionManager.cs:28–71](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L28-L71)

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
| [Drilling.Common/Managers/CManager.cs:114–114](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Managers/CManager.cs#L114-L114) | new CMotionManager | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 32 | NormalizeMotors | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA> Drilling.Common.Motion.CMotionManager.NormalizeMotors(System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA>?) · Drilling.Common/Motion/CMotionManager.cs:872 |
| 43 | _motors.Where(IsUse).ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.ST_MOTOR_DATA> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_DATA>.ToDictionary<Drilling.Common.Motion.ST_MOTOR_DATA, string>(System.Func<Drilling.Common.Motion.ST_MOTOR_DATA, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 43 | _motors.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_DATA> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_DATA>.Where<Drilling.Common.Motion.ST_MOTOR_DATA>(System.Func<Drilling.Common.Motion.ST_MOTOR_DATA, bool>) |
| 44 | CreateAxes | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE> Drilling.Common.Motion.CMotionManager.CreateAxes(System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA>) · Drilling.Common/Motion/CMotionManager.cs:883 |
| 45 | CreateIo | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionManager.ST_IO_STATE> Drilling.Common.Motion.CMotionManager.CreateIo(System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_IO_DATA>?) · Drilling.Common/Motion/CMotionManager.cs:1054 |
| 61 | _axisData.Values.Select(SelectAxisControllerRequest).Concat(_io.Values.Select(SelectIoControllerRequest)).GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, (string DevType, int DevNo)>> System.Collections.Generic.IEnumerable<(string DevType, int DevNo)>.GroupBy<(string DevType, int DevNo), string>(System.Func<(string DevType, int DevNo), string>) |
| 61 | _axisData.Values.Select(SelectAxisControllerRequest).Concat | resolved | System.Collections.Generic.IEnumerable<(string DevType, int DevNo)> System.Collections.Generic.IEnumerable<(string DevType, int DevNo)>.Concat<(string DevType, int DevNo)>(System.Collections.Generic.IEnumerable<(string DevType, int DevNo)>) |
| 61 | _axisData.Values.Select | resolved | System.Collections.Generic.IEnumerable<(string DevType, int DevNo)> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_DATA>.Select<Drilling.Common.Motion.ST_MOTOR_DATA, (string DevType, int DevNo)>(System.Func<Drilling.Common.Motion.ST_MOTOR_DATA, (string DevType, int DevNo)>) |
| 61 | _io.Values.Select | resolved | System.Collections.Generic.IEnumerable<(string DevType, int DevNo)> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CMotionManager.ST_IO_STATE>.Select<Drilling.Common.Motion.CMotionManager.ST_IO_STATE, (string DevType, int DevNo)>(System.Func<Drilling.Common.Motion.CMotionManager.ST_IO_STATE, (string DevType, int DevNo)>) |
| 64 | group.First | resolved | (string DevType, int DevNo) System.Collections.Generic.IEnumerable<(string DevType, int DevNo)>.First<(string DevType, int DevNo)>() |
| 65 | CreateMotionController | resolved | Drilling.Common.Motion.CMotionController? Drilling.Common.Motion.CMotionManager.CreateMotionController(string, int) · Drilling.Common/Motion/CMotionManager.cs:696 |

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

[Drilling.Common/Motion/CMotionManager.cs:33–36](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L33-L36)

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

[Drilling.Common/Motion/CMotionManager.cs:38–41](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L38-L41)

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
| 40 | NormalizeAxisId | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeAxisId(string) · Drilling.Common/Motion/CMotionManager.cs:972 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxisId(axis.Name) |
| 40 | return | 호출자에게 값 또는 제어를 반환합니다: return NormalizeAxisId(axis.Name); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectAxisControllerRequest` · L46–49

[Drilling.Common/Motion/CMotionManager.cs:46–49](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L46-L49)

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

[Drilling.Common/Motion/CMotionManager.cs:51–54](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L51-L54)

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

[Drilling.Common/Motion/CMotionManager.cs:56–59](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L56-L59)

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
| 58 | GetControllerKey | resolved | string Drilling.Common.Motion.CMotionManager.GetControllerKey(string, int) · Drilling.Common/Motion/CMotionManager.cs:1089 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetControllerKey(item.DevType, item.DevNo) |
| 58 | return | 호출자에게 값 또는 제어를 반환합니다: return GetControllerKey(item.DevType, item.DevNo); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsSimulation` · L73–84

[Drilling.Common/Motion/CMotionManager.cs:73–84](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L73-L84)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CMotionManager.IsSimulation |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsSimulation` · L75–83

[Drilling.Common/Motion/CMotionManager.cs:75–83](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L75-L83)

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

[Drilling.Common/Motion/CMotionManager.cs:77–80](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L77-L80)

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
| 79 | controller.IsSimulation | resolved | bool Drilling.Common.Motion.CMotionController.IsSimulation() · Drilling.Common/Motion/CMotionManager.cs:1437 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.IsSimulation() |
| 79 | return | 호출자에게 값 또는 제어를 반환합니다: return controller.IsSimulation(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetSimulationMode` · L86–94

[Drilling.Common/Motion/CMotionManager.cs:86–94](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L86-L94)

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
| [Drilling.Common/Managers/CManager.cs:202–202](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Managers/CManager.cs#L202-L202) | _motionManager.SetSimulationMode | False |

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

[Drilling.Common/Motion/CMotionManager.cs:96–124](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L96-L124)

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
| [Drilling.Common/Managers/CManager.cs:220–220](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Managers/CManager.cs#L220-L220) | _motionManager.Initialize | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 98 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 104 | _axisData.Values.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.Common.Motion.ST_MOTOR_DATA>> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_DATA>.GroupBy<Drilling.Common.Motion.ST_MOTOR_DATA, string>(System.Func<Drilling.Common.Motion.ST_MOTOR_DATA, string>) |
| 111 | group.First | resolved | Drilling.Common.Motion.ST_MOTOR_DATA System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_DATA>.First<Drilling.Common.Motion.ST_MOTOR_DATA>() |
| 112 | _controllers.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionController>.TryGetValue(string, out Drilling.Common.Motion.CMotionController) |
| 114 | CreateMotionControllerNotRegisteredException | resolved | System.InvalidOperationException Drilling.Common.Motion.CMotionManager.CreateMotionControllerNotRegisteredException(string, int) · Drilling.Common/Motion/CMotionManager.cs:1104 |
| 117 | controller.IsSimulation | resolved | bool Drilling.Common.Motion.CMotionController.IsSimulation() · Drilling.Common/Motion/CMotionManager.cs:1437 |
| 122 | controller.Initialize | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionController.Initialize(System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA>, System.Threading.CancellationToken) · Drilling.Common/Motion/CMotionManager.cs:1445 |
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

[Drilling.Common/Motion/CMotionManager.cs:99–102](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L99-L102)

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
| 101 | GetControllerKey | resolved | string Drilling.Common.Motion.CMotionManager.GetControllerKey(string, int) · Drilling.Common/Motion/CMotionManager.cs:1089 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetControllerKey(axis.DevType, axis.DevNo) |
| 101 | return | 호출자에게 값 또는 제어를 반환합니다: return GetControllerKey(axis.DevType, axis.DevNo); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Destroy` · L126–133

[Drilling.Common/Motion/CMotionManager.cs:126–133](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L126-L133)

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
| [Drilling.Common/Managers/CManager.cs:241–241](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Managers/CManager.cs#L241-L241) | _motionManager.Destroy | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 128 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 131 | controller.Destroy | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionController.Destroy(System.Threading.CancellationToken) · Drilling.Common/Motion/CMotionManager.cs:1460 |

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

[Drilling.Common/Motion/CMotionManager.cs:135–144](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L135-L144)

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
| [Drilling.Common/Motion/CMotionManager.cs:149–149](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L149-L149) | RefreshStatus | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 137 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 143 | RefreshAxisStatus | resolved | void Drilling.Common.Motion.CMotionManager.RefreshAxisStatus(System.Threading.CancellationToken) · Drilling.Common/Motion/CMotionManager.cs:577 |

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

[Drilling.Common/Motion/CMotionManager.cs:146–151](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L146-L151)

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
| [Drilling.Common/Motion/CMotionManager.cs:236–236](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L236-L236) | GetAxisStatus | False |
| [Drilling.Common/Station/CStationProcess.cs:1405–1405](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Station/CStationProcess.cs#L1405-L1405) | _motionManager.GetAxisStatus | False |
| [Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs:188–188](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMonitorStatusPollingService.cs#L188-L188) | motionManager.GetAxisStatus | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 148 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 149 | RefreshStatus | resolved | void Drilling.Common.Motion.CMotionManager.RefreshStatus(System.Threading.CancellationToken) · Drilling.Common/Motion/CMotionManager.cs:135 |
| 150 | GetCachedAxisStatus | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS> Drilling.Common.Motion.CMotionManager.GetCachedAxisStatus() · Drilling.Common/Motion/CMotionManager.cs:184 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshStatus(cancellationToken) |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetCachedAxisStatus() |
| 150 | return | 호출자에게 값 또는 제어를 반환합니다: return GetCachedAxisStatus(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetAxisStatusAsync` · L153–172

[Drilling.Common/Motion/CMotionManager.cs:153–172](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L153-L172)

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
| 158 | GetControllerKey | resolved | string Drilling.Common.Motion.CMotionManager.GetControllerKey(string, int) · Drilling.Common/Motion/CMotionManager.cs:1089 |
| 158 | controller.IsSimulation | resolved | bool Drilling.Common.Motion.CMotionController.IsSimulation() · Drilling.Common/Motion/CMotionManager.cs:1437 |
| 162 | ApplyPolledAxisStatus | resolved | void Drilling.Common.Motion.CMotionManager.ApplyPolledAxisStatus(Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.CMotionController, Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?) · Drilling.Common/Motion/CMotionManager.cs:597 |
| 162 | controller.ReadAxisStatusAsync(axisData, cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?> System.Threading.Tasks.Task<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?>.ConfigureAwait(bool) |
| 162 | controller.ReadAxisStatusAsync | resolved | System.Threading.Tasks.Task<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?> Drilling.Common.Motion.CMotionController.ReadAxisStatusAsync(Drilling.Common.Motion.ST_MOTOR_DATA, System.Threading.CancellationToken) · Drilling.Common/Motion/CMotionManager.cs:1493 |
| 166 | MarkAxisAlarm | resolved | void Drilling.Common.Motion.CMotionManager.MarkAxisAlarm(string) · Drilling.Common/Motion/CMotionManager.cs:687 |
| 170 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 171 | GetCachedAxisStatus | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS> Drilling.Common.Motion.CMotionManager.GetCachedAxisStatus() · Drilling.Common/Motion/CMotionManager.cs:184 |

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

### MethodDeclaration `GetXpsProfileLimits` · L175–182

[Drilling.Common/Motion/CMotionManager.cs:175–182](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L175-L182)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (double Speed, double Acceleration) Drilling.Common.Motion.CMotionManager.GetXpsProfileLimits(string) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | (double Speed, double Acceleration) |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axisId | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:109–109](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs#L109-L109) | _motionManager.GetXpsProfileLimits | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:117–117](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs#L117-L117) | _motionManager.GetXpsProfileLimits | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 177 | _axisData.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.ST_MOTOR_DATA>.TryGetValue(string, out Drilling.Common.Motion.ST_MOTOR_DATA) |
| 177 | NormalizeAxisId | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeAxisId(string) · Drilling.Common/Motion/CMotionManager.cs:972 |
| 180 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 181 | double.IsFinite | resolved | bool double.IsFinite(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axisData.TryGetValue(NormalizeAxisId(axisId), out var axis) |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxisId(axisId) |
| 178 | local-declaration | 지역 변수를 선언합니다: var speed = axis?.MaxVel ?? 0; |
| 178 | variable-initializer | 변수의 초기값을 지정합니다: speed = axis?.MaxVel ?? 0 |
| 179 | local-declaration | 지역 변수를 선언합니다: var acceleration = axis?.MaxAcc ?? 0; |
| 179 | variable-initializer | 변수의 초기값을 지정합니다: acceleration = axis?.MaxAcc ?? 0 |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(speed) |
| 180 | conditional-expression | 조건에 따라 결과식을 선택합니다: double.IsFinite(speed) && speed > 0 ? speed : 0.5 |
| 180 | return | 호출자에게 값 또는 제어를 반환합니다: return (double.IsFinite(speed) && speed > 0 ? speed : 0.5, double.IsFinite(acceleration) && acceleration > 0 ? acceleration : 1.0); |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(acceleration) |
| 181 | conditional-expression | 조건에 따라 결과식을 선택합니다: double.IsFinite(acceleration) && acceleration > 0 ? acceleration : 1.0 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetCachedAxisStatus` · L184–215

[Drilling.Common/Motion/CMotionManager.cs:184–215](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L184-L215)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS> Drilling.Common.Motion.CMotionManager.GetCachedAxisStatus() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:150–150](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L150-L150) | GetCachedAxisStatus | False |
| [Drilling.Common/Motion/CMotionManager.cs:171–171](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L171-L171) | GetCachedAxisStatus | False |
| [Drilling.Common/Station/CStationProcess.cs:1405–1405](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Station/CStationProcess.cs#L1405-L1405) | _motionManager.GetCachedAxisStatus | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:1243–1243](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L1243-L1243) | _motionManager.GetCachedAxisStatus | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 186 | UpdateSimulatedAxisPositions | resolved | void Drilling.Common.Motion.CMotionManager.UpdateSimulatedAxisPositions() · Drilling.Common/Motion/CMotionManager.cs:629 |
| 213 | _axes.Values.OrderBy(SelectDisplayOrder).Select(BuildMotor).ToArray | resolved | Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS[] System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS>.ToArray<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS>() |
| 213 | _axes.Values.OrderBy(SelectDisplayOrder).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE>.Select<Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE, Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS>(System.Func<Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE, Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS>) |
| 213 | _axes.Values.OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE>.OrderBy<Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE, int>(System.Func<Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE, int>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateSimulatedAxisPositions() |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axes.Values.OrderBy(SelectDisplayOrder).Select(BuildMotor).ToArray() |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axes.Values.OrderBy(SelectDisplayOrder).Select(BuildMotor) |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axes.Values.OrderBy(SelectDisplayOrder) |
| 213 | local-declaration | 지역 변수를 선언합니다: var axes = _axes.Values.OrderBy(SelectDisplayOrder).Select(BuildMotor).ToArray(); |
| 213 | variable-initializer | 변수의 초기값을 지정합니다: axes = _axes.Values.OrderBy(SelectDisplayOrder).Select(BuildMotor).ToArray() |
| 214 | return | 호출자에게 값 또는 제어를 반환합니다: return axes; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectDisplayOrder` · L187–190

[Drilling.Common/Motion/CMotionManager.cs:187–190](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L187-L190)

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
| 189 | return | 호출자에게 값 또는 제어를 반환합니다: return axis.DisplayOrder; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `BuildMotor` · L192–211

[Drilling.Common/Motion/CMotionManager.cs:192–211](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L192-L211)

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
| 194 | _axisData.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.ST_MOTOR_DATA>.TryGetValue(string, out Drilling.Common.Motion.ST_MOTOR_DATA) |
| 194 | IsAxisSimulation | resolved | bool Drilling.Common.Motion.CMotionManager.IsAxisSimulation(Drilling.Common.Motion.ST_MOTOR_DATA) · Drilling.Common/Motion/CMotionManager.cs:549 |
| 195 | _controllers.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionController>.TryGetValue(string, out Drilling.Common.Motion.CMotionController) |
| 195 | GetControllerKey | resolved | string Drilling.Common.Motion.CMotionManager.GetControllerKey(string, int) · Drilling.Common/Motion/CMotionManager.cs:1089 |
| 195 | controller.IsStatusConnected | resolved | bool Drilling.Common.Motion.CMotionController.IsStatusConnected() · Drilling.Common/Motion/CMotionManager.cs:1443 |
| 196 | new ST_MOTOR_AXIS_STATUS | resolved | Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS.ST_MOTOR_AXIS_STATUS(string, string, double, double, double, bool, bool, bool, bool, bool, double, double, int) · Drilling.Common/Motion/CMotionManager.cs:1725 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axisData.TryGetValue(axis.AxisId, out var data) |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsAxisSimulation(data) |
| 194 | local-declaration | 지역 변수를 선언합니다: var offline = _axisData.TryGetValue(axis.AxisId, out var data) && !IsAxisSimulation(data) && (axis.StatusOffline &#124;&#124; !_controllers.TryGetValue(GetControllerKey(data.DevType, data.DevNo), out var controller) &#124;&#124; !controller.IsStatusC |
| 194 | variable-initializer | 변수의 초기값을 지정합니다: offline = _axisData.TryGetValue(axis.AxisId, out var data) && !IsAxisSimulation(data) && (axis.StatusOffline &#124;&#124; !_controllers.TryGetValue(GetControllerKey(data.DevType, data.DevNo), out var controller) &#124;&#124; !controller.IsStatusConne |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _controllers.TryGetValue(GetControllerKey(data.DevType, data.DevNo), out var controller) |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetControllerKey(data.DevType, data.DevNo) |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.IsStatusConnected() |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MOTOR_AXIS_STATUS( axis.AxisId, axis.Name, axis.CurrentPosition, axis.TargetPosition, axis.CommandPosition, !offline && axis.ServoOn, !offline && axis.HomeCompleted, axis.LimitPlusOn, axis.LimitMinusOn, offline &#124;&#124;… |
| 196 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_MOTOR_AXIS_STATUS( axis.AxisId, axis.Name, axis.CurrentPosition, axis.TargetPosition, axis.CommandPosition, !offline && axis.ServoOn, !offline && axis.HomeCompleted, axis.LimitPlusOn, axis.LimitMinusOn, offline &#124;&#124; ax |
| 207 | conditional-expression | 조건에 따라 결과식을 선택합니다: offline ? 0 : axis.FeedbackVelocity |
| 208 | conditional-expression | 조건에 따라 결과식을 선택합니다: offline ? 0 : axis.FeedbackAcceleration |
| 210 | assignment | 값을 대상에 대입합니다: IsOffline = offline |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetIoStatus` · L217–232

[Drilling.Common/Motion/CMotionManager.cs:217–232](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L217-L232)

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
| 219 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 230 | _io.Values.OrderBy(SelectDisplayOrder).Select(BuildIo).ToArray | resolved | Drilling.Common.Motion.ST_IO_STATUS[] System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_IO_STATUS>.ToArray<Drilling.Common.Motion.ST_IO_STATUS>() |
| 230 | _io.Values.OrderBy(SelectDisplayOrder).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_IO_STATUS> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CMotionManager.ST_IO_STATE>.Select<Drilling.Common.Motion.CMotionManager.ST_IO_STATE, Drilling.Common.Motion.ST_IO_STATUS>(System.Func<Drilling.Common.Motion.CMotionManager.ST_IO_STATE, Drilling.Common.Motion.ST_IO_STATUS>) |
| 230 | _io.Values.OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Motion.CMotionManager.ST_IO_STATE> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CMotionManager.ST_IO_STATE>.OrderBy<Drilling.Common.Motion.CMotionManager.ST_IO_STATE, int>(System.Func<Drilling.Common.Motion.CMotionManager.ST_IO_STATE, int>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 230 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _io.Values.OrderBy(SelectDisplayOrder).Select(BuildIo).ToArray() |
| 230 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _io.Values.OrderBy(SelectDisplayOrder).Select(BuildIo) |
| 230 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _io.Values.OrderBy(SelectDisplayOrder) |
| 230 | local-declaration | 지역 변수를 선언합니다: var io = _io.Values.OrderBy(SelectDisplayOrder).Select(BuildIo).ToArray(); |
| 230 | variable-initializer | 변수의 초기값을 지정합니다: io = _io.Values.OrderBy(SelectDisplayOrder).Select(BuildIo).ToArray() |
| 231 | return | 호출자에게 값 또는 제어를 반환합니다: return io; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectDisplayOrder` · L220–223

[Drilling.Common/Motion/CMotionManager.cs:220–223](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L220-L223)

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
| 222 | return | 호출자에게 값 또는 제어를 반환합니다: return channel.DisplayOrder; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `BuildIo` · L225–228

[Drilling.Common/Motion/CMotionManager.cs:225–228](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L225-L228)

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
| 227 | new ST_IO_STATUS | resolved | Drilling.Common.Motion.ST_IO_STATUS.ST_IO_STATUS(string, string, string, bool, bool) · Drilling.Common/Motion/CMotionManager.cs:1723 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_IO_STATUS(channel.Id, channel.Address, channel.Name, channel.IsOn, channel.IsOutput) |
| 227 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_IO_STATUS(channel.Id, channel.Address, channel.Name, channel.IsOn, channel.IsOutput); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetStationStatus` · L234–290

[Drilling.Common/Motion/CMotionManager.cs:234–290](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L234-L290)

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
| 236 | GetAxisStatus | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS> Drilling.Common.Motion.CMotionManager.GetAxisStatus(System.Threading.CancellationToken) · Drilling.Common/Motion/CMotionManager.cs:146 |
| 242 | axes.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS>.ToDictionary<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS, string>(System.Func<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 289 | _axisData.Values.GroupBy(SelectValue).OrderBy(SelectKey, StringComparer.OrdinalIgnoreCase).Select(BuildMOTION_STATION_STATUS).ToArray | resolved | Drilling.Common.Motion.ST_MOTION_STATION_STATUS[] System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTION_STATION_STATUS>.ToArray<Drilling.Common.Motion.ST_MOTION_STATION_STATUS>() |
| 289 | _axisData.Values.GroupBy(SelectValue).OrderBy(SelectKey, StringComparer.OrdinalIgnoreCase).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTION_STATION_STATUS> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.Common.Motion.ST_MOTOR_DATA>>.Select<System.Linq.IGrouping<string, Drilling.Common.Motion.ST_MOTOR_DATA>, Drilling.Common.Motion.ST_MOTION_STATION_STATUS>(System.Func<System.Linq.IGrouping<string, Drilling.Common.Motion.ST_MOTOR_DATA>, Drilling.Common.Motion.ST_MOTION_STATION_STATUS>) |
| 289 | _axisData.Values.GroupBy(SelectValue).OrderBy | resolved | System.Linq.IOrderedEnumerable<System.Linq.IGrouping<string, Drilling.Common.Motion.ST_MOTOR_DATA>> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.Common.Motion.ST_MOTOR_DATA>>.OrderBy<System.Linq.IGrouping<string, Drilling.Common.Motion.ST_MOTOR_DATA>, string>(System.Func<System.Linq.IGrouping<string, Drilling.Common.Motion.ST_MOTOR_DATA>, string>, System.Collections.Generic.IComparer<string>?) |
| 289 | _axisData.Values.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.Common.Motion.ST_MOTOR_DATA>> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_DATA>.GroupBy<Drilling.Common.Motion.ST_MOTOR_DATA, string>(System.Func<Drilling.Common.Motion.ST_MOTOR_DATA, string>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetAxisStatus(cancellationToken) |
| 236 | local-declaration | 지역 변수를 선언합니다: var axes = GetAxisStatus(cancellationToken); |
| 236 | variable-initializer | 변수의 초기값을 지정합니다: axes = GetAxisStatus(cancellationToken) |
| 242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: axes.ToDictionary(SelectAxisId, StringComparer.OrdinalIgnoreCase) |
| 242 | local-declaration | 지역 변수를 선언합니다: var statusMap = axes.ToDictionary(SelectAxisId, StringComparer.OrdinalIgnoreCase); |
| 242 | variable-initializer | 변수의 초기값을 지정합니다: statusMap = axes.ToDictionary(SelectAxisId, StringComparer.OrdinalIgnoreCase) |
| 289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axisData.Values.GroupBy(SelectValue).OrderBy(SelectKey, StringComparer.OrdinalIgnoreCase).Select(BuildMOTION_STATION_STATUS).ToArray() |
| 289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axisData.Values.GroupBy(SelectValue).OrderBy(SelectKey, StringComparer.OrdinalIgnoreCase).Select(BuildMOTION_STATION_STATUS) |
| 289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axisData.Values.GroupBy(SelectValue).OrderBy(SelectKey, StringComparer.OrdinalIgnoreCase) |
| 289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axisData.Values.GroupBy(SelectValue) |
| 289 | return | 호출자에게 값 또는 제어를 반환합니다: return _axisData.Values.GroupBy(SelectValue).OrderBy(SelectKey, StringComparer.OrdinalIgnoreCase).Select(BuildMOTION_STATION_STATUS).ToArray(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectAxisId` · L237–240

[Drilling.Common/Motion/CMotionManager.cs:237–240](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L237-L240)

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
| 239 | return | 호출자에게 값 또는 제어를 반환합니다: return axis.AxisId; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectValue` · L243–246

[Drilling.Common/Motion/CMotionManager.cs:243–246](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L243-L246)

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
| 245 | NormalizeStationName | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeStationName(string) · Drilling.Common/Motion/CMotionManager.cs:1084 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeStationName(axis.StationName) |
| 245 | return | 호출자에게 값 또는 제어를 반환합니다: return NormalizeStationName(axis.StationName); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectKey` · L248–251

[Drilling.Common/Motion/CMotionManager.cs:248–251](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L248-L251)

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
| 250 | return | 호출자에게 값 또는 제어를 반환합니다: return group.Key; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectMotor` · L253–256

[Drilling.Common/Motion/CMotionManager.cs:253–256](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L253-L256)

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
| 255 | statusMap.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS>.TryGetValue(string, out Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS) |
| 255 | NormalizeAxisId | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeAxisId(string) · Drilling.Common/Motion/CMotionManager.cs:972 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 255 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: statusMap.TryGetValue(NormalizeAxisId(axis.Name), out var status) |
| 255 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxisId(axis.Name) |
| 255 | conditional-expression | 조건에 따라 결과식을 선택합니다: statusMap.TryGetValue(NormalizeAxisId(axis.Name), out var status) ? status : null |
| 255 | return | 호출자에게 값 또는 제어를 반환합니다: return statusMap.TryGetValue(NormalizeAxisId(axis.Name), out var status) ? status : null; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `MatchesMotor` · L258–261

[Drilling.Common/Motion/CMotionManager.cs:258–261](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L258-L261)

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
| 260 | return | 호출자에게 값 또는 제어를 반환합니다: return status is not null; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectAxisId2` · L263–266

[Drilling.Common/Motion/CMotionManager.cs:263–266](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L263-L266)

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
| 265 | return | 호출자에게 값 또는 제어를 반환합니다: return status.AxisId; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectSystem` · L268–271

[Drilling.Common/Motion/CMotionManager.cs:268–271](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L268-L271)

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
| 270 | return | 호출자에게 값 또는 제어를 반환합니다: return axis.System; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `MatchesItem` · L273–276

[Drilling.Common/Motion/CMotionManager.cs:273–276](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L273-L276)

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
| 275 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 275 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(system) |
| 275 | return | 호출자에게 값 또는 제어를 반환합니다: return !string.IsNullOrWhiteSpace(system); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `IsAlarmOn` · L278–281

[Drilling.Common/Motion/CMotionManager.cs:278–281](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L278-L281)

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
| 280 | return | 호출자에게 값 또는 제어를 반환합니다: return axis.AlarmOn; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `BuildMOTION_STATION_STATUS` · L283–287

[Drilling.Common/Motion/CMotionManager.cs:283–287](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L283-L287)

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
| 285 | group.Select(SelectMotor).Where(MatchesMotor).Cast<ST_MOTOR_AXIS_STATUS>().OrderBy(SelectAxisId2, StringComparer.OrdinalIgnoreCase).ToArray | resolved | Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS[] System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS>.ToArray<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS>() |
| 285 | group.Select(SelectMotor).Where(MatchesMotor).Cast<ST_MOTOR_AXIS_STATUS>().OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS>.OrderBy<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS, string>(System.Func<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS, string>, System.Collections.Generic.IComparer<string>?) |
| 285 | group.Select(SelectMotor).Where(MatchesMotor).Cast<ST_MOTOR_AXIS_STATUS> | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS> System.Collections.IEnumerable.Cast<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS>() |
| 285 | group.Select(SelectMotor).Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?>.Where<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?>(System.Func<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?, bool>) |
| 285 | group.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_DATA>.Select<Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?>(System.Func<Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?>) |
| 286 | new ST_MOTION_STATION_STATUS | resolved | Drilling.Common.Motion.ST_MOTION_STATION_STATUS.ST_MOTION_STATION_STATUS(string, string, bool, System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS>) · Drilling.Common/Motion/CMotionManager.cs:1784 |
| 286 | group.Select(SelectSystem).FirstOrDefault | resolved | string? System.Collections.Generic.IEnumerable<string>.FirstOrDefault<string>(System.Func<string, bool>) |
| 286 | group.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_DATA>.Select<Drilling.Common.Motion.ST_MOTOR_DATA, string>(System.Func<Drilling.Common.Motion.ST_MOTOR_DATA, string>) |
| 286 | stationAxes.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS>.Any<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS>(System.Func<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 285 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(SelectMotor).Where(MatchesMotor).Cast<ST_MOTOR_AXIS_STATUS>().OrderBy(SelectAxisId2, StringComparer.OrdinalIgnoreCase).ToArray() |
| 285 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(SelectMotor).Where(MatchesMotor).Cast<ST_MOTOR_AXIS_STATUS>().OrderBy(SelectAxisId2, StringComparer.OrdinalIgnoreCase) |
| 285 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(SelectMotor).Where(MatchesMotor).Cast<ST_MOTOR_AXIS_STATUS>() |
| 285 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(SelectMotor).Where(MatchesMotor) |
| 285 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(SelectMotor) |
| 285 | local-declaration | 지역 변수를 선언합니다: var stationAxes = group.Select(SelectMotor).Where(MatchesMotor).Cast<ST_MOTOR_AXIS_STATUS>().OrderBy(SelectAxisId2, StringComparer.OrdinalIgnoreCase).ToArray(); |
| 285 | variable-initializer | 변수의 초기값을 지정합니다: stationAxes = group.Select(SelectMotor).Where(MatchesMotor).Cast<ST_MOTOR_AXIS_STATUS>().OrderBy(SelectAxisId2, StringComparer.OrdinalIgnoreCase).ToArray() |
| 286 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MOTION_STATION_STATUS(group.Key, group.Select(SelectSystem).FirstOrDefault(MatchesItem) ?? "", stationAxes.Any(IsAlarmOn), stationAxes) |
| 286 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(SelectSystem).FirstOrDefault(MatchesItem) |
| 286 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(SelectSystem) |
| 286 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stationAxes.Any(IsAlarmOn) |
| 286 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_MOTION_STATION_STATUS(group.Key, group.Select(SelectSystem).FirstOrDefault(MatchesItem) ?? "", stationAxes.Any(IsAlarmOn), stationAxes); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetControllerStatus` · L292–330

[Drilling.Common/Motion/CMotionManager.cs:292–330](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L292-L330)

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
| 294 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 328 | _axisData.Values.GroupBy(SelectValue, StringComparer.OrdinalIgnoreCase).Select(BuildMOTION_CONTROLLER_STATUS).OrderBy(SelectDevType, StringComparer.OrdinalIgnoreCase).ThenBy(SelectDevNo).ToArray | resolved | Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS[] System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS>.ToArray<Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS>() |
| 328 | _axisData.Values.GroupBy(SelectValue, StringComparer.OrdinalIgnoreCase).Select(BuildMOTION_CONTROLLER_STATUS).OrderBy(SelectDevType, StringComparer.OrdinalIgnoreCase).ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS> System.Linq.IOrderedEnumerable<Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS>.ThenBy<Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS, int>(System.Func<Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS, int>) |
| 328 | _axisData.Values.GroupBy(SelectValue, StringComparer.OrdinalIgnoreCase).Select(BuildMOTION_CONTROLLER_STATUS).OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS>.OrderBy<Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS, string>(System.Func<Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS, string>, System.Collections.Generic.IComparer<string>?) |
| 328 | _axisData.Values.GroupBy(SelectValue, StringComparer.OrdinalIgnoreCase).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.Common.Motion.ST_MOTOR_DATA>>.Select<System.Linq.IGrouping<string, Drilling.Common.Motion.ST_MOTOR_DATA>, Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS>(System.Func<System.Linq.IGrouping<string, Drilling.Common.Motion.ST_MOTOR_DATA>, Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS>) |
| 328 | _axisData.Values.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.Common.Motion.ST_MOTOR_DATA>> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_DATA>.GroupBy<Drilling.Common.Motion.ST_MOTOR_DATA, string>(System.Func<Drilling.Common.Motion.ST_MOTOR_DATA, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 329 | Task.FromResult<IReadOnlyList<ST_MOTION_CONTROLLER_STATUS>> | resolved | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS>> System.Threading.Tasks.Task.FromResult<System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS>>(System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 294 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axisData.Values.GroupBy(SelectValue, StringComparer.OrdinalIgnoreCase).Select(BuildMOTION_CONTROLLER_STATUS).OrderBy(SelectDevType, StringComparer.OrdinalIgnoreCase).ThenBy(SelectDevNo).ToArray() |
| 328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axisData.Values.GroupBy(SelectValue, StringComparer.OrdinalIgnoreCase).Select(BuildMOTION_CONTROLLER_STATUS).OrderBy(SelectDevType, StringComparer.OrdinalIgnoreCase).ThenBy(SelectDevNo) |
| 328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axisData.Values.GroupBy(SelectValue, StringComparer.OrdinalIgnoreCase).Select(BuildMOTION_CONTROLLER_STATUS).OrderBy(SelectDevType, StringComparer.OrdinalIgnoreCase) |
| 328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axisData.Values.GroupBy(SelectValue, StringComparer.OrdinalIgnoreCase).Select(BuildMOTION_CONTROLLER_STATUS) |
| 328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axisData.Values.GroupBy(SelectValue, StringComparer.OrdinalIgnoreCase) |
| 328 | local-declaration | 지역 변수를 선언합니다: var status = _axisData.Values.GroupBy(SelectValue, StringComparer.OrdinalIgnoreCase).Select(BuildMOTION_CONTROLLER_STATUS).OrderBy(SelectDevType, StringComparer.OrdinalIgnoreCase).ThenBy(SelectDevNo).ToArray(); |
| 328 | variable-initializer | 변수의 초기값을 지정합니다: status = _axisData.Values.GroupBy(SelectValue, StringComparer.OrdinalIgnoreCase).Select(BuildMOTION_CONTROLLER_STATUS).OrderBy(SelectDevType, StringComparer.OrdinalIgnoreCase).ThenBy(SelectDevNo).ToArray() |
| 329 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.FromResult<IReadOnlyList<ST_MOTION_CONTROLLER_STATUS>>(status) |
| 329 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.FromResult<IReadOnlyList<ST_MOTION_CONTROLLER_STATUS>>(status); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectValue` · L295–298

[Drilling.Common/Motion/CMotionManager.cs:295–298](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L295-L298)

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
| 297 | GetControllerKey | resolved | string Drilling.Common.Motion.CMotionManager.GetControllerKey(string, int) · Drilling.Common/Motion/CMotionManager.cs:1089 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 297 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetControllerKey(axis.DevType, axis.DevNo) |
| 297 | return | 호출자에게 값 또는 제어를 반환합니다: return GetControllerKey(axis.DevType, axis.DevNo); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectItem` · L300–303

[Drilling.Common/Motion/CMotionManager.cs:300–303](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L300-L303)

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
| 302 | NormalizeAxisId | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeAxisId(string) · Drilling.Common/Motion/CMotionManager.cs:972 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxisId(axis.Name) |
| 302 | return | 호출자에게 값 또는 제어를 반환합니다: return NormalizeAxisId(axis.Name); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectAxis` · L305–308

[Drilling.Common/Motion/CMotionManager.cs:305–308](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L305-L308)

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
| 307 | return | 호출자에게 값 또는 제어를 반환합니다: return axis; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `BuildMOTION_CONTROLLER_STATUS` · L310–316

[Drilling.Common/Motion/CMotionManager.cs:310–316](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L310-L316)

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
| 312 | group.First | resolved | Drilling.Common.Motion.ST_MOTOR_DATA System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_DATA>.First<Drilling.Common.Motion.ST_MOTOR_DATA>() |
| 313 | _controllers.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionController>.TryGetValue(string, out Drilling.Common.Motion.CMotionController) |
| 314 | group.Select(SelectItem).OrderBy(SelectAxis, StringComparer.OrdinalIgnoreCase).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 314 | group.Select(SelectItem).OrderBy | resolved | System.Linq.IOrderedEnumerable<string> System.Collections.Generic.IEnumerable<string>.OrderBy<string, string>(System.Func<string, string>, System.Collections.Generic.IComparer<string>?) |
| 314 | group.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_DATA>.Select<Drilling.Common.Motion.ST_MOTOR_DATA, string>(System.Func<Drilling.Common.Motion.ST_MOTOR_DATA, string>) |
| 315 | new ST_MOTION_CONTROLLER_STATUS | resolved | Drilling.Common.Motion.ST_MOTION_CONTROLLER_STATUS.ST_MOTION_CONTROLLER_STATUS(string, int, bool, bool, int, System.Collections.Generic.IReadOnlyList<string>) · Drilling.Common/Motion/CMotionManager.cs:1785 |
| 315 | NormalizeControllerName | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeControllerName(string) · Drilling.Common/Motion/CMotionManager.cs:1109 |
| 315 | .IsSimulation | resolved | bool Drilling.Common.Motion.CMotionController.IsSimulation() · Drilling.Common/Motion/CMotionManager.cs:1437 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 312 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.First() |
| 312 | local-declaration | 지역 변수를 선언합니다: var first = group.First(); |
| 312 | variable-initializer | 변수의 초기값을 지정합니다: first = group.First() |
| 313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _controllers.TryGetValue(group.Key, out var controller) |
| 313 | local-declaration | 지역 변수를 선언합니다: var registered = _controllers.TryGetValue(group.Key, out var controller); |
| 313 | variable-initializer | 변수의 초기값을 지정합니다: registered = _controllers.TryGetValue(group.Key, out var controller) |
| 314 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(SelectItem).OrderBy(SelectAxis, StringComparer.OrdinalIgnoreCase).ToArray() |
| 314 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(SelectItem).OrderBy(SelectAxis, StringComparer.OrdinalIgnoreCase) |
| 314 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Select(SelectItem) |
| 314 | local-declaration | 지역 변수를 선언합니다: var axes = group.Select(SelectItem).OrderBy(SelectAxis, StringComparer.OrdinalIgnoreCase).ToArray(); |
| 314 | variable-initializer | 변수의 초기값을 지정합니다: axes = group.Select(SelectItem).OrderBy(SelectAxis, StringComparer.OrdinalIgnoreCase).ToArray() |
| 315 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MOTION_CONTROLLER_STATUS(NormalizeControllerName(first.DevType), first.DevNo, registered, controller?.IsSimulation() ?? true, axes.Length, axes) |
| 315 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeControllerName(first.DevType) |
| 315 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .IsSimulation() |
| 315 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_MOTION_CONTROLLER_STATUS(NormalizeControllerName(first.DevType), first.DevNo, registered, controller?.IsSimulation() ?? true, axes.Length, axes); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectDevType` · L318–321

[Drilling.Common/Motion/CMotionManager.cs:318–321](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L318-L321)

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
| 320 | return | 호출자에게 값 또는 제어를 반환합니다: return item.DevType; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectDevNo` · L323–326

[Drilling.Common/Motion/CMotionManager.cs:323–326](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L323-L326)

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
| 325 | return | 호출자에게 값 또는 제어를 반환합니다: return item.DevNo; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `MoveAxis` · L332–335

[Drilling.Common/Motion/CMotionManager.cs:332–335](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L332-L335)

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
| 334 | Move | resolved | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.Move(string, double, System.Threading.CancellationToken) · Drilling.Common/Motion/CMotionManager.cs:352 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 334 | await | 비동기 완료를 기다립니다: await Move(axisId, targetPosition, cancellationToken) |
| 334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Move(axisId, targetPosition, cancellationToken) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ServoOn` · L337–340

[Drilling.Common/Motion/CMotionManager.cs:337–340](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L337-L340)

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
| 339 | ExecuteAxisCommand | resolved | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.ExecuteAxisCommand(string, Drilling.Common.Motion.EN_MOTION_COMMAND, double, System.Threading.CancellationToken, double?) · Drilling.Common/Motion/CMotionManager.cs:372 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxisCommand(axisId, EN_MOTION_COMMAND.ServoOn, cancellationToken: cancellationToken) |
| 339 | return | 호출자에게 값 또는 제어를 반환합니다: return ExecuteAxisCommand(axisId, EN_MOTION_COMMAND.ServoOn, cancellationToken: cancellationToken); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ServoOff` · L342–345

[Drilling.Common/Motion/CMotionManager.cs:342–345](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L342-L345)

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
| 344 | ExecuteAxisCommand | resolved | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.ExecuteAxisCommand(string, Drilling.Common.Motion.EN_MOTION_COMMAND, double, System.Threading.CancellationToken, double?) · Drilling.Common/Motion/CMotionManager.cs:372 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxisCommand(axisId, EN_MOTION_COMMAND.ServoOff, cancellationToken: cancellationToken) |
| 344 | return | 호출자에게 값 또는 제어를 반환합니다: return ExecuteAxisCommand(axisId, EN_MOTION_COMMAND.ServoOff, cancellationToken: cancellationToken); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Home` · L347–350

[Drilling.Common/Motion/CMotionManager.cs:347–350](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L347-L350)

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
| 349 | ExecuteAxisCommand | resolved | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.ExecuteAxisCommand(string, Drilling.Common.Motion.EN_MOTION_COMMAND, double, System.Threading.CancellationToken, double?) · Drilling.Common/Motion/CMotionManager.cs:372 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 349 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxisCommand(axisId, EN_MOTION_COMMAND.Home, cancellationToken: cancellationToken) |
| 349 | return | 호출자에게 값 또는 제어를 반환합니다: return ExecuteAxisCommand(axisId, EN_MOTION_COMMAND.Home, cancellationToken: cancellationToken); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Move` · L352–355

[Drilling.Common/Motion/CMotionManager.cs:352–355](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L352-L355)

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
| [Drilling.Common/Motion/CMotionManager.cs:334–334](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L334-L334) | Move | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 354 | ExecuteAxisCommand | resolved | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.ExecuteAxisCommand(string, Drilling.Common.Motion.EN_MOTION_COMMAND, double, System.Threading.CancellationToken, double?) · Drilling.Common/Motion/CMotionManager.cs:372 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxisCommand(axisId, EN_MOTION_COMMAND.MoveAbs, targetPosition, cancellationToken) |
| 354 | return | 호출자에게 값 또는 제어를 반환합니다: return ExecuteAxisCommand(axisId, EN_MOTION_COMMAND.MoveAbs, targetPosition, cancellationToken); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `MoveRel` · L357–360

[Drilling.Common/Motion/CMotionManager.cs:357–360](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L357-L360)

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
| 359 | ExecuteAxisCommand | resolved | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.ExecuteAxisCommand(string, Drilling.Common.Motion.EN_MOTION_COMMAND, double, System.Threading.CancellationToken, double?) · Drilling.Common/Motion/CMotionManager.cs:372 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxisCommand(axisId, EN_MOTION_COMMAND.MoveRel, distance, cancellationToken) |
| 359 | return | 호출자에게 값 또는 제어를 반환합니다: return ExecuteAxisCommand(axisId, EN_MOTION_COMMAND.MoveRel, distance, cancellationToken); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Stop` · L362–365

[Drilling.Common/Motion/CMotionManager.cs:362–365](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L362-L365)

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
| [Drilling.Common/Motion/CMotionManager.cs:411–411](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L411-L411) | Stop | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 364 | ExecuteAxisCommand | resolved | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.ExecuteAxisCommand(string, Drilling.Common.Motion.EN_MOTION_COMMAND, double, System.Threading.CancellationToken, double?) · Drilling.Common/Motion/CMotionManager.cs:372 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 364 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxisCommand(axisId, EN_MOTION_COMMAND.Stop, cancellationToken: cancellationToken) |
| 364 | return | 호출자에게 값 또는 제어를 반환합니다: return ExecuteAxisCommand(axisId, EN_MOTION_COMMAND.Stop, cancellationToken: cancellationToken); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResetAlarm` · L367–370

[Drilling.Common/Motion/CMotionManager.cs:367–370](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L367-L370)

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
| 369 | ExecuteAxisCommand | resolved | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.ExecuteAxisCommand(string, Drilling.Common.Motion.EN_MOTION_COMMAND, double, System.Threading.CancellationToken, double?) · Drilling.Common/Motion/CMotionManager.cs:372 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 369 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxisCommand(axisId, EN_MOTION_COMMAND.ResetAlarm, cancellationToken: cancellationToken) |
| 369 | return | 호출자에게 값 또는 제어를 반환합니다: return ExecuteAxisCommand(axisId, EN_MOTION_COMMAND.ResetAlarm, cancellationToken: cancellationToken); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteAxisCommand` · L372–407

[Drilling.Common/Motion/CMotionManager.cs:372–407](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L372-L407)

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
| [Drilling.Common/Motion/CMotionManager.cs:339–339](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L339-L339) | ExecuteAxisCommand | False |
| [Drilling.Common/Motion/CMotionManager.cs:344–344](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L344-L344) | ExecuteAxisCommand | False |
| [Drilling.Common/Motion/CMotionManager.cs:349–349](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L349-L349) | ExecuteAxisCommand | False |
| [Drilling.Common/Motion/CMotionManager.cs:354–354](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L354-L354) | ExecuteAxisCommand | False |
| [Drilling.Common/Motion/CMotionManager.cs:359–359](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L359-L359) | ExecuteAxisCommand | False |
| [Drilling.Common/Motion/CMotionManager.cs:364–364](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L364-L364) | ExecuteAxisCommand | False |
| [Drilling.Common/Motion/CMotionManager.cs:369–369](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L369-L369) | ExecuteAxisCommand | False |
| [Drilling.Common/Motion/CMotionManager.cs:441–441](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L441-L441) | ExecuteAxisCommand | False |
| [Drilling.Common/Motion/CMotionManager.cs:499–499](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L499-L499) | ExecuteAxisCommand | False |
| [Drilling.Common/Motion/CMotionManager.cs:506–506](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L506-L506) | ExecuteAxisCommand | False |
| [Drilling.Common/Motion/CMotionManager.cs:561–561](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L561-L561) | ExecuteAxisCommand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 374 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 375 | NormalizeAxisId | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeAxisId(string) · Drilling.Common/Motion/CMotionManager.cs:972 |
| 376 | _axisData.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.ST_MOTOR_DATA>.TryGetValue(string, out Drilling.Common.Motion.ST_MOTOR_DATA) |
| 378 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 381 | _axes.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE>.TryGetValue(string, out Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE) |
| 383 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 386 | IsAxisSimulation | resolved | bool Drilling.Common.Motion.CMotionManager.IsAxisSimulation(Drilling.Common.Motion.ST_MOTOR_DATA) · Drilling.Common/Motion/CMotionManager.cs:549 |
| 389 | UpdateSimulatedAxisPosition | resolved | void Drilling.Common.Motion.CMotionManager.UpdateSimulatedAxisPosition(Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE, long) · Drilling.Common/Motion/CMotionManager.cs:643 |
| 389 | Stopwatch.GetTimestamp | resolved | long System.Diagnostics.Stopwatch.GetTimestamp() |
| 392 | ValidateAxisCommand | resolved | void Drilling.Common.Motion.CMotionManager.ValidateAxisCommand(Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE, Drilling.Common.Motion.EN_MOTION_COMMAND, double, double?) · Drilling.Common/Motion/CMotionManager.cs:707 |
| 395 | _controllers.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionController>.TryGetValue(string, out Drilling.Common.Motion.CMotionController) |
| 395 | GetControllerKey | resolved | string Drilling.Common.Motion.CMotionManager.GetControllerKey(string, int) · Drilling.Common/Motion/CMotionManager.cs:1089 |
| 397 | CreateMotionControllerNotRegisteredException | resolved | System.InvalidOperationException Drilling.Common.Motion.CMotionManager.CreateMotionControllerNotRegisteredException(string, int) · Drilling.Common/Motion/CMotionManager.cs:1104 |
| 400 | controller.IsSimulation | resolved | bool Drilling.Common.Motion.CMotionController.IsSimulation() · Drilling.Common/Motion/CMotionManager.cs:1437 |
| 402 | controller.ExecuteAxisCommand | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionController.ExecuteAxisCommand(Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.EN_MOTION_COMMAND, double, System.Threading.CancellationToken, double?) · Drilling.Common/Motion/CMotionManager.cs:1475 |
| 406 | ApplyAxisCommand | resolved | void Drilling.Common.Motion.CMotionManager.ApplyAxisCommand(string, Drilling.Common.Motion.EN_MOTION_COMMAND, double, double, bool) · Drilling.Common/Motion/CMotionManager.cs:784 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 374 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 375 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxisId(axisId) |
| 375 | local-declaration | 지역 변수를 선언합니다: var normalizedAxisId = NormalizeAxisId(axisId); |
| 375 | variable-initializer | 변수의 초기값을 지정합니다: normalizedAxisId = NormalizeAxisId(axisId) |
| 376 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axisData.TryGetValue(normalizedAxisId, out var axisData) |
| 376 | if | 조건에 따라 분기합니다: if (!_axisData.TryGetValue(normalizedAxisId, out var axisData)) |
| 378 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Motion axis was not registered in JHMI_MOTOR.csv: {axisId}") |
| 378 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Motion axis was not registered in JHMI_MOTOR.csv: {axisId}"); |
| 381 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axes.TryGetValue(normalizedAxisId, out var axisState) |
| 381 | if | 조건에 따라 분기합니다: if (!_axes.TryGetValue(normalizedAxisId, out var axisState)) |
| 383 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Motion axis state was not registered: {axisId}") |
| 383 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Motion axis state was not registered: {axisId}"); |
| 386 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsAxisSimulation(axisData) |
| 386 | local-declaration | 지역 변수를 선언합니다: var isSimulation = IsAxisSimulation(axisData); |
| 386 | variable-initializer | 변수의 초기값을 지정합니다: isSimulation = IsAxisSimulation(axisData) |
| 387 | if | 조건에 따라 분기합니다: if (isSimulation) |
| 389 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateSimulatedAxisPosition(axisData, axisState, Stopwatch.GetTimestamp()) |
| 389 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetTimestamp() |
| 392 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateAxisCommand(axisData, axisState, command, parameter, parameter2) |
| 393 | if | 조건에 따라 분기합니다: if (!_simulationMode) |
| 395 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _controllers.TryGetValue(GetControllerKey(axisData.DevType, axisData.DevNo), out var controller) |
| 395 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetControllerKey(axisData.DevType, axisData.DevNo) |
| 395 | if | 조건에 따라 분기합니다: if (!_controllers.TryGetValue(GetControllerKey(axisData.DevType, axisData.DevNo), out var controller)) |
| 397 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateMotionControllerNotRegisteredException(axisData.DevType, axisData.DevNo) |
| 397 | throw | 예외를 발생/전달합니다: throw CreateMotionControllerNotRegisteredException(axisData.DevType, axisData.DevNo); |
| 400 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.IsSimulation() |
| 400 | if | 조건에 따라 분기합니다: if (!controller.IsSimulation()) |
| 402 | await | 비동기 완료를 기다립니다: await controller.ExecuteAxisCommand(axisData, command, parameter, cancellationToken, parameter2) |
| 402 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.ExecuteAxisCommand(axisData, command, parameter, cancellationToken, parameter2) |
| 406 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ApplyAxisCommand(normalizedAxisId, command, parameter, parameter2 ?? 0.0, isSimulation) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteAxisCommand"]
 N0["L376 if"]
 M -->|포함| N0
 N1["L381 if"]
 M -->|포함| N1
 N2["L387 if"]
 M -->|포함| N2
 N3["L393 if"]
 M -->|포함| N3
 N4["L395 if"]
 N3 -->|포함| N4
 N5["L400 if"]
 N3 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `StopMotion` · L409–412

[Drilling.Common/Motion/CMotionManager.cs:409–412](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L409-L412)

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
| 411 | Stop | resolved | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.Stop(string, System.Threading.CancellationToken) · Drilling.Common/Motion/CMotionManager.cs:362 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 411 | await | 비동기 완료를 기다립니다: await Stop(axisId, cancellationToken) |
| 411 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stop(axisId, cancellationToken) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetOutput` · L414–435

[Drilling.Common/Motion/CMotionManager.cs:414–435](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L414-L435)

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
| [Drilling.Common/Motion/CMotionManager.cs:535–535](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L535-L535) | SetOutput | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 416 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 417 | GetIoChannelOrThrow | resolved | Drilling.Common.Motion.CMotionManager.ST_IO_STATE Drilling.Common.Motion.CMotionManager.GetIoChannelOrThrow(string) · Drilling.Common/Motion/CMotionManager.cs:982 |
| 420 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 420 | FormatIoReference | resolved | string Drilling.Common.Motion.CMotionManager.FormatIoReference(Drilling.Common.Motion.CMotionManager.ST_IO_STATE) · Drilling.Common/Motion/CMotionManager.cs:1032 |
| 423 | GetMotionController | resolved | Drilling.Common.Motion.CMotionController? Drilling.Common.Motion.CMotionManager.GetMotionController(string, int) · Drilling.Common/Motion/CMotionManager.cs:544 |
| 426 | CreateMotionControllerNotRegisteredException | resolved | System.InvalidOperationException Drilling.Common.Motion.CMotionManager.CreateMotionControllerNotRegisteredException(string, int) · Drilling.Common/Motion/CMotionManager.cs:1104 |
| 429 | controller.IsSimulation | resolved | bool Drilling.Common.Motion.CMotionController.IsSimulation() · Drilling.Common/Motion/CMotionManager.cs:1437 |
| 431 | controller.SetOutput | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionController.SetOutput(string, bool, System.Threading.CancellationToken) · Drilling.Common/Motion/CMotionManager.cs:1480 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 416 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 417 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetIoChannelOrThrow(ioName) |
| 417 | local-declaration | 지역 변수를 선언합니다: var channel = GetIoChannelOrThrow(ioName); |
| 417 | variable-initializer | 변수의 초기값을 지정합니다: channel = GetIoChannelOrThrow(ioName) |
| 418 | if | 조건에 따라 분기합니다: if (!channel.IsOutput) |
| 420 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Motion IO is input only: {FormatIoReference(channel)}") |
| 420 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatIoReference(channel) |
| 420 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Motion IO is input only: {FormatIoReference(channel)}"); |
| 423 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetMotionController(channel.DevType, channel.DevNo) |
| 423 | local-declaration | 지역 변수를 선언합니다: var controller = GetMotionController(channel.DevType, channel.DevNo); |
| 423 | variable-initializer | 변수의 초기값을 지정합니다: controller = GetMotionController(channel.DevType, channel.DevNo) |
| 424 | if | 조건에 따라 분기합니다: if (!_simulationMode && controller is null) |
| 426 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateMotionControllerNotRegisteredException(channel.DevType, channel.DevNo) |
| 426 | throw | 예외를 발생/전달합니다: throw CreateMotionControllerNotRegisteredException(channel.DevType, channel.DevNo); |
| 429 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.IsSimulation() |
| 429 | if | 조건에 따라 분기합니다: if (!_simulationMode && controller is not null && !controller.IsSimulation()) |
| 431 | await | 비동기 완료를 기다립니다: await controller.SetOutput(channel.Address, isOn, cancellationToken) |
| 431 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.SetOutput(channel.Address, isOn, cancellationToken) |
| 434 | assignment | 값을 대상에 대입합니다: channel.IsOn = isOn |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetOutput"]
 N0["L418 if"]
 M -->|포함| N0
 N1["L424 if"]
 M -->|포함| N1
 N2["L429 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteMotionCommand` · L437–448

[Drilling.Common/Motion/CMotionManager.cs:437–448](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L437-L448)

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
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:5153–5153](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L5153-L5153) | _motionManager.ExecuteMotionCommand | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:5251–5251](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L5251-L5251) | _motionManager.ExecuteMotionCommand | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:5303–5303](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L5303-L5303) | _motionManager.ExecuteMotionCommand | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:5332–5332](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L5332-L5332) | _motionManager.ExecuteMotionCommand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 441 | ExecuteAxisCommand | resolved | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.ExecuteAxisCommand(string, Drilling.Common.Motion.EN_MOTION_COMMAND, double, System.Threading.CancellationToken, double?) · Drilling.Common/Motion/CMotionManager.cs:372 |
| 442 | new ST_DEVICE_COMMAND_RESULT | resolved | Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT.ST_DEVICE_COMMAND_RESULT(bool, string) · Drilling.Common/Interface/CInterfaceManager.cs:3056 |
| 442 | FormatMotionCommand | resolved | string Drilling.Common.Motion.CMotionManager.FormatMotionCommand(Drilling.Common.Motion.EN_MOTION_COMMAND) · Drilling.Common/Motion/CMotionManager.cs:1114 |
| 446 | new ST_DEVICE_COMMAND_RESULT | resolved | Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT.ST_DEVICE_COMMAND_RESULT(bool, string) · Drilling.Common/Interface/CInterfaceManager.cs:3056 |
| 446 | FormatMotionCommand | resolved | string Drilling.Common.Motion.CMotionManager.FormatMotionCommand(Drilling.Common.Motion.EN_MOTION_COMMAND) · Drilling.Common/Motion/CMotionManager.cs:1114 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 439 | try | 예외 처리 범위입니다: try |
| 441 | await | 비동기 완료를 기다립니다: await ExecuteAxisCommand(axisId, command, parameter, cancellationToken, parameter2) |
| 441 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxisCommand(axisId, command, parameter, cancellationToken, parameter2) |
| 442 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_DEVICE_COMMAND_RESULT(true, $"Motion {axisId} {FormatMotionCommand(command)} OK.") |
| 442 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatMotionCommand(command) |
| 442 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_DEVICE_COMMAND_RESULT(true, $"Motion {axisId} {FormatMotionCommand(command)} OK."); |
| 444 | catch | 지정 예외를 처리합니다: catch (Exception exception) when (exception is InvalidOperationException or TimeoutException or IOException) |
| 446 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_DEVICE_COMMAND_RESULT(false, $"Motion {axisId} {FormatMotionCommand(command)} failed. {exception.Message}") |
| 446 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatMotionCommand(command) |
| 446 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_DEVICE_COMMAND_RESULT(false, $"Motion {axisId} {FormatMotionCommand(command)} failed. {exception.Message}"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteMotionCommand"]
 N0["L439 try"]
 M -->|포함| N0
 N1["L444 catch"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteAbsoluteMoves` · L450–527

[Drilling.Common/Motion/CMotionManager.cs:450–527](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L450-L527)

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
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:5196–5196](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L5196-L5196) | _motionManager.ExecuteAbsoluteMoves | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 452 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 455 | new ST_DEVICE_COMMAND_RESULT | resolved | Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT.ST_DEVICE_COMMAND_RESULT(bool, string) · Drilling.Common/Interface/CInterfaceManager.cs:3056 |
| 458 | new List<ST_MOTION_ABS_MOVE_REQUEST> | resolved | System.Collections.Generic.List<Drilling.Common.Motion.ST_MOTION_ABS_MOVE_REQUEST>.List(int) |
| 459 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 460 | new List<string> | resolved | System.Collections.Generic.List<string>.List(int) |
| 470 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 471 | NormalizeAxisId | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeAxisId(string) · Drilling.Common/Motion/CMotionManager.cs:972 |
| 472 | uniqueAxisIds.Add | resolved | bool System.Collections.Generic.HashSet<string>.Add(string) |
| 474 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 477 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 477 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 477 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 479 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 482 | _axisData.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.ST_MOTOR_DATA>.TryGetValue(string, out Drilling.Common.Motion.ST_MOTOR_DATA) |
| 482 | _axes.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE>.TryGetValue(string, out Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE) |
| 484 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 487 | IsAxisSimulation | resolved | bool Drilling.Common.Motion.CMotionManager.IsAxisSimulation(Drilling.Common.Motion.ST_MOTOR_DATA) · Drilling.Common/Motion/CMotionManager.cs:549 |
| 489 | UpdateSimulatedAxisPosition | resolved | void Drilling.Common.Motion.CMotionManager.UpdateSimulatedAxisPosition(Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE, long) · Drilling.Common/Motion/CMotionManager.cs:643 |
| 489 | Stopwatch.GetTimestamp | resolved | long System.Diagnostics.Stopwatch.GetTimestamp() |
| 492 | ValidateAxisCommand | resolved | void Drilling.Common.Motion.CMotionManager.ValidateAxisCommand(Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE, Drilling.Common.Motion.EN_MOTION_COMMAND, double, double?) · Drilling.Common/Motion/CMotionManager.cs:707 |
| 493 | normalizedRequests.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Motion.ST_MOTION_ABS_MOVE_REQUEST>.Add(Drilling.Common.Motion.ST_MOTION_ABS_MOVE_REQUEST) |
| 499 | ExecuteAxisCommand | resolved | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.ExecuteAxisCommand(string, Drilling.Common.Motion.EN_MOTION_COMMAND, double, System.Threading.CancellationToken, double?) · Drilling.Common/Motion/CMotionManager.cs:372 |
| 505 | startedAxisIds.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 506 | ExecuteAxisCommand | resolved | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.ExecuteAxisCommand(string, Drilling.Common.Motion.EN_MOTION_COMMAND, double, System.Threading.CancellationToken, double?) · Drilling.Common/Motion/CMotionManager.cs:372 |
| 509 | new ST_DEVICE_COMMAND_RESULT | resolved | Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT.ST_DEVICE_COMMAND_RESULT(bool, string) · Drilling.Common/Interface/CInterfaceManager.cs:3056 |
| 509 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 509 | normalizedRequests.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTION_ABS_MOVE_REQUEST>.Select<Drilling.Common.Motion.ST_MOTION_ABS_MOVE_REQUEST, string>(System.Func<Drilling.Common.Motion.ST_MOTION_ABS_MOVE_REQUEST, string>) |
| 513 | StopStartedAxes | resolved | System.Threading.Tasks.Task<System.AggregateException?> Drilling.Common.Motion.CMotionManager.StopStartedAxes(System.Collections.Generic.IReadOnlyList<string>) · Drilling.Common/Motion/CMotionManager.cs:554 |
| 516 | new AggregateException | resolved | System.AggregateException.AggregateException(string?, params System.Exception[]) |
| 523 | StopStartedAxes | resolved | System.Threading.Tasks.Task<System.AggregateException?> Drilling.Common.Motion.CMotionManager.StopStartedAxes(System.Collections.Generic.IReadOnlyList<string>) · Drilling.Common/Motion/CMotionManager.cs:554 |
| 524 | FormatAggregateException | resolved | string Drilling.Common.Motion.CMotionManager.FormatAggregateException(System.AggregateException) · Drilling.Common/Motion/CMotionManager.cs:1130 |
| 525 | new ST_DEVICE_COMMAND_RESULT | resolved | Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT.ST_DEVICE_COMMAND_RESULT(bool, string) · Drilling.Common/Interface/CInterfaceManager.cs:3056 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 452 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 453 | if | 조건에 따라 분기합니다: if (requests is null &#124;&#124; requests.Count == 0) |
| 455 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_DEVICE_COMMAND_RESULT(false, "XPS MULTI MOVE requires at least one axis.") |
| 455 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_DEVICE_COMMAND_RESULT(false, "XPS MULTI MOVE requires at least one axis."); |
| 458 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<ST_MOTION_ABS_MOVE_REQUEST>(requests.Count) |
| 458 | local-declaration | 지역 변수를 선언합니다: var normalizedRequests = new List<ST_MOTION_ABS_MOVE_REQUEST>(requests.Count); |
| 458 | variable-initializer | 변수의 초기값을 지정합니다: normalizedRequests = new List<ST_MOTION_ABS_MOVE_REQUEST>(requests.Count) |
| 459 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.OrdinalIgnoreCase) |
| 459 | local-declaration | 지역 변수를 선언합니다: var uniqueAxisIds = new HashSet<string>(StringComparer.OrdinalIgnoreCase); |
| 459 | variable-initializer | 변수의 초기값을 지정합니다: uniqueAxisIds = new HashSet<string>(StringComparer.OrdinalIgnoreCase) |
| 460 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<string>(requests.Count) |
| 460 | local-declaration | 지역 변수를 선언합니다: var startedAxisIds = new List<string>(requests.Count); |
| 460 | variable-initializer | 변수의 초기값을 지정합니다: startedAxisIds = new List<string>(requests.Count) |
| 466 | try | 예외 처리 범위입니다: try |
| 468 | foreach | 컬렉션 요소를 순회합니다: foreach (var request in requests) |
| 470 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 471 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxisId(request.AxisId) |
| 471 | local-declaration | 지역 변수를 선언합니다: var axisId = NormalizeAxisId(request.AxisId); |
| 471 | variable-initializer | 변수의 초기값을 지정합니다: axisId = NormalizeAxisId(request.AxisId) |
| 472 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: uniqueAxisIds.Add(axisId) |
| 472 | if | 조건에 따라 분기합니다: if (!uniqueAxisIds.Add(axisId)) |
| 474 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"XPS MULTI MOVE contains a duplicate axis: {axisId}") |
| 474 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"XPS MULTI MOVE contains a duplicate axis: {axisId}"); |
| 477 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(request.TargetPosition) |
| 477 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(request.Speed) |
| 477 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(request.Acceleration) |
| 477 | if | 조건에 따라 분기합니다: if (!double.IsFinite(request.TargetPosition) &#124;&#124; !double.IsFinite(request.Speed) &#124;&#124; !double.IsFinite(request.Acceleration) &#124;&#124; request.Speed <= 0.0 &#124;&#124; request.Acceleration <= 0.0) |
| 479 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"XPS MULTI MOVE values are invalid. Axis={axisId}, Target={request.TargetPosition}, Speed={request.Speed}, Acc={request.Acceleration}") |
| 479 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"XPS MULTI MOVE values are invalid. Axis={axisId}, Target={request.TargetPosition}, Speed={request.Speed}, Acc={request.Acceleration}"); |
| 482 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axisData.TryGetValue(axisId, out var axisData) |
| 482 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axes.TryGetValue(axisId, out var axisState) |
| 482 | if | 조건에 따라 분기합니다: if (!_axisData.TryGetValue(axisId, out var axisData) &#124;&#124; !_axes.TryGetValue(axisId, out var axisState)) |
| 484 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Motion axis was not registered in JHMI_MOTOR.csv: {request.AxisId}") |
| 484 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Motion axis was not registered in JHMI_MOTOR.csv: {request.AxisId}"); |
| 487 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsAxisSimulation(axisData) |
| 487 | if | 조건에 따라 분기합니다: if (IsAxisSimulation(axisData)) |
| 489 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateSimulatedAxisPosition(axisData, axisState, Stopwatch.GetTimestamp()) |
| 489 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetTimestamp() |
| 492 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateAxisCommand(axisData, axisState, EN_MOTION_COMMAND.MoveAbs, request.TargetPosition, parameter2: null) |
| 493 | assignment | 값을 대상에 대입합니다: AxisId = axisId |
| 493 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: normalizedRequests.Add(request with { AxisId = axisId }) |
| 497 | foreach | 컬렉션 요소를 순회합니다: foreach (var request in normalizedRequests) |
| 499 | await | 비동기 완료를 기다립니다: await ExecuteAxisCommand(request.AxisId, EN_MOTION_COMMAND.SetProfile, request.Speed, cancellationToken, request.Acceleration) |
| 499 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxisCommand(request.AxisId, EN_MOTION_COMMAND.SetProfile, request.Speed, cancellationToken, request.Acceleration) |
| 502 | foreach | 컬렉션 요소를 순회합니다: foreach (var request in normalizedRequests) |
| 505 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: startedAxisIds.Add(request.AxisId) |
| 506 | await | 비동기 완료를 기다립니다: await ExecuteAxisCommand(request.AxisId, EN_MOTION_COMMAND.MoveAbs, request.TargetPosition, cancellationToken) |
| 506 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxisCommand(request.AxisId, EN_MOTION_COMMAND.MoveAbs, request.TargetPosition, cancellationToken) |
| 509 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_DEVICE_COMMAND_RESULT(true, $"XPS MULTI ABS MOVE OK. Axes={string.Join(",", normalizedRequests.Select(SelectAxisId))}") |
| 509 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(",", normalizedRequests.Select(SelectAxisId)) |
| 509 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: normalizedRequests.Select(SelectAxisId) |
| 509 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_DEVICE_COMMAND_RESULT(true, $"XPS MULTI ABS MOVE OK. Axes={string.Join(",", normalizedRequests.Select(SelectAxisId))}"); |
| 511 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException cancellationException) |
| 513 | await | 비동기 완료를 기다립니다: await StopStartedAxes(startedAxisIds) |
| 513 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StopStartedAxes(startedAxisIds) |
| 513 | local-declaration | 지역 변수를 선언합니다: var stopFailure = await StopStartedAxes(startedAxisIds); |
| 513 | variable-initializer | 변수의 초기값을 지정합니다: stopFailure = await StopStartedAxes(startedAxisIds) |
| 514 | if | 조건에 따라 분기합니다: if (stopFailure is not null) |
| 516 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new AggregateException("XPS MULTI ABS MOVE was cancelled and one or more safety stops failed.", cancellationException, stopFailure) |
| 516 | throw | 예외를 발생/전달합니다: throw new AggregateException("XPS MULTI ABS MOVE was cancelled and one or more safety stops failed.", cancellationException, stopFailure); |
| 519 | throw | 예외를 발생/전달합니다: throw; |
| 521 | catch | 지정 예외를 처리합니다: catch (Exception exception) when (exception is InvalidOperationException or TimeoutException or IOException) |
| 523 | await | 비동기 완료를 기다립니다: await StopStartedAxes(startedAxisIds) |
| 523 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StopStartedAxes(startedAxisIds) |
| 523 | local-declaration | 지역 변수를 선언합니다: var stopFailure = await StopStartedAxes(startedAxisIds); |
| 523 | variable-initializer | 변수의 초기값을 지정합니다: stopFailure = await StopStartedAxes(startedAxisIds) |
| 524 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatAggregateException(stopFailure) |
| 524 | conditional-expression | 조건에 따라 결과식을 선택합니다: stopFailure is null ? "" : $" SAFETY STOP FAILED. {FormatAggregateException(stopFailure)}" |
| 524 | local-declaration | 지역 변수를 선언합니다: var stopFailureMessage = stopFailure is null ? "" : $" SAFETY STOP FAILED. {FormatAggregateException(stopFailure)}"; |
| 524 | variable-initializer | 변수의 초기값을 지정합니다: stopFailureMessage = stopFailure is null ? "" : $" SAFETY STOP FAILED. {FormatAggregateException(stopFailure)}" |
| 525 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_DEVICE_COMMAND_RESULT(false, $"XPS MULTI ABS MOVE failed. {exception.Message}{stopFailureMessage}") |
| 525 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_DEVICE_COMMAND_RESULT(false, $"XPS MULTI ABS MOVE failed. {exception.Message}{stopFailureMessage}"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteAbsoluteMoves"]
 N0["L453 if"]
 M -->|포함| N0
 N1["L466 try"]
 M -->|포함| N1
 N2["L468 foreach"]
 N1 -->|포함| N2
 N3["L472 if"]
 N2 -->|포함| N3
 N4["L477 if"]
 N2 -->|포함| N4
 N5["L482 if"]
 N2 -->|포함| N5
 N6["L487 if"]
 N2 -->|포함| N6
 N7["L497 foreach"]
 N1 -->|포함| N7
 N8["L502 foreach"]
 N1 -->|포함| N8
 N9["L511 catch"]
 N1 -->|포함| N9
 N10["L514 if"]
 N9 -->|포함| N10
 N11["L521 catch"]
 N1 -->|포함| N11
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectAxisId` · L461–464

[Drilling.Common/Motion/CMotionManager.cs:461–464](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L461-L464)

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
| 463 | return | 호출자에게 값 또는 제어를 반환합니다: return request.AxisId; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetOutputCommand` · L529–542

[Drilling.Common/Motion/CMotionManager.cs:529–542](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L529-L542)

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
| 534 | GetIoChannelOrThrow | resolved | Drilling.Common.Motion.CMotionManager.ST_IO_STATE Drilling.Common.Motion.CMotionManager.GetIoChannelOrThrow(string) · Drilling.Common/Motion/CMotionManager.cs:982 |
| 535 | SetOutput | resolved | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.SetOutput(string, bool, System.Threading.CancellationToken) · Drilling.Common/Motion/CMotionManager.cs:414 |
| 536 | new ST_DEVICE_COMMAND_RESULT | resolved | Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT.ST_DEVICE_COMMAND_RESULT(bool, string) · Drilling.Common/Interface/CInterfaceManager.cs:3056 |
| 536 | FormatIoReference | resolved | string Drilling.Common.Motion.CMotionManager.FormatIoReference(Drilling.Common.Motion.CMotionManager.ST_IO_STATE) · Drilling.Common/Motion/CMotionManager.cs:1032 |
| 540 | new ST_DEVICE_COMMAND_RESULT | resolved | Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT.ST_DEVICE_COMMAND_RESULT(bool, string) · Drilling.Common/Interface/CInterfaceManager.cs:3056 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 531 | conditional-expression | 조건에 따라 결과식을 선택합니다: isOn ? "ON" : "OFF" |
| 531 | local-declaration | 지역 변수를 선언합니다: var command = isOn ? "ON" : "OFF"; |
| 531 | variable-initializer | 변수의 초기값을 지정합니다: command = isOn ? "ON" : "OFF" |
| 532 | try | 예외 처리 범위입니다: try |
| 534 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetIoChannelOrThrow(ioName) |
| 534 | local-declaration | 지역 변수를 선언합니다: var channel = GetIoChannelOrThrow(ioName); |
| 534 | variable-initializer | 변수의 초기값을 지정합니다: channel = GetIoChannelOrThrow(ioName) |
| 535 | await | 비동기 완료를 기다립니다: await SetOutput(channel.Address, isOn, cancellationToken) |
| 535 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetOutput(channel.Address, isOn, cancellationToken) |
| 536 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_DEVICE_COMMAND_RESULT(true, $"Motion IO {FormatIoReference(channel)} {command} OK.") |
| 536 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatIoReference(channel) |
| 536 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_DEVICE_COMMAND_RESULT(true, $"Motion IO {FormatIoReference(channel)} {command} OK."); |
| 538 | catch | 지정 예외를 처리합니다: catch (Exception exception) when (exception is InvalidOperationException or TimeoutException or IOException) |
| 540 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_DEVICE_COMMAND_RESULT(false, $"Motion IO {ioName} {command} failed. {exception.Message}") |
| 540 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_DEVICE_COMMAND_RESULT(false, $"Motion IO {ioName} {command} failed. {exception.Message}"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetOutputCommand"]
 N0["L532 try"]
 M -->|포함| N0
 N1["L538 catch"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetMotionController` · L544–547

[Drilling.Common/Motion/CMotionManager.cs:544–547](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L544-L547)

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
| [Drilling.Common/Motion/CMotionManager.cs:423–423](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L423-L423) | GetMotionController | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 546 | _controllers.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionController>.TryGetValue(string, out Drilling.Common.Motion.CMotionController) |
| 546 | GetControllerKey | resolved | string Drilling.Common.Motion.CMotionManager.GetControllerKey(string, int) · Drilling.Common/Motion/CMotionManager.cs:1089 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 546 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _controllers.TryGetValue(GetControllerKey(devType, devNo), out var controller) |
| 546 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetControllerKey(devType, devNo) |
| 546 | conditional-expression | 조건에 따라 결과식을 선택합니다: _controllers.TryGetValue(GetControllerKey(devType, devNo), out var controller) ? controller : null |
| 546 | return | 호출자에게 값 또는 제어를 반환합니다: return _controllers.TryGetValue(GetControllerKey(devType, devNo), out var controller) ? controller : null; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsAxisSimulation` · L549–552

[Drilling.Common/Motion/CMotionManager.cs:549–552](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L549-L552)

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
| [Drilling.Common/Motion/CMotionManager.cs:194–194](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L194-L194) | IsAxisSimulation | False |
| [Drilling.Common/Motion/CMotionManager.cs:386–386](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L386-L386) | IsAxisSimulation | False |
| [Drilling.Common/Motion/CMotionManager.cs:487–487](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L487-L487) | IsAxisSimulation | False |
| [Drilling.Common/Motion/CMotionManager.cs:634–634](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L634-L634) | IsAxisSimulation | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 551 | _controllers.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionController>.TryGetValue(string, out Drilling.Common.Motion.CMotionController) |
| 551 | GetControllerKey | resolved | string Drilling.Common.Motion.CMotionManager.GetControllerKey(string, int) · Drilling.Common/Motion/CMotionManager.cs:1089 |
| 551 | controller.IsSimulation | resolved | bool Drilling.Common.Motion.CMotionController.IsSimulation() · Drilling.Common/Motion/CMotionManager.cs:1437 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 551 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _controllers.TryGetValue(GetControllerKey(axisData.DevType, axisData.DevNo), out var controller) |
| 551 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetControllerKey(axisData.DevType, axisData.DevNo) |
| 551 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.IsSimulation() |
| 551 | return | 호출자에게 값 또는 제어를 반환합니다: return _simulationMode &#124;&#124; (_controllers.TryGetValue(GetControllerKey(axisData.DevType, axisData.DevNo), out var controller) && controller.IsSimulation()); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `StopStartedAxes` · L554–575

[Drilling.Common/Motion/CMotionManager.cs:554–575](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L554-L575)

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
| [Drilling.Common/Motion/CMotionManager.cs:513–513](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L513-L513) | StopStartedAxes | False |
| [Drilling.Common/Motion/CMotionManager.cs:523–523](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L523-L523) | StopStartedAxes | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 556 | new List<Exception> | resolved | System.Collections.Generic.List<System.Exception>.List() |
| 561 | ExecuteAxisCommand | resolved | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionManager.ExecuteAxisCommand(string, Drilling.Common.Motion.EN_MOTION_COMMAND, double, System.Threading.CancellationToken, double?) · Drilling.Common/Motion/CMotionManager.cs:372 |
| 565 | _axes.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE>.TryGetValue(string, out Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE) |
| 565 | NormalizeAxisId | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeAxisId(string) · Drilling.Common/Motion/CMotionManager.cs:972 |
| 570 | failures.Add | resolved | void System.Collections.Generic.List<System.Exception>.Add(System.Exception) |
| 570 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?, System.Exception?) |
| 574 | new AggregateException | resolved | System.AggregateException.AggregateException(string?, System.Collections.Generic.IEnumerable<System.Exception>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 556 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<Exception>() |
| 556 | local-declaration | 지역 변수를 선언합니다: var failures = new List<Exception>(); |
| 556 | variable-initializer | 변수의 초기값을 지정합니다: failures = new List<Exception>() |
| 557 | foreach | 컬렉션 요소를 순회합니다: foreach (var axisId in axisIds) |
| 559 | try | 예외 처리 범위입니다: try |
| 561 | await | 비동기 완료를 기다립니다: await ExecuteAxisCommand(axisId, EN_MOTION_COMMAND.Stop, cancellationToken: CancellationToken.None) |
| 561 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteAxisCommand(axisId, EN_MOTION_COMMAND.Stop, cancellationToken: CancellationToken.None) |
| 563 | catch | 지정 예외를 처리합니다: catch (Exception exception) |
| 565 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axes.TryGetValue(NormalizeAxisId(axisId), out var axis) |
| 565 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxisId(axisId) |
| 565 | if | 조건에 따라 분기합니다: if (_axes.TryGetValue(NormalizeAxisId(axisId), out var axis)) |
| 567 | assignment | 값을 대상에 대입합니다: axis.AlarmOn = true |
| 570 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: failures.Add(new InvalidOperationException($"XPS safety stop failed. Axis={axisId}. {exception.Message}", exception)) |
| 570 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"XPS safety stop failed. Axis={axisId}. {exception.Message}", exception) |
| 574 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new AggregateException("One or more XPS safety stops failed.", failures) |
| 574 | conditional-expression | 조건에 따라 결과식을 선택합니다: failures.Count == 0 ? null : new AggregateException("One or more XPS safety stops failed.", failures) |
| 574 | return | 호출자에게 값 또는 제어를 반환합니다: return failures.Count == 0 ? null : new AggregateException("One or more XPS safety stops failed.", failures); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["StopStartedAxes"]
 N0["L557 foreach"]
 M -->|포함| N0
 N1["L559 try"]
 N0 -->|포함| N1
 N2["L563 catch"]
 N1 -->|포함| N2
 N3["L565 if"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshAxisStatus` · L577–595

[Drilling.Common/Motion/CMotionManager.cs:577–595](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L577-L595)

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
| [Drilling.Common/Motion/CMotionManager.cs:143–143](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L143-L143) | RefreshAxisStatus | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 581 | _controllers.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionController>.TryGetValue(string, out Drilling.Common.Motion.CMotionController) |
| 581 | GetControllerKey | resolved | string Drilling.Common.Motion.CMotionManager.GetControllerKey(string, int) · Drilling.Common/Motion/CMotionManager.cs:1089 |
| 581 | controller.IsSimulation | resolved | bool Drilling.Common.Motion.CMotionController.IsSimulation() · Drilling.Common/Motion/CMotionManager.cs:1437 |
| 588 | ApplyPolledAxisStatus | resolved | void Drilling.Common.Motion.CMotionManager.ApplyPolledAxisStatus(Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.CMotionController, Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?) · Drilling.Common/Motion/CMotionManager.cs:597 |
| 588 | controller.ReadAxisStatus | resolved · 동적 구현 선택 가능 | Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS? Drilling.Common.Motion.CMotionController.ReadAxisStatus(Drilling.Common.Motion.ST_MOTOR_DATA, System.Threading.CancellationToken) · Drilling.Common/Motion/CMotionManager.cs:1485 |
| 592 | MarkAxisAlarm | resolved | void Drilling.Common.Motion.CMotionManager.MarkAxisAlarm(string) · Drilling.Common/Motion/CMotionManager.cs:687 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 579 | foreach | 컬렉션 요소를 순회합니다: foreach (var axisData in _axisData.Values) |
| 581 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _controllers.TryGetValue(GetControllerKey(axisData.DevType, axisData.DevNo), out var controller) |
| 581 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetControllerKey(axisData.DevType, axisData.DevNo) |
| 581 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.IsSimulation() |
| 581 | if | 조건에 따라 분기합니다: if (!_controllers.TryGetValue(GetControllerKey(axisData.DevType, axisData.DevNo), out var controller) &#124;&#124; controller.IsSimulation()) |
| 583 | continue | 다음 반복으로 진행합니다: continue; |
| 586 | try | 예외 처리 범위입니다: try |
| 588 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ApplyPolledAxisStatus(axisData, controller, controller.ReadAxisStatus(axisData, cancellationToken)) |
| 588 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.ReadAxisStatus(axisData, cancellationToken) |
| 590 | catch | 지정 예외를 처리합니다: catch (Exception exception) when (exception is InvalidOperationException or TimeoutException or IOException) |
| 592 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MarkAxisAlarm(axisData.Name) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RefreshAxisStatus"]
 N0["L579 foreach"]
 M -->|포함| N0
 N1["L581 if"]
 N0 -->|포함| N1
 N2["L586 try"]
 N0 -->|포함| N2
 N3["L590 catch"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ApplyPolledAxisStatus` · L597–605

[Drilling.Common/Motion/CMotionManager.cs:597–605](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L597-L605)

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
| [Drilling.Common/Motion/CMotionManager.cs:162–162](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L162-L162) | ApplyPolledAxisStatus | False |
| [Drilling.Common/Motion/CMotionManager.cs:588–588](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L588-L588) | ApplyPolledAxisStatus | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 600 | ApplyAxisStatus | resolved | void Drilling.Common.Motion.CMotionManager.ApplyAxisStatus(Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS) · Drilling.Common/Motion/CMotionManager.cs:607 |
| 601 | controller.IsStatusConnected | resolved | bool Drilling.Common.Motion.CMotionController.IsStatusConnected() · Drilling.Common/Motion/CMotionManager.cs:1443 |
| 601 | _axes.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE>.TryGetValue(string, out Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE) |
| 601 | NormalizeAxisId | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeAxisId(string) · Drilling.Common/Motion/CMotionManager.cs:972 |
| 604 | MarkAxisAlarm | resolved | void Drilling.Common.Motion.CMotionManager.MarkAxisAlarm(string) · Drilling.Common/Motion/CMotionManager.cs:687 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 599 | if | 조건에 따라 분기합니다: if (status is not null) |
| 600 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ApplyAxisStatus(status) |
| 601 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.IsStatusConnected() |
| 601 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axes.TryGetValue(NormalizeAxisId(data.Name), out var axis) |
| 601 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxisId(data.Name) |
| 601 | else | 앞 조건이 거짓인 경로입니다: else |
| 601 | if | 조건에 따라 분기합니다: if (!controller.IsStatusConnected() && _axes.TryGetValue(NormalizeAxisId(data.Name), out var axis)) |
| 602 | assignment | 값을 대상에 대입합니다: axis.StatusOffline = true |
| 603 | else | 앞 조건이 거짓인 경로입니다: else |
| 604 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MarkAxisAlarm(data.Name) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ApplyPolledAxisStatus"]
 N0["L599 if"]
 M -->|포함| N0
 N1["L601 else"]
 N0 -->|포함| N1
 N2["L601 if"]
 N0 -->|포함| N2
 N3["L603 else"]
 N1 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ApplyAxisStatus` · L607–627

[Drilling.Common/Motion/CMotionManager.cs:607–627](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L607-L627)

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
| [Drilling.Common/Motion/CMotionManager.cs:600–600](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L600-L600) | ApplyAxisStatus | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 609 | NormalizeAxisId | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeAxisId(string) · Drilling.Common/Motion/CMotionManager.cs:972 |
| 610 | _axes.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE>.TryGetValue(string, out Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE) |
| 626 | Stopwatch.GetTimestamp | resolved | long System.Diagnostics.Stopwatch.GetTimestamp() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 609 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxisId(status.AxisId) |
| 609 | local-declaration | 지역 변수를 선언합니다: var axisId = NormalizeAxisId(status.AxisId); |
| 609 | variable-initializer | 변수의 초기값을 지정합니다: axisId = NormalizeAxisId(status.AxisId) |
| 610 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axes.TryGetValue(axisId, out var axis) |
| 610 | if | 조건에 따라 분기합니다: if (!_axes.TryGetValue(axisId, out var axis)) |
| 612 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 615 | assignment | 값을 대상에 대입합니다: axis.CurrentPosition = status.CurrentPosition |
| 616 | assignment | 값을 대상에 대입합니다: axis.TargetPosition = status.TargetPosition |
| 617 | assignment | 값을 대상에 대입합니다: axis.CommandPosition = status.CommandPosition |
| 618 | assignment | 값을 대상에 대입합니다: axis.ServoOn = status.ServoOn |
| 619 | assignment | 값을 대상에 대입합니다: axis.HomeCompleted = status.HomeCompleted |
| 620 | assignment | 값을 대상에 대입합니다: axis.LimitPlusOn = status.LimitPlusOn |
| 621 | assignment | 값을 대상에 대입합니다: axis.LimitMinusOn = status.LimitMinusOn |
| 622 | assignment | 값을 대상에 대입합니다: axis.AlarmOn = status.AlarmOn |
| 623 | assignment | 값을 대상에 대입합니다: axis.StatusOffline = false |
| 624 | assignment | 값을 대상에 대입합니다: axis.FeedbackVelocity = status.FeedbackVelocity |
| 625 | assignment | 값을 대상에 대입합니다: axis.FeedbackAcceleration = status.FeedbackAcceleration |
| 626 | assignment | 값을 대상에 대입합니다: axis.SimulationLastTimestamp = Stopwatch.GetTimestamp() |
| 626 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetTimestamp() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ApplyAxisStatus"]
 N0["L610 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateSimulatedAxisPositions` · L629–641

[Drilling.Common/Motion/CMotionManager.cs:629–641](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L629-L641)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CMotionManager.UpdateSimulatedAxisPositions() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:186–186](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L186-L186) | UpdateSimulatedAxisPositions | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 631 | Stopwatch.GetTimestamp | resolved | long System.Diagnostics.Stopwatch.GetTimestamp() |
| 634 | IsAxisSimulation | resolved | bool Drilling.Common.Motion.CMotionManager.IsAxisSimulation(Drilling.Common.Motion.ST_MOTOR_DATA) · Drilling.Common/Motion/CMotionManager.cs:549 |
| 634 | _axes.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE>.TryGetValue(string, out Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE) |
| 634 | NormalizeAxisId | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeAxisId(string) · Drilling.Common/Motion/CMotionManager.cs:972 |
| 639 | UpdateSimulatedAxisPosition | resolved | void Drilling.Common.Motion.CMotionManager.UpdateSimulatedAxisPosition(Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE, long) · Drilling.Common/Motion/CMotionManager.cs:643 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 631 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetTimestamp() |
| 631 | local-declaration | 지역 변수를 선언합니다: var timestamp = Stopwatch.GetTimestamp(); |
| 631 | variable-initializer | 변수의 초기값을 지정합니다: timestamp = Stopwatch.GetTimestamp() |
| 632 | foreach | 컬렉션 요소를 순회합니다: foreach (var axisData in _axisData.Values) |
| 634 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsAxisSimulation(axisData) |
| 634 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axes.TryGetValue(NormalizeAxisId(axisData.Name), out var axisState) |
| 634 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxisId(axisData.Name) |
| 634 | if | 조건에 따라 분기합니다: if (!IsAxisSimulation(axisData) &#124;&#124; !_axes.TryGetValue(NormalizeAxisId(axisData.Name), out var axisState)) |
| 636 | continue | 다음 반복으로 진행합니다: continue; |
| 639 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateSimulatedAxisPosition(axisData, axisState, timestamp) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateSimulatedAxisPositions"]
 N0["L632 foreach"]
 M -->|포함| N0
 N1["L634 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateSimulatedAxisPosition` · L643–685

[Drilling.Common/Motion/CMotionManager.cs:643–685](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L643-L685)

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
| [Drilling.Common/Motion/CMotionManager.cs:389–389](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L389-L389) | UpdateSimulatedAxisPosition | False |
| [Drilling.Common/Motion/CMotionManager.cs:489–489](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L489-L489) | UpdateSimulatedAxisPosition | False |
| [Drilling.Common/Motion/CMotionManager.cs:639–639](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L639-L639) | UpdateSimulatedAxisPosition | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 651 | Stopwatch.GetElapsedTime | resolved | System.TimeSpan System.Diagnostics.Stopwatch.GetElapsedTime(long, long) |
| 653 | Math.Abs | resolved | double System.Math.Abs(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 645 | if | 조건에 따라 분기합니다: if (axis.SimulationLastTimestamp <= 0) |
| 647 | assignment | 값을 대상에 대입합니다: axis.SimulationLastTimestamp = timestamp |
| 648 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 651 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetElapsedTime(axis.SimulationLastTimestamp, timestamp) |
| 651 | local-declaration | 지역 변수를 선언합니다: var elapsedSeconds = Stopwatch.GetElapsedTime(axis.SimulationLastTimestamp, timestamp).TotalSeconds; |
| 651 | variable-initializer | 변수의 초기값을 지정합니다: elapsedSeconds = Stopwatch.GetElapsedTime(axis.SimulationLastTimestamp, timestamp).TotalSeconds |
| 652 | assignment | 값을 대상에 대입합니다: axis.SimulationLastTimestamp = timestamp |
| 653 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(axis.FeedbackVelocity) |
| 653 | if | 조건에 따라 분기합니다: if (elapsedSeconds <= 0.0 &#124;&#124; Math.Abs(axis.FeedbackVelocity) <= double.Epsilon) |
| 655 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 658 | local-declaration | 지역 변수를 선언합니다: var nextPosition = axis.CurrentPosition + (axis.FeedbackVelocity * elapsedSeconds); |
| 658 | variable-initializer | 변수의 초기값을 지정합니다: nextPosition = axis.CurrentPosition + (axis.FeedbackVelocity * elapsedSeconds) |
| 659 | local-declaration | 지역 변수를 선언합니다: var hasSoftwareLimits = axisData.Min < axisData.Max; |
| 659 | variable-initializer | 변수의 초기값을 지정합니다: hasSoftwareLimits = axisData.Min < axisData.Max |
| 660 | if | 조건에 따라 분기합니다: if (hasSoftwareLimits && nextPosition > axisData.Max) |
| 662 | assignment | 값을 대상에 대입합니다: nextPosition = axisData.Max |
| 663 | assignment | 값을 대상에 대입합니다: axis.LimitPlusOn = true |
| 664 | assignment | 값을 대상에 대입합니다: axis.LimitMinusOn = false |
| 665 | assignment | 값을 대상에 대입합니다: axis.FeedbackVelocity = 0.0 |
| 666 | assignment | 값을 대상에 대입합니다: axis.FeedbackAcceleration = 0.0 |
| 668 | else | 앞 조건이 거짓인 경로입니다: else |
| 668 | if | 조건에 따라 분기합니다: if (hasSoftwareLimits && nextPosition < axisData.Min) |
| 670 | assignment | 값을 대상에 대입합니다: nextPosition = axisData.Min |
| 671 | assignment | 값을 대상에 대입합니다: axis.LimitPlusOn = false |
| 672 | assignment | 값을 대상에 대입합니다: axis.LimitMinusOn = true |
| 673 | assignment | 값을 대상에 대입합니다: axis.FeedbackVelocity = 0.0 |
| 674 | assignment | 값을 대상에 대입합니다: axis.FeedbackAcceleration = 0.0 |
| 676 | else | 앞 조건이 거짓인 경로입니다: else |
| 678 | assignment | 값을 대상에 대입합니다: axis.LimitPlusOn = false |
| 679 | assignment | 값을 대상에 대입합니다: axis.LimitMinusOn = false |
| 682 | assignment | 값을 대상에 대입합니다: axis.CurrentPosition = nextPosition |
| 683 | assignment | 값을 대상에 대입합니다: axis.TargetPosition = nextPosition |
| 684 | assignment | 값을 대상에 대입합니다: axis.CommandPosition = nextPosition |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateSimulatedAxisPosition"]
 N0["L645 if"]
 M -->|포함| N0
 N1["L653 if"]
 M -->|포함| N1
 N2["L660 if"]
 M -->|포함| N2
 N3["L668 else"]
 N2 -->|포함| N3
 N4["L668 if"]
 N2 -->|포함| N4
 N5["L676 else"]
 N3 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `MarkAxisAlarm` · L687–694

[Drilling.Common/Motion/CMotionManager.cs:687–694](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L687-L694)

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
| [Drilling.Common/Motion/CMotionManager.cs:166–166](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L166-L166) | MarkAxisAlarm | False |
| [Drilling.Common/Motion/CMotionManager.cs:592–592](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L592-L592) | MarkAxisAlarm | False |
| [Drilling.Common/Motion/CMotionManager.cs:604–604](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L604-L604) | MarkAxisAlarm | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 689 | NormalizeAxisId | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeAxisId(string) · Drilling.Common/Motion/CMotionManager.cs:972 |
| 690 | _axes.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE>.TryGetValue(string, out Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 689 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxisId(axisId) |
| 689 | local-declaration | 지역 변수를 선언합니다: var normalizedAxisId = NormalizeAxisId(axisId); |
| 689 | variable-initializer | 변수의 초기값을 지정합니다: normalizedAxisId = NormalizeAxisId(axisId) |
| 690 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axes.TryGetValue(normalizedAxisId, out var axis) |
| 690 | if | 조건에 따라 분기합니다: if (_axes.TryGetValue(normalizedAxisId, out var axis)) |
| 692 | assignment | 값을 대상에 대입합니다: axis.AlarmOn = true |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["MarkAxisAlarm"]
 N0["L690 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateMotionController` · L696–705

[Drilling.Common/Motion/CMotionManager.cs:696–705](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L696-L705)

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
| [Drilling.Common/Motion/CMotionManager.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L65-L65) | CreateMotionController | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 698 | NormalizeControllerName | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeControllerName(string) · Drilling.Common/Motion/CMotionManager.cs:1109 |
| 699 | MotionControllerTypes.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, System.Type>.TryGetValue(string, out System.Type) |
| 704 | Activator.CreateInstance | resolved | object? System.Activator.CreateInstance(System.Type, params object?[]?) |
| 704 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 698 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeControllerName(controller) |
| 698 | local-declaration | 지역 변수를 선언합니다: var controllerName = NormalizeControllerName(controller); |
| 698 | variable-initializer | 변수의 초기값을 지정합니다: controllerName = NormalizeControllerName(controller) |
| 699 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MotionControllerTypes.TryGetValue(controllerName, out var controllerType) |
| 699 | if | 조건에 따라 분기합니다: if (!MotionControllerTypes.TryGetValue(controllerName, out var controllerType)) |
| 701 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 704 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Activator.CreateInstance(controllerType, _interfaceManager, deviceNo) |
| 704 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Motion controller creation failed: {controllerName}") |
| 704 | return | 호출자에게 값 또는 제어를 반환합니다: return Activator.CreateInstance(controllerType, _interfaceManager, deviceNo) as CMotionController ?? throw new InvalidOperationException($"Motion controller creation failed: {controllerName}"); |
| 704 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Motion controller creation failed: {controllerName}") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CreateMotionController"]
 N0["L699 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValidateAxisCommand` · L707–731

[Drilling.Common/Motion/CMotionManager.cs:707–731](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L707-L731)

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
| [Drilling.Common/Motion/CMotionManager.cs:392–392](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L392-L392) | ValidateAxisCommand | False |
| [Drilling.Common/Motion/CMotionManager.cs:492–492](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L492-L492) | ValidateAxisCommand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 709 | ValidateAxisCommandParameters | resolved | void Drilling.Common.Motion.CMotionManager.ValidateAxisCommandParameters(Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.EN_MOTION_COMMAND, double, double?) · Drilling.Common/Motion/CMotionManager.cs:733 |
| 715 | ValidatePreCheckIo | resolved | void Drilling.Common.Motion.CMotionManager.ValidatePreCheckIo(Drilling.Common.Motion.ST_MOTOR_DATA) · Drilling.Common/Motion/CMotionManager.cs:756 |
| 729 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 729 | NormalizeStationName | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeStationName(string) · Drilling.Common/Motion/CMotionManager.cs:1084 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 709 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateAxisCommandParameters(axisData, command, parameter, parameter2) |
| 710 | if | 조건에 따라 분기합니다: if (command is not (EN_MOTION_COMMAND.Home or EN_MOTION_COMMAND.MoveAbs or EN_MOTION_COMMAND.MoveRel or EN_MOTION_COMMAND.JogPositive or EN_MOTION_COMMAND.JogNegative)) |
| 712 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 715 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidatePreCheckIo(axisData) |
| 716 | if | 조건에 따라 분기합니다: if (command is EN_MOTION_COMMAND.JogPositive or EN_MOTION_COMMAND.JogNegative) |
| 718 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 721 | conditional-expression | 조건에 따라 결과식을 선택합니다: command == EN_MOTION_COMMAND.MoveRel ? axisState.CurrentPosition + parameter : parameter |
| 721 | local-declaration | 지역 변수를 선언합니다: var targetPosition = command == EN_MOTION_COMMAND.MoveRel ? axisState.CurrentPosition + parameter : parameter; |
| 721 | variable-initializer | 변수의 초기값을 지정합니다: targetPosition = command == EN_MOTION_COMMAND.MoveRel ? axisState.CurrentPosition + parameter : parameter |
| 722 | if | 조건에 따라 분기합니다: if (command == EN_MOTION_COMMAND.Home &#124;&#124; axisData.Min >= axisData.Max) |
| 724 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 727 | if | 조건에 따라 분기합니다: if (targetPosition < axisData.Min &#124;&#124; targetPosition > axisData.Max) |
| 729 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Motion target is out of range. Axis={axisData.Name}, Station={NormalizeStationName(axisData.StationName)}, Target={targetPosition:F3}, Range={axisData.Min:F3}~{axisData.Max:F3}") |
| 729 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeStationName(axisData.StationName) |
| 729 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Motion target is out of range. Axis={axisData.Name}, Station={NormalizeStationName(axisData.StationName)}, Target={targetPosition:F3}, Range={axisData.Min:F3}~{axisData.Max:F3}"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ValidateAxisCommand"]
 N0["L710 if"]
 M -->|포함| N0
 N1["L716 if"]
 M -->|포함| N1
 N2["L722 if"]
 M -->|포함| N2
 N3["L727 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValidateAxisCommandParameters` · L733–754

[Drilling.Common/Motion/CMotionManager.cs:733–754](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L733-L754)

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
| [Drilling.Common/Motion/CMotionManager.cs:709–709](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L709-L709) | ValidateAxisCommandParameters | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 735 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 737 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 745 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 747 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 750 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 752 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 735 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(parameter) |
| 735 | if | 조건에 따라 분기합니다: if (command is (EN_MOTION_COMMAND.MoveAbs or EN_MOTION_COMMAND.MoveRel) && !double.IsFinite(parameter)) |
| 737 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Motion position must be finite. Axis={axisData.Name}") |
| 737 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Motion position must be finite. Axis={axisData.Name}"); |
| 740 | if | 조건에 따라 분기합니다: if (command is not (EN_MOTION_COMMAND.SetProfile or EN_MOTION_COMMAND.JogPositive or EN_MOTION_COMMAND.JogNegative)) |
| 742 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 745 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(parameter) |
| 745 | if | 조건에 따라 분기합니다: if (!double.IsFinite(parameter) &#124;&#124; parameter <= 0.0) |
| 747 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Motion velocity must be a finite value greater than 0. Axis={axisData.Name}") |
| 747 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Motion velocity must be a finite value greater than 0. Axis={axisData.Name}"); |
| 750 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(parameter2.Value) |
| 750 | if | 조건에 따라 분기합니다: if (!parameter2.HasValue &#124;&#124; !double.IsFinite(parameter2.Value) &#124;&#124; parameter2.Value <= 0.0) |
| 752 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Motion acceleration must be specified as a finite value greater than 0. Axis={axisData.Name}") |
| 752 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Motion acceleration must be specified as a finite value greater than 0. Axis={axisData.Name}"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ValidateAxisCommandParameters"]
 N0["L735 if"]
 M -->|포함| N0
 N1["L740 if"]
 M -->|포함| N1
 N2["L745 if"]
 M -->|포함| N2
 N3["L750 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValidatePreCheckIo` · L756–771

[Drilling.Common/Motion/CMotionManager.cs:756–771](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L756-L771)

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
| [Drilling.Common/Motion/CMotionManager.cs:715–715](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L715-L715) | ValidatePreCheckIo | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 758 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 763 | SplitPreCheckIo | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CMotionManager.ST_PRE_CHECK_IO> Drilling.Common.Motion.CMotionManager.SplitPreCheckIo(string) · Drilling.Common/Motion/CMotionManager.cs:773 |
| 765 | GetIoChannelOrThrow | resolved | Drilling.Common.Motion.CMotionManager.ST_IO_STATE Drilling.Common.Motion.CMotionManager.GetIoChannelOrThrow(string) · Drilling.Common/Motion/CMotionManager.cs:982 |
| 768 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 768 | FormatIoReference | resolved | string Drilling.Common.Motion.CMotionManager.FormatIoReference(Drilling.Common.Motion.CMotionManager.ST_IO_STATE) · Drilling.Common/Motion/CMotionManager.cs:1032 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 758 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(axisData.PreCheckIo) |
| 758 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(axisData.PreCheckIo)) |
| 760 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 763 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitPreCheckIo(axisData.PreCheckIo) |
| 763 | foreach | 컬렉션 요소를 순회합니다: foreach (var condition in SplitPreCheckIo(axisData.PreCheckIo)) |
| 765 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetIoChannelOrThrow(condition.IoName) |
| 765 | local-declaration | 지역 변수를 선언합니다: var channel = GetIoChannelOrThrow(condition.IoName); |
| 765 | variable-initializer | 변수의 초기값을 지정합니다: channel = GetIoChannelOrThrow(condition.IoName) |
| 766 | if | 조건에 따라 분기합니다: if (channel.IsOn != condition.ExpectedOn) |
| 768 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Motion pre-check IO failed. Axis={axisData.Name}, IO={FormatIoReference(channel)}, Expected={(condition.ExpectedOn ? "ON" : "OFF")}, Current={(channel.IsOn ? "ON" : "OFF")}") |
| 768 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatIoReference(channel) |
| 768 | conditional-expression | 조건에 따라 결과식을 선택합니다: condition.ExpectedOn ? "ON" : "OFF" |
| 768 | conditional-expression | 조건에 따라 결과식을 선택합니다: channel.IsOn ? "ON" : "OFF" |
| 768 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Motion pre-check IO failed. Axis={axisData.Name}, IO={FormatIoReference(channel)}, Expected={(condition.ExpectedOn ? "ON" : "OFF")}, Current={(channel.IsOn ? "ON" : "OFF")}"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ValidatePreCheckIo"]
 N0["L758 if"]
 M -->|포함| N0
 N1["L763 foreach"]
 M -->|포함| N1
 N2["L766 if"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SplitPreCheckIo` · L773–782

[Drilling.Common/Motion/CMotionManager.cs:773–782](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L773-L782)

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
| [Drilling.Common/Motion/CMotionManager.cs:763–763](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L763-L763) | SplitPreCheckIo | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 775 | preCheckIo.Split | resolved | string[] string.Split(char[]?, System.StringSplitOptions) |
| 777 | token.Split | resolved | string[] string.Split(char[]?, System.StringSplitOptions) |
| 778 | parts[0].Trim | resolved | string string.Trim() |
| 779 | IsOnText | resolved | bool Drilling.Common.Motion.CMotionManager.IsOnText(string) · Drilling.Common/Motion/CMotionManager.cs:1141 |
| 780 | new ST_PRE_CHECK_IO | resolved | Drilling.Common.Motion.CMotionManager.ST_PRE_CHECK_IO.ST_PRE_CHECK_IO(string, bool) · Drilling.Common/Motion/CMotionManager.cs:1146 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 775 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: preCheckIo.Split([';', ',', '&#124;'], StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries) |
| 775 | foreach | 컬렉션 요소를 순회합니다: foreach (var token in preCheckIo.Split([';', ',', '&#124;'], StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries)) |
| 777 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.Split(['=', ':'], StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries) |
| 777 | local-declaration | 지역 변수를 선언합니다: var parts = token.Split(['=', ':'], StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries); |
| 777 | variable-initializer | 변수의 초기값을 지정합니다: parts = token.Split(['=', ':'], StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries) |
| 778 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parts[0].Trim() |
| 778 | local-declaration | 지역 변수를 선언합니다: var ioName = parts[0].Trim(); |
| 778 | variable-initializer | 변수의 초기값을 지정합니다: ioName = parts[0].Trim() |
| 779 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsOnText(parts[1]) |
| 779 | local-declaration | 지역 변수를 선언합니다: var expectedOn = parts.Length < 2 &#124;&#124; IsOnText(parts[1]); |
| 779 | variable-initializer | 변수의 초기값을 지정합니다: expectedOn = parts.Length < 2 &#124;&#124; IsOnText(parts[1]) |
| 780 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_PRE_CHECK_IO(ioName, expectedOn) |
| 780 | yield | 열거값/종료를 전달합니다: yield return new ST_PRE_CHECK_IO(ioName, expectedOn); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SplitPreCheckIo"]
 N0["L775 foreach"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ApplyAxisCommand` · L784–860

[Drilling.Common/Motion/CMotionManager.cs:784–860](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L784-L860)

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
| [Drilling.Common/Motion/CMotionManager.cs:406–406](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L406-L406) | ApplyAxisCommand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 786 | _axes.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE>.TryGetValue(string, out Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE) |
| 802 | Stopwatch.GetTimestamp | resolved | long System.Diagnostics.Stopwatch.GetTimestamp() |
| 812 | Stopwatch.GetTimestamp | resolved | long System.Diagnostics.Stopwatch.GetTimestamp() |
| 815 | UpdateAxisPosition | resolved | void Drilling.Common.Motion.CMotionManager.UpdateAxisPosition(Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE, double) · Drilling.Common/Motion/CMotionManager.cs:862 |
| 818 | UpdateAxisPosition | resolved | void Drilling.Common.Motion.CMotionManager.UpdateAxisPosition(Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE, double) · Drilling.Common/Motion/CMotionManager.cs:862 |
| 821 | Math.Abs | resolved | double System.Math.Abs(double) |
| 822 | Math.Abs | resolved | double System.Math.Abs(double) |
| 827 | Stopwatch.GetTimestamp | resolved | long System.Diagnostics.Stopwatch.GetTimestamp() |
| 832 | Math.Abs | resolved | double System.Math.Abs(double) |
| 833 | Math.Abs | resolved | double System.Math.Abs(double) |
| 838 | Stopwatch.GetTimestamp | resolved | long System.Diagnostics.Stopwatch.GetTimestamp() |
| 847 | Stopwatch.GetTimestamp | resolved | long System.Diagnostics.Stopwatch.GetTimestamp() |
| 854 | Stopwatch.GetTimestamp | resolved | long System.Diagnostics.Stopwatch.GetTimestamp() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 786 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axes.TryGetValue(axisId, out var axis) |
| 786 | if | 조건에 따라 분기합니다: if (!_axes.TryGetValue(axisId, out var axis)) |
| 788 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 791 | switch | 값에 따라 분기합니다: switch (command) |
| 793 | case | 분기값/패턴의 구간입니다: case EN_MOTION_COMMAND.ServoOn: |
| 794 | assignment | 값을 대상에 대입합니다: axis.ServoOn = true |
| 795 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 796 | case | 분기값/패턴의 구간입니다: case EN_MOTION_COMMAND.ServoOff: |
| 797 | assignment | 값을 대상에 대입합니다: axis.ServoOn = false |
| 798 | assignment | 값을 대상에 대입합니다: axis.FeedbackVelocity = 0.0 |
| 799 | assignment | 값을 대상에 대입합니다: axis.FeedbackAcceleration = 0.0 |
| 800 | assignment | 값을 대상에 대입합니다: axis.CommandPosition = axis.CurrentPosition |
| 801 | assignment | 값을 대상에 대입합니다: axis.TargetPosition = axis.CurrentPosition |
| 802 | assignment | 값을 대상에 대입합니다: axis.SimulationLastTimestamp = Stopwatch.GetTimestamp() |
| 802 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetTimestamp() |
| 803 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 804 | case | 분기값/패턴의 구간입니다: case EN_MOTION_COMMAND.Home: |
| 805 | assignment | 값을 대상에 대입합니다: axis.CurrentPosition = 0.0 |
| 806 | assignment | 값을 대상에 대입합니다: axis.TargetPosition = 0.0 |
| 807 | assignment | 값을 대상에 대입합니다: axis.CommandPosition = 0.0 |
| 808 | assignment | 값을 대상에 대입합니다: axis.HomeCompleted = true |
| 809 | assignment | 값을 대상에 대입합니다: axis.AlarmOn = false |
| 810 | assignment | 값을 대상에 대입합니다: axis.FeedbackVelocity = 0.0 |
| 811 | assignment | 값을 대상에 대입합니다: axis.FeedbackAcceleration = 0.0 |
| 812 | assignment | 값을 대상에 대입합니다: axis.SimulationLastTimestamp = Stopwatch.GetTimestamp() |
| 812 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetTimestamp() |
| 813 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 814 | case | 분기값/패턴의 구간입니다: case EN_MOTION_COMMAND.MoveAbs: |
| 815 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateAxisPosition(axis, parameter) |
| 816 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 817 | case | 분기값/패턴의 구간입니다: case EN_MOTION_COMMAND.MoveRel: |
| 818 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateAxisPosition(axis, axis.CurrentPosition + parameter) |
| 819 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 820 | case | 분기값/패턴의 구간입니다: case EN_MOTION_COMMAND.JogPositive: |
| 821 | assignment | 값을 대상에 대입합니다: axis.FeedbackVelocity = Math.Abs(parameter) |
| 821 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(parameter) |
| 822 | assignment | 값을 대상에 대입합니다: axis.FeedbackAcceleration = Math.Abs(parameter2) |
| 822 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(parameter2) |
| 823 | assignment | 값을 대상에 대입합니다: axis.CommandPosition = axis.CurrentPosition |
| 824 | assignment | 값을 대상에 대입합니다: axis.TargetPosition = axis.CurrentPosition |
| 825 | if | 조건에 따라 분기합니다: if (isSimulation) |
| 827 | assignment | 값을 대상에 대입합니다: axis.SimulationLastTimestamp = Stopwatch.GetTimestamp() |
| 827 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetTimestamp() |
| 830 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 831 | case | 분기값/패턴의 구간입니다: case EN_MOTION_COMMAND.JogNegative: |
| 832 | assignment | 값을 대상에 대입합니다: axis.FeedbackVelocity = -Math.Abs(parameter) |
| 832 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(parameter) |
| 833 | assignment | 값을 대상에 대입합니다: axis.FeedbackAcceleration = Math.Abs(parameter2) |
| 833 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(parameter2) |
| 834 | assignment | 값을 대상에 대입합니다: axis.CommandPosition = axis.CurrentPosition |
| 835 | assignment | 값을 대상에 대입합니다: axis.TargetPosition = axis.CurrentPosition |
| 836 | if | 조건에 따라 분기합니다: if (isSimulation) |
| 838 | assignment | 값을 대상에 대입합니다: axis.SimulationLastTimestamp = Stopwatch.GetTimestamp() |
| 838 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetTimestamp() |
| 841 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 842 | case | 분기값/패턴의 구간입니다: case EN_MOTION_COMMAND.JogStop: |
| 843 | assignment | 값을 대상에 대입합니다: axis.FeedbackVelocity = 0.0 |
| 844 | assignment | 값을 대상에 대입합니다: axis.FeedbackAcceleration = 0.0 |
| 845 | assignment | 값을 대상에 대입합니다: axis.CommandPosition = axis.CurrentPosition |
| 846 | assignment | 값을 대상에 대입합니다: axis.TargetPosition = axis.CurrentPosition |
| 847 | assignment | 값을 대상에 대입합니다: axis.SimulationLastTimestamp = Stopwatch.GetTimestamp() |
| 847 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetTimestamp() |
| 848 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 849 | case | 분기값/패턴의 구간입니다: case EN_MOTION_COMMAND.Stop: |
| 850 | assignment | 값을 대상에 대입합니다: axis.CommandPosition = axis.CurrentPosition |
| 851 | assignment | 값을 대상에 대입합니다: axis.TargetPosition = axis.CurrentPosition |
| 852 | assignment | 값을 대상에 대입합니다: axis.FeedbackVelocity = 0.0 |
| 853 | assignment | 값을 대상에 대입합니다: axis.FeedbackAcceleration = 0.0 |
| 854 | assignment | 값을 대상에 대입합니다: axis.SimulationLastTimestamp = Stopwatch.GetTimestamp() |
| 854 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetTimestamp() |
| 855 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 856 | case | 분기값/패턴의 구간입니다: case EN_MOTION_COMMAND.ResetAlarm: |
| 857 | assignment | 값을 대상에 대입합니다: axis.AlarmOn = false |
| 858 | break | 해당 반복/분기 구간을 종료합니다: break; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ApplyAxisCommand"]
 N0["L786 if"]
 M -->|포함| N0
 N1["L791 switch"]
 M -->|포함| N1
 N2["L825 if"]
 N1 -->|포함| N2
 N3["L836 if"]
 N1 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateAxisPosition` · L862–870

[Drilling.Common/Motion/CMotionManager.cs:862–870](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L862-L870)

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
| [Drilling.Common/Motion/CMotionManager.cs:815–815](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L815-L815) | UpdateAxisPosition | False |
| [Drilling.Common/Motion/CMotionManager.cs:818–818](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L818-L818) | UpdateAxisPosition | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 869 | Stopwatch.GetTimestamp | resolved | long System.Diagnostics.Stopwatch.GetTimestamp() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 864 | assignment | 값을 대상에 대입합니다: axis.TargetPosition = targetPosition |
| 865 | assignment | 값을 대상에 대입합니다: axis.CommandPosition = targetPosition |
| 866 | assignment | 값을 대상에 대입합니다: axis.CurrentPosition = targetPosition |
| 867 | assignment | 값을 대상에 대입합니다: axis.FeedbackVelocity = 0.0 |
| 868 | assignment | 값을 대상에 대입합니다: axis.FeedbackAcceleration = 0.0 |
| 869 | assignment | 값을 대상에 대입합니다: axis.SimulationLastTimestamp = Stopwatch.GetTimestamp() |
| 869 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetTimestamp() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NormalizeMotors` · L872–881

[Drilling.Common/Motion/CMotionManager.cs:872–881](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L872-L881)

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
| [Drilling.Common/Motion/CMotionManager.cs:32–32](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L32-L32) | NormalizeMotors | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 879 | .Where(ShouldIncludeItem).ToArray | resolved | Drilling.Common.Motion.ST_MOTOR_DATA[] System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_DATA>.ToArray<Drilling.Common.Motion.ST_MOTOR_DATA>() |
| 879 | .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_DATA> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_DATA>.Where<Drilling.Common.Motion.ST_MOTOR_DATA>(System.Func<Drilling.Common.Motion.ST_MOTOR_DATA, bool>) |
| 880 | CreateDefaultMotorData | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA> Drilling.Common.Motion.CMotionManager.CreateDefaultMotorData() · Drilling.Common/Motion/CMotionManager.cs:904 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 879 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Where(ShouldIncludeItem).ToArray() |
| 879 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Where(ShouldIncludeItem) |
| 879 | local-declaration | 지역 변수를 선언합니다: var loaded = motors?.Where(ShouldIncludeItem).ToArray(); |
| 879 | variable-initializer | 변수의 초기값을 지정합니다: loaded = motors?.Where(ShouldIncludeItem).ToArray() |
| 880 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateDefaultMotorData() |
| 880 | conditional-expression | 조건에 따라 결과식을 선택합니다: loaded is { Length: > 0 } ? loaded : CreateDefaultMotorData() |
| 880 | return | 호출자에게 값 또는 제어를 반환합니다: return loaded is { Length: > 0 } ? loaded : CreateDefaultMotorData(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ShouldIncludeItem` · L874–877

[Drilling.Common/Motion/CMotionManager.cs:874–877](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L874-L877)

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
| 876 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 876 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(axis.Name) |
| 876 | return | 호출자에게 값 또는 제어를 반환합니다: return !string.IsNullOrWhiteSpace(axis.Name); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateAxes` · L883–902

[Drilling.Common/Motion/CMotionManager.cs:883–902](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L883-L902)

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
| [Drilling.Common/Motion/CMotionManager.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L44-L44) | CreateAxes | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 901 | motors.Where(IsUse).Select(BuildAxis).ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE>.ToDictionary<Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE, string>(System.Func<Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 901 | motors.Where(IsUse).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_DATA>.Select<Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE>(System.Func<Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE>) |
| 901 | motors.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_DATA> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_DATA>.Where<Drilling.Common.Motion.ST_MOTOR_DATA>(System.Func<Drilling.Common.Motion.ST_MOTOR_DATA, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 901 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: motors.Where(IsUse).Select(BuildAxis).ToDictionary(SelectAxisId, StringComparer.OrdinalIgnoreCase) |
| 901 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: motors.Where(IsUse).Select(BuildAxis) |
| 901 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: motors.Where(IsUse) |
| 901 | return | 호출자에게 값 또는 제어를 반환합니다: return motors.Where(IsUse).Select(BuildAxis).ToDictionary(SelectAxisId, StringComparer.OrdinalIgnoreCase); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `IsUse` · L885–888

[Drilling.Common/Motion/CMotionManager.cs:885–888](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L885-L888)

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
| 887 | return | 호출자에게 값 또는 제어를 반환합니다: return axis.Use; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `BuildAxis` · L890–894

[Drilling.Common/Motion/CMotionManager.cs:890–894](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L890-L894)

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
| 892 | GetInitialPosition | resolved | double Drilling.Common.Motion.CMotionManager.GetInitialPosition(string) · Drilling.Common/Motion/CMotionManager.cs:955 |
| 893 | new ST_AXIS_STATE | resolved | Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.ST_AXIS_STATE(string, string, double, double, double, bool, bool, bool, bool, bool, int) · Drilling.Common/Motion/CMotionManager.cs:1147 |
| 893 | NormalizeAxisId | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeAxisId(string) · Drilling.Common/Motion/CMotionManager.cs:972 |
| 893 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 892 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetInitialPosition(axis.Name) |
| 892 | local-declaration | 지역 변수를 선언합니다: var position = GetInitialPosition(axis.Name); |
| 892 | variable-initializer | 변수의 초기값을 지정합니다: position = GetInitialPosition(axis.Name) |
| 893 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_AXIS_STATE(NormalizeAxisId(axis.Name), string.IsNullOrWhiteSpace(axis.DisplayName) ? axis.Name : axis.DisplayName, position, position, position, true, true, false, false, false, axis.Axis) |
| 893 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxisId(axis.Name) |
| 893 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(axis.DisplayName) |
| 893 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(axis.DisplayName) ? axis.Name : axis.DisplayName |
| 893 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_AXIS_STATE(NormalizeAxisId(axis.Name), string.IsNullOrWhiteSpace(axis.DisplayName) ? axis.Name : axis.DisplayName, position, position, position, true, true, false, false, false, axis.Axis); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectAxisId` · L896–899

[Drilling.Common/Motion/CMotionManager.cs:896–899](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L896-L899)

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
| 898 | return | 호출자에게 값 또는 제어를 반환합니다: return axis.AxisId; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateDefaultMotorData` · L904–907

[Drilling.Common/Motion/CMotionManager.cs:904–907](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L904-L907)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA> Drilling.Common.Motion.CMotionManager.CreateDefaultMotorData() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:880–880](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L880-L880) | CreateDefaultMotorData | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 906 | return | 호출자에게 값 또는 제어를 반환합니다: return[]; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Motor` · L909–953

[Drilling.Common/Motion/CMotionManager.cs:909–953](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L909-L953)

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
| 912 | new ST_MOTOR_DATA | resolved | Drilling.Common.Motion.ST_MOTOR_DATA.ST_MOTOR_DATA(string, bool, int, int, string, int, int, int, double, string, string, string, string, string, bool, bool, string, string, string, bool, double, double, double, double, double, double, double, string, double, double, double, double, double, int, int, string, string, double, string) · Drilling.Common/Motion/CMotionManager.cs:1743 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 911 | assignment | 값을 대상에 대입합니다: _ = initialPosition |
| 912 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MOTOR_DATA( name, true, axis, -1, DefaultControllerName, 0, 0, 0, 1000.0, "MOTION", "DRILLING", "", displayName, "", false, false, "", "", "CYAN", false, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, unit, 300.0, 300.0, 500.… |
| 912 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_MOTOR_DATA( name, true, axis, -1, DefaultControllerName, 0, 0, 0, 1000.0, "MOTION", "DRILLING", "", displayName, "", false, false, "", "", "CYAN", false, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, unit, 300.0, 300.0, 500.0,  |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetInitialPosition` · L955–970

[Drilling.Common/Motion/CMotionManager.cs:955–970](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L955-L970)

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
| [Drilling.Common/Motion/CMotionManager.cs:892–892](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L892-L892) | GetInitialPosition | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 957 | NormalizeAxisId | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeAxisId(string) · Drilling.Common/Motion/CMotionManager.cs:972 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 957 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxisId(axisName) |
| 957 | return | 호출자에게 값 또는 제어를 반환합니다: return NormalizeAxisId(axisName) switch { "GX" => 12.340, "GY" => -8.960, "X" => 125.000, "Y" => -75.000, "Z" => 23.500, "THETA" => 0.002, "ATTENUATOR" => 55.000, "BET_MAG" => 1.000, "BET_DIV" => 1.000, _ => 0.0 }; |
| 957 | switch-expression | 값별 결과식을 선택합니다: NormalizeAxisId(axisName) switch { "GX" => 12.340, "GY" => -8.960, "X" => 125.000, "Y" => -75.000, "Z" => 23.500, "THETA" => 0.002, "ATTENUATOR" => 55.000, "BET_MAG" => 1.000, "BET_DIV" => 1.000, _ => 0.0 } |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetInitialPosition"]
 N0["L957 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NormalizeAxisId` · L972–975

[Drilling.Common/Motion/CMotionManager.cs:972–975](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L972-L975)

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
| [Drilling.Common/Motion/CMotionManager.cs:40–40](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L40-L40) | NormalizeAxisId | False |
| [Drilling.Common/Motion/CMotionManager.cs:177–177](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L177-L177) | NormalizeAxisId | False |
| [Drilling.Common/Motion/CMotionManager.cs:255–255](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L255-L255) | NormalizeAxisId | False |
| [Drilling.Common/Motion/CMotionManager.cs:302–302](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L302-L302) | NormalizeAxisId | False |
| [Drilling.Common/Motion/CMotionManager.cs:375–375](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L375-L375) | NormalizeAxisId | False |
| [Drilling.Common/Motion/CMotionManager.cs:471–471](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L471-L471) | NormalizeAxisId | False |
| [Drilling.Common/Motion/CMotionManager.cs:565–565](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L565-L565) | NormalizeAxisId | False |
| [Drilling.Common/Motion/CMotionManager.cs:601–601](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L601-L601) | NormalizeAxisId | False |
| [Drilling.Common/Motion/CMotionManager.cs:609–609](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L609-L609) | NormalizeAxisId | False |
| [Drilling.Common/Motion/CMotionManager.cs:634–634](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L634-L634) | NormalizeAxisId | False |
| [Drilling.Common/Motion/CMotionManager.cs:689–689](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L689-L689) | NormalizeAxisId | False |
| [Drilling.Common/Motion/CMotionManager.cs:893–893](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L893-L893) | NormalizeAxisId | False |
| [Drilling.Common/Motion/CMotionManager.cs:957–957](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L957-L957) | NormalizeAxisId | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 974 | axisId.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 974 | axisId.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 974 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: axisId.Trim().ToUpperInvariant() |
| 974 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: axisId.Trim() |
| 974 | return | 호출자에게 값 또는 제어를 반환합니다: return axisId.Trim().ToUpperInvariant(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NormalizeAddress` · L977–980

[Drilling.Common/Motion/CMotionManager.cs:977–980](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L977-L980)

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
| [Drilling.Common/Motion/CMotionManager.cs:990–990](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L990-L990) | NormalizeAddress | False |
| [Drilling.Common/Motion/CMotionManager.cs:1065–1065](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1065-L1065) | NormalizeAddress | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 979 | address.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 979 | address.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 979 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: address.Trim().ToUpperInvariant() |
| 979 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: address.Trim() |
| 979 | return | 호출자에게 값 또는 제어를 반환합니다: return address.Trim().ToUpperInvariant(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetIoChannelOrThrow` · L982–1030

[Drilling.Common/Motion/CMotionManager.cs:982–1030](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L982-L1030)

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
| [Drilling.Common/Motion/CMotionManager.cs:417–417](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L417-L417) | GetIoChannelOrThrow | False |
| [Drilling.Common/Motion/CMotionManager.cs:534–534](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L534-L534) | GetIoChannelOrThrow | False |
| [Drilling.Common/Motion/CMotionManager.cs:765–765](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L765-L765) | GetIoChannelOrThrow | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 984 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 986 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 990 | NormalizeAddress | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeAddress(string) · Drilling.Common/Motion/CMotionManager.cs:977 |
| 991 | _io.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionManager.ST_IO_STATE>.TryGetValue(string, out Drilling.Common.Motion.CMotionManager.ST_IO_STATE) |
| 991 | NormalizeIoName | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeIoName(string) · Drilling.Common/Motion/CMotionManager.cs:1037 |
| 1001 | _io.Values.Where(ShouldIncludeItem).ToArray | resolved | Drilling.Common.Motion.CMotionManager.ST_IO_STATE[] System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CMotionManager.ST_IO_STATE>.ToArray<Drilling.Common.Motion.CMotionManager.ST_IO_STATE>() |
| 1001 | _io.Values.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CMotionManager.ST_IO_STATE> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CMotionManager.ST_IO_STATE>.Where<Drilling.Common.Motion.CMotionManager.ST_IO_STATE>(System.Func<Drilling.Common.Motion.CMotionManager.ST_IO_STATE, bool>) |
| 1007 | NormalizeIoName | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeIoName(string) · Drilling.Common/Motion/CMotionManager.cs:1037 |
| 1013 | _io.Values.Where(ShouldIncludeIo).ToArray | resolved | Drilling.Common.Motion.CMotionManager.ST_IO_STATE[] System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CMotionManager.ST_IO_STATE>.ToArray<Drilling.Common.Motion.CMotionManager.ST_IO_STATE>() |
| 1013 | _io.Values.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CMotionManager.ST_IO_STATE> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CMotionManager.ST_IO_STATE>.Where<Drilling.Common.Motion.CMotionManager.ST_IO_STATE>(System.Func<Drilling.Common.Motion.CMotionManager.ST_IO_STATE, bool>) |
| 1021 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1021 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 1021 | matches.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CMotionManager.ST_IO_STATE>.Select<Drilling.Common.Motion.CMotionManager.ST_IO_STATE, string>(System.Func<Drilling.Common.Motion.CMotionManager.ST_IO_STATE, string>) |
| 1029 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1029 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 1029 | _io.Values.OrderBy(SelectDisplayOrder).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CMotionManager.ST_IO_STATE>.Select<Drilling.Common.Motion.CMotionManager.ST_IO_STATE, string>(System.Func<Drilling.Common.Motion.CMotionManager.ST_IO_STATE, string>) |
| 1029 | _io.Values.OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Motion.CMotionManager.ST_IO_STATE> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CMotionManager.ST_IO_STATE>.OrderBy<Drilling.Common.Motion.CMotionManager.ST_IO_STATE, int>(System.Func<Drilling.Common.Motion.CMotionManager.ST_IO_STATE, int>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 984 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(ioName) |
| 984 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(ioName)) |
| 986 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Motion IO name is empty.") |
| 986 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Motion IO name is empty."); |
| 990 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAddress(ioName) |
| 990 | local-declaration | 지역 변수를 선언합니다: var normalizedAddress = NormalizeAddress(ioName); |
| 990 | variable-initializer | 변수의 초기값을 지정합니다: normalizedAddress = NormalizeAddress(ioName) |
| 991 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _io.TryGetValue(NormalizeIoName(ioName), out var channel) |
| 991 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeIoName(ioName) |
| 991 | if | 조건에 따라 분기합니다: if (_io.TryGetValue(NormalizeIoName(ioName), out var channel)) |
| 993 | return | 호출자에게 값 또는 제어를 반환합니다: return channel; |
| 1001 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _io.Values.Where(ShouldIncludeItem).ToArray() |
| 1001 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _io.Values.Where(ShouldIncludeItem) |
| 1001 | local-declaration | 지역 변수를 선언합니다: var addressMatches = _io.Values.Where(ShouldIncludeItem).ToArray(); |
| 1001 | variable-initializer | 변수의 초기값을 지정합니다: addressMatches = _io.Values.Where(ShouldIncludeItem).ToArray() |
| 1002 | if | 조건에 따라 분기합니다: if (addressMatches.Length == 1) |
| 1004 | return | 호출자에게 값 또는 제어를 반환합니다: return addressMatches[0]; |
| 1007 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeIoName(ioName) |
| 1007 | local-declaration | 지역 변수를 선언합니다: var normalizedName = NormalizeIoName(ioName); |
| 1007 | variable-initializer | 변수의 초기값을 지정합니다: normalizedName = NormalizeIoName(ioName) |
| 1013 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _io.Values.Where(ShouldIncludeIo).ToArray() |
| 1013 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _io.Values.Where(ShouldIncludeIo) |
| 1013 | local-declaration | 지역 변수를 선언합니다: var matches = _io.Values.Where(ShouldIncludeIo).ToArray(); |
| 1013 | variable-initializer | 변수의 초기값을 지정합니다: matches = _io.Values.Where(ShouldIncludeIo).ToArray() |
| 1014 | if | 조건에 따라 분기합니다: if (matches.Length == 1) |
| 1016 | return | 호출자에게 값 또는 제어를 반환합니다: return matches[0]; |
| 1019 | if | 조건에 따라 분기합니다: if (matches.Length > 1) |
| 1021 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Motion IO name is ambiguous: {ioName}. Matches={string.Join(", ", matches.Select(FormatIoReference))}") |
| 1021 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(", ", matches.Select(FormatIoReference)) |
| 1021 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: matches.Select(FormatIoReference) |
| 1021 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Motion IO name is ambiguous: {ioName}. Matches={string.Join(", ", matches.Select(FormatIoReference))}"); |
| 1029 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Motion IO was not registered: {ioName}. Available={string.Join(", ", _io.Values.OrderBy(SelectDisplayOrder).Select(FormatIoReference))}") |
| 1029 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(", ", _io.Values.OrderBy(SelectDisplayOrder).Select(FormatIoReference)) |
| 1029 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _io.Values.OrderBy(SelectDisplayOrder).Select(FormatIoReference) |
| 1029 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _io.Values.OrderBy(SelectDisplayOrder) |
| 1029 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Motion IO was not registered: {ioName}. Available={string.Join(", ", _io.Values.OrderBy(SelectDisplayOrder).Select(FormatIoReference))}"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetIoChannelOrThrow"]
 N0["L984 if"]
 M -->|포함| N0
 N1["L991 if"]
 M -->|포함| N1
 N2["L1002 if"]
 M -->|포함| N2
 N3["L1014 if"]
 M -->|포함| N3
 N4["L1019 if"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ShouldIncludeItem` · L996–999

[Drilling.Common/Motion/CMotionManager.cs:996–999](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L996-L999)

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
| 998 | item.Address.Equals | resolved | bool string.Equals(string?, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 998 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Address.Equals(normalizedAddress, StringComparison.OrdinalIgnoreCase) |
| 998 | return | 호출자에게 값 또는 제어를 반환합니다: return item.Address.Equals(normalizedAddress, StringComparison.OrdinalIgnoreCase); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ShouldIncludeIo` · L1008–1011

[Drilling.Common/Motion/CMotionManager.cs:1008–1011](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1008-L1011)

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
| 1010 | NormalizeIoName(item.Name).Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1010 | NormalizeIoName | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeIoName(string) · Drilling.Common/Motion/CMotionManager.cs:1037 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1010 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeIoName(item.Name).Equals(normalizedName, StringComparison.OrdinalIgnoreCase) |
| 1010 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeIoName(item.Name) |
| 1010 | return | 호출자에게 값 또는 제어를 반환합니다: return NormalizeIoName(item.Name).Equals(normalizedName, StringComparison.OrdinalIgnoreCase); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectDisplayOrder` · L1024–1027

[Drilling.Common/Motion/CMotionManager.cs:1024–1027](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1024-L1027)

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
| 1026 | return | 호출자에게 값 또는 제어를 반환합니다: return item.DisplayOrder; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FormatIoReference` · L1032–1035

[Drilling.Common/Motion/CMotionManager.cs:1032–1035](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1032-L1035)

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
| [Drilling.Common/Motion/CMotionManager.cs:420–420](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L420-L420) | FormatIoReference | False |
| [Drilling.Common/Motion/CMotionManager.cs:536–536](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L536-L536) | FormatIoReference | False |
| [Drilling.Common/Motion/CMotionManager.cs:768–768](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L768-L768) | FormatIoReference | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1034 | return | 호출자에게 값 또는 제어를 반환합니다: return $"{channel.Id}({channel.Address})"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NormalizeIoName` · L1037–1052

[Drilling.Common/Motion/CMotionManager.cs:1037–1052](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1037-L1052)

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
| [Drilling.Common/Motion/CMotionManager.cs:991–991](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L991-L991) | NormalizeIoName | False |
| [Drilling.Common/Motion/CMotionManager.cs:1007–1007](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1007-L1007) | NormalizeIoName | False |
| [Drilling.Common/Motion/CMotionManager.cs:1010–1010](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1010-L1010) | NormalizeIoName | False |
| [Drilling.Common/Motion/CMotionManager.cs:1064–1064](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1064-L1064) | NormalizeIoName | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1044 | value.Trim().ToUpperInvariant().Select(SelectItem).ToArray | resolved | char[] System.Collections.Generic.IEnumerable<char>.ToArray<char>() |
| 1044 | value.Trim().ToUpperInvariant().Select | resolved | System.Collections.Generic.IEnumerable<char> System.Collections.Generic.IEnumerable<char>.Select<char, char>(System.Func<char, char>) |
| 1044 | value.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 1044 | value.Trim | resolved | string string.Trim() |
| 1045 | new string | resolved | string.String(char[]?) |
| 1046 | compact.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 1048 | compact.Replace | resolved | string string.Replace(string, string?, System.StringComparison) |
| 1051 | compact.Trim | resolved | string string.Trim(char) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1044 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim().ToUpperInvariant().Select(SelectItem).ToArray() |
| 1044 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim().ToUpperInvariant().Select(SelectItem) |
| 1044 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim().ToUpperInvariant() |
| 1044 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim() |
| 1044 | local-declaration | 지역 변수를 선언합니다: var chars = value.Trim().ToUpperInvariant().Select(SelectItem).ToArray(); |
| 1044 | variable-initializer | 변수의 초기값을 지정합니다: chars = value.Trim().ToUpperInvariant().Select(SelectItem).ToArray() |
| 1045 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new string (chars) |
| 1045 | local-declaration | 지역 변수를 선언합니다: var compact = new string (chars); |
| 1045 | variable-initializer | 변수의 초기값을 지정합니다: compact = new string (chars) |
| 1046 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: compact.Contains("__", StringComparison.Ordinal) |
| 1046 | while | 조건을 먼저 확인하며 반복합니다: while (compact.Contains("__", StringComparison.Ordinal)) |
| 1048 | assignment | 값을 대상에 대입합니다: compact = compact.Replace("__", "_", StringComparison.Ordinal) |
| 1048 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: compact.Replace("__", "_", StringComparison.Ordinal) |
| 1051 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: compact.Trim('_') |
| 1051 | return | 호출자에게 값 또는 제어를 반환합니다: return compact.Trim('_'); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["NormalizeIoName"]
 N0["L1046 while"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectItem` · L1039–1042

[Drilling.Common/Motion/CMotionManager.cs:1039–1042](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1039-L1042)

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
| 1041 | char.IsLetterOrDigit | resolved | bool char.IsLetterOrDigit(char) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1041 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: char.IsLetterOrDigit(ch) |
| 1041 | conditional-expression | 조건에 따라 결과식을 선택합니다: char.IsLetterOrDigit(ch) ? ch : '_' |
| 1041 | return | 호출자에게 값 또는 제어를 반환합니다: return char.IsLetterOrDigit(ch) ? ch : '_'; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateIo` · L1054–1082

[Drilling.Common/Motion/CMotionManager.cs:1054–1082](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1054-L1082)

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
| [Drilling.Common/Motion/CMotionManager.cs:45–45](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L45-L45) | CreateIo | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1081 | (ioData ?? []).Where(IsUse).Select(BuildIo).ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Motion.CMotionManager.ST_IO_STATE> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CMotionManager.ST_IO_STATE>.ToDictionary<Drilling.Common.Motion.CMotionManager.ST_IO_STATE, string>(System.Func<Drilling.Common.Motion.CMotionManager.ST_IO_STATE, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1081 | (ioData ?? []).Where(IsUse).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CMotionManager.ST_IO_STATE> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_IO_DATA>.Select<Drilling.Common.Motion.ST_IO_DATA, Drilling.Common.Motion.CMotionManager.ST_IO_STATE>(System.Func<Drilling.Common.Motion.ST_IO_DATA, Drilling.Common.Motion.CMotionManager.ST_IO_STATE>) |
| 1081 | (ioData ?? []).Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_IO_DATA> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_IO_DATA>.Where<Drilling.Common.Motion.ST_IO_DATA>(System.Func<Drilling.Common.Motion.ST_IO_DATA, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1081 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (ioData ?? []).Where(IsUse).Select(BuildIo).ToDictionary(SelectId, StringComparer.OrdinalIgnoreCase) |
| 1081 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (ioData ?? []).Where(IsUse).Select(BuildIo) |
| 1081 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (ioData ?? []).Where(IsUse) |
| 1081 | return | 호출자에게 값 또는 제어를 반환합니다: return (ioData ?? []).Where(IsUse).Select(BuildIo).ToDictionary(SelectId, StringComparer.OrdinalIgnoreCase); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `IsUse` · L1056–1059

[Drilling.Common/Motion/CMotionManager.cs:1056–1059](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1056-L1059)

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
| 1058 | return | 호출자에게 값 또는 제어를 반환합니다: return channel.Use; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `BuildIo` · L1061–1074

[Drilling.Common/Motion/CMotionManager.cs:1061–1074](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1061-L1074)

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
| 1063 | new ST_IO_STATE | resolved | Drilling.Common.Motion.CMotionManager.ST_IO_STATE.ST_IO_STATE(string, string, string, bool, bool, string, int, int, string) · Drilling.Common/Motion/CMotionManager.cs:1178 |
| 1064 | NormalizeIoName | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeIoName(string) · Drilling.Common/Motion/CMotionManager.cs:1037 |
| 1065 | NormalizeAddress | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeAddress(string) · Drilling.Common/Motion/CMotionManager.cs:977 |
| 1066 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1066 | channel.Name.Trim | resolved | string string.Trim() |
| 1069 | NormalizeControllerName | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeControllerName(string) · Drilling.Common/Motion/CMotionManager.cs:1109 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1063 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_IO_STATE( NormalizeIoName(channel.Id), NormalizeAddress(channel.Address), string.IsNullOrWhiteSpace(channel.Name) ? channel.Id : channel.Name.Trim(), channel.InitialState, channel.IsOutput, NormalizeControllerName… |
| 1063 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_IO_STATE( NormalizeIoName(channel.Id), NormalizeAddress(channel.Address), string.IsNullOrWhiteSpace(channel.Name) ? channel.Id : channel.Name.Trim(), channel.InitialState, channel.IsOutput, NormalizeControllerName(ch |
| 1064 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeIoName(channel.Id) |
| 1065 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAddress(channel.Address) |
| 1066 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(channel.Name) |
| 1066 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: channel.Name.Trim() |
| 1066 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(channel.Name) ? channel.Id : channel.Name.Trim() |
| 1069 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeControllerName(channel.DevType) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectId` · L1076–1079

[Drilling.Common/Motion/CMotionManager.cs:1076–1079](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1076-L1079)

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
| 1078 | return | 호출자에게 값 또는 제어를 반환합니다: return channel.Id; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NormalizeStationName` · L1084–1087

[Drilling.Common/Motion/CMotionManager.cs:1084–1087](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1084-L1087)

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
| [Drilling.Common/Motion/CMotionManager.cs:245–245](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L245-L245) | NormalizeStationName | False |
| [Drilling.Common/Motion/CMotionManager.cs:729–729](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L729-L729) | NormalizeStationName | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1086 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1086 | stationName.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 1086 | stationName.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1086 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(stationName) |
| 1086 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stationName.Trim().ToUpperInvariant() |
| 1086 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stationName.Trim() |
| 1086 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(stationName) ? "DRILLING" : stationName.Trim().ToUpperInvariant() |
| 1086 | return | 호출자에게 값 또는 제어를 반환합니다: return string.IsNullOrWhiteSpace(stationName) ? "DRILLING" : stationName.Trim().ToUpperInvariant(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetControllerKey` · L1089–1092

[Drilling.Common/Motion/CMotionManager.cs:1089–1092](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1089-L1092)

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
| [Drilling.Common/Motion/CMotionManager.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L58-L58) | GetControllerKey | False |
| [Drilling.Common/Motion/CMotionManager.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L101-L101) | GetControllerKey | False |
| [Drilling.Common/Motion/CMotionManager.cs:158–158](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L158-L158) | GetControllerKey | False |
| [Drilling.Common/Motion/CMotionManager.cs:195–195](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L195-L195) | GetControllerKey | False |
| [Drilling.Common/Motion/CMotionManager.cs:297–297](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L297-L297) | GetControllerKey | False |
| [Drilling.Common/Motion/CMotionManager.cs:395–395](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L395-L395) | GetControllerKey | False |
| [Drilling.Common/Motion/CMotionManager.cs:546–546](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L546-L546) | GetControllerKey | False |
| [Drilling.Common/Motion/CMotionManager.cs:551–551](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L551-L551) | GetControllerKey | False |
| [Drilling.Common/Motion/CMotionManager.cs:581–581](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L581-L581) | GetControllerKey | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1091 | NormalizeControllerName | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeControllerName(string) · Drilling.Common/Motion/CMotionManager.cs:1109 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1091 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeControllerName(controller) |
| 1091 | return | 호출자에게 값 또는 제어를 반환합니다: return $"{NormalizeControllerName(controller)}:{deviceNo}"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LoadMotionControllerTypes` · L1094–1102

[Drilling.Common/Motion/CMotionManager.cs:1094–1102](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1094-L1102)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<string, System.Type> Drilling.Common.Motion.CMotionManager.LoadMotionControllerTypes() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<string, System.Type> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:355:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L16-L16) | LoadMotionControllerTypes | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1101 | typeof(CMotionController).Assembly.GetTypes().Where(ShouldIncludeItem).Select(type => new { Type = type, Attribute = type.GetCustomAttribute<CMotionControllerTypeAttribute>() }).Where(item => item.Attribute is not null && item.Attribute.ControllerNames.Count > 0).SelectMany(item => item.Attribute!.ControllerNames.Select(controller => new { Controll… | resolved | System.Collections.Generic.Dictionary<string, System.Type> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, <anonymous type: string Controller, System.Type Type>>>.ToDictionary<System.Linq.IGrouping<string, <anonymous type: string Controller, System.Type Type>>, string, System.Type>(System.Func<System.Linq.IGrouping<string, <anonymous type: string Controller, System.Type Type>>, string>, System.Func<System.Linq.IGrouping<string, <anonymous type: string Controller, System.Type Type>>, System.Type>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1101 | typeof(CMotionController).Assembly.GetTypes().Where(ShouldIncludeItem).Select(type => new { Type = type, Attribute = type.GetCustomAttribute<CMotionControllerTypeAttribute>() }).Where(item => item.Attribute is not null && item.Attribute.ControllerNames.Count > 0).SelectMany(item => item.Attribute!.ControllerNames.Select(controller => new { Controll… | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, <anonymous type: string Controller, System.Type Type>>> System.Collections.Generic.IEnumerable<<anonymous type: string Controller, System.Type Type>>.GroupBy<<anonymous type: string Controller, System.Type Type>, string>(System.Func<<anonymous type: string Controller, System.Type Type>, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 1101 | typeof(CMotionController).Assembly.GetTypes().Where(ShouldIncludeItem).Select(type => new { Type = type, Attribute = type.GetCustomAttribute<CMotionControllerTypeAttribute>() }).Where(item => item.Attribute is not null && item.Attribute.ControllerNames.Count > 0).SelectMany | resolved | System.Collections.Generic.IEnumerable<<anonymous type: string Controller, System.Type Type>> System.Collections.Generic.IEnumerable<<anonymous type: System.Type Type, Drilling.Common.Motion.CMotionControllerTypeAttribute? Attribute>>.SelectMany<<anonymous type: System.Type Type, Drilling.Common.Motion.CMotionControllerTypeAttribute? Attribute>, <anonymous type: string Controller, System.Type Type>>(System.Func<<anonymous type: System.Type Type, Drilling.Common.Motion.CMotionControllerTypeAttribute? Attribute>, System.Collections.Generic.IEnumerable<<anonymous type: string Controller, System.Type Type>>>) |
| 1101 | typeof(CMotionController).Assembly.GetTypes().Where(ShouldIncludeItem).Select(type => new { Type = type, Attribute = type.GetCustomAttribute<CMotionControllerTypeAttribute>() }).Where | resolved | System.Collections.Generic.IEnumerable<<anonymous type: System.Type Type, Drilling.Common.Motion.CMotionControllerTypeAttribute? Attribute>> System.Collections.Generic.IEnumerable<<anonymous type: System.Type Type, Drilling.Common.Motion.CMotionControllerTypeAttribute? Attribute>>.Where<<anonymous type: System.Type Type, Drilling.Common.Motion.CMotionControllerTypeAttribute? Attribute>>(System.Func<<anonymous type: System.Type Type, Drilling.Common.Motion.CMotionControllerTypeAttribute? Attribute>, bool>) |
| 1101 | typeof(CMotionController).Assembly.GetTypes().Where(ShouldIncludeItem).Select | resolved | System.Collections.Generic.IEnumerable<<anonymous type: System.Type Type, Drilling.Common.Motion.CMotionControllerTypeAttribute? Attribute>> System.Collections.Generic.IEnumerable<System.Type>.Select<System.Type, <anonymous type: System.Type Type, Drilling.Common.Motion.CMotionControllerTypeAttribute? Attribute>>(System.Func<System.Type, <anonymous type: System.Type Type, Drilling.Common.Motion.CMotionControllerTypeAttribute? Attribute>>) |
| 1101 | typeof(CMotionController).Assembly.GetTypes().Where | resolved | System.Collections.Generic.IEnumerable<System.Type> System.Collections.Generic.IEnumerable<System.Type>.Where<System.Type>(System.Func<System.Type, bool>) |
| 1101 | typeof(CMotionController).Assembly.GetTypes | resolved · 동적 구현 선택 가능 | System.Type[] System.Reflection.Assembly.GetTypes() |
| 1101 | type.GetCustomAttribute<CMotionControllerTypeAttribute> | resolved | Drilling.Common.Motion.CMotionControllerTypeAttribute? System.Reflection.MemberInfo.GetCustomAttribute<Drilling.Common.Motion.CMotionControllerTypeAttribute>() |
| 1101 | item.Attribute!.ControllerNames.Select | resolved | System.Collections.Generic.IEnumerable<<anonymous type: string Controller, System.Type Type>> System.Collections.Generic.IEnumerable<string>.Select<string, <anonymous type: string Controller, System.Type Type>>(System.Func<string, <anonymous type: string Controller, System.Type Type>>) |
| 1101 | NormalizeControllerName | resolved | string Drilling.Common.Motion.CMotionManager.NormalizeControllerName(string) · Drilling.Common/Motion/CMotionManager.cs:1109 |
| 1101 | group.First | resolved | <anonymous type: string Controller, System.Type Type> System.Collections.Generic.IEnumerable<<anonymous type: string Controller, System.Type Type>>.First<<anonymous type: string Controller, System.Type Type>>() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CMotionController).Assembly.GetTypes().Where(ShouldIncludeItem).Select(type => new { Type = type, Attribute = type.GetCustomAttribute<CMotionControllerTypeAttribute>() }).Where(item => item.Attribute is not null &… |
| 1101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CMotionController).Assembly.GetTypes().Where(ShouldIncludeItem).Select(type => new { Type = type, Attribute = type.GetCustomAttribute<CMotionControllerTypeAttribute>() }).Where(item => item.Attribute is not null &… |
| 1101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CMotionController).Assembly.GetTypes().Where(ShouldIncludeItem).Select(type => new { Type = type, Attribute = type.GetCustomAttribute<CMotionControllerTypeAttribute>() }).Where(item => item.Attribute is not null &… |
| 1101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CMotionController).Assembly.GetTypes().Where(ShouldIncludeItem).Select(type => new { Type = type, Attribute = type.GetCustomAttribute<CMotionControllerTypeAttribute>() }).Where(item => item.Attribute is not null &… |
| 1101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CMotionController).Assembly.GetTypes().Where(ShouldIncludeItem).Select(type => new { Type = type, Attribute = type.GetCustomAttribute<CMotionControllerTypeAttribute>() }) |
| 1101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CMotionController).Assembly.GetTypes().Where(ShouldIncludeItem) |
| 1101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CMotionController).Assembly.GetTypes() |
| 1101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: type.GetCustomAttribute<CMotionControllerTypeAttribute>() |
| 1101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Attribute!.ControllerNames.Select(controller => new { Controller = NormalizeControllerName(controller), item.Type }) |
| 1101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeControllerName(controller) |
| 1101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.First() |
| 1101 | return | 호출자에게 값 또는 제어를 반환합니다: return typeof(CMotionController).Assembly.GetTypes().Where(ShouldIncludeItem).Select(type => new { Type = type, Attribute = type.GetCustomAttribute<CMotionControllerTypeAttribute>() }).Where(item => item.Attribute is not null && i |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ShouldIncludeItem` · L1096–1099

[Drilling.Common/Motion/CMotionManager.cs:1096–1099](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1096-L1099)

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
| 1098 | typeof(CMotionController).IsAssignableFrom | resolved · 동적 구현 선택 가능 | bool System.Type.IsAssignableFrom(System.Type?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1098 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CMotionController).IsAssignableFrom(type) |
| 1098 | return | 호출자에게 값 또는 제어를 반환합니다: return !type.IsAbstract && typeof(CMotionController).IsAssignableFrom(type); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateMotionControllerNotRegisteredException` · L1104–1107

[Drilling.Common/Motion/CMotionManager.cs:1104–1107](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1104-L1107)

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
| [Drilling.Common/Motion/CMotionManager.cs:114–114](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L114-L114) | CreateMotionControllerNotRegisteredException | False |
| [Drilling.Common/Motion/CMotionManager.cs:397–397](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L397-L397) | CreateMotionControllerNotRegisteredException | False |
| [Drilling.Common/Motion/CMotionManager.cs:426–426](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L426-L426) | CreateMotionControllerNotRegisteredException | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1106 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Motion controller is not registered. DevType={controller}, DevNo={deviceNo}. Add a C*Motion.cs class with CMotionControllerType.") |
| 1106 | return | 호출자에게 값 또는 제어를 반환합니다: return new InvalidOperationException($"Motion controller is not registered. DevType={controller}, DevNo={deviceNo}. Add a C*Motion.cs class with CMotionControllerType."); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NormalizeControllerName` · L1109–1112

[Drilling.Common/Motion/CMotionManager.cs:1109–1112](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1109-L1112)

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
| [Drilling.Common/Motion/CMotionManager.cs:315–315](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L315-L315) | NormalizeControllerName | False |
| [Drilling.Common/Motion/CMotionManager.cs:698–698](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L698-L698) | NormalizeControllerName | False |
| [Drilling.Common/Motion/CMotionManager.cs:1069–1069](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1069-L1069) | NormalizeControllerName | False |
| [Drilling.Common/Motion/CMotionManager.cs:1091–1091](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1091-L1091) | NormalizeControllerName | False |
| [Drilling.Common/Motion/CMotionManager.cs:1101–1101](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1101-L1101) | NormalizeControllerName | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1111 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1111 | value.Trim().ToUpperInvariant().Replace | resolved | string string.Replace(string, string?, System.StringComparison) |
| 1111 | value.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 1111 | value.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(value) |
| 1111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim().ToUpperInvariant().Replace(" ", "", StringComparison.OrdinalIgnoreCase) |
| 1111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim().ToUpperInvariant() |
| 1111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim() |
| 1111 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(value) ? DefaultControllerName : value.Trim().ToUpperInvariant().Replace(" ", "", StringComparison.OrdinalIgnoreCase) |
| 1111 | return | 호출자에게 값 또는 제어를 반환합니다: return string.IsNullOrWhiteSpace(value) ? DefaultControllerName : value.Trim().ToUpperInvariant().Replace(" ", "", StringComparison.OrdinalIgnoreCase); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FormatMotionCommand` · L1114–1128

[Drilling.Common/Motion/CMotionManager.cs:1114–1128](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1114-L1128)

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
| [Drilling.Common/Motion/CMotionManager.cs:442–442](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L442-L442) | FormatMotionCommand | False |
| [Drilling.Common/Motion/CMotionManager.cs:446–446](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L446-L446) | FormatMotionCommand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1127 | command.ToString().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 1127 | command.ToString | resolved · 동적 구현 선택 가능 | string System.Enum.ToString() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1116 | return | 호출자에게 값 또는 제어를 반환합니다: return command switch { EN_MOTION_COMMAND.ServoOn => "SERVO ON", EN_MOTION_COMMAND.ServoOff => "SERVO OFF", EN_MOTION_COMMAND.MoveAbs => "ABS MOVE", EN_MOTION_COMMAND.MoveRel => "REL MOVE", EN_MOTION_COMMAND.ResetAlarm => "RESET A |
| 1116 | switch-expression | 값별 결과식을 선택합니다: command switch { EN_MOTION_COMMAND.ServoOn => "SERVO ON", EN_MOTION_COMMAND.ServoOff => "SERVO OFF", EN_MOTION_COMMAND.MoveAbs => "ABS MOVE", EN_MOTION_COMMAND.MoveRel => "REL MOVE", EN_MOTION_COMMAND.ResetAlarm => "RESET ALARM",  |
| 1127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.ToString().ToUpperInvariant() |
| 1127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.ToString() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FormatMotionCommand"]
 N0["L1116 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FormatAggregateException` · L1130–1139

[Drilling.Common/Motion/CMotionManager.cs:1130–1139](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1130-L1139)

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
| [Drilling.Common/Motion/CMotionManager.cs:524–524](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L524-L524) | FormatAggregateException | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1132 | new List<string> | resolved | System.Collections.Generic.List<string>.List() |
| 1133 | exception.Flatten | resolved | System.AggregateException System.AggregateException.Flatten() |
| 1135 | messages.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1138 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<string>() |
| 1132 | local-declaration | 지역 변수를 선언합니다: var messages = new List<string>(); |
| 1132 | variable-initializer | 변수의 초기값을 지정합니다: messages = new List<string>() |
| 1133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: exception.Flatten() |
| 1133 | foreach | 컬렉션 요소를 순회합니다: foreach (var innerException in exception.Flatten().InnerExceptions) |
| 1135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: messages.Add(innerException.Message) |
| 1138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(" &#124; ", messages) |
| 1138 | return | 호출자에게 값 또는 제어를 반환합니다: return string.Join(" &#124; ", messages); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FormatAggregateException"]
 N0["L1133 foreach"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsOnText` · L1141–1144

[Drilling.Common/Motion/CMotionManager.cs:1141–1144](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1141-L1144)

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
| [Drilling.Common/Motion/CMotionManager.cs:779–779](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L779-L779) | IsOnText | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1143 | value.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 1143 | value.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim().ToUpperInvariant() |
| 1143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim() |
| 1143 | return | 호출자에게 값 또는 제어를 반환합니다: return value.Trim().ToUpperInvariant()is "1" or "ON" or "TRUE" or "YES"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `AxisId` · L1161–1161

[Drilling.Common/Motion/CMotionManager.cs:1161–1161](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1161-L1161)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.AxisId |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:50305:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_AxisId` · L1161–1161

[Drilling.Common/Motion/CMotionManager.cs:1161–1161](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1161-L1161)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.AxisId.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:50305:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Name` · L1162–1162

[Drilling.Common/Motion/CMotionManager.cs:1162–1162](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1162-L1162)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.Name |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:50305:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Name` · L1162–1162

[Drilling.Common/Motion/CMotionManager.cs:1162–1162](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1162-L1162)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.Name.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:50305:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CurrentPosition` · L1163–1163

[Drilling.Common/Motion/CMotionManager.cs:1163–1163](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1163-L1163)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.CurrentPosition |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:50305:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CurrentPosition` · L1163–1163

[Drilling.Common/Motion/CMotionManager.cs:1163–1163](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1163-L1163)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.CurrentPosition.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:50305:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_CurrentPosition` · L1163–1163

[Drilling.Common/Motion/CMotionManager.cs:1163–1163](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1163-L1163)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.CurrentPosition.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:50305:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `TargetPosition` · L1164–1164

[Drilling.Common/Motion/CMotionManager.cs:1164–1164](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1164-L1164)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.TargetPosition |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:50305:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_TargetPosition` · L1164–1164

[Drilling.Common/Motion/CMotionManager.cs:1164–1164](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1164-L1164)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.TargetPosition.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:50305:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_TargetPosition` · L1164–1164

[Drilling.Common/Motion/CMotionManager.cs:1164–1164](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1164-L1164)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.TargetPosition.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:50305:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CommandPosition` · L1165–1165

[Drilling.Common/Motion/CMotionManager.cs:1165–1165](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1165-L1165)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.CommandPosition |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:50305:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CommandPosition` · L1165–1165

[Drilling.Common/Motion/CMotionManager.cs:1165–1165](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1165-L1165)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.CommandPosition.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:50305:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_CommandPosition` · L1165–1165

[Drilling.Common/Motion/CMotionManager.cs:1165–1165](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1165-L1165)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.CommandPosition.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:50305:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `FeedbackVelocity` · L1166–1166

[Drilling.Common/Motion/CMotionManager.cs:1166–1166](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1166-L1166)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.FeedbackVelocity |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:50305:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_FeedbackVelocity` · L1166–1166

[Drilling.Common/Motion/CMotionManager.cs:1166–1166](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1166-L1166)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.FeedbackVelocity.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:50305:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_FeedbackVelocity` · L1166–1166

[Drilling.Common/Motion/CMotionManager.cs:1166–1166](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1166-L1166)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.FeedbackVelocity.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:50305:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `FeedbackAcceleration` · L1167–1167

[Drilling.Common/Motion/CMotionManager.cs:1167–1167](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1167-L1167)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.FeedbackAcceleration |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:50305:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_FeedbackAcceleration` · L1167–1167

[Drilling.Common/Motion/CMotionManager.cs:1167–1167](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1167-L1167)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.FeedbackAcceleration.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:50305:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_FeedbackAcceleration` · L1167–1167

[Drilling.Common/Motion/CMotionManager.cs:1167–1167](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1167-L1167)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.FeedbackAcceleration.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:50305:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `SimulationLastTimestamp` · L1168–1168

[Drilling.Common/Motion/CMotionManager.cs:1168–1168](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1168-L1168)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.SimulationLastTimestamp |
| 접근/수식자 | Public / public |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:50305:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1168 | Stopwatch.GetTimestamp | resolved | long System.Diagnostics.Stopwatch.GetTimestamp() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetTimestamp() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_SimulationLastTimestamp` · L1168–1168

[Drilling.Common/Motion/CMotionManager.cs:1168–1168](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1168-L1168)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.SimulationLastTimestamp.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:50305:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_SimulationLastTimestamp` · L1168–1168

[Drilling.Common/Motion/CMotionManager.cs:1168–1168](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1168-L1168)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.SimulationLastTimestamp.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:50305:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | long | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ServoOn` · L1169–1169

[Drilling.Common/Motion/CMotionManager.cs:1169–1169](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1169-L1169)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.ServoOn |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:50305:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ServoOn` · L1169–1169

[Drilling.Common/Motion/CMotionManager.cs:1169–1169](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1169-L1169)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.ServoOn.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:50305:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_ServoOn` · L1169–1169

[Drilling.Common/Motion/CMotionManager.cs:1169–1169](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1169-L1169)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.ServoOn.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:50305:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `HomeCompleted` · L1170–1170

[Drilling.Common/Motion/CMotionManager.cs:1170–1170](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1170-L1170)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.HomeCompleted |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:50305:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_HomeCompleted` · L1170–1170

[Drilling.Common/Motion/CMotionManager.cs:1170–1170](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1170-L1170)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.HomeCompleted.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:50305:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_HomeCompleted` · L1170–1170

[Drilling.Common/Motion/CMotionManager.cs:1170–1170](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1170-L1170)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.HomeCompleted.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:50305:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `LimitPlusOn` · L1171–1171

[Drilling.Common/Motion/CMotionManager.cs:1171–1171](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1171-L1171)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.LimitPlusOn |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:50305:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_LimitPlusOn` · L1171–1171

[Drilling.Common/Motion/CMotionManager.cs:1171–1171](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1171-L1171)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.LimitPlusOn.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:50305:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_LimitPlusOn` · L1171–1171

[Drilling.Common/Motion/CMotionManager.cs:1171–1171](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1171-L1171)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.LimitPlusOn.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:50305:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `LimitMinusOn` · L1172–1172

[Drilling.Common/Motion/CMotionManager.cs:1172–1172](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1172-L1172)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.LimitMinusOn |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:50305:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_LimitMinusOn` · L1172–1172

[Drilling.Common/Motion/CMotionManager.cs:1172–1172](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1172-L1172)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.LimitMinusOn.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:50305:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_LimitMinusOn` · L1172–1172

[Drilling.Common/Motion/CMotionManager.cs:1172–1172](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1172-L1172)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.LimitMinusOn.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:50305:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `AlarmOn` · L1173–1173

[Drilling.Common/Motion/CMotionManager.cs:1173–1173](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1173-L1173)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.AlarmOn |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:50305:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_AlarmOn` · L1173–1173

[Drilling.Common/Motion/CMotionManager.cs:1173–1173](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1173-L1173)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.AlarmOn.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:50305:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_AlarmOn` · L1173–1173

[Drilling.Common/Motion/CMotionManager.cs:1173–1173](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1173-L1173)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.AlarmOn.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:50305:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `StatusOffline` · L1174–1174

[Drilling.Common/Motion/CMotionManager.cs:1174–1174](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1174-L1174)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.StatusOffline |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:50305:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_StatusOffline` · L1174–1174

[Drilling.Common/Motion/CMotionManager.cs:1174–1174](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1174-L1174)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.StatusOffline.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:50305:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_StatusOffline` · L1174–1174

[Drilling.Common/Motion/CMotionManager.cs:1174–1174](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1174-L1174)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.StatusOffline.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:50305:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `DisplayOrder` · L1175–1175

[Drilling.Common/Motion/CMotionManager.cs:1175–1175](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1175-L1175)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.DisplayOrder |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:50305:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_DisplayOrder` · L1175–1175

[Drilling.Common/Motion/CMotionManager.cs:1175–1175](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1175-L1175)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Motion.CMotionManager.ST_AXIS_STATE.DisplayOrder.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:50305:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Id` · L1180–1180

[Drilling.Common/Motion/CMotionManager.cs:1180–1180](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1180-L1180)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionManager.ST_IO_STATE.Id |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:51713:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Id` · L1180–1180

[Drilling.Common/Motion/CMotionManager.cs:1180–1180](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1180-L1180)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionManager.ST_IO_STATE.Id.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:51713:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Address` · L1181–1181

[Drilling.Common/Motion/CMotionManager.cs:1181–1181](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1181-L1181)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionManager.ST_IO_STATE.Address |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:51713:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Address` · L1181–1181

[Drilling.Common/Motion/CMotionManager.cs:1181–1181](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1181-L1181)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionManager.ST_IO_STATE.Address.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:51713:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Name` · L1182–1182

[Drilling.Common/Motion/CMotionManager.cs:1182–1182](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1182-L1182)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionManager.ST_IO_STATE.Name |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:51713:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Name` · L1182–1182

[Drilling.Common/Motion/CMotionManager.cs:1182–1182](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1182-L1182)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionManager.ST_IO_STATE.Name.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:51713:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsOn` · L1183–1183

[Drilling.Common/Motion/CMotionManager.cs:1183–1183](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1183-L1183)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CMotionManager.ST_IO_STATE.IsOn |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:51713:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsOn` · L1183–1183

[Drilling.Common/Motion/CMotionManager.cs:1183–1183](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1183-L1183)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CMotionManager.ST_IO_STATE.IsOn.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:51713:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_IsOn` · L1183–1183

[Drilling.Common/Motion/CMotionManager.cs:1183–1183](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1183-L1183)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CMotionManager.ST_IO_STATE.IsOn.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:51713:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsOutput` · L1184–1184

[Drilling.Common/Motion/CMotionManager.cs:1184–1184](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1184-L1184)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CMotionManager.ST_IO_STATE.IsOutput |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:51713:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsOutput` · L1184–1184

[Drilling.Common/Motion/CMotionManager.cs:1184–1184](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1184-L1184)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CMotionManager.ST_IO_STATE.IsOutput.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:51713:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `DevType` · L1185–1185

[Drilling.Common/Motion/CMotionManager.cs:1185–1185](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1185-L1185)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionManager.ST_IO_STATE.DevType |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:51713:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_DevType` · L1185–1185

[Drilling.Common/Motion/CMotionManager.cs:1185–1185](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1185-L1185)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionManager.ST_IO_STATE.DevType.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:51713:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `DevNo` · L1186–1186

[Drilling.Common/Motion/CMotionManager.cs:1186–1186](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1186-L1186)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Motion.CMotionManager.ST_IO_STATE.DevNo |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:51713:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_DevNo` · L1186–1186

[Drilling.Common/Motion/CMotionManager.cs:1186–1186](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1186-L1186)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Motion.CMotionManager.ST_IO_STATE.DevNo.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:51713:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `DisplayOrder` · L1187–1187

[Drilling.Common/Motion/CMotionManager.cs:1187–1187](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1187-L1187)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Motion.CMotionManager.ST_IO_STATE.DisplayOrder |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:51713:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_DisplayOrder` · L1187–1187

[Drilling.Common/Motion/CMotionManager.cs:1187–1187](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1187-L1187)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Motion.CMotionManager.ST_IO_STATE.DisplayOrder.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:51713:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Description` · L1188–1188

[Drilling.Common/Motion/CMotionManager.cs:1188–1188](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1188-L1188)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionManager.ST_IO_STATE.Description |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:51713:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Description` · L1188–1188

[Drilling.Common/Motion/CMotionManager.cs:1188–1188](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1188-L1188)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionManager.ST_IO_STATE.Description.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:51713:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `StageY` · L1194–1194

[Drilling.Common/Motion/CMotionManager.cs:1194–1194](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1194-L1194)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS.StageY |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:52397:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `ReviewX` · L1195–1195

[Drilling.Common/Motion/CMotionManager.cs:1195–1195](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1195-L1195)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS.ReviewX |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:52397:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsMoving` · L1200–1200

[Drilling.Common/Motion/CMotionManager.cs:1200–1200](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1200-L1200)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.ST_MANUAL_STAGE_SIMULATION_AXIS.IsMoving |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:52485:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsMoving` · L1200–1200

[Drilling.Common/Motion/CMotionManager.cs:1200–1200](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1200-L1200)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.ST_MANUAL_STAGE_SIMULATION_AXIS.IsMoving.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:52485:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_IsMoving` · L1200–1200

[Drilling.Common/Motion/CMotionManager.cs:1200–1200](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1200-L1200)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.ST_MANUAL_STAGE_SIMULATION_AXIS.IsMoving.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:52485:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `MoveSpeed` · L1206–1206

[Drilling.Common/Motion/CMotionManager.cs:1206–1206](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1206-L1206)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CManualStageMotionSimulation.MoveSpeed |
| 접근/수식자 | Public / public, const |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:52751:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1206 | variable-initializer | 변수의 초기값을 지정합니다: MoveSpeed = 5.0 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sync` · L1207–1207

[Drilling.Common/Motion/CMotionManager.cs:1207–1207](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1207-L1207)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | object Drilling.Common.Motion.CManualStageMotionSimulation._sync |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | object |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:52751:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1207 | new | resolved | object.Object() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 1207 | variable-initializer | 변수의 초기값을 지정합니다: _sync = new() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_clock` · L1208–1208

[Drilling.Common/Motion/CMotionManager.cs:1208–1208](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1208-L1208)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<double> Drilling.Common.Motion.CManualStageMotionSimulation._clock |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Func<double> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:52751:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1208 | Stopwatch.GetTimestamp | resolved | long System.Diagnostics.Stopwatch.GetTimestamp() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetTimestamp() |
| 1208 | variable-initializer | 변수의 초기값을 지정합니다: _clock = elapsedSeconds ?? (() => (double)Stopwatch.GetTimestamp() / Stopwatch.Frequency) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_axes` · L1209–1213

[Drilling.Common/Motion/CMotionManager.cs:1209–1213](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1209-L1213)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, Drilling.Common.Motion.CManualStageMotionSimulation.AxisState> Drilling.Common.Motion.CManualStageMotionSimulation._axes |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.Dictionary<Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, Drilling.Common.Motion.CManualStageMotionSimulation.AxisState> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:52751:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1209 | new | resolved | System.Collections.Generic.Dictionary<Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, Drilling.Common.Motion.CManualStageMotionSimulation.AxisState>.Dictionary() |
| 1211 | new | resolved | Drilling.Common.Motion.CManualStageMotionSimulation.AxisState.AxisState() · Drilling.Common/Motion/CMotionManager.cs:1368 |
| 1212 | new | resolved | Drilling.Common.Motion.CManualStageMotionSimulation.AxisState.AxisState() · Drilling.Common/Motion/CMotionManager.cs:1368 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { [EN_MANUAL_STAGE_AXIS.StageY] = new(), [EN_MANUAL_STAGE_AXIS.ReviewX] = new() } |
| 1209 | variable-initializer | 변수의 초기값을 지정합니다: _axes = new() { [EN_MANUAL_STAGE_AXIS.StageY] = new(), [EN_MANUAL_STAGE_AXIS.ReviewX] = new() } |
| 1211 | assignment | 값을 대상에 대입합니다: [EN_MANUAL_STAGE_AXIS.StageY] = new() |
| 1211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 1212 | assignment | 값을 대상에 대입합니다: [EN_MANUAL_STAGE_AXIS.ReviewX] = new() |
| 1212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_updatedAt` · L1214–1214

[Drilling.Common/Motion/CMotionManager.cs:1214–1214](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1214-L1214)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.Common.Motion.CManualStageMotionSimulation._updatedAt |
| 접근/수식자 | Private / private |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:52751:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lease` · L1215–1215

[Drilling.Common/Motion/CMotionManager.cs:1215–1215](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1215-L1215)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.CManualStageMotionSimulation.MotionLease? Drilling.Common.Motion.CManualStageMotionSimulation._lease |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Motion.CManualStageMotionSimulation.MotionLease? |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:52751:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsReserved` · L1216–1223

[Drilling.Common/Motion/CMotionManager.cs:1216–1223](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1216-L1223)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CManualStageMotionSimulation.IsReserved |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:52751:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsReserved` · L1218–1222

[Drilling.Common/Motion/CMotionManager.cs:1218–1222](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1218-L1222)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CManualStageMotionSimulation.IsReserved.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:52751:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1220 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_sync) |
| 1221 | return | 호출자에게 값 또는 제어를 반환합니다: return _lease is not null; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["get_IsReserved"]
 N0["L1220 lock"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AcquireExclusiveMotion` · L1225–1234

[Drilling.Common/Motion/CMotionManager.cs:1225–1234](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1225-L1234)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.CManualStageMotionSimulation.MotionLease Drilling.Common.Motion.CManualStageMotionSimulation.AcquireExclusiveMotion(bool) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.Common.Motion.CManualStageMotionSimulation.MotionLease |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:52751:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| allowStageYMoving | bool | None | True / false |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Station/CStageReviewSequences.cs:258–258](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Station/CStageReviewSequences.cs#L258-L258) | _motion.AcquireExclusiveMotion | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1229 | Advance | resolved | void Drilling.Common.Motion.CManualStageMotionSimulation.Advance() · Drilling.Common/Motion/CMotionManager.cs:1325 |
| 1230 | _axes.Where(pair => !allowStageYMoving &#124;&#124; pair.Key == EN_MANUAL_STAGE_AXIS.ReviewX).Any | resolved | bool System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, Drilling.Common.Motion.CManualStageMotionSimulation.AxisState>>.Any<System.Collections.Generic.KeyValuePair<Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, Drilling.Common.Motion.CManualStageMotionSimulation.AxisState>>(System.Func<System.Collections.Generic.KeyValuePair<Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, Drilling.Common.Motion.CManualStageMotionSimulation.AxisState>, bool>) |
| 1230 | _axes.Where | resolved | System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, Drilling.Common.Motion.CManualStageMotionSimulation.AxisState>> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, Drilling.Common.Motion.CManualStageMotionSimulation.AxisState>>.Where<System.Collections.Generic.KeyValuePair<Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, Drilling.Common.Motion.CManualStageMotionSimulation.AxisState>>(System.Func<System.Collections.Generic.KeyValuePair<Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, Drilling.Common.Motion.CManualStageMotionSimulation.AxisState>, bool>) |
| 1231 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1232 | new MotionLease | resolved | Drilling.Common.Motion.CManualStageMotionSimulation.MotionLease.MotionLease(Drilling.Common.Motion.CManualStageMotionSimulation) · Drilling.Common/Motion/CMotionManager.cs:1381 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1227 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_sync) |
| 1229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Advance() |
| 1230 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axes.Where(pair => !allowStageYMoving &#124;&#124; pair.Key == EN_MANUAL_STAGE_AXIS.ReviewX).Any(pair => pair.Value.Speed != 0 &#124;&#124; pair.Value.Target.HasValue) |
| 1230 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axes.Where(pair => !allowStageYMoving &#124;&#124; pair.Key == EN_MANUAL_STAGE_AXIS.ReviewX) |
| 1230 | if | 조건에 따라 분기합니다: if (_lease is not null &#124;&#124; _axes.Where(pair => !allowStageYMoving &#124;&#124; pair.Key == EN_MANUAL_STAGE_AXIS.ReviewX).Any(pair => pair.Value.Speed != 0 &#124;&#124; pair.Value.Target.HasValue)) |
| 1231 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Stage가 사용 중입니다. 정지 후 다시 실행해 주세요.") |
| 1231 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Stage가 사용 중입니다. 정지 후 다시 실행해 주세요."); |
| 1232 | assignment | 값을 대상에 대입합니다: _lease = new MotionLease(this) |
| 1232 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new MotionLease(this) |
| 1232 | return | 호출자에게 값 또는 제어를 반환합니다: return _lease = new MotionLease(this); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AcquireExclusiveMotion"]
 N0["L1227 lock"]
 M -->|포함| N0
 N1["L1230 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetSnapshot` · L1236–1243

[Drilling.Common/Motion/CMotionManager.cs:1236–1243](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1236-L1243)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MANUAL_STAGE_SIMULATION_AXIS> Drilling.Common.Motion.CManualStageMotionSimulation.GetSnapshot() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MANUAL_STAGE_SIMULATION_AXIS> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:52751:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CInterfaceManager.cs:2244–2244](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Interface/CInterfaceManager.cs#L2244-L2244) | GetStageMotionSimulation(deviceNo).GetSnapshot | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:228–228](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L228-L228) | _simulation.GetSnapshot | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:331–331](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L331-L331) | _simulation.GetSnapshot | False |
| [Drilling.UI/Menu/Menus/CMenuManual.cs:7474–7474](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuManual.cs#L7474-L7474) | _simulation().GetSnapshot | False |
| [Drilling.UI/Menu/Menus/CMenuManual.cs:7508–7508](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuManual.cs#L7508-L7508) | _simulation().GetSnapshot | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1240 | Advance | resolved | void Drilling.Common.Motion.CManualStageMotionSimulation.Advance() · Drilling.Common/Motion/CMotionManager.cs:1325 |
| 1241 | _axes.Select(pair => new ST_MANUAL_STAGE_SIMULATION_AXIS(pair.Key, pair.Value.Position, pair.Value.Speed) { IsMoving = pair.Value.Target.HasValue &#124;&#124; pair.Value.Speed != 0 }).ToArray | resolved | Drilling.Common.Motion.ST_MANUAL_STAGE_SIMULATION_AXIS[] System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MANUAL_STAGE_SIMULATION_AXIS>.ToArray<Drilling.Common.Motion.ST_MANUAL_STAGE_SIMULATION_AXIS>() |
| 1241 | _axes.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MANUAL_STAGE_SIMULATION_AXIS> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, Drilling.Common.Motion.CManualStageMotionSimulation.AxisState>>.Select<System.Collections.Generic.KeyValuePair<Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, Drilling.Common.Motion.CManualStageMotionSimulation.AxisState>, Drilling.Common.Motion.ST_MANUAL_STAGE_SIMULATION_AXIS>(System.Func<System.Collections.Generic.KeyValuePair<Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, Drilling.Common.Motion.CManualStageMotionSimulation.AxisState>, Drilling.Common.Motion.ST_MANUAL_STAGE_SIMULATION_AXIS>) |
| 1241 | new ST_MANUAL_STAGE_SIMULATION_AXIS | resolved | Drilling.Common.Motion.ST_MANUAL_STAGE_SIMULATION_AXIS.ST_MANUAL_STAGE_SIMULATION_AXIS(Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, double, double) · Drilling.Common/Motion/CMotionManager.cs:1198 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1238 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_sync) |
| 1240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Advance() |
| 1241 | assignment | 값을 대상에 대입합니다: IsMoving = pair.Value.Target.HasValue &#124;&#124; pair.Value.Speed != 0 |
| 1241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axes.Select(pair => new ST_MANUAL_STAGE_SIMULATION_AXIS(pair.Key, pair.Value.Position, pair.Value.Speed) { IsMoving = pair.Value.Target.HasValue &#124;&#124; pair.Value.Speed != 0 }).ToArray() |
| 1241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axes.Select(pair => new ST_MANUAL_STAGE_SIMULATION_AXIS(pair.Key, pair.Value.Position, pair.Value.Speed) { IsMoving = pair.Value.Target.HasValue &#124;&#124; pair.Value.Speed != 0 }) |
| 1241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_STAGE_SIMULATION_AXIS(pair.Key, pair.Value.Position, pair.Value.Speed) { IsMoving = pair.Value.Target.HasValue &#124;&#124; pair.Value.Speed != 0 } |
| 1241 | return | 호출자에게 값 또는 제어를 반환합니다: return _axes.Select(pair => new ST_MANUAL_STAGE_SIMULATION_AXIS(pair.Key, pair.Value.Position, pair.Value.Speed) { IsMoving = pair.Value.Target.HasValue &#124;&#124; pair.Value.Speed != 0 }).ToArray(); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetSnapshot"]
 N0["L1238 lock"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Move` · L1245–1245

[Drilling.Common/Motion/CMotionManager.cs:1245–1245](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1245-L1245)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CManualStageMotionSimulation.Move(Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, double, bool, double) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:52751:ClassDeclaration |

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
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:263–263](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L263-L263) | _simulation.Move | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:329–329](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L329-L329) | _simulation.Move | False |
| [Drilling.UI/Menu/Menus/CMenuManual.cs:7517–7517](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuManual.cs#L7517-L7517) | _simulation!().Move | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1245 | MoveCore | resolved | void Drilling.Common.Motion.CManualStageMotionSimulation.MoveCore(Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, double, bool, double, Drilling.Common.Motion.CManualStageMotionSimulation.MotionLease?, double?) · Drilling.Common/Motion/CMotionManager.cs:1246 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MoveCore(axis, value, relative, speed, null) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `MoveCore` · L1246–1268

[Drilling.Common/Motion/CMotionManager.cs:1246–1268](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1246-L1268)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CManualStageMotionSimulation.MoveCore(Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, double, bool, double, Drilling.Common.Motion.CManualStageMotionSimulation.MotionLease?, double?) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:52751:ClassDeclaration |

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
| [Drilling.Common/Motion/CMotionManager.cs:1245–1245](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1245-L1245) | MoveCore | False |
| [Drilling.Common/Motion/CMotionManager.cs:1382–1382](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1382-L1382) | _owner.MoveCore | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1248 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1249 | new ArgumentException | resolved | System.ArgumentException.ArgumentException(string?) |
| 1250 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1251 | new ArgumentException | resolved | System.ArgumentException.ArgumentException(string?) |
| 1254 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1255 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1256 | Advance | resolved | void Drilling.Common.Motion.CManualStageMotionSimulation.Advance() · Drilling.Common/Motion/CMotionManager.cs:1325 |
| 1259 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1260 | new ArgumentException | resolved | System.ArgumentException.ArgumentException(string?) |
| 1261 | new CTrapezoidalMotion | resolved | Drilling.Common.Motion.CTrapezoidalMotion.CTrapezoidalMotion(double, double, double, double?) · Drilling.Common/Motion/CMotionManager.cs:1795 |
| 1261 | Math.Abs | resolved | double System.Math.Abs(double) |
| 1263 | Math.Sign | resolved | int System.Math.Sign(double) |
| 1265 | _clock | resolved · 동적 구현 선택 가능 | double System.Func<double>.Invoke() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1248 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(value) |
| 1248 | if | 조건에 따라 분기합니다: if (!double.IsFinite(value)) |
| 1249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentException("이동값은 유한한 숫자로 입력해 주세요.") |
| 1249 | throw | 예외를 발생/전달합니다: throw new ArgumentException("이동값은 유한한 숫자로 입력해 주세요."); |
| 1250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(speed) |
| 1250 | if | 조건에 따라 분기합니다: if (!double.IsFinite(speed) &#124;&#124; speed <= 0) |
| 1251 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentException("이동 속도는 0보다 큰 유한한 숫자로 입력해 주세요.") |
| 1251 | throw | 예외를 발생/전달합니다: throw new ArgumentException("이동 속도는 0보다 큰 유한한 숫자로 입력해 주세요."); |
| 1252 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_sync) |
| 1254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_lease, owner) |
| 1254 | if | 조건에 따라 분기합니다: if (!ReferenceEquals(_lease, owner)) |
| 1255 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("MOF 실행 중에는 Stage 이동값을 변경할 수 없습니다.") |
| 1255 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("MOF 실행 중에는 Stage 이동값을 변경할 수 없습니다."); |
| 1256 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Advance() |
| 1257 | local-declaration | 지역 변수를 선언합니다: var state = _axes[axis]; |
| 1257 | variable-initializer | 변수의 초기값을 지정합니다: state = _axes[axis] |
| 1258 | conditional-expression | 조건에 따라 결과식을 선택합니다: relative ? state.Position + value : value |
| 1258 | local-declaration | 지역 변수를 선언합니다: var target = relative ? state.Position + value : value; |
| 1258 | variable-initializer | 변수의 초기값을 지정합니다: target = relative ? state.Position + value : value |
| 1259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(target) |
| 1259 | if | 조건에 따라 분기합니다: if (!double.IsFinite(target)) |
| 1260 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentException("계산된 목표 위치가 범위를 벗어났습니다.") |
| 1260 | throw | 예외를 발생/전달합니다: throw new ArgumentException("계산된 목표 위치가 범위를 벗어났습니다."); |
| 1261 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CTrapezoidalMotion(Math.Abs(target - state.Position), speed, acceleration.Value) |
| 1261 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(target - state.Position) |
| 1261 | conditional-expression | 조건에 따라 결과식을 선택합니다: acceleration.HasValue ? new CTrapezoidalMotion(Math.Abs(target - state.Position), speed, acceleration.Value) : null |
| 1261 | local-declaration | 지역 변수를 선언합니다: var profile = acceleration.HasValue ? new CTrapezoidalMotion(Math.Abs(target - state.Position), speed, acceleration.Value) : null; |
| 1261 | variable-initializer | 변수의 초기값을 지정합니다: profile = acceleration.HasValue ? new CTrapezoidalMotion(Math.Abs(target - state.Position), speed, acceleration.Value) : null |
| 1262 | assignment | 값을 대상에 대입합니다: state.Target = target == state.Position ? null : target |
| 1262 | conditional-expression | 조건에 따라 결과식을 선택합니다: target == state.Position ? null : target |
| 1263 | assignment | 값을 대상에 대입합니다: state.Speed = Math.Sign(target - state.Position) * speed |
| 1263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sign(target - state.Position) |
| 1264 | assignment | 값을 대상에 대입합니다: state.Profile = state.Target.HasValue ? profile : null |
| 1264 | conditional-expression | 조건에 따라 결과식을 선택합니다: state.Target.HasValue ? profile : null |
| 1265 | assignment | 값을 대상에 대입합니다: state.ProfileStart = _clock() |
| 1265 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _clock() |
| 1266 | assignment | 값을 대상에 대입합니다: state.ProfileOrigin = state.Position |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["MoveCore"]
 N0["L1248 if"]
 M -->|포함| N0
 N1["L1250 if"]
 M -->|포함| N1
 N2["L1252 lock"]
 M -->|포함| N2
 N3["L1254 if"]
 N2 -->|포함| N3
 N4["L1259 if"]
 N2 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `StartJog` · L1270–1288

[Drilling.Common/Motion/CMotionManager.cs:1270–1288](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1270-L1288)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CManualStageMotionSimulation.StartJog(Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, int) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:52751:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS | None | False /  |
| direction | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:284–284](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L284-L284) | _simulation.StartJog | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1273 | new ArgumentException | resolved | System.ArgumentException.ArgumentException(string?) |
| 1277 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1278 | Advance | resolved | void Drilling.Common.Motion.CManualStageMotionSimulation.Advance() · Drilling.Common/Motion/CMotionManager.cs:1325 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1272 | if | 조건에 따라 분기합니다: if (direction is not (-1 or 1)) |
| 1273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentException("JOG 방향을 확인해 주세요.") |
| 1273 | throw | 예외를 발생/전달합니다: throw new ArgumentException("JOG 방향을 확인해 주세요."); |
| 1274 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_sync) |
| 1276 | if | 조건에 따라 분기합니다: if (_lease is not null) |
| 1277 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("MOF 실행 중에는 JOG를 사용할 수 없습니다.") |
| 1277 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("MOF 실행 중에는 JOG를 사용할 수 없습니다."); |
| 1278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Advance() |
| 1279 | foreach | 컬렉션 요소를 순회합니다: foreach (var state in _axes.Values) |
| 1281 | assignment | 값을 대상에 대입합니다: state.Speed = 0 |
| 1282 | assignment | 값을 대상에 대입합니다: state.Target = null |
| 1283 | assignment | 값을 대상에 대입합니다: state.Profile = null |
| 1286 | assignment | 값을 대상에 대입합니다: _axes[axis].Speed = direction * MoveSpeed |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["StartJog"]
 N0["L1272 if"]
 M -->|포함| N0
 N1["L1274 lock"]
 M -->|포함| N1
 N2["L1276 if"]
 N1 -->|포함| N2
 N3["L1279 foreach"]
 N1 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Stop` · L1290–1302

[Drilling.Common/Motion/CMotionManager.cs:1290–1302](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1290-L1302)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CManualStageMotionSimulation.Stop() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:52751:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:364–364](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L364-L364) | _simulation.Stop | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1294 | Advance | resolved | void Drilling.Common.Motion.CManualStageMotionSimulation.Advance() · Drilling.Common/Motion/CMotionManager.cs:1325 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1292 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_sync) |
| 1294 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Advance() |
| 1295 | foreach | 컬렉션 요소를 순회합니다: foreach (var state in _axes.Values) |
| 1297 | assignment | 값을 대상에 대입합니다: state.Speed = 0 |
| 1298 | assignment | 값을 대상에 대입합니다: state.Target = null |
| 1299 | assignment | 값을 대상에 대입합니다: state.Profile = null |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Stop"]
 N0["L1292 lock"]
 M -->|포함| N0
 N1["L1295 foreach"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `StopJog` · L1304–1312

[Drilling.Common/Motion/CMotionManager.cs:1304–1312](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1304-L1312)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CManualStageMotionSimulation.StopJog() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:52751:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:186–186](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L186-L186) | _simulation.StopJog | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:354–354](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L354-L354) | _simulation.StopJog | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1308 | Advance | resolved | void Drilling.Common.Motion.CManualStageMotionSimulation.Advance() · Drilling.Common/Motion/CMotionManager.cs:1325 |
| 1309 | _axes.Values.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CManualStageMotionSimulation.AxisState> System.Collections.Generic.IEnumerable<Drilling.Common.Motion.CManualStageMotionSimulation.AxisState>.Where<Drilling.Common.Motion.CManualStageMotionSimulation.AxisState>(System.Func<Drilling.Common.Motion.CManualStageMotionSimulation.AxisState, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1306 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_sync) |
| 1308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Advance() |
| 1309 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _axes.Values.Where(state => state.Target is null) |
| 1309 | foreach | 컬렉션 요소를 순회합니다: foreach (var state in _axes.Values.Where(state => state.Target is null)) |
| 1310 | assignment | 값을 대상에 대입합니다: state.Speed = 0 |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["StopJog"]
 N0["L1306 lock"]
 M -->|포함| N0
 N1["L1309 foreach"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Stop` · L1314–1323

[Drilling.Common/Motion/CMotionManager.cs:1314–1323](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1314-L1323)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CManualStageMotionSimulation.Stop(Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:52751:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Station/CStageReviewSequences.cs:497–497](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Station/CStageReviewSequences.cs#L497-L497) | .Stop | False |
| [Drilling.Common/Station/CStageReviewSequences.cs:499–499](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Station/CStageReviewSequences.cs#L499-L499) | .Stop | False |
| [Drilling.UI/Menu/Menus/CMenuManual.cs:7542–7542](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuManual.cs#L7542-L7542) | _simulation!().Stop | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1318 | Advance | resolved | void Drilling.Common.Motion.CManualStageMotionSimulation.Advance() · Drilling.Common/Motion/CMotionManager.cs:1325 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1316 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_sync) |
| 1318 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Advance() |
| 1319 | assignment | 값을 대상에 대입합니다: _axes[axis].Speed = 0 |
| 1320 | assignment | 값을 대상에 대입합니다: _axes[axis].Target = null |
| 1321 | assignment | 값을 대상에 대입합니다: _axes[axis].Profile = null |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Stop"]
 N0["L1316 lock"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Advance` · L1325–1366

[Drilling.Common/Motion/CMotionManager.cs:1325–1366](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1325-L1366)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CManualStageMotionSimulation.Advance() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:52751:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:1229–1229](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1229-L1229) | Advance | False |
| [Drilling.Common/Motion/CMotionManager.cs:1240–1240](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1240-L1240) | Advance | False |
| [Drilling.Common/Motion/CMotionManager.cs:1256–1256](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1256-L1256) | Advance | False |
| [Drilling.Common/Motion/CMotionManager.cs:1278–1278](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1278-L1278) | Advance | False |
| [Drilling.Common/Motion/CMotionManager.cs:1294–1294](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1294-L1294) | Advance | False |
| [Drilling.Common/Motion/CMotionManager.cs:1308–1308](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1308-L1308) | Advance | False |
| [Drilling.Common/Motion/CMotionManager.cs:1318–1318](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1318-L1318) | Advance | False |
| [Drilling.Common/Motion/CMotionManager.cs:1392–1392](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1392-L1392) | _owner.Advance | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1327 | _clock | resolved · 동적 구현 선택 가능 | double System.Func<double>.Invoke() |
| 1328 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1334 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1335 | profile.At | resolved | (double Position, double Speed) Drilling.Common.Motion.CTrapezoidalMotion.At(double) · Drilling.Common/Motion/CMotionManager.cs:1835 |
| 1336 | Math.Sign | resolved | int System.Math.Sign(double) |
| 1358 | double.IsFinite | resolved | bool double.IsFinite(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1327 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _clock() |
| 1327 | local-declaration | 지역 변수를 선언합니다: var now = _clock(); |
| 1327 | variable-initializer | 변수의 초기값을 지정합니다: now = _clock() |
| 1328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, now - _updatedAt.Value) |
| 1328 | conditional-expression | 조건에 따라 결과식을 선택합니다: _updatedAt.HasValue ? Math.Max(0, now - _updatedAt.Value) : 0 |
| 1328 | local-declaration | 지역 변수를 선언합니다: var seconds = _updatedAt.HasValue ? Math.Max(0, now - _updatedAt.Value) : 0; |
| 1328 | variable-initializer | 변수의 초기값을 지정합니다: seconds = _updatedAt.HasValue ? Math.Max(0, now - _updatedAt.Value) : 0 |
| 1329 | assignment | 값을 대상에 대입합니다: _updatedAt = now |
| 1330 | foreach | 컬렉션 요소를 순회합니다: foreach (var state in _axes.Values) |
| 1332 | if | 조건에 따라 분기합니다: if (state.Profile is { } profile && state.Target is { } profileTarget) |
| 1334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, now - state.ProfileStart) |
| 1334 | local-declaration | 지역 변수를 선언합니다: var elapsed = Math.Max(0, now - state.ProfileStart); |
| 1334 | variable-initializer | 변수의 초기값을 지정합니다: elapsed = Math.Max(0, now - state.ProfileStart) |
| 1335 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: profile.At(elapsed) |
| 1335 | local-declaration | 지역 변수를 선언합니다: var sample = profile.At(elapsed); |
| 1335 | variable-initializer | 변수의 초기값을 지정합니다: sample = profile.At(elapsed) |
| 1336 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sign(profileTarget - state.ProfileOrigin) |
| 1336 | local-declaration | 지역 변수를 선언합니다: var direction = Math.Sign(profileTarget - state.ProfileOrigin); |
| 1336 | variable-initializer | 변수의 초기값을 지정합니다: direction = Math.Sign(profileTarget - state.ProfileOrigin) |
| 1337 | assignment | 값을 대상에 대입합니다: state.Position = state.ProfileOrigin + direction * sample.Position |
| 1338 | assignment | 값을 대상에 대입합니다: state.Speed = direction * sample.Speed |
| 1339 | if | 조건에 따라 분기합니다: if (elapsed >= profile.Duration) |
| 1341 | assignment | 값을 대상에 대입합니다: state.Position = profileTarget |
| 1342 | assignment | 값을 대상에 대입합니다: state.Target = null |
| 1343 | assignment | 값을 대상에 대입합니다: state.Profile = null |
| 1346 | continue | 다음 반복으로 진행합니다: continue; |
| 1349 | if | 조건에 따라 분기합니다: if (state.Speed == 0) |
| 1350 | continue | 다음 반복으로 진행합니다: continue; |
| 1351 | local-declaration | 지역 변수를 선언합니다: var next = state.Position + state.Speed * seconds; |
| 1351 | variable-initializer | 변수의 초기값을 지정합니다: next = state.Position + state.Speed * seconds |
| 1352 | conditional-expression | 조건에 따라 결과식을 선택합니다: state.Speed > 0 ? next >= target : next <= target |
| 1352 | if | 조건에 따라 분기합니다: if (state.Target is { } target && (state.Speed > 0 ? next >= target : next <= target)) |
| 1354 | assignment | 값을 대상에 대입합니다: state.Position = target |
| 1355 | assignment | 값을 대상에 대입합니다: state.Speed = 0 |
| 1356 | assignment | 값을 대상에 대입합니다: state.Target = null |
| 1358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(next) |
| 1358 | else | 앞 조건이 거짓인 경로입니다: else |
| 1358 | if | 조건에 따라 분기합니다: if (double.IsFinite(next)) |
| 1359 | assignment | 값을 대상에 대입합니다: state.Position = next |
| 1360 | else | 앞 조건이 거짓인 경로입니다: else |
| 1362 | assignment | 값을 대상에 대입합니다: state.Speed = 0 |
| 1363 | assignment | 값을 대상에 대입합니다: state.Target = null |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Advance"]
 N0["L1330 foreach"]
 M -->|포함| N0
 N1["L1332 if"]
 N0 -->|포함| N1
 N2["L1339 if"]
 N1 -->|포함| N2
 N3["L1349 if"]
 N0 -->|포함| N3
 N4["L1352 if"]
 N0 -->|포함| N4
 N5["L1358 else"]
 N4 -->|포함| N5
 N6["L1358 if"]
 N4 -->|포함| N6
 N7["L1360 else"]
 N5 -->|포함| N7
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Position` · L1370–1370

[Drilling.Common/Motion/CMotionManager.cs:1370–1370](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1370-L1370)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CManualStageMotionSimulation.AxisState.Position |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:59302:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Speed` · L1371–1371

[Drilling.Common/Motion/CMotionManager.cs:1371–1371](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1371-L1371)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CManualStageMotionSimulation.AxisState.Speed |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:59302:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Target` · L1372–1372

[Drilling.Common/Motion/CMotionManager.cs:1372–1372](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1372-L1372)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.Common.Motion.CManualStageMotionSimulation.AxisState.Target |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:59302:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Profile` · L1373–1373

[Drilling.Common/Motion/CMotionManager.cs:1373–1373](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1373-L1373)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.CTrapezoidalMotion? Drilling.Common.Motion.CManualStageMotionSimulation.AxisState.Profile |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.Common.Motion.CTrapezoidalMotion? |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:59302:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `ProfileStart` · L1374–1374

[Drilling.Common/Motion/CMotionManager.cs:1374–1374](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1374-L1374)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CManualStageMotionSimulation.AxisState.ProfileStart |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:59302:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `ProfileOrigin` · L1375–1375

[Drilling.Common/Motion/CMotionManager.cs:1375–1375](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1375-L1375)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CManualStageMotionSimulation.AxisState.ProfileOrigin |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:59302:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_owner` · L1380–1380

[Drilling.Common/Motion/CMotionManager.cs:1380–1380](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1380-L1380)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.CManualStageMotionSimulation Drilling.Common.Motion.CManualStageMotionSimulation.MotionLease._owner |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | Drilling.Common.Motion.CManualStageMotionSimulation |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:59605:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L1381–1381

[Drilling.Common/Motion/CMotionManager.cs:1381–1381](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1381-L1381)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.CManualStageMotionSimulation.MotionLease.MotionLease(Drilling.Common.Motion.CManualStageMotionSimulation) |
| 접근/수식자 | Internal / internal |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:59605:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| owner | Drilling.Common.Motion.CManualStageMotionSimulation | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:1232–1232](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1232-L1232) | new MotionLease | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1381 | assignment | 값을 대상에 대입합니다: _owner = owner |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Move` · L1382–1382

[Drilling.Common/Motion/CMotionManager.cs:1382–1382](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1382-L1382)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CManualStageMotionSimulation.MotionLease.Move(Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, double, double, double?) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:59605:ClassDeclaration |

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
| [Drilling.Common/Station/CStageReviewSequences.cs:592–592](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Station/CStageReviewSequences.cs#L592-L592) | _lease!.Move | False |
| [Drilling.Common/Station/CStageReviewSequences.cs:594–594](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Station/CStageReviewSequences.cs#L594-L594) | _lease!.Move | False |
| [Drilling.Common/Station/CStageReviewSequences.cs:860–860](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Station/CStageReviewSequences.cs#L860-L860) | _lease!.Move | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1382 | _owner.MoveCore | resolved | void Drilling.Common.Motion.CManualStageMotionSimulation.MoveCore(Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, double, bool, double, Drilling.Common.Motion.CManualStageMotionSimulation.MotionLease?, double?) · Drilling.Common/Motion/CMotionManager.cs:1246 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _owner.MoveCore(axis, value, false, speed, this, acceleration) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetReportedPosition` · L1384–1399

[Drilling.Common/Motion/CMotionManager.cs:1384–1399](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1384-L1399)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CManualStageMotionSimulation.MotionLease.SetReportedPosition(Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, double) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:59605:ClassDeclaration |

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
| [Drilling.Common/Station/CStageReviewSequences.cs:842–842](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Station/CStageReviewSequences.cs#L842-L842) | _lease!.SetReportedPosition | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1386 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1387 | new ArgumentOutOfRangeException | resolved | System.ArgumentOutOfRangeException.ArgumentOutOfRangeException(string?) |
| 1387 | nameof | unresolved | None |
| 1390 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 1391 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1392 | _owner.Advance | resolved | void Drilling.Common.Motion.CManualStageMotionSimulation.Advance() · Drilling.Common/Motion/CMotionManager.cs:1325 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1386 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(position) |
| 1386 | if | 조건에 따라 분기합니다: if (!double.IsFinite(position)) |
| 1387 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentOutOfRangeException(nameof(position)) |
| 1387 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(position) |
| 1387 | throw | 예외를 발생/전달합니다: throw new ArgumentOutOfRangeException(nameof(position)); |
| 1388 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_owner._sync) |
| 1390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_owner._lease, this) |
| 1390 | if | 조건에 따라 분기합니다: if (!ReferenceEquals(_owner._lease, this)) |
| 1391 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Stage 소유권이 없습니다.") |
| 1391 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Stage 소유권이 없습니다."); |
| 1392 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _owner.Advance() |
| 1393 | local-declaration | 지역 변수를 선언합니다: var state = _owner._axes[axis]; |
| 1393 | variable-initializer | 변수의 초기값을 지정합니다: state = _owner._axes[axis] |
| 1394 | assignment | 값을 대상에 대입합니다: state.Position = position |
| 1395 | assignment | 값을 대상에 대입합니다: state.Target = null |
| 1396 | assignment | 값을 대상에 대입합니다: state.Speed = 0 |
| 1397 | assignment | 값을 대상에 대입합니다: state.Profile = null |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetReportedPosition"]
 N0["L1386 if"]
 M -->|포함| N0
 N1["L1388 lock"]
 M -->|포함| N1
 N2["L1390 if"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Dispose` · L1401–1406

[Drilling.Common/Motion/CMotionManager.cs:1401–1406](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1401-L1406)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.CManualStageMotionSimulation.MotionLease.Dispose() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:59605:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Station/CStageReviewSequences.cs:507–507](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Station/CStageReviewSequences.cs#L507-L507) | .Dispose | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1404 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1403 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_owner._sync) |
| 1404 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_owner._lease, this) |
| 1404 | if | 조건에 따라 분기합니다: if (ReferenceEquals(_owner._lease, this)) |
| 1405 | assignment | 값을 대상에 대입합니다: _owner._lease = null |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Dispose"]
 N0["L1403 lock"]
 M -->|포함| N0
 N1["L1404 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ControllerNames` · L1413–1413

[Drilling.Common/Motion/CMotionManager.cs:1413–1413](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1413-L1413)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Motion.CMotionControllerTypeAttribute.ControllerNames |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61106:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1413 | controllerNames.Where(name => !string.IsNullOrWhiteSpace(name)).Select(NormalizeControllerName).Distinct(StringComparer.OrdinalIgnoreCase).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1413 | controllerNames.Where(name => !string.IsNullOrWhiteSpace(name)).Select(NormalizeControllerName).Distinct | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Distinct<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 1413 | controllerNames.Where(name => !string.IsNullOrWhiteSpace(name)).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Select<string, string>(System.Func<string, string>) |
| 1413 | controllerNames.Where | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Where<string>(System.Func<string, bool>) |
| 1413 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1413 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controllerNames.Where(name => !string.IsNullOrWhiteSpace(name)).Select(NormalizeControllerName).Distinct(StringComparer.OrdinalIgnoreCase).ToArray() |
| 1413 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controllerNames.Where(name => !string.IsNullOrWhiteSpace(name)).Select(NormalizeControllerName).Distinct(StringComparer.OrdinalIgnoreCase) |
| 1413 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controllerNames.Where(name => !string.IsNullOrWhiteSpace(name)).Select(NormalizeControllerName) |
| 1413 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controllerNames.Where(name => !string.IsNullOrWhiteSpace(name)) |
| 1413 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(name) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ControllerNames` · L1413–1413

[Drilling.Common/Motion/CMotionManager.cs:1413–1413](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1413-L1413)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Motion.CMotionControllerTypeAttribute.ControllerNames.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61106:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NormalizeControllerName` · L1415–1418

[Drilling.Common/Motion/CMotionManager.cs:1415–1418](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1415-L1418)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionControllerTypeAttribute.NormalizeControllerName(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61106:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1417 | value.Trim().ToUpperInvariant().Replace | resolved | string string.Replace(string, string?, System.StringComparison) |
| 1417 | value.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 1417 | value.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1417 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim().ToUpperInvariant().Replace(" ", "", StringComparison.OrdinalIgnoreCase) |
| 1417 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim().ToUpperInvariant() |
| 1417 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim() |
| 1417 | return | 호출자에게 값 또는 제어를 반환합니다: return value.Trim().ToUpperInvariant().Replace(" ", "", StringComparison.OrdinalIgnoreCase); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_interfaceManager` · L1423–1423

[Drilling.Common/Motion/CMotionManager.cs:1423–1423](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1423-L1423)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.CInterfaceManager? Drilling.Common.Motion.CMotionController._interfaceManager |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | Drilling.Common.Interface.CInterfaceManager? |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61708:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1423 | variable-initializer | 변수의 초기값을 지정합니다: _interfaceManager = interfaceManager |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Controller` · L1424–1424

[Drilling.Common/Motion/CMotionManager.cs:1424–1424](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1424-L1424)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionController.Controller |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61708:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1424 | controller.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 1424 | controller.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1424 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Trim().ToUpperInvariant() |
| 1424 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controller.Trim() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Controller` · L1424–1424

[Drilling.Common/Motion/CMotionManager.cs:1424–1424](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1424-L1424)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionController.Controller.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61708:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `DeviceNo` · L1425–1425

[Drilling.Common/Motion/CMotionManager.cs:1425–1425](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1425-L1425)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Motion.CMotionController.DeviceNo |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61708:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_DeviceNo` · L1425–1425

[Drilling.Common/Motion/CMotionManager.cs:1425–1425](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1425-L1425)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Motion.CMotionController.DeviceNo.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61708:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `PrimaryModule` · L1427–1433

[Drilling.Common/Motion/CMotionManager.cs:1427–1433](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1427-L1433)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_EQP_MODULE Drilling.Common.Motion.CMotionController.PrimaryModule |
| 접근/수식자 | Protected / protected, virtual |
| 반환/값 타입 | Drilling.Common.Interface.EN_EQP_MODULE |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61708:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_PrimaryModule` · L1429–1432

[Drilling.Common/Motion/CMotionManager.cs:1429–1432](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1429-L1432)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_EQP_MODULE Drilling.Common.Motion.CMotionController.PrimaryModule.get |
| 접근/수식자 | Protected / get |
| 반환/값 타입 | Drilling.Common.Interface.EN_EQP_MODULE |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61708:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1431 | return | 호출자에게 값 또는 제어를 반환합니다: return EN_EQP_MODULE.Motion; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CommandPrefix` · L1435–1435

[Drilling.Common/Motion/CMotionManager.cs:1435–1435](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1435-L1435)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionController.CommandPrefix |
| 접근/수식자 | Protected / protected, abstract |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61708:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CommandPrefix` · L1435–1435

[Drilling.Common/Motion/CMotionManager.cs:1435–1435](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1435-L1435)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionController.CommandPrefix.get |
| 접근/수식자 | Protected / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61708:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsSimulation` · L1437–1441

[Drilling.Common/Motion/CMotionManager.cs:1437–1441](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1437-L1441)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CMotionController.IsSimulation() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61708:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:79–79](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L79-L79) | controller.IsSimulation | False |
| [Drilling.Common/Motion/CMotionManager.cs:117–117](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L117-L117) | controller.IsSimulation | False |
| [Drilling.Common/Motion/CMotionManager.cs:158–158](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L158-L158) | controller.IsSimulation | False |
| [Drilling.Common/Motion/CMotionManager.cs:315–315](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L315-L315) | .IsSimulation | False |
| [Drilling.Common/Motion/CMotionManager.cs:400–400](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L400-L400) | controller.IsSimulation | False |
| [Drilling.Common/Motion/CMotionManager.cs:429–429](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L429-L429) | controller.IsSimulation | False |
| [Drilling.Common/Motion/CMotionManager.cs:551–551](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L551-L551) | controller.IsSimulation | False |
| [Drilling.Common/Motion/CMotionManager.cs:581–581](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L581-L581) | controller.IsSimulation | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1439 | GetInterfaceData | resolved | Drilling.Common.Interface.ST_INTERFACE_DATA? Drilling.Common.Motion.CMotionController.GetInterfaceData() · Drilling.Common/Motion/CMotionManager.cs:1670 |
| 1440 | .IsSimul | resolved | bool Drilling.Common.Interface.CInterfaceManager.IsSimul(Drilling.Common.Interface.EN_EQP_MODULE, int) · Drilling.Common/Interface/CInterfaceManager.cs:408 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1439 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetInterfaceData() |
| 1439 | local-declaration | 지역 변수를 선언합니다: var interfaceData = GetInterfaceData(); |
| 1439 | variable-initializer | 변수의 초기값을 지정합니다: interfaceData = GetInterfaceData() |
| 1440 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .IsSimul(interfaceData.Device, interfaceData.Number) |
| 1440 | return | 호출자에게 값 또는 제어를 반환합니다: return interfaceData is null &#124;&#124; _interfaceManager?.IsSimul(interfaceData.Device, interfaceData.Number) != false; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsStatusConnected` · L1443–1443

[Drilling.Common/Motion/CMotionManager.cs:1443–1443](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1443-L1443)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CMotionController.IsStatusConnected() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61708:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:195–195](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L195-L195) | controller.IsStatusConnected | False |
| [Drilling.Common/Motion/CMotionManager.cs:601–601](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L601-L601) | controller.IsStatusConnected | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1443 | GetInterfaceData | resolved | Drilling.Common.Interface.ST_INTERFACE_DATA? Drilling.Common.Motion.CMotionController.GetInterfaceData() · Drilling.Common/Motion/CMotionManager.cs:1670 |
| 1443 | .IsConnect | resolved | bool Drilling.Common.Interface.CInterfaceManager.IsConnect(Drilling.Common.Interface.EN_EQP_MODULE, int) · Drilling.Common/Interface/CInterfaceManager.cs:403 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1443 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetInterfaceData() |
| 1443 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .IsConnect(data.Device, data.Number) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Initialize` · L1445–1458

[Drilling.Common/Motion/CMotionManager.cs:1445–1458](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1445-L1458)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionController.Initialize(System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA>, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, virtual, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61708:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axes | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA> | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:122–122](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L122-L122) | controller.Initialize | True |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1447 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 1448 | GetInterfaceData | resolved | Drilling.Common.Interface.ST_INTERFACE_DATA? Drilling.Common.Motion.CMotionController.GetInterfaceData() · Drilling.Common/Motion/CMotionManager.cs:1670 |
| 1454 | _interfaceManager.IsConnect | resolved | bool Drilling.Common.Interface.CInterfaceManager.IsConnect(Drilling.Common.Interface.EN_EQP_MODULE, int) · Drilling.Common/Interface/CInterfaceManager.cs:403 |
| 1456 | _interfaceManager.Connect | resolved | System.Threading.Tasks.Task Drilling.Common.Interface.CInterfaceManager.Connect(Drilling.Common.Interface.EN_EQP_MODULE, int, bool, System.Threading.CancellationToken) · Drilling.Common/Interface/CInterfaceManager.cs:327 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1447 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 1448 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetInterfaceData() |
| 1448 | local-declaration | 지역 변수를 선언합니다: var interfaceData = GetInterfaceData(); |
| 1448 | variable-initializer | 변수의 초기값을 지정합니다: interfaceData = GetInterfaceData() |
| 1449 | if | 조건에 따라 분기합니다: if (_interfaceManager is null &#124;&#124; interfaceData is null) |
| 1451 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1454 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.IsConnect(interfaceData.Device, interfaceData.Number) |
| 1454 | if | 조건에 따라 분기합니다: if (!_interfaceManager.IsConnect(interfaceData.Device, interfaceData.Number)) |
| 1456 | await | 비동기 완료를 기다립니다: await _interfaceManager.Connect(interfaceData.Device, interfaceData.Number, cancellationToken: cancellationToken) |
| 1456 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.Connect(interfaceData.Device, interfaceData.Number, cancellationToken: cancellationToken) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Initialize"]
 N0["L1449 if"]
 M -->|포함| N0
 N1["L1454 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Destroy` · L1460–1473

[Drilling.Common/Motion/CMotionManager.cs:1460–1473](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1460-L1473)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionController.Destroy(System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, virtual, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61708:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:131–131](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L131-L131) | controller.Destroy | True |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1462 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 1463 | GetInterfaceData | resolved | Drilling.Common.Interface.ST_INTERFACE_DATA? Drilling.Common.Motion.CMotionController.GetInterfaceData() · Drilling.Common/Motion/CMotionManager.cs:1670 |
| 1469 | _interfaceManager.IsConnect | resolved | bool Drilling.Common.Interface.CInterfaceManager.IsConnect(Drilling.Common.Interface.EN_EQP_MODULE, int) · Drilling.Common/Interface/CInterfaceManager.cs:403 |
| 1471 | _interfaceManager.Disconnect | resolved | System.Threading.Tasks.Task Drilling.Common.Interface.CInterfaceManager.Disconnect(Drilling.Common.Interface.EN_EQP_MODULE, int, System.Threading.CancellationToken) · Drilling.Common/Interface/CInterfaceManager.cs:341 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1462 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 1463 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetInterfaceData() |
| 1463 | local-declaration | 지역 변수를 선언합니다: var interfaceData = GetInterfaceData(); |
| 1463 | variable-initializer | 변수의 초기값을 지정합니다: interfaceData = GetInterfaceData() |
| 1464 | if | 조건에 따라 분기합니다: if (_interfaceManager is null &#124;&#124; interfaceData is null) |
| 1466 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1469 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.IsConnect(interfaceData.Device, interfaceData.Number) |
| 1469 | if | 조건에 따라 분기합니다: if (_interfaceManager.IsConnect(interfaceData.Device, interfaceData.Number)) |
| 1471 | await | 비동기 완료를 기다립니다: await _interfaceManager.Disconnect(interfaceData.Device, interfaceData.Number, cancellationToken) |
| 1471 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.Disconnect(interfaceData.Device, interfaceData.Number, cancellationToken) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Destroy"]
 N0["L1464 if"]
 M -->|포함| N0
 N1["L1469 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteAxisCommand` · L1475–1478

[Drilling.Common/Motion/CMotionManager.cs:1475–1478](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1475-L1478)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionController.ExecuteAxisCommand(Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.EN_MOTION_COMMAND, double, System.Threading.CancellationToken, double?) |
| 접근/수식자 | Public / public, virtual, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61708:ClassDeclaration |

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
| [Drilling.Common/Motion/CMotionManager.cs:402–402](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L402-L402) | controller.ExecuteAxisCommand | True |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1477 | Send | resolved | System.Threading.Tasks.Task<string> Drilling.Common.Motion.CMotionController.Send(string, System.Threading.CancellationToken) · Drilling.Common/Motion/CMotionManager.cs:1562 |
| 1477 | BuildAxisCommand | resolved · 동적 구현 선택 가능 | string Drilling.Common.Motion.CMotionController.BuildAxisCommand(Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.EN_MOTION_COMMAND, double, double?) · Drilling.Common/Motion/CMotionManager.cs:1521 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1477 | await | 비동기 완료를 기다립니다: await Send(BuildAxisCommand(axis, command, parameter, parameter2), cancellationToken) |
| 1477 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(BuildAxisCommand(axis, command, parameter, parameter2), cancellationToken) |
| 1477 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildAxisCommand(axis, command, parameter, parameter2) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetOutput` · L1480–1483

[Drilling.Common/Motion/CMotionManager.cs:1480–1483](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1480-L1483)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Motion.CMotionController.SetOutput(string, bool, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, virtual, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61708:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| address | string | None | False /  |
| isOn | bool | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:431–431](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L431-L431) | controller.SetOutput | True |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1482 | Send | resolved | System.Threading.Tasks.Task<string> Drilling.Common.Motion.CMotionController.Send(string, System.Threading.CancellationToken) · Drilling.Common/Motion/CMotionManager.cs:1562 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1482 | await | 비동기 완료를 기다립니다: await Send($"{CommandPrefix}:IO:{address}:{(isOn ? "ON" : "OFF")}", cancellationToken) |
| 1482 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send($"{CommandPrefix}:IO:{address}:{(isOn ? "ON" : "OFF")}", cancellationToken) |
| 1482 | conditional-expression | 조건에 따라 결과식을 선택합니다: isOn ? "ON" : "OFF" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadAxisStatus` · L1485–1491

[Drilling.Common/Motion/CMotionManager.cs:1485–1491](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1485-L1491)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS? Drilling.Common.Motion.CMotionController.ReadAxisStatus(Drilling.Common.Motion.ST_MOTOR_DATA, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, virtual |
| 반환/값 타입 | Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS? |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61708:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | Drilling.Common.Motion.ST_MOTOR_DATA | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:588–588](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L588-L588) | controller.ReadAxisStatus | True |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1489 | Task.Run(() => ReadAxisStatusAsync(axis, cancellationToken), cancellationToken).GetAwaiter().GetResult | resolved | Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS? System.Runtime.CompilerServices.TaskAwaiter<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?>.GetResult() |
| 1489 | Task.Run(() => ReadAxisStatusAsync(axis, cancellationToken), cancellationToken).GetAwaiter | resolved | System.Runtime.CompilerServices.TaskAwaiter<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?> System.Threading.Tasks.Task<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?>.GetAwaiter() |
| 1489 | Task.Run | resolved | System.Threading.Tasks.Task<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?> System.Threading.Tasks.Task.Run<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?>(System.Func<System.Threading.Tasks.Task<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?>?>, System.Threading.CancellationToken) |
| 1489 | ReadAxisStatusAsync | resolved | System.Threading.Tasks.Task<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?> Drilling.Common.Motion.CMotionController.ReadAxisStatusAsync(Drilling.Common.Motion.ST_MOTOR_DATA, System.Threading.CancellationToken) · Drilling.Common/Motion/CMotionManager.cs:1493 |
| 1490 | ReadAxisStatusAsync(axis, cancellationToken).GetAwaiter().GetResult | resolved | Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS? System.Runtime.CompilerServices.TaskAwaiter<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?>.GetResult() |
| 1490 | ReadAxisStatusAsync(axis, cancellationToken).GetAwaiter | resolved | System.Runtime.CompilerServices.TaskAwaiter<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?> System.Threading.Tasks.Task<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?>.GetAwaiter() |
| 1490 | ReadAxisStatusAsync | resolved | System.Threading.Tasks.Task<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?> Drilling.Common.Motion.CMotionController.ReadAxisStatusAsync(Drilling.Common.Motion.ST_MOTOR_DATA, System.Threading.CancellationToken) · Drilling.Common/Motion/CMotionManager.cs:1493 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1488 | if | 조건에 따라 분기합니다: if (Controller == "XPS" && SynchronizationContext.Current is not null) |
| 1489 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => ReadAxisStatusAsync(axis, cancellationToken), cancellationToken).GetAwaiter().GetResult() |
| 1489 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => ReadAxisStatusAsync(axis, cancellationToken), cancellationToken).GetAwaiter() |
| 1489 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => ReadAxisStatusAsync(axis, cancellationToken), cancellationToken) |
| 1489 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadAxisStatusAsync(axis, cancellationToken) |
| 1489 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.Run(() => ReadAxisStatusAsync(axis, cancellationToken), cancellationToken).GetAwaiter().GetResult(); |
| 1490 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadAxisStatusAsync(axis, cancellationToken).GetAwaiter().GetResult() |
| 1490 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadAxisStatusAsync(axis, cancellationToken).GetAwaiter() |
| 1490 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadAxisStatusAsync(axis, cancellationToken) |
| 1490 | return | 호출자에게 값 또는 제어를 반환합니다: return ReadAxisStatusAsync(axis, cancellationToken).GetAwaiter().GetResult(); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadAxisStatus"]
 N0["L1488 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadAxisStatusAsync` · L1493–1512

[Drilling.Common/Motion/CMotionManager.cs:1493–1512](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1493-L1512)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?> Drilling.Common.Motion.CMotionController.ReadAxisStatusAsync(Drilling.Common.Motion.ST_MOTOR_DATA, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS?> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61708:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | Drilling.Common.Motion.ST_MOTOR_DATA | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:162–162](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L162-L162) | controller.ReadAxisStatusAsync | False |
| [Drilling.Common/Motion/CMotionManager.cs:1489–1489](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1489-L1489) | ReadAxisStatusAsync | False |
| [Drilling.Common/Motion/CMotionManager.cs:1490–1490](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1490-L1490) | ReadAxisStatusAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1495 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 1496 | GetInterfaceData | resolved | Drilling.Common.Interface.ST_INTERFACE_DATA? Drilling.Common.Motion.CMotionController.GetInterfaceData() · Drilling.Common/Motion/CMotionManager.cs:1670 |
| 1500 | _interfaceManager.IsConnect | resolved | bool Drilling.Common.Interface.CInterfaceManager.IsConnect(Drilling.Common.Interface.EN_EQP_MODULE, int) · Drilling.Common/Interface/CInterfaceManager.cs:403 |
| 1501 | _interfaceManager.AutoReconnectXps(data, cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 1501 | _interfaceManager.AutoReconnectXps | resolved | System.Threading.Tasks.Task Drilling.Common.Interface.CInterfaceManager.AutoReconnectXps(Drilling.Common.Interface.ST_INTERFACE_DATA, System.Threading.CancellationToken) · Drilling.Common/Interface/CInterfaceManager.cs:651 |
| 1502 | _interfaceManager.IsConnect | resolved | bool Drilling.Common.Interface.CInterfaceManager.IsConnect(Drilling.Common.Interface.EN_EQP_MODULE, int) · Drilling.Common/Interface/CInterfaceManager.cs:403 |
| 1504 | BuildAxisCommand | resolved · 동적 구현 선택 가능 | string Drilling.Common.Motion.CMotionController.BuildAxisCommand(Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.EN_MOTION_COMMAND, double, double?) · Drilling.Common/Motion/CMotionManager.cs:1521 |
| 1506 | _interfaceManager.ExecuteFunctionNoLog(data.Device, data.Number, command, cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<string> System.Threading.Tasks.Task<string>.ConfigureAwait(bool) |
| 1506 | _interfaceManager.ExecuteFunctionNoLog | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<string> Drilling.Common.Interface.CInterfaceManager.ExecuteFunctionNoLog(Drilling.Common.Interface.EN_EQP_MODULE, int, string, System.Threading.CancellationToken) · Drilling.Common/Interface/CInterfaceManager.cs:391 |
| 1507 | _interfaceManager.ExecuteFunction(data.Device, data.Number, command, cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<string> System.Threading.Tasks.Task<string>.ConfigureAwait(bool) |
| 1507 | _interfaceManager.ExecuteFunction | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<string> Drilling.Common.Interface.CInterfaceManager.ExecuteFunction(Drilling.Common.Interface.EN_EQP_MODULE, int, string, System.Threading.CancellationToken) · Drilling.Common/Interface/CInterfaceManager.cs:385 |
| 1508 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 1509 | _interfaceManager.IsConnect | resolved | bool Drilling.Common.Interface.CInterfaceManager.IsConnect(Drilling.Common.Interface.EN_EQP_MODULE, int) · Drilling.Common/Interface/CInterfaceManager.cs:403 |
| 1511 | TryParseAxisStatus | resolved · 동적 구현 선택 가능 | Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS? Drilling.Common.Motion.CMotionController.TryParseAxisStatus(Drilling.Common.Motion.ST_MOTOR_DATA, string) · Drilling.Common/Motion/CMotionManager.cs:1652 |
| 1511 | ValidateResponse | resolved | string Drilling.Common.Motion.CMotionController.ValidateResponse(string, string) · Drilling.Common/Motion/CMotionManager.cs:1621 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1495 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 1496 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetInterfaceData() |
| 1496 | local-declaration | 지역 변수를 선언합니다: var data = GetInterfaceData(); |
| 1496 | variable-initializer | 변수의 초기값을 지정합니다: data = GetInterfaceData() |
| 1497 | if | 조건에 따라 분기합니다: if (data is null &#124;&#124; _interfaceManager is null) |
| 1498 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 1499 | local-declaration | 지역 변수를 선언합니다: var isXps = data.InterfaceType == EN_INTERFACE_TYPE.XpsNet; |
| 1499 | variable-initializer | 변수의 초기값을 지정합니다: isXps = data.InterfaceType == EN_INTERFACE_TYPE.XpsNet |
| 1500 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.IsConnect(data.Device, data.Number) |
| 1500 | if | 조건에 따라 분기합니다: if (isXps && !_interfaceManager.IsConnect(data.Device, data.Number)) |
| 1501 | await | 비동기 완료를 기다립니다: await _interfaceManager.AutoReconnectXps(data, cancellationToken).ConfigureAwait(false) |
| 1501 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.AutoReconnectXps(data, cancellationToken).ConfigureAwait(false) |
| 1501 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.AutoReconnectXps(data, cancellationToken) |
| 1502 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.IsConnect(data.Device, data.Number) |
| 1502 | if | 조건에 따라 분기합니다: if (!_interfaceManager.IsConnect(data.Device, data.Number)) |
| 1503 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 1504 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildAxisCommand(axis, EN_MOTION_COMMAND.Refresh, 0.0) |
| 1504 | local-declaration | 지역 변수를 선언합니다: var command = BuildAxisCommand(axis, EN_MOTION_COMMAND.Refresh, 0.0); |
| 1504 | variable-initializer | 변수의 초기값을 지정합니다: command = BuildAxisCommand(axis, EN_MOTION_COMMAND.Refresh, 0.0) |
| 1505 | conditional-expression | 조건에 따라 결과식을 선택합니다: isXps ? await _interfaceManager.ExecuteFunctionNoLog(data.Device, data.Number, command, cancellationToken).ConfigureAwait(false) : await _interfaceManager.ExecuteFunction(data.Device, data.Number, command, cancellationToken).Confi |
| 1505 | local-declaration | 지역 변수를 선언합니다: var response = isXps ? await _interfaceManager.ExecuteFunctionNoLog(data.Device, data.Number, command, cancellationToken).ConfigureAwait(false) : await _interfaceManager.ExecuteFunction(data.Device, data.Number, command, cancellat |
| 1505 | variable-initializer | 변수의 초기값을 지정합니다: response = isXps ? await _interfaceManager.ExecuteFunctionNoLog(data.Device, data.Number, command, cancellationToken).ConfigureAwait(false) : await _interfaceManager.ExecuteFunction(data.Device, data.Number, command, cancellationT |
| 1506 | await | 비동기 완료를 기다립니다: await _interfaceManager.ExecuteFunctionNoLog(data.Device, data.Number, command, cancellationToken).ConfigureAwait(false) |
| 1506 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.ExecuteFunctionNoLog(data.Device, data.Number, command, cancellationToken).ConfigureAwait(false) |
| 1506 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.ExecuteFunctionNoLog(data.Device, data.Number, command, cancellationToken) |
| 1507 | await | 비동기 완료를 기다립니다: await _interfaceManager.ExecuteFunction(data.Device, data.Number, command, cancellationToken).ConfigureAwait(false) |
| 1507 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.ExecuteFunction(data.Device, data.Number, command, cancellationToken).ConfigureAwait(false) |
| 1507 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.ExecuteFunction(data.Device, data.Number, command, cancellationToken) |
| 1508 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 1509 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.IsConnect(data.Device, data.Number) |
| 1509 | if | 조건에 따라 분기합니다: if (!_interfaceManager.IsConnect(data.Device, data.Number)) |
| 1510 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 1511 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryParseAxisStatus(axis, ValidateResponse(command, response)) |
| 1511 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateResponse(command, response) |
| 1511 | return | 호출자에게 값 또는 제어를 반환합니다: return TryParseAxisStatus(axis, ValidateResponse(command, response)); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadAxisStatusAsync"]
 N0["L1497 if"]
 M -->|포함| N0
 N1["L1500 if"]
 M -->|포함| N1
 N2["L1502 if"]
 M -->|포함| N2
 N3["L1509 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadIo` · L1514–1519

[Drilling.Common/Motion/CMotionManager.cs:1514–1519](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1514-L1519)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<bool?> Drilling.Common.Motion.CMotionController.ReadIo(string, bool, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, virtual, async |
| 반환/값 타입 | System.Threading.Tasks.Task<bool?> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61708:ClassDeclaration |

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
| 1516 | Send | resolved | System.Threading.Tasks.Task<string> Drilling.Common.Motion.CMotionController.Send(string, System.Threading.CancellationToken) · Drilling.Common/Motion/CMotionManager.cs:1562 |
| 1517 | response.Split | resolved | string[] string.Split(char, System.StringSplitOptions) |
| 1518 | tokens[0].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1518 | tokens[1].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1518 | tokens[2].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1518 | tokens[3].Equals | resolved | bool string.Equals(string?, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1516 | await | 비동기 완료를 기다립니다: await Send($"{CommandPrefix}:IO:{address}:READ", cancellationToken) |
| 1516 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send($"{CommandPrefix}:IO:{address}:READ", cancellationToken) |
| 1516 | local-declaration | 지역 변수를 선언합니다: var response = await Send($"{CommandPrefix}:IO:{address}:READ", cancellationToken); |
| 1516 | variable-initializer | 변수의 초기값을 지정합니다: response = await Send($"{CommandPrefix}:IO:{address}:READ", cancellationToken) |
| 1517 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: response.Split(':', StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries) |
| 1517 | local-declaration | 지역 변수를 선언합니다: var tokens = response.Split(':', StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries); |
| 1517 | variable-initializer | 변수의 초기값을 지정합니다: tokens = response.Split(':', StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries) |
| 1518 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[0].Equals("OK", StringComparison.OrdinalIgnoreCase) |
| 1518 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[1].Equals("IO", StringComparison.OrdinalIgnoreCase) |
| 1518 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[2].Equals(address, StringComparison.OrdinalIgnoreCase) |
| 1518 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[3].Equals("ON", StringComparison.OrdinalIgnoreCase) |
| 1518 | conditional-expression | 조건에 따라 결과식을 선택합니다: tokens.Length >= 4 && tokens[0].Equals("OK", StringComparison.OrdinalIgnoreCase) && tokens[1].Equals("IO", StringComparison.OrdinalIgnoreCase) && tokens[2].Equals(address, StringComparison.OrdinalIgnoreCase) ? tokens[3].Equals("ON |
| 1518 | return | 호출자에게 값 또는 제어를 반환합니다: return tokens.Length >= 4 && tokens[0].Equals("OK", StringComparison.OrdinalIgnoreCase) && tokens[1].Equals("IO", StringComparison.OrdinalIgnoreCase) && tokens[2].Equals(address, StringComparison.OrdinalIgnoreCase) ? tokens[3].Equ |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildAxisCommand` · L1521–1540

[Drilling.Common/Motion/CMotionManager.cs:1521–1540](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1521-L1540)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionController.BuildAxisCommand(Drilling.Common.Motion.ST_MOTOR_DATA, Drilling.Common.Motion.EN_MOTION_COMMAND, double, double?) |
| 접근/수식자 | Protected / protected, virtual |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61708:ClassDeclaration |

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
| [Drilling.Common/Motion/CMotionManager.cs:1477–1477](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1477-L1477) | BuildAxisCommand | True |
| [Drilling.Common/Motion/CMotionManager.cs:1504–1504](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1504-L1504) | BuildAxisCommand | True |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1528 | FormatProtocolDouble | resolved | string Drilling.Common.Motion.CMotionController.FormatProtocolDouble(double, string) · Drilling.Common/Motion/CMotionManager.cs:1542 |
| 1529 | FormatProtocolDouble | resolved | string Drilling.Common.Motion.CMotionController.FormatProtocolDouble(double, string) · Drilling.Common/Motion/CMotionManager.cs:1542 |
| 1530 | FormatProtocolDouble | resolved | string Drilling.Common.Motion.CMotionController.FormatProtocolDouble(double, string) · Drilling.Common/Motion/CMotionManager.cs:1542 |
| 1530 | FormatProtocolDouble | resolved | string Drilling.Common.Motion.CMotionController.FormatProtocolDouble(double, string) · Drilling.Common/Motion/CMotionManager.cs:1542 |
| 1530 | RequireSecondaryParameter | resolved | double Drilling.Common.Motion.CMotionController.RequireSecondaryParameter(Drilling.Common.Motion.EN_MOTION_COMMAND, double?) · Drilling.Common/Motion/CMotionManager.cs:1552 |
| 1531 | FormatProtocolDouble | resolved | string Drilling.Common.Motion.CMotionController.FormatProtocolDouble(double, string) · Drilling.Common/Motion/CMotionManager.cs:1542 |
| 1531 | Math.Abs | resolved | double System.Math.Abs(double) |
| 1531 | FormatProtocolDouble | resolved | string Drilling.Common.Motion.CMotionController.FormatProtocolDouble(double, string) · Drilling.Common/Motion/CMotionManager.cs:1542 |
| 1531 | Math.Abs | resolved | double System.Math.Abs(double) |
| 1531 | RequireSecondaryParameter | resolved | double Drilling.Common.Motion.CMotionController.RequireSecondaryParameter(Drilling.Common.Motion.EN_MOTION_COMMAND, double?) · Drilling.Common/Motion/CMotionManager.cs:1552 |
| 1532 | FormatProtocolDouble | resolved | string Drilling.Common.Motion.CMotionController.FormatProtocolDouble(double, string) · Drilling.Common/Motion/CMotionManager.cs:1542 |
| 1532 | Math.Abs | resolved | double System.Math.Abs(double) |
| 1532 | FormatProtocolDouble | resolved | string Drilling.Common.Motion.CMotionController.FormatProtocolDouble(double, string) · Drilling.Common/Motion/CMotionManager.cs:1542 |
| 1532 | Math.Abs | resolved | double System.Math.Abs(double) |
| 1532 | RequireSecondaryParameter | resolved | double Drilling.Common.Motion.CMotionController.RequireSecondaryParameter(Drilling.Common.Motion.EN_MOTION_COMMAND, double?) · Drilling.Common/Motion/CMotionManager.cs:1552 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1523 | local-declaration | 지역 변수를 선언합니다: var commandText = command switch { EN_MOTION_COMMAND.ServoOn => "SERVO_ON", EN_MOTION_COMMAND.ServoOff => "SERVO_OFF", EN_MOTION_COMMAND.Home => "HOME", EN_MOTION_COMMAND.MoveAbs => $"MOVE_ABS:{FormatProtocolDouble(parameter, "F3" |
| 1523 | switch-expression | 값별 결과식을 선택합니다: command switch { EN_MOTION_COMMAND.ServoOn => "SERVO_ON", EN_MOTION_COMMAND.ServoOff => "SERVO_OFF", EN_MOTION_COMMAND.Home => "HOME", EN_MOTION_COMMAND.MoveAbs => $"MOVE_ABS:{FormatProtocolDouble(parameter, "F3")}", EN_MOTION_COM |
| 1523 | variable-initializer | 변수의 초기값을 지정합니다: commandText = command switch { EN_MOTION_COMMAND.ServoOn => "SERVO_ON", EN_MOTION_COMMAND.ServoOff => "SERVO_OFF", EN_MOTION_COMMAND.Home => "HOME", EN_MOTION_COMMAND.MoveAbs => $"MOVE_ABS:{FormatProtocolDouble(parameter, "F3")}", |
| 1528 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatProtocolDouble(parameter, "F3") |
| 1529 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatProtocolDouble(parameter, "F3") |
| 1530 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatProtocolDouble(parameter, "F3") |
| 1530 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatProtocolDouble(RequireSecondaryParameter(command, parameter2), "F3") |
| 1530 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RequireSecondaryParameter(command, parameter2) |
| 1531 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatProtocolDouble(Math.Abs(parameter), "F3") |
| 1531 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(parameter) |
| 1531 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatProtocolDouble(Math.Abs(RequireSecondaryParameter(command, parameter2)), "F3") |
| 1531 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(RequireSecondaryParameter(command, parameter2)) |
| 1531 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RequireSecondaryParameter(command, parameter2) |
| 1532 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatProtocolDouble(-Math.Abs(parameter), "F3") |
| 1532 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(parameter) |
| 1532 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatProtocolDouble(Math.Abs(RequireSecondaryParameter(command, parameter2)), "F3") |
| 1532 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(RequireSecondaryParameter(command, parameter2)) |
| 1532 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RequireSecondaryParameter(command, parameter2) |
| 1539 | return | 호출자에게 값 또는 제어를 반환합니다: return $"{CommandPrefix}:AXIS:{axis.Axis}:{axis.Name}:{commandText}"; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildAxisCommand"]
 N0["L1523 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FormatProtocolDouble` · L1542–1550

[Drilling.Common/Motion/CMotionManager.cs:1542–1550](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1542-L1550)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionController.FormatProtocolDouble(double, string) |
| 접근/수식자 | Protected / protected, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61708:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |
| format | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:1528–1528](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1528-L1528) | FormatProtocolDouble | False |
| [Drilling.Common/Motion/CMotionManager.cs:1529–1529](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1529-L1529) | FormatProtocolDouble | False |
| [Drilling.Common/Motion/CMotionManager.cs:1530–1530](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1530-L1530) | FormatProtocolDouble | False |
| [Drilling.Common/Motion/CMotionManager.cs:1530–1530](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1530-L1530) | FormatProtocolDouble | False |
| [Drilling.Common/Motion/CMotionManager.cs:1531–1531](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1531-L1531) | FormatProtocolDouble | False |
| [Drilling.Common/Motion/CMotionManager.cs:1531–1531](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1531-L1531) | FormatProtocolDouble | False |
| [Drilling.Common/Motion/CMotionManager.cs:1532–1532](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1532-L1532) | FormatProtocolDouble | False |
| [Drilling.Common/Motion/CMotionManager.cs:1532–1532](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1532-L1532) | FormatProtocolDouble | False |
| [Drilling.Common/Motion/XPS/CXpsMotion.cs:29–29](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsMotion.cs#L29-L29) | FormatProtocolDouble | False |
| [Drilling.Common/Motion/XPS/CXpsMotion.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsMotion.cs#L30-L30) | FormatProtocolDouble | False |
| [Drilling.Common/Motion/XPS/CXpsMotion.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsMotion.cs#L31-L31) | FormatProtocolDouble | False |
| [Drilling.Common/Motion/XPS/CXpsMotion.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsMotion.cs#L31-L31) | FormatProtocolDouble | False |
| [Drilling.Common/Motion/XPS/CXpsMotion.cs:32–32](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsMotion.cs#L32-L32) | FormatProtocolDouble | False |
| [Drilling.Common/Motion/XPS/CXpsMotion.cs:32–32](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsMotion.cs#L32-L32) | FormatProtocolDouble | False |
| [Drilling.Common/Motion/XPS/CXpsMotion.cs:33–33](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsMotion.cs#L33-L33) | FormatProtocolDouble | False |
| [Drilling.Common/Motion/XPS/CXpsMotion.cs:33–33](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsMotion.cs#L33-L33) | FormatProtocolDouble | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1544 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1546 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1549 | value.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1544 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(value) |
| 1544 | if | 조건에 따라 분기합니다: if (!double.IsFinite(value)) |
| 1546 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Motion command parameter must be finite.") |
| 1546 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Motion command parameter must be finite."); |
| 1549 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.ToString(format, CultureInfo.InvariantCulture) |
| 1549 | return | 호출자에게 값 또는 제어를 반환합니다: return value.ToString(format, CultureInfo.InvariantCulture); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FormatProtocolDouble"]
 N0["L1544 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RequireSecondaryParameter` · L1552–1560

[Drilling.Common/Motion/CMotionManager.cs:1552–1560](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1552-L1560)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CMotionController.RequireSecondaryParameter(Drilling.Common.Motion.EN_MOTION_COMMAND, double?) |
| 접근/수식자 | Protected / protected, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61708:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | Drilling.Common.Motion.EN_MOTION_COMMAND | None | False /  |
| parameter | double? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:1530–1530](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1530-L1530) | RequireSecondaryParameter | False |
| [Drilling.Common/Motion/CMotionManager.cs:1531–1531](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1531-L1531) | RequireSecondaryParameter | False |
| [Drilling.Common/Motion/CMotionManager.cs:1532–1532](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1532-L1532) | RequireSecondaryParameter | False |
| [Drilling.Common/Motion/XPS/CXpsMotion.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsMotion.cs#L31-L31) | RequireSecondaryParameter | False |
| [Drilling.Common/Motion/XPS/CXpsMotion.cs:32–32](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsMotion.cs#L32-L32) | RequireSecondaryParameter | False |
| [Drilling.Common/Motion/XPS/CXpsMotion.cs:33–33](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/XPS/CXpsMotion.cs#L33-L33) | RequireSecondaryParameter | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1556 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1554 | if | 조건에 따라 분기합니다: if (!parameter.HasValue) |
| 1556 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Motion {command} requires an acceleration parameter.") |
| 1556 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Motion {command} requires an acceleration parameter."); |
| 1559 | return | 호출자에게 값 또는 제어를 반환합니다: return parameter.Value; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RequireSecondaryParameter"]
 N0["L1554 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Send` · L1562–1619

[Drilling.Common/Motion/CMotionManager.cs:1562–1619](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1562-L1619)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<string> Drilling.Common.Motion.CMotionController.Send(string, System.Threading.CancellationToken) |
| 접근/수식자 | Protected / protected, async |
| 반환/값 타입 | System.Threading.Tasks.Task<string> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61708:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | string | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:1477–1477](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1477-L1477) | Send | False |
| [Drilling.Common/Motion/CMotionManager.cs:1482–1482](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1482-L1482) | Send | False |
| [Drilling.Common/Motion/CMotionManager.cs:1516–1516](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1516-L1516) | Send | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1564 | IsPriorityXpsStopCommand | resolved | bool Drilling.Common.Motion.CMotionController.IsPriorityXpsStopCommand(string) · Drilling.Common/Motion/CMotionManager.cs:1647 |
| 1567 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 1570 | GetInterfaceData | resolved | Drilling.Common.Interface.ST_INTERFACE_DATA? Drilling.Common.Motion.CMotionController.GetInterfaceData() · Drilling.Common/Motion/CMotionManager.cs:1670 |
| 1573 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1576 | _interfaceManager.IsConnect | resolved | bool Drilling.Common.Interface.CInterfaceManager.IsConnect(Drilling.Common.Interface.EN_EQP_MODULE, int) · Drilling.Common/Interface/CInterfaceManager.cs:403 |
| 1578 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1581 | _interfaceManager.IsConnect | resolved | bool Drilling.Common.Interface.CInterfaceManager.IsConnect(Drilling.Common.Interface.EN_EQP_MODULE, int) · Drilling.Common/Interface/CInterfaceManager.cs:403 |
| 1584 | _interfaceManager.AutoReconnectXps | resolved | System.Threading.Tasks.Task Drilling.Common.Interface.CInterfaceManager.AutoReconnectXps(Drilling.Common.Interface.ST_INTERFACE_DATA, System.Threading.CancellationToken) · Drilling.Common/Interface/CInterfaceManager.cs:651 |
| 1586 | _interfaceManager.Connect | resolved | System.Threading.Tasks.Task Drilling.Common.Interface.CInterfaceManager.Connect(Drilling.Common.Interface.EN_EQP_MODULE, int, bool, System.Threading.CancellationToken) · Drilling.Common/Interface/CInterfaceManager.cs:327 |
| 1589 | _interfaceManager.IsConnect | resolved | bool Drilling.Common.Interface.CInterfaceManager.IsConnect(Drilling.Common.Interface.EN_EQP_MODULE, int) · Drilling.Common/Interface/CInterfaceManager.cs:403 |
| 1591 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1599 | GetPriorityStopTimeoutMs | resolved | int Drilling.Common.Motion.CMotionController.GetPriorityStopTimeoutMs(Drilling.Common.Interface.ST_INTERFACE_DATA) · Drilling.Common/Motion/CMotionManager.cs:1636 |
| 1600 | new CancellationTokenSource | resolved | System.Threading.CancellationTokenSource.CancellationTokenSource(System.TimeSpan) |
| 1600 | TimeSpan.FromMilliseconds | resolved | System.TimeSpan System.TimeSpan.FromMilliseconds(long) |
| 1607 | _interfaceManager.ExecuteFunction | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<string> Drilling.Common.Interface.CInterfaceManager.ExecuteFunction(Drilling.Common.Interface.EN_EQP_MODULE, int, string, System.Threading.CancellationToken) · Drilling.Common/Interface/CInterfaceManager.cs:385 |
| 1611 | new TimeoutException | resolved | System.TimeoutException.TimeoutException(string?, System.Exception?) |
| 1615 | .Dispose | resolved | void System.Threading.CancellationTokenSource.Dispose() |
| 1618 | ValidateResponse | resolved | string Drilling.Common.Motion.CMotionController.ValidateResponse(string, string) · Drilling.Common/Motion/CMotionManager.cs:1621 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1564 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsPriorityXpsStopCommand(command) |
| 1564 | local-declaration | 지역 변수를 선언합니다: var isPriorityXpsStop = IsPriorityXpsStopCommand(command); |
| 1564 | variable-initializer | 변수의 초기값을 지정합니다: isPriorityXpsStop = IsPriorityXpsStopCommand(command) |
| 1565 | if | 조건에 따라 분기합니다: if (!isPriorityXpsStop) |
| 1567 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 1570 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetInterfaceData() |
| 1570 | local-declaration | 지역 변수를 선언합니다: var interfaceData = GetInterfaceData(); |
| 1570 | variable-initializer | 변수의 초기값을 지정합니다: interfaceData = GetInterfaceData() |
| 1571 | if | 조건에 따라 분기합니다: if (_interfaceManager is null &#124;&#124; interfaceData is null) |
| 1573 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"{Controller} motion interface is not registered.") |
| 1573 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"{Controller} motion interface is not registered."); |
| 1576 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.IsConnect(interfaceData.Device, interfaceData.Number) |
| 1576 | if | 조건에 따라 분기합니다: if (isPriorityXpsStop && !_interfaceManager.IsConnect(interfaceData.Device, interfaceData.Number)) |
| 1578 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"{Controller} priority stop failed because the interface is offline: " + $"{interfaceData.Device}[{interfaceData.Number}]/{interfaceData.NickName}") |
| 1578 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"{Controller} priority stop failed because the interface is offline: " + $"{interfaceData.Device}[{interfaceData.Number}]/{interfaceData.NickName}"); |
| 1581 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.IsConnect(interfaceData.Device, interfaceData.Number) |
| 1581 | if | 조건에 따라 분기합니다: if (!isPriorityXpsStop && !_interfaceManager.IsConnect(interfaceData.Device, interfaceData.Number)) |
| 1583 | if | 조건에 따라 분기합니다: if (interfaceData.InterfaceType == EN_INTERFACE_TYPE.XpsNet) |
| 1584 | await | 비동기 완료를 기다립니다: await _interfaceManager.AutoReconnectXps(interfaceData, cancellationToken) |
| 1584 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.AutoReconnectXps(interfaceData, cancellationToken) |
| 1585 | else | 앞 조건이 거짓인 경로입니다: else |
| 1586 | await | 비동기 완료를 기다립니다: await _interfaceManager.Connect(interfaceData.Device, interfaceData.Number, cancellationToken: cancellationToken) |
| 1586 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.Connect(interfaceData.Device, interfaceData.Number, cancellationToken: cancellationToken) |
| 1589 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.IsConnect(interfaceData.Device, interfaceData.Number) |
| 1589 | if | 조건에 따라 분기합니다: if (!isPriorityXpsStop && !_interfaceManager.IsConnect(interfaceData.Device, interfaceData.Number)) |
| 1591 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"{Controller} motion interface is offline: {interfaceData.Device}[{interfaceData.Number}]/{interfaceData.NickName}") |
| 1591 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"{Controller} motion interface is offline: {interfaceData.Device}[{interfaceData.Number}]/{interfaceData.NickName}"); |
| 1594 | local-declaration | 지역 변수를 선언합니다: CancellationTokenSource? priorityStopTimeout = null; |
| 1594 | variable-initializer | 변수의 초기값을 지정합니다: priorityStopTimeout = null |
| 1595 | local-declaration | 지역 변수를 선언합니다: var commandCancellationToken = cancellationToken; |
| 1595 | variable-initializer | 변수의 초기값을 지정합니다: commandCancellationToken = cancellationToken |
| 1596 | local-declaration | 지역 변수를 선언합니다: var priorityStopTimeoutMs = 0; |
| 1596 | variable-initializer | 변수의 초기값을 지정합니다: priorityStopTimeoutMs = 0 |
| 1597 | if | 조건에 따라 분기합니다: if (isPriorityXpsStop) |
| 1599 | assignment | 값을 대상에 대입합니다: priorityStopTimeoutMs = GetPriorityStopTimeoutMs(interfaceData) |
| 1599 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetPriorityStopTimeoutMs(interfaceData) |
| 1600 | assignment | 값을 대상에 대입합니다: priorityStopTimeout = new CancellationTokenSource(TimeSpan.FromMilliseconds(priorityStopTimeoutMs)) |
| 1600 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CancellationTokenSource(TimeSpan.FromMilliseconds(priorityStopTimeoutMs)) |
| 1600 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromMilliseconds(priorityStopTimeoutMs) |
| 1601 | assignment | 값을 대상에 대입합니다: commandCancellationToken = priorityStopTimeout.Token |
| 1604 | local-declaration | 지역 변수를 선언합니다: string response; |
| 1605 | try | 예외 처리 범위입니다: try |
| 1607 | assignment | 값을 대상에 대입합니다: response = await _interfaceManager.ExecuteFunction(interfaceData.Device, interfaceData.Number, command, commandCancellationToken) |
| 1607 | await | 비동기 완료를 기다립니다: await _interfaceManager.ExecuteFunction(interfaceData.Device, interfaceData.Number, command, commandCancellationToken) |
| 1607 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.ExecuteFunction(interfaceData.Device, interfaceData.Number, command, commandCancellationToken) |
| 1609 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException exception) when (isPriorityXpsStop && priorityStopTimeout?.IsCancellationRequested == true) |
| 1611 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TimeoutException($"{Controller} priority stop timed out after {priorityStopTimeoutMs} ms: {command}", exception) |
| 1611 | throw | 예외를 발생/전달합니다: throw new TimeoutException($"{Controller} priority stop timed out after {priorityStopTimeoutMs} ms: {command}", exception); |
| 1613 | finally | 종료 정리 구간입니다: finally |
| 1615 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Dispose() |
| 1618 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateResponse(command, response) |
| 1618 | return | 호출자에게 값 또는 제어를 반환합니다: return ValidateResponse(command, response); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Send"]
 N0["L1565 if"]
 M -->|포함| N0
 N1["L1571 if"]
 M -->|포함| N1
 N2["L1576 if"]
 M -->|포함| N2
 N3["L1581 if"]
 M -->|포함| N3
 N4["L1583 if"]
 N3 -->|포함| N4
 N5["L1585 else"]
 N4 -->|포함| N5
 N6["L1589 if"]
 M -->|포함| N6
 N7["L1597 if"]
 M -->|포함| N7
 N8["L1605 try"]
 M -->|포함| N8
 N9["L1609 catch"]
 N8 -->|포함| N9
 N10["L1613 finally"]
 N8 -->|포함| N10
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValidateResponse` · L1621–1634

[Drilling.Common/Motion/CMotionManager.cs:1621–1634](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1621-L1634)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Motion.CMotionController.ValidateResponse(string, string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61708:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | string | None | False /  |
| response | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:1511–1511](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1511-L1511) | ValidateResponse | False |
| [Drilling.Common/Motion/CMotionManager.cs:1618–1618](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1618-L1618) | ValidateResponse | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1623 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1625 | new TimeoutException | resolved | System.TimeoutException.TimeoutException(string?) |
| 1628 | response.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 1630 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1623 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(response) |
| 1623 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(response)) |
| 1625 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TimeoutException($"{Controller} motion command timeout: {command}") |
| 1625 | throw | 예외를 발생/전달합니다: throw new TimeoutException($"{Controller} motion command timeout: {command}"); |
| 1628 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: response.StartsWith("ERR", StringComparison.OrdinalIgnoreCase) |
| 1628 | if | 조건에 따라 분기합니다: if (response.StartsWith("ERR", StringComparison.OrdinalIgnoreCase)) |
| 1630 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"{Controller} motion command failed. Command={command}, Response={response}") |
| 1630 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"{Controller} motion command failed. Command={command}, Response={response}"); |
| 1633 | return | 호출자에게 값 또는 제어를 반환합니다: return response; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ValidateResponse"]
 N0["L1623 if"]
 M -->|포함| N0
 N1["L1628 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetPriorityStopTimeoutMs` · L1636–1645

[Drilling.Common/Motion/CMotionManager.cs:1636–1645](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1636-L1645)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Motion.CMotionController.GetPriorityStopTimeoutMs(Drilling.Common.Interface.ST_INTERFACE_DATA) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61708:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| interfaceData | Drilling.Common.Interface.ST_INTERFACE_DATA | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:1599–1599](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1599-L1599) | GetPriorityStopTimeoutMs | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1643 | .Devices.FirstOrDefault | resolved | Drilling.Common.Interface.CInterfaceDevice? System.Collections.Generic.IEnumerable<Drilling.Common.Interface.CInterfaceDevice>.FirstOrDefault<Drilling.Common.Interface.CInterfaceDevice>(System.Func<Drilling.Common.Interface.CInterfaceDevice, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1643 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Devices.FirstOrDefault(MatchesItem) |
| 1643 | local-declaration | 지역 변수를 선언합니다: var configuredTimeoutMs = _interfaceManager?.Devices.FirstOrDefault(MatchesItem)?.ConnectOption.TimeoutMs ?? 0; |
| 1643 | variable-initializer | 변수의 초기값을 지정합니다: configuredTimeoutMs = _interfaceManager?.Devices.FirstOrDefault(MatchesItem)?.ConnectOption.TimeoutMs ?? 0 |
| 1644 | conditional-expression | 조건에 따라 결과식을 선택합니다: configuredTimeoutMs > 0 ? configuredTimeoutMs : 5000 |
| 1644 | return | 호출자에게 값 또는 제어를 반환합니다: return configuredTimeoutMs > 0 ? configuredTimeoutMs : 5000; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `MatchesItem` · L1638–1641

[Drilling.Common/Motion/CMotionManager.cs:1638–1641](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1638-L1641)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool MatchesItem(Drilling.Common.Interface.CInterfaceDevice) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61708:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| device | Drilling.Common.Interface.CInterfaceDevice | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1640 | return | 호출자에게 값 또는 제어를 반환합니다: return device.Data.Device == interfaceData.Device && device.Data.Number == interfaceData.Number && device.Data.InterfaceType == interfaceData.InterfaceType; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsPriorityXpsStopCommand` · L1647–1650

[Drilling.Common/Motion/CMotionManager.cs:1647–1650](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1647-L1650)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.CMotionController.IsPriorityXpsStopCommand(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61708:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| command | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:1564–1564](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1564-L1564) | IsPriorityXpsStopCommand | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1649 | command.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 1649 | command.EndsWith | resolved | bool string.EndsWith(string, System.StringComparison) |
| 1649 | command.EndsWith | resolved | bool string.EndsWith(string, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1649 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.StartsWith("XPS:AXIS:", StringComparison.OrdinalIgnoreCase) |
| 1649 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.EndsWith(":JOG_STOP", StringComparison.OrdinalIgnoreCase) |
| 1649 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: command.EndsWith(":STOP", StringComparison.OrdinalIgnoreCase) |
| 1649 | return | 호출자에게 값 또는 제어를 반환합니다: return command.StartsWith("XPS:AXIS:", StringComparison.OrdinalIgnoreCase) && (command.EndsWith(":JOG_STOP", StringComparison.OrdinalIgnoreCase) &#124;&#124; command.EndsWith(":STOP", StringComparison.OrdinalIgnoreCase)); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryParseAxisStatus` · L1652–1668

[Drilling.Common/Motion/CMotionManager.cs:1652–1668](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1652-L1668)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS? Drilling.Common.Motion.CMotionController.TryParseAxisStatus(Drilling.Common.Motion.ST_MOTOR_DATA, string) |
| 접근/수식자 | Protected / protected, virtual |
| 반환/값 타입 | Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS? |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61708:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | Drilling.Common.Motion.ST_MOTOR_DATA | None | False /  |
| response | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:1511–1511](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1511-L1511) | TryParseAxisStatus | True |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1654 | response.Split | resolved | string[] string.Split(char, System.StringSplitOptions) |
| 1655 | tokens[0].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1655 | tokens[1].Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1660 | tokens[3].ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 1661 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 1661 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1666 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1666 | axis.Axis.ToString | resolved · 동적 구현 선택 가능 | string int.ToString() |
| 1666 | axis.Name.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 1666 | axis.Name.Trim | resolved | string string.Trim() |
| 1667 | new ST_MOTOR_AXIS_STATUS | resolved | Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS.ST_MOTOR_AXIS_STATUS(string, string, double, double, double, bool, bool, bool, bool, bool, double, double, int) · Drilling.Common/Motion/CMotionManager.cs:1725 |
| 1667 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1654 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: response.Split(':', StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries) |
| 1654 | local-declaration | 지역 변수를 선언합니다: var tokens = response.Split(':', StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries); |
| 1654 | variable-initializer | 변수의 초기값을 지정합니다: tokens = response.Split(':', StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries) |
| 1655 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[0].Equals("OK", StringComparison.OrdinalIgnoreCase) |
| 1655 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[1].Equals("AXIS", StringComparison.OrdinalIgnoreCase) |
| 1655 | if | 조건에 따라 분기합니다: if (tokens.Length < 5 &#124;&#124; !tokens[0].Equals("OK", StringComparison.OrdinalIgnoreCase) &#124;&#124; !tokens[1].Equals("AXIS", StringComparison.OrdinalIgnoreCase)) |
| 1657 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 1660 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tokens[3].ToUpperInvariant() |
| 1660 | local-declaration | 지역 변수를 선언합니다: var command = tokens[3].ToUpperInvariant(); |
| 1660 | variable-initializer | 변수의 초기값을 지정합니다: command = tokens[3].ToUpperInvariant() |
| 1661 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(tokens[4], NumberStyles.Float, CultureInfo.InvariantCulture, out var position) |
| 1661 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(position) |
| 1661 | if | 조건에 따라 분기합니다: if (command != "FPOS" &#124;&#124; !double.TryParse(tokens[4], NumberStyles.Float, CultureInfo.InvariantCulture, out var position) &#124;&#124; !double.IsFinite(position)) |
| 1663 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 1666 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(axis.Name) |
| 1666 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: axis.Axis.ToString() |
| 1666 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: axis.Name.Trim().ToUpperInvariant() |
| 1666 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: axis.Name.Trim() |
| 1666 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(axis.Name) ? axis.Axis.ToString() : axis.Name.Trim().ToUpperInvariant() |
| 1666 | local-declaration | 지역 변수를 선언합니다: var axisId = string.IsNullOrWhiteSpace(axis.Name) ? axis.Axis.ToString() : axis.Name.Trim().ToUpperInvariant(); |
| 1666 | variable-initializer | 변수의 초기값을 지정합니다: axisId = string.IsNullOrWhiteSpace(axis.Name) ? axis.Axis.ToString() : axis.Name.Trim().ToUpperInvariant() |
| 1667 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MOTOR_AXIS_STATUS(axisId, string.IsNullOrWhiteSpace(axis.DisplayName) ? axisId : axis.DisplayName, position, position, position, true, true, false, false, false, AxisNo: axis.Axis) |
| 1667 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(axis.DisplayName) |
| 1667 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(axis.DisplayName) ? axisId : axis.DisplayName |
| 1667 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_MOTOR_AXIS_STATUS(axisId, string.IsNullOrWhiteSpace(axis.DisplayName) ? axisId : axis.DisplayName, position, position, position, true, true, false, false, false, AxisNo: axis.Axis); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryParseAxisStatus"]
 N0["L1655 if"]
 M -->|포함| N0
 N1["L1661 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetInterfaceData` · L1670–1704

[Drilling.Common/Motion/CMotionManager.cs:1670–1704](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1670-L1704)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.ST_INTERFACE_DATA? Drilling.Common.Motion.CMotionController.GetInterfaceData() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Interface.ST_INTERFACE_DATA? |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61708:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:1439–1439](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1439-L1439) | GetInterfaceData | False |
| [Drilling.Common/Motion/CMotionManager.cs:1443–1443](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1443-L1443) | GetInterfaceData | False |
| [Drilling.Common/Motion/CMotionManager.cs:1448–1448](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1448-L1448) | GetInterfaceData | False |
| [Drilling.Common/Motion/CMotionManager.cs:1463–1463](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1463-L1463) | GetInterfaceData | False |
| [Drilling.Common/Motion/CMotionManager.cs:1496–1496](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1496-L1496) | GetInterfaceData | False |
| [Drilling.Common/Motion/CMotionManager.cs:1570–1570](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1570-L1570) | GetInterfaceData | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1687 | _interfaceManager.GetInterfaceList(PrimaryModule).Where(ShouldIncludeItem).OrderBy(SelectNickName, StringComparer.OrdinalIgnoreCase).FirstOrDefault | resolved | Drilling.Common.Interface.ST_INTERFACE_DATA? System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_INTERFACE_DATA>.FirstOrDefault<Drilling.Common.Interface.ST_INTERFACE_DATA>() |
| 1687 | _interfaceManager.GetInterfaceList(PrimaryModule).Where(ShouldIncludeItem).OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Interface.ST_INTERFACE_DATA> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_INTERFACE_DATA>.OrderBy<Drilling.Common.Interface.ST_INTERFACE_DATA, string>(System.Func<Drilling.Common.Interface.ST_INTERFACE_DATA, string>, System.Collections.Generic.IComparer<string>?) |
| 1687 | _interfaceManager.GetInterfaceList(PrimaryModule).Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_INTERFACE_DATA> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_INTERFACE_DATA>.Where<Drilling.Common.Interface.ST_INTERFACE_DATA>(System.Func<Drilling.Common.Interface.ST_INTERFACE_DATA, bool>) |
| 1687 | _interfaceManager.GetInterfaceList | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_INTERFACE_DATA> Drilling.Common.Interface.CInterfaceManager.GetInterfaceList(Drilling.Common.Interface.EN_EQP_MODULE?) · Drilling.Common/Interface/CInterfaceManager.cs:507 |
| 1703 | _interfaceManager.GetInterfaceList(EN_EQP_MODULE.Motion).Where(MatchesNumber).OrderBy(SelectNickName2, StringComparer.OrdinalIgnoreCase).FirstOrDefault | resolved | Drilling.Common.Interface.ST_INTERFACE_DATA? System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_INTERFACE_DATA>.FirstOrDefault<Drilling.Common.Interface.ST_INTERFACE_DATA>() |
| 1703 | _interfaceManager.GetInterfaceList(EN_EQP_MODULE.Motion).Where(MatchesNumber).OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Interface.ST_INTERFACE_DATA> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_INTERFACE_DATA>.OrderBy<Drilling.Common.Interface.ST_INTERFACE_DATA, string>(System.Func<Drilling.Common.Interface.ST_INTERFACE_DATA, string>, System.Collections.Generic.IComparer<string>?) |
| 1703 | _interfaceManager.GetInterfaceList(EN_EQP_MODULE.Motion).Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_INTERFACE_DATA> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_INTERFACE_DATA>.Where<Drilling.Common.Interface.ST_INTERFACE_DATA>(System.Func<Drilling.Common.Interface.ST_INTERFACE_DATA, bool>) |
| 1703 | _interfaceManager.GetInterfaceList | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_INTERFACE_DATA> Drilling.Common.Interface.CInterfaceManager.GetInterfaceList(Drilling.Common.Interface.EN_EQP_MODULE?) · Drilling.Common/Interface/CInterfaceManager.cs:507 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1672 | if | 조건에 따라 분기합니다: if (_interfaceManager is null) |
| 1674 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 1687 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.GetInterfaceList(PrimaryModule).Where(ShouldIncludeItem).OrderBy(SelectNickName, StringComparer.OrdinalIgnoreCase).FirstOrDefault() |
| 1687 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.GetInterfaceList(PrimaryModule).Where(ShouldIncludeItem).OrderBy(SelectNickName, StringComparer.OrdinalIgnoreCase) |
| 1687 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.GetInterfaceList(PrimaryModule).Where(ShouldIncludeItem) |
| 1687 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.GetInterfaceList(PrimaryModule) |
| 1687 | local-declaration | 지역 변수를 선언합니다: var primary = _interfaceManager.GetInterfaceList(PrimaryModule).Where(ShouldIncludeItem).OrderBy(SelectNickName, StringComparer.OrdinalIgnoreCase).FirstOrDefault(); |
| 1687 | variable-initializer | 변수의 초기값을 지정합니다: primary = _interfaceManager.GetInterfaceList(PrimaryModule).Where(ShouldIncludeItem).OrderBy(SelectNickName, StringComparer.OrdinalIgnoreCase).FirstOrDefault() |
| 1688 | if | 조건에 따라 분기합니다: if (primary is not null) |
| 1690 | return | 호출자에게 값 또는 제어를 반환합니다: return primary; |
| 1703 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.GetInterfaceList(EN_EQP_MODULE.Motion).Where(MatchesNumber).OrderBy(SelectNickName2, StringComparer.OrdinalIgnoreCase).FirstOrDefault() |
| 1703 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.GetInterfaceList(EN_EQP_MODULE.Motion).Where(MatchesNumber).OrderBy(SelectNickName2, StringComparer.OrdinalIgnoreCase) |
| 1703 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.GetInterfaceList(EN_EQP_MODULE.Motion).Where(MatchesNumber) |
| 1703 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _interfaceManager.GetInterfaceList(EN_EQP_MODULE.Motion) |
| 1703 | return | 호출자에게 값 또는 제어를 반환합니다: return _interfaceManager.GetInterfaceList(EN_EQP_MODULE.Motion).Where(MatchesNumber).OrderBy(SelectNickName2, StringComparer.OrdinalIgnoreCase).FirstOrDefault(); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetInterfaceData"]
 N0["L1672 if"]
 M -->|포함| N0
 N1["L1688 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ShouldIncludeItem` · L1677–1680

[Drilling.Common/Motion/CMotionManager.cs:1677–1680](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1677-L1680)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool ShouldIncludeItem(Drilling.Common.Interface.ST_INTERFACE_DATA) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61708:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| data | Drilling.Common.Interface.ST_INTERFACE_DATA | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1679 | return | 호출자에게 값 또는 제어를 반환합니다: return data.Number == DeviceNo; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectNickName` · L1682–1685

[Drilling.Common/Motion/CMotionManager.cs:1682–1685](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1682-L1685)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectNickName(Drilling.Common.Interface.ST_INTERFACE_DATA) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61708:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| data | Drilling.Common.Interface.ST_INTERFACE_DATA | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1684 | return | 호출자에게 값 또는 제어를 반환합니다: return data.NickName; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `MatchesNumber` · L1693–1696

[Drilling.Common/Motion/CMotionManager.cs:1693–1696](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1693-L1696)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool MatchesNumber(Drilling.Common.Interface.ST_INTERFACE_DATA) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61708:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| data | Drilling.Common.Interface.ST_INTERFACE_DATA | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1695 | return | 호출자에게 값 또는 제어를 반환합니다: return data.Number == DeviceNo; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectNickName2` · L1698–1701

[Drilling.Common/Motion/CMotionManager.cs:1698–1701](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1698-L1701)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectNickName2(Drilling.Common.Interface.ST_INTERFACE_DATA) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:61708:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| data | Drilling.Common.Interface.ST_INTERFACE_DATA | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1700 | return | 호출자에게 값 또는 제어를 반환합니다: return data.NickName; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `ServoOn` · L1709–1709

[Drilling.Common/Motion/CMotionManager.cs:1709–1709](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1709-L1709)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.EN_MOTION_COMMAND.ServoOn |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Motion.EN_MOTION_COMMAND |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:76089:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `ServoOff` · L1710–1710

[Drilling.Common/Motion/CMotionManager.cs:1710–1710](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1710-L1710)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.EN_MOTION_COMMAND.ServoOff |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Motion.EN_MOTION_COMMAND |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:76089:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Home` · L1711–1711

[Drilling.Common/Motion/CMotionManager.cs:1711–1711](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1711-L1711)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.EN_MOTION_COMMAND.Home |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Motion.EN_MOTION_COMMAND |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:76089:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `MoveAbs` · L1712–1712

[Drilling.Common/Motion/CMotionManager.cs:1712–1712](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1712-L1712)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.EN_MOTION_COMMAND.MoveAbs |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Motion.EN_MOTION_COMMAND |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:76089:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `MoveRel` · L1713–1713

[Drilling.Common/Motion/CMotionManager.cs:1713–1713](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1713-L1713)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.EN_MOTION_COMMAND.MoveRel |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Motion.EN_MOTION_COMMAND |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:76089:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Stop` · L1714–1714

[Drilling.Common/Motion/CMotionManager.cs:1714–1714](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1714-L1714)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.EN_MOTION_COMMAND.Stop |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Motion.EN_MOTION_COMMAND |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:76089:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `ResetAlarm` · L1715–1715

[Drilling.Common/Motion/CMotionManager.cs:1715–1715](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1715-L1715)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.EN_MOTION_COMMAND.ResetAlarm |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Motion.EN_MOTION_COMMAND |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:76089:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `SetProfile` · L1716–1716

[Drilling.Common/Motion/CMotionManager.cs:1716–1716](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1716-L1716)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.EN_MOTION_COMMAND.SetProfile |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Motion.EN_MOTION_COMMAND |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:76089:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `JogPositive` · L1717–1717

[Drilling.Common/Motion/CMotionManager.cs:1717–1717](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1717-L1717)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.EN_MOTION_COMMAND.JogPositive |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Motion.EN_MOTION_COMMAND |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:76089:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `JogNegative` · L1718–1718

[Drilling.Common/Motion/CMotionManager.cs:1718–1718](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1718-L1718)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.EN_MOTION_COMMAND.JogNegative |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Motion.EN_MOTION_COMMAND |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:76089:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `JogStop` · L1719–1719

[Drilling.Common/Motion/CMotionManager.cs:1719–1719](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1719-L1719)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.EN_MOTION_COMMAND.JogStop |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Motion.EN_MOTION_COMMAND |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:76089:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Refresh` · L1720–1720

[Drilling.Common/Motion/CMotionManager.cs:1720–1720](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1720-L1720)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.EN_MOTION_COMMAND.Refresh |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Motion.EN_MOTION_COMMAND |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:76089:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsOffline` · L1741–1741

[Drilling.Common/Motion/CMotionManager.cs:1741–1741](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1741-L1741)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS.IsOffline |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:76657:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsOffline` · L1741–1741

[Drilling.Common/Motion/CMotionManager.cs:1741–1741](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1741-L1741)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS.IsOffline.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:76657:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_IsOffline` · L1741–1741

[Drilling.Common/Motion/CMotionManager.cs:1741–1741](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1741-L1741)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS.IsOffline.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:76657:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LoadAll` · L1789–1789

[Drilling.Common/Motion/CMotionManager.cs:1789–1789](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1789-L1789)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA> Drilling.Common.Motion.CMotorFileBase.LoadAll(System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, abstract |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MOTOR_DATA> |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:78694:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Managers/CManager.cs:511–511](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Managers/CManager.cs#L511-L511) | _motorFile.LoadAll | False |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L1795–1810

[Drilling.Common/Motion/CMotionManager.cs:1795–1810](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1795-L1810)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.CTrapezoidalMotion.CTrapezoidalMotion(double, double, double, double?) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:78953:ClassDeclaration |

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
| [Drilling.Common/Motion/CMotionManager.cs:1261–1261](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1261-L1261) | new CTrapezoidalMotion | False |
| [Drilling.Common/Review/CZeroDefenceRecipePlan.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Review/CZeroDefenceRecipePlan.cs#L44-L44) | new CTrapezoidalMotion | False |
| [Drilling.Common/Review/CZeroDefenceRecipePlan.cs:232–232](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Review/CZeroDefenceRecipePlan.cs#L232-L232) | new CTrapezoidalMotion | False |
| [Drilling.Common/Review/CZeroDefenceRecipePlan.cs:233–233](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Review/CZeroDefenceRecipePlan.cs#L233-L233) | new CTrapezoidalMotion | False |
| [Drilling.Common/Review/CZeroDefenceRecipePlan.cs:261–261](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Review/CZeroDefenceRecipePlan.cs#L261-L261) | new CTrapezoidalMotion | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1798 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1798 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1798 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1798 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1799 | new ArgumentException | resolved | System.ArgumentException.ArgumentException(string?) |
| 1803 | Math.Min | resolved | double System.Math.Min(double, double) |
| 1803 | Math.Sqrt | resolved | double System.Math.Sqrt(double) |
| 1806 | Math.Max | resolved | double System.Math.Max(double, double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1797 | local-declaration | 지역 변수를 선언합니다: var dec = deceleration ?? acceleration; |
| 1797 | variable-initializer | 변수의 초기값을 지정합니다: dec = deceleration ?? acceleration |
| 1798 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(distance) |
| 1798 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(speed) |
| 1798 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(acceleration) |
| 1798 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(dec) |
| 1798 | if | 조건에 따라 분기합니다: if (!double.IsFinite(distance) &#124;&#124; distance < 0 &#124;&#124; !double.IsFinite(speed) &#124;&#124; speed <= 0 &#124;&#124; !double.IsFinite(acceleration) &#124;&#124; acceleration <= 0 &#124;&#124; !double.IsFinite(dec) &#124;&#124; dec <= 0) |
| 1799 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentException("이동 거리·속도·가감속 값을 확인해 주세요.") |
| 1799 | throw | 예외를 발생/전달합니다: throw new ArgumentException("이동 거리·속도·가감속 값을 확인해 주세요."); |
| 1800 | assignment | 값을 대상에 대입합니다: Distance = distance |
| 1801 | assignment | 값을 대상에 대입합니다: Acceleration = acceleration |
| 1802 | assignment | 값을 대상에 대입합니다: Deceleration = dec |
| 1803 | assignment | 값을 대상에 대입합니다: PeakSpeed = Math.Min(speed, Math.Sqrt(2 * distance / (1 / acceleration + 1 / dec))) |
| 1803 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(speed, Math.Sqrt(2 * distance / (1 / acceleration + 1 / dec))) |
| 1803 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sqrt(2 * distance / (1 / acceleration + 1 / dec)) |
| 1804 | assignment | 값을 대상에 대입합니다: AccelerationDistance = PeakSpeed * PeakSpeed / (2 * acceleration) |
| 1805 | assignment | 값을 대상에 대입합니다: DecelerationDistance = PeakSpeed * PeakSpeed / (2 * dec) |
| 1806 | assignment | 값을 대상에 대입합니다: CruiseDistance = Math.Max(0, distance - AccelerationDistance - DecelerationDistance) |
| 1806 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, distance - AccelerationDistance - DecelerationDistance) |
| 1807 | assignment | 값을 대상에 대입합니다: AccelerationTime = PeakSpeed / acceleration |
| 1808 | assignment | 값을 대상에 대입합니다: CruiseTime = PeakSpeed == 0 ? 0 : CruiseDistance / PeakSpeed |
| 1808 | conditional-expression | 조건에 따라 결과식을 선택합니다: PeakSpeed == 0 ? 0 : CruiseDistance / PeakSpeed |
| 1809 | assignment | 값을 대상에 대입합니다: Duration = AccelerationTime + CruiseTime + PeakSpeed / dec |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M[".ctor"]
 N0["L1798 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Distance` · L1812–1812

[Drilling.Common/Motion/CMotionManager.cs:1812–1812](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1812-L1812)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CTrapezoidalMotion.Distance |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:78953:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Distance` · L1812–1812

[Drilling.Common/Motion/CMotionManager.cs:1812–1812](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1812-L1812)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CTrapezoidalMotion.Distance.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:78953:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `PeakSpeed` · L1813–1813

[Drilling.Common/Motion/CMotionManager.cs:1813–1813](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1813-L1813)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CTrapezoidalMotion.PeakSpeed |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:78953:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_PeakSpeed` · L1813–1813

[Drilling.Common/Motion/CMotionManager.cs:1813–1813](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1813-L1813)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CTrapezoidalMotion.PeakSpeed.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:78953:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Acceleration` · L1814–1814

[Drilling.Common/Motion/CMotionManager.cs:1814–1814](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1814-L1814)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CTrapezoidalMotion.Acceleration |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:78953:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Acceleration` · L1814–1814

[Drilling.Common/Motion/CMotionManager.cs:1814–1814](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1814-L1814)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CTrapezoidalMotion.Acceleration.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:78953:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Deceleration` · L1815–1815

[Drilling.Common/Motion/CMotionManager.cs:1815–1815](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1815-L1815)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CTrapezoidalMotion.Deceleration |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:78953:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Deceleration` · L1815–1815

[Drilling.Common/Motion/CMotionManager.cs:1815–1815](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1815-L1815)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CTrapezoidalMotion.Deceleration.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:78953:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `AccelerationDistance` · L1816–1816

[Drilling.Common/Motion/CMotionManager.cs:1816–1816](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1816-L1816)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CTrapezoidalMotion.AccelerationDistance |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:78953:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_AccelerationDistance` · L1816–1816

[Drilling.Common/Motion/CMotionManager.cs:1816–1816](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1816-L1816)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CTrapezoidalMotion.AccelerationDistance.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:78953:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `DecelerationDistance` · L1817–1817

[Drilling.Common/Motion/CMotionManager.cs:1817–1817](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1817-L1817)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CTrapezoidalMotion.DecelerationDistance |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:78953:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_DecelerationDistance` · L1817–1817

[Drilling.Common/Motion/CMotionManager.cs:1817–1817](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1817-L1817)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CTrapezoidalMotion.DecelerationDistance.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:78953:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CruiseDistance` · L1818–1818

[Drilling.Common/Motion/CMotionManager.cs:1818–1818](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1818-L1818)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CTrapezoidalMotion.CruiseDistance |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:78953:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CruiseDistance` · L1818–1818

[Drilling.Common/Motion/CMotionManager.cs:1818–1818](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1818-L1818)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CTrapezoidalMotion.CruiseDistance.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:78953:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `AccelerationTime` · L1819–1819

[Drilling.Common/Motion/CMotionManager.cs:1819–1819](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1819-L1819)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CTrapezoidalMotion.AccelerationTime |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:78953:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_AccelerationTime` · L1819–1819

[Drilling.Common/Motion/CMotionManager.cs:1819–1819](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1819-L1819)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CTrapezoidalMotion.AccelerationTime.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:78953:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CruiseTime` · L1820–1820

[Drilling.Common/Motion/CMotionManager.cs:1820–1820](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1820-L1820)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CTrapezoidalMotion.CruiseTime |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:78953:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CruiseTime` · L1820–1820

[Drilling.Common/Motion/CMotionManager.cs:1820–1820](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1820-L1820)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CTrapezoidalMotion.CruiseTime.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:78953:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Duration` · L1821–1821

[Drilling.Common/Motion/CMotionManager.cs:1821–1821](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1821-L1821)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CTrapezoidalMotion.Duration |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:78953:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Duration` · L1821–1821

[Drilling.Common/Motion/CMotionManager.cs:1821–1821](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1821-L1821)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CTrapezoidalMotion.Duration.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:78953:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TimeAt` · L1823–1833

[Drilling.Common/Motion/CMotionManager.cs:1823–1833](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1823-L1833)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Motion.CTrapezoidalMotion.TimeAt(double) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:78953:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| distance | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/CZeroDefenceRecipePlan.cs:244–244](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Review/CZeroDefenceRecipePlan.cs#L244-L244) | stage.TimeAt | False |
| [Drilling.Common/Review/CZeroDefenceRecipePlan.cs:245–245](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Review/CZeroDefenceRecipePlan.cs#L245-L245) | stage.TimeAt | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1825 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1826 | new ArgumentOutOfRangeException | resolved | System.ArgumentOutOfRangeException.ArgumentOutOfRangeException(string?, string?) |
| 1826 | nameof | unresolved | None |
| 1827 | Math.Clamp | resolved | double System.Math.Clamp(double, double, double) |
| 1829 | Math.Sqrt | resolved | double System.Math.Sqrt(double) |
| 1832 | Math.Sqrt | resolved | double System.Math.Sqrt(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1825 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(distance) |
| 1825 | if | 조건에 따라 분기합니다: if (!double.IsFinite(distance) &#124;&#124; distance < -1e-8 &#124;&#124; distance > Distance + 1e-8) |
| 1826 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentOutOfRangeException(nameof(distance), "MCC 이동 구간 밖입니다.") |
| 1826 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(distance) |
| 1826 | throw | 예외를 발생/전달합니다: throw new ArgumentOutOfRangeException(nameof(distance), "MCC 이동 구간 밖입니다."); |
| 1827 | assignment | 값을 대상에 대입합니다: distance = Math.Clamp(distance, 0, Distance) |
| 1827 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(distance, 0, Distance) |
| 1828 | if | 조건에 따라 분기합니다: if (distance <= AccelerationDistance) |
| 1829 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sqrt(2 * distance / Acceleration) |
| 1829 | return | 호출자에게 값 또는 제어를 반환합니다: return Math.Sqrt(2 * distance / Acceleration); |
| 1830 | if | 조건에 따라 분기합니다: if (distance <= AccelerationDistance + CruiseDistance) |
| 1831 | return | 호출자에게 값 또는 제어를 반환합니다: return AccelerationTime + (distance - AccelerationDistance) / PeakSpeed; |
| 1832 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sqrt(2 * (Distance - distance) / Deceleration) |
| 1832 | return | 호출자에게 값 또는 제어를 반환합니다: return Duration - Math.Sqrt(2 * (Distance - distance) / Deceleration); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TimeAt"]
 N0["L1825 if"]
 M -->|포함| N0
 N1["L1828 if"]
 M -->|포함| N1
 N2["L1830 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `At` · L1835–1847

[Drilling.Common/Motion/CMotionManager.cs:1835–1847](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1835-L1847)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (double Position, double Speed) Drilling.Common.Motion.CTrapezoidalMotion.At(double) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | (double Position, double Speed) |
| 소속 타입 | source:Drilling.Common/Motion/CMotionManager.cs:78953:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| seconds | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Motion/CMotionManager.cs:1335–1335](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Motion/CMotionManager.cs#L1335-L1335) | profile.At | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1837 | if | 조건에 따라 분기합니다: if (seconds >= Duration) |
| 1838 | return | 호출자에게 값 또는 제어를 반환합니다: return (Distance, 0); |
| 1839 | if | 조건에 따라 분기합니다: if (seconds <= 0) |
| 1840 | return | 호출자에게 값 또는 제어를 반환합니다: return (0, 0); |
| 1841 | if | 조건에 따라 분기합니다: if (seconds < AccelerationTime) |
| 1842 | return | 호출자에게 값 또는 제어를 반환합니다: return (0.5 * Acceleration * seconds * seconds, Acceleration * seconds); |
| 1843 | if | 조건에 따라 분기합니다: if (seconds < AccelerationTime + CruiseTime) |
| 1844 | return | 호출자에게 값 또는 제어를 반환합니다: return (AccelerationDistance + PeakSpeed * (seconds - AccelerationTime), PeakSpeed); |
| 1845 | local-declaration | 지역 변수를 선언합니다: var left = Duration - seconds; |
| 1845 | variable-initializer | 변수의 초기값을 지정합니다: left = Duration - seconds |
| 1846 | return | 호출자에게 값 또는 제어를 반환합니다: return (Distance - 0.5 * Deceleration * left * left, Deceleration * left); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["At"]
 N0["L1837 if"]
 M -->|포함| N0
 N1["L1839 if"]
 M -->|포함| N1
 N2["L1841 if"]
 M -->|포함| N2
 N3["L1843 if"]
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
