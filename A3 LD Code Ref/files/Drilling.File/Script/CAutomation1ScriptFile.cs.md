# Drilling.File/Script/CAutomation1ScriptFile.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | f5126ea4caf51660a4c20e40aceaacddb32e705d |
| 원본 SHA256 | d9887658c09654b9c6a656d9e7433f8bd3bca4c20338a02da0e2e1e765b5995b |
| 파일 분류 | code |
| 원본 크기/행 | 105,970 bytes / 2,524 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs) |

## 파일의 역할과 읽는 순서

정의·설정·레시피·결과·스크립트의 파일 입출력과 데이터 형식을 담당합니다. 저장 필드를 통신 송신 필드로 단정하지 않습니다.

![파일 관계도](../../../diagrams/files/8b8f115901d9bf8786c8.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CAutomation1ScriptFile | ClassDeclaration | 10–2524 | CAutomation1ScriptFile: CAutomationScriptFileBase |
| EN_SCRIPT_FOLLOW_AXIS | EnumDeclaration | 23–27 | EN_SCRIPT_FOLLOW_AXIS |
| CAutomation1Script | ClassDeclaration | 1453–2523 | CAutomation1Script: CAutomation1ScriptBase |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| DefaultScriptFileName | FieldDeclaration | L12–12 | string Drilling.File.Script.CAutomation1ScriptFile.DefaultScriptFileName |
| ProcessCoordinateListFileName | FieldDeclaration | L13–13 | string Drilling.File.Script.CAutomation1ScriptFile.ProcessCoordinateListFileName |
| ProcessShotCoordinateCsvFileName | FieldDeclaration | L14–14 | string Drilling.File.Script.CAutomation1ScriptFile.ProcessShotCoordinateCsvFileName |
| StandardDirectoryName | FieldDeclaration | L15–15 | string Drilling.File.Script.CAutomation1ScriptFile.StandardDirectoryName |
| BufferedRunDirectoryName | FieldDeclaration | L16–16 | string Drilling.File.Script.CAutomation1ScriptFile.BufferedRunDirectoryName |
| SuppressedShotLines | FieldDeclaration | L17–17 | string Drilling.File.Script.CAutomation1ScriptFile.SuppressedShotLines |
| SimulatorHeader | FieldDeclaration | L18–18 | string Drilling.File.Script.CAutomation1ScriptFile.SimulatorHeader |
| Automation1SimulatorUseKey | FieldDeclaration | L19–19 | string Drilling.File.Script.CAutomation1ScriptFile.Automation1SimulatorUseKey |
| Automation1SimulatorWaitMilliseconds | FieldDeclaration | L20–20 | int Drilling.File.Script.CAutomation1ScriptFile.Automation1SimulatorWaitMilliseconds |
| MinimumEncoderScaleMagnitude | FieldDeclaration | L21–21 | double Drilling.File.Script.CAutomation1ScriptFile.MinimumEncoderScaleMagnitude |
| MofSetupDelayMsec | FieldDeclaration | L22–22 | double Drilling.File.Script.CAutomation1ScriptFile.MofSetupDelayMsec |
| X | EnumMemberDeclaration | L25–25 | Drilling.File.Script.CAutomation1ScriptFile.EN_SCRIPT_FOLLOW_AXIS.X |
| Y | EnumMemberDeclaration | L26–26 | Drilling.File.Script.CAutomation1ScriptFile.EN_SCRIPT_FOLLOW_AXIS.Y |
| _scriptDirectory | FieldDeclaration | L29–29 | string Drilling.File.Script.CAutomation1ScriptFile._scriptDirectory |
| .ctor | ConstructorDeclaration | L30–34 | Drilling.File.Script.CAutomation1ScriptFile.CAutomation1ScriptFile(string?) |
| ScriptFileName | PropertyDeclaration | L36–42 | string Drilling.File.Script.CAutomation1ScriptFile.ScriptFileName |
| get_ScriptFileName | GetAccessorDeclaration | L38–41 | string Drilling.File.Script.CAutomation1ScriptFile.ScriptFileName.get |
| Create | MethodDeclaration | L44–47 | Drilling.Common.Station.CAutomation1ScriptBase Drilling.File.Script.CAutomation1ScriptFile.Create(string?) |
| Build | MethodDeclaration | L49–52 | Drilling.Common.Station.ST_SCRIPT_BUILD_RESULT Drilling.File.Script.CAutomation1ScriptFile.Build(Drilling.Common.Station.ST_PROCESS_MODEL, System.Threading.CancellationToken) |
| Build | MethodDeclaration | L54–115 | Drilling.Common.Station.ST_SCRIPT_BUILD_RESULT Drilling.File.Script.CAutomation1ScriptFile.Build(Drilling.Common.Station.ST_PROCESS_MODEL, string, System.Threading.CancellationToken) |
| ShouldIncludeItem | LocalFunctionStatement | L61–64 | bool ShouldIncludeItem(Drilling.Common.Station.ST_HEAD_PROCESS_PLAN) |
| SelectItem | LocalFunctionStatement | L66–72 | Drilling.Common.Station.ST_HEAD_PROCESS_PLAN SelectItem(Drilling.Common.Station.ST_HEAD_PROCESS_PLAN) |
| ShouldIncludeHead | LocalFunctionStatement | L74–77 | bool ShouldIncludeHead(Drilling.Common.Station.ST_HEAD_PROCESS_PLAN) |
| SelectTotalShots | LocalFunctionStatement | L108–111 | int SelectTotalShots(Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT) |
| LoadLatest | MethodDeclaration | L117–188 | Drilling.Common.Station.ST_SCRIPT_BUILD_RESULT Drilling.File.Script.CAutomation1ScriptFile.LoadLatest(Drilling.Common.Station.ST_PROCESS_MODEL, string, System.Threading.CancellationToken) |
| Header | LocalFunctionStatement | L133–134 | string Header(string) |
| PrepareMofReplay | MethodDeclaration | L190–231 | string Drilling.File.Script.CAutomation1ScriptFile.PrepareMofReplay(string, string[], bool, string, string, System.Text.Encoding, System.Threading.CancellationToken) |
| BuildShotCoordinateCsvLines | MethodDeclaration | L233–383 | System.Collections.Generic.IReadOnlyList<string> Drilling.File.Script.CAutomation1ScriptFile.BuildShotCoordinateCsvLines(Drilling.Common.Station.ST_PROCESS_MODEL, System.DateTimeOffset, System.Collections.Generic.IReadOnlyList<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>) |
| ShotCellNo | MethodDeclaration | L385–388 | int Drilling.File.Script.CAutomation1ScriptFile.ShotCellNo(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT) |
| ShotRowNo | MethodDeclaration | L390–393 | int Drilling.File.Script.CAutomation1ScriptFile.ShotRowNo(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT) |
| ShotColumnNo | MethodDeclaration | L395–398 | int Drilling.File.Script.CAutomation1ScriptFile.ShotColumnNo(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT) |
| ShotHeadNo | MethodDeclaration | L400–403 | int Drilling.File.Script.CAutomation1ScriptFile.ShotHeadNo(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT) |
| ReadParameterText | MethodDeclaration | L405–410 | string Drilling.File.Script.CAutomation1ScriptFile.ReadParameterText(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, string) |
| BuildCoordinateListLines | MethodDeclaration | L412–448 | System.Collections.Generic.IReadOnlyList<string> Drilling.File.Script.CAutomation1ScriptFile.BuildCoordinateListLines(Drilling.Common.Station.ST_PROCESS_MODEL, System.DateTimeOffset, System.Collections.Generic.IReadOnlyList<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>, System.Collections.Generic.IReadOnlyList<Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT>, System.Collections.Generic.IReadOnlyDictionary<int, System.Collections.Generic.List<int>>) |
| SelectHeadNo | LocalFunctionStatement | L415–418 | int SelectHeadNo(Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT) |
| SelectTotalShots | LocalFunctionStatement | L428–431 | int SelectTotalShots(Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT) |
| IsMofLaserEnabled | MethodDeclaration | L450–453 | bool Drilling.File.Script.CAutomation1ScriptFile.IsMofLaserEnabled(Drilling.Common.Station.ST_PROCESS_MODEL) |
| BuildHeadLines | MethodDeclaration | L455–651 | System.Collections.Generic.IReadOnlyList<string> Drilling.File.Script.CAutomation1ScriptFile.BuildHeadLines(Drilling.Common.Station.ST_PROCESS_MODEL, Drilling.Common.Station.ST_HEAD_PROCESS_PLAN, System.DateTimeOffset, bool, long, bool, out System.Collections.Generic.List<int>) |
| ResolveMachiningAxis | MethodDeclaration | L653–675 | Drilling.File.Script.CAutomation1ScriptFile.EN_SCRIPT_FOLLOW_AXIS Drilling.File.Script.CAutomation1ScriptFile.ResolveMachiningAxis(System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>, bool) |
| ResolveLineMachiningAxis | MethodDeclaration | L677–692 | Drilling.File.Script.CAutomation1ScriptFile.EN_SCRIPT_FOLLOW_AXIS Drilling.File.Script.CAutomation1ScriptFile.ResolveLineMachiningAxis(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT?, Drilling.File.Script.CAutomation1ScriptFile.EN_SCRIPT_FOLLOW_AXIS, bool) |
| IsScanLineFirstShot | MethodDeclaration | L694–702 | bool Drilling.File.Script.CAutomation1ScriptFile.IsScanLineFirstShot(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT?, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT) |
| FindNextPointInSameScanLine | MethodDeclaration | L704–719 | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT? Drilling.File.Script.CAutomation1ScriptFile.FindNextPointInSameScanLine(System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>, int, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT) |
| AppendLinePreApproachMove | MethodDeclaration | L721–745 | void Drilling.File.Script.CAutomation1ScriptFile.AppendLinePreApproachMove(System.Collections.Generic.List<string>, string, string, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT?, Drilling.File.Script.CAutomation1ScriptFile.EN_SCRIPT_FOLLOW_AXIS, double, double, bool) |
| ResolveLinePreApproachDirection | MethodDeclaration | L747–759 | double Drilling.File.Script.CAutomation1ScriptFile.ResolveLinePreApproachDirection(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT?, Drilling.File.Script.CAutomation1ScriptFile.EN_SCRIPT_FOLLOW_AXIS, bool) |
| ReadHeadScanFieldHalfWidth | MethodDeclaration | L761–770 | double Drilling.File.Script.CAutomation1ScriptFile.ReadHeadScanFieldHalfWidth(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) |
| ReadScriptAxisPosition | MethodDeclaration | L772–780 | double Drilling.File.Script.CAutomation1ScriptFile.ReadScriptAxisPosition(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, Drilling.File.Script.CAutomation1ScriptFile.EN_SCRIPT_FOLLOW_AXIS, bool) |
| ReadScriptScannerY | MethodDeclaration | L782–785 | double Drilling.File.Script.CAutomation1ScriptFile.ReadScriptScannerY(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, bool) |
| Clamp | MethodDeclaration | L787–790 | double Drilling.File.Script.CAutomation1ScriptFile.Clamp(double, double, double) |
| ResolveScriptBuildDirectory | MethodDeclaration | L792–819 | string Drilling.File.Script.CAutomation1ScriptFile.ResolveScriptBuildDirectory(string, System.DateTimeOffset, string) |
| NormalizeScriptBuildName | MethodDeclaration | L821–833 | string Drilling.File.Script.CAutomation1ScriptFile.NormalizeScriptBuildName(string) |
| IsBufferedRunDirectory | MethodDeclaration | L835–839 | bool Drilling.File.Script.CAutomation1ScriptFile.IsBufferedRunDirectory(string) |
| ValidateActiveHeads | MethodDeclaration | L841–907 | void Drilling.File.Script.CAutomation1ScriptFile.ValidateActiveHeads(System.Collections.Generic.IReadOnlyList<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>) |
| SelectHeadNo | LocalFunctionStatement | L843–846 | int SelectHeadNo(Drilling.Common.Station.ST_HEAD_PROCESS_PLAN) |
| ShouldIncludeItem | LocalFunctionStatement | L848–851 | bool ShouldIncludeItem(System.Linq.IGrouping<int, Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>) |
| SelectKey | LocalFunctionStatement | L853–856 | int SelectKey(System.Linq.IGrouping<int, Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>) |
| SelectHeadNo2 | LocalFunctionStatement | L858–861 | int SelectHeadNo2(int) |
| SelectScriptFileName | LocalFunctionStatement | L882–885 | string SelectScriptFileName(Drilling.Common.Station.ST_HEAD_PROCESS_PLAN) |
| ShouldIncludeHead | LocalFunctionStatement | L887–890 | bool ShouldIncludeHead(System.Linq.IGrouping<string, Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>) |
| SelectDuplicateScriptFileName | LocalFunctionStatement | L892–895 | string SelectDuplicateScriptFileName(System.Linq.IGrouping<string, Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>) |
| SelectFileName | LocalFunctionStatement | L897–900 | string SelectFileName(string) |
| AppendStartFollowMoves | MethodDeclaration | L909–955 | void Drilling.File.Script.CAutomation1ScriptFile.AppendStartFollowMoves(System.Collections.Generic.List<string>, System.Collections.Generic.IReadOnlyDictionary<string, string>, Drilling.Common.Station.ST_HEAD_PROCESS_PLAN, string, string, string, double, bool) |
| AppendFollowTransitionMoves | MethodDeclaration | L957–1003 | void Drilling.File.Script.CAutomation1ScriptFile.AppendFollowTransitionMoves(System.Collections.Generic.List<string>, System.Collections.Generic.IReadOnlyDictionary<string, string>, Drilling.Common.Station.ST_HEAD_PROCESS_PLAN, string, string, string, bool, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT) |
| ResolveFollowAxis | MethodDeclaration | L1005–1014 | Drilling.File.Script.CAutomation1ScriptFile.EN_SCRIPT_FOLLOW_AXIS Drilling.File.Script.CAutomation1ScriptFile.ResolveFollowAxis(Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM) |
| ReadFollowAxisPosition | MethodDeclaration | L1016–1024 | double Drilling.File.Script.CAutomation1ScriptFile.ReadFollowAxisPosition(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, Drilling.File.Script.CAutomation1ScriptFile.EN_SCRIPT_FOLLOW_AXIS) |
| AppendEncoderWait | MethodDeclaration | L1026–1036 | void Drilling.File.Script.CAutomation1ScriptFile.AppendEncoderWait(System.Collections.Generic.List<string>, string, double, bool) |
| AppendHeadShotList | MethodDeclaration | L1038–1058 | void Drilling.File.Script.CAutomation1ScriptFile.AppendHeadShotList(System.Collections.Generic.List<string>, Drilling.Common.Station.ST_HEAD_PROCESS_PLAN) |
| SelectCellNo | LocalFunctionStatement | L1041–1044 | int SelectCellNo(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT) |
| SelectKey | LocalFunctionStatement | L1046–1049 | int SelectKey(System.Linq.IGrouping<int, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>) |
| FormatShotName | MethodDeclaration | L1060–1063 | string Drilling.File.Script.CAutomation1ScriptFile.FormatShotName(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT) |
| FormatRowName | MethodDeclaration | L1065–1076 | string Drilling.File.Script.CAutomation1ScriptFile.FormatRowName(int) |
| AppendDefaultSetting | MethodDeclaration | L1078–1093 | void Drilling.File.Script.CAutomation1ScriptFile.AppendDefaultSetting(System.Collections.Generic.List<string>, System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| AppendScriptEnd | MethodDeclaration | L1095–1103 | void Drilling.File.Script.CAutomation1ScriptFile.AppendScriptEnd(System.Collections.Generic.List<string>, System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| CalculateLaserPeriod | MethodDeclaration | L1105–1108 | double Drilling.File.Script.CAutomation1ScriptFile.CalculateLaserPeriod(double) |
| CalculateShotDelaySeconds | MethodDeclaration | L1110–1119 | double Drilling.File.Script.CAutomation1ScriptFile.CalculateShotDelaySeconds(int, double) |
| AppendSingleAxisMoveDelay | MethodDeclaration | L1121–1129 | void Drilling.File.Script.CAutomation1ScriptFile.AppendSingleAxisMoveDelay(System.Collections.Generic.List<string>, string, double) |
| ResolveCoordinatedRampRate | MethodDeclaration | L1131–1144 | double Drilling.File.Script.CAutomation1ScriptFile.ResolveCoordinatedRampRate(double, double) |
| ToAutomationSpeed | MethodDeclaration | L1146–1149 | double Drilling.File.Script.CAutomation1ScriptFile.ToAutomationSpeed(double) |
| ReadDelaySeconds | MethodDeclaration | L1151–1169 | double Drilling.File.Script.CAutomation1ScriptFile.ReadDelaySeconds(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) |
| ShouldIncludeItem | LocalFunctionStatement | L1153–1156 | bool ShouldIncludeItem(string) |
| CreateHeadKeys | MethodDeclaration | L1171–1179 | System.Collections.Generic.IReadOnlyList<string> Drilling.File.Script.CAutomation1ScriptFile.CreateHeadKeys(int, params string[]) |
| SelectItem | LocalFunctionStatement | L1173–1176 | string SelectItem(string) |
| CreateEncoderScaleKeys | MethodDeclaration | L1181–1186 | System.Collections.Generic.IReadOnlyList<string> Drilling.File.Script.CAutomation1ScriptFile.CreateEncoderScaleKeys(int) |
| CreateEncoderFeedbackFlipKeys | MethodDeclaration | L1188–1193 | System.Collections.Generic.IReadOnlyList<string> Drilling.File.Script.CAutomation1ScriptFile.CreateEncoderFeedbackFlipKeys(int) |
| ResolveParameterName | MethodDeclaration | L1195–1206 | string Drilling.File.Script.CAutomation1ScriptFile.ResolveParameterName(System.Collections.Generic.IReadOnlyDictionary<string, string>, System.Collections.Generic.IEnumerable<string>, string) |
| ReadText | MethodDeclaration | L1208–1224 | string Drilling.File.Script.CAutomation1ScriptFile.ReadText(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, System.Collections.Generic.IEnumerable<string>) |
| ShouldIncludeItem | LocalFunctionStatement | L1210–1213 | bool ShouldIncludeItem(string) |
| ReadDouble | MethodDeclaration | L1226–1229 | double Drilling.File.Script.CAutomation1ScriptFile.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) |
| ReadDouble | MethodDeclaration | L1231–1247 | double Drilling.File.Script.CAutomation1ScriptFile.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, System.Collections.Generic.IEnumerable<string>) |
| ShouldIncludeItem | LocalFunctionStatement | L1233–1236 | bool ShouldIncludeItem(string) |
| ReadOnOff | MethodDeclaration | L1249–1265 | bool Drilling.File.Script.CAutomation1ScriptFile.ReadOnOff(System.Collections.Generic.IReadOnlyDictionary<string, string>, bool, System.Collections.Generic.IEnumerable<string>) |
| ParseOnOff | MethodDeclaration | L1267–1286 | bool Drilling.File.Script.CAutomation1ScriptFile.ParseOnOff(string?, bool, string) |
| ReadInt | MethodDeclaration | L1288–1291 | int Drilling.File.Script.CAutomation1ScriptFile.ReadInt(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, params string[]) |
| ReadInt | MethodDeclaration | L1293–1309 | int Drilling.File.Script.CAutomation1ScriptFile.ReadInt(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, System.Collections.Generic.IEnumerable<string>) |
| ShouldIncludeItem | LocalFunctionStatement | L1295–1298 | bool ShouldIncludeItem(string) |
| ReadBool | MethodDeclaration | L1311–1314 | bool Drilling.File.Script.CAutomation1ScriptFile.ReadBool(System.Collections.Generic.IReadOnlyDictionary<string, string>, bool, params string[]) |
| ReadBool | MethodDeclaration | L1316–1352 | bool Drilling.File.Script.CAutomation1ScriptFile.ReadBool(System.Collections.Generic.IReadOnlyDictionary<string, string>, bool, System.Collections.Generic.IEnumerable<string>) |
| ShouldIncludeItem | LocalFunctionStatement | L1318–1321 | bool ShouldIncludeItem(string) |
| Format | MethodDeclaration | L1354–1357 | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) |
| CreateCsvLine | MethodDeclaration | L1359–1373 | string Drilling.File.Script.CAutomation1ScriptFile.CreateCsvLine(params string?[]) |
| AppendCsvField | MethodDeclaration | L1375–1397 | void Drilling.File.Script.CAutomation1ScriptFile.AppendCsvField(System.Text.StringBuilder, string?) |
| IsReservedBuildFileName | MethodDeclaration | L1399–1403 | bool Drilling.File.Script.CAutomation1ScriptFile.IsReservedBuildFileName(string) |
| ValidateEncoderScale | MethodDeclaration | L1405–1419 | void Drilling.File.Script.CAutomation1ScriptFile.ValidateEncoderScale(string, double) |
| ValidateAeroScriptAxisName | MethodDeclaration | L1421–1440 | string Drilling.File.Script.CAutomation1ScriptFile.ValidateAeroScriptAxisName(string, string) |
| MatchesItem | LocalFunctionStatement | L1429–1432 | bool MatchesItem(char) |
| NormalizeFileName | MethodDeclaration | L1442–1451 | string Drilling.File.Script.CAutomation1ScriptFile.NormalizeFileName(string?) |
| _scriptDirectory | FieldDeclaration | L1455–1455 | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script._scriptDirectory |
| _lines | FieldDeclaration | L1456–1456 | System.Collections.Generic.List<string> Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script._lines |
| _xAxis | FieldDeclaration | L1457–1457 | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script._xAxis |
| _yAxis | FieldDeclaration | L1458–1458 | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script._yAxis |
| _laserAxis | FieldDeclaration | L1459–1459 | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script._laserAxis |
| _stageXAxis | FieldDeclaration | L1460–1460 | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script._stageXAxis |
| _stageYAxis | FieldDeclaration | L1461–1461 | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script._stageYAxis |
| _deviceNo | FieldDeclaration | L1462–1462 | int Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script._deviceNo |
| _pointCount | FieldDeclaration | L1463–1463 | int Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script._pointCount |
| _currentX | FieldDeclaration | L1464–1464 | double Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script._currentX |
| _currentY | FieldDeclaration | L1465–1465 | double Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script._currentY |
| _laserOutputPeriod | FieldDeclaration | L1466–1466 | double Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script._laserOutputPeriod |
| _jumpSpeedMeterPerSec | FieldDeclaration | L1467–1467 | double Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script._jumpSpeedMeterPerSec |
| _markSpeedMeterPerSec | FieldDeclaration | L1468–1468 | double Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script._markSpeedMeterPerSec |
| _tactTime | FieldDeclaration | L1469–1469 | double Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script._tactTime |
| _nMarkDriveLaserControl | FieldDeclaration | L1470–1470 | bool Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script._nMarkDriveLaserControl |
| _scanPlannerStageEncoderMode | FieldDeclaration | L1471–1471 | bool Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script._scanPlannerStageEncoderMode |
| _createdAt | FieldDeclaration | L1472–1472 | System.DateTimeOffset Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script._createdAt |
| .ctor | ConstructorDeclaration | L1473–1477 | Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.CAutomation1Script(string, string) |
| FileName | PropertyDeclaration | L1479–1479 | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.FileName |
| get_FileName | GetAccessorDeclaration | L1479–1479 | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.FileName.get |
| FilePath | PropertyDeclaration | L1481–1487 | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.FilePath |
| get_FilePath | GetAccessorDeclaration | L1483–1486 | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.FilePath.get |
| Lines | PropertyDeclaration | L1489–1495 | System.Collections.Generic.IReadOnlyList<string> Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.Lines |
| get_Lines | GetAccessorDeclaration | L1491–1494 | System.Collections.Generic.IReadOnlyList<string> Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.Lines.get |
| Clear | MethodDeclaration | L1497–1516 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.Clear() |
| AddLine | MethodDeclaration | L1518–1524 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.AddLine(string) |
| Start | MethodDeclaration | L1526–1536 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.Start(string) |
| SetDeviceNo | MethodDeclaration | L1538–1541 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetDeviceNo(int) |
| SetNMarkDriveLaserControl | MethodDeclaration | L1543–1546 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetNMarkDriveLaserControl(bool) |
| SetScanPlannerStageEncoderMode | MethodDeclaration | L1548–1551 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetScanPlannerStageEncoderMode(bool) |
| DefaultSetting | MethodDeclaration | L1553–1578 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.DefaultSetting(double, int, int, bool) |
| DefaultFigureScanSetting | MethodDeclaration | L1580–1603 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.DefaultFigureScanSetting(int, int, bool) |
| SetAxis | MethodDeclaration | L1605–1610 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetAxis(string, string, string?) |
| SetStageAxis | MethodDeclaration | L1612–1616 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetStageAxis(string, string) |
| SetFrequency | MethodDeclaration | L1618–1625 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetFrequency(double) |
| SetLaserPower | MethodDeclaration | L1627–1641 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetLaserPower(double, double, bool) |
| SetLaserPowerNoDelay | MethodDeclaration | L1643–1652 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetLaserPowerNoDelay(double, double) |
| SetPulseOnTimeLaserPower | MethodDeclaration | L1654–1670 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetPulseOnTimeLaserPower(double, double, double) |
| SetLaserMode | MethodDeclaration | L1672–1678 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetLaserMode(int) |
| SetLaserDelay | MethodDeclaration | L1680–1685 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetLaserDelay(double, double) |
| SetJumpSpeed | MethodDeclaration | L1687–1692 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetJumpSpeed(double) |
| SetJumpSpeedRate | MethodDeclaration | L1694–1704 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetJumpSpeedRate(double, double) |
| SetMarkSpeed | MethodDeclaration | L1706–1710 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetMarkSpeed(double) |
| SetStageSpeed | MethodDeclaration | L1712–1723 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetStageSpeed(double, double) |
| SetScannerAcc | MethodDeclaration | L1725–1737 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetScannerAcc(double) |
| SetMarkAcc | MethodDeclaration | L1739–1748 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetMarkAcc(double) |
| SetIFOV | MethodDeclaration | L1750–1753 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetIFOV(bool) |
| SetIFOVEmulatedQuadratureDivider | MethodDeclaration | L1755–1778 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetIFOVEmulatedQuadratureDivider() |
| SetIFOVIO | MethodDeclaration | L1780–1810 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetIFOVIO(bool) |
| SetIFOVScaleXY | MethodDeclaration | L1812–1823 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetIFOVScaleXY() |
| SetIFOVTime | MethodDeclaration | L1825–1828 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetIFOVTime(long) |
| SetIFOVSize | MethodDeclaration | L1830–1833 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetIFOVSize(double) |
| SetIFOVTrackingSpeed | MethodDeclaration | L1835–1838 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetIFOVTrackingSpeed(long) |
| SetIFOVTrackingAccel | MethodDeclaration | L1840–1843 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetIFOVTrackingAccel(long) |
| SetIFOVPair | MethodDeclaration | L1845–1850 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetIFOVPair(string, string, bool, bool) |
| SetIFOVSyncAxis | MethodDeclaration | L1852–1855 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetIFOVSyncAxis() |
| SetMoveBlending | MethodDeclaration | L1857–1860 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetMoveBlending(bool) |
| SetAbsoluteMode | MethodDeclaration | L1862–1865 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetAbsoluteMode() |
| SetIncrementalMode | MethodDeclaration | L1867–1870 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetIncrementalMode() |
| SetWaitModeAuto | MethodDeclaration | L1872–1875 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetWaitModeAuto() |
| SetMoveDelay | MethodDeclaration | L1877–1894 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetMoveDelay(double, bool, bool) |
| SetExecuteLineCount | MethodDeclaration | L1896–1904 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetExecuteLineCount(int) |
| SetScannerRotate | MethodDeclaration | L1906–1912 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetScannerRotate(double) |
| SetScannerRotate | MethodDeclaration | L1914–1917 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetScannerRotate(string, double) |
| SetMoveUpdateRate | MethodDeclaration | L1919–1922 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetMoveUpdateRate(int) |
| SetCoordinatedAccelLimit | MethodDeclaration | L1924–1927 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetCoordinatedAccelLimit(long, long) |
| SetTaskAccelLimit | MethodDeclaration | L1929–1933 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetTaskAccelLimit(long, long) |
| SetScanTrajectoryFIRFilterX | MethodDeclaration | L1935–1938 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetScanTrajectoryFIRFilterX(long) |
| SetScanTrajectoryFIRFilterY | MethodDeclaration | L1940–1943 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetScanTrajectoryFIRFilterY(long) |
| SetStageTrajectoryFIRFilterX | MethodDeclaration | L1945–1951 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetStageTrajectoryFIRFilterX(long) |
| SetStageTrajectoryFIRFilterY | MethodDeclaration | L1953–1959 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetStageTrajectoryFIRFilterY(long) |
| SetProjection | MethodDeclaration | L1961–1964 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetProjection(string, double, double, double) |
| SetProjectionOff | MethodDeclaration | L1966–1969 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetProjectionOff(string) |
| SetGearing | MethodDeclaration | L1971–1974 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetGearing(string, string) |
| SetGearingOff | MethodDeclaration | L1976–1979 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetGearingOff(string) |
| SetSoftwareLimitSetup | MethodDeclaration | L1981–1990 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetSoftwareLimitSetup(bool) |
| SetAerotechEncoderReset | MethodDeclaration | L1992–2005 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetAerotechEncoderReset(string, string) |
| SetScanPlannerStageEncoder | MethodDeclaration | L2007–2014 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetScanPlannerStageEncoder(string) |
| SetEmulatedQuadratureDividerX | MethodDeclaration | L2016–2019 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetEmulatedQuadratureDividerX(int) |
| SetEmulatedQuadratureDividerY | MethodDeclaration | L2021–2024 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetEmulatedQuadratureDividerY(int) |
| SetStageEmulatedQuadratureDivider | MethodDeclaration | L2026–2037 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetStageEmulatedQuadratureDivider(int, int) |
| SetPSO | MethodDeclaration | L2039–2116 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetPSO(double, double, double, double, Drilling.Common.Station.EN_AEROTECH_MODE, Drilling.Common.Station.EN_AEROTECH_PSO_MODE, double, double, int, double, bool) |
| SetPSODistance | MethodDeclaration | L2118–2121 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetPSODistance(double) |
| SetPSOOnOff | MethodDeclaration | L2123–2126 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetPSOOnOff(bool) |
| SetPSOChangePower | MethodDeclaration | L2128–2131 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetPSOChangePower(double, double) |
| SetPSOFire | MethodDeclaration | L2133–2136 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetPSOFire(double, double, int, double, Drilling.Common.Station.EN_AEROTECH_MODE) |
| SetPSOLaserWindowMask | MethodDeclaration | L2138–2141 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetPSOLaserWindowMask(bool, double, double) |
| DeclareEncoderVariable | MethodDeclaration | L2143–2145 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.DeclareEncoderVariable(string, bool) |
| InitDeclareVariable | MethodDeclaration | L2147–2154 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.InitDeclareVariable() |
| InitDeclareVariableIFOV | MethodDeclaration | L2156–2159 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.InitDeclareVariableIFOV() |
| SetWaitForEncoder | MethodDeclaration | L2161–2167 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetWaitForEncoder(string, double, bool) |
| SetWaitForEncoder | MethodDeclaration | L2169–2194 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetWaitForEncoder(string, bool, double, double, double) |
| SetWaitForEncoder2Axis | MethodDeclaration | L2196–2210 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetWaitForEncoder2Axis(string, string, bool, double, double, double, double) |
| SetWaitForStartAxis2 | MethodDeclaration | L2212–2235 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetWaitForStartAxis2(string, string, bool, double, double, double, double) |
| SetEncoderScaleFactor | MethodDeclaration | L2237–2247 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetEncoderScaleFactor(string, string, int) |
| SetEncoderScaleFactor | MethodDeclaration | L2249–2256 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetEncoderScaleFactor(string, string, bool) |
| SetEncoderScaleFactor | MethodDeclaration | L2258–2269 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetEncoderScaleFactor(string, string, double, double, bool) |
| SetEncoderScaleFactorByPrimaryDivider | MethodDeclaration | L2271–2283 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetEncoderScaleFactorByPrimaryDivider(string, string, bool) |
| InitEncoderCount | MethodDeclaration | L2285–2289 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.InitEncoderCount(string) |
| EncoderNotFeedback | MethodDeclaration | L2291–2295 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.EncoderNotFeedback(string) |
| ReleaseEncoderScaleFactor | MethodDeclaration | L2297–2301 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.ReleaseEncoderScaleFactor(string) |
| LaserAuto | MethodDeclaration | L2303–2306 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.LaserAuto() |
| LaserOn | MethodDeclaration | L2308–2311 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.LaserOn() |
| LaserOff | MethodDeclaration | L2313–2316 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.LaserOff() |
| PsoLaserControl | MethodDeclaration | L2318–2321 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.PsoLaserControl(bool, bool) |
| LaserFire | MethodDeclaration | L2323–2326 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.LaserFire(bool) |
| Jump | MethodDeclaration | L2328–2340 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.Jump(double, double) |
| Mark | MethodDeclaration | L2342–2354 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.Mark(double, double) |
| GCodeMove | MethodDeclaration | L2356–2361 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.GCodeMove(double, double) |
| JumpRel | MethodDeclaration | L2363–2366 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.JumpRel(double, double) |
| MarkRel | MethodDeclaration | L2368–2371 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.MarkRel(double, double) |
| Arc | MethodDeclaration | L2373–2382 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.Arc(double, double, double, double, double, double, double) |
| JumpLinear | MethodDeclaration | L2384–2393 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.JumpLinear(double, double) |
| WaitMoveDone | MethodDeclaration | L2395–2398 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.WaitMoveDone() |
| Dwell | MethodDeclaration | L2400–2408 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.Dwell(double) |
| EnableAxisPair | MethodDeclaration | L2410–2413 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.EnableAxisPair() |
| DisableAxisPair | MethodDeclaration | L2415–2418 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.DisableAxisPair() |
| FaultAckAxisPair | MethodDeclaration | L2420–2423 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.FaultAckAxisPair() |
| HomeAxisPair | MethodDeclaration | L2425–2428 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.HomeAxisPair() |
| OffsetClearAxisPair | MethodDeclaration | L2430–2433 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.OffsetClearAxisPair() |
| OffsetSetAxisPair | MethodDeclaration | L2435–2438 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.OffsetSetAxisPair(double, double) |
| SetSignalLogTrigger | MethodDeclaration | L2440–2443 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetSignalLogTrigger(bool) |
| ProgramStart | MethodDeclaration | L2445–2448 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.ProgramStart() |
| ProgramEnd | MethodDeclaration | L2450–2453 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.ProgramEnd() |
| BufferedEnd | MethodDeclaration | L2455–2458 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.BufferedEnd() |
| WaitInpos | MethodDeclaration | L2460–2463 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.WaitInpos() |
| SetHomePos | MethodDeclaration | L2465–2468 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetHomePos() |
| SetGalvoPosZero | MethodDeclaration | L2470–2475 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetGalvoPosZero() |
| End | MethodDeclaration | L2477–2488 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.End(bool) |
| Save | MethodDeclaration | L2490–2501 | Drilling.Common.Station.ST_SCRIPT_BUILD_RESULT Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.Save(System.Threading.CancellationToken) |
| AddMoveTactTime | MethodDeclaration | L2503–2512 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.AddMoveTactTime(double, double, double) |
| NormalizeAxis | MethodDeclaration | L2514–2517 | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.NormalizeAxis(string?, string) |
| IsUsableAxis | MethodDeclaration | L2519–2522 | bool Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.IsUsableAxis(string?) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `DefaultScriptFileName` · L12–12

[Drilling.File/Script/CAutomation1ScriptFile.cs:12–12](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L12-L12)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Script.CAutomation1ScriptFile.DefaultScriptFileName |
| 접근/수식자 | Public / public, const |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 12 | variable-initializer | 변수의 초기값을 지정합니다: DefaultScriptFileName = "PROCESS.ascript" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `ProcessCoordinateListFileName` · L13–13

[Drilling.File/Script/CAutomation1ScriptFile.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L13-L13)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Script.CAutomation1ScriptFile.ProcessCoordinateListFileName |
| 접근/수식자 | Public / public, const |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 13 | variable-initializer | 변수의 초기값을 지정합니다: ProcessCoordinateListFileName = "PROCESS.txt" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `ProcessShotCoordinateCsvFileName` · L14–14

[Drilling.File/Script/CAutomation1ScriptFile.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L14-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Script.CAutomation1ScriptFile.ProcessShotCoordinateCsvFileName |
| 접근/수식자 | Public / public, const |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 14 | variable-initializer | 변수의 초기값을 지정합니다: ProcessShotCoordinateCsvFileName = "PROCESS_COORDINATES.csv" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `StandardDirectoryName` · L15–15

[Drilling.File/Script/CAutomation1ScriptFile.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Script.CAutomation1ScriptFile.StandardDirectoryName |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: StandardDirectoryName = "Standard" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `BufferedRunDirectoryName` · L16–16

[Drilling.File/Script/CAutomation1ScriptFile.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Script.CAutomation1ScriptFile.BufferedRunDirectoryName |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: BufferedRunDirectoryName = "BufferedRun" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `SuppressedShotLines` · L17–17

[Drilling.File/Script/CAutomation1ScriptFile.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Script.CAutomation1ScriptFile.SuppressedShotLines |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 17 | variable-initializer | 변수의 초기값을 지정합니다: SuppressedShotLines = "SuppressedMofShotLines=" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `SimulatorHeader` · L18–18

[Drilling.File/Script/CAutomation1ScriptFile.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L18-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Script.CAutomation1ScriptFile.SimulatorHeader |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 18 | variable-initializer | 변수의 초기값을 지정합니다: SimulatorHeader = "// Automation1 simulator mode: scanner motion only" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Automation1SimulatorUseKey` · L19–19

[Drilling.File/Script/CAutomation1ScriptFile.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Script.CAutomation1ScriptFile.Automation1SimulatorUseKey |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 19 | variable-initializer | 변수의 초기값을 지정합니다: Automation1SimulatorUseKey = "AUTOMATION1_SIMULATOR_USE" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Automation1SimulatorWaitMilliseconds` · L20–20

[Drilling.File/Script/CAutomation1ScriptFile.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L20-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.File.Script.CAutomation1ScriptFile.Automation1SimulatorWaitMilliseconds |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 20 | variable-initializer | 변수의 초기값을 지정합니다: Automation1SimulatorWaitMilliseconds = 5 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `MinimumEncoderScaleMagnitude` · L21–21

[Drilling.File/Script/CAutomation1ScriptFile.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L21-L21)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.File.Script.CAutomation1ScriptFile.MinimumEncoderScaleMagnitude |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 21 | variable-initializer | 변수의 초기값을 지정합니다: MinimumEncoderScaleMagnitude = 0.000001 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `MofSetupDelayMsec` · L22–22

[Drilling.File/Script/CAutomation1ScriptFile.cs:22–22](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L22-L22)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.File.Script.CAutomation1ScriptFile.MofSetupDelayMsec |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 22 | variable-initializer | 변수의 초기값을 지정합니다: MofSetupDelayMsec = 0.5 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `X` · L25–25

[Drilling.File/Script/CAutomation1ScriptFile.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L25-L25)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.File.Script.CAutomation1ScriptFile.EN_SCRIPT_FOLLOW_AXIS.X |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.File.Script.CAutomation1ScriptFile.EN_SCRIPT_FOLLOW_AXIS |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:1130:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Y` · L26–26

[Drilling.File/Script/CAutomation1ScriptFile.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L26-L26)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.File.Script.CAutomation1ScriptFile.EN_SCRIPT_FOLLOW_AXIS.Y |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.File.Script.CAutomation1ScriptFile.EN_SCRIPT_FOLLOW_AXIS |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:1130:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_scriptDirectory` · L29–29

[Drilling.File/Script/CAutomation1ScriptFile.cs:29–29](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L29-L29)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Script.CAutomation1ScriptFile._scriptDirectory |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L30–34

[Drilling.File/Script/CAutomation1ScriptFile.cs:30–34](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L30-L34)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.File.Script.CAutomation1ScriptFile.CAutomation1ScriptFile(string?) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| scriptDirectory | string? | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CAppStartup.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CAppStartup.cs#L26-L26) | new CAutomation1ScriptFile | False |
| [Drilling.UI/CRootView.cs:2701–2701](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CRootView.cs#L2701-L2701) | new Drilling.File.Script.CAutomation1ScriptFile | False |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:59–59](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L59-L59) | new CAutomation1ScriptFile | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 32 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 32 | Path.Combine | resolved | string System.IO.Path.Combine(string, string, string) |
| 33 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(scriptDirectory) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(AppContext.BaseDirectory, "Data", "Script") |
| 32 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(scriptDirectory) ? Path.Combine(AppContext.BaseDirectory, "Data", "Script") : scriptDirectory |
| 32 | local-declaration | 지역 변수를 선언합니다: var resolvedDirectory = string.IsNullOrWhiteSpace(scriptDirectory) ? Path.Combine(AppContext.BaseDirectory, "Data", "Script") : scriptDirectory; |
| 32 | variable-initializer | 변수의 초기값을 지정합니다: resolvedDirectory = string.IsNullOrWhiteSpace(scriptDirectory) ? Path.Combine(AppContext.BaseDirectory, "Data", "Script") : scriptDirectory |
| 33 | assignment | 값을 대상에 대입합니다: _scriptDirectory = Path.GetFullPath(resolvedDirectory) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(resolvedDirectory) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ScriptFileName` · L36–42

[Drilling.File/Script/CAutomation1ScriptFile.cs:36–42](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L36-L42)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Script.CAutomation1ScriptFile.ScriptFileName |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ScriptFileName` · L38–41

[Drilling.File/Script/CAutomation1ScriptFile.cs:38–41](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L38-L41)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Script.CAutomation1ScriptFile.ScriptFileName.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 40 | return | 호출자에게 값 또는 제어를 반환합니다: return DefaultScriptFileName; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Create` · L44–47

[Drilling.File/Script/CAutomation1ScriptFile.cs:44–47](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L44-L47)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Station.CAutomation1ScriptBase Drilling.File.Script.CAutomation1ScriptFile.Create(string?) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | Drilling.Common.Station.CAutomation1ScriptBase |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| fileName | string? | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 46 | new CAutomation1Script | resolved | Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.CAutomation1Script(string, string) · Drilling.File/Script/CAutomation1ScriptFile.cs:1473 |
| 46 | NormalizeFileName | resolved | string Drilling.File.Script.CAutomation1ScriptFile.NormalizeFileName(string?) · Drilling.File/Script/CAutomation1ScriptFile.cs:1442 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CAutomation1Script(_scriptDirectory, NormalizeFileName(fileName)) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeFileName(fileName) |
| 46 | return | 호출자에게 값 또는 제어를 반환합니다: return new CAutomation1Script(_scriptDirectory, NormalizeFileName(fileName)); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Build` · L49–52

[Drilling.File/Script/CAutomation1ScriptFile.cs:49–52](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L49-L52)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Station.ST_SCRIPT_BUILD_RESULT Drilling.File.Script.CAutomation1ScriptFile.Build(Drilling.Common.Station.ST_PROCESS_MODEL, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | Drilling.Common.Station.ST_SCRIPT_BUILD_RESULT |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| processModel | Drilling.Common.Station.ST_PROCESS_MODEL | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 51 | Build | resolved · 동적 구현 선택 가능 | Drilling.Common.Station.ST_SCRIPT_BUILD_RESULT Drilling.File.Script.CAutomation1ScriptFile.Build(Drilling.Common.Station.ST_PROCESS_MODEL, string, System.Threading.CancellationToken) · Drilling.File/Script/CAutomation1ScriptFile.cs:54 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Build(processModel, StandardDirectoryName, cancellationToken) |
| 51 | return | 호출자에게 값 또는 제어를 반환합니다: return Build(processModel, StandardDirectoryName, cancellationToken); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Build` · L54–115

[Drilling.File/Script/CAutomation1ScriptFile.cs:54–115](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L54-L115)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Station.ST_SCRIPT_BUILD_RESULT Drilling.File.Script.CAutomation1ScriptFile.Build(Drilling.Common.Station.ST_PROCESS_MODEL, string, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | Drilling.Common.Station.ST_SCRIPT_BUILD_RESULT |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| processModel | Drilling.Common.Station.ST_PROCESS_MODEL | None | False /  |
| subDirectoryName | string | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:51–51](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L51-L51) | Build | True |
| [tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/BackendReadHarness/ReplacementWorkflowCsvCases.cs#L62-L62) | writer.Build | True |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 57 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 59 | CMofReadiness.CreateRunId | resolved | long Drilling.Common.Automation.CMofReadiness.CreateRunId() · Drilling.Common/Automation/CAutomationManager.cs:1827 |
| 60 | CRecipeShotMaskingPlan.Build | resolved | Drilling.Common.Recipe.CRecipeShotMaskingPlan Drilling.Common.Recipe.CRecipeShotMaskingPlan.Build(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:879 |
| 79 | processModel.HeadPlans.Where(ShouldIncludeItem).Select(SelectItem).Where(ShouldIncludeHead).ToArray | resolved | Drilling.Common.Station.ST_HEAD_PROCESS_PLAN[] System.Collections.Generic.IEnumerable<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>.ToArray<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>() |
| 79 | processModel.HeadPlans.Where(ShouldIncludeItem).Select(SelectItem).Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN> System.Collections.Generic.IEnumerable<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>.Where<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>(System.Func<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN, bool>) |
| 79 | processModel.HeadPlans.Where(ShouldIncludeItem).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN> System.Collections.Generic.IEnumerable<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>.Select<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN, Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>(System.Func<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN, Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>) |
| 79 | processModel.HeadPlans.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN> System.Collections.Generic.IEnumerable<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>.Where<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>(System.Func<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN, bool>) |
| 80 | ValidateActiveHeads | resolved | void Drilling.File.Script.CAutomation1ScriptFile.ValidateActiveHeads(System.Collections.Generic.IReadOnlyList<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>) · Drilling.File/Script/CAutomation1ScriptFile.cs:841 |
| 81 | ResolveScriptBuildDirectory | resolved | string Drilling.File.Script.CAutomation1ScriptFile.ResolveScriptBuildDirectory(string, System.DateTimeOffset, string) · Drilling.File/Script/CAutomation1ScriptFile.cs:792 |
| 82 | IsBufferedRunDirectory | resolved | bool Drilling.File.Script.CAutomation1ScriptFile.IsBufferedRunDirectory(string) · Drilling.File/Script/CAutomation1ScriptFile.cs:835 |
| 83 | IsMofLaserEnabled | resolved | bool Drilling.File.Script.CAutomation1ScriptFile.IsMofLaserEnabled(Drilling.Common.Station.ST_PROCESS_MODEL) · Drilling.File/Script/CAutomation1ScriptFile.cs:450 |
| 84 | new Dictionary<int, List<int>> | resolved | System.Collections.Generic.Dictionary<int, System.Collections.Generic.List<int>>.Dictionary() |
| 85 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 86 | new List<ST_HEAD_SCRIPT_RESULT> | resolved | System.Collections.Generic.List<Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT>.List() |
| 88 | BuildShotCoordinateCsvLines | resolved | System.Collections.Generic.IReadOnlyList<string> Drilling.File.Script.CAutomation1ScriptFile.BuildShotCoordinateCsvLines(Drilling.Common.Station.ST_PROCESS_MODEL, System.DateTimeOffset, System.Collections.Generic.IReadOnlyList<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>) · Drilling.File/Script/CAutomation1ScriptFile.cs:233 |
| 89 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 90 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 91 | System.IO.File.WriteAllLines | resolved | void System.IO.File.WriteAllLines(string, System.Collections.Generic.IEnumerable<string>, System.Text.Encoding) |
| 96 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 97 | BuildHeadLines | resolved | System.Collections.Generic.IReadOnlyList<string> Drilling.File.Script.CAutomation1ScriptFile.BuildHeadLines(Drilling.Common.Station.ST_PROCESS_MODEL, Drilling.Common.Station.ST_HEAD_PROCESS_PLAN, System.DateTimeOffset, bool, long, bool, out System.Collections.Generic.List<int>) · Drilling.File/Script/CAutomation1ScriptFile.cs:455 |
| 98 | suppressedByHead.Add | resolved | void System.Collections.Generic.Dictionary<int, System.Collections.Generic.List<int>>.Add(int, System.Collections.Generic.List<int>) |
| 99 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 100 | System.IO.File.WriteAllLines | resolved | void System.IO.File.WriteAllLines(string, System.Collections.Generic.IEnumerable<string>, System.Text.Encoding) |
| 101 | headScripts.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT>.Add(Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT) |
| 101 | new ST_HEAD_SCRIPT_RESULT | resolved | Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT.ST_HEAD_SCRIPT_RESULT(int, int, int, string, string, int, int, System.DateTimeOffset) · Drilling.Common/Station/CStationManager.cs:344 |
| 104 | BuildCoordinateListLines | resolved | System.Collections.Generic.IReadOnlyList<string> Drilling.File.Script.CAutomation1ScriptFile.BuildCoordinateListLines(Drilling.Common.Station.ST_PROCESS_MODEL, System.DateTimeOffset, System.Collections.Generic.IReadOnlyList<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>, System.Collections.Generic.IReadOnlyList<Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT>, System.Collections.Generic.IReadOnlyDictionary<int, System.Collections.Generic.List<int>>) · Drilling.File/Script/CAutomation1ScriptFile.cs:412 |
| 105 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 106 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 107 | System.IO.File.WriteAllLines | resolved | void System.IO.File.WriteAllLines(string, System.Collections.Generic.IEnumerable<string>, System.Text.Encoding) |
| 113 | new ST_SCRIPT_BUILD_RESULT | resolved | Drilling.Common.Station.ST_SCRIPT_BUILD_RESULT.ST_SCRIPT_BUILD_RESULT(string, string, int, System.DateTimeOffset, System.Collections.Generic.IReadOnlyList<Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT>) · Drilling.Common/Station/CStationManager.cs:339 |
| 113 | headScripts.Sum | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT>.Sum<Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT>(System.Func<Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT, int>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 58 | local-declaration | 지역 변수를 선언합니다: var createdAt = DateTimeOffset.Now; |
| 58 | variable-initializer | 변수의 초기값을 지정합니다: createdAt = DateTimeOffset.Now |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CMofReadiness.CreateRunId() |
| 59 | local-declaration | 지역 변수를 선언합니다: var readyRunId = CMofReadiness.CreateRunId(); |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: readyRunId = CMofReadiness.CreateRunId() |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeShotMaskingPlan.Build(processModel.Parameters) |
| 60 | local-declaration | 지역 변수를 선언합니다: var shotMaskingPlan = CRecipeShotMaskingPlan.Build(processModel.Parameters); |
| 60 | variable-initializer | 변수의 초기값을 지정합니다: shotMaskingPlan = CRecipeShotMaskingPlan.Build(processModel.Parameters) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: processModel.HeadPlans.Where(ShouldIncludeItem).Select(SelectItem).Where(ShouldIncludeHead).ToArray() |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: processModel.HeadPlans.Where(ShouldIncludeItem).Select(SelectItem).Where(ShouldIncludeHead) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: processModel.HeadPlans.Where(ShouldIncludeItem).Select(SelectItem) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: processModel.HeadPlans.Where(ShouldIncludeItem) |
| 79 | local-declaration | 지역 변수를 선언합니다: var activeHeads = processModel.HeadPlans.Where(ShouldIncludeItem).Select(SelectItem).Where(ShouldIncludeHead).ToArray(); |
| 79 | variable-initializer | 변수의 초기값을 지정합니다: activeHeads = processModel.HeadPlans.Where(ShouldIncludeItem).Select(SelectItem).Where(ShouldIncludeHead).ToArray() |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateActiveHeads(activeHeads) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResolveScriptBuildDirectory(subDirectoryName, createdAt, processModel.GlassId) |
| 81 | local-declaration | 지역 변수를 선언합니다: var targetDirectory = ResolveScriptBuildDirectory(subDirectoryName, createdAt, processModel.GlassId); |
| 81 | variable-initializer | 변수의 초기값을 지정합니다: targetDirectory = ResolveScriptBuildDirectory(subDirectoryName, createdAt, processModel.GlassId) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsBufferedRunDirectory(subDirectoryName) |
| 82 | local-declaration | 지역 변수를 선언합니다: var isBufferedRun = IsBufferedRunDirectory(subDirectoryName); |
| 82 | variable-initializer | 변수의 초기값을 지정합니다: isBufferedRun = IsBufferedRunDirectory(subDirectoryName) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsMofLaserEnabled(processModel) |
| 83 | local-declaration | 지역 변수를 선언합니다: var laserEnabled = IsMofLaserEnabled(processModel); |
| 83 | variable-initializer | 변수의 초기값을 지정합니다: laserEnabled = IsMofLaserEnabled(processModel) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int, List<int>>() |
| 84 | local-declaration | 지역 변수를 선언합니다: var suppressedByHead = new Dictionary<int, List<int>>(); |
| 84 | variable-initializer | 변수의 초기값을 지정합니다: suppressedByHead = new Dictionary<int, List<int>>() |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(targetDirectory) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<ST_HEAD_SCRIPT_RESULT>() |
| 86 | local-declaration | 지역 변수를 선언합니다: var headScripts = new List<ST_HEAD_SCRIPT_RESULT>(); |
| 86 | variable-initializer | 변수의 초기값을 지정합니다: headScripts = new List<ST_HEAD_SCRIPT_RESULT>() |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildShotCoordinateCsvLines(processModel, createdAt, activeHeads) |
| 88 | local-declaration | 지역 변수를 선언합니다: var shotCoordinateCsvLines = BuildShotCoordinateCsvLines(processModel, createdAt, activeHeads); |
| 88 | variable-initializer | 변수의 초기값을 지정합니다: shotCoordinateCsvLines = BuildShotCoordinateCsvLines(processModel, createdAt, activeHeads) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(targetDirectory, ProcessShotCoordinateCsvFileName) |
| 89 | local-declaration | 지역 변수를 선언합니다: var shotCoordinateCsvPath = Path.Combine(targetDirectory, ProcessShotCoordinateCsvFileName); |
| 89 | variable-initializer | 변수의 초기값을 지정합니다: shotCoordinateCsvPath = Path.Combine(targetDirectory, ProcessShotCoordinateCsvFileName) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllLines(shotCoordinateCsvPath, shotCoordinateCsvLines, Encoding.UTF8) |
| 94 | foreach | 컬렉션 요소를 순회합니다: foreach (var head in activeHeads) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildHeadLines(processModel, head, createdAt, isBufferedRun, readyRunId, laserEnabled, out var suppressed) |
| 97 | local-declaration | 지역 변수를 선언합니다: var headLines = BuildHeadLines(processModel, head, createdAt, isBufferedRun, readyRunId, laserEnabled, out var suppressed); |
| 97 | variable-initializer | 변수의 초기값을 지정합니다: headLines = BuildHeadLines(processModel, head, createdAt, isBufferedRun, readyRunId, laserEnabled, out var suppressed) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: suppressedByHead.Add(head.HeadNo, suppressed) |
| 98 | if | 조건에 따라 분기합니다: if (suppressed.Count > 0) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(targetDirectory, head.ScriptFileName) |
| 99 | local-declaration | 지역 변수를 선언합니다: var headFilePath = Path.Combine(targetDirectory, head.ScriptFileName); |
| 99 | variable-initializer | 변수의 초기값을 지정합니다: headFilePath = Path.Combine(targetDirectory, head.ScriptFileName) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllLines(headFilePath, headLines, Encoding.UTF8) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headScripts.Add(new ST_HEAD_SCRIPT_RESULT(head.HeadNo, head.AutomationNo, head.TaskNo, head.ScriptFileName, headFilePath, head.Shots.Count, headLines.Count, createdAt)) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_HEAD_SCRIPT_RESULT(head.HeadNo, head.AutomationNo, head.TaskNo, head.ScriptFileName, headFilePath, head.Shots.Count, headLines.Count, createdAt) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildCoordinateListLines(processModel, createdAt, activeHeads, headScripts, suppressedByHead) |
| 104 | local-declaration | 지역 변수를 선언합니다: var lines = BuildCoordinateListLines(processModel, createdAt, activeHeads, headScripts, suppressedByHead); |
| 104 | variable-initializer | 변수의 초기값을 지정합니다: lines = BuildCoordinateListLines(processModel, createdAt, activeHeads, headScripts, suppressedByHead) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(targetDirectory, ProcessCoordinateListFileName) |
| 105 | local-declaration | 지역 변수를 선언합니다: var filePath = Path.Combine(targetDirectory, ProcessCoordinateListFileName); |
| 105 | variable-initializer | 변수의 초기값을 지정합니다: filePath = Path.Combine(targetDirectory, ProcessCoordinateListFileName) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllLines(filePath, lines, Encoding.UTF8) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headScripts.Sum(SelectTotalShots) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_SCRIPT_BUILD_RESULT(ProcessCoordinateListFileName, filePath, headScripts.Sum(SelectTotalShots), createdAt, headScripts) { MofReadyRunId = readyRunId } |
| 113 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_SCRIPT_BUILD_RESULT(ProcessCoordinateListFileName, filePath, headScripts.Sum(SelectTotalShots), createdAt, headScripts) { MofReadyRunId = readyRunId }; |
| 114 | assignment | 값을 대상에 대입합니다: MofReadyRunId = readyRunId |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Build"]
 N0["L94 foreach"]
 M -->|포함| N0
 N1["L98 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ShouldIncludeItem` · L61–64

[Drilling.File/Script/CAutomation1ScriptFile.cs:61–64](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L61-L64)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool ShouldIncludeItem(Drilling.Common.Station.ST_HEAD_PROCESS_PLAN) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| head | Drilling.Common.Station.ST_HEAD_PROCESS_PLAN | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 63 | ReadBool | resolved | bool Drilling.File.Script.CAutomation1ScriptFile.ReadBool(System.Collections.Generic.IReadOnlyDictionary<string, string>, bool, System.Collections.Generic.IEnumerable<string>) · Drilling.File/Script/CAutomation1ScriptFile.cs:1316 |
| 63 | CreateHeadKeys | resolved | System.Collections.Generic.IReadOnlyList<string> Drilling.File.Script.CAutomation1ScriptFile.CreateHeadKeys(int, params string[]) · Drilling.File/Script/CAutomation1ScriptFile.cs:1171 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadBool(processModel.Parameters, true, CreateHeadKeys(head.HeadNo, "USE")) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateHeadKeys(head.HeadNo, "USE") |
| 63 | return | 호출자에게 값 또는 제어를 반환합니다: return ReadBool(processModel.Parameters, true, CreateHeadKeys(head.HeadNo, "USE")); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectItem` · L66–72

[Drilling.File/Script/CAutomation1ScriptFile.cs:66–72](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L66-L72)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Station.ST_HEAD_PROCESS_PLAN SelectItem(Drilling.Common.Station.ST_HEAD_PROCESS_PLAN) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | Drilling.Common.Station.ST_HEAD_PROCESS_PLAN |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| head | Drilling.Common.Station.ST_HEAD_PROCESS_PLAN | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 68 | head.Shots .Where(shot => !shotMaskingPlan.EvaluateShot(shot).IsChessSkipped) .ToArray | resolved | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>.ToArray<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>() |
| 68 | head.Shots .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>.Where<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>(System.Func<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, bool>) |
| 69 | shotMaskingPlan.EvaluateShot | resolved | Drilling.Common.Recipe.ST_RECIPE_SHOT_MASKING_RESULT Drilling.Common.Recipe.CRecipeShotMaskingPlan.EvaluateShot(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:919 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: head.Shots .Where(shot => !shotMaskingPlan.EvaluateShot(shot).IsChessSkipped) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: head.Shots .Where(shot => !shotMaskingPlan.EvaluateShot(shot).IsChessSkipped) .ToArray() |
| 68 | local-declaration | 지역 변수를 선언합니다: var processShots = head.Shots .Where(shot => !shotMaskingPlan.EvaluateShot(shot).IsChessSkipped) .ToArray(); |
| 68 | variable-initializer | 변수의 초기값을 지정합니다: processShots = head.Shots .Where(shot => !shotMaskingPlan.EvaluateShot(shot).IsChessSkipped) .ToArray() |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: shotMaskingPlan.EvaluateShot(shot) |
| 71 | assignment | 값을 대상에 대입합니다: Shots = processShots |
| 71 | return | 호출자에게 값 또는 제어를 반환합니다: return head with { Shots = processShots }; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ShouldIncludeHead` · L74–77

[Drilling.File/Script/CAutomation1ScriptFile.cs:74–77](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L74-L77)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool ShouldIncludeHead(Drilling.Common.Station.ST_HEAD_PROCESS_PLAN) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| head | Drilling.Common.Station.ST_HEAD_PROCESS_PLAN | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 76 | return | 호출자에게 값 또는 제어를 반환합니다: return head.Shots.Count > 0; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectTotalShots` · L108–111

[Drilling.File/Script/CAutomation1ScriptFile.cs:108–111](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L108-L111)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int SelectTotalShots(Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| script | Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 110 | return | 호출자에게 값 또는 제어를 반환합니다: return script.TotalShots; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LoadLatest` · L117–188

[Drilling.File/Script/CAutomation1ScriptFile.cs:117–188](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L117-L188)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Station.ST_SCRIPT_BUILD_RESULT Drilling.File.Script.CAutomation1ScriptFile.LoadLatest(Drilling.Common.Station.ST_PROCESS_MODEL, string, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | Drilling.Common.Station.ST_SCRIPT_BUILD_RESULT |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| processModel | Drilling.Common.Station.ST_PROCESS_MODEL | None | False /  |
| subDirectoryName | string | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 119 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 121 | new ArgumentException | resolved | System.ArgumentException.ArgumentException(string?, string?) |
| 121 | nameof | unresolved | None |
| 122 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 123 | Directory.Exists | resolved | bool System.IO.Directory.Exists(string?) |
| 124 | new FileNotFoundException | resolved | System.IO.FileNotFoundException.FileNotFoundException(string?, string?) |
| 126 | Directory.EnumerateDirectories(root).Select(path => new DirectoryInfo(path)) .Where(info => info.Name.Length >= 15 && DateTime.TryParseExact(info.Name[..15], "yyyyMMdd_HHmmss", CultureInfo.InvariantCulture, DateTimeStyles.None, out _)) .OrderByDescending(info => info.Name[..15], StringComparer.Ordinal).ThenByDescending(info => info.CreationTimeUtc)… | resolved | System.IO.DirectoryInfo? System.Collections.Generic.IEnumerable<System.IO.DirectoryInfo>.FirstOrDefault<System.IO.DirectoryInfo>() |
| 126 | Directory.EnumerateDirectories(root).Select(path => new DirectoryInfo(path)) .Where(info => info.Name.Length >= 15 && DateTime.TryParseExact(info.Name[..15], "yyyyMMdd_HHmmss", CultureInfo.InvariantCulture, DateTimeStyles.None, out _)) .OrderByDescending(info => info.Name[..15], StringComparer.Ordinal).ThenByDescending(info => info.CreationTimeUtc)… | resolved | System.Linq.IOrderedEnumerable<System.IO.DirectoryInfo> System.Linq.IOrderedEnumerable<System.IO.DirectoryInfo>.ThenByDescending<System.IO.DirectoryInfo, string>(System.Func<System.IO.DirectoryInfo, string>, System.Collections.Generic.IComparer<string>?) |
| 126 | Directory.EnumerateDirectories(root).Select(path => new DirectoryInfo(path)) .Where(info => info.Name.Length >= 15 && DateTime.TryParseExact(info.Name[..15], "yyyyMMdd_HHmmss", CultureInfo.InvariantCulture, DateTimeStyles.None, out _)) .OrderByDescending(info => info.Name[..15], StringComparer.Ordinal).ThenByDescending | resolved | System.Linq.IOrderedEnumerable<System.IO.DirectoryInfo> System.Linq.IOrderedEnumerable<System.IO.DirectoryInfo>.ThenByDescending<System.IO.DirectoryInfo, System.DateTime>(System.Func<System.IO.DirectoryInfo, System.DateTime>) |
| 126 | Directory.EnumerateDirectories(root).Select(path => new DirectoryInfo(path)) .Where(info => info.Name.Length >= 15 && DateTime.TryParseExact(info.Name[..15], "yyyyMMdd_HHmmss", CultureInfo.InvariantCulture, DateTimeStyles.None, out _)) .OrderByDescending | resolved | System.Linq.IOrderedEnumerable<System.IO.DirectoryInfo> System.Collections.Generic.IEnumerable<System.IO.DirectoryInfo>.OrderByDescending<System.IO.DirectoryInfo, string>(System.Func<System.IO.DirectoryInfo, string>, System.Collections.Generic.IComparer<string>?) |
| 126 | Directory.EnumerateDirectories(root).Select(path => new DirectoryInfo(path)) .Where | resolved | System.Collections.Generic.IEnumerable<System.IO.DirectoryInfo> System.Collections.Generic.IEnumerable<System.IO.DirectoryInfo>.Where<System.IO.DirectoryInfo>(System.Func<System.IO.DirectoryInfo, bool>) |
| 126 | Directory.EnumerateDirectories(root).Select | resolved | System.Collections.Generic.IEnumerable<System.IO.DirectoryInfo> System.Collections.Generic.IEnumerable<string>.Select<string, System.IO.DirectoryInfo>(System.Func<string, System.IO.DirectoryInfo>) |
| 126 | Directory.EnumerateDirectories | resolved | System.Collections.Generic.IEnumerable<string> System.IO.Directory.EnumerateDirectories(string) |
| 126 | new DirectoryInfo | resolved | System.IO.DirectoryInfo.DirectoryInfo(string) |
| 127 | DateTime.TryParseExact | resolved | bool System.DateTime.TryParseExact(string?, string?, System.IFormatProvider?, System.Globalization.DateTimeStyles, out System.DateTime) |
| 130 | new FileNotFoundException | resolved | System.IO.FileNotFoundException.FileNotFoundException(string?, string?) |
| 131 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 132 | System.IO.File.ReadAllLines | resolved | string[] System.IO.File.ReadAllLines(string) |
| 135 | Header("RecipeId").Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 135 | Header | resolved | string Header(string) · Drilling.File/Script/CAutomation1ScriptFile.cs:133 |
| 136 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 136 | Header | resolved | string Header(string) · Drilling.File/Script/CAutomation1ScriptFile.cs:133 |
| 137 | DateTimeOffset.ParseExact | resolved | System.DateTimeOffset System.DateTimeOffset.ParseExact(string, string, System.IFormatProvider?) |
| 137 | Header | resolved | string Header(string) · Drilling.File/Script/CAutomation1ScriptFile.cs:133 |
| 138 | new List<ST_HEAD_SCRIPT_RESULT> | resolved | System.Collections.Generic.List<Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT>.List() |
| 139 | IsMofLaserEnabled | resolved | bool Drilling.File.Script.CAutomation1ScriptFile.IsMofLaserEnabled(Drilling.Common.Station.ST_PROCESS_MODEL) · Drilling.File/Script/CAutomation1ScriptFile.cs:450 |
| 140 | ReadBool | resolved | bool Drilling.File.Script.CAutomation1ScriptFile.ReadBool(System.Collections.Generic.IReadOnlyDictionary<string, string>, bool, params string[]) · Drilling.File/Script/CAutomation1ScriptFile.cs:1311 |
| 144 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 145 | Regex.Match | resolved | System.Text.RegularExpressions.Match System.Text.RegularExpressions.Regex.Match(string, string) |
| 147 | int.Parse | resolved | int int.Parse(string, System.IFormatProvider?) |
| 148 | Regex.Match | resolved | System.Text.RegularExpressions.Match System.Text.RegularExpressions.Regex.Match(string, string) |
| 149 | heads.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT>.Any<Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT>(System.Func<Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT, bool>) |
| 150 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 151 | int.Parse | resolved | int int.Parse(string, System.IFormatProvider?) |
| 152 | int.Parse | resolved | int int.Parse(string, System.IFormatProvider?) |
| 154 | int.Parse | resolved | int int.Parse(string, System.IFormatProvider?) |
| 155 | processModel.HeadPlans.SingleOrDefault | resolved | Drilling.Common.Station.ST_HEAD_PROCESS_PLAN? System.Collections.Generic.IEnumerable<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>.SingleOrDefault<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>(System.Func<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN, bool>) |
| 156 | Path.GetFileName | resolved | string? System.IO.Path.GetFileName(string?) |
| 156 | fileName.EndsWith | resolved | bool string.EndsWith(string, System.StringComparison) |
| 157 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 158 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 160 | new StreamReader | resolved | System.IO.StreamReader.StreamReader(string, System.Text.Encoding?, bool) |
| 160 | new UTF8Encoding | resolved | System.Text.UTF8Encoding.UTF8Encoding(bool, bool) |
| 161 | reader.ReadToEnd | resolved · 동적 구현 선택 가능 | string System.IO.StreamReader.ReadToEnd() |
| 162 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 163 | text.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 164 | text.Split | resolved | string[] string.Split(string?, System.StringSplitOptions) |
| 166 | script.Take(16).Contains | resolved | bool System.Collections.Generic.IEnumerable<string>.Contains<string>(string) |
| 166 | script.Take | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Take<string>(int) |
| 167 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 168 | script.Take | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Take<string>(int) |
| 170 | Regex.Match | resolved | System.Text.RegularExpressions.Match System.Text.RegularExpressions.Regex.Match(string, string) |
| 171 | long.Parse | resolved | long long.Parse(string, System.IFormatProvider?) |
| 174 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 176 | lines[i + 1].StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 178 | PrepareMofReplay | resolved | string Drilling.File.Script.CAutomation1ScriptFile.PrepareMofReplay(string, string[], bool, string, string, System.Text.Encoding, System.Threading.CancellationToken) · Drilling.File/Script/CAutomation1ScriptFile.cs:190 |
| 179 | heads.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT>.Add(Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT) |
| 179 | new | resolved | Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT.ST_HEAD_SCRIPT_RESULT(int, int, int, string, string, int, int, System.DateTimeOffset) · Drilling.Common/Station/CStationManager.cs:344 |
| 181 | processModel.HeadPlans.Where(head => ReadBool(processModel.Parameters, true, CreateHeadKeys(head.HeadNo, "USE")) && head.Shots.Count > 0).Select(head => head.HeadNo).Order().ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 181 | processModel.HeadPlans.Where(head => ReadBool(processModel.Parameters, true, CreateHeadKeys(head.HeadNo, "USE")) && head.Shots.Count > 0).Select(head => head.HeadNo).Order | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.Order<int>() |
| 181 | processModel.HeadPlans.Where(head => ReadBool(processModel.Parameters, true, CreateHeadKeys(head.HeadNo, "USE")) && head.Shots.Count > 0).Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>.Select<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN, int>(System.Func<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN, int>) |
| 181 | processModel.HeadPlans.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN> System.Collections.Generic.IEnumerable<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>.Where<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>(System.Func<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN, bool>) |
| 181 | ReadBool | resolved | bool Drilling.File.Script.CAutomation1ScriptFile.ReadBool(System.Collections.Generic.IReadOnlyDictionary<string, string>, bool, System.Collections.Generic.IEnumerable<string>) · Drilling.File/Script/CAutomation1ScriptFile.cs:1316 |
| 181 | CreateHeadKeys | resolved | System.Collections.Generic.IReadOnlyList<string> Drilling.File.Script.CAutomation1ScriptFile.CreateHeadKeys(int, params string[]) · Drilling.File/Script/CAutomation1ScriptFile.cs:1171 |
| 182 | int.Parse | resolved | int int.Parse(string, System.IFormatProvider?) |
| 182 | Header | resolved | string Header(string) · Drilling.File/Script/CAutomation1ScriptFile.cs:133 |
| 183 | heads.Select(head => head.HeadNo).Order().SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<int>.SequenceEqual<int>(System.Collections.Generic.IEnumerable<int>) |
| 183 | heads.Select(head => head.HeadNo).Order | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.Order<int>() |
| 183 | heads.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT>.Select<Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT, int>(System.Func<Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT, int>) |
| 184 | heads.Select(head => (head.AutomationNo, head.TaskNo)).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<(int AutomationNo, int TaskNo)>.Count<(int AutomationNo, int TaskNo)>() |
| 184 | heads.Select(head => (head.AutomationNo, head.TaskNo)).Distinct | resolved | System.Collections.Generic.IEnumerable<(int AutomationNo, int TaskNo)> System.Collections.Generic.IEnumerable<(int AutomationNo, int TaskNo)>.Distinct<(int AutomationNo, int TaskNo)>() |
| 184 | heads.Select | resolved | System.Collections.Generic.IEnumerable<(int AutomationNo, int TaskNo)> System.Collections.Generic.IEnumerable<Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT>.Select<Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT, (int AutomationNo, int TaskNo)>(System.Func<Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT, (int AutomationNo, int TaskNo)>) |
| 185 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 187 | new | resolved | Drilling.Common.Station.ST_SCRIPT_BUILD_RESULT.ST_SCRIPT_BUILD_RESULT(string, string, int, System.DateTimeOffset, System.Collections.Generic.IReadOnlyList<Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT>) · Drilling.Common/Station/CStationManager.cs:339 |
| 187 | heads.Sum | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT>.Sum<Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT>(System.Func<Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT, int>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 120 | if | 조건에 따라 분기합니다: if (subDirectoryName is not (StandardDirectoryName or BufferedRunDirectoryName)) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentException("AUTO 스크립트 실행 방식이 올바르지 않습니다.", nameof(subDirectoryName)) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(subDirectoryName) |
| 121 | throw | 예외를 발생/전달합니다: throw new ArgumentException("AUTO 스크립트 실행 방식이 올바르지 않습니다.", nameof(subDirectoryName)); |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_scriptDirectory, subDirectoryName) |
| 122 | local-declaration | 지역 변수를 선언합니다: var root = Path.Combine(_scriptDirectory, subDirectoryName); |
| 122 | variable-initializer | 변수의 초기값을 지정합니다: root = Path.Combine(_scriptDirectory, subDirectoryName) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Exists(root) |
| 123 | if | 조건에 따라 분기합니다: if (!Directory.Exists(root)) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FileNotFoundException("마지막 AUTO 스크립트 폴더가 없습니다.", root) |
| 124 | throw | 예외를 발생/전달합니다: throw new FileNotFoundException("마지막 AUTO 스크립트 폴더가 없습니다.", root); |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateDirectories(root).Select(path => new DirectoryInfo(path)) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateDirectories(root) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DirectoryInfo(path) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateDirectories(root).Select(path => new DirectoryInfo(path)) .Where(info => info.Name.Length >= 15 && DateTime.TryParseExact(info.Name[..15], "yyyyMMdd_HHmmss", CultureInfo.InvariantCulture, DateTimeStyle… |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateDirectories(root).Select(path => new DirectoryInfo(path)) .Where(info => info.Name.Length >= 15 && DateTime.TryParseExact(info.Name[..15], "yyyyMMdd_HHmmss", CultureInfo.InvariantCulture, DateTimeStyle… |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateDirectories(root).Select(path => new DirectoryInfo(path)) .Where(info => info.Name.Length >= 15 && DateTime.TryParseExact(info.Name[..15], "yyyyMMdd_HHmmss", CultureInfo.InvariantCulture, DateTimeStyle… |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateDirectories(root).Select(path => new DirectoryInfo(path)) .Where(info => info.Name.Length >= 15 && DateTime.TryParseExact(info.Name[..15], "yyyyMMdd_HHmmss", CultureInfo.InvariantCulture, DateTimeStyle… |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateDirectories(root).Select(path => new DirectoryInfo(path)) .Where(info => info.Name.Length >= 15 && DateTime.TryParseExact(info.Name[..15], "yyyyMMdd_HHmmss", CultureInfo.InvariantCulture, DateTimeStyle… |
| 126 | local-declaration | 지역 변수를 선언합니다: var directory = Directory.EnumerateDirectories(root).Select(path => new DirectoryInfo(path)) .Where(info => info.Name.Length >= 15 && DateTime.TryParseExact(info.Name[..15], "yyyyMMdd_HHmmss", CultureInfo.InvariantCulture, DateTim |
| 126 | variable-initializer | 변수의 초기값을 지정합니다: directory = Directory.EnumerateDirectories(root).Select(path => new DirectoryInfo(path)) .Where(info => info.Name.Length >= 15 && DateTime.TryParseExact(info.Name[..15], "yyyyMMdd_HHmmss", CultureInfo.InvariantCulture, DateTimeSty |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTime.TryParseExact(info.Name[..15], "yyyyMMdd_HHmmss", CultureInfo.InvariantCulture, DateTimeStyles.None, out _) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FileNotFoundException("실행할 AUTO 스크립트 생성 회차가 없습니다.", root) |
| 130 | throw | 예외를 발생/전달합니다: throw new FileNotFoundException("실행할 AUTO 스크립트 생성 회차가 없습니다.", root) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory, ProcessCoordinateListFileName) |
| 131 | local-declaration | 지역 변수를 선언합니다: var manifest = Path.Combine(directory, ProcessCoordinateListFileName); |
| 131 | variable-initializer | 변수의 초기값을 지정합니다: manifest = Path.Combine(directory, ProcessCoordinateListFileName) |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllLines(manifest) |
| 132 | local-declaration | 지역 변수를 선언합니다: var lines = System.IO.File.ReadAllLines(manifest); |
| 132 | variable-initializer | 변수의 초기값을 지정합니다: lines = System.IO.File.ReadAllLines(manifest) |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Header("RecipeId").Equals(processModel.RecipeId, StringComparison.OrdinalIgnoreCase) |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Header("RecipeId") |
| 135 | if | 조건에 따라 분기합니다: if (!Header("RecipeId").Equals(processModel.RecipeId, StringComparison.OrdinalIgnoreCase)) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"마지막 스크립트의 Recipe({Header("RecipeId")})가 현재 Recipe({processModel.RecipeId})와 다릅니다. {manifest}") |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Header("RecipeId") |
| 136 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"마지막 스크립트의 Recipe({Header("RecipeId")})가 현재 Recipe({processModel.RecipeId})와 다릅니다. {manifest}"); |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.ParseExact(Header("CreatedAt"), "yyyy-MM-dd HH:mm:ss.fff zzz", CultureInfo.InvariantCulture) |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Header("CreatedAt") |
| 137 | local-declaration | 지역 변수를 선언합니다: var createdAt = DateTimeOffset.ParseExact(Header("CreatedAt"), "yyyy-MM-dd HH:mm:ss.fff zzz", CultureInfo.InvariantCulture); |
| 137 | variable-initializer | 변수의 초기값을 지정합니다: createdAt = DateTimeOffset.ParseExact(Header("CreatedAt"), "yyyy-MM-dd HH:mm:ss.fff zzz", CultureInfo.InvariantCulture) |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<ST_HEAD_SCRIPT_RESULT>() |
| 138 | local-declaration | 지역 변수를 선언합니다: var heads = new List<ST_HEAD_SCRIPT_RESULT>(); |
| 138 | variable-initializer | 변수의 초기값을 지정합니다: heads = new List<ST_HEAD_SCRIPT_RESULT>() |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsMofLaserEnabled(processModel) |
| 139 | local-declaration | 지역 변수를 선언합니다: var laserEnabled = IsMofLaserEnabled(processModel); |
| 139 | variable-initializer | 변수의 초기값을 지정합니다: laserEnabled = IsMofLaserEnabled(processModel) |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadBool(processModel.Parameters, false, Automation1SimulatorUseKey) |
| 140 | local-declaration | 지역 변수를 선언합니다: var simulatorMode = ReadBool(processModel.Parameters, false, Automation1SimulatorUseKey); |
| 140 | variable-initializer | 변수의 초기값을 지정합니다: simulatorMode = ReadBool(processModel.Parameters, false, Automation1SimulatorUseKey) |
| 141 | local-declaration | 지역 변수를 선언합니다: long? readyRunId = null; |
| 141 | variable-initializer | 변수의 초기값을 지정합니다: readyRunId = null |
| 142 | variable-initializer | 변수의 초기값을 지정합니다: i = 0 |
| 142 | for | 초기화·조건·증감이 있는 반복입니다: for (var i = 0; i < lines.Length; i++) |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Regex.Match(lines[i], @"^\[H(\d{2})\]$") |
| 145 | local-declaration | 지역 변수를 선언합니다: var headMatch = Regex.Match(lines[i], @"^\[H(\d{2})\]$"); |
| 145 | variable-initializer | 변수의 초기값을 지정합니다: headMatch = Regex.Match(lines[i], @"^\[H(\d{2})\]$") |
| 146 | continue | 다음 반복으로 진행합니다: continue; |
| 146 | if | 조건에 따라 분기합니다: if (!headMatch.Success) |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.Parse(headMatch.Groups[1].Value, CultureInfo.InvariantCulture) |
| 147 | local-declaration | 지역 변수를 선언합니다: var headNo = int.Parse(headMatch.Groups[1].Value, CultureInfo.InvariantCulture); |
| 147 | variable-initializer | 변수의 초기값을 지정합니다: headNo = int.Parse(headMatch.Groups[1].Value, CultureInfo.InvariantCulture) |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Regex.Match(i + 1 < lines.Length ? lines[++i] : "", @"^Automation=(\d+) Task=(\d+) Script=(\S+) Shots=(\d+)$") |
| 148 | conditional-expression | 조건에 따라 결과식을 선택합니다: i + 1 < lines.Length ? lines[++i] : "" |
| 148 | local-declaration | 지역 변수를 선언합니다: var metadata = Regex.Match(i + 1 < lines.Length ? lines[++i] : "", @"^Automation=(\d+) Task=(\d+) Script=(\S+) Shots=(\d+)$"); |
| 148 | variable-initializer | 변수의 초기값을 지정합니다: metadata = Regex.Match(i + 1 < lines.Length ? lines[++i] : "", @"^Automation=(\d+) Task=(\d+) Script=(\S+) Shots=(\d+)$") |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads.Any(head => head.HeadNo == headNo) |
| 149 | if | 조건에 따라 분기합니다: if (!metadata.Success &#124;&#124; heads.Any(head => head.HeadNo == headNo)) |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"HEAD {headNo:00} 스크립트 목록이 올바르지 않습니다: {manifest}") |
| 150 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"HEAD {headNo:00} 스크립트 목록이 올바르지 않습니다: {manifest}"); |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.Parse(metadata.Groups[1].Value, CultureInfo.InvariantCulture) |
| 151 | local-declaration | 지역 변수를 선언합니다: var controller = int.Parse(metadata.Groups[1].Value, CultureInfo.InvariantCulture); |
| 151 | variable-initializer | 변수의 초기값을 지정합니다: controller = int.Parse(metadata.Groups[1].Value, CultureInfo.InvariantCulture) |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.Parse(metadata.Groups[2].Value, CultureInfo.InvariantCulture) |
| 152 | local-declaration | 지역 변수를 선언합니다: var task = int.Parse(metadata.Groups[2].Value, CultureInfo.InvariantCulture); |
| 152 | variable-initializer | 변수의 초기값을 지정합니다: task = int.Parse(metadata.Groups[2].Value, CultureInfo.InvariantCulture) |
| 153 | local-declaration | 지역 변수를 선언합니다: var fileName = metadata.Groups[3].Value; |
| 153 | variable-initializer | 변수의 초기값을 지정합니다: fileName = metadata.Groups[3].Value |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.Parse(metadata.Groups[4].Value, CultureInfo.InvariantCulture) |
| 154 | local-declaration | 지역 변수를 선언합니다: var shots = int.Parse(metadata.Groups[4].Value, CultureInfo.InvariantCulture); |
| 154 | variable-initializer | 변수의 초기값을 지정합니다: shots = int.Parse(metadata.Groups[4].Value, CultureInfo.InvariantCulture) |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: processModel.HeadPlans.SingleOrDefault(head => head.HeadNo == headNo) |
| 155 | local-declaration | 지역 변수를 선언합니다: var plan = processModel.HeadPlans.SingleOrDefault(head => head.HeadNo == headNo); |
| 155 | variable-initializer | 변수의 초기값을 지정합니다: plan = processModel.HeadPlans.SingleOrDefault(head => head.HeadNo == headNo) |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(fileName) |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fileName.EndsWith(".ascript", StringComparison.OrdinalIgnoreCase) |
| 156 | if | 조건에 따라 분기합니다: if (plan is null &#124;&#124; plan.AutomationNo != controller &#124;&#124; plan.TaskNo != task &#124;&#124; Path.GetFileName(fileName) != fileName &#124;&#124; !fileName.EndsWith(".ascript", StringComparison.OrdinalIgnoreCase)) |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"HEAD {headNo:00}의 현재 Controller/Task와 저장 스크립트 정보를 확인해 주세요.") |
| 157 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"HEAD {headNo:00}의 현재 Controller/Task와 저장 스크립트 정보를 확인해 주세요."); |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory, fileName) |
| 158 | local-declaration | 지역 변수를 선언합니다: var filePath = Path.Combine(directory, fileName); |
| 158 | variable-initializer | 변수의 초기값을 지정합니다: filePath = Path.Combine(directory, fileName) |
| 159 | local-declaration | 지역 변수를 선언합니다: long? headRunId = null; |
| 159 | variable-initializer | 변수의 초기값을 지정합니다: headRunId = null |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StreamReader(filePath, new UTF8Encoding(false, true), detectEncodingFromByteOrderMarks: true) |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new UTF8Encoding(false, true) |
| 160 | using-declaration | 정리할 자원을 선언합니다: using var reader = new StreamReader(filePath, new UTF8Encoding(false, true), detectEncodingFromByteOrderMarks: true); |
| 160 | variable-initializer | 변수의 초기값을 지정합니다: reader = new StreamReader(filePath, new UTF8Encoding(false, true), detectEncodingFromByteOrderMarks: true) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reader.ReadToEnd() |
| 161 | local-declaration | 지역 변수를 선언합니다: var text = reader.ReadToEnd(); |
| 161 | variable-initializer | 변수의 초기값을 지정합니다: text = reader.ReadToEnd() |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.Contains("\r\n", StringComparison.Ordinal) |
| 163 | conditional-expression | 조건에 따라 결과식을 선택합니다: text.Contains("\r\n", StringComparison.Ordinal) ? "\r\n" : "\n" |
| 163 | local-declaration | 지역 변수를 선언합니다: var newline = text.Contains("\r\n", StringComparison.Ordinal) ? "\r\n" : "\n"; |
| 163 | variable-initializer | 변수의 초기값을 지정합니다: newline = text.Contains("\r\n", StringComparison.Ordinal) ? "\r\n" : "\n" |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.Split(newline, StringSplitOptions.None) |
| 164 | local-declaration | 지역 변수를 선언합니다: var script = text.Split(newline, StringSplitOptions.None); |
| 164 | variable-initializer | 변수의 초기값을 지정합니다: script = text.Split(newline, StringSplitOptions.None) |
| 165 | conditional-expression | 조건에 따라 결과식을 선택합니다: script[^1].Length == 0 ? 1 : 0 |
| 165 | local-declaration | 지역 변수를 선언합니다: var lineCount = script.Length - (script[^1].Length == 0 ? 1 : 0); |
| 165 | variable-initializer | 변수의 초기값을 지정합니다: lineCount = script.Length - (script[^1].Length == 0 ? 1 : 0) |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: script.Take(16).Contains(SimulatorHeader) |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: script.Take(16) |
| 166 | if | 조건에 따라 분기합니다: if (script.Take(16).Contains(SimulatorHeader) != simulatorMode) |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"HEAD {headNo:00}의 저장 스크립트와 Automation1 시뮬레이터 설정이 다릅니다. DoReady를 다시 진행해 주세요.") |
| 167 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"HEAD {headNo:00}의 저장 스크립트와 Automation1 시뮬레이터 설정이 다릅니다. DoReady를 다시 진행해 주세요."); |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: script.Take(16) |
| 168 | foreach | 컬렉션 요소를 순회합니다: foreach (var line in script.Take(16)) |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Regex.Match(line, @"^// MOF Ready: GlobalInteger\[\d+\], RunId=(\d+)$") |
| 170 | local-declaration | 지역 변수를 선언합니다: var marker = Regex.Match(line, @"^// MOF Ready: GlobalInteger\[\d+\], RunId=(\d+)$"); |
| 170 | variable-initializer | 변수의 초기값을 지정합니다: marker = Regex.Match(line, @"^// MOF Ready: GlobalInteger\[\d+\], RunId=(\d+)$") |
| 171 | assignment | 값을 대상에 대입합니다: headRunId = long.Parse(marker.Groups[1].Value, CultureInfo.InvariantCulture) |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: long.Parse(marker.Groups[1].Value, CultureInfo.InvariantCulture) |
| 171 | if | 조건에 따라 분기합니다: if (marker.Success) |
| 173 | if | 조건에 따라 분기합니다: if (headRunId is not > 0 &#124;&#124; readyRunId is not null && readyRunId != headRunId) |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"HEAD {headNo:00}의 MOF 실행번호가 없거나 다른 회차와 섞였습니다: {filePath}") |
| 174 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"HEAD {headNo:00}의 MOF 실행번호가 없거나 다른 회차와 섞였습니다: {filePath}"); |
| 175 | assignment | 값을 대상에 대입합니다: readyRunId = headRunId |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines[i + 1].StartsWith(SuppressedShotLines, StringComparison.Ordinal) |
| 176 | conditional-expression | 조건에 따라 결과식을 선택합니다: i + 1 < lines.Length && lines[i + 1].StartsWith(SuppressedShotLines, StringComparison.Ordinal) ? lines[++i][SuppressedShotLines.Length..] : "" |
| 176 | local-declaration | 지역 변수를 선언합니다: var suppressed = i + 1 < lines.Length && lines[i + 1].StartsWith(SuppressedShotLines, StringComparison.Ordinal) ? lines[++i][SuppressedShotLines.Length..] : ""; |
| 176 | variable-initializer | 변수의 초기값을 지정합니다: suppressed = i + 1 < lines.Length && lines[i + 1].StartsWith(SuppressedShotLines, StringComparison.Ordinal) ? lines[++i][SuppressedShotLines.Length..] : "" |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PrepareMofReplay(filePath, script, laserEnabled, suppressed, newline, reader.CurrentEncoding, cancellationToken) |
| 178 | local-declaration | 지역 변수를 선언합니다: var replayPath = PrepareMofReplay(filePath, script, laserEnabled, suppressed, newline, reader.CurrentEncoding, cancellationToken); |
| 178 | variable-initializer | 변수의 초기값을 지정합니다: replayPath = PrepareMofReplay(filePath, script, laserEnabled, suppressed, newline, reader.CurrentEncoding, cancellationToken) |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads.Add(new(headNo, controller, task, fileName, replayPath, shots, lineCount, createdAt)) |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(headNo, controller, task, fileName, replayPath, shots, lineCount, createdAt) |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: processModel.HeadPlans.Where(head => ReadBool(processModel.Parameters, true, CreateHeadKeys(head.HeadNo, "USE")) && head.Shots.Count > 0).Select(head => head.HeadNo).Order().ToArray() |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: processModel.HeadPlans.Where(head => ReadBool(processModel.Parameters, true, CreateHeadKeys(head.HeadNo, "USE")) && head.Shots.Count > 0).Select(head => head.HeadNo).Order() |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: processModel.HeadPlans.Where(head => ReadBool(processModel.Parameters, true, CreateHeadKeys(head.HeadNo, "USE")) && head.Shots.Count > 0).Select(head => head.HeadNo) |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: processModel.HeadPlans.Where(head => ReadBool(processModel.Parameters, true, CreateHeadKeys(head.HeadNo, "USE")) && head.Shots.Count > 0) |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadBool(processModel.Parameters, true, CreateHeadKeys(head.HeadNo, "USE")) |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateHeadKeys(head.HeadNo, "USE") |
| 181 | local-declaration | 지역 변수를 선언합니다: var expectedHeads = processModel.HeadPlans.Where(head => ReadBool(processModel.Parameters, true, CreateHeadKeys(head.HeadNo, "USE")) && head.Shots.Count > 0).Select(head => head.HeadNo).Order().ToArray(); |
| 181 | variable-initializer | 변수의 초기값을 지정합니다: expectedHeads = processModel.HeadPlans.Where(head => ReadBool(processModel.Parameters, true, CreateHeadKeys(head.HeadNo, "USE")) && head.Shots.Count > 0).Select(head => head.HeadNo).Order().ToArray() |
| 182 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.Parse(Header("HeadScriptCount"), CultureInfo.InvariantCulture) |
| 182 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Header("HeadScriptCount") |
| 182 | if | 조건에 따라 분기합니다: if (heads.Count != int.Parse(Header("HeadScriptCount"), CultureInfo.InvariantCulture) &#124;&#124; heads.Count == 0 &#124;&#124; !heads.Select(head => head.HeadNo).Order().SequenceEqual(expectedHeads) &#124;&#124; heads.Select(head => (head.AutomationNo,…) |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads.Select(head => head.HeadNo).Order().SequenceEqual(expectedHeads) |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads.Select(head => head.HeadNo).Order() |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads.Select(head => head.HeadNo) |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads.Select(head => (head.AutomationNo, head.TaskNo)).Distinct().Count() |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads.Select(head => (head.AutomationNo, head.TaskNo)).Distinct() |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads.Select(head => (head.AutomationNo, head.TaskNo)) |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("마지막 스크립트 세트의 Head/Task 구성이 현재 가공 대상과 일치하지 않습니다: " + manifest) |
| 185 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("마지막 스크립트 세트의 Head/Task 구성이 현재 가공 대상과 일치하지 않습니다: " + manifest); |
| 187 | assignment | 값을 대상에 대입합니다: MofReadyRunId = readyRunId!.Value |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(ProcessCoordinateListFileName, manifest, heads.Sum(head => head.TotalShots), createdAt, heads) { MofReadyRunId = readyRunId!.Value } |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads.Sum(head => head.TotalShots) |
| 187 | return | 호출자에게 값 또는 제어를 반환합니다: return new(ProcessCoordinateListFileName, manifest, heads.Sum(head => head.TotalShots), createdAt, heads) { MofReadyRunId = readyRunId!.Value }; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["LoadLatest"]
 N0["L120 if"]
 M -->|포함| N0
 N1["L123 if"]
 M -->|포함| N1
 N2["L135 if"]
 M -->|포함| N2
 N3["L142 for"]
 M -->|포함| N3
 N4["L146 if"]
 N3 -->|포함| N4
 N5["L149 if"]
 N3 -->|포함| N5
 N6["L156 if"]
 N3 -->|포함| N6
 N7["L166 if"]
 N3 -->|포함| N7
 N8["L168 foreach"]
 N3 -->|포함| N8
 N9["L171 if"]
 N8 -->|포함| N9
 N10["L173 if"]
 N3 -->|포함| N10
 N11["L182 if"]
 M -->|포함| N11
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Header` · L133–134

[Drilling.File/Script/CAutomation1ScriptFile.cs:133–134](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L133-L134)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Header(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| key | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:135–135](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L135-L135) | Header | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:136–136](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L136-L136) | Header | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:137–137](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L137-L137) | Header | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:182–182](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L182-L182) | Header | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 133 | lines.FirstOrDefault | resolved | string? System.Collections.Generic.IEnumerable<string>.FirstOrDefault<string>(System.Func<string, bool>) |
| 133 | line.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 134 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.FirstOrDefault(line => line.StartsWith(key + "=", StringComparison.Ordinal)) |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.StartsWith(key + "=", StringComparison.Ordinal) |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"스크립트 목록 정보가 없습니다: {key} / {manifest}") |
| 134 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"스크립트 목록 정보가 없습니다: {key} / {manifest}") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PrepareMofReplay` · L190–231

[Drilling.File/Script/CAutomation1ScriptFile.cs:190–231](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L190-L231)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Script.CAutomation1ScriptFile.PrepareMofReplay(string, string[], bool, string, string, System.Text.Encoding, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string | None | False /  |
| lines | string[] | None | False /  |
| laserEnabled | bool | None | False /  |
| suppressed | string | None | False /  |
| newline | string | None | False /  |
| encoding | System.Text.Encoding | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:178–178](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L178-L178) | PrepareMofReplay | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 198 | suppressed.Split | resolved | string[] string.Split(char, System.StringSplitOptions) |
| 200 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 201 | int.TryParse | resolved | bool int.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out int) |
| 202 | Regex.IsMatch | resolved | bool System.Text.RegularExpressions.Regex.IsMatch(string, string) |
| 203 | lines[n].StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 204 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 205 | lines[n - 1].Replace | resolved | string string.Replace(string, string?, System.StringComparison) |
| 213 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 215 | line.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 215 | line.TrimStart().StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 215 | line.TrimStart | resolved | string string.TrimStart() |
| 216 | Regex.Match | resolved | System.Text.RegularExpressions.Match System.Text.RegularExpressions.Regex.Match(string, string, System.Text.RegularExpressions.RegexOptions) |
| 218 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 219 | output.Groups[2].Value.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 226 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 226 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |
| 227 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 228 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 228 | Path.GetFileName | resolved | string? System.IO.Path.GetFileName(string?) |
| 229 | System.IO.File.WriteAllText | resolved | void System.IO.File.WriteAllText(string, string?, System.Text.Encoding) |
| 229 | string.Join | resolved | string string.Join(string?, params string?[]) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 194 | if | 조건에 따라 분기합니다: if (laserEnabled) |
| 196 | if | 조건에 따라 분기합니다: if (suppressed.Length == 0) |
| 196 | return | 호출자에게 값 또는 제어를 반환합니다: return path; |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: suppressed.Split(',') |
| 198 | foreach | 컬렉션 요소를 순회합니다: foreach (var entry in suppressed.Split(',')) |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 201 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(entry, NumberStyles.None, CultureInfo.InvariantCulture, out var n) |
| 201 | if | 조건에 따라 분기합니다: if (!int.TryParse(entry, NumberStyles.None, CultureInfo.InvariantCulture, out var n) &#124;&#124; n < 1 &#124;&#124; n > lines.Length - 2 &#124;&#124; !Regex.IsMatch(lines[n - 1], @"^GalvoLaserOutput\(\w+,GalvoLaser\.Off\)$") &#124;&#124; !lines[n].StartsWith("Mov…) |
| 202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Regex.IsMatch(lines[n - 1], @"^GalvoLaserOutput\(\w+,GalvoLaser\.Off\)$") |
| 203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines[n].StartsWith("MoveDelay([", StringComparison.Ordinal) |
| 204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"저장된 MOF 조사 구간이 올바르지 않습니다. DoReady를 다시 진행해 주세요. {path} ({entry})") |
| 204 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"저장된 MOF 조사 구간이 올바르지 않습니다. DoReady를 다시 진행해 주세요. {path} ({entry})"); |
| 205 | assignment | 값을 대상에 대입합니다: lines[n - 1] = lines[n - 1].Replace("GalvoLaser.Off)", "GalvoLaser.On)", StringComparison.Ordinal) |
| 205 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines[n - 1].Replace("GalvoLaser.Off)", "GalvoLaser.On)", StringComparison.Ordinal) |
| 208 | else | 앞 조건이 거짓인 경로입니다: else |
| 210 | local-declaration | 지역 변수를 선언합니다: var changed = false; |
| 210 | variable-initializer | 변수의 초기값을 지정합니다: changed = false |
| 211 | variable-initializer | 변수의 초기값을 지정합니다: i = 0 |
| 211 | for | 초기화·조건·증감이 있는 반복입니다: for (var i = 0; i < lines.Length; i++) |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 214 | local-declaration | 지역 변수를 선언합니다: var line = lines[i]; |
| 214 | variable-initializer | 변수의 초기값을 지정합니다: line = lines[i] |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.Contains("GalvoLaserOutput", StringComparison.OrdinalIgnoreCase) |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.TrimStart().StartsWith("//", StringComparison.Ordinal) |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.TrimStart() |
| 215 | continue | 다음 반복으로 진행합니다: continue; |
| 215 | if | 조건에 따라 분기합니다: if (!line.Contains("GalvoLaserOutput", StringComparison.OrdinalIgnoreCase) &#124;&#124; line.TrimStart().StartsWith("//", StringComparison.Ordinal)) |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Regex.Match(line, @"^\s*GalvoLaserOutput\s*\(\s*(\w+)\s*,\s*GalvoLaser\.(On&#124;Off)\s*\)\s*$", RegexOptions.IgnoreCase &#124; RegexOptions.CultureInvariant) |
| 216 | local-declaration | 지역 변수를 선언합니다: var output = Regex.Match(line, @"^\s*GalvoLaserOutput\s*\(\s*(\w+)\s*,\s*GalvoLaser\.(On&#124;Off)\s*\)\s*$", RegexOptions.IgnoreCase &#124; RegexOptions.CultureInvariant); |
| 216 | variable-initializer | 변수의 초기값을 지정합니다: output = Regex.Match(line, @"^\s*GalvoLaserOutput\s*\(\s*(\w+)\s*,\s*GalvoLaser\.(On&#124;Off)\s*\)\s*$", RegexOptions.IgnoreCase &#124; RegexOptions.CultureInvariant) |
| 217 | if | 조건에 따라 분기합니다: if (!output.Success) |
| 218 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"저장된 MOF 출력 명령을 확인할 수 없습니다. DoReady를 다시 진행해 주세요. {path} ({i + 1})") |
| 218 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"저장된 MOF 출력 명령을 확인할 수 없습니다. DoReady를 다시 진행해 주세요. {path} ({i + 1})"); |
| 219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: output.Groups[2].Value.Equals("Off", StringComparison.OrdinalIgnoreCase) |
| 219 | continue | 다음 반복으로 진행합니다: continue; |
| 219 | if | 조건에 따라 분기합니다: if (output.Groups[2].Value.Equals("Off", StringComparison.OrdinalIgnoreCase)) |
| 220 | assignment | 값을 대상에 대입합니다: lines[i] = $"GalvoLaserOutput({output.Groups[1].Value},GalvoLaser.Off)" |
| 221 | assignment | 값을 대상에 대입합니다: changed = true |
| 223 | if | 조건에 따라 분기합니다: if (!changed) |
| 223 | return | 호출자에게 값 또는 제어를 반환합니다: return path; |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(Path.GetDirectoryName(path)!, laserEnabled ? "ReplayLaserOn" : "ReplayLaserOff") |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(path) |
| 226 | conditional-expression | 조건에 따라 결과식을 선택합니다: laserEnabled ? "ReplayLaserOn" : "ReplayLaserOff" |
| 226 | local-declaration | 지역 변수를 선언합니다: var folder = Path.Combine(Path.GetDirectoryName(path)!, laserEnabled ? "ReplayLaserOn" : "ReplayLaserOff"); |
| 226 | variable-initializer | 변수의 초기값을 지정합니다: folder = Path.Combine(Path.GetDirectoryName(path)!, laserEnabled ? "ReplayLaserOn" : "ReplayLaserOff") |
| 227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(folder) |
| 228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(folder, Path.GetFileName(path)) |
| 228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(path) |
| 228 | local-declaration | 지역 변수를 선언합니다: var copy = Path.Combine(folder, Path.GetFileName(path)); |
| 228 | variable-initializer | 변수의 초기값을 지정합니다: copy = Path.Combine(folder, Path.GetFileName(path)) |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllText(copy, string.Join(newline, lines), encoding) |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(newline, lines) |
| 230 | return | 호출자에게 값 또는 제어를 반환합니다: return copy; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["PrepareMofReplay"]
 N0["L194 if"]
 M -->|포함| N0
 N1["L196 if"]
 N0 -->|포함| N1
 N2["L198 foreach"]
 N0 -->|포함| N2
 N3["L201 if"]
 N2 -->|포함| N3
 N4["L208 else"]
 N0 -->|포함| N4
 N5["L211 for"]
 N4 -->|포함| N5
 N6["L215 if"]
 N5 -->|포함| N6
 N7["L217 if"]
 N5 -->|포함| N7
 N8["L219 if"]
 N5 -->|포함| N8
 N9["L223 if"]
 N4 -->|포함| N9
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildShotCoordinateCsvLines` · L233–383

[Drilling.File/Script/CAutomation1ScriptFile.cs:233–383](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L233-L383)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.File.Script.CAutomation1ScriptFile.BuildShotCoordinateCsvLines(Drilling.Common.Station.ST_PROCESS_MODEL, System.DateTimeOffset, System.Collections.Generic.IReadOnlyList<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| processModel | Drilling.Common.Station.ST_PROCESS_MODEL | None | False /  |
| createdAt | System.DateTimeOffset | None | False /  |
| activeHeads | System.Collections.Generic.IReadOnlyList<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:88–88](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L88-L88) | BuildShotCoordinateCsvLines | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 235 | new List<string> | resolved | System.Collections.Generic.List<string>.List() |
| 236 | CReviewOffsetData.Snapshot | resolved | System.Collections.Generic.IReadOnlyDictionary<string, string> Drilling.Common.Recipe.CReviewOffsetData.Snapshot(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1228 |
| 237 | ReadBool | resolved | bool Drilling.File.Script.CAutomation1ScriptFile.ReadBool(System.Collections.Generic.IReadOnlyDictionary<string, string>, bool, params string[]) · Drilling.File/Script/CAutomation1ScriptFile.cs:1311 |
| 238 | CRecipeShotMaskingPlan.Build | resolved | Drilling.Common.Recipe.CRecipeShotMaskingPlan Drilling.Common.Recipe.CRecipeShotMaskingPlan.Build(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:879 |
| 239 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 239 | CreateCsvLine | resolved | string Drilling.File.Script.CAutomation1ScriptFile.CreateCsvLine(params string?[]) · Drilling.File/Script/CAutomation1ScriptFile.cs:1359 |
| 306 | head.Shots .OrderBy(ShotCellNo) .ThenBy(ShotRowNo) .ThenBy(ShotColumnNo) .ThenBy(ShotHeadNo) .ToArray | resolved | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>.ToArray<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>() |
| 306 | head.Shots .OrderBy(ShotCellNo) .ThenBy(ShotRowNo) .ThenBy(ShotColumnNo) .ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT> System.Linq.IOrderedEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>.ThenBy<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, int>(System.Func<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, int>) |
| 306 | head.Shots .OrderBy(ShotCellNo) .ThenBy(ShotRowNo) .ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT> System.Linq.IOrderedEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>.ThenBy<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, int>(System.Func<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, int>) |
| 306 | head.Shots .OrderBy(ShotCellNo) .ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT> System.Linq.IOrderedEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>.ThenBy<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, int>(System.Func<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, int>) |
| 306 | head.Shots .OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>.OrderBy<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, int>(System.Func<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, int>) |
| 314 | ReadScriptScannerY | resolved | double Drilling.File.Script.CAutomation1ScriptFile.ReadScriptScannerY(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, bool) · Drilling.File/Script/CAutomation1ScriptFile.cs:782 |
| 315 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 315 | CreateCsvLine | resolved | string Drilling.File.Script.CAutomation1ScriptFile.CreateCsvLine(params string?[]) · Drilling.File/Script/CAutomation1ScriptFile.cs:1359 |
| 321 | createdAt.ToString | resolved | string System.DateTimeOffset.ToString(string?, System.IFormatProvider?) |
| 325 | head.HeadNo.ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 327 | head.AutomationNo.ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 329 | head.TaskNo.ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 333 | FormatShotName | resolved | string Drilling.File.Script.CAutomation1ScriptFile.FormatShotName(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT) · Drilling.File/Script/CAutomation1ScriptFile.cs:1060 |
| 335 | point.CellNo.ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 337 | point.GroupRow.ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 339 | point.GroupColumn.ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 341 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 343 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 345 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 347 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 349 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 351 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 353 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 355 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 357 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 359 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 361 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 363 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 365 | CAlignShotOffsetData.FormatValue | resolved | string Drilling.Common.Recipe.CAlignShotOffsetData.FormatValue(double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:715 |
| 367 | CAlignShotOffsetData.FormatValue | resolved | string Drilling.Common.Recipe.CAlignShotOffsetData.FormatValue(double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:715 |
| 369 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 371 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 373 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 375 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 377 | maskingPlan.EvaluateShot | resolved | Drilling.Common.Recipe.ST_RECIPE_SHOT_MASKING_RESULT Drilling.Common.Recipe.CRecipeShotMaskingPlan.EvaluateShot(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:919 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<string>() |
| 235 | local-declaration | 지역 변수를 선언합니다: var lines = new List<string>(); |
| 235 | variable-initializer | 변수의 초기값을 지정합니다: lines = new List<string>() |
| 236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.Snapshot(processModel.Parameters) |
| 236 | local-declaration | 지역 변수를 선언합니다: var common = CReviewOffsetData.Snapshot(processModel.Parameters); |
| 236 | variable-initializer | 변수의 초기값을 지정합니다: common = CReviewOffsetData.Snapshot(processModel.Parameters) |
| 237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadBool(common, false, Automation1SimulatorUseKey) |
| 237 | local-declaration | 지역 변수를 선언합니다: var simulatorMode = ReadBool(common, false, Automation1SimulatorUseKey); |
| 237 | variable-initializer | 변수의 초기값을 지정합니다: simulatorMode = ReadBool(common, false, Automation1SimulatorUseKey) |
| 238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeShotMaskingPlan.Build(common) |
| 238 | local-declaration | 지역 변수를 선언합니다: var maskingPlan = CRecipeShotMaskingPlan.Build(common); |
| 238 | variable-initializer | 변수의 초기값을 지정합니다: maskingPlan = CRecipeShotMaskingPlan.Build(common) |
| 239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add(CreateCsvLine( "RecipeId", "GlassId", "CreatedAt", "Automation1SimulatorUse", "HeadNo", "AutomationNo", "TaskNo", "ScriptFileName", "ShotName", "CellNo", "ShotRowNo", "ShotColNo", "DesignX", "DesignY", "Scanner… |
| 239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateCsvLine( "RecipeId", "GlassId", "CreatedAt", "Automation1SimulatorUse", "HeadNo", "AutomationNo", "TaskNo", "ScriptFileName", "ShotName", "CellNo", "ShotRowNo", "ShotColNo", "DesignX", "DesignY", "ScannerGx", "Scan… |
| 304 | foreach | 컬렉션 요소를 순회합니다: foreach (var head in activeHeads) |
| 306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: head.Shots .OrderBy(ShotCellNo) |
| 306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: head.Shots .OrderBy(ShotCellNo) .ThenBy(ShotRowNo) |
| 306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: head.Shots .OrderBy(ShotCellNo) .ThenBy(ShotRowNo) .ThenBy(ShotColumnNo) |
| 306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: head.Shots .OrderBy(ShotCellNo) .ThenBy(ShotRowNo) .ThenBy(ShotColumnNo) .ThenBy(ShotHeadNo) |
| 306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: head.Shots .OrderBy(ShotCellNo) .ThenBy(ShotRowNo) .ThenBy(ShotColumnNo) .ThenBy(ShotHeadNo) .ToArray() |
| 306 | local-declaration | 지역 변수를 선언합니다: var orderedShots = head.Shots .OrderBy(ShotCellNo) .ThenBy(ShotRowNo) .ThenBy(ShotColumnNo) .ThenBy(ShotHeadNo) .ToArray(); |
| 306 | variable-initializer | 변수의 초기값을 지정합니다: orderedShots = head.Shots .OrderBy(ShotCellNo) .ThenBy(ShotRowNo) .ThenBy(ShotColumnNo) .ThenBy(ShotHeadNo) .ToArray() |
| 312 | foreach | 컬렉션 요소를 순회합니다: foreach (var point in orderedShots) |
| 314 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadScriptScannerY(point, simulatorMode) |
| 314 | local-declaration | 지역 변수를 선언합니다: var totalScannerY = ReadScriptScannerY(point, simulatorMode); |
| 314 | variable-initializer | 변수의 초기값을 지정합니다: totalScannerY = ReadScriptScannerY(point, simulatorMode) |
| 315 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add(CreateCsvLine( processModel.RecipeId, processModel.GlassId, createdAt.ToString("yyyy-MM-dd HH:mm:ss.fff zzz", CultureInfo.InvariantCulture), simulatorMode ? "1" : "0", head.HeadNo.ToString(CultureInfo.Invariant… |
| 315 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateCsvLine( processModel.RecipeId, processModel.GlassId, createdAt.ToString("yyyy-MM-dd HH:mm:ss.fff zzz", CultureInfo.InvariantCulture), simulatorMode ? "1" : "0", head.HeadNo.ToString(CultureInfo.InvariantCulture), … |
| 321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: createdAt.ToString("yyyy-MM-dd HH:mm:ss.fff zzz", CultureInfo.InvariantCulture) |
| 323 | conditional-expression | 조건에 따라 결과식을 선택합니다: simulatorMode ? "1" : "0" |
| 325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: head.HeadNo.ToString(CultureInfo.InvariantCulture) |
| 327 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: head.AutomationNo.ToString(CultureInfo.InvariantCulture) |
| 329 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: head.TaskNo.ToString(CultureInfo.InvariantCulture) |
| 333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatShotName(point) |
| 335 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: point.CellNo.ToString(CultureInfo.InvariantCulture) |
| 337 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: point.GroupRow.ToString(CultureInfo.InvariantCulture) |
| 339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: point.GroupColumn.ToString(CultureInfo.InvariantCulture) |
| 341 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(point.DesignX) |
| 343 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(point.DesignY) |
| 345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(point.ScannerGx) |
| 347 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(point.ScannerGy) |
| 349 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(point.RecipeOffsetX) |
| 351 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(point.RecipeOffsetY) |
| 353 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(point.HeadDefaultOffsetX) |
| 355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(point.HeadDefaultOffsetY) |
| 357 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(point.FirstBeamOffsetX) |
| 359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(point.FirstBeamOffsetY) |
| 361 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(point.ReviewOffsetX) |
| 363 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(point.ReviewOffsetY) |
| 365 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CAlignShotOffsetData.FormatValue(point.AlignScannerOffsetX) |
| 367 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CAlignShotOffsetData.FormatValue(point.AlignScannerOffsetY) |
| 369 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(point.ShiftScannerOffsetX) |
| 371 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(point.ShiftScannerOffsetY) |
| 373 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(point.ScannerGx) |
| 375 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(totalScannerY) |
| 377 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: maskingPlan.EvaluateShot(point) |
| 377 | conditional-expression | 조건에 따라 결과식을 선택합니다: maskingPlan.EvaluateShot(point).ShouldSkipLaser ? "미가공" : "가공" |
| 382 | return | 호출자에게 값 또는 제어를 반환합니다: return lines; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildShotCoordinateCsvLines"]
 N0["L304 foreach"]
 M -->|포함| N0
 N1["L312 foreach"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ShotCellNo` · L385–388

[Drilling.File/Script/CAutomation1ScriptFile.cs:385–388](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L385-L388)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.File.Script.CAutomation1ScriptFile.ShotCellNo(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 387 | return | 호출자에게 값 또는 제어를 반환합니다: return point.CellNo; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ShotRowNo` · L390–393

[Drilling.File/Script/CAutomation1ScriptFile.cs:390–393](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L390-L393)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.File.Script.CAutomation1ScriptFile.ShotRowNo(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 392 | return | 호출자에게 값 또는 제어를 반환합니다: return point.GroupRow; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ShotColumnNo` · L395–398

[Drilling.File/Script/CAutomation1ScriptFile.cs:395–398](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L395-L398)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.File.Script.CAutomation1ScriptFile.ShotColumnNo(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 397 | return | 호출자에게 값 또는 제어를 반환합니다: return point.GroupColumn; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ShotHeadNo` · L400–403

[Drilling.File/Script/CAutomation1ScriptFile.cs:400–403](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L400-L403)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.File.Script.CAutomation1ScriptFile.ShotHeadNo(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 402 | return | 호출자에게 값 또는 제어를 반환합니다: return point.HeadNo; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadParameterText` · L405–410

[Drilling.File/Script/CAutomation1ScriptFile.cs:405–410](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L405-L410)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Script.CAutomation1ScriptFile.ReadParameterText(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| key | string | None | False /  |
| defaultValue | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:426–426](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L426-L426) | ReadParameterText | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:427–427](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L427-L427) | ReadParameterText | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 407 | parameters.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.TryGetValue(string, out string) |
| 407 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 407 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.TryGetValue(key, out var value) |
| 407 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(value) |
| 407 | conditional-expression | 조건에 따라 결과식을 선택합니다: parameters.TryGetValue(key, out var value) && !string.IsNullOrWhiteSpace(value) ? value : defaultValue |
| 407 | return | 호출자에게 값 또는 제어를 반환합니다: return parameters.TryGetValue(key, out var value) && !string.IsNullOrWhiteSpace(value) ? value : defaultValue; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildCoordinateListLines` · L412–448

[Drilling.File/Script/CAutomation1ScriptFile.cs:412–448](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L412-L448)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.File.Script.CAutomation1ScriptFile.BuildCoordinateListLines(Drilling.Common.Station.ST_PROCESS_MODEL, System.DateTimeOffset, System.Collections.Generic.IReadOnlyList<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>, System.Collections.Generic.IReadOnlyList<Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT>, System.Collections.Generic.IReadOnlyDictionary<int, System.Collections.Generic.List<int>>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| processModel | Drilling.Common.Station.ST_PROCESS_MODEL | None | False /  |
| createdAt | System.DateTimeOffset | None | False /  |
| activeHeads | System.Collections.Generic.IReadOnlyList<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN> | None | False /  |
| headScripts | System.Collections.Generic.IReadOnlyList<Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT> | None | False /  |
| suppressedByHead | System.Collections.Generic.IReadOnlyDictionary<int, System.Collections.Generic.List<int>> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:104–104](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L104-L104) | BuildCoordinateListLines | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 414 | new List<string> | resolved | System.Collections.Generic.List<string>.List() |
| 420 | headScripts.ToDictionary | resolved | System.Collections.Generic.Dictionary<int, Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT> System.Collections.Generic.IEnumerable<Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT>.ToDictionary<Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT, int>(System.Func<Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT, int>) |
| 421 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 422 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 423 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 424 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 425 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 426 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 426 | ReadParameterText | resolved | string Drilling.File.Script.CAutomation1ScriptFile.ReadParameterText(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, string) · Drilling.File/Script/CAutomation1ScriptFile.cs:405 |
| 427 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 427 | ReadParameterText | resolved | string Drilling.File.Script.CAutomation1ScriptFile.ReadParameterText(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, string) · Drilling.File/Script/CAutomation1ScriptFile.cs:405 |
| 433 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 433 | headScripts.Sum | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT>.Sum<Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT>(System.Func<Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT, int>) |
| 434 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 435 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 439 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 440 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 441 | suppressedByHead.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<int, System.Collections.Generic.List<int>>.TryGetValue(int, out System.Collections.Generic.List<int>) |
| 442 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 442 | string.Join | resolved | string string.Join<int>(string?, System.Collections.Generic.IEnumerable<int>) |
| 443 | AppendHeadShotList | resolved | void Drilling.File.Script.CAutomation1ScriptFile.AppendHeadShotList(System.Collections.Generic.List<string>, Drilling.Common.Station.ST_HEAD_PROCESS_PLAN) · Drilling.File/Script/CAutomation1ScriptFile.cs:1038 |
| 444 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<string>() |
| 414 | local-declaration | 지역 변수를 선언합니다: var lines = new List<string>(); |
| 414 | variable-initializer | 변수의 초기값을 지정합니다: lines = new List<string>() |
| 420 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headScripts.ToDictionary(SelectHeadNo) |
| 420 | local-declaration | 지역 변수를 선언합니다: var scriptByHead = headScripts.ToDictionary(SelectHeadNo); |
| 420 | variable-initializer | 변수의 초기값을 지정합니다: scriptByHead = headScripts.ToDictionary(SelectHeadNo) |
| 421 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add("Laser Drilling Process Coordinate List") |
| 422 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"ProcessId={processModel.ProcessId}") |
| 423 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"RecipeId={processModel.RecipeId}") |
| 424 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"GlassId={processModel.GlassId}") |
| 425 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"CreatedAt={createdAt:yyyy-MM-dd HH:mm:ss.fff zzz}") |
| 426 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"ShiftOffsetX={ReadParameterText(processModel.Parameters, "SHIFT_OFFSET_X", "0")}") |
| 426 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadParameterText(processModel.Parameters, "SHIFT_OFFSET_X", "0") |
| 427 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"ShiftOffsetY={ReadParameterText(processModel.Parameters, "SHIFT_OFFSET_Y", "0")}") |
| 427 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadParameterText(processModel.Parameters, "SHIFT_OFFSET_Y", "0") |
| 433 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"TotalShots={headScripts.Sum(SelectTotalShots)}") |
| 433 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headScripts.Sum(SelectTotalShots) |
| 434 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"HeadScriptCount={headScripts.Count}") |
| 435 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add("") |
| 436 | foreach | 컬렉션 요소를 순회합니다: foreach (var head in activeHeads) |
| 438 | local-declaration | 지역 변수를 선언합니다: var script = scriptByHead[head.HeadNo]; |
| 438 | variable-initializer | 변수의 초기값을 지정합니다: script = scriptByHead[head.HeadNo] |
| 439 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"[H{head.HeadNo:00}]") |
| 440 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"Automation={script.AutomationNo} Task={script.TaskNo} Script={script.FileName} Shots={script.TotalShots}") |
| 441 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: suppressedByHead.TryGetValue(head.HeadNo, out var suppressed) |
| 441 | if | 조건에 따라 분기합니다: if (suppressedByHead.TryGetValue(head.HeadNo, out var suppressed)) |
| 442 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add(SuppressedShotLines + string.Join(",", suppressed)) |
| 442 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(",", suppressed) |
| 443 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AppendHeadShotList(lines, head) |
| 444 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add("") |
| 447 | return | 호출자에게 값 또는 제어를 반환합니다: return lines; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildCoordinateListLines"]
 N0["L436 foreach"]
 M -->|포함| N0
 N1["L441 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectHeadNo` · L415–418

[Drilling.File/Script/CAutomation1ScriptFile.cs:415–418](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L415-L418)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int SelectHeadNo(Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| script | Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 417 | return | 호출자에게 값 또는 제어를 반환합니다: return script.HeadNo; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectTotalShots` · L428–431

[Drilling.File/Script/CAutomation1ScriptFile.cs:428–431](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L428-L431)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int SelectTotalShots(Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| script | Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 430 | return | 호출자에게 값 또는 제어를 반환합니다: return script.TotalShots; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsMofLaserEnabled` · L450–453

[Drilling.File/Script/CAutomation1ScriptFile.cs:450–453](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L450-L453)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.File.Script.CAutomation1ScriptFile.IsMofLaserEnabled(Drilling.Common.Station.ST_PROCESS_MODEL) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| model | Drilling.Common.Station.ST_PROCESS_MODEL | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:83–83](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L83-L83) | IsMofLaserEnabled | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:139–139](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L139-L139) | IsMofLaserEnabled | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 452 | ReadOnOff | resolved | bool Drilling.File.Script.CAutomation1ScriptFile.ReadOnOff(System.Collections.Generic.IReadOnlyDictionary<string, string>, bool, System.Collections.Generic.IEnumerable<string>) · Drilling.File/Script/CAutomation1ScriptFile.cs:1249 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 452 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadOnOff(model.Parameters, false, [CSettingManager.AutoRunMofLaserKey]) |
| 452 | return | 호출자에게 값 또는 제어를 반환합니다: return !model.IsAutoRun &#124;&#124; ReadOnOff(model.Parameters, false, [CSettingManager.AutoRunMofLaserKey]); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildHeadLines` · L455–651

[Drilling.File/Script/CAutomation1ScriptFile.cs:455–651](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L455-L651)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.File.Script.CAutomation1ScriptFile.BuildHeadLines(Drilling.Common.Station.ST_PROCESS_MODEL, Drilling.Common.Station.ST_HEAD_PROCESS_PLAN, System.DateTimeOffset, bool, long, bool, out System.Collections.Generic.List<int>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| processModel | Drilling.Common.Station.ST_PROCESS_MODEL | None | False /  |
| head | Drilling.Common.Station.ST_HEAD_PROCESS_PLAN | None | False /  |
| createdAt | System.DateTimeOffset | None | False /  |
| bufferedRun | bool | None | False /  |
| readyRunId | long | None | False /  |
| laserEnabled | bool | None | False /  |
| suppressedShotLines | System.Collections.Generic.List<int> | Out | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:97–97](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L97-L97) | BuildHeadLines | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 460 | new List<string> | resolved | System.Collections.Generic.List<string>.List() |
| 461 | CReviewOffsetData.Snapshot | resolved | System.Collections.Generic.IReadOnlyDictionary<string, string> Drilling.Common.Recipe.CReviewOffsetData.Snapshot(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1228 |
| 462 | ReadBool | resolved | bool Drilling.File.Script.CAutomation1ScriptFile.ReadBool(System.Collections.Generic.IReadOnlyDictionary<string, string>, bool, params string[]) · Drilling.File/Script/CAutomation1ScriptFile.cs:1311 |
| 463 | ReadText | resolved | string Drilling.File.Script.CAutomation1ScriptFile.ReadText(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, System.Collections.Generic.IEnumerable<string>) · Drilling.File/Script/CAutomation1ScriptFile.cs:1208 |
| 463 | CreateHeadKeys | resolved | System.Collections.Generic.IReadOnlyList<string> Drilling.File.Script.CAutomation1ScriptFile.CreateHeadKeys(int, params string[]) · Drilling.File/Script/CAutomation1ScriptFile.cs:1171 |
| 464 | ValidateAeroScriptAxisName | resolved | string Drilling.File.Script.CAutomation1ScriptFile.ValidateAeroScriptAxisName(string, string) · Drilling.File/Script/CAutomation1ScriptFile.cs:1421 |
| 465 | ReadText | resolved | string Drilling.File.Script.CAutomation1ScriptFile.ReadText(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, System.Collections.Generic.IEnumerable<string>) · Drilling.File/Script/CAutomation1ScriptFile.cs:1208 |
| 465 | CreateHeadKeys | resolved | System.Collections.Generic.IReadOnlyList<string> Drilling.File.Script.CAutomation1ScriptFile.CreateHeadKeys(int, params string[]) · Drilling.File/Script/CAutomation1ScriptFile.cs:1171 |
| 466 | ValidateAeroScriptAxisName | resolved | string Drilling.File.Script.CAutomation1ScriptFile.ValidateAeroScriptAxisName(string, string) · Drilling.File/Script/CAutomation1ScriptFile.cs:1421 |
| 467 | ReadText | resolved | string Drilling.File.Script.CAutomation1ScriptFile.ReadText(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, System.Collections.Generic.IEnumerable<string>) · Drilling.File/Script/CAutomation1ScriptFile.cs:1208 |
| 467 | CreateHeadKeys | resolved | System.Collections.Generic.IReadOnlyList<string> Drilling.File.Script.CAutomation1ScriptFile.CreateHeadKeys(int, params string[]) · Drilling.File/Script/CAutomation1ScriptFile.cs:1171 |
| 470 | ValidateAeroScriptAxisName | resolved | string Drilling.File.Script.CAutomation1ScriptFile.ValidateAeroScriptAxisName(string, string) · Drilling.File/Script/CAutomation1ScriptFile.cs:1421 |
| 473 | ReadText | resolved | string Drilling.File.Script.CAutomation1ScriptFile.ReadText(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, System.Collections.Generic.IEnumerable<string>) · Drilling.File/Script/CAutomation1ScriptFile.cs:1208 |
| 473 | CreateHeadKeys | resolved | System.Collections.Generic.IReadOnlyList<string> Drilling.File.Script.CAutomation1ScriptFile.CreateHeadKeys(int, params string[]) · Drilling.File/Script/CAutomation1ScriptFile.cs:1171 |
| 476 | ValidateAeroScriptAxisName | resolved | string Drilling.File.Script.CAutomation1ScriptFile.ValidateAeroScriptAxisName(string, string) · Drilling.File/Script/CAutomation1ScriptFile.cs:1421 |
| 479 | CreateEncoderScaleKeys | resolved | System.Collections.Generic.IReadOnlyList<string> Drilling.File.Script.CAutomation1ScriptFile.CreateEncoderScaleKeys(int) · Drilling.File/Script/CAutomation1ScriptFile.cs:1181 |
| 480 | ResolveParameterName | resolved | string Drilling.File.Script.CAutomation1ScriptFile.ResolveParameterName(System.Collections.Generic.IReadOnlyDictionary<string, string>, System.Collections.Generic.IEnumerable<string>, string) · Drilling.File/Script/CAutomation1ScriptFile.cs:1195 |
| 481 | ReadDouble | resolved | double Drilling.File.Script.CAutomation1ScriptFile.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, System.Collections.Generic.IEnumerable<string>) · Drilling.File/Script/CAutomation1ScriptFile.cs:1231 |
| 484 | ValidateEncoderScale | resolved | void Drilling.File.Script.CAutomation1ScriptFile.ValidateEncoderScale(string, double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1405 |
| 487 | ReadOnOff | resolved | bool Drilling.File.Script.CAutomation1ScriptFile.ReadOnOff(System.Collections.Generic.IReadOnlyDictionary<string, string>, bool, System.Collections.Generic.IEnumerable<string>) · Drilling.File/Script/CAutomation1ScriptFile.cs:1249 |
| 487 | CreateEncoderFeedbackFlipKeys | resolved | System.Collections.Generic.IReadOnlyList<string> Drilling.File.Script.CAutomation1ScriptFile.CreateEncoderFeedbackFlipKeys(int) · Drilling.File/Script/CAutomation1ScriptFile.cs:1188 |
| 488 | ResolveCoordinatedRampRate | resolved | double Drilling.File.Script.CAutomation1ScriptFile.ResolveCoordinatedRampRate(double, double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1131 |
| 489 | ReadInt | resolved | int Drilling.File.Script.CAutomation1ScriptFile.ReadInt(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, params string[]) · Drilling.File/Script/CAutomation1ScriptFile.cs:1288 |
| 490 | ReadInt | resolved | int Drilling.File.Script.CAutomation1ScriptFile.ReadInt(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, params string[]) · Drilling.File/Script/CAutomation1ScriptFile.cs:1288 |
| 491 | ReadDelaySeconds | resolved | double Drilling.File.Script.CAutomation1ScriptFile.ReadDelaySeconds(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.File/Script/CAutomation1ScriptFile.cs:1151 |
| 492 | ReadDouble | resolved | double Drilling.File.Script.CAutomation1ScriptFile.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.File/Script/CAutomation1ScriptFile.cs:1226 |
| 493 | CalculateLaserPeriod | resolved | double Drilling.File.Script.CAutomation1ScriptFile.CalculateLaserPeriod(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1105 |
| 494 | CalculateShotDelaySeconds | resolved | double Drilling.File.Script.CAutomation1ScriptFile.CalculateShotDelaySeconds(int, double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1110 |
| 495 | ReadDouble | resolved | double Drilling.File.Script.CAutomation1ScriptFile.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, System.Collections.Generic.IEnumerable<string>) · Drilling.File/Script/CAutomation1ScriptFile.cs:1231 |
| 495 | CreateHeadKeys | resolved | System.Collections.Generic.IReadOnlyList<string> Drilling.File.Script.CAutomation1ScriptFile.CreateHeadKeys(int, params string[]) · Drilling.File/Script/CAutomation1ScriptFile.cs:1171 |
| 496 | ReadDouble | resolved | double Drilling.File.Script.CAutomation1ScriptFile.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, System.Collections.Generic.IEnumerable<string>) · Drilling.File/Script/CAutomation1ScriptFile.cs:1231 |
| 496 | CreateHeadKeys | resolved | System.Collections.Generic.IReadOnlyList<string> Drilling.File.Script.CAutomation1ScriptFile.CreateHeadKeys(int, params string[]) · Drilling.File/Script/CAutomation1ScriptFile.cs:1171 |
| 497 | ReadBool | resolved | bool Drilling.File.Script.CAutomation1ScriptFile.ReadBool(System.Collections.Generic.IReadOnlyDictionary<string, string>, bool, params string[]) · Drilling.File/Script/CAutomation1ScriptFile.cs:1311 |
| 498 | Math.Abs | resolved | double System.Math.Abs(double) |
| 498 | ReadDouble | resolved | double Drilling.File.Script.CAutomation1ScriptFile.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.File/Script/CAutomation1ScriptFile.cs:1226 |
| 499 | ResolveMachiningAxis | resolved | Drilling.File.Script.CAutomation1ScriptFile.EN_SCRIPT_FOLLOW_AXIS Drilling.File.Script.CAutomation1ScriptFile.ResolveMachiningAxis(System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>, bool) · Drilling.File/Script/CAutomation1ScriptFile.cs:653 |
| 500 | ReadHeadScanFieldHalfWidth | resolved | double Drilling.File.Script.CAutomation1ScriptFile.ReadHeadScanFieldHalfWidth(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.File/Script/CAutomation1ScriptFile.cs:761 |
| 501 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 502 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 503 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 504 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 505 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 506 | CMofReadiness.VariableIndex | resolved | int Drilling.Common.Automation.CMofReadiness.VariableIndex(int) · Drilling.Common/Automation/CAutomationManager.cs:1828 |
| 507 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 507 | readyRunId.ToString | resolved | string long.ToString(System.IFormatProvider?) |
| 508 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 509 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 510 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 510 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 510 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 513 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 513 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 518 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 523 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 526 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 527 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 528 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 529 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 530 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 531 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 532 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 535 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 536 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 537 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 540 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 541 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 544 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 547 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 547 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 547 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 548 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 549 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 549 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 550 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 550 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 551 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 552 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 552 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 553 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 553 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 553 | ToAutomationSpeed | resolved | double Drilling.File.Script.CAutomation1ScriptFile.ToAutomationSpeed(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1146 |
| 554 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 554 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 554 | ToAutomationSpeed | resolved | double Drilling.File.Script.CAutomation1ScriptFile.ToAutomationSpeed(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1146 |
| 555 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 555 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 555 | ToAutomationSpeed | resolved | double Drilling.File.Script.CAutomation1ScriptFile.ToAutomationSpeed(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1146 |
| 558 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 563 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 564 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 564 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 566 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 566 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 567 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 567 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 568 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 568 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 569 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 569 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 571 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 571 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 572 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 573 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 578 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 579 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 579 | readyRunId.ToString | resolved | string long.ToString(System.IFormatProvider?) |
| 581 | AppendStartFollowMoves | resolved | void Drilling.File.Script.CAutomation1ScriptFile.AppendStartFollowMoves(System.Collections.Generic.List<string>, System.Collections.Generic.IReadOnlyDictionary<string, string>, Drilling.Common.Station.ST_HEAD_PROCESS_PLAN, string, string, string, double, bool) · Drilling.File/Script/CAutomation1ScriptFile.cs:909 |
| 583 | CRecipeShotMaskingPlan.Build | resolved | Drilling.Common.Recipe.CRecipeShotMaskingPlan Drilling.Common.Recipe.CRecipeShotMaskingPlan.Build(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:879 |
| 588 | ReadScriptScannerY | resolved | double Drilling.File.Script.CAutomation1ScriptFile.ReadScriptScannerY(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, bool) · Drilling.File/Script/CAutomation1ScriptFile.cs:782 |
| 591 | AppendFollowTransitionMoves | resolved | void Drilling.File.Script.CAutomation1ScriptFile.AppendFollowTransitionMoves(System.Collections.Generic.List<string>, System.Collections.Generic.IReadOnlyDictionary<string, string>, Drilling.Common.Station.ST_HEAD_PROCESS_PLAN, string, string, string, bool, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT) · Drilling.File/Script/CAutomation1ScriptFile.cs:957 |
| 594 | IsScanLineFirstShot | resolved | bool Drilling.File.Script.CAutomation1ScriptFile.IsScanLineFirstShot(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT?, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT) · Drilling.File/Script/CAutomation1ScriptFile.cs:694 |
| 596 | FindNextPointInSameScanLine | resolved | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT? Drilling.File.Script.CAutomation1ScriptFile.FindNextPointInSameScanLine(System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>, int, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT) · Drilling.File/Script/CAutomation1ScriptFile.cs:704 |
| 597 | ResolveLineMachiningAxis | resolved | Drilling.File.Script.CAutomation1ScriptFile.EN_SCRIPT_FOLLOW_AXIS Drilling.File.Script.CAutomation1ScriptFile.ResolveLineMachiningAxis(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT?, Drilling.File.Script.CAutomation1ScriptFile.EN_SCRIPT_FOLLOW_AXIS, bool) · Drilling.File/Script/CAutomation1ScriptFile.cs:677 |
| 598 | AppendLinePreApproachMove | resolved | void Drilling.File.Script.CAutomation1ScriptFile.AppendLinePreApproachMove(System.Collections.Generic.List<string>, string, string, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT?, Drilling.File.Script.CAutomation1ScriptFile.EN_SCRIPT_FOLLOW_AXIS, double, double, bool) · Drilling.File/Script/CAutomation1ScriptFile.cs:721 |
| 601 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 601 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 601 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 604 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 608 | AppendEncoderWait | resolved | void Drilling.File.Script.CAutomation1ScriptFile.AppendEncoderWait(System.Collections.Generic.List<string>, string, double, bool) · Drilling.File/Script/CAutomation1ScriptFile.cs:1026 |
| 611 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 611 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 614 | maskingPlan.EvaluateShot | resolved | Drilling.Common.Recipe.ST_RECIPE_SHOT_MASKING_RESULT Drilling.Common.Recipe.CRecipeShotMaskingPlan.EvaluateShot(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:919 |
| 617 | AppendSingleAxisMoveDelay | resolved | void Drilling.File.Script.CAutomation1ScriptFile.AppendSingleAxisMoveDelay(System.Collections.Generic.List<string>, string, double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1121 |
| 619 | suppressedShotLines.Add | resolved | void System.Collections.Generic.List<int>.Add(int) |
| 620 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 621 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 621 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 622 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 623 | AppendSingleAxisMoveDelay | resolved | void Drilling.File.Script.CAutomation1ScriptFile.AppendSingleAxisMoveDelay(System.Collections.Generic.List<string>, string, double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1121 |
| 632 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 633 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 635 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 636 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 637 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 640 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 643 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 647 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 459 | assignment | 값을 대상에 대입합니다: suppressedShotLines = [] |
| 460 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<string>() |
| 460 | local-declaration | 지역 변수를 선언합니다: var lines = new List<string>(); |
| 460 | variable-initializer | 변수의 초기값을 지정합니다: lines = new List<string>() |
| 461 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.Snapshot(processModel.Parameters) |
| 461 | local-declaration | 지역 변수를 선언합니다: var common = CReviewOffsetData.Snapshot(processModel.Parameters); |
| 461 | variable-initializer | 변수의 초기값을 지정합니다: common = CReviewOffsetData.Snapshot(processModel.Parameters) |
| 462 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadBool(common, false, Automation1SimulatorUseKey) |
| 462 | local-declaration | 지역 변수를 선언합니다: var simulatorMode = ReadBool(common, false, Automation1SimulatorUseKey); |
| 462 | variable-initializer | 변수의 초기값을 지정합니다: simulatorMode = ReadBool(common, false, Automation1SimulatorUseKey) |
| 463 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadText(common, "GX", CreateHeadKeys(head.HeadNo, "X_AXIS")) |
| 463 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateHeadKeys(head.HeadNo, "X_AXIS") |
| 463 | local-declaration | 지역 변수를 선언합니다: var xAxis = ReadText(common, "GX", CreateHeadKeys(head.HeadNo, "X_AXIS")); |
| 463 | variable-initializer | 변수의 초기값을 지정합니다: xAxis = ReadText(common, "GX", CreateHeadKeys(head.HeadNo, "X_AXIS")) |
| 464 | assignment | 값을 대상에 대입합니다: xAxis = ValidateAeroScriptAxisName("X_AXIS", xAxis) |
| 464 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateAeroScriptAxisName("X_AXIS", xAxis) |
| 465 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadText(common, "GY", CreateHeadKeys(head.HeadNo, "Y_AXIS")) |
| 465 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateHeadKeys(head.HeadNo, "Y_AXIS") |
| 465 | local-declaration | 지역 변수를 선언합니다: var yAxis = ReadText(common, "GY", CreateHeadKeys(head.HeadNo, "Y_AXIS")); |
| 465 | variable-initializer | 변수의 초기값을 지정합니다: yAxis = ReadText(common, "GY", CreateHeadKeys(head.HeadNo, "Y_AXIS")) |
| 466 | assignment | 값을 대상에 대입합니다: yAxis = ValidateAeroScriptAxisName("Y_AXIS", yAxis) |
| 466 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateAeroScriptAxisName("Y_AXIS", yAxis) |
| 467 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadText(common, xAxis, CreateHeadKeys(head.HeadNo, "LASER_AXIS")) |
| 467 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateHeadKeys(head.HeadNo, "LASER_AXIS") |
| 467 | local-declaration | 지역 변수를 선언합니다: var laserAxis = ReadText(common, xAxis, CreateHeadKeys(head.HeadNo, "LASER_AXIS")); |
| 467 | variable-initializer | 변수의 초기값을 지정합니다: laserAxis = ReadText(common, xAxis, CreateHeadKeys(head.HeadNo, "LASER_AXIS")) |
| 468 | if | 조건에 따라 분기합니다: if (!simulatorMode) |
| 470 | assignment | 값을 대상에 대입합니다: laserAxis = ValidateAeroScriptAxisName("LASER_AXIS", laserAxis) |
| 470 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateAeroScriptAxisName("LASER_AXIS", laserAxis) |
| 473 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadText(common, xAxis, CreateHeadKeys(head.HeadNo, "ENCODER_AXIS")) |
| 473 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateHeadKeys(head.HeadNo, "ENCODER_AXIS") |
| 473 | local-declaration | 지역 변수를 선언합니다: var encoderAxis = ReadText(common, xAxis, CreateHeadKeys(head.HeadNo, "ENCODER_AXIS")); |
| 473 | variable-initializer | 변수의 초기값을 지정합니다: encoderAxis = ReadText(common, xAxis, CreateHeadKeys(head.HeadNo, "ENCODER_AXIS")) |
| 474 | if | 조건에 따라 분기합니다: if (!simulatorMode) |
| 476 | assignment | 값을 대상에 대입합니다: encoderAxis = ValidateAeroScriptAxisName("ENCODER_AXIS", encoderAxis) |
| 476 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateAeroScriptAxisName("ENCODER_AXIS", encoderAxis) |
| 479 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateEncoderScaleKeys(head.HeadNo) |
| 479 | local-declaration | 지역 변수를 선언합니다: var encoderScaleKeys = CreateEncoderScaleKeys(head.HeadNo); |
| 479 | variable-initializer | 변수의 초기값을 지정합니다: encoderScaleKeys = CreateEncoderScaleKeys(head.HeadNo) |
| 480 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResolveParameterName(common, encoderScaleKeys, $"H{head.HeadNo:00}_ENCODER_SCALE") |
| 480 | local-declaration | 지역 변수를 선언합니다: var encoderScaleName = ResolveParameterName(common, encoderScaleKeys, $"H{head.HeadNo:00}_ENCODER_SCALE"); |
| 480 | variable-initializer | 변수의 초기값을 지정합니다: encoderScaleName = ResolveParameterName(common, encoderScaleKeys, $"H{head.HeadNo:00}_ENCODER_SCALE") |
| 481 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(common, 16000.0, encoderScaleKeys) |
| 481 | local-declaration | 지역 변수를 선언합니다: var encoderScale = ReadDouble(common, 16000.0, encoderScaleKeys); |
| 481 | variable-initializer | 변수의 초기값을 지정합니다: encoderScale = ReadDouble(common, 16000.0, encoderScaleKeys) |
| 482 | if | 조건에 따라 분기합니다: if (!simulatorMode) |
| 484 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateEncoderScale(encoderScaleName, encoderScale) |
| 487 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadOnOff(common, false, CreateEncoderFeedbackFlipKeys(head.HeadNo)) |
| 487 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateEncoderFeedbackFlipKeys(head.HeadNo) |
| 487 | local-declaration | 지역 변수를 선언합니다: var encoderFeedbackFlip = ReadOnOff(common, false, CreateEncoderFeedbackFlipKeys(head.HeadNo)); |
| 487 | variable-initializer | 변수의 초기값을 지정합니다: encoderFeedbackFlip = ReadOnOff(common, false, CreateEncoderFeedbackFlipKeys(head.HeadNo)) |
| 488 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResolveCoordinatedRampRate(head.ScannerXRampRate, head.ScannerYRampRate) |
| 488 | local-declaration | 지역 변수를 선언합니다: var scannerCoordinatedRampRate = ResolveCoordinatedRampRate(head.ScannerXRampRate, head.ScannerYRampRate); |
| 488 | variable-initializer | 변수의 초기값을 지정합니다: scannerCoordinatedRampRate = ResolveCoordinatedRampRate(head.ScannerXRampRate, head.ScannerYRampRate) |
| 489 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(common, 100, "SCAN_MOTION_UPDATE_RATE") |
| 489 | local-declaration | 지역 변수를 선언합니다: var motionUpdateRate = ReadInt(common, 100, "SCAN_MOTION_UPDATE_RATE"); |
| 489 | variable-initializer | 변수의 초기값을 지정합니다: motionUpdateRate = ReadInt(common, 100, "SCAN_MOTION_UPDATE_RATE") |
| 490 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(common, 110, "SCAN_EXECUTE_NUM_LINES") |
| 490 | local-declaration | 지역 변수를 선언합니다: var executeLineCount = ReadInt(common, 110, "SCAN_EXECUTE_NUM_LINES"); |
| 490 | variable-initializer | 변수의 초기값을 지정합니다: executeLineCount = ReadInt(common, 110, "SCAN_EXECUTE_NUM_LINES") |
| 491 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDelaySeconds(common, 0.0, "PROCESS_SETTLING_TIME_MS") |
| 491 | local-declaration | 지역 변수를 선언합니다: var settlingDelaySeconds = ReadDelaySeconds(common, 0.0, "PROCESS_SETTLING_TIME_MS"); |
| 491 | variable-initializer | 변수의 초기값을 지정합니다: settlingDelaySeconds = ReadDelaySeconds(common, 0.0, "PROCESS_SETTLING_TIME_MS") |
| 492 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(common, 10.0, "LASER_OUTPUT_RATE") |
| 492 | local-declaration | 지역 변수를 선언합니다: var laserOutputRate = ReadDouble(common, 10.0, "LASER_OUTPUT_RATE"); |
| 492 | variable-initializer | 변수의 초기값을 지정합니다: laserOutputRate = ReadDouble(common, 10.0, "LASER_OUTPUT_RATE") |
| 493 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CalculateLaserPeriod(head.FrequencyKhz) |
| 493 | local-declaration | 지역 변수를 선언합니다: var laserOutputPeriodUsec = CalculateLaserPeriod(head.FrequencyKhz); |
| 493 | variable-initializer | 변수의 초기값을 지정합니다: laserOutputPeriodUsec = CalculateLaserPeriod(head.FrequencyKhz) |
| 494 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CalculateShotDelaySeconds(head.ShotCount, head.FrequencyKhz) |
| 494 | local-declaration | 지역 변수를 선언합니다: var shotDelaySeconds = CalculateShotDelaySeconds(head.ShotCount, head.FrequencyKhz); |
| 494 | variable-initializer | 변수의 초기값을 지정합니다: shotDelaySeconds = CalculateShotDelaySeconds(head.ShotCount, head.FrequencyKhz) |
| 495 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(common, 0.8, CreateHeadKeys(head.HeadNo, "LASER_ON_DELAY")) |
| 495 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateHeadKeys(head.HeadNo, "LASER_ON_DELAY") |
| 495 | local-declaration | 지역 변수를 선언합니다: var laserOnDelayMsec = ReadDouble(common, 0.8, CreateHeadKeys(head.HeadNo, "LASER_ON_DELAY")); |
| 495 | variable-initializer | 변수의 초기값을 지정합니다: laserOnDelayMsec = ReadDouble(common, 0.8, CreateHeadKeys(head.HeadNo, "LASER_ON_DELAY")) |
| 496 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(common, 0.2, CreateHeadKeys(head.HeadNo, "LASER_OFF_DELAY")) |
| 496 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateHeadKeys(head.HeadNo, "LASER_OFF_DELAY") |
| 496 | local-declaration | 지역 변수를 선언합니다: var laserOffDelayMsec = ReadDouble(common, 0.2, CreateHeadKeys(head.HeadNo, "LASER_OFF_DELAY")); |
| 496 | variable-initializer | 변수의 초기값을 지정합니다: laserOffDelayMsec = ReadDouble(common, 0.2, CreateHeadKeys(head.HeadNo, "LASER_OFF_DELAY")) |
| 497 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadBool(common, false, "SCAN_LINE_PRE_APPROACH_USE") |
| 497 | local-declaration | 지역 변수를 선언합니다: var linePreApproachUse = ReadBool(common, false, "SCAN_LINE_PRE_APPROACH_USE"); |
| 497 | variable-initializer | 변수의 초기값을 지정합니다: linePreApproachUse = ReadBool(common, false, "SCAN_LINE_PRE_APPROACH_USE") |
| 498 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(ReadDouble(common, 0.0, "SCAN_LINE_PRE_APPROACH_DISTANCE")) |
| 498 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(common, 0.0, "SCAN_LINE_PRE_APPROACH_DISTANCE") |
| 498 | local-declaration | 지역 변수를 선언합니다: var linePreApproachDistance = Math.Abs(ReadDouble(common, 0.0, "SCAN_LINE_PRE_APPROACH_DISTANCE")); |
| 498 | variable-initializer | 변수의 초기값을 지정합니다: linePreApproachDistance = Math.Abs(ReadDouble(common, 0.0, "SCAN_LINE_PRE_APPROACH_DISTANCE")) |
| 499 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResolveMachiningAxis(head.Shots, simulatorMode) |
| 499 | local-declaration | 지역 변수를 선언합니다: var linePreApproachDefaultAxis = ResolveMachiningAxis(head.Shots, simulatorMode); |
| 499 | variable-initializer | 변수의 초기값을 지정합니다: linePreApproachDefaultAxis = ResolveMachiningAxis(head.Shots, simulatorMode) |
| 500 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadHeadScanFieldHalfWidth(common, head.HeadNo) |
| 500 | local-declaration | 지역 변수를 선언합니다: var linePreApproachLimit = ReadHeadScanFieldHalfWidth(common, head.HeadNo); |
| 500 | variable-initializer | 변수의 초기값을 지정합니다: linePreApproachLimit = ReadHeadScanFieldHalfWidth(common, head.HeadNo) |
| 501 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add("// Laser Drilling Automation1 head process script") |
| 502 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"// ProcessId={processModel.ProcessId}") |
| 503 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"// RecipeId={processModel.RecipeId}") |
| 504 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"// Head=H{head.HeadNo:00}") |
| 505 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"// Task={head.TaskNo}") |
| 506 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CMofReadiness.VariableIndex(head.TaskNo) |
| 506 | local-declaration | 지역 변수를 선언합니다: var readyIndex = CMofReadiness.VariableIndex(head.TaskNo); |
| 506 | variable-initializer | 변수의 초기값을 지정합니다: readyIndex = CMofReadiness.VariableIndex(head.TaskNo) |
| 507 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"// MOF Ready: GlobalInteger[{readyIndex}], RunId={readyRunId.ToString(CultureInfo.InvariantCulture)}") |
| 507 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: readyRunId.ToString(CultureInfo.InvariantCulture) |
| 508 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"// CreatedAt={createdAt:yyyy-MM-dd HH:mm:ss.fff zzz}") |
| 509 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"// EncoderFeedbackFlip={(encoderFeedbackFlip ? "ON" : "OFF")}") |
| 509 | conditional-expression | 조건에 따라 결과식을 선택합니다: encoderFeedbackFlip ? "ON" : "OFF" |
| 510 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"// LaserOnDelay={Format(laserOnDelayMsec)} msec LaserOffDelay={Format(laserOffDelayMsec)} msec") |
| 510 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(laserOnDelayMsec) |
| 510 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(laserOffDelayMsec) |
| 511 | if | 조건에 따라 분기합니다: if (linePreApproachUse && linePreApproachDistance > 0.000001) |
| 513 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"// ScanLinePreApproach=ON Distance={Format(linePreApproachDistance)} mm") |
| 513 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(linePreApproachDistance) |
| 516 | if | 조건에 따라 분기합니다: if (simulatorMode) |
| 518 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add(SimulatorHeader) |
| 521 | if | 조건에 따라 분기합니다: if (!bufferedRun) |
| 523 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add("program") |
| 526 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"$iglobal[{readyIndex}] = 0") |
| 527 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add("IfovOff()") |
| 528 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add("SetupTaskDistanceUnits(DistanceUnits.Primary)") |
| 529 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add("SetupTaskTimeUnits(TimeUnits.Seconds)") |
| 530 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add("VelocityBlendingOff()") |
| 531 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add("SetupTaskWaitMode(WaitMode.Auto)") |
| 532 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add("SetupTaskTargetMode(TargetMode.Absolute)") |
| 533 | if | 조건에 따라 분기합니다: if (!simulatorMode) |
| 535 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"GalvoConfigureLaserOutputPeriod({laserAxis}, 0)") |
| 536 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"GalvoConfigureLaser1PulseWidth({laserAxis}, 0)") |
| 537 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"GalvoConfigureLaserMode({laserAxis}, 0)") |
| 540 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"ParameterSetTaskValue(TaskGetIndex(), TaskParameter.MotionUpdateRate, {motionUpdateRate})") |
| 541 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"ParameterSetTaskValue(TaskGetIndex(), TaskParameter.ExecuteNumLines, {executeLineCount})") |
| 542 | if | 조건에 따라 분기합니다: if (!simulatorMode) |
| 544 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"PsoReset({laserAxis})") |
| 547 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"SetupCoordinatedAccelLimit({Format(head.ScannerAccLimit)},{Format(head.ScannerAccLimit)})") |
| 547 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(head.ScannerAccLimit) |
| 547 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(head.ScannerAccLimit) |
| 548 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"SetupAxisRampType([{xAxis},{yAxis}], RampType.Sine)") |
| 549 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"SetupAxisRampValue([{xAxis}], RampMode.Rate, {Format(head.ScannerXRampRate)})") |
| 549 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(head.ScannerXRampRate) |
| 550 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"SetupAxisRampValue([{yAxis}], RampMode.Rate, {Format(head.ScannerYRampRate)})") |
| 550 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(head.ScannerYRampRate) |
| 551 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add("SetupCoordinatedRampType(RampType.Sine)") |
| 552 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"SetupCoordinatedRampValue(RampMode.Rate,{Format(scannerCoordinatedRampRate)})") |
| 552 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(scannerCoordinatedRampRate) |
| 553 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"SetupCoordinatedSpeed({Format(ToAutomationSpeed(head.MarkSpeed))})") |
| 553 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(ToAutomationSpeed(head.MarkSpeed)) |
| 553 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToAutomationSpeed(head.MarkSpeed) |
| 554 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"SetupAxisSpeed({xAxis}, {Format(ToAutomationSpeed(head.JumpSpeed))})") |
| 554 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(ToAutomationSpeed(head.JumpSpeed)) |
| 554 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToAutomationSpeed(head.JumpSpeed) |
| 555 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"SetupAxisSpeed({yAxis}, {Format(ToAutomationSpeed(head.JumpSpeed))})") |
| 555 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(ToAutomationSpeed(head.JumpSpeed)) |
| 555 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToAutomationSpeed(head.JumpSpeed) |
| 558 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"MoveRapid([{xAxis},{yAxis}], [0,0])") |
| 559 | if | 조건에 따라 분기합니다: if (!simulatorMode) |
| 563 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"DriveSetAuxiliaryFeedback({encoderAxis}, 0)") |
| 564 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"MoveDelay([{xAxis},{yAxis}], {Format(MofSetupDelayMsec)})") |
| 564 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(MofSetupDelayMsec) |
| 566 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"GalvoEncoderScaleFactorSet({encoderAxis}, ParameterGetAxisValue({encoderAxis}, AxisParameter.CountsPerUnit) / {Format(encoderScale)})") |
| 566 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(encoderScale) |
| 567 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"MoveDelay([{xAxis},{yAxis}], {Format(MofSetupDelayMsec)})") |
| 567 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(MofSetupDelayMsec) |
| 568 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"GalvoConfigureLaserOutputPeriod({laserAxis}, {Format(laserOutputPeriodUsec)})") |
| 568 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(laserOutputPeriodUsec) |
| 569 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"AnalogOutputSet({laserAxis}, 0, {Format(laserOutputRate)})") |
| 569 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(laserOutputRate) |
| 571 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"GalvoConfigureLaser1PulseWidth({laserAxis}, {Format(laserOutputPeriodUsec)})") |
| 571 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(laserOutputPeriodUsec) |
| 572 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"GalvoConfigureLaserDelays({laserAxis}, 0.000, 0.000)") |
| 573 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"GalvoConfigureLaserMode({laserAxis}, 0)") |
| 578 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"WaitForMotionDone([{xAxis},{yAxis}])") |
| 579 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"$iglobal[{readyIndex}] = {readyRunId.ToString(CultureInfo.InvariantCulture)}") |
| 579 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: readyRunId.ToString(CultureInfo.InvariantCulture) |
| 580 | if | 조건에 따라 분기합니다: if (!simulatorMode) |
| 581 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AppendStartFollowMoves(lines, common, head, xAxis, yAxis, encoderAxis, encoderScale, encoderFeedbackFlip) |
| 583 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeShotMaskingPlan.Build(common) |
| 583 | local-declaration | 지역 변수를 선언합니다: var maskingPlan = CRecipeShotMaskingPlan.Build(common); |
| 583 | variable-initializer | 변수의 초기값을 지정합니다: maskingPlan = CRecipeShotMaskingPlan.Build(common) |
| 584 | local-declaration | 지역 변수를 선언합니다: ST_HEAD_SHOT_POINT? previousPoint = null; |
| 584 | variable-initializer | 변수의 초기값을 지정합니다: previousPoint = null |
| 585 | variable-initializer | 변수의 초기값을 지정합니다: index = 0 |
| 585 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 0; index < head.Shots.Count; index++) |
| 587 | local-declaration | 지역 변수를 선언합니다: var point = head.Shots[index]; |
| 587 | variable-initializer | 변수의 초기값을 지정합니다: point = head.Shots[index] |
| 588 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadScriptScannerY(point, simulatorMode) |
| 588 | local-declaration | 지역 변수를 선언합니다: var scannerGy = ReadScriptScannerY(point, simulatorMode); |
| 588 | variable-initializer | 변수의 초기값을 지정합니다: scannerGy = ReadScriptScannerY(point, simulatorMode) |
| 589 | if | 조건에 따라 분기합니다: if (!simulatorMode && previousPoint is not null) |
| 591 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AppendFollowTransitionMoves(lines, common, head, xAxis, yAxis, encoderAxis, encoderFeedbackFlip, previousPoint, point) |
| 594 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsScanLineFirstShot(previousPoint, point) |
| 594 | if | 조건에 따라 분기합니다: if (linePreApproachUse && linePreApproachDistance > 0.000001 && IsScanLineFirstShot(previousPoint, point)) |
| 596 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FindNextPointInSameScanLine(head.Shots, index, point) |
| 596 | local-declaration | 지역 변수를 선언합니다: var nextPoint = FindNextPointInSameScanLine(head.Shots, index, point); |
| 596 | variable-initializer | 변수의 초기값을 지정합니다: nextPoint = FindNextPointInSameScanLine(head.Shots, index, point) |
| 597 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResolveLineMachiningAxis(point, nextPoint, linePreApproachDefaultAxis, simulatorMode) |
| 597 | local-declaration | 지역 변수를 선언합니다: var linePreApproachAxis = ResolveLineMachiningAxis(point, nextPoint, linePreApproachDefaultAxis, simulatorMode); |
| 597 | variable-initializer | 변수의 초기값을 지정합니다: linePreApproachAxis = ResolveLineMachiningAxis(point, nextPoint, linePreApproachDefaultAxis, simulatorMode) |
| 598 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AppendLinePreApproachMove(lines, xAxis, yAxis, point, nextPoint, linePreApproachAxis, linePreApproachDistance, linePreApproachLimit, simulatorMode) |
| 601 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"MoveRapid([{xAxis},{yAxis}], [{Format(point.ScannerGx)},{Format(scannerGy)}])") |
| 601 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(point.ScannerGx) |
| 601 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(scannerGy) |
| 602 | if | 조건에 따라 분기합니다: if (simulatorMode) |
| 604 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"wait(false, {Automation1SimulatorWaitMilliseconds})") |
| 606 | else | 앞 조건이 거짓인 경로입니다: else |
| 608 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AppendEncoderWait(lines, encoderAxis, point.EncoderWaitPosition, encoderFeedbackFlip) |
| 609 | if | 조건에 따라 분기합니다: if (settlingDelaySeconds > 0.0) |
| 611 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"MoveDelay([{xAxis},{yAxis}], {Format(settlingDelaySeconds)})") |
| 611 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(settlingDelaySeconds) |
| 614 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: maskingPlan.EvaluateShot(point) |
| 614 | local-declaration | 지역 변수를 선언합니다: var maskingState = maskingPlan.EvaluateShot(point); |
| 614 | variable-initializer | 변수의 초기값을 지정합니다: maskingState = maskingPlan.EvaluateShot(point) |
| 615 | if | 조건에 따라 분기합니다: if (!maskingState.ShouldSkipLaser) |
| 617 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AppendSingleAxisMoveDelay(lines, xAxis, laserOnDelayMsec) |
| 619 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: suppressedShotLines.Add(lines.Count + 1) |
| 619 | if | 조건에 따라 분기합니다: if (!laserEnabled) |
| 620 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"GalvoLaserOutput({laserAxis},GalvoLaser.{(laserEnabled ? "On" : "Off")})") |
| 620 | conditional-expression | 조건에 따라 결과식을 선택합니다: laserEnabled ? "On" : "Off" |
| 621 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"MoveDelay([{xAxis},{yAxis}], {Format(shotDelaySeconds)})") |
| 621 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(shotDelaySeconds) |
| 622 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"GalvoLaserOutput({laserAxis},GalvoLaser.Off)") |
| 623 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AppendSingleAxisMoveDelay(lines, xAxis, laserOffDelayMsec) |
| 627 | assignment | 값을 대상에 대입합니다: previousPoint = point |
| 630 | if | 조건에 따라 분기합니다: if (!simulatorMode) |
| 632 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"MoveDelay([{xAxis},{yAxis}], 0.001)") |
| 633 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"GalvoLaserOutput({laserAxis},GalvoLaser.Off)") |
| 635 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"GalvoEncoderScaleFactorSet({encoderAxis}, 0)") |
| 636 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"GalvoEncoderScaleFactorSet({xAxis}, 0)") |
| 637 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"GalvoEncoderScaleFactorSet({yAxis}, 0)") |
| 640 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"MoveRapid([{xAxis},{yAxis}], [0,0])") |
| 641 | if | 조건에 따라 분기합니다: if (bufferedRun) |
| 643 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add("CommandQueueStop()") |
| 645 | else | 앞 조건이 거짓인 경로입니다: else |
| 647 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add("end") |
| 650 | return | 호출자에게 값 또는 제어를 반환합니다: return lines; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildHeadLines"]
 N0["L468 if"]
 M -->|포함| N0
 N1["L474 if"]
 M -->|포함| N1
 N2["L482 if"]
 M -->|포함| N2
 N3["L511 if"]
 M -->|포함| N3
 N4["L516 if"]
 M -->|포함| N4
 N5["L521 if"]
 M -->|포함| N5
 N6["L533 if"]
 M -->|포함| N6
 N7["L542 if"]
 M -->|포함| N7
 N8["L559 if"]
 M -->|포함| N8
 N9["L580 if"]
 M -->|포함| N9
 N10["L585 for"]
 M -->|포함| N10
 N11["L589 if"]
 N10 -->|포함| N11
 N12["L594 if"]
 N10 -->|포함| N12
 N13["L602 if"]
 N10 -->|포함| N13
 N14["L606 else"]
 N13 -->|포함| N14
 N15["L609 if"]
 N14 -->|포함| N15
 N16["L615 if"]
 N14 -->|포함| N16
 N17["L619 if"]
 N16 -->|포함| N17
 N18["L630 if"]
 M -->|포함| N18
 N19["L641 if"]
 M -->|포함| N19
 N20["L645 else"]
 N19 -->|포함| N20
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResolveMachiningAxis` · L653–675

[Drilling.File/Script/CAutomation1ScriptFile.cs:653–675](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L653-L675)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.File.Script.CAutomation1ScriptFile.EN_SCRIPT_FOLLOW_AXIS Drilling.File.Script.CAutomation1ScriptFile.ResolveMachiningAxis(System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>, bool) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.File.Script.CAutomation1ScriptFile.EN_SCRIPT_FOLLOW_AXIS |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| shots | System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT> | None | False /  |
| simulatorMode | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:499–499](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L499-L499) | ResolveMachiningAxis | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 662 | ReadScriptScannerY | resolved | double Drilling.File.Script.CAutomation1ScriptFile.ReadScriptScannerY(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, bool) · Drilling.File/Script/CAutomation1ScriptFile.cs:782 |
| 663 | ReadScriptScannerY | resolved | double Drilling.File.Script.CAutomation1ScriptFile.ReadScriptScannerY(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, bool) · Drilling.File/Script/CAutomation1ScriptFile.cs:782 |
| 667 | ReadScriptScannerY | resolved | double Drilling.File.Script.CAutomation1ScriptFile.ReadScriptScannerY(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, bool) · Drilling.File/Script/CAutomation1ScriptFile.cs:782 |
| 668 | Math.Min | resolved | double System.Math.Min(double, double) |
| 669 | Math.Max | resolved | double System.Math.Max(double, double) |
| 670 | Math.Min | resolved | double System.Math.Min(double, double) |
| 671 | Math.Max | resolved | double System.Math.Max(double, double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 655 | if | 조건에 따라 분기합니다: if (shots.Count <= 1) |
| 657 | return | 호출자에게 값 또는 제어를 반환합니다: return EN_SCRIPT_FOLLOW_AXIS.X; |
| 660 | local-declaration | 지역 변수를 선언합니다: var minGx = shots[0].ScannerGx; |
| 660 | variable-initializer | 변수의 초기값을 지정합니다: minGx = shots[0].ScannerGx |
| 661 | local-declaration | 지역 변수를 선언합니다: var maxGx = shots[0].ScannerGx; |
| 661 | variable-initializer | 변수의 초기값을 지정합니다: maxGx = shots[0].ScannerGx |
| 662 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadScriptScannerY(shots[0], simulatorMode) |
| 662 | local-declaration | 지역 변수를 선언합니다: var minGy = ReadScriptScannerY(shots[0], simulatorMode); |
| 662 | variable-initializer | 변수의 초기값을 지정합니다: minGy = ReadScriptScannerY(shots[0], simulatorMode) |
| 663 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadScriptScannerY(shots[0], simulatorMode) |
| 663 | local-declaration | 지역 변수를 선언합니다: var maxGy = ReadScriptScannerY(shots[0], simulatorMode); |
| 663 | variable-initializer | 변수의 초기값을 지정합니다: maxGy = ReadScriptScannerY(shots[0], simulatorMode) |
| 664 | variable-initializer | 변수의 초기값을 지정합니다: index = 1 |
| 664 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 1; index < shots.Count; index++) |
| 666 | local-declaration | 지역 변수를 선언합니다: var shot = shots[index]; |
| 666 | variable-initializer | 변수의 초기값을 지정합니다: shot = shots[index] |
| 667 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadScriptScannerY(shot, simulatorMode) |
| 667 | local-declaration | 지역 변수를 선언합니다: var scannerY = ReadScriptScannerY(shot, simulatorMode); |
| 667 | variable-initializer | 변수의 초기값을 지정합니다: scannerY = ReadScriptScannerY(shot, simulatorMode) |
| 668 | assignment | 값을 대상에 대입합니다: minGx = Math.Min(minGx, shot.ScannerGx) |
| 668 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(minGx, shot.ScannerGx) |
| 669 | assignment | 값을 대상에 대입합니다: maxGx = Math.Max(maxGx, shot.ScannerGx) |
| 669 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(maxGx, shot.ScannerGx) |
| 670 | assignment | 값을 대상에 대입합니다: minGy = Math.Min(minGy, scannerY) |
| 670 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(minGy, scannerY) |
| 671 | assignment | 값을 대상에 대입합니다: maxGy = Math.Max(maxGy, scannerY) |
| 671 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(maxGy, scannerY) |
| 674 | conditional-expression | 조건에 따라 결과식을 선택합니다: maxGy - minGy > maxGx - minGx ? EN_SCRIPT_FOLLOW_AXIS.Y : EN_SCRIPT_FOLLOW_AXIS.X |
| 674 | return | 호출자에게 값 또는 제어를 반환합니다: return maxGy - minGy > maxGx - minGx ? EN_SCRIPT_FOLLOW_AXIS.Y : EN_SCRIPT_FOLLOW_AXIS.X; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ResolveMachiningAxis"]
 N0["L655 if"]
 M -->|포함| N0
 N1["L664 for"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResolveLineMachiningAxis` · L677–692

[Drilling.File/Script/CAutomation1ScriptFile.cs:677–692](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L677-L692)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.File.Script.CAutomation1ScriptFile.EN_SCRIPT_FOLLOW_AXIS Drilling.File.Script.CAutomation1ScriptFile.ResolveLineMachiningAxis(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT?, Drilling.File.Script.CAutomation1ScriptFile.EN_SCRIPT_FOLLOW_AXIS, bool) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.File.Script.CAutomation1ScriptFile.EN_SCRIPT_FOLLOW_AXIS |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| targetPoint | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT | None | False /  |
| nextPoint | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT? | None | False /  |
| fallbackAxis | Drilling.File.Script.CAutomation1ScriptFile.EN_SCRIPT_FOLLOW_AXIS | None | False /  |
| simulatorMode | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:597–597](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L597-L597) | ResolveLineMachiningAxis | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 684 | Math.Abs | resolved | double System.Math.Abs(double) |
| 685 | Math.Abs | resolved | double System.Math.Abs(double) |
| 685 | ReadScriptScannerY | resolved | double Drilling.File.Script.CAutomation1ScriptFile.ReadScriptScannerY(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, bool) · Drilling.File/Script/CAutomation1ScriptFile.cs:782 |
| 685 | ReadScriptScannerY | resolved | double Drilling.File.Script.CAutomation1ScriptFile.ReadScriptScannerY(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, bool) · Drilling.File/Script/CAutomation1ScriptFile.cs:782 |
| 686 | Math.Max | resolved | double System.Math.Max(double, double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 679 | if | 조건에 따라 분기합니다: if (nextPoint is null) |
| 681 | return | 호출자에게 값 또는 제어를 반환합니다: return fallbackAxis; |
| 684 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(nextPoint.ScannerGx - targetPoint.ScannerGx) |
| 684 | local-declaration | 지역 변수를 선언합니다: var deltaX = Math.Abs(nextPoint.ScannerGx - targetPoint.ScannerGx); |
| 684 | variable-initializer | 변수의 초기값을 지정합니다: deltaX = Math.Abs(nextPoint.ScannerGx - targetPoint.ScannerGx) |
| 685 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(ReadScriptScannerY(nextPoint, simulatorMode) - ReadScriptScannerY(targetPoint, simulatorMode)) |
| 685 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadScriptScannerY(nextPoint, simulatorMode) |
| 685 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadScriptScannerY(targetPoint, simulatorMode) |
| 685 | local-declaration | 지역 변수를 선언합니다: var deltaY = Math.Abs(ReadScriptScannerY(nextPoint, simulatorMode) - ReadScriptScannerY(targetPoint, simulatorMode)); |
| 685 | variable-initializer | 변수의 초기값을 지정합니다: deltaY = Math.Abs(ReadScriptScannerY(nextPoint, simulatorMode) - ReadScriptScannerY(targetPoint, simulatorMode)) |
| 686 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(deltaX, deltaY) |
| 686 | if | 조건에 따라 분기합니다: if (Math.Max(deltaX, deltaY) <= 0.000001) |
| 688 | return | 호출자에게 값 또는 제어를 반환합니다: return fallbackAxis; |
| 691 | conditional-expression | 조건에 따라 결과식을 선택합니다: deltaY > deltaX ? EN_SCRIPT_FOLLOW_AXIS.Y : EN_SCRIPT_FOLLOW_AXIS.X |
| 691 | return | 호출자에게 값 또는 제어를 반환합니다: return deltaY > deltaX ? EN_SCRIPT_FOLLOW_AXIS.Y : EN_SCRIPT_FOLLOW_AXIS.X; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ResolveLineMachiningAxis"]
 N0["L679 if"]
 M -->|포함| N0
 N1["L686 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsScanLineFirstShot` · L694–702

[Drilling.File/Script/CAutomation1ScriptFile.cs:694–702](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L694-L702)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.File.Script.CAutomation1ScriptFile.IsScanLineFirstShot(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT?, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| previousPoint | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT? | None | False /  |
| currentPoint | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:594–594](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L594-L594) | IsScanLineFirstShot | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 701 | Math.Abs | resolved | double System.Math.Abs(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 696 | if | 조건에 따라 분기합니다: if (previousPoint is null) |
| 698 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 701 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(currentPoint.EncoderWaitPosition - previousPoint.EncoderWaitPosition) |
| 701 | return | 호출자에게 값 또는 제어를 반환합니다: return Math.Abs(currentPoint.EncoderWaitPosition - previousPoint.EncoderWaitPosition) > 0.000001; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["IsScanLineFirstShot"]
 N0["L696 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FindNextPointInSameScanLine` · L704–719

[Drilling.File/Script/CAutomation1ScriptFile.cs:704–719](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L704-L719)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT? Drilling.File.Script.CAutomation1ScriptFile.FindNextPointInSameScanLine(System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>, int, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT? |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| shots | System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT> | None | False /  |
| currentIndex | int | None | False /  |
| currentPoint | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:596–596](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L596-L596) | FindNextPointInSameScanLine | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 713 | Math.Abs | resolved | double System.Math.Abs(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 706 | local-declaration | 지역 변수를 선언합니다: var nextIndex = currentIndex + 1; |
| 706 | variable-initializer | 변수의 초기값을 지정합니다: nextIndex = currentIndex + 1 |
| 707 | if | 조건에 따라 분기합니다: if (nextIndex >= shots.Count) |
| 709 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 712 | local-declaration | 지역 변수를 선언합니다: var nextPoint = shots[nextIndex]; |
| 712 | variable-initializer | 변수의 초기값을 지정합니다: nextPoint = shots[nextIndex] |
| 713 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(nextPoint.EncoderWaitPosition - currentPoint.EncoderWaitPosition) |
| 713 | if | 조건에 따라 분기합니다: if (Math.Abs(nextPoint.EncoderWaitPosition - currentPoint.EncoderWaitPosition) > 0.000001) |
| 715 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 718 | return | 호출자에게 값 또는 제어를 반환합니다: return nextPoint; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FindNextPointInSameScanLine"]
 N0["L707 if"]
 M -->|포함| N0
 N1["L713 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AppendLinePreApproachMove` · L721–745

[Drilling.File/Script/CAutomation1ScriptFile.cs:721–745](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L721-L745)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.AppendLinePreApproachMove(System.Collections.Generic.List<string>, string, string, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT?, Drilling.File.Script.CAutomation1ScriptFile.EN_SCRIPT_FOLLOW_AXIS, double, double, bool) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| lines | System.Collections.Generic.List<string> | None | False /  |
| xAxis | string | None | False /  |
| yAxis | string | None | False /  |
| targetPoint | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT | None | False /  |
| nextPoint | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT? | None | False /  |
| machiningAxis | Drilling.File.Script.CAutomation1ScriptFile.EN_SCRIPT_FOLLOW_AXIS | None | False /  |
| distance | double | None | False /  |
| scanFieldHalfWidth | double | None | False /  |
| simulatorMode | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:598–598](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L598-L598) | AppendLinePreApproachMove | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 733 | ReadScriptAxisPosition | resolved | double Drilling.File.Script.CAutomation1ScriptFile.ReadScriptAxisPosition(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, Drilling.File.Script.CAutomation1ScriptFile.EN_SCRIPT_FOLLOW_AXIS, bool) · Drilling.File/Script/CAutomation1ScriptFile.cs:772 |
| 734 | ResolveLinePreApproachDirection | resolved | double Drilling.File.Script.CAutomation1ScriptFile.ResolveLinePreApproachDirection(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT?, Drilling.File.Script.CAutomation1ScriptFile.EN_SCRIPT_FOLLOW_AXIS, bool) · Drilling.File/Script/CAutomation1ScriptFile.cs:747 |
| 735 | Clamp | resolved | double Drilling.File.Script.CAutomation1ScriptFile.Clamp(double, double, double) · Drilling.File/Script/CAutomation1ScriptFile.cs:787 |
| 736 | Math.Abs | resolved | double System.Math.Abs(double) |
| 742 | ReadScriptScannerY | resolved | double Drilling.File.Script.CAutomation1ScriptFile.ReadScriptScannerY(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, bool) · Drilling.File/Script/CAutomation1ScriptFile.cs:782 |
| 744 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 744 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 744 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 733 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadScriptAxisPosition(targetPoint, machiningAxis, simulatorMode) |
| 733 | local-declaration | 지역 변수를 선언합니다: var targetAxisPosition = ReadScriptAxisPosition(targetPoint, machiningAxis, simulatorMode); |
| 733 | variable-initializer | 변수의 초기값을 지정합니다: targetAxisPosition = ReadScriptAxisPosition(targetPoint, machiningAxis, simulatorMode) |
| 734 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResolveLinePreApproachDirection(targetPoint, nextPoint, machiningAxis, simulatorMode) |
| 734 | local-declaration | 지역 변수를 선언합니다: var direction = ResolveLinePreApproachDirection(targetPoint, nextPoint, machiningAxis, simulatorMode); |
| 734 | variable-initializer | 변수의 초기값을 지정합니다: direction = ResolveLinePreApproachDirection(targetPoint, nextPoint, machiningAxis, simulatorMode) |
| 735 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Clamp(targetAxisPosition - (direction * distance), -scanFieldHalfWidth, scanFieldHalfWidth) |
| 735 | local-declaration | 지역 변수를 선언합니다: var preAxisPosition = Clamp(targetAxisPosition - (direction * distance), -scanFieldHalfWidth, scanFieldHalfWidth); |
| 735 | variable-initializer | 변수의 초기값을 지정합니다: preAxisPosition = Clamp(targetAxisPosition - (direction * distance), -scanFieldHalfWidth, scanFieldHalfWidth) |
| 736 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(preAxisPosition - targetAxisPosition) |
| 736 | if | 조건에 따라 분기합니다: if (Math.Abs(preAxisPosition - targetAxisPosition) <= 0.000001) |
| 738 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 741 | conditional-expression | 조건에 따라 결과식을 선택합니다: machiningAxis == EN_SCRIPT_FOLLOW_AXIS.X ? preAxisPosition : targetPoint.ScannerGx |
| 741 | local-declaration | 지역 변수를 선언합니다: var scannerX = machiningAxis == EN_SCRIPT_FOLLOW_AXIS.X ? preAxisPosition : targetPoint.ScannerGx; |
| 741 | variable-initializer | 변수의 초기값을 지정합니다: scannerX = machiningAxis == EN_SCRIPT_FOLLOW_AXIS.X ? preAxisPosition : targetPoint.ScannerGx |
| 742 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadScriptScannerY(targetPoint, simulatorMode) |
| 742 | local-declaration | 지역 변수를 선언합니다: var targetScannerY = ReadScriptScannerY(targetPoint, simulatorMode); |
| 742 | variable-initializer | 변수의 초기값을 지정합니다: targetScannerY = ReadScriptScannerY(targetPoint, simulatorMode) |
| 743 | conditional-expression | 조건에 따라 결과식을 선택합니다: machiningAxis == EN_SCRIPT_FOLLOW_AXIS.Y ? preAxisPosition : targetScannerY |
| 743 | local-declaration | 지역 변수를 선언합니다: var scannerY = machiningAxis == EN_SCRIPT_FOLLOW_AXIS.Y ? preAxisPosition : targetScannerY; |
| 743 | variable-initializer | 변수의 초기값을 지정합니다: scannerY = machiningAxis == EN_SCRIPT_FOLLOW_AXIS.Y ? preAxisPosition : targetScannerY |
| 744 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"MoveRapid([{xAxis},{yAxis}], [{Format(scannerX)},{Format(scannerY)}])") |
| 744 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(scannerX) |
| 744 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(scannerY) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AppendLinePreApproachMove"]
 N0["L736 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResolveLinePreApproachDirection` · L747–759

[Drilling.File/Script/CAutomation1ScriptFile.cs:747–759](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L747-L759)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.File.Script.CAutomation1ScriptFile.ResolveLinePreApproachDirection(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT?, Drilling.File.Script.CAutomation1ScriptFile.EN_SCRIPT_FOLLOW_AXIS, bool) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| targetPoint | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT | None | False /  |
| nextPoint | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT? | None | False /  |
| machiningAxis | Drilling.File.Script.CAutomation1ScriptFile.EN_SCRIPT_FOLLOW_AXIS | None | False /  |
| simulatorMode | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:734–734](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L734-L734) | ResolveLinePreApproachDirection | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 751 | ReadScriptAxisPosition | resolved | double Drilling.File.Script.CAutomation1ScriptFile.ReadScriptAxisPosition(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, Drilling.File.Script.CAutomation1ScriptFile.EN_SCRIPT_FOLLOW_AXIS, bool) · Drilling.File/Script/CAutomation1ScriptFile.cs:772 |
| 751 | ReadScriptAxisPosition | resolved | double Drilling.File.Script.CAutomation1ScriptFile.ReadScriptAxisPosition(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, Drilling.File.Script.CAutomation1ScriptFile.EN_SCRIPT_FOLLOW_AXIS, bool) · Drilling.File/Script/CAutomation1ScriptFile.cs:772 |
| 752 | Math.Abs | resolved | double System.Math.Abs(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 749 | if | 조건에 따라 분기합니다: if (nextPoint is not null) |
| 751 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadScriptAxisPosition(nextPoint, machiningAxis, simulatorMode) |
| 751 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadScriptAxisPosition(targetPoint, machiningAxis, simulatorMode) |
| 751 | local-declaration | 지역 변수를 선언합니다: var delta = ReadScriptAxisPosition(nextPoint, machiningAxis, simulatorMode) - ReadScriptAxisPosition(targetPoint, machiningAxis, simulatorMode); |
| 751 | variable-initializer | 변수의 초기값을 지정합니다: delta = ReadScriptAxisPosition(nextPoint, machiningAxis, simulatorMode) - ReadScriptAxisPosition(targetPoint, machiningAxis, simulatorMode) |
| 752 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(delta) |
| 752 | if | 조건에 따라 분기합니다: if (Math.Abs(delta) > 0.000001) |
| 754 | conditional-expression | 조건에 따라 결과식을 선택합니다: delta > 0.0 ? 1.0 : -1.0 |
| 754 | return | 호출자에게 값 또는 제어를 반환합니다: return delta > 0.0 ? 1.0 : -1.0; |
| 758 | return | 호출자에게 값 또는 제어를 반환합니다: return 1.0; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ResolveLinePreApproachDirection"]
 N0["L749 if"]
 M -->|포함| N0
 N1["L752 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadHeadScanFieldHalfWidth` · L761–770

[Drilling.File/Script/CAutomation1ScriptFile.cs:761–770](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L761-L770)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.File.Script.CAutomation1ScriptFile.ReadHeadScanFieldHalfWidth(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| common | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| headNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:500–500](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L500-L500) | ReadHeadScanFieldHalfWidth | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 763 | Math.Abs | resolved | double System.Math.Abs(double) |
| 763 | ReadDouble | resolved | double Drilling.File.Script.CAutomation1ScriptFile.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, System.Collections.Generic.IEnumerable<string>) · Drilling.File/Script/CAutomation1ScriptFile.cs:1231 |
| 763 | CreateHeadKeys | resolved | System.Collections.Generic.IReadOnlyList<string> Drilling.File.Script.CAutomation1ScriptFile.CreateHeadKeys(int, params string[]) · Drilling.File/Script/CAutomation1ScriptFile.cs:1171 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 763 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(ReadDouble(common, 110.0, CreateHeadKeys(headNo, "SCAN_FIELD_WIDTH_X", "HEAD_FIELD_WIDTH_X"))) |
| 763 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(common, 110.0, CreateHeadKeys(headNo, "SCAN_FIELD_WIDTH_X", "HEAD_FIELD_WIDTH_X")) |
| 763 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateHeadKeys(headNo, "SCAN_FIELD_WIDTH_X", "HEAD_FIELD_WIDTH_X") |
| 763 | local-declaration | 지역 변수를 선언합니다: var scanFieldWidth = Math.Abs(ReadDouble(common, 110.0, CreateHeadKeys(headNo, "SCAN_FIELD_WIDTH_X", "HEAD_FIELD_WIDTH_X"))); |
| 763 | variable-initializer | 변수의 초기값을 지정합니다: scanFieldWidth = Math.Abs(ReadDouble(common, 110.0, CreateHeadKeys(headNo, "SCAN_FIELD_WIDTH_X", "HEAD_FIELD_WIDTH_X"))) |
| 764 | if | 조건에 따라 분기합니다: if (scanFieldWidth <= 0.000001) |
| 766 | assignment | 값을 대상에 대입합니다: scanFieldWidth = 110.0 |
| 769 | return | 호출자에게 값 또는 제어를 반환합니다: return scanFieldWidth / 2.0; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadHeadScanFieldHalfWidth"]
 N0["L764 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadScriptAxisPosition` · L772–780

[Drilling.File/Script/CAutomation1ScriptFile.cs:772–780](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L772-L780)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.File.Script.CAutomation1ScriptFile.ReadScriptAxisPosition(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, Drilling.File.Script.CAutomation1ScriptFile.EN_SCRIPT_FOLLOW_AXIS, bool) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT | None | False /  |
| followAxis | Drilling.File.Script.CAutomation1ScriptFile.EN_SCRIPT_FOLLOW_AXIS | None | False /  |
| simulatorMode | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:733–733](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L733-L733) | ReadScriptAxisPosition | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:751–751](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L751-L751) | ReadScriptAxisPosition | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:751–751](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L751-L751) | ReadScriptAxisPosition | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 779 | ReadScriptScannerY | resolved | double Drilling.File.Script.CAutomation1ScriptFile.ReadScriptScannerY(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, bool) · Drilling.File/Script/CAutomation1ScriptFile.cs:782 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 774 | if | 조건에 따라 분기합니다: if (followAxis == EN_SCRIPT_FOLLOW_AXIS.X) |
| 776 | return | 호출자에게 값 또는 제어를 반환합니다: return point.ScannerGx; |
| 779 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadScriptScannerY(point, simulatorMode) |
| 779 | return | 호출자에게 값 또는 제어를 반환합니다: return ReadScriptScannerY(point, simulatorMode); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadScriptAxisPosition"]
 N0["L774 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadScriptScannerY` · L782–785

[Drilling.File/Script/CAutomation1ScriptFile.cs:782–785](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L782-L785)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.File.Script.CAutomation1ScriptFile.ReadScriptScannerY(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, bool) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT | None | False /  |
| simulatorMode | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:314–314](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L314-L314) | ReadScriptScannerY | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:588–588](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L588-L588) | ReadScriptScannerY | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:662–662](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L662-L662) | ReadScriptScannerY | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:663–663](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L663-L663) | ReadScriptScannerY | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:667–667](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L667-L667) | ReadScriptScannerY | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:685–685](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L685-L685) | ReadScriptScannerY | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:685–685](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L685-L685) | ReadScriptScannerY | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:742–742](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L742-L742) | ReadScriptScannerY | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:779–779](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L779-L779) | ReadScriptScannerY | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 784 | conditional-expression | 조건에 따라 결과식을 선택합니다: simulatorMode ? point.FinalScannerOffsetY + point.ShiftScannerOffsetY : point.ScannerGy |
| 784 | return | 호출자에게 값 또는 제어를 반환합니다: return simulatorMode ? point.FinalScannerOffsetY + point.ShiftScannerOffsetY : point.ScannerGy; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Clamp` · L787–790

[Drilling.File/Script/CAutomation1ScriptFile.cs:787–790](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L787-L790)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.File.Script.CAutomation1ScriptFile.Clamp(double, double, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |
| min | double | None | False /  |
| max | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:735–735](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L735-L735) | Clamp | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 789 | Math.Min | resolved | double System.Math.Min(double, double) |
| 789 | Math.Max | resolved | double System.Math.Max(double, double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 789 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(Math.Max(value, min), max) |
| 789 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(value, min) |
| 789 | return | 호출자에게 값 또는 제어를 반환합니다: return Math.Min(Math.Max(value, min), max); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResolveScriptBuildDirectory` · L792–819

[Drilling.File/Script/CAutomation1ScriptFile.cs:792–819](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L792-L819)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Script.CAutomation1ScriptFile.ResolveScriptBuildDirectory(string, System.DateTimeOffset, string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| subDirectoryName | string | None | False /  |
| createdAt | System.DateTimeOffset | None | False /  |
| glassId | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:81–81](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L81-L81) | ResolveScriptBuildDirectory | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 797 | subDirectoryName.Replace('\\', '/').Trim | resolved | string string.Trim(char) |
| 797 | subDirectoryName.Replace | resolved | string string.Replace(char, char) |
| 799 | requested.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 799 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 800 | requested.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 800 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 801 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 801 | Path.GetFileName | resolved | string? System.IO.Path.GetFileName(string?) |
| 801 | subDirectoryName.Trim | resolved | string string.Trim() |
| 802 | NormalizeScriptBuildName | resolved | string Drilling.File.Script.CAutomation1ScriptFile.NormalizeScriptBuildName(string) · Drilling.File/Script/CAutomation1ScriptFile.cs:821 |
| 803 | Path.Combine | resolved | string System.IO.Path.Combine(string, string, string) |
| 804 | Directory.Exists | resolved | bool System.IO.Directory.Exists(string?) |
| 811 | Path.Combine | resolved | string System.IO.Path.Combine(string, string, string) |
| 812 | Directory.Exists | resolved | bool System.IO.Directory.Exists(string?) |
| 818 | new IOException | resolved | System.IO.IOException.IOException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 797 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: subDirectoryName.Replace('\\', '/').Trim('/') |
| 797 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: subDirectoryName.Replace('\\', '/') |
| 797 | local-declaration | 지역 변수를 선언합니다: var requested = subDirectoryName.Replace('\\', '/').Trim('/'); |
| 797 | variable-initializer | 변수의 초기값을 지정합니다: requested = subDirectoryName.Replace('\\', '/').Trim('/') |
| 799 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requested.Equals("ManualMOF/Buffered", StringComparison.OrdinalIgnoreCase) |
| 799 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine("ManualMOF", "Buffered") |
| 799 | conditional-expression | 조건에 따라 결과식을 선택합니다: requested.Equals("ManualMOF/Buffered", StringComparison.OrdinalIgnoreCase) ? Path.Combine("ManualMOF", "Buffered") : requested.Equals("ManualMOF/Standard", StringComparison.OrdinalIgnoreCase) ? Path.Combine("ManualMOF", "Standard" |
| 799 | local-declaration | 지역 변수를 선언합니다: var normalized = requested.Equals("ManualMOF/Buffered", StringComparison.OrdinalIgnoreCase) ? Path.Combine("ManualMOF", "Buffered") : requested.Equals("ManualMOF/Standard", StringComparison.OrdinalIgnoreCase) ? Path.Combine("Manua |
| 799 | variable-initializer | 변수의 초기값을 지정합니다: normalized = requested.Equals("ManualMOF/Buffered", StringComparison.OrdinalIgnoreCase) ? Path.Combine("ManualMOF", "Buffered") : requested.Equals("ManualMOF/Standard", StringComparison.OrdinalIgnoreCase) ? Path.Combine("ManualMOF |
| 800 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requested.Equals("ManualMOF/Standard", StringComparison.OrdinalIgnoreCase) |
| 800 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine("ManualMOF", "Standard") |
| 800 | conditional-expression | 조건에 따라 결과식을 선택합니다: requested.Equals("ManualMOF/Standard", StringComparison.OrdinalIgnoreCase) ? Path.Combine("ManualMOF", "Standard") : string.IsNullOrWhiteSpace(subDirectoryName) ? StandardDirectoryName : Path.GetFileName(subDirectoryName.Trim()) |
| 801 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(subDirectoryName) |
| 801 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(subDirectoryName.Trim()) |
| 801 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: subDirectoryName.Trim() |
| 801 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(subDirectoryName) ? StandardDirectoryName : Path.GetFileName(subDirectoryName.Trim()) |
| 802 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeScriptBuildName(glassId) |
| 802 | local-declaration | 지역 변수를 선언합니다: var buildDirectoryName = $"{createdAt:yyyyMMdd_HHmmss}_{NormalizeScriptBuildName(glassId)}"; |
| 802 | variable-initializer | 변수의 초기값을 지정합니다: buildDirectoryName = $"{createdAt:yyyyMMdd_HHmmss}_{NormalizeScriptBuildName(glassId)}" |
| 803 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_scriptDirectory, normalized, buildDirectoryName) |
| 803 | local-declaration | 지역 변수를 선언합니다: var buildDirectory = Path.Combine(_scriptDirectory, normalized, buildDirectoryName); |
| 803 | variable-initializer | 변수의 초기값을 지정합니다: buildDirectory = Path.Combine(_scriptDirectory, normalized, buildDirectoryName) |
| 804 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Exists(buildDirectory) |
| 804 | if | 조건에 따라 분기합니다: if (!Directory.Exists(buildDirectory)) |
| 806 | return | 호출자에게 값 또는 제어를 반환합니다: return buildDirectory; |
| 809 | variable-initializer | 변수의 초기값을 지정합니다: index = 2 |
| 809 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 2; index < 1000; index++) |
| 811 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_scriptDirectory, normalized, $"{buildDirectoryName}_{index:000}") |
| 811 | local-declaration | 지역 변수를 선언합니다: var candidate = Path.Combine(_scriptDirectory, normalized, $"{buildDirectoryName}_{index:000}"); |
| 811 | variable-initializer | 변수의 초기값을 지정합니다: candidate = Path.Combine(_scriptDirectory, normalized, $"{buildDirectoryName}_{index:000}") |
| 812 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Exists(candidate) |
| 812 | if | 조건에 따라 분기합니다: if (!Directory.Exists(candidate)) |
| 814 | return | 호출자에게 값 또는 제어를 반환합니다: return candidate; |
| 818 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException($"Script build directory already exists too many times: {buildDirectory}") |
| 818 | throw | 예외를 발생/전달합니다: throw new IOException($"Script build directory already exists too many times: {buildDirectory}"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ResolveScriptBuildDirectory"]
 N0["L804 if"]
 M -->|포함| N0
 N1["L809 for"]
 M -->|포함| N1
 N2["L812 if"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NormalizeScriptBuildName` · L821–833

[Drilling.File/Script/CAutomation1ScriptFile.cs:821–833](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L821-L833)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Script.CAutomation1ScriptFile.NormalizeScriptBuildName(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:802–802](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L802-L802) | NormalizeScriptBuildName | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 823 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 823 | value.Trim | resolved | string string.Trim() |
| 824 | Path.GetInvalidFileNameChars | resolved | char[] System.IO.Path.GetInvalidFileNameChars() |
| 825 | new StringBuilder | resolved | System.Text.StringBuilder.StringBuilder(int) |
| 828 | builder.Append | resolved | System.Text.StringBuilder System.Text.StringBuilder.Append(char) |
| 828 | invalidChars.Contains | resolved | bool System.ReadOnlySpan<char>.Contains<char>(char) |
| 831 | builder.ToString().Trim | resolved | string string.Trim(params System.ReadOnlySpan<char>) |
| 831 | builder.ToString | resolved · 동적 구현 선택 가능 | string System.Text.StringBuilder.ToString() |
| 832 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 823 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(value) |
| 823 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim() |
| 823 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(value) ? "NO_GLASS_ID" : value.Trim() |
| 823 | local-declaration | 지역 변수를 선언합니다: var text = string.IsNullOrWhiteSpace(value) ? "NO_GLASS_ID" : value.Trim(); |
| 823 | variable-initializer | 변수의 초기값을 지정합니다: text = string.IsNullOrWhiteSpace(value) ? "NO_GLASS_ID" : value.Trim() |
| 824 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetInvalidFileNameChars() |
| 824 | local-declaration | 지역 변수를 선언합니다: var invalidChars = Path.GetInvalidFileNameChars(); |
| 824 | variable-initializer | 변수의 초기값을 지정합니다: invalidChars = Path.GetInvalidFileNameChars() |
| 825 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StringBuilder(text.Length) |
| 825 | local-declaration | 지역 변수를 선언합니다: var builder = new StringBuilder(text.Length); |
| 825 | variable-initializer | 변수의 초기값을 지정합니다: builder = new StringBuilder(text.Length) |
| 826 | foreach | 컬렉션 요소를 순회합니다: foreach (var character in text) |
| 828 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: builder.Append(character == '-' &#124;&#124; invalidChars.Contains(character) ? '_' : character) |
| 828 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: invalidChars.Contains(character) |
| 828 | conditional-expression | 조건에 따라 결과식을 선택합니다: character == '-' &#124;&#124; invalidChars.Contains(character) ? '_' : character |
| 831 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: builder.ToString().Trim(' ', '.') |
| 831 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: builder.ToString() |
| 831 | local-declaration | 지역 변수를 선언합니다: var normalized = builder.ToString().Trim(' ', '.'); |
| 831 | variable-initializer | 변수의 초기값을 지정합니다: normalized = builder.ToString().Trim(' ', '.') |
| 832 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(normalized) |
| 832 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(normalized) ? "NO_GLASS_ID" : normalized |
| 832 | return | 호출자에게 값 또는 제어를 반환합니다: return string.IsNullOrWhiteSpace(normalized) ? "NO_GLASS_ID" : normalized; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["NormalizeScriptBuildName"]
 N0["L826 foreach"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsBufferedRunDirectory` · L835–839

[Drilling.File/Script/CAutomation1ScriptFile.cs:835–839](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L835-L839)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.File.Script.CAutomation1ScriptFile.IsBufferedRunDirectory(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| subDirectoryName | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L82-L82) | IsBufferedRunDirectory | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 837 | string.Equals | resolved | bool string.Equals(string?, string?, System.StringComparison) |
| 838 | subDirectoryName.Replace('\\', '/').Trim('/').Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 838 | subDirectoryName.Replace('\\', '/').Trim | resolved | string string.Trim(char) |
| 838 | subDirectoryName.Replace | resolved | string string.Replace(char, char) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 837 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Equals(subDirectoryName, BufferedRunDirectoryName, StringComparison.OrdinalIgnoreCase) |
| 837 | return | 호출자에게 값 또는 제어를 반환합니다: return string.Equals(subDirectoryName, BufferedRunDirectoryName, StringComparison.OrdinalIgnoreCase) &#124;&#124; subDirectoryName.Replace('\\', '/').Trim('/').Equals("ManualMOF/Buffered", StringComparison.OrdinalIgnoreCase); |
| 838 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: subDirectoryName.Replace('\\', '/').Trim('/').Equals("ManualMOF/Buffered", StringComparison.OrdinalIgnoreCase) |
| 838 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: subDirectoryName.Replace('\\', '/').Trim('/') |
| 838 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: subDirectoryName.Replace('\\', '/') |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValidateActiveHeads` · L841–907

[Drilling.File/Script/CAutomation1ScriptFile.cs:841–907](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L841-L907)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.ValidateActiveHeads(System.Collections.Generic.IReadOnlyList<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| activeHeads | System.Collections.Generic.IReadOnlyList<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L80-L80) | ValidateActiveHeads | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 863 | activeHeads.GroupBy(SelectHeadNo).Where(ShouldIncludeItem).Select(SelectKey).OrderBy(SelectHeadNo2).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 863 | activeHeads.GroupBy(SelectHeadNo).Where(ShouldIncludeItem).Select(SelectKey).OrderBy | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.OrderBy<int, int>(System.Func<int, int>) |
| 863 | activeHeads.GroupBy(SelectHeadNo).Where(ShouldIncludeItem).Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>>.Select<System.Linq.IGrouping<int, Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>, int>(System.Func<System.Linq.IGrouping<int, Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>, int>) |
| 863 | activeHeads.GroupBy(SelectHeadNo).Where | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>>.Where<System.Linq.IGrouping<int, Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>>(System.Func<System.Linq.IGrouping<int, Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>, bool>) |
| 863 | activeHeads.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>> System.Collections.Generic.IEnumerable<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>.GroupBy<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN, int>(System.Func<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN, int>) |
| 866 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 866 | string.Join | resolved | string string.Join<int>(string?, System.Collections.Generic.IEnumerable<int>) |
| 871 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 871 | string.Equals | resolved | bool string.Equals(string?, string?, System.StringComparison) |
| 871 | Path.GetFileName | resolved | string? System.IO.Path.GetFileName(string?) |
| 871 | head.ScriptFileName.IndexOfAny | resolved | int string.IndexOfAny(char[]) |
| 871 | Path.GetInvalidFileNameChars | resolved | char[] System.IO.Path.GetInvalidFileNameChars() |
| 873 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 876 | IsReservedBuildFileName | resolved | bool Drilling.File.Script.CAutomation1ScriptFile.IsReservedBuildFileName(string) · Drilling.File/Script/CAutomation1ScriptFile.cs:1399 |
| 878 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 902 | activeHeads.GroupBy(SelectScriptFileName, StringComparer.OrdinalIgnoreCase).Where(ShouldIncludeHead).Select(SelectDuplicateScriptFileName).OrderBy(SelectFileName, StringComparer.OrdinalIgnoreCase).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 902 | activeHeads.GroupBy(SelectScriptFileName, StringComparer.OrdinalIgnoreCase).Where(ShouldIncludeHead).Select(SelectDuplicateScriptFileName).OrderBy | resolved | System.Linq.IOrderedEnumerable<string> System.Collections.Generic.IEnumerable<string>.OrderBy<string, string>(System.Func<string, string>, System.Collections.Generic.IComparer<string>?) |
| 902 | activeHeads.GroupBy(SelectScriptFileName, StringComparer.OrdinalIgnoreCase).Where(ShouldIncludeHead).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>>.Select<System.Linq.IGrouping<string, Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>, string>(System.Func<System.Linq.IGrouping<string, Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>, string>) |
| 902 | activeHeads.GroupBy(SelectScriptFileName, StringComparer.OrdinalIgnoreCase).Where | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>>.Where<System.Linq.IGrouping<string, Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>>(System.Func<System.Linq.IGrouping<string, Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>, bool>) |
| 902 | activeHeads.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>> System.Collections.Generic.IEnumerable<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>.GroupBy<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN, string>(System.Func<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 905 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 905 | string.Join | resolved | string string.Join(string?, params string?[]) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 863 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: activeHeads.GroupBy(SelectHeadNo).Where(ShouldIncludeItem).Select(SelectKey).OrderBy(SelectHeadNo2).ToArray() |
| 863 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: activeHeads.GroupBy(SelectHeadNo).Where(ShouldIncludeItem).Select(SelectKey).OrderBy(SelectHeadNo2) |
| 863 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: activeHeads.GroupBy(SelectHeadNo).Where(ShouldIncludeItem).Select(SelectKey) |
| 863 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: activeHeads.GroupBy(SelectHeadNo).Where(ShouldIncludeItem) |
| 863 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: activeHeads.GroupBy(SelectHeadNo) |
| 863 | local-declaration | 지역 변수를 선언합니다: var duplicateHeadNumbers = activeHeads.GroupBy(SelectHeadNo).Where(ShouldIncludeItem).Select(SelectKey).OrderBy(SelectHeadNo2).ToArray(); |
| 863 | variable-initializer | 변수의 초기값을 지정합니다: duplicateHeadNumbers = activeHeads.GroupBy(SelectHeadNo).Where(ShouldIncludeItem).Select(SelectKey).OrderBy(SelectHeadNo2).ToArray() |
| 864 | if | 조건에 따라 분기합니다: if (duplicateHeadNumbers.Length > 0) |
| 866 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Duplicate active head numbers: {string.Join(", ", duplicateHeadNumbers)}.") |
| 866 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(", ", duplicateHeadNumbers) |
| 866 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Duplicate active head numbers: {string.Join(", ", duplicateHeadNumbers)}."); |
| 869 | foreach | 컬렉션 요소를 순회합니다: foreach (var head in activeHeads) |
| 871 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(head.ScriptFileName) |
| 871 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Equals(Path.GetFileName(head.ScriptFileName), head.ScriptFileName, StringComparison.Ordinal) |
| 871 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(head.ScriptFileName) |
| 871 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: head.ScriptFileName.IndexOfAny(Path.GetInvalidFileNameChars()) |
| 871 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetInvalidFileNameChars() |
| 871 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(head.ScriptFileName) &#124;&#124; !string.Equals(Path.GetFileName(head.ScriptFileName), head.ScriptFileName, StringComparison.Ordinal) &#124;&#124; head.ScriptFileName.IndexOfAny(Path.GetInvalidFileNameChars()) >= …) |
| 873 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"H{head.HeadNo:00} has an invalid script file name: {head.ScriptFileName}.") |
| 873 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"H{head.HeadNo:00} has an invalid script file name: {head.ScriptFileName}."); |
| 876 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsReservedBuildFileName(head.ScriptFileName) |
| 876 | if | 조건에 따라 분기합니다: if (IsReservedBuildFileName(head.ScriptFileName)) |
| 878 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"H{head.HeadNo:00} script file name conflicts with a reserved build output file: {head.ScriptFileName}.") |
| 878 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"H{head.HeadNo:00} script file name conflicts with a reserved build output file: {head.ScriptFileName}."); |
| 902 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: activeHeads.GroupBy(SelectScriptFileName, StringComparer.OrdinalIgnoreCase).Where(ShouldIncludeHead).Select(SelectDuplicateScriptFileName).OrderBy(SelectFileName, StringComparer.OrdinalIgnoreCase).ToArray() |
| 902 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: activeHeads.GroupBy(SelectScriptFileName, StringComparer.OrdinalIgnoreCase).Where(ShouldIncludeHead).Select(SelectDuplicateScriptFileName).OrderBy(SelectFileName, StringComparer.OrdinalIgnoreCase) |
| 902 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: activeHeads.GroupBy(SelectScriptFileName, StringComparer.OrdinalIgnoreCase).Where(ShouldIncludeHead).Select(SelectDuplicateScriptFileName) |
| 902 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: activeHeads.GroupBy(SelectScriptFileName, StringComparer.OrdinalIgnoreCase).Where(ShouldIncludeHead) |
| 902 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: activeHeads.GroupBy(SelectScriptFileName, StringComparer.OrdinalIgnoreCase) |
| 902 | local-declaration | 지역 변수를 선언합니다: var duplicateFileNames = activeHeads.GroupBy(SelectScriptFileName, StringComparer.OrdinalIgnoreCase).Where(ShouldIncludeHead).Select(SelectDuplicateScriptFileName).OrderBy(SelectFileName, StringComparer.OrdinalIgnoreCase).ToArray( |
| 902 | variable-initializer | 변수의 초기값을 지정합니다: duplicateFileNames = activeHeads.GroupBy(SelectScriptFileName, StringComparer.OrdinalIgnoreCase).Where(ShouldIncludeHead).Select(SelectDuplicateScriptFileName).OrderBy(SelectFileName, StringComparer.OrdinalIgnoreCase).ToArray() |
| 903 | if | 조건에 따라 분기합니다: if (duplicateFileNames.Length > 0) |
| 905 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Duplicate active script file names: {string.Join(", ", duplicateFileNames)}.") |
| 905 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(", ", duplicateFileNames) |
| 905 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Duplicate active script file names: {string.Join(", ", duplicateFileNames)}."); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ValidateActiveHeads"]
 N0["L864 if"]
 M -->|포함| N0
 N1["L869 foreach"]
 M -->|포함| N1
 N2["L871 if"]
 N1 -->|포함| N2
 N3["L876 if"]
 N1 -->|포함| N3
 N4["L903 if"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectHeadNo` · L843–846

[Drilling.File/Script/CAutomation1ScriptFile.cs:843–846](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L843-L846)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int SelectHeadNo(Drilling.Common.Station.ST_HEAD_PROCESS_PLAN) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| head | Drilling.Common.Station.ST_HEAD_PROCESS_PLAN | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 845 | return | 호출자에게 값 또는 제어를 반환합니다: return head.HeadNo; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ShouldIncludeItem` · L848–851

[Drilling.File/Script/CAutomation1ScriptFile.cs:848–851](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L848-L851)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool ShouldIncludeItem(System.Linq.IGrouping<int, Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| group | System.Linq.IGrouping<int, Drilling.Common.Station.ST_HEAD_PROCESS_PLAN> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 850 | group.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>.Count<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 850 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Count() |
| 850 | return | 호출자에게 값 또는 제어를 반환합니다: return group.Count() > 1; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectKey` · L853–856

[Drilling.File/Script/CAutomation1ScriptFile.cs:853–856](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L853-L856)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int SelectKey(System.Linq.IGrouping<int, Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| group | System.Linq.IGrouping<int, Drilling.Common.Station.ST_HEAD_PROCESS_PLAN> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 855 | return | 호출자에게 값 또는 제어를 반환합니다: return group.Key; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectHeadNo2` · L858–861

[Drilling.File/Script/CAutomation1ScriptFile.cs:858–861](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L858-L861)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int SelectHeadNo2(int) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| headNo | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 860 | return | 호출자에게 값 또는 제어를 반환합니다: return headNo; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectScriptFileName` · L882–885

[Drilling.File/Script/CAutomation1ScriptFile.cs:882–885](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L882-L885)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectScriptFileName(Drilling.Common.Station.ST_HEAD_PROCESS_PLAN) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| head | Drilling.Common.Station.ST_HEAD_PROCESS_PLAN | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 884 | return | 호출자에게 값 또는 제어를 반환합니다: return head.ScriptFileName; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ShouldIncludeHead` · L887–890

[Drilling.File/Script/CAutomation1ScriptFile.cs:887–890](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L887-L890)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool ShouldIncludeHead(System.Linq.IGrouping<string, Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| group | System.Linq.IGrouping<string, Drilling.Common.Station.ST_HEAD_PROCESS_PLAN> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 889 | group.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>.Count<Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 889 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Count() |
| 889 | return | 호출자에게 값 또는 제어를 반환합니다: return group.Count() > 1; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectDuplicateScriptFileName` · L892–895

[Drilling.File/Script/CAutomation1ScriptFile.cs:892–895](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L892-L895)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectDuplicateScriptFileName(System.Linq.IGrouping<string, Drilling.Common.Station.ST_HEAD_PROCESS_PLAN>) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| group | System.Linq.IGrouping<string, Drilling.Common.Station.ST_HEAD_PROCESS_PLAN> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 894 | return | 호출자에게 값 또는 제어를 반환합니다: return group.Key; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectFileName` · L897–900

[Drilling.File/Script/CAutomation1ScriptFile.cs:897–900](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L897-L900)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectFileName(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| fileName | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 899 | return | 호출자에게 값 또는 제어를 반환합니다: return fileName; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AppendStartFollowMoves` · L909–955

[Drilling.File/Script/CAutomation1ScriptFile.cs:909–955](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L909-L955)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.AppendStartFollowMoves(System.Collections.Generic.List<string>, System.Collections.Generic.IReadOnlyDictionary<string, string>, Drilling.Common.Station.ST_HEAD_PROCESS_PLAN, string, string, string, double, bool) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| lines | System.Collections.Generic.List<string> | None | False /  |
| common | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| head | Drilling.Common.Station.ST_HEAD_PROCESS_PLAN | None | False /  |
| xAxis | string | None | False /  |
| yAxis | string | None | False /  |
| encoderAxis | string | None | False /  |
| encoderScale | double | None | False /  |
| encoderFeedbackFlip | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:581–581](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L581-L581) | AppendStartFollowMoves | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 927 | Math.Abs | resolved | double System.Math.Abs(double) |
| 927 | Math.Abs | resolved | double System.Math.Abs(double) |
| 932 | Math.Abs | resolved | double System.Math.Abs(double) |
| 932 | ReadDouble | resolved | double Drilling.File.Script.CAutomation1ScriptFile.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.File/Script/CAutomation1ScriptFile.cs:1226 |
| 938 | Math.Abs | resolved | double System.Math.Abs(double) |
| 939 | CScannerAxisTransform.Read(common, head.HeadNo).Apply | resolved | (double X, double Y) Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM.Apply(double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1331 |
| 939 | CScannerAxisTransform.Read | resolved | Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM Drilling.Common.Recipe.CScannerAxisTransform.Read(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1360 |
| 940 | Math.Max | resolved | double System.Math.Max(double, double) |
| 940 | Math.Abs | resolved | double System.Math.Abs(double) |
| 940 | Math.Abs | resolved | double System.Math.Abs(double) |
| 952 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 952 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 952 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 953 | AppendEncoderWait | resolved | void Drilling.File.Script.CAutomation1ScriptFile.AppendEncoderWait(System.Collections.Generic.List<string>, string, double, bool) · Drilling.File/Script/CAutomation1ScriptFile.cs:1026 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 920 | if | 조건에 따라 분기합니다: if (head.Shots.Count == 0) |
| 922 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 925 | local-declaration | 지역 변수를 선언합니다: var firstPoint = head.Shots[0]; |
| 925 | variable-initializer | 변수의 초기값을 지정합니다: firstPoint = head.Shots[0] |
| 926 | local-declaration | 지역 변수를 선언합니다: var targetWaitPosition = firstPoint.EncoderWaitPosition; |
| 926 | variable-initializer | 변수의 초기값을 지정합니다: targetWaitPosition = firstPoint.EncoderWaitPosition |
| 927 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(encoderScale) |
| 927 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(targetWaitPosition) |
| 927 | if | 조건에 따라 분기합니다: if (Math.Abs(encoderScale) <= 0.000001 &#124;&#124; Math.Abs(targetWaitPosition) <= 0.000001) |
| 929 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 932 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(ReadDouble(common, 5.0, "SCAN_START_JUMP_STEP", "MOF_START_JUMP_STEP", "SCAN_JUMP_SCALE")) |
| 932 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(common, 5.0, "SCAN_START_JUMP_STEP", "MOF_START_JUMP_STEP", "SCAN_JUMP_SCALE") |
| 932 | local-declaration | 지역 변수를 선언합니다: var jumpStep = Math.Abs(ReadDouble(common, 5.0, "SCAN_START_JUMP_STEP", "MOF_START_JUMP_STEP", "SCAN_JUMP_SCALE")); |
| 932 | variable-initializer | 변수의 초기값을 지정합니다: jumpStep = Math.Abs(ReadDouble(common, 5.0, "SCAN_START_JUMP_STEP", "MOF_START_JUMP_STEP", "SCAN_JUMP_SCALE")) |
| 933 | if | 조건에 따라 분기합니다: if (jumpStep <= 0.000001) |
| 935 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 938 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(encoderScale) |
| 938 | local-declaration | 지역 변수를 선언합니다: var targetScanDistance = -(targetWaitPosition / Math.Abs(encoderScale)); |
| 938 | variable-initializer | 변수의 초기값을 지정합니다: targetScanDistance = -(targetWaitPosition / Math.Abs(encoderScale)) |
| 939 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CScannerAxisTransform.Read(common, head.HeadNo).Apply(0.0, targetScanDistance) |
| 939 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CScannerAxisTransform.Read(common, head.HeadNo) |
| 939 | local-declaration | 지역 변수를 선언합니다: var targetScannerMove = CScannerAxisTransform.Read(common, head.HeadNo).Apply(0.0, targetScanDistance); |
| 939 | variable-initializer | 변수의 초기값을 지정합니다: targetScannerMove = CScannerAxisTransform.Read(common, head.HeadNo).Apply(0.0, targetScanDistance) |
| 940 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(Math.Abs(targetScannerMove.X), Math.Abs(targetScannerMove.Y)) |
| 940 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(targetScannerMove.X) |
| 940 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(targetScannerMove.Y) |
| 940 | local-declaration | 지역 변수를 선언합니다: var targetDistance = Math.Max(Math.Abs(targetScannerMove.X), Math.Abs(targetScannerMove.Y)); |
| 940 | variable-initializer | 변수의 초기값을 지정합니다: targetDistance = Math.Max(Math.Abs(targetScannerMove.X), Math.Abs(targetScannerMove.Y)) |
| 941 | if | 조건에 따라 분기합니다: if (targetDistance <= 0.000001) |
| 943 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 946 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: distance += jumpStep |
| 946 | variable-initializer | 변수의 초기값을 지정합니다: distance = jumpStep |
| 946 | for | 초기화·조건·증감이 있는 반복입니다: for (var distance = jumpStep; distance < targetDistance; distance += jumpStep) |
| 948 | local-declaration | 지역 변수를 선언합니다: var ratio = distance / targetDistance; |
| 948 | variable-initializer | 변수의 초기값을 지정합니다: ratio = distance / targetDistance |
| 949 | local-declaration | 지역 변수를 선언합니다: var scannerX = targetScannerMove.X * ratio; |
| 949 | variable-initializer | 변수의 초기값을 지정합니다: scannerX = targetScannerMove.X * ratio |
| 950 | local-declaration | 지역 변수를 선언합니다: var scannerY = targetScannerMove.Y * ratio; |
| 950 | variable-initializer | 변수의 초기값을 지정합니다: scannerY = targetScannerMove.Y * ratio |
| 951 | local-declaration | 지역 변수를 선언합니다: var waitPosition = targetWaitPosition * ratio; |
| 951 | variable-initializer | 변수의 초기값을 지정합니다: waitPosition = targetWaitPosition * ratio |
| 952 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"MoveRapid([{xAxis},{yAxis}], [{Format(scannerX)},{Format(scannerY)}])") |
| 952 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(scannerX) |
| 952 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(scannerY) |
| 953 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AppendEncoderWait(lines, encoderAxis, waitPosition, encoderFeedbackFlip) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AppendStartFollowMoves"]
 N0["L920 if"]
 M -->|포함| N0
 N1["L927 if"]
 M -->|포함| N1
 N2["L933 if"]
 M -->|포함| N2
 N3["L941 if"]
 M -->|포함| N3
 N4["L946 for"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AppendFollowTransitionMoves` · L957–1003

[Drilling.File/Script/CAutomation1ScriptFile.cs:957–1003](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L957-L1003)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.AppendFollowTransitionMoves(System.Collections.Generic.List<string>, System.Collections.Generic.IReadOnlyDictionary<string, string>, Drilling.Common.Station.ST_HEAD_PROCESS_PLAN, string, string, string, bool, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| lines | System.Collections.Generic.List<string> | None | False /  |
| common | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| head | Drilling.Common.Station.ST_HEAD_PROCESS_PLAN | None | False /  |
| xAxis | string | None | False /  |
| yAxis | string | None | False /  |
| encoderAxis | string | None | False /  |
| encoderFeedbackFlip | bool | None | False /  |
| previousPoint | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT | None | False /  |
| targetPoint | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:591–591](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L591-L591) | AppendFollowTransitionMoves | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 969 | Math.Abs | resolved | double System.Math.Abs(double) |
| 969 | ReadDouble | resolved | double Drilling.File.Script.CAutomation1ScriptFile.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.File/Script/CAutomation1ScriptFile.cs:1226 |
| 975 | Math.Abs | resolved | double System.Math.Abs(double) |
| 975 | ReadDouble | resolved | double Drilling.File.Script.CAutomation1ScriptFile.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, System.Collections.Generic.IEnumerable<string>) · Drilling.File/Script/CAutomation1ScriptFile.cs:1231 |
| 975 | CreateHeadKeys | resolved | System.Collections.Generic.IReadOnlyList<string> Drilling.File.Script.CAutomation1ScriptFile.CreateHeadKeys(int, params string[]) · Drilling.File/Script/CAutomation1ScriptFile.cs:1171 |
| 982 | ResolveFollowAxis | resolved | Drilling.File.Script.CAutomation1ScriptFile.EN_SCRIPT_FOLLOW_AXIS Drilling.File.Script.CAutomation1ScriptFile.ResolveFollowAxis(Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM) · Drilling.File/Script/CAutomation1ScriptFile.cs:1005 |
| 982 | CScannerAxisTransform.Read | resolved | Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM Drilling.Common.Recipe.CScannerAxisTransform.Read(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1360 |
| 983 | ReadFollowAxisPosition | resolved | double Drilling.File.Script.CAutomation1ScriptFile.ReadFollowAxisPosition(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, Drilling.File.Script.CAutomation1ScriptFile.EN_SCRIPT_FOLLOW_AXIS) · Drilling.File/Script/CAutomation1ScriptFile.cs:1016 |
| 984 | ReadFollowAxisPosition | resolved | double Drilling.File.Script.CAutomation1ScriptFile.ReadFollowAxisPosition(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, Drilling.File.Script.CAutomation1ScriptFile.EN_SCRIPT_FOLLOW_AXIS) · Drilling.File/Script/CAutomation1ScriptFile.cs:1016 |
| 985 | Math.Abs | resolved | double System.Math.Abs(double) |
| 1000 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1000 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 1000 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 1001 | AppendEncoderWait | resolved | void Drilling.File.Script.CAutomation1ScriptFile.AppendEncoderWait(System.Collections.Generic.List<string>, string, double, bool) · Drilling.File/Script/CAutomation1ScriptFile.cs:1026 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 969 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(ReadDouble(common, 5.0, "SCAN_START_JUMP_STEP", "MOF_START_JUMP_STEP", "SCAN_JUMP_SCALE")) |
| 969 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(common, 5.0, "SCAN_START_JUMP_STEP", "MOF_START_JUMP_STEP", "SCAN_JUMP_SCALE") |
| 969 | local-declaration | 지역 변수를 선언합니다: var jumpStep = Math.Abs(ReadDouble(common, 5.0, "SCAN_START_JUMP_STEP", "MOF_START_JUMP_STEP", "SCAN_JUMP_SCALE")); |
| 969 | variable-initializer | 변수의 초기값을 지정합니다: jumpStep = Math.Abs(ReadDouble(common, 5.0, "SCAN_START_JUMP_STEP", "MOF_START_JUMP_STEP", "SCAN_JUMP_SCALE")) |
| 970 | if | 조건에 따라 분기합니다: if (jumpStep <= 0.000001) |
| 972 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 975 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(ReadDouble(common, 110.0, CreateHeadKeys(head.HeadNo, "SCAN_FIELD_WIDTH_X", "HEAD_FIELD_WIDTH_X"))) |
| 975 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(common, 110.0, CreateHeadKeys(head.HeadNo, "SCAN_FIELD_WIDTH_X", "HEAD_FIELD_WIDTH_X")) |
| 975 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateHeadKeys(head.HeadNo, "SCAN_FIELD_WIDTH_X", "HEAD_FIELD_WIDTH_X") |
| 975 | local-declaration | 지역 변수를 선언합니다: var scanFieldWidth = Math.Abs(ReadDouble(common, 110.0, CreateHeadKeys(head.HeadNo, "SCAN_FIELD_WIDTH_X", "HEAD_FIELD_WIDTH_X"))); |
| 975 | variable-initializer | 변수의 초기값을 지정합니다: scanFieldWidth = Math.Abs(ReadDouble(common, 110.0, CreateHeadKeys(head.HeadNo, "SCAN_FIELD_WIDTH_X", "HEAD_FIELD_WIDTH_X"))) |
| 976 | if | 조건에 따라 분기합니다: if (scanFieldWidth <= 0.000001) |
| 978 | assignment | 값을 대상에 대입합니다: scanFieldWidth = 110.0 |
| 981 | local-declaration | 지역 변수를 선언합니다: var transitionLimit = scanFieldWidth / 2.0; |
| 981 | variable-initializer | 변수의 초기값을 지정합니다: transitionLimit = scanFieldWidth / 2.0 |
| 982 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResolveFollowAxis(CScannerAxisTransform.Read(common, head.HeadNo)) |
| 982 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CScannerAxisTransform.Read(common, head.HeadNo) |
| 982 | local-declaration | 지역 변수를 선언합니다: var followAxis = ResolveFollowAxis(CScannerAxisTransform.Read(common, head.HeadNo)); |
| 982 | variable-initializer | 변수의 초기값을 지정합니다: followAxis = ResolveFollowAxis(CScannerAxisTransform.Read(common, head.HeadNo)) |
| 983 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadFollowAxisPosition(previousPoint, followAxis) |
| 983 | local-declaration | 지역 변수를 선언합니다: var previousFollowPosition = ReadFollowAxisPosition(previousPoint, followAxis); |
| 983 | variable-initializer | 변수의 초기값을 지정합니다: previousFollowPosition = ReadFollowAxisPosition(previousPoint, followAxis) |
| 984 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadFollowAxisPosition(targetPoint, followAxis) |
| 984 | local-declaration | 지역 변수를 선언합니다: var targetFollowPosition = ReadFollowAxisPosition(targetPoint, followAxis); |
| 984 | variable-initializer | 변수의 초기값을 지정합니다: targetFollowPosition = ReadFollowAxisPosition(targetPoint, followAxis) |
| 985 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(targetFollowPosition - previousFollowPosition) |
| 985 | local-declaration | 지역 변수를 선언합니다: var followDistance = Math.Abs(targetFollowPosition - previousFollowPosition); |
| 985 | variable-initializer | 변수의 초기값을 지정합니다: followDistance = Math.Abs(targetFollowPosition - previousFollowPosition) |
| 986 | if | 조건에 따라 분기합니다: if (followDistance <= transitionLimit) |
| 988 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 991 | local-declaration | 지역 변수를 선언합니다: var deltaX = targetPoint.ScannerGx - previousPoint.ScannerGx; |
| 991 | variable-initializer | 변수의 초기값을 지정합니다: deltaX = targetPoint.ScannerGx - previousPoint.ScannerGx |
| 992 | local-declaration | 지역 변수를 선언합니다: var deltaY = targetPoint.ScannerGy - previousPoint.ScannerGy; |
| 992 | variable-initializer | 변수의 초기값을 지정합니다: deltaY = targetPoint.ScannerGy - previousPoint.ScannerGy |
| 993 | local-declaration | 지역 변수를 선언합니다: var deltaWaitPosition = targetPoint.EncoderWaitPosition - previousPoint.EncoderWaitPosition; |
| 993 | variable-initializer | 변수의 초기값을 지정합니다: deltaWaitPosition = targetPoint.EncoderWaitPosition - previousPoint.EncoderWaitPosition |
| 994 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: distance += jumpStep |
| 994 | variable-initializer | 변수의 초기값을 지정합니다: distance = jumpStep |
| 994 | for | 초기화·조건·증감이 있는 반복입니다: for (var distance = jumpStep; distance < followDistance; distance += jumpStep) |
| 996 | local-declaration | 지역 변수를 선언합니다: var ratio = distance / followDistance; |
| 996 | variable-initializer | 변수의 초기값을 지정합니다: ratio = distance / followDistance |
| 997 | local-declaration | 지역 변수를 선언합니다: var scannerX = previousPoint.ScannerGx + (deltaX * ratio); |
| 997 | variable-initializer | 변수의 초기값을 지정합니다: scannerX = previousPoint.ScannerGx + (deltaX * ratio) |
| 998 | local-declaration | 지역 변수를 선언합니다: var scannerY = previousPoint.ScannerGy + (deltaY * ratio); |
| 998 | variable-initializer | 변수의 초기값을 지정합니다: scannerY = previousPoint.ScannerGy + (deltaY * ratio) |
| 999 | local-declaration | 지역 변수를 선언합니다: var waitPosition = previousPoint.EncoderWaitPosition + (deltaWaitPosition * ratio); |
| 999 | variable-initializer | 변수의 초기값을 지정합니다: waitPosition = previousPoint.EncoderWaitPosition + (deltaWaitPosition * ratio) |
| 1000 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"MoveRapid([{xAxis},{yAxis}], [{Format(scannerX)},{Format(scannerY)}])") |
| 1000 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(scannerX) |
| 1000 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(scannerY) |
| 1001 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AppendEncoderWait(lines, encoderAxis, waitPosition, encoderFeedbackFlip) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AppendFollowTransitionMoves"]
 N0["L970 if"]
 M -->|포함| N0
 N1["L976 if"]
 M -->|포함| N1
 N2["L986 if"]
 M -->|포함| N2
 N3["L994 for"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResolveFollowAxis` · L1005–1014

[Drilling.File/Script/CAutomation1ScriptFile.cs:1005–1014](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1005-L1014)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.File.Script.CAutomation1ScriptFile.EN_SCRIPT_FOLLOW_AXIS Drilling.File.Script.CAutomation1ScriptFile.ResolveFollowAxis(Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.File.Script.CAutomation1ScriptFile.EN_SCRIPT_FOLLOW_AXIS |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| transform | Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:982–982](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L982-L982) | ResolveFollowAxis | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1007 | transform.Apply | resolved | (double X, double Y) Drilling.Common.Recipe.ST_SCANNER_AXIS_TRANSFORM.Apply(double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1331 |
| 1008 | Math.Abs | resolved | double System.Math.Abs(double) |
| 1008 | Math.Abs | resolved | double System.Math.Abs(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1007 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: transform.Apply(0.0, 1.0) |
| 1007 | local-declaration | 지역 변수를 선언합니다: var followDirection = transform.Apply(0.0, 1.0); |
| 1007 | variable-initializer | 변수의 초기값을 지정합니다: followDirection = transform.Apply(0.0, 1.0) |
| 1008 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(followDirection.X) |
| 1008 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(followDirection.Y) |
| 1008 | if | 조건에 따라 분기합니다: if (Math.Abs(followDirection.X) >= Math.Abs(followDirection.Y)) |
| 1010 | return | 호출자에게 값 또는 제어를 반환합니다: return EN_SCRIPT_FOLLOW_AXIS.X; |
| 1013 | return | 호출자에게 값 또는 제어를 반환합니다: return EN_SCRIPT_FOLLOW_AXIS.Y; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ResolveFollowAxis"]
 N0["L1008 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadFollowAxisPosition` · L1016–1024

[Drilling.File/Script/CAutomation1ScriptFile.cs:1016–1024](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1016-L1024)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.File.Script.CAutomation1ScriptFile.ReadFollowAxisPosition(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, Drilling.File.Script.CAutomation1ScriptFile.EN_SCRIPT_FOLLOW_AXIS) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT | None | False /  |
| followAxis | Drilling.File.Script.CAutomation1ScriptFile.EN_SCRIPT_FOLLOW_AXIS | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:983–983](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L983-L983) | ReadFollowAxisPosition | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:984–984](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L984-L984) | ReadFollowAxisPosition | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1018 | if | 조건에 따라 분기합니다: if (followAxis == EN_SCRIPT_FOLLOW_AXIS.X) |
| 1020 | return | 호출자에게 값 또는 제어를 반환합니다: return point.ScannerGx; |
| 1023 | return | 호출자에게 값 또는 제어를 반환합니다: return point.ScannerGy; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadFollowAxisPosition"]
 N0["L1018 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AppendEncoderWait` · L1026–1036

[Drilling.File/Script/CAutomation1ScriptFile.cs:1026–1036](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1026-L1036)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.AppendEncoderWait(System.Collections.Generic.List<string>, string, double, bool) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| lines | System.Collections.Generic.List<string> | None | False /  |
| encoderAxis | string | None | False /  |
| waitPosition | double | None | False /  |
| encoderFeedbackFlip | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:608–608](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L608-L608) | AppendEncoderWait | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:953–953](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L953-L953) | AppendEncoderWait | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1001–1001](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1001-L1001) | AppendEncoderWait | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1028 | Math.Abs | resolved | double System.Math.Abs(double) |
| 1035 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1035 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1028 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(waitPosition) |
| 1028 | if | 조건에 따라 분기합니다: if (Math.Abs(waitPosition) <= 0.000001) |
| 1030 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1033 | conditional-expression | 조건에 따라 결과식을 선택합니다: encoderFeedbackFlip ? -waitPosition : waitPosition |
| 1033 | local-declaration | 지역 변수를 선언합니다: var feedbackWaitPosition = encoderFeedbackFlip ? -waitPosition : waitPosition; |
| 1033 | variable-initializer | 변수의 초기값을 지정합니다: feedbackWaitPosition = encoderFeedbackFlip ? -waitPosition : waitPosition |
| 1034 | conditional-expression | 조건에 따라 결과식을 선택합니다: feedbackWaitPosition >= 0.0 ? ">=" : "<=" |
| 1034 | local-declaration | 지역 변수를 선언합니다: var comparison = feedbackWaitPosition >= 0.0 ? ">=" : "<="; |
| 1034 | variable-initializer | 변수의 초기값을 지정합니다: comparison = feedbackWaitPosition >= 0.0 ? ">=" : "<=" |
| 1035 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"wait(StatusGetAxisItem({encoderAxis}, AxisStatusItem.AuxiliaryFeedback) {comparison} {Format(feedbackWaitPosition)})") |
| 1035 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(feedbackWaitPosition) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AppendEncoderWait"]
 N0["L1028 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AppendHeadShotList` · L1038–1058

[Drilling.File/Script/CAutomation1ScriptFile.cs:1038–1058](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1038-L1058)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.AppendHeadShotList(System.Collections.Generic.List<string>, Drilling.Common.Station.ST_HEAD_PROCESS_PLAN) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| lines | System.Collections.Generic.List<string> | None | False /  |
| head | Drilling.Common.Station.ST_HEAD_PROCESS_PLAN | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:443–443](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L443-L443) | AppendHeadShotList | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1040 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1051 | head.Shots.GroupBy(SelectCellNo).OrderBy | resolved | System.Linq.IOrderedEnumerable<System.Linq.IGrouping<int, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>>.OrderBy<System.Linq.IGrouping<int, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>, int>(System.Func<System.Linq.IGrouping<int, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>, int>) |
| 1051 | head.Shots.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>> System.Collections.Generic.IEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>.GroupBy<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, int>(System.Func<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, int>) |
| 1053 | cell.Select(FormatShotName).Chunk | resolved | System.Collections.Generic.IEnumerable<string[]> System.Collections.Generic.IEnumerable<string>.Chunk<string>(int) |
| 1053 | cell.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>.Select<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, string>(System.Func<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, string>) |
| 1055 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1055 | string.Join | resolved | string string.Join(string?, params string?[]) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1040 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add("ShotList:") |
| 1051 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: head.Shots.GroupBy(SelectCellNo).OrderBy(SelectKey) |
| 1051 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: head.Shots.GroupBy(SelectCellNo) |
| 1051 | foreach | 컬렉션 요소를 순회합니다: foreach (var cell in head.Shots.GroupBy(SelectCellNo).OrderBy(SelectKey)) |
| 1053 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cell.Select(FormatShotName).Chunk(12) |
| 1053 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cell.Select(FormatShotName) |
| 1053 | foreach | 컬렉션 요소를 순회합니다: foreach (var shotNames in cell.Select(FormatShotName).Chunk(12)) |
| 1055 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"CELL{cell.Key:00}: {string.Join(", ", shotNames)}") |
| 1055 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(", ", shotNames) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AppendHeadShotList"]
 N0["L1051 foreach"]
 M -->|포함| N0
 N1["L1053 foreach"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectCellNo` · L1041–1044

[Drilling.File/Script/CAutomation1ScriptFile.cs:1041–1044](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1041-L1044)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int SelectCellNo(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1043 | return | 호출자에게 값 또는 제어를 반환합니다: return point.CellNo; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectKey` · L1046–1049

[Drilling.File/Script/CAutomation1ScriptFile.cs:1046–1049](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1046-L1049)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int SelectKey(System.Linq.IGrouping<int, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cell | System.Linq.IGrouping<int, Drilling.Common.Recipe.ST_HEAD_SHOT_POINT> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1048 | return | 호출자에게 값 또는 제어를 반환합니다: return cell.Key; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FormatShotName` · L1060–1063

[Drilling.File/Script/CAutomation1ScriptFile.cs:1060–1063](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1060-L1063)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Script.CAutomation1ScriptFile.FormatShotName(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:333–333](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L333-L333) | FormatShotName | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1062 | FormatRowName | resolved | string Drilling.File.Script.CAutomation1ScriptFile.FormatRowName(int) · Drilling.File/Script/CAutomation1ScriptFile.cs:1065 |
| 1062 | Math.Max | resolved | int System.Math.Max(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1062 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatRowName(point.GroupRow) |
| 1062 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, point.GroupColumn + 1) |
| 1062 | return | 호출자에게 값 또는 제어를 반환합니다: return $"{FormatRowName(point.GroupRow)}{Math.Max(1, point.GroupColumn + 1):00}"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FormatRowName` · L1065–1076

[Drilling.File/Script/CAutomation1ScriptFile.cs:1065–1076](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1065-L1076)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Script.CAutomation1ScriptFile.FormatRowName(int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| zeroBasedRow | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1062–1062](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1062-L1062) | FormatRowName | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1067 | Math.Max | resolved | int System.Math.Max(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1067 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, zeroBasedRow) |
| 1067 | local-declaration | 지역 변수를 선언합니다: var row = Math.Max(0, zeroBasedRow); |
| 1067 | variable-initializer | 변수의 초기값을 지정합니다: row = Math.Max(0, zeroBasedRow) |
| 1068 | local-declaration | 지역 변수를 선언합니다: var name = ""; |
| 1068 | variable-initializer | 변수의 초기값을 지정합니다: name = "" |
| 1069 | do | 본문 실행 후 반복 조건을 확인합니다: do ... while (row >= 0) |
| 1071 | assignment | 값을 대상에 대입합니다: name = (char)('A' + (row % 26)) + name |
| 1072 | assignment | 값을 대상에 대입합니다: row = (row / 26) - 1 |
| 1075 | return | 호출자에게 값 또는 제어를 반환합니다: return name; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FormatRowName"]
 N0["L1069 do"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AppendDefaultSetting` · L1078–1093

[Drilling.File/Script/CAutomation1ScriptFile.cs:1078–1093](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1078-L1093)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.AppendDefaultSetting(System.Collections.Generic.List<string>, System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| lines | System.Collections.Generic.List<string> | None | False /  |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1080 | ReadDouble | resolved | double Drilling.File.Script.CAutomation1ScriptFile.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.File/Script/CAutomation1ScriptFile.cs:1226 |
| 1081 | ReadInt | resolved | int Drilling.File.Script.CAutomation1ScriptFile.ReadInt(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, params string[]) · Drilling.File/Script/CAutomation1ScriptFile.cs:1288 |
| 1082 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1083 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1084 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1085 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1086 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1086 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 1089 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1092 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1080 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(parameters, 500000.0, "SCANNER_ACC") |
| 1080 | local-declaration | 지역 변수를 선언합니다: var scannerAcc = ReadDouble(parameters, 500000.0, "SCANNER_ACC"); |
| 1080 | variable-initializer | 변수의 초기값을 지정합니다: scannerAcc = ReadDouble(parameters, 500000.0, "SCANNER_ACC") |
| 1081 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(parameters, 0, "SCAN_MOTION_UPDATE_RATE") |
| 1081 | local-declaration | 지역 변수를 선언합니다: var motionUpdateRate = ReadInt(parameters, 0, "SCAN_MOTION_UPDATE_RATE"); |
| 1081 | variable-initializer | 변수의 초기값을 지정합니다: motionUpdateRate = ReadInt(parameters, 0, "SCAN_MOTION_UPDATE_RATE") |
| 1082 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add("IfovOff()") |
| 1083 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add("SetupTaskDistanceUnits(DistanceUnits.Primary)") |
| 1084 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add("SetupTaskTimeUnits(TimeUnits.Seconds)") |
| 1085 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add("SetupCoordinatedRampType(RampType.Sine)") |
| 1086 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"SetupCoordinatedRampValue(RampMode.Rate, {Format(scannerAcc)})") |
| 1086 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(scannerAcc) |
| 1087 | if | 조건에 따라 분기합니다: if (motionUpdateRate > 0) |
| 1089 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"ParameterSetTaskValue(TaskGetIndex(), TaskParameter.MotionUpdateRate, {motionUpdateRate})") |
| 1092 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add("") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AppendDefaultSetting"]
 N0["L1087 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AppendScriptEnd` · L1095–1103

[Drilling.File/Script/CAutomation1ScriptFile.cs:1095–1103](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1095-L1103)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.AppendScriptEnd(System.Collections.Generic.List<string>, System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| lines | System.Collections.Generic.List<string> | None | False /  |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1097 | ReadBool | resolved | bool Drilling.File.Script.CAutomation1ScriptFile.ReadBool(System.Collections.Generic.IReadOnlyDictionary<string, string>, bool, params string[]) · Drilling.File/Script/CAutomation1ScriptFile.cs:1311 |
| 1099 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1102 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1097 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadBool(parameters, false, "A1_BUFFERED_RUN") |
| 1097 | if | 조건에 따라 분기합니다: if (ReadBool(parameters, false, "A1_BUFFERED_RUN")) |
| 1099 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add("CommandQueueStop()") |
| 1102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add("end") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AppendScriptEnd"]
 N0["L1097 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CalculateLaserPeriod` · L1105–1108

[Drilling.File/Script/CAutomation1ScriptFile.cs:1105–1108](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1105-L1108)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.File.Script.CAutomation1ScriptFile.CalculateLaserPeriod(double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| frequencyKhz | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:493–493](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L493-L493) | CalculateLaserPeriod | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1620–1620](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1620-L1620) | CalculateLaserPeriod | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1107 | conditional-expression | 조건에 따라 결과식을 선택합니다: frequencyKhz <= 0.0 ? 0.0 : 1.0 / (frequencyKhz / 1000.0) |
| 1107 | return | 호출자에게 값 또는 제어를 반환합니다: return frequencyKhz <= 0.0 ? 0.0 : 1.0 / (frequencyKhz / 1000.0); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CalculateShotDelaySeconds` · L1110–1119

[Drilling.File/Script/CAutomation1ScriptFile.cs:1110–1119](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1110-L1119)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.File.Script.CAutomation1ScriptFile.CalculateShotDelaySeconds(int, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| shotCount | int | None | False /  |
| frequencyKhz | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:494–494](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L494-L494) | CalculateShotDelaySeconds | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1112 | if | 조건에 따라 분기합니다: if (shotCount <= 0 &#124;&#124; frequencyKhz <= 0.0) |
| 1114 | return | 호출자에게 값 또는 제어를 반환합니다: return 0.001; |
| 1118 | return | 호출자에게 값 또는 제어를 반환합니다: return (shotCount + 1.0) / frequencyKhz; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CalculateShotDelaySeconds"]
 N0["L1112 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AppendSingleAxisMoveDelay` · L1121–1129

[Drilling.File/Script/CAutomation1ScriptFile.cs:1121–1129](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1121-L1129)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.AppendSingleAxisMoveDelay(System.Collections.Generic.List<string>, string, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| lines | System.Collections.Generic.List<string> | None | False /  |
| axis | string | None | False /  |
| delayMsec | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:617–617](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L617-L617) | AppendSingleAxisMoveDelay | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:623–623](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L623-L623) | AppendSingleAxisMoveDelay | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1128 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1128 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1123 | if | 조건에 따라 분기합니다: if (delayMsec <= 0.0) |
| 1125 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add($"MoveDelay([{axis}], {Format(delayMsec)})") |
| 1128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(delayMsec) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AppendSingleAxisMoveDelay"]
 N0["L1123 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResolveCoordinatedRampRate` · L1131–1144

[Drilling.File/Script/CAutomation1ScriptFile.cs:1131–1144](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1131-L1144)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.File.Script.CAutomation1ScriptFile.ResolveCoordinatedRampRate(double, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| xRampRate | double | None | False /  |
| yRampRate | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:488–488](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L488-L488) | ResolveCoordinatedRampRate | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1143 | Math.Min | resolved | double System.Math.Min(double, double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1133 | if | 조건에 따라 분기합니다: if (xRampRate <= 0.0) |
| 1135 | return | 호출자에게 값 또는 제어를 반환합니다: return yRampRate; |
| 1138 | if | 조건에 따라 분기합니다: if (yRampRate <= 0.0) |
| 1140 | return | 호출자에게 값 또는 제어를 반환합니다: return xRampRate; |
| 1143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(xRampRate, yRampRate) |
| 1143 | return | 호출자에게 값 또는 제어를 반환합니다: return Math.Min(xRampRate, yRampRate); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ResolveCoordinatedRampRate"]
 N0["L1133 if"]
 M -->|포함| N0
 N1["L1138 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ToAutomationSpeed` · L1146–1149

[Drilling.File/Script/CAutomation1ScriptFile.cs:1146–1149](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1146-L1149)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.File.Script.CAutomation1ScriptFile.ToAutomationSpeed(double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipeSpeed | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:553–553](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L553-L553) | ToAutomationSpeed | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:554–554](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L554-L554) | ToAutomationSpeed | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:555–555](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L555-L555) | ToAutomationSpeed | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1148 | return | 호출자에게 값 또는 제어를 반환합니다: return recipeSpeed; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadDelaySeconds` · L1151–1169

[Drilling.File/Script/CAutomation1ScriptFile.cs:1151–1169](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1151-L1169)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.File.Script.CAutomation1ScriptFile.ReadDelaySeconds(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| defaultSeconds | double | None | False /  |
| keys | string[] | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:491–491](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L491-L491) | ReadDelaySeconds | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1158 | keys.Where | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Where<string>(System.Func<string, bool>) |
| 1160 | parameters.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.TryGetValue(string, out string) |
| 1160 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 1165 | key.EndsWith | resolved | bool string.EndsWith(string, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Where(ShouldIncludeItem) |
| 1158 | foreach | 컬렉션 요소를 순회합니다: foreach (var key in keys.Where(ShouldIncludeItem)) |
| 1160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.TryGetValue(key, out var value) |
| 1160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(value, NumberStyles.Any, CultureInfo.InvariantCulture, out var result) |
| 1160 | if | 조건에 따라 분기합니다: if (!parameters.TryGetValue(key, out var value) &#124;&#124; !double.TryParse(value, NumberStyles.Any, CultureInfo.InvariantCulture, out var result)) |
| 1162 | continue | 다음 반복으로 진행합니다: continue; |
| 1165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: key.EndsWith("_MS", StringComparison.OrdinalIgnoreCase) |
| 1165 | conditional-expression | 조건에 따라 결과식을 선택합니다: key.EndsWith("_MS", StringComparison.OrdinalIgnoreCase) &#124;&#124; result > 10.0 ? result / 1000.0 : result |
| 1165 | return | 호출자에게 값 또는 제어를 반환합니다: return key.EndsWith("_MS", StringComparison.OrdinalIgnoreCase) &#124;&#124; result > 10.0 ? result / 1000.0 : result; |
| 1168 | return | 호출자에게 값 또는 제어를 반환합니다: return defaultSeconds; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadDelaySeconds"]
 N0["L1158 foreach"]
 M -->|포함| N0
 N1["L1160 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ShouldIncludeItem` · L1153–1156

[Drilling.File/Script/CAutomation1ScriptFile.cs:1153–1156](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1153-L1156)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool ShouldIncludeItem(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| key | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1155 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(key) |
| 1155 | return | 호출자에게 값 또는 제어를 반환합니다: return !string.IsNullOrWhiteSpace(key); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateHeadKeys` · L1171–1179

[Drilling.File/Script/CAutomation1ScriptFile.cs:1171–1179](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1171-L1179)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.File.Script.CAutomation1ScriptFile.CreateHeadKeys(int, params string[]) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| headNo | int | None | False /  |
| names | string[] | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L63-L63) | CreateHeadKeys | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:181–181](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L181-L181) | CreateHeadKeys | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:463–463](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L463-L463) | CreateHeadKeys | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:465–465](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L465-L465) | CreateHeadKeys | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:467–467](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L467-L467) | CreateHeadKeys | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:473–473](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L473-L473) | CreateHeadKeys | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:495–495](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L495-L495) | CreateHeadKeys | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:496–496](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L496-L496) | CreateHeadKeys | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:763–763](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L763-L763) | CreateHeadKeys | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:975–975](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L975-L975) | CreateHeadKeys | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1183–1183](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1183-L1183) | CreateHeadKeys | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1190–1190](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1190-L1190) | CreateHeadKeys | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1178 | names.Select(SelectItem).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1178 | names.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Select<string, string>(System.Func<string, string>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: names.Select(SelectItem).ToArray() |
| 1178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: names.Select(SelectItem) |
| 1178 | return | 호출자에게 값 또는 제어를 반환합니다: return names.Select(SelectItem).ToArray(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectItem` · L1173–1176

[Drilling.File/Script/CAutomation1ScriptFile.cs:1173–1176](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1173-L1176)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectItem(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| name | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1175 | return | 호출자에게 값 또는 제어를 반환합니다: return $"H{headNo:00}_{name}"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateEncoderScaleKeys` · L1181–1186

[Drilling.File/Script/CAutomation1ScriptFile.cs:1181–1186](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1181-L1186)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.File.Script.CAutomation1ScriptFile.CreateEncoderScaleKeys(int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| headNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:479–479](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L479-L479) | CreateEncoderScaleKeys | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1183 | CreateHeadKeys(headNo, "ENCODER_SCALE") .Concat(["SCAN_ENCODER_SCALE"]) .ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1183 | CreateHeadKeys(headNo, "ENCODER_SCALE") .Concat | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Concat<string>(System.Collections.Generic.IEnumerable<string>) |
| 1183 | CreateHeadKeys | resolved | System.Collections.Generic.IReadOnlyList<string> Drilling.File.Script.CAutomation1ScriptFile.CreateHeadKeys(int, params string[]) · Drilling.File/Script/CAutomation1ScriptFile.cs:1171 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateHeadKeys(headNo, "ENCODER_SCALE") |
| 1183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateHeadKeys(headNo, "ENCODER_SCALE") .Concat(["SCAN_ENCODER_SCALE"]) |
| 1183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateHeadKeys(headNo, "ENCODER_SCALE") .Concat(["SCAN_ENCODER_SCALE"]) .ToArray() |
| 1183 | return | 호출자에게 값 또는 제어를 반환합니다: return CreateHeadKeys(headNo, "ENCODER_SCALE") .Concat(["SCAN_ENCODER_SCALE"]) .ToArray(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateEncoderFeedbackFlipKeys` · L1188–1193

[Drilling.File/Script/CAutomation1ScriptFile.cs:1188–1193](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1188-L1193)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.File.Script.CAutomation1ScriptFile.CreateEncoderFeedbackFlipKeys(int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| headNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:487–487](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L487-L487) | CreateEncoderFeedbackFlipKeys | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1190 | CreateHeadKeys(headNo, "ENCODER_FEEDBACK_FLIP") .Concat(["SCAN_ENCODER_FEEDBACK_FLIP"]) .ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 1190 | CreateHeadKeys(headNo, "ENCODER_FEEDBACK_FLIP") .Concat | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Concat<string>(System.Collections.Generic.IEnumerable<string>) |
| 1190 | CreateHeadKeys | resolved | System.Collections.Generic.IReadOnlyList<string> Drilling.File.Script.CAutomation1ScriptFile.CreateHeadKeys(int, params string[]) · Drilling.File/Script/CAutomation1ScriptFile.cs:1171 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateHeadKeys(headNo, "ENCODER_FEEDBACK_FLIP") |
| 1190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateHeadKeys(headNo, "ENCODER_FEEDBACK_FLIP") .Concat(["SCAN_ENCODER_FEEDBACK_FLIP"]) |
| 1190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateHeadKeys(headNo, "ENCODER_FEEDBACK_FLIP") .Concat(["SCAN_ENCODER_FEEDBACK_FLIP"]) .ToArray() |
| 1190 | return | 호출자에게 값 또는 제어를 반환합니다: return CreateHeadKeys(headNo, "ENCODER_FEEDBACK_FLIP") .Concat(["SCAN_ENCODER_FEEDBACK_FLIP"]) .ToArray(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResolveParameterName` · L1195–1206

[Drilling.File/Script/CAutomation1ScriptFile.cs:1195–1206](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1195-L1206)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Script.CAutomation1ScriptFile.ResolveParameterName(System.Collections.Generic.IReadOnlyDictionary<string, string>, System.Collections.Generic.IEnumerable<string>, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| keys | System.Collections.Generic.IEnumerable<string> | None | False /  |
| defaultName | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:480–480](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L480-L480) | ResolveParameterName | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1199 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1199 | parameters.ContainsKey | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.ContainsKey(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1197 | foreach | 컬렉션 요소를 순회합니다: foreach (var key in keys) |
| 1199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(key) |
| 1199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.ContainsKey(key) |
| 1199 | if | 조건에 따라 분기합니다: if (!string.IsNullOrWhiteSpace(key) && parameters.ContainsKey(key)) |
| 1201 | return | 호출자에게 값 또는 제어를 반환합니다: return key; |
| 1205 | return | 호출자에게 값 또는 제어를 반환합니다: return defaultName; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ResolveParameterName"]
 N0["L1197 foreach"]
 M -->|포함| N0
 N1["L1199 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadText` · L1208–1224

[Drilling.File/Script/CAutomation1ScriptFile.cs:1208–1224](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1208-L1224)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Script.CAutomation1ScriptFile.ReadText(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, System.Collections.Generic.IEnumerable<string>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| defaultValue | string | None | False /  |
| keys | System.Collections.Generic.IEnumerable<string> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:463–463](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L463-L463) | ReadText | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:465–465](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L465-L465) | ReadText | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:467–467](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L467-L467) | ReadText | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:473–473](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L473-L473) | ReadText | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1215 | keys.Where | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Where<string>(System.Func<string, bool>) |
| 1217 | parameters.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.TryGetValue(string, out string) |
| 1217 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1219 | value.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Where(ShouldIncludeItem) |
| 1215 | foreach | 컬렉션 요소를 순회합니다: foreach (var key in keys.Where(ShouldIncludeItem)) |
| 1217 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.TryGetValue(key, out var value) |
| 1217 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(value) |
| 1217 | if | 조건에 따라 분기합니다: if (parameters.TryGetValue(key, out var value) && !string.IsNullOrWhiteSpace(value)) |
| 1219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim() |
| 1219 | return | 호출자에게 값 또는 제어를 반환합니다: return value.Trim(); |
| 1223 | return | 호출자에게 값 또는 제어를 반환합니다: return defaultValue; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadText"]
 N0["L1215 foreach"]
 M -->|포함| N0
 N1["L1217 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ShouldIncludeItem` · L1210–1213

[Drilling.File/Script/CAutomation1ScriptFile.cs:1210–1213](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1210-L1213)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool ShouldIncludeItem(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| key | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1212 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(key) |
| 1212 | return | 호출자에게 값 또는 제어를 반환합니다: return !string.IsNullOrWhiteSpace(key); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadDouble` · L1226–1229

[Drilling.File/Script/CAutomation1ScriptFile.cs:1226–1229](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1226-L1229)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.File.Script.CAutomation1ScriptFile.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| defaultValue | double | None | False /  |
| keys | string[] | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:492–492](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L492-L492) | ReadDouble | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:498–498](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L498-L498) | ReadDouble | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:932–932](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L932-L932) | ReadDouble | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:969–969](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L969-L969) | ReadDouble | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1080–1080](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1080-L1080) | ReadDouble | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1228 | ReadDouble | resolved | double Drilling.File.Script.CAutomation1ScriptFile.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, System.Collections.Generic.IEnumerable<string>) · Drilling.File/Script/CAutomation1ScriptFile.cs:1231 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDouble(parameters, defaultValue, (IEnumerable<string>)keys) |
| 1228 | return | 호출자에게 값 또는 제어를 반환합니다: return ReadDouble(parameters, defaultValue, (IEnumerable<string>)keys); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadDouble` · L1231–1247

[Drilling.File/Script/CAutomation1ScriptFile.cs:1231–1247](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1231-L1247)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.File.Script.CAutomation1ScriptFile.ReadDouble(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, System.Collections.Generic.IEnumerable<string>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| defaultValue | double | None | False /  |
| keys | System.Collections.Generic.IEnumerable<string> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:481–481](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L481-L481) | ReadDouble | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:495–495](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L495-L495) | ReadDouble | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:496–496](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L496-L496) | ReadDouble | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:763–763](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L763-L763) | ReadDouble | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:975–975](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L975-L975) | ReadDouble | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1228–1228](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1228-L1228) | ReadDouble | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1238 | keys.Where | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Where<string>(System.Func<string, bool>) |
| 1240 | parameters.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.TryGetValue(string, out string) |
| 1240 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Where(ShouldIncludeItem) |
| 1238 | foreach | 컬렉션 요소를 순회합니다: foreach (var key in keys.Where(ShouldIncludeItem)) |
| 1240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.TryGetValue(key, out var value) |
| 1240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(value, NumberStyles.Any, CultureInfo.InvariantCulture, out var result) |
| 1240 | if | 조건에 따라 분기합니다: if (parameters.TryGetValue(key, out var value) && double.TryParse(value, NumberStyles.Any, CultureInfo.InvariantCulture, out var result)) |
| 1242 | return | 호출자에게 값 또는 제어를 반환합니다: return result; |
| 1246 | return | 호출자에게 값 또는 제어를 반환합니다: return defaultValue; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadDouble"]
 N0["L1238 foreach"]
 M -->|포함| N0
 N1["L1240 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ShouldIncludeItem` · L1233–1236

[Drilling.File/Script/CAutomation1ScriptFile.cs:1233–1236](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1233-L1236)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool ShouldIncludeItem(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| key | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1235 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(key) |
| 1235 | return | 호출자에게 값 또는 제어를 반환합니다: return !string.IsNullOrWhiteSpace(key); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadOnOff` · L1249–1265

[Drilling.File/Script/CAutomation1ScriptFile.cs:1249–1265](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1249-L1265)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.File.Script.CAutomation1ScriptFile.ReadOnOff(System.Collections.Generic.IReadOnlyDictionary<string, string>, bool, System.Collections.Generic.IEnumerable<string>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| defaultValue | bool | None | False /  |
| keys | System.Collections.Generic.IEnumerable<string> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:452–452](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L452-L452) | ReadOnOff | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:487–487](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L487-L487) | ReadOnOff | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1253 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1258 | parameters.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.TryGetValue(string, out string) |
| 1260 | ParseOnOff | resolved | bool Drilling.File.Script.CAutomation1ScriptFile.ParseOnOff(string?, bool, string) · Drilling.File/Script/CAutomation1ScriptFile.cs:1267 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1251 | foreach | 컬렉션 요소를 순회합니다: foreach (var key in keys) |
| 1253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(key) |
| 1253 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(key)) |
| 1255 | continue | 다음 반복으로 진행합니다: continue; |
| 1258 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.TryGetValue(key, out var value) |
| 1258 | if | 조건에 따라 분기합니다: if (parameters.TryGetValue(key, out var value)) |
| 1260 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ParseOnOff(value, defaultValue, key) |
| 1260 | return | 호출자에게 값 또는 제어를 반환합니다: return ParseOnOff(value, defaultValue, key); |
| 1264 | return | 호출자에게 값 또는 제어를 반환합니다: return defaultValue; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadOnOff"]
 N0["L1251 foreach"]
 M -->|포함| N0
 N1["L1253 if"]
 N0 -->|포함| N1
 N2["L1258 if"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ParseOnOff` · L1267–1286

[Drilling.File/Script/CAutomation1ScriptFile.cs:1267–1286](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1267-L1286)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.File.Script.CAutomation1ScriptFile.ParseOnOff(string?, bool, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string? | None | False /  |
| defaultValue | bool | None | False /  |
| key | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1260–1260](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1260-L1260) | ParseOnOff | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1269 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1274 | value.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 1274 | value.Trim | resolved | string string.Trim() |
| 1285 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1269 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(value) |
| 1269 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(value)) |
| 1271 | return | 호출자에게 값 또는 제어를 반환합니다: return defaultValue; |
| 1274 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim().ToUpperInvariant() |
| 1274 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim() |
| 1274 | local-declaration | 지역 변수를 선언합니다: var normalized = value.Trim().ToUpperInvariant(); |
| 1274 | variable-initializer | 변수의 초기값을 지정합니다: normalized = value.Trim().ToUpperInvariant() |
| 1275 | if | 조건에 따라 분기합니다: if (normalized is "ON" or "TRUE" or "1" or "YES") |
| 1277 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 1280 | if | 조건에 따라 분기합니다: if (normalized is "OFF" or "FALSE" or "0" or "NO") |
| 1282 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1285 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"{key} must be ON or OFF. Current value: {value}") |
| 1285 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"{key} must be ON or OFF. Current value: {value}"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ParseOnOff"]
 N0["L1269 if"]
 M -->|포함| N0
 N1["L1275 if"]
 M -->|포함| N1
 N2["L1280 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadInt` · L1288–1291

[Drilling.File/Script/CAutomation1ScriptFile.cs:1288–1291](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1288-L1291)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.File.Script.CAutomation1ScriptFile.ReadInt(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, params string[]) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| defaultValue | int | None | False /  |
| keys | string[] | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:489–489](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L489-L489) | ReadInt | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:490–490](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L490-L490) | ReadInt | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1081–1081](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1081-L1081) | ReadInt | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1290 | ReadInt | resolved | int Drilling.File.Script.CAutomation1ScriptFile.ReadInt(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, System.Collections.Generic.IEnumerable<string>) · Drilling.File/Script/CAutomation1ScriptFile.cs:1293 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1290 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadInt(parameters, defaultValue, (IEnumerable<string>)keys) |
| 1290 | return | 호출자에게 값 또는 제어를 반환합니다: return ReadInt(parameters, defaultValue, (IEnumerable<string>)keys); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadInt` · L1293–1309

[Drilling.File/Script/CAutomation1ScriptFile.cs:1293–1309](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1293-L1309)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.File.Script.CAutomation1ScriptFile.ReadInt(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, System.Collections.Generic.IEnumerable<string>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| defaultValue | int | None | False /  |
| keys | System.Collections.Generic.IEnumerable<string> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1290–1290](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1290-L1290) | ReadInt | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1300 | keys.Where | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Where<string>(System.Func<string, bool>) |
| 1302 | parameters.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.TryGetValue(string, out string) |
| 1302 | int.TryParse | resolved | bool int.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1300 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Where(ShouldIncludeItem) |
| 1300 | foreach | 컬렉션 요소를 순회합니다: foreach (var key in keys.Where(ShouldIncludeItem)) |
| 1302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.TryGetValue(key, out var value) |
| 1302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(value, NumberStyles.Integer, CultureInfo.InvariantCulture, out var result) |
| 1302 | if | 조건에 따라 분기합니다: if (parameters.TryGetValue(key, out var value) && int.TryParse(value, NumberStyles.Integer, CultureInfo.InvariantCulture, out var result)) |
| 1304 | return | 호출자에게 값 또는 제어를 반환합니다: return result; |
| 1308 | return | 호출자에게 값 또는 제어를 반환합니다: return defaultValue; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadInt"]
 N0["L1300 foreach"]
 M -->|포함| N0
 N1["L1302 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ShouldIncludeItem` · L1295–1298

[Drilling.File/Script/CAutomation1ScriptFile.cs:1295–1298](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1295-L1298)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool ShouldIncludeItem(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| key | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1297 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1297 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(key) |
| 1297 | return | 호출자에게 값 또는 제어를 반환합니다: return !string.IsNullOrWhiteSpace(key); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadBool` · L1311–1314

[Drilling.File/Script/CAutomation1ScriptFile.cs:1311–1314](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1311-L1314)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.File.Script.CAutomation1ScriptFile.ReadBool(System.Collections.Generic.IReadOnlyDictionary<string, string>, bool, params string[]) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| defaultValue | bool | None | False /  |
| keys | string[] | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:140–140](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L140-L140) | ReadBool | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:237–237](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L237-L237) | ReadBool | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:462–462](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L462-L462) | ReadBool | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:497–497](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L497-L497) | ReadBool | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1097–1097](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1097-L1097) | ReadBool | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1313 | ReadBool | resolved | bool Drilling.File.Script.CAutomation1ScriptFile.ReadBool(System.Collections.Generic.IReadOnlyDictionary<string, string>, bool, System.Collections.Generic.IEnumerable<string>) · Drilling.File/Script/CAutomation1ScriptFile.cs:1316 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadBool(parameters, defaultValue, (IEnumerable<string>)keys) |
| 1313 | return | 호출자에게 값 또는 제어를 반환합니다: return ReadBool(parameters, defaultValue, (IEnumerable<string>)keys); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadBool` · L1316–1352

[Drilling.File/Script/CAutomation1ScriptFile.cs:1316–1352](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1316-L1352)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.File.Script.CAutomation1ScriptFile.ReadBool(System.Collections.Generic.IReadOnlyDictionary<string, string>, bool, System.Collections.Generic.IEnumerable<string>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| defaultValue | bool | None | False /  |
| keys | System.Collections.Generic.IEnumerable<string> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L63-L63) | ReadBool | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:181–181](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L181-L181) | ReadBool | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1313–1313](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1313-L1313) | ReadBool | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1323 | keys.Where | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Where<string>(System.Func<string, bool>) |
| 1325 | parameters.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.TryGetValue(string, out string) |
| 1325 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1330 | bool.TryParse | resolved | bool bool.TryParse(string?, out bool) |
| 1335 | int.TryParse | resolved | bool int.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out int) |
| 1340 | value.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1340 | value.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1340 | value.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1340 | value.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1345 | value.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1345 | value.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1345 | value.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1345 | value.Equals | resolved | bool string.Equals(string?, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1323 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Where(ShouldIncludeItem) |
| 1323 | foreach | 컬렉션 요소를 순회합니다: foreach (var key in keys.Where(ShouldIncludeItem)) |
| 1325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.TryGetValue(key, out var value) |
| 1325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(value) |
| 1325 | if | 조건에 따라 분기합니다: if (!parameters.TryGetValue(key, out var value) &#124;&#124; string.IsNullOrWhiteSpace(value)) |
| 1327 | continue | 다음 반복으로 진행합니다: continue; |
| 1330 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bool.TryParse(value, out var boolValue) |
| 1330 | if | 조건에 따라 분기합니다: if (bool.TryParse(value, out var boolValue)) |
| 1332 | return | 호출자에게 값 또는 제어를 반환합니다: return boolValue; |
| 1335 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(value, NumberStyles.Integer, CultureInfo.InvariantCulture, out var intValue) |
| 1335 | if | 조건에 따라 분기합니다: if (int.TryParse(value, NumberStyles.Integer, CultureInfo.InvariantCulture, out var intValue)) |
| 1337 | return | 호출자에게 값 또는 제어를 반환합니다: return intValue != 0; |
| 1340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Equals("Y", StringComparison.OrdinalIgnoreCase) |
| 1340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Equals("YES", StringComparison.OrdinalIgnoreCase) |
| 1340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Equals("ON", StringComparison.OrdinalIgnoreCase) |
| 1340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Equals("USE", StringComparison.OrdinalIgnoreCase) |
| 1340 | if | 조건에 따라 분기합니다: if (value.Equals("Y", StringComparison.OrdinalIgnoreCase) &#124;&#124; value.Equals("YES", StringComparison.OrdinalIgnoreCase) &#124;&#124; value.Equals("ON", StringComparison.OrdinalIgnoreCase) &#124;&#124; value.Equals("USE", StringComparison.OrdinalIg…) |
| 1342 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 1345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Equals("N", StringComparison.OrdinalIgnoreCase) |
| 1345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Equals("NO", StringComparison.OrdinalIgnoreCase) |
| 1345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Equals("OFF", StringComparison.OrdinalIgnoreCase) |
| 1345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Equals("UNUSE", StringComparison.OrdinalIgnoreCase) |
| 1345 | if | 조건에 따라 분기합니다: if (value.Equals("N", StringComparison.OrdinalIgnoreCase) &#124;&#124; value.Equals("NO", StringComparison.OrdinalIgnoreCase) &#124;&#124; value.Equals("OFF", StringComparison.OrdinalIgnoreCase) &#124;&#124; value.Equals("UNUSE", StringComparison.Ordinal…) |
| 1347 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 1351 | return | 호출자에게 값 또는 제어를 반환합니다: return defaultValue; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadBool"]
 N0["L1323 foreach"]
 M -->|포함| N0
 N1["L1325 if"]
 N0 -->|포함| N1
 N2["L1330 if"]
 N0 -->|포함| N2
 N3["L1335 if"]
 N0 -->|포함| N3
 N4["L1340 if"]
 N0 -->|포함| N4
 N5["L1345 if"]
 N0 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ShouldIncludeItem` · L1318–1321

[Drilling.File/Script/CAutomation1ScriptFile.cs:1318–1321](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1318-L1321)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool ShouldIncludeItem(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| key | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1320 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1320 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(key) |
| 1320 | return | 호출자에게 값 또는 제어를 반환합니다: return !string.IsNullOrWhiteSpace(key); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Format` · L1354–1357

[Drilling.File/Script/CAutomation1ScriptFile.cs:1354–1357](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1354-L1357)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:341–341](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L341-L341) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:343–343](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L343-L343) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:345–345](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L345-L345) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:347–347](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L347-L347) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:349–349](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L349-L349) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:351–351](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L351-L351) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:353–353](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L353-L353) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:355–355](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L355-L355) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:357–357](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L357-L357) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:359–359](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L359-L359) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:361–361](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L361-L361) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:363–363](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L363-L363) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:369–369](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L369-L369) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:371–371](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L371-L371) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:373–373](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L373-L373) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:375–375](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L375-L375) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:510–510](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L510-L510) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:510–510](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L510-L510) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:513–513](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L513-L513) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:547–547](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L547-L547) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:547–547](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L547-L547) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:549–549](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L549-L549) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:550–550](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L550-L550) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:552–552](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L552-L552) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:553–553](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L553-L553) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:554–554](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L554-L554) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:555–555](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L555-L555) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:564–564](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L564-L564) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:566–566](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L566-L566) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:567–567](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L567-L567) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:568–568](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L568-L568) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:569–569](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L569-L569) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:571–571](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L571-L571) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:601–601](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L601-L601) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:601–601](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L601-L601) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:611–611](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L611-L611) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:621–621](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L621-L621) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:744–744](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L744-L744) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:744–744](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L744-L744) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:952–952](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L952-L952) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:952–952](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L952-L952) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1000–1000](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1000-L1000) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1000–1000](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1000-L1000) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1035–1035](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1035-L1035) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1086–1086](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1086-L1086) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1128–1128](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1128-L1128) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1412–1412](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1412-L1412) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1623–1623](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1623-L1623) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1635–1635](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1635-L1635) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1639–1639](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1639-L1639) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1646–1646](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1646-L1646) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1650–1650](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1650-L1650) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1662–1662](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1662-L1662) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1666–1666](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1666-L1666) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1684–1684](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1684-L1684) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1684–1684](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1684-L1684) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1689–1689](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1689-L1689) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1690–1690](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1690-L1690) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1701–1701](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1701-L1701) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1702–1702](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1702-L1702) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1708–1708](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1708-L1708) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1716–1716](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1716-L1716) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1721–1721](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1721-L1721) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1733–1733](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1733-L1733) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1734–1734](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1734-L1734) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1736–1736](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1736-L1736) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1747–1747](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1747-L1747) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1832–1832](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1832-L1832) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1889–1889](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1889-L1889) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1910–1910](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1910-L1910) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1916–1916](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1916-L1916) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2061–2061](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2061-L2061) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2062–2062](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2062-L2062) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2073–2073](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2073-L2073) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2074–2074](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2074-L2074) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2096–2096](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2096-L2096) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2100–2100](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2100-L2100) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2107–2107](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2107-L2107) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2108–2108](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2108-L2108) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2120–2120](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2120-L2120) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2166–2166](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2166-L2166) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2174–2174](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2174-L2174) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2180–2180](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2180-L2180) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2180–2180](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2180-L2180) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2187–2187](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2187-L2187) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2192–2192](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2192-L2192) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2202–2202](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2202-L2202) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2202–2202](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2202-L2202) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2202–2202](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2202-L2202) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2202–2202](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2202-L2202) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2206–2206](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2206-L2206) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2206–2206](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2206-L2206) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2206–2206](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2206-L2206) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2206–2206](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2206-L2206) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2218–2218](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2218-L2218) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2225–2225](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2225-L2225) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2232–2232](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2232-L2232) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2232–2232](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2232-L2232) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2267–2267](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2267-L2267) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2336–2336](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2336-L2336) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2336–2336](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2336-L2336) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2350–2350](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2350-L2350) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2350–2350](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2350-L2350) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2358–2358](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2358-L2358) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2358–2358](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2358-L2358) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2379–2379](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2379-L2379) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2379–2379](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2379-L2379) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2379–2379](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2379-L2379) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2379–2379](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2379-L2379) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2386–2386](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2386-L2386) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2389–2389](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2389-L2389) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2389–2389](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2389-L2389) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2390–2390](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2390-L2390) | Format | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2407–2407](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2407-L2407) | Format | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1356 | value.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1356 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.ToString("0.######", CultureInfo.InvariantCulture) |
| 1356 | return | 호출자에게 값 또는 제어를 반환합니다: return value.ToString("0.######", CultureInfo.InvariantCulture); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateCsvLine` · L1359–1373

[Drilling.File/Script/CAutomation1ScriptFile.cs:1359–1373](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1359-L1373)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Script.CAutomation1ScriptFile.CreateCsvLine(params string?[]) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| values | string?[] | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:239–302](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L239-L302) | CreateCsvLine | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:315–378](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L315-L378) | CreateCsvLine | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1361 | new StringBuilder | resolved | System.Text.StringBuilder.StringBuilder() |
| 1366 | builder.Append | resolved | System.Text.StringBuilder System.Text.StringBuilder.Append(char) |
| 1369 | AppendCsvField | resolved | void Drilling.File.Script.CAutomation1ScriptFile.AppendCsvField(System.Text.StringBuilder, string?) · Drilling.File/Script/CAutomation1ScriptFile.cs:1375 |
| 1372 | builder.ToString | resolved · 동적 구현 선택 가능 | string System.Text.StringBuilder.ToString() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1361 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StringBuilder() |
| 1361 | local-declaration | 지역 변수를 선언합니다: var builder = new StringBuilder(); |
| 1361 | variable-initializer | 변수의 초기값을 지정합니다: builder = new StringBuilder() |
| 1362 | variable-initializer | 변수의 초기값을 지정합니다: index = 0 |
| 1362 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 0; index < values.Length; index++) |
| 1364 | if | 조건에 따라 분기합니다: if (index > 0) |
| 1366 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: builder.Append(',') |
| 1369 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AppendCsvField(builder, values[index]) |
| 1372 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: builder.ToString() |
| 1372 | return | 호출자에게 값 또는 제어를 반환합니다: return builder.ToString(); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CreateCsvLine"]
 N0["L1362 for"]
 M -->|포함| N0
 N1["L1364 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AppendCsvField` · L1375–1397

[Drilling.File/Script/CAutomation1ScriptFile.cs:1375–1397](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1375-L1397)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.AppendCsvField(System.Text.StringBuilder, string?) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| builder | System.Text.StringBuilder | None | False /  |
| value | string? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1369–1369](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1369-L1369) | AppendCsvField | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1378 | value.IndexOfAny | resolved | int string.IndexOfAny(char[]) |
| 1381 | builder.Append | resolved | System.Text.StringBuilder System.Text.StringBuilder.Append(string?) |
| 1385 | builder.Append | resolved | System.Text.StringBuilder System.Text.StringBuilder.Append(char) |
| 1390 | builder.Append | resolved | System.Text.StringBuilder System.Text.StringBuilder.Append(char) |
| 1393 | builder.Append | resolved | System.Text.StringBuilder System.Text.StringBuilder.Append(char) |
| 1396 | builder.Append | resolved | System.Text.StringBuilder System.Text.StringBuilder.Append(char) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1377 | assignment | 값을 대상에 대입합니다: value ??= "" |
| 1378 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.IndexOfAny([',', '"', '\r', '\n']) |
| 1378 | local-declaration | 지역 변수를 선언합니다: var needsQuote = value.IndexOfAny([',', '"', '\r', '\n']) >= 0; |
| 1378 | variable-initializer | 변수의 초기값을 지정합니다: needsQuote = value.IndexOfAny([',', '"', '\r', '\n']) >= 0 |
| 1379 | if | 조건에 따라 분기합니다: if (!needsQuote) |
| 1381 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: builder.Append(value) |
| 1382 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1385 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: builder.Append('"') |
| 1386 | foreach | 컬렉션 요소를 순회합니다: foreach (var character in value) |
| 1388 | if | 조건에 따라 분기합니다: if (character == '"') |
| 1390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: builder.Append('"') |
| 1393 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: builder.Append(character) |
| 1396 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: builder.Append('"') |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AppendCsvField"]
 N0["L1379 if"]
 M -->|포함| N0
 N1["L1386 foreach"]
 M -->|포함| N1
 N2["L1388 if"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsReservedBuildFileName` · L1399–1403

[Drilling.File/Script/CAutomation1ScriptFile.cs:1399–1403](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1399-L1403)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.File.Script.CAutomation1ScriptFile.IsReservedBuildFileName(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| fileName | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:876–876](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L876-L876) | IsReservedBuildFileName | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1401 | fileName.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 1402 | fileName.Equals | resolved | bool string.Equals(string?, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1401 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fileName.Equals(ProcessCoordinateListFileName, StringComparison.OrdinalIgnoreCase) |
| 1401 | return | 호출자에게 값 또는 제어를 반환합니다: return fileName.Equals(ProcessCoordinateListFileName, StringComparison.OrdinalIgnoreCase) &#124;&#124; fileName.Equals(ProcessShotCoordinateCsvFileName, StringComparison.OrdinalIgnoreCase); |
| 1402 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fileName.Equals(ProcessShotCoordinateCsvFileName, StringComparison.OrdinalIgnoreCase) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValidateEncoderScale` · L1405–1419

[Drilling.File/Script/CAutomation1ScriptFile.cs:1405–1419](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1405-L1419)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.ValidateEncoderScale(string, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| name | string | None | False /  |
| value | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:484–484](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L484-L484) | ValidateEncoderScale | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1407 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 1407 | Math.Abs | resolved | double System.Math.Abs(double) |
| 1409 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1412 | double.Parse | resolved | double double.Parse(string, System.Globalization.NumberStyles, System.IFormatProvider?) |
| 1412 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 1413 | Math.Abs | resolved | double System.Math.Abs(double) |
| 1414 | Math.Min | resolved | double System.Math.Min(double, double) |
| 1414 | Math.Max | resolved | double System.Math.Max(double, double) |
| 1414 | Math.Abs | resolved | double System.Math.Abs(double) |
| 1417 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1407 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(value) |
| 1407 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(value) |
| 1407 | if | 조건에 따라 분기합니다: if (!double.IsFinite(value) &#124;&#124; Math.Abs(value) < MinimumEncoderScaleMagnitude) |
| 1409 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"{name} must be a finite non-zero value at least {MinimumEncoderScaleMagnitude} in magnitude.") |
| 1409 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"{name} must be a finite non-zero value at least {MinimumEncoderScaleMagnitude} in magnitude."); |
| 1412 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.Parse(Format(value), NumberStyles.Float, CultureInfo.InvariantCulture) |
| 1412 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(value) |
| 1412 | local-declaration | 지역 변수를 선언합니다: var scriptValue = double.Parse(Format(value), NumberStyles.Float, CultureInfo.InvariantCulture); |
| 1412 | variable-initializer | 변수의 초기값을 지정합니다: scriptValue = double.Parse(Format(value), NumberStyles.Float, CultureInfo.InvariantCulture) |
| 1413 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(scriptValue - value) |
| 1413 | local-declaration | 지역 변수를 선언합니다: var scaleUnitError = Math.Abs(scriptValue - value) / MinimumEncoderScaleMagnitude; |
| 1413 | variable-initializer | 변수의 초기값을 지정합니다: scaleUnitError = Math.Abs(scriptValue - value) / MinimumEncoderScaleMagnitude |
| 1414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(0.499999, Math.Max(0.000001, Math.Abs(value) * 0.000000000001 / MinimumEncoderScaleMagnitude)) |
| 1414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0.000001, Math.Abs(value) * 0.000000000001 / MinimumEncoderScaleMagnitude) |
| 1414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(value) |
| 1414 | local-declaration | 지역 변수를 선언합니다: var scaleUnitTolerance = Math.Min(0.499999, Math.Max(0.000001, Math.Abs(value) * 0.000000000001 / MinimumEncoderScaleMagnitude)); |
| 1414 | variable-initializer | 변수의 초기값을 지정합니다: scaleUnitTolerance = Math.Min(0.499999, Math.Max(0.000001, Math.Abs(value) * 0.000000000001 / MinimumEncoderScaleMagnitude)) |
| 1415 | if | 조건에 따라 분기합니다: if (scaleUnitError > scaleUnitTolerance) |
| 1417 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"{name} must be aligned to {MinimumEncoderScaleMagnitude} resolution because Automation script output uses six decimal places.") |
| 1417 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"{name} must be aligned to {MinimumEncoderScaleMagnitude} resolution because Automation script output uses six decimal places."); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ValidateEncoderScale"]
 N0["L1407 if"]
 M -->|포함| N0
 N1["L1415 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValidateAeroScriptAxisName` · L1421–1440

[Drilling.File/Script/CAutomation1ScriptFile.cs:1421–1440](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1421-L1440)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Script.CAutomation1ScriptFile.ValidateAeroScriptAxisName(string, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| name | string | None | False /  |
| value | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:464–464](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L464-L464) | ValidateAeroScriptAxisName | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:466–466](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L466-L466) | ValidateAeroScriptAxisName | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:470–470](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L470-L470) | ValidateAeroScriptAxisName | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:476–476](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L476-L476) | ValidateAeroScriptAxisName | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1423 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1425 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 1428 | value.Trim | resolved | string string.Trim() |
| 1434 | normalized.All | resolved | bool System.Collections.Generic.IEnumerable<char>.All<char>(System.Func<char, bool>) |
| 1434 | char.IsAsciiLetter | resolved | bool char.IsAsciiLetter(char) |
| 1434 | normalized.All | resolved | bool System.Collections.Generic.IEnumerable<char>.All<char>(System.Func<char, bool>) |
| 1439 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1423 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(value) |
| 1423 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(value)) |
| 1425 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"{name} axis name is required.") |
| 1425 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"{name} axis name is required."); |
| 1428 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim() |
| 1428 | local-declaration | 지역 변수를 선언합니다: var normalized = value.Trim(); |
| 1428 | variable-initializer | 변수의 초기값을 지정합니다: normalized = value.Trim() |
| 1434 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: normalized.All(char.IsAsciiDigit) |
| 1434 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: char.IsAsciiLetter(normalized[0]) |
| 1434 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: normalized.All(MatchesItem) |
| 1434 | if | 조건에 따라 분기합니다: if (normalized.All(char.IsAsciiDigit) &#124;&#124; (char.IsAsciiLetter(normalized[0]) && normalized.All(MatchesItem))) |
| 1436 | return | 호출자에게 값 또는 제어를 반환합니다: return normalized; |
| 1439 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"{name} axis name must be a numeric axis number or start with a letter and use letters, numbers, and underscores only.") |
| 1439 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"{name} axis name must be a numeric axis number or start with a letter and use letters, numbers, and underscores only."); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ValidateAeroScriptAxisName"]
 N0["L1423 if"]
 M -->|포함| N0
 N1["L1434 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `MatchesItem` · L1429–1432

[Drilling.File/Script/CAutomation1ScriptFile.cs:1429–1432](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1429-L1432)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool MatchesItem(char) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| character | char | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1431 | char.IsAsciiLetter | resolved | bool char.IsAsciiLetter(char) |
| 1431 | char.IsAsciiDigit | resolved | bool char.IsAsciiDigit(char) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1431 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: char.IsAsciiLetter(character) |
| 1431 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: char.IsAsciiDigit(character) |
| 1431 | return | 호출자에게 값 또는 제어를 반환합니다: return char.IsAsciiLetter(character) &#124;&#124; char.IsAsciiDigit(character) &#124;&#124; character == '_'; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NormalizeFileName` · L1442–1451

[Drilling.File/Script/CAutomation1ScriptFile.cs:1442–1451](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1442-L1451)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Script.CAutomation1ScriptFile.NormalizeFileName(string?) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:254:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| fileName | string? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:46–46](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L46-L46) | NormalizeFileName | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1444 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1449 | Path.GetFileName | resolved | string? System.IO.Path.GetFileName(string?) |
| 1449 | fileName.Trim | resolved | string string.Trim() |
| 1450 | Path.HasExtension | resolved | bool System.IO.Path.HasExtension(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1444 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(fileName) |
| 1444 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(fileName)) |
| 1446 | return | 호출자에게 값 또는 제어를 반환합니다: return DefaultScriptFileName; |
| 1449 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(fileName.Trim()) |
| 1449 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fileName.Trim() |
| 1449 | local-declaration | 지역 변수를 선언합니다: var normalized = Path.GetFileName(fileName.Trim()); |
| 1449 | variable-initializer | 변수의 초기값을 지정합니다: normalized = Path.GetFileName(fileName.Trim()) |
| 1450 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.HasExtension(normalized) |
| 1450 | conditional-expression | 조건에 따라 결과식을 선택합니다: Path.HasExtension(normalized) ? normalized : $"{normalized}.ascript" |
| 1450 | return | 호출자에게 값 또는 제어를 반환합니다: return Path.HasExtension(normalized) ? normalized : $"{normalized}.ascript"; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["NormalizeFileName"]
 N0["L1444 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_scriptDirectory` · L1455–1455

[Drilling.File/Script/CAutomation1ScriptFile.cs:1455–1455](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1455-L1455)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script._scriptDirectory |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lines` · L1456–1456

[Drilling.File/Script/CAutomation1ScriptFile.cs:1456–1456](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1456-L1456)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.List<string> Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script._lines |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.List<string> |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1456 | variable-initializer | 변수의 초기값을 지정합니다: _lines = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_xAxis` · L1457–1457

[Drilling.File/Script/CAutomation1ScriptFile.cs:1457–1457](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1457-L1457)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script._xAxis |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1457 | variable-initializer | 변수의 초기값을 지정합니다: _xAxis = "X" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_yAxis` · L1458–1458

[Drilling.File/Script/CAutomation1ScriptFile.cs:1458–1458](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1458-L1458)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script._yAxis |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1458 | variable-initializer | 변수의 초기값을 지정합니다: _yAxis = "Y" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_laserAxis` · L1459–1459

[Drilling.File/Script/CAutomation1ScriptFile.cs:1459–1459](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1459-L1459)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script._laserAxis |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1459 | variable-initializer | 변수의 초기값을 지정합니다: _laserAxis = "X" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_stageXAxis` · L1460–1460

[Drilling.File/Script/CAutomation1ScriptFile.cs:1460–1460](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1460-L1460)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script._stageXAxis |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1460 | variable-initializer | 변수의 초기값을 지정합니다: _stageXAxis = "STAGE_X" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_stageYAxis` · L1461–1461

[Drilling.File/Script/CAutomation1ScriptFile.cs:1461–1461](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1461-L1461)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script._stageYAxis |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1461 | variable-initializer | 변수의 초기값을 지정합니다: _stageYAxis = "STAGE_Y" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_deviceNo` · L1462–1462

[Drilling.File/Script/CAutomation1ScriptFile.cs:1462–1462](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1462-L1462)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script._deviceNo |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_pointCount` · L1463–1463

[Drilling.File/Script/CAutomation1ScriptFile.cs:1463–1463](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1463-L1463)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script._pointCount |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_currentX` · L1464–1464

[Drilling.File/Script/CAutomation1ScriptFile.cs:1464–1464](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1464-L1464)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script._currentX |
| 접근/수식자 | Private / private |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_currentY` · L1465–1465

[Drilling.File/Script/CAutomation1ScriptFile.cs:1465–1465](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1465-L1465)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script._currentY |
| 접근/수식자 | Private / private |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_laserOutputPeriod` · L1466–1466

[Drilling.File/Script/CAutomation1ScriptFile.cs:1466–1466](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1466-L1466)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script._laserOutputPeriod |
| 접근/수식자 | Private / private |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_jumpSpeedMeterPerSec` · L1467–1467

[Drilling.File/Script/CAutomation1ScriptFile.cs:1467–1467](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1467-L1467)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script._jumpSpeedMeterPerSec |
| 접근/수식자 | Private / private |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_markSpeedMeterPerSec` · L1468–1468

[Drilling.File/Script/CAutomation1ScriptFile.cs:1468–1468](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1468-L1468)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script._markSpeedMeterPerSec |
| 접근/수식자 | Private / private |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_tactTime` · L1469–1469

[Drilling.File/Script/CAutomation1ScriptFile.cs:1469–1469](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1469-L1469)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script._tactTime |
| 접근/수식자 | Private / private |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_nMarkDriveLaserControl` · L1470–1470

[Drilling.File/Script/CAutomation1ScriptFile.cs:1470–1470](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1470-L1470)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script._nMarkDriveLaserControl |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_scanPlannerStageEncoderMode` · L1471–1471

[Drilling.File/Script/CAutomation1ScriptFile.cs:1471–1471](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1471-L1471)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script._scanPlannerStageEncoderMode |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_createdAt` · L1472–1472

[Drilling.File/Script/CAutomation1ScriptFile.cs:1472–1472](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1472-L1472)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.DateTimeOffset Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script._createdAt |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.DateTimeOffset |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1472 | variable-initializer | 변수의 초기값을 지정합니다: _createdAt = DateTimeOffset.Now |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L1473–1477

[Drilling.File/Script/CAutomation1ScriptFile.cs:1473–1477](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1473-L1477)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.CAutomation1Script(string, string) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| scriptDirectory | string | None | False /  |
| fileName | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:46–46](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L46-L46) | new CAutomation1Script | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1475 | assignment | 값을 대상에 대입합니다: _scriptDirectory = scriptDirectory |
| 1476 | assignment | 값을 대상에 대입합니다: FileName = fileName |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `FileName` · L1479–1479

[Drilling.File/Script/CAutomation1ScriptFile.cs:1479–1479](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1479-L1479)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.FileName |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_FileName` · L1479–1479

[Drilling.File/Script/CAutomation1ScriptFile.cs:1479–1479](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1479-L1479)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.FileName.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `FilePath` · L1481–1487

[Drilling.File/Script/CAutomation1ScriptFile.cs:1481–1487](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1481-L1487)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.FilePath |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_FilePath` · L1483–1486

[Drilling.File/Script/CAutomation1ScriptFile.cs:1483–1486](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1483-L1486)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.FilePath.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1485 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1485 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_scriptDirectory, FileName) |
| 1485 | return | 호출자에게 값 또는 제어를 반환합니다: return Path.Combine(_scriptDirectory, FileName); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Lines` · L1489–1495

[Drilling.File/Script/CAutomation1ScriptFile.cs:1489–1495](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1489-L1495)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.Lines |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Lines` · L1491–1494

[Drilling.File/Script/CAutomation1ScriptFile.cs:1491–1494](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1491-L1494)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.Lines.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1493 | return | 호출자에게 값 또는 제어를 반환합니다: return _lines; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Clear` · L1497–1516

[Drilling.File/Script/CAutomation1ScriptFile.cs:1497–1516](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1497-L1516)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.Clear() |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1499 | _lines.Clear | resolved | void System.Collections.Generic.List<string>.Clear() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1499 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Clear() |
| 1500 | assignment | 값을 대상에 대입합니다: _pointCount = 0 |
| 1501 | assignment | 값을 대상에 대입합니다: _currentX = 0.0 |
| 1502 | assignment | 값을 대상에 대입합니다: _currentY = 0.0 |
| 1503 | assignment | 값을 대상에 대입합니다: _createdAt = DateTimeOffset.Now |
| 1504 | assignment | 값을 대상에 대입합니다: _xAxis = "X" |
| 1505 | assignment | 값을 대상에 대입합니다: _yAxis = "Y" |
| 1506 | assignment | 값을 대상에 대입합니다: _laserAxis = "X" |
| 1507 | assignment | 값을 대상에 대입합니다: _stageXAxis = "STAGE_X" |
| 1508 | assignment | 값을 대상에 대입합니다: _stageYAxis = "STAGE_Y" |
| 1509 | assignment | 값을 대상에 대입합니다: _deviceNo = 0 |
| 1510 | assignment | 값을 대상에 대입합니다: _laserOutputPeriod = 0.0 |
| 1511 | assignment | 값을 대상에 대입합니다: _jumpSpeedMeterPerSec = 0.0 |
| 1512 | assignment | 값을 대상에 대입합니다: _markSpeedMeterPerSec = 0.0 |
| 1513 | assignment | 값을 대상에 대입합니다: _tactTime = 0.0 |
| 1514 | assignment | 값을 대상에 대입합니다: _nMarkDriveLaserControl = false |
| 1515 | assignment | 값을 대상에 대입합니다: _scanPlannerStageEncoderMode = false |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AddLine` · L1518–1524

[Drilling.File/Script/CAutomation1ScriptFile.cs:1518–1524](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1518-L1524)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.AddLine(string) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| line | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1520 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1522 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1520 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(line) |
| 1520 | if | 조건에 따라 분기합니다: if (!string.IsNullOrWhiteSpace(line)) |
| 1522 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add(line) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AddLine"]
 N0["L1520 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Start` · L1526–1536

[Drilling.File/Script/CAutomation1ScriptFile.cs:1526–1536](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1526-L1536)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.Start(string) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| title | string | None | True / "" |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1529 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 1531 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1531 | title.Trim | resolved | string string.Trim() |
| 1534 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1535 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1528 | assignment | 값을 대상에 대입합니다: _createdAt = DateTimeOffset.Now |
| 1529 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(title) |
| 1529 | if | 조건에 따라 분기합니다: if (!string.IsNullOrWhiteSpace(title)) |
| 1531 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"// {title.Trim()}") |
| 1531 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: title.Trim() |
| 1534 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"// CreatedAt={_createdAt:yyyy-MM-dd HH:mm:ss.fff zzz}") |
| 1535 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add("program") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Start"]
 N0["L1529 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetDeviceNo` · L1538–1541

[Drilling.File/Script/CAutomation1ScriptFile.cs:1538–1541](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1538-L1541)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetDeviceNo(int) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| deviceNo | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1540 | Math.Max | resolved | int System.Math.Max(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1540 | assignment | 값을 대상에 대입합니다: _deviceNo = Math.Max(0, deviceNo) |
| 1540 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, deviceNo) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetNMarkDriveLaserControl` · L1543–1546

[Drilling.File/Script/CAutomation1ScriptFile.cs:1543–1546](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1543-L1546)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetNMarkDriveLaserControl(bool) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| use | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1545 | assignment | 값을 대상에 대입합니다: _nMarkDriveLaserControl = use |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetScanPlannerStageEncoderMode` · L1548–1551

[Drilling.File/Script/CAutomation1ScriptFile.cs:1548–1551](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1548-L1551)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetScanPlannerStageEncoderMode(bool) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| use | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1550 | assignment | 값을 대상에 대입합니다: _scanPlannerStageEncoderMode = use |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DefaultSetting` · L1553–1578

[Drilling.File/Script/CAutomation1ScriptFile.cs:1553–1578](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1553-L1578)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.DefaultSetting(double, int, int, bool) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| scannerAcc | double | None | True / 500000 |
| motionUpdateRate | int | None | True / 0 |
| executeLineCount | int | None | True / 110 |
| resetPso | bool | None | True / true |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1555 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1556 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1557 | SetMoveBlending | resolved · 동적 구현 선택 가능 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetMoveBlending(bool) · Drilling.File/Script/CAutomation1ScriptFile.cs:1857 |
| 1558 | SetWaitModeAuto | resolved · 동적 구현 선택 가능 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetWaitModeAuto() · Drilling.File/Script/CAutomation1ScriptFile.cs:1872 |
| 1559 | SetAbsoluteMode | resolved · 동적 구현 선택 가능 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetAbsoluteMode() · Drilling.File/Script/CAutomation1ScriptFile.cs:1862 |
| 1560 | SetScannerAcc | resolved · 동적 구현 선택 가능 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetScannerAcc(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1725 |
| 1563 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1564 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1565 | SetLaserMode | resolved · 동적 구현 선택 가능 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetLaserMode(int) · Drilling.File/Script/CAutomation1ScriptFile.cs:1672 |
| 1570 | SetMoveUpdateRate | resolved · 동적 구현 선택 가능 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetMoveUpdateRate(int) · Drilling.File/Script/CAutomation1ScriptFile.cs:1919 |
| 1573 | SetExecuteLineCount | resolved · 동적 구현 선택 가능 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetExecuteLineCount(int) · Drilling.File/Script/CAutomation1ScriptFile.cs:1896 |
| 1576 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1555 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add("SetupTaskDistanceUnits(DistanceUnits.Primary)") |
| 1556 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add("SetupTaskTimeUnits(TimeUnits.Seconds)") |
| 1557 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetMoveBlending(true) |
| 1558 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetWaitModeAuto() |
| 1559 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetAbsoluteMode() |
| 1560 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetScannerAcc(scannerAcc) |
| 1561 | if | 조건에 따라 분기합니다: if (!_nMarkDriveLaserControl) |
| 1563 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"GalvoConfigureLaserOutputPeriod({_laserAxis}, 0)") |
| 1564 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"GalvoConfigureLaser1PulseWidth({_laserAxis}, 0)") |
| 1565 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetLaserMode(0) |
| 1568 | if | 조건에 따라 분기합니다: if (motionUpdateRate > 0) |
| 1570 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetMoveUpdateRate(motionUpdateRate) |
| 1573 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetExecuteLineCount(executeLineCount) |
| 1574 | if | 조건에 따라 분기합니다: if (resetPso && !_nMarkDriveLaserControl) |
| 1576 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"PsoReset({_laserAxis})") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DefaultSetting"]
 N0["L1561 if"]
 M -->|포함| N0
 N1["L1568 if"]
 M -->|포함| N1
 N2["L1574 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DefaultFigureScanSetting` · L1580–1603

[Drilling.File/Script/CAutomation1ScriptFile.cs:1580–1603](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1580-L1603)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.DefaultFigureScanSetting(int, int, bool) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| motionUpdateRate | int | None | True / 100 |
| executeLineCount | int | None | True / 110 |
| moveToCenter | bool | None | True / true |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1582 | SetIFOV | resolved · 동적 구현 선택 가능 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetIFOV(bool) · Drilling.File/Script/CAutomation1ScriptFile.cs:1750 |
| 1583 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1584 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1585 | SetMoveBlending | resolved · 동적 구현 선택 가능 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetMoveBlending(bool) · Drilling.File/Script/CAutomation1ScriptFile.cs:1857 |
| 1586 | SetWaitModeAuto | resolved · 동적 구현 선택 가능 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetWaitModeAuto() · Drilling.File/Script/CAutomation1ScriptFile.cs:1872 |
| 1587 | SetAbsoluteMode | resolved · 동적 구현 선택 가능 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetAbsoluteMode() · Drilling.File/Script/CAutomation1ScriptFile.cs:1862 |
| 1590 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1591 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1592 | SetLaserMode | resolved · 동적 구현 선택 가능 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetLaserMode(int) · Drilling.File/Script/CAutomation1ScriptFile.cs:1672 |
| 1595 | SetMoveUpdateRate | resolved · 동적 구현 선택 가능 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetMoveUpdateRate(int) · Drilling.File/Script/CAutomation1ScriptFile.cs:1919 |
| 1596 | SetExecuteLineCount | resolved · 동적 구현 선택 가능 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetExecuteLineCount(int) · Drilling.File/Script/CAutomation1ScriptFile.cs:1896 |
| 1599 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1602 | GCodeMove | resolved · 동적 구현 선택 가능 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.GCodeMove(double, double) · Drilling.File/Script/CAutomation1ScriptFile.cs:2356 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1582 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetIFOV(false) |
| 1583 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add("SetupTaskDistanceUnits(DistanceUnits.Primary)") |
| 1584 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add("SetupTaskTimeUnits(TimeUnits.Seconds)") |
| 1585 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetMoveBlending(false) |
| 1586 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetWaitModeAuto() |
| 1587 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetAbsoluteMode() |
| 1588 | if | 조건에 따라 분기합니다: if (!_nMarkDriveLaserControl) |
| 1590 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"GalvoConfigureLaserOutputPeriod({_laserAxis}, 0)") |
| 1591 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"GalvoConfigureLaser1PulseWidth({_laserAxis}, 0)") |
| 1592 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetLaserMode(0) |
| 1595 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetMoveUpdateRate(motionUpdateRate) |
| 1596 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetExecuteLineCount(executeLineCount) |
| 1597 | if | 조건에 따라 분기합니다: if (!_nMarkDriveLaserControl) |
| 1599 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"PsoReset ({_laserAxis})") |
| 1602 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GCodeMove(0.0, 0.0) |
| 1602 | if | 조건에 따라 분기합니다: if (moveToCenter) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DefaultFigureScanSetting"]
 N0["L1588 if"]
 M -->|포함| N0
 N1["L1597 if"]
 M -->|포함| N1
 N2["L1602 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetAxis` · L1605–1610

[Drilling.File/Script/CAutomation1ScriptFile.cs:1605–1610](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1605-L1610)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetAxis(string, string, string?) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| xAxis | string | None | False /  |
| yAxis | string | None | False /  |
| laserAxis | string? | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1607 | NormalizeAxis | resolved | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.NormalizeAxis(string?, string) · Drilling.File/Script/CAutomation1ScriptFile.cs:2514 |
| 1608 | NormalizeAxis | resolved | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.NormalizeAxis(string?, string) · Drilling.File/Script/CAutomation1ScriptFile.cs:2514 |
| 1609 | NormalizeAxis | resolved | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.NormalizeAxis(string?, string) · Drilling.File/Script/CAutomation1ScriptFile.cs:2514 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1607 | assignment | 값을 대상에 대입합니다: _xAxis = NormalizeAxis(xAxis, "X") |
| 1607 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxis(xAxis, "X") |
| 1608 | assignment | 값을 대상에 대입합니다: _yAxis = NormalizeAxis(yAxis, "Y") |
| 1608 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxis(yAxis, "Y") |
| 1609 | assignment | 값을 대상에 대입합니다: _laserAxis = NormalizeAxis(laserAxis, _xAxis) |
| 1609 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxis(laserAxis, _xAxis) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetStageAxis` · L1612–1616

[Drilling.File/Script/CAutomation1ScriptFile.cs:1612–1616](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1612-L1616)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetStageAxis(string, string) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| xAxis | string | None | False /  |
| yAxis | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1614 | NormalizeAxis | resolved | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.NormalizeAxis(string?, string) · Drilling.File/Script/CAutomation1ScriptFile.cs:2514 |
| 1615 | NormalizeAxis | resolved | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.NormalizeAxis(string?, string) · Drilling.File/Script/CAutomation1ScriptFile.cs:2514 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1614 | assignment | 값을 대상에 대입합니다: _stageXAxis = NormalizeAxis(xAxis, "STAGE_X") |
| 1614 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxis(xAxis, "STAGE_X") |
| 1615 | assignment | 값을 대상에 대입합니다: _stageYAxis = NormalizeAxis(yAxis, "STAGE_Y") |
| 1615 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxis(yAxis, "STAGE_Y") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetFrequency` · L1618–1625

[Drilling.File/Script/CAutomation1ScriptFile.cs:1618–1625](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1618-L1625)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetFrequency(double) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| frequencyKhz | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1620 | CalculateLaserPeriod | resolved | double Drilling.File.Script.CAutomation1ScriptFile.CalculateLaserPeriod(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1105 |
| 1623 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1623 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1620 | assignment | 값을 대상에 대입합니다: _laserOutputPeriod = CalculateLaserPeriod(frequencyKhz) |
| 1620 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CalculateLaserPeriod(frequencyKhz) |
| 1621 | if | 조건에 따라 분기합니다: if (!_nMarkDriveLaserControl) |
| 1623 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"GalvoConfigureLaserOutputPeriod({_laserAxis}, {Format(_laserOutputPeriod)})") |
| 1623 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(_laserOutputPeriod) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetFrequency"]
 N0["L1621 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetLaserPower` · L1627–1641

[Drilling.File/Script/CAutomation1ScriptFile.cs:1627–1641](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1627-L1641)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetLaserPower(double, double, bool) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| powerPercent | double | None | False /  |
| outputRate | double | None | True / 100 |
| analogOutputUse | bool | None | True / false |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1631 | SetMoveDelay | resolved · 동적 구현 선택 가능 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetMoveDelay(double, bool, bool) · Drilling.File/Script/CAutomation1ScriptFile.cs:1877 |
| 1635 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1635 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 1639 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1639 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1629 | if | 조건에 따라 분기합니다: if (!_nMarkDriveLaserControl) |
| 1631 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetMoveDelay(1.0, false) |
| 1634 | local-declaration | 지역 변수를 선언합니다: var voltage = (powerPercent / 100.0) * 10.0 * (outputRate / 100.0); |
| 1634 | variable-initializer | 변수의 초기값을 지정합니다: voltage = (powerPercent / 100.0) * 10.0 * (outputRate / 100.0) |
| 1635 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"AnalogOutputSet({_laserAxis}, 0, {Format(voltage)})") |
| 1635 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(voltage) |
| 1636 | if | 조건에 따라 분기합니다: if (!_nMarkDriveLaserControl) |
| 1638 | local-declaration | 지역 변수를 선언합니다: var pulseWidth = _laserOutputPeriod * (powerPercent / 100.0) * (outputRate / 100.0); |
| 1638 | variable-initializer | 변수의 초기값을 지정합니다: pulseWidth = _laserOutputPeriod * (powerPercent / 100.0) * (outputRate / 100.0) |
| 1639 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"GalvoConfigureLaser1PulseWidth({_laserAxis}, {Format(pulseWidth)})") |
| 1639 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(pulseWidth) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetLaserPower"]
 N0["L1629 if"]
 M -->|포함| N0
 N1["L1636 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetLaserPowerNoDelay` · L1643–1652

[Drilling.File/Script/CAutomation1ScriptFile.cs:1643–1652](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1643-L1652)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetLaserPowerNoDelay(double, double) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| powerPercent | double | None | False /  |
| outputRate | double | None | True / 100 |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1646 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1646 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 1650 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1650 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1645 | local-declaration | 지역 변수를 선언합니다: var voltage = (powerPercent / 100.0) * 10.0 * (outputRate / 100.0); |
| 1645 | variable-initializer | 변수의 초기값을 지정합니다: voltage = (powerPercent / 100.0) * 10.0 * (outputRate / 100.0) |
| 1646 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"AnalogOutputSet({_laserAxis}, 0, {Format(voltage)})") |
| 1646 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(voltage) |
| 1647 | if | 조건에 따라 분기합니다: if (!_nMarkDriveLaserControl) |
| 1649 | local-declaration | 지역 변수를 선언합니다: var pulseWidth = _laserOutputPeriod * (powerPercent / 100.0) * (outputRate / 100.0); |
| 1649 | variable-initializer | 변수의 초기값을 지정합니다: pulseWidth = _laserOutputPeriod * (powerPercent / 100.0) * (outputRate / 100.0) |
| 1650 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"GalvoConfigureLaser1PulseWidth({_laserAxis}, {Format(pulseWidth)})") |
| 1650 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(pulseWidth) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetLaserPowerNoDelay"]
 N0["L1647 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetPulseOnTimeLaserPower` · L1654–1670

[Drilling.File/Script/CAutomation1ScriptFile.cs:1654–1670](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1654-L1670)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetPulseOnTimeLaserPower(double, double, double) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| powerPercent | double | None | False /  |
| dutyPercent | double | None | False /  |
| outputRate | double | None | True / 100 |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1658 | SetMoveDelay | resolved · 동적 구현 선택 가능 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetMoveDelay(double, bool, bool) · Drilling.File/Script/CAutomation1ScriptFile.cs:1877 |
| 1662 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1662 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 1666 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1666 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 1669 | SetLaserMode | resolved · 동적 구현 선택 가능 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetLaserMode(int) · Drilling.File/Script/CAutomation1ScriptFile.cs:1672 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1656 | if | 조건에 따라 분기합니다: if (!_nMarkDriveLaserControl) |
| 1658 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetMoveDelay(1.0, false) |
| 1661 | local-declaration | 지역 변수를 선언합니다: var voltage = (powerPercent / 100.0) * 10.0 * (outputRate / 100.0); |
| 1661 | variable-initializer | 변수의 초기값을 지정합니다: voltage = (powerPercent / 100.0) * 10.0 * (outputRate / 100.0) |
| 1662 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"AnalogOutputSet({_laserAxis}, 0, {Format(voltage)})") |
| 1662 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(voltage) |
| 1663 | if | 조건에 따라 분기합니다: if (!_nMarkDriveLaserControl) |
| 1665 | local-declaration | 지역 변수를 선언합니다: var pulseWidth = _laserOutputPeriod * (dutyPercent / 100.0); |
| 1665 | variable-initializer | 변수의 초기값을 지정합니다: pulseWidth = _laserOutputPeriod * (dutyPercent / 100.0) |
| 1666 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"GalvoConfigureLaser1PulseWidth({_laserAxis}, {Format(pulseWidth)})") |
| 1666 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(pulseWidth) |
| 1669 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetLaserMode(0) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetPulseOnTimeLaserPower"]
 N0["L1656 if"]
 M -->|포함| N0
 N1["L1663 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetLaserMode` · L1672–1678

[Drilling.File/Script/CAutomation1ScriptFile.cs:1672–1678](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1672-L1678)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetLaserMode(int) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| mode | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1565–1565](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1565-L1565) | SetLaserMode | True |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1592–1592](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1592-L1592) | SetLaserMode | True |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1669–1669](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1669-L1669) | SetLaserMode | True |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1676 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1674 | if | 조건에 따라 분기합니다: if (!_nMarkDriveLaserControl) |
| 1676 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"GalvoConfigureLaserMode({_laserAxis}, {mode})") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetLaserMode"]
 N0["L1674 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetLaserDelay` · L1680–1685

[Drilling.File/Script/CAutomation1ScriptFile.cs:1680–1685](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1680-L1685)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetLaserDelay(double, double) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| onDelay | double | None | False /  |
| offDelay | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1684 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1684 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 1684 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1684 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"GalvoConfigureLaserDelays({_laserAxis}, {Format(onDelay)}, {Format(offDelay)})") |
| 1684 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(onDelay) |
| 1684 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(offDelay) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetJumpSpeed` · L1687–1692

[Drilling.File/Script/CAutomation1ScriptFile.cs:1687–1692](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1687-L1692)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetJumpSpeed(double) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| speedMeterPerSec | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1689 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1689 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 1690 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1690 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1689 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"SetupAxisSpeed({_xAxis}, {Format(speedMeterPerSec * 1000.0)})") |
| 1689 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(speedMeterPerSec * 1000.0) |
| 1690 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"SetupAxisSpeed({_yAxis}, {Format(speedMeterPerSec * 1000.0)})") |
| 1690 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(speedMeterPerSec * 1000.0) |
| 1691 | assignment | 값을 대상에 대입합니다: _jumpSpeedMeterPerSec = speedMeterPerSec |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetJumpSpeedRate` · L1694–1704

[Drilling.File/Script/CAutomation1ScriptFile.cs:1694–1704](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1694-L1704)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetJumpSpeedRate(double, double) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| speedMeterPerSec | double | None | False /  |
| rate | double | None | True / 1 |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1701 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1701 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 1702 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1702 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1696 | if | 조건에 따라 분기합니다: if (rate < 1.0) |
| 1698 | assignment | 값을 대상에 대입합니다: rate = 1.0 |
| 1701 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"SetupAxisSpeed({_xAxis}, {Format(speedMeterPerSec * rate * 1000.0)})") |
| 1701 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(speedMeterPerSec * rate * 1000.0) |
| 1702 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"SetupAxisSpeed({_yAxis}, {Format(speedMeterPerSec * rate * 1000.0)})") |
| 1702 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(speedMeterPerSec * rate * 1000.0) |
| 1703 | assignment | 값을 대상에 대입합니다: _jumpSpeedMeterPerSec = speedMeterPerSec |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetJumpSpeedRate"]
 N0["L1696 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetMarkSpeed` · L1706–1710

[Drilling.File/Script/CAutomation1ScriptFile.cs:1706–1710](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1706-L1710)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetMarkSpeed(double) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| speedMeterPerSec | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1708 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1708 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1708 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"SetupCoordinatedSpeed({Format(speedMeterPerSec * 1000.0)})") |
| 1708 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(speedMeterPerSec * 1000.0) |
| 1709 | assignment | 값을 대상에 대입합니다: _markSpeedMeterPerSec = speedMeterPerSec |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetStageSpeed` · L1712–1723

[Drilling.File/Script/CAutomation1ScriptFile.cs:1712–1723](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1712-L1723)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetStageSpeed(double, double) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| speedX | double | None | False /  |
| speedY | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1714 | IsUsableAxis | resolved | bool Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.IsUsableAxis(string?) · Drilling.File/Script/CAutomation1ScriptFile.cs:2519 |
| 1716 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1716 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 1719 | IsUsableAxis | resolved | bool Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.IsUsableAxis(string?) · Drilling.File/Script/CAutomation1ScriptFile.cs:2519 |
| 1721 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1721 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1714 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsUsableAxis(_stageXAxis) |
| 1714 | if | 조건에 따라 분기합니다: if (IsUsableAxis(_stageXAxis)) |
| 1716 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"SetupAxisSpeed({_stageXAxis}, {Format(speedX)})") |
| 1716 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(speedX) |
| 1719 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsUsableAxis(_stageYAxis) |
| 1719 | if | 조건에 따라 분기합니다: if (IsUsableAxis(_stageYAxis)) |
| 1721 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"SetupAxisSpeed({_stageYAxis}, {Format(speedY)})") |
| 1721 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(speedY) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetStageSpeed"]
 N0["L1714 if"]
 M -->|포함| N0
 N1["L1719 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetScannerAcc` · L1725–1737

[Drilling.File/Script/CAutomation1ScriptFile.cs:1725–1737](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1725-L1737)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetScannerAcc(double) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| acc | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1560–1560](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1560-L1560) | SetScannerAcc | True |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1732 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1733 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1733 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 1734 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1734 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 1735 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1736 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1736 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1727 | if | 조건에 따라 분기합니다: if (acc <= 0.0) |
| 1729 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1732 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"SetupAxisRampType([{_xAxis}, {_yAxis}], RampType.Sine)") |
| 1733 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"SetupAxisRampValue([{_xAxis}], RampMode.Rate, {Format(acc)})") |
| 1733 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(acc) |
| 1734 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"SetupAxisRampValue([{_yAxis}], RampMode.Rate, {Format(acc)})") |
| 1734 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(acc) |
| 1735 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add("SetupCoordinatedRampType(RampType.Sine)") |
| 1736 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"SetupCoordinatedRampValue(RampMode.Rate, {Format(acc)})") |
| 1736 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(acc) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetScannerAcc"]
 N0["L1727 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetMarkAcc` · L1739–1748

[Drilling.File/Script/CAutomation1ScriptFile.cs:1739–1748](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1739-L1748)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetMarkAcc(double) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| acc | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1746 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1747 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1747 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1741 | if | 조건에 따라 분기합니다: if (acc <= 0.0) |
| 1743 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1746 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add("SetupCoordinatedRampType(RampType.Sine)") |
| 1747 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"SetupCoordinatedRampValue(RampMode.Rate, {Format(acc)})") |
| 1747 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(acc) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetMarkAcc"]
 N0["L1741 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetIFOV` · L1750–1753

[Drilling.File/Script/CAutomation1ScriptFile.cs:1750–1753](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1750-L1753)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetIFOV(bool) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| use | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1582–1582](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1582-L1582) | SetIFOV | True |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1752 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1752 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add(use ? "IfovOn()" : "IfovOff()") |
| 1752 | conditional-expression | 조건에 따라 결과식을 선택합니다: use ? "IfovOn()" : "IfovOff()" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetIFOVEmulatedQuadratureDivider` · L1755–1778

[Drilling.File/Script/CAutomation1ScriptFile.cs:1755–1778](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1755-L1778)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetIFOVEmulatedQuadratureDivider() |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2068–2068](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2068-L2068) | SetIFOVEmulatedQuadratureDivider | True |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1757 | IsUsableAxis | resolved | bool Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.IsUsableAxis(string?) · Drilling.File/Script/CAutomation1ScriptFile.cs:2519 |
| 1759 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1762 | IsUsableAxis | resolved | bool Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.IsUsableAxis(string?) · Drilling.File/Script/CAutomation1ScriptFile.cs:2519 |
| 1764 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1767 | IsUsableAxis | resolved | bool Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.IsUsableAxis(string?) · Drilling.File/Script/CAutomation1ScriptFile.cs:2519 |
| 1769 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1770 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1773 | IsUsableAxis | resolved | bool Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.IsUsableAxis(string?) · Drilling.File/Script/CAutomation1ScriptFile.cs:2519 |
| 1775 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1776 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1757 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsUsableAxis(_stageXAxis) |
| 1757 | if | 조건에 따라 분기합니다: if (IsUsableAxis(_stageXAxis)) |
| 1759 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"ParameterSetAxisValue({_stageXAxis}, AxisParameter.PrimaryEmulatedQuadratureDivider, 16)") |
| 1762 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsUsableAxis(_stageYAxis) |
| 1762 | if | 조건에 따라 분기합니다: if (IsUsableAxis(_stageYAxis)) |
| 1764 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"ParameterSetAxisValue({_stageYAxis}, AxisParameter.PrimaryEmulatedQuadratureDivider, 16)") |
| 1767 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsUsableAxis(_stageXAxis) |
| 1767 | if | 조건에 따라 분기합니다: if (IsUsableAxis(_stageXAxis)) |
| 1769 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"$rglobal[{_deviceNo}] = ParameterGetAxisValue({_xAxis}, AxisParameter.CountsPerUnit) / (ParameterGetAxisValue({_stageXAxis}, AxisParameter.CountsPerUnit) / ParameterGetAxisValue({_stageXAxis}, AxisParameter.… |
| 1770 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"ParameterSetAxisValue({_xAxis}, AxisParameter.PrimaryEmulatedQuadratureDivider, $rglobal[{_deviceNo}])") |
| 1773 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsUsableAxis(_stageYAxis) |
| 1773 | if | 조건에 따라 분기합니다: if (IsUsableAxis(_stageYAxis)) |
| 1775 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"$rglobal[{_deviceNo + 1}] = ParameterGetAxisValue({_yAxis}, AxisParameter.CountsPerUnit) / (ParameterGetAxisValue({_stageYAxis}, AxisParameter.CountsPerUnit) / ParameterGetAxisValue({_stageYAxis}, AxisParame… |
| 1776 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"ParameterSetAxisValue({_yAxis}, AxisParameter.PrimaryEmulatedQuadratureDivider, $rglobal[{_deviceNo + 1}])") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetIFOVEmulatedQuadratureDivider"]
 N0["L1757 if"]
 M -->|포함| N0
 N1["L1762 if"]
 M -->|포함| N1
 N2["L1767 if"]
 M -->|포함| N2
 N3["L1773 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetIFOVIO` · L1780–1810

[Drilling.File/Script/CAutomation1ScriptFile.cs:1780–1810](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1780-L1810)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetIFOVIO(bool) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| use | bool | None | True / true |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1784 | IsUsableAxis | resolved | bool Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.IsUsableAxis(string?) · Drilling.File/Script/CAutomation1ScriptFile.cs:2519 |
| 1786 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1787 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1788 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1791 | IsUsableAxis | resolved | bool Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.IsUsableAxis(string?) · Drilling.File/Script/CAutomation1ScriptFile.cs:2519 |
| 1793 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1794 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1795 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1801 | IsUsableAxis | resolved | bool Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.IsUsableAxis(string?) · Drilling.File/Script/CAutomation1ScriptFile.cs:2519 |
| 1803 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1806 | IsUsableAxis | resolved | bool Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.IsUsableAxis(string?) · Drilling.File/Script/CAutomation1ScriptFile.cs:2519 |
| 1808 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1782 | if | 조건에 따라 분기합니다: if (use) |
| 1784 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsUsableAxis(_stageXAxis) |
| 1784 | if | 조건에 따라 분기합니다: if (IsUsableAxis(_stageXAxis)) |
| 1786 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"DriveEncoderOutputConfigureInput({_stageXAxis}, 0, 0)") |
| 1787 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"DriveEncoderOutputConfigureDivider({_stageXAxis}, 0, 1)") |
| 1788 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"DriveEncoderOutputOn({_stageXAxis}, 0, 0)") |
| 1791 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsUsableAxis(_stageYAxis) |
| 1791 | if | 조건에 따라 분기합니다: if (IsUsableAxis(_stageYAxis)) |
| 1793 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"DriveEncoderOutputConfigureInput({_stageYAxis}, 0, 0)") |
| 1794 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"DriveEncoderOutputConfigureDivider({_stageYAxis}, 0, 1)") |
| 1795 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"DriveEncoderOutputOn({_stageYAxis}, 0, 0)") |
| 1798 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1801 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsUsableAxis(_stageXAxis) |
| 1801 | if | 조건에 따라 분기합니다: if (IsUsableAxis(_stageXAxis)) |
| 1803 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"DriveEncoderOutputOff({_stageXAxis}, 0)") |
| 1806 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsUsableAxis(_stageYAxis) |
| 1806 | if | 조건에 따라 분기합니다: if (IsUsableAxis(_stageYAxis)) |
| 1808 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"DriveEncoderOutputOff({_stageYAxis}, 0)") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetIFOVIO"]
 N0["L1782 if"]
 M -->|포함| N0
 N1["L1784 if"]
 N0 -->|포함| N1
 N2["L1791 if"]
 N0 -->|포함| N2
 N3["L1801 if"]
 M -->|포함| N3
 N4["L1806 if"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetIFOVScaleXY` · L1812–1823

[Drilling.File/Script/CAutomation1ScriptFile.cs:1812–1823](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1812-L1823)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetIFOVScaleXY() |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1814 | IsUsableAxis | resolved | bool Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.IsUsableAxis(string?) · Drilling.File/Script/CAutomation1ScriptFile.cs:2519 |
| 1816 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1819 | IsUsableAxis | resolved | bool Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.IsUsableAxis(string?) · Drilling.File/Script/CAutomation1ScriptFile.cs:2519 |
| 1821 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1814 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsUsableAxis(_stageXAxis) |
| 1814 | if | 조건에 따라 분기합니다: if (IsUsableAxis(_stageXAxis)) |
| 1816 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"$rglobal[{_deviceNo + 100}] = ParameterGetAxisValue({_xAxis}, AxisParameter.CountsPerUnit) / ParameterGetAxisValue({_stageXAxis}, AxisParameter.CountsPerUnit) * ParameterGetAxisValue({_stageXAxis}, AxisParam… |
| 1819 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsUsableAxis(_stageYAxis) |
| 1819 | if | 조건에 따라 분기합니다: if (IsUsableAxis(_stageYAxis)) |
| 1821 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"$rglobal[{_deviceNo + 101}] = ParameterGetAxisValue({_yAxis}, AxisParameter.CountsPerUnit) / ParameterGetAxisValue({_stageYAxis}, AxisParameter.CountsPerUnit) * ParameterGetAxisValue({_stageYAxis}, AxisParam… |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetIFOVScaleXY"]
 N0["L1814 if"]
 M -->|포함| N0
 N1["L1819 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetIFOVTime` · L1825–1828

[Drilling.File/Script/CAutomation1ScriptFile.cs:1825–1828](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1825-L1828)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetIFOVTime(long) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| time | long | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1827 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1827 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"IfovSetTime({time})") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetIFOVSize` · L1830–1833

[Drilling.File/Script/CAutomation1ScriptFile.cs:1830–1833](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1830-L1833)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetIFOVSize(double) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| size | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1832 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1832 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1832 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"IfovSetSize({Format(size)})") |
| 1832 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(size) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetIFOVTrackingSpeed` · L1835–1838

[Drilling.File/Script/CAutomation1ScriptFile.cs:1835–1838](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1835-L1838)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetIFOVTrackingSpeed(long) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| speed | long | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1837 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1837 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"IfovSetTrackingSpeed({speed})") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetIFOVTrackingAccel` · L1840–1843

[Drilling.File/Script/CAutomation1ScriptFile.cs:1840–1843](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1840-L1843)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetIFOVTrackingAccel(long) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| acc | long | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1842 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1842 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"IfovSetTrackingAcceleration({acc})") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetIFOVPair` · L1845–1850

[Drilling.File/Script/CAutomation1ScriptFile.cs:1845–1850](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1845-L1850)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetIFOVPair(string, string, bool, bool) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| xStageAxis | string | None | False /  |
| yStageAxis | string | None | False /  |
| xDirection | bool | None | False /  |
| yDirection | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1849 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1849 | NormalizeAxis | resolved | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.NormalizeAxis(string?, string) · Drilling.File/Script/CAutomation1ScriptFile.cs:2514 |
| 1849 | NormalizeAxis | resolved | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.NormalizeAxis(string?, string) · Drilling.File/Script/CAutomation1ScriptFile.cs:2514 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1847 | conditional-expression | 조건에 따라 결과식을 선택합니다: xDirection ? $"$rglobal[{_deviceNo + 100}]" : $"$rglobal[{_deviceNo + 100}]*-1" |
| 1847 | local-declaration | 지역 변수를 선언합니다: var scaleX = xDirection ? $"$rglobal[{_deviceNo + 100}]" : $"$rglobal[{_deviceNo + 100}]*-1"; |
| 1847 | variable-initializer | 변수의 초기값을 지정합니다: scaleX = xDirection ? $"$rglobal[{_deviceNo + 100}]" : $"$rglobal[{_deviceNo + 100}]*-1" |
| 1848 | conditional-expression | 조건에 따라 결과식을 선택합니다: yDirection ? $"$rglobal[{_deviceNo + 101}]" : $"$rglobal[{_deviceNo + 101}]*-1" |
| 1848 | local-declaration | 지역 변수를 선언합니다: var scaleY = yDirection ? $"$rglobal[{_deviceNo + 101}]" : $"$rglobal[{_deviceNo + 101}]*-1"; |
| 1848 | variable-initializer | 변수의 초기값을 지정합니다: scaleY = yDirection ? $"$rglobal[{_deviceNo + 101}]" : $"$rglobal[{_deviceNo + 101}]*-1" |
| 1849 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"IfovSetAxisPairs([{_xAxis},{NormalizeAxis(xStageAxis, _stageXAxis)}],[{_yAxis},{NormalizeAxis(yStageAxis, _stageYAxis)}], {scaleX},{scaleY})") |
| 1849 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxis(xStageAxis, _stageXAxis) |
| 1849 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxis(yStageAxis, _stageYAxis) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetIFOVSyncAxis` · L1852–1855

[Drilling.File/Script/CAutomation1ScriptFile.cs:1852–1855](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1852-L1855)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetIFOVSyncAxis() |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetMoveBlending` · L1857–1860

[Drilling.File/Script/CAutomation1ScriptFile.cs:1857–1860](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1857-L1860)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetMoveBlending(bool) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| use | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1557–1557](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1557-L1557) | SetMoveBlending | True |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1585–1585](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1585-L1585) | SetMoveBlending | True |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1859 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1859 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add(use ? "VelocityBlendingOn()" : "VelocityBlendingOff()") |
| 1859 | conditional-expression | 조건에 따라 결과식을 선택합니다: use ? "VelocityBlendingOn()" : "VelocityBlendingOff()" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetAbsoluteMode` · L1862–1865

[Drilling.File/Script/CAutomation1ScriptFile.cs:1862–1865](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1862-L1865)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetAbsoluteMode() |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1559–1559](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1559-L1559) | SetAbsoluteMode | True |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1587–1587](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1587-L1587) | SetAbsoluteMode | True |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1864 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1864 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add("SetupTaskTargetMode(TargetMode.Absolute)") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetIncrementalMode` · L1867–1870

[Drilling.File/Script/CAutomation1ScriptFile.cs:1867–1870](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1867-L1870)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetIncrementalMode() |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1869 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1869 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add("SetupTaskTargetMode(TargetMode.Incremental)") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetWaitModeAuto` · L1872–1875

[Drilling.File/Script/CAutomation1ScriptFile.cs:1872–1875](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1872-L1875)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetWaitModeAuto() |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1558–1558](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1558-L1558) | SetWaitModeAuto | True |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1586–1586](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1586-L1586) | SetWaitModeAuto | True |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1874 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1874 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add("SetupTaskWaitMode(WaitMode.Auto)") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetMoveDelay` · L1877–1894

[Drilling.File/Script/CAutomation1ScriptFile.cs:1877–1894](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1877-L1894)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetMoveDelay(double, bool, bool) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| delaySeconds | double | None | False /  |
| addTactTime | bool | None | True / true |
| applyMinimumDelay | bool | None | True / true |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1631–1631](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1631-L1631) | SetMoveDelay | True |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1658–1658](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1658-L1658) | SetMoveDelay | True |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1889 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1889 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1879 | if | 조건에 따라 분기합니다: if (delaySeconds <= 0.0 &#124;&#124; applyMinimumDelay && delaySeconds < 0.001) |
| 1881 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1884 | if | 조건에 따라 분기합니다: if (applyMinimumDelay && delaySeconds <= 0.021) |
| 1886 | assignment | 값을 대상에 대입합니다: delaySeconds = 0.021 |
| 1889 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"MoveDelay([{_xAxis},{_yAxis}], {Format(delaySeconds)})") |
| 1889 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(delaySeconds) |
| 1890 | if | 조건에 따라 분기합니다: if (addTactTime) |
| 1892 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: _tactTime += delaySeconds |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetMoveDelay"]
 N0["L1879 if"]
 M -->|포함| N0
 N1["L1884 if"]
 M -->|포함| N1
 N2["L1890 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetExecuteLineCount` · L1896–1904

[Drilling.File/Script/CAutomation1ScriptFile.cs:1896–1904](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1896-L1904)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetExecuteLineCount(int) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| lineCount | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1573–1573](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1573-L1573) | SetExecuteLineCount | True |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1596–1596](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1596-L1596) | SetExecuteLineCount | True |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1903 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1898 | if | 조건에 따라 분기합니다: if (lineCount <= 0) |
| 1900 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1903 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"ParameterSetTaskValue(TaskGetIndex(), TaskParameter.ExecuteNumLines, {lineCount})") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetExecuteLineCount"]
 N0["L1898 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetScannerRotate` · L1906–1912

[Drilling.File/Script/CAutomation1ScriptFile.cs:1906–1912](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1906-L1912)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetScannerRotate(double) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| angle | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1910 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1910 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1908 | if | 조건에 따라 분기합니다: if (!_nMarkDriveLaserControl) |
| 1910 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"GalvoRotationSet({_laserAxis}, {Format(angle)})") |
| 1910 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(angle) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetScannerRotate"]
 N0["L1908 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetScannerRotate` · L1914–1917

[Drilling.File/Script/CAutomation1ScriptFile.cs:1914–1917](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1914-L1917)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetScannerRotate(string, double) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| laserAxis | string | None | False /  |
| angle | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1916 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1916 | NormalizeAxis | resolved | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.NormalizeAxis(string?, string) · Drilling.File/Script/CAutomation1ScriptFile.cs:2514 |
| 1916 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1916 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"GalvoRotationSet({NormalizeAxis(laserAxis, _laserAxis)}, {Format(angle)})") |
| 1916 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxis(laserAxis, _laserAxis) |
| 1916 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(angle) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetMoveUpdateRate` · L1919–1922

[Drilling.File/Script/CAutomation1ScriptFile.cs:1919–1922](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1919-L1922)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetMoveUpdateRate(int) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| rate | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1570–1570](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1570-L1570) | SetMoveUpdateRate | True |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1595–1595](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1595-L1595) | SetMoveUpdateRate | True |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1921 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1921 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"ParameterSetTaskValue(TaskGetIndex(), TaskParameter.MotionUpdateRate, {rate})") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetCoordinatedAccelLimit` · L1924–1927

[Drilling.File/Script/CAutomation1ScriptFile.cs:1924–1927](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1924-L1927)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetCoordinatedAccelLimit(long, long) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| acc | long | None | False /  |
| arcAcc | long | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1926 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1926 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"SetupCoordinatedAccelLimit({acc},{arcAcc})") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetTaskAccelLimit` · L1929–1933

[Drilling.File/Script/CAutomation1ScriptFile.cs:1929–1933](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1929-L1933)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetTaskAccelLimit(long, long) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| acc | long | None | False /  |
| arcAcc | long | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1931 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1932 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1931 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"ParameterSetTaskValue(TaskGetIndex(), TaskParameter.DefaultCoordinatedAccelLimit, {acc})") |
| 1932 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"ParameterSetTaskValue(TaskGetIndex(), TaskParameter.DefaultCoordinatedCircularAccelLimit, {arcAcc})") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetScanTrajectoryFIRFilterX` · L1935–1938

[Drilling.File/Script/CAutomation1ScriptFile.cs:1935–1938](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1935-L1938)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetScanTrajectoryFIRFilterX(long) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| delay | long | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1937 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1937 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"ParameterSetAxisValue({_xAxis},AxisParameter.TrajectoryFirFilter, {delay})") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetScanTrajectoryFIRFilterY` · L1940–1943

[Drilling.File/Script/CAutomation1ScriptFile.cs:1940–1943](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1940-L1943)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetScanTrajectoryFIRFilterY(long) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| delay | long | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1942 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1942 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"ParameterSetAxisValue({_yAxis},AxisParameter.TrajectoryFirFilter, {delay})") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetStageTrajectoryFIRFilterX` · L1945–1951

[Drilling.File/Script/CAutomation1ScriptFile.cs:1945–1951](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1945-L1951)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetStageTrajectoryFIRFilterX(long) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| delay | long | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1947 | IsUsableAxis | resolved | bool Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.IsUsableAxis(string?) · Drilling.File/Script/CAutomation1ScriptFile.cs:2519 |
| 1949 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1947 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsUsableAxis(_stageXAxis) |
| 1947 | if | 조건에 따라 분기합니다: if (IsUsableAxis(_stageXAxis)) |
| 1949 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"ParameterSetAxisValue({_stageXAxis},AxisParameter.TrajectoryFirFilter, {delay})") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetStageTrajectoryFIRFilterX"]
 N0["L1947 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetStageTrajectoryFIRFilterY` · L1953–1959

[Drilling.File/Script/CAutomation1ScriptFile.cs:1953–1959](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1953-L1959)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetStageTrajectoryFIRFilterY(long) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| delay | long | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1955 | IsUsableAxis | resolved | bool Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.IsUsableAxis(string?) · Drilling.File/Script/CAutomation1ScriptFile.cs:2519 |
| 1957 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1955 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsUsableAxis(_stageYAxis) |
| 1955 | if | 조건에 따라 분기합니다: if (IsUsableAxis(_stageYAxis)) |
| 1957 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"ParameterSetAxisValue({_stageYAxis},AxisParameter.TrajectoryFirFilter, {delay})") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetStageTrajectoryFIRFilterY"]
 N0["L1955 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetProjection` · L1961–1964

[Drilling.File/Script/CAutomation1ScriptFile.cs:1961–1964](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1961-L1964)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetProjection(string, double, double, double) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | string | None | False /  |
| offsetX | double | None | False /  |
| offsetY | double | None | False /  |
| offsetT | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetProjectionOff` · L1966–1969

[Drilling.File/Script/CAutomation1ScriptFile.cs:1966–1969](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1966-L1969)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetProjectionOff(string) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetGearing` · L1971–1974

[Drilling.File/Script/CAutomation1ScriptFile.cs:1971–1974](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1971-L1974)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetGearing(string, string) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| masterAxis | string | None | False /  |
| slaveAxis | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetGearingOff` · L1976–1979

[Drilling.File/Script/CAutomation1ScriptFile.cs:1976–1979](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1976-L1979)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetGearingOff(string) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| slaveAxis | string | None | True / "AUTO" |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetSoftwareLimitSetup` · L1981–1990

[Drilling.File/Script/CAutomation1ScriptFile.cs:1981–1990](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1981-L1990)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetSoftwareLimitSetup(bool) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| use | bool | None | True / true |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1988 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 1989 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1983 | if | 조건에 따라 분기합니다: if (use) |
| 1985 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 1988 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"ParameterSetAxisValue({_xAxis}, AxisParameter.SoftwareLimitSetup, 0)") |
| 1989 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"ParameterSetAxisValue({_yAxis}, AxisParameter.SoftwareLimitSetup, 0)") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetSoftwareLimitSetup"]
 N0["L1983 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetAerotechEncoderReset` · L1992–2005

[Drilling.File/Script/CAutomation1ScriptFile.cs:1992–2005](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1992-L2005)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetAerotechEncoderReset(string, string) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axisX | string | None | False /  |
| axisY | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1994 | NormalizeAxis | resolved | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.NormalizeAxis(string?, string) · Drilling.File/Script/CAutomation1ScriptFile.cs:2514 |
| 1995 | NormalizeAxis | resolved | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.NormalizeAxis(string?, string) · Drilling.File/Script/CAutomation1ScriptFile.cs:2514 |
| 1996 | IsUsableAxis | resolved | bool Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.IsUsableAxis(string?) · Drilling.File/Script/CAutomation1ScriptFile.cs:2519 |
| 1998 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2001 | IsUsableAxis | resolved | bool Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.IsUsableAxis(string?) · Drilling.File/Script/CAutomation1ScriptFile.cs:2519 |
| 2003 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1994 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxis(axisX, "NONE") |
| 1994 | local-declaration | 지역 변수를 선언합니다: var x = NormalizeAxis(axisX, "NONE"); |
| 1994 | variable-initializer | 변수의 초기값을 지정합니다: x = NormalizeAxis(axisX, "NONE") |
| 1995 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxis(axisY, "NONE") |
| 1995 | local-declaration | 지역 변수를 선언합니다: var y = NormalizeAxis(axisY, "NONE"); |
| 1995 | variable-initializer | 변수의 초기값을 지정합니다: y = NormalizeAxis(axisY, "NONE") |
| 1996 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsUsableAxis(x) |
| 1996 | if | 조건에 따라 분기합니다: if (IsUsableAxis(x)) |
| 1998 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"DriveSetAuxiliaryFeedback({x},0)") |
| 2001 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsUsableAxis(y) |
| 2001 | if | 조건에 따라 분기합니다: if (IsUsableAxis(y)) |
| 2003 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"DriveSetAuxiliaryFeedback({y},0)") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetAerotechEncoderReset"]
 N0["L1996 if"]
 M -->|포함| N0
 N1["L2001 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetScanPlannerStageEncoder` · L2007–2014

[Drilling.File/Script/CAutomation1ScriptFile.cs:2007–2014](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2007-L2014)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetScanPlannerStageEncoder(string) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| stageAxis | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2009 | NormalizeAxis | resolved | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.NormalizeAxis(string?, string) · Drilling.File/Script/CAutomation1ScriptFile.cs:2514 |
| 2010 | IsUsableAxis | resolved | bool Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.IsUsableAxis(string?) · Drilling.File/Script/CAutomation1ScriptFile.cs:2519 |
| 2012 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2009 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxis(stageAxis, "NONE") |
| 2009 | local-declaration | 지역 변수를 선언합니다: var axis = NormalizeAxis(stageAxis, "NONE"); |
| 2009 | variable-initializer | 변수의 초기값을 지정합니다: axis = NormalizeAxis(stageAxis, "NONE") |
| 2010 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsUsableAxis(axis) |
| 2010 | if | 조건에 따라 분기합니다: if (IsUsableAxis(axis)) |
| 2012 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"$StageEncoder = ParameterGetAxisValue({axis}, AxisParameter.CountsPerUnit) / ParameterGetAxisValue({axis}, AxisParameter.PrimaryEmulatedQuadratureDivider)") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetScanPlannerStageEncoder"]
 N0["L2010 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetEmulatedQuadratureDividerX` · L2016–2019

[Drilling.File/Script/CAutomation1ScriptFile.cs:2016–2019](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2016-L2019)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetEmulatedQuadratureDividerX(int) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2018 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2018 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"ParameterSetAxisValue({_xAxis}, AxisParameter.PrimaryEmulatedQuadratureDivider, {value})") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetEmulatedQuadratureDividerY` · L2021–2024

[Drilling.File/Script/CAutomation1ScriptFile.cs:2021–2024](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2021-L2024)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetEmulatedQuadratureDividerY(int) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2023 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2023 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"ParameterSetAxisValue({_yAxis}, AxisParameter.PrimaryEmulatedQuadratureDivider, {value})") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetStageEmulatedQuadratureDivider` · L2026–2037

[Drilling.File/Script/CAutomation1ScriptFile.cs:2026–2037](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2026-L2037)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetStageEmulatedQuadratureDivider(int, int) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| xValue | int | None | False /  |
| yValue | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2028 | IsUsableAxis | resolved | bool Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.IsUsableAxis(string?) · Drilling.File/Script/CAutomation1ScriptFile.cs:2519 |
| 2030 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2033 | IsUsableAxis | resolved | bool Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.IsUsableAxis(string?) · Drilling.File/Script/CAutomation1ScriptFile.cs:2519 |
| 2035 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2028 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsUsableAxis(_stageXAxis) |
| 2028 | if | 조건에 따라 분기합니다: if (IsUsableAxis(_stageXAxis)) |
| 2030 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"ParameterSetAxisValue({_stageXAxis}, AxisParameter.PrimaryEmulatedQuadratureDivider, {xValue})") |
| 2033 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsUsableAxis(_stageYAxis) |
| 2033 | if | 조건에 따라 분기합니다: if (IsUsableAxis(_stageYAxis)) |
| 2035 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"ParameterSetAxisValue({_stageYAxis}, AxisParameter.PrimaryEmulatedQuadratureDivider, {yValue})") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetStageEmulatedQuadratureDivider"]
 N0["L2028 if"]
 M -->|포함| N0
 N1["L2033 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetPSO` · L2039–2116

[Drilling.File/Script/CAutomation1ScriptFile.cs:2039–2116](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2039-L2116)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetPSO(double, double, double, double, Drilling.Common.Station.EN_AEROTECH_MODE, Drilling.Common.Station.EN_AEROTECH_PSO_MODE, double, double, int, double, bool) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| pulseDistance | double | None | False /  |
| totalTime | double | None | False /  |
| laserOnTime | double | None | False /  |
| delay | double | None | False /  |
| mode | Drilling.Common.Station.EN_AEROTECH_MODE | None | False /  |
| psoMode | Drilling.Common.Station.EN_AEROTECH_PSO_MODE | None | False /  |
| frequencyKhz | double | None | False /  |
| powerPercent | double | None | False /  |
| windowMaskDirection | int | None | False /  |
| markSpeed | double | None | False /  |
| manual | bool | None | True / false |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2060 | WaitMoveDone | resolved · 동적 구현 선택 가능 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.WaitMoveDone() · Drilling.File/Script/CAutomation1ScriptFile.cs:2395 |
| 2061 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2061 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 2062 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2062 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 2063 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2064 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2068 | SetIFOVEmulatedQuadratureDivider | resolved · 동적 구현 선택 가능 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetIFOVEmulatedQuadratureDivider() · Drilling.File/Script/CAutomation1ScriptFile.cs:1755 |
| 2072 | WaitMoveDone | resolved · 동적 구현 선택 가능 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.WaitMoveDone() · Drilling.File/Script/CAutomation1ScriptFile.cs:2395 |
| 2073 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2073 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 2074 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2074 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 2075 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2076 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2081 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2082 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2085 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2088 | SetPSOOnOff | resolved · 동적 구현 선택 가능 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetPSOOnOff(bool) · Drilling.File/Script/CAutomation1ScriptFile.cs:2123 |
| 2089 | LaserAuto | resolved · 동적 구현 선택 가능 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.LaserAuto() · Drilling.File/Script/CAutomation1ScriptFile.cs:2303 |
| 2093 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2096 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2096 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 2100 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2100 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 2103 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2104 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2105 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2106 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2107 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2107 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 2108 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2108 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 2109 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2110 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2111 | SetPSOOnOff | resolved · 동적 구현 선택 가능 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetPSOOnOff(bool) · Drilling.File/Script/CAutomation1ScriptFile.cs:2123 |
| 2112 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2113 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2114 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2115 | LaserAuto | resolved · 동적 구현 선택 가능 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.LaserAuto() · Drilling.File/Script/CAutomation1ScriptFile.cs:2303 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2053 | if | 조건에 따라 분기합니다: if (_nMarkDriveLaserControl) |
| 2055 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 2058 | if | 조건에 따라 분기합니다: if (mode == EN_AEROTECH_MODE.Mof) |
| 2060 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WaitMoveDone() |
| 2061 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"$Cpu{_xAxis} = {Format(markSpeed * 1000.0)} * ParameterGetAxisValue({_xAxis}, AxisParameter.CountsPerUnit) / 15000000 ; pso max inputrate 15Mhz ; marking velocity 6000") |
| 2061 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(markSpeed * 1000.0) |
| 2062 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"$Cpu{_yAxis} = {Format(markSpeed * 1000.0)} * ParameterGetAxisValue({_yAxis}, AxisParameter.CountsPerUnit) / 15000000 ; pso max inputrate 15Mhz ; marking velocity 6000") |
| 2062 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(markSpeed * 1000.0) |
| 2063 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"ParameterSetAxisValue({_xAxis}, AxisParameter.PrimaryEmulatedQuadratureDivider, $Cpu{_xAxis})") |
| 2064 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"ParameterSetAxisValue({_yAxis}, AxisParameter.PrimaryEmulatedQuadratureDivider, $Cpu{_yAxis})") |
| 2066 | else | 앞 조건이 거짓인 경로입니다: else |
| 2066 | if | 조건에 따라 분기합니다: if (mode == EN_AEROTECH_MODE.Ifov) |
| 2068 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetIFOVEmulatedQuadratureDivider() |
| 2070 | else | 앞 조건이 거짓인 경로입니다: else |
| 2072 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WaitMoveDone() |
| 2073 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"$rglobal[{_deviceNo}] = {Format(markSpeed * 1000.0)} * ParameterGetAxisValue({_xAxis}, AxisParameter.CountsPerUnit) / 15000000 ; pso max inputrate 15Mhz ; marking velocity 6000") |
| 2073 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(markSpeed * 1000.0) |
| 2074 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"$rglobal[{_deviceNo + 1}] = {Format(markSpeed * 1000.0)} * ParameterGetAxisValue({_yAxis}, AxisParameter.CountsPerUnit) / 15000000 ; pso max inputrate 15Mhz ; marking velocity 6000") |
| 2074 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(markSpeed * 1000.0) |
| 2075 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"ParameterSetAxisValue({_xAxis}, AxisParameter.PrimaryEmulatedQuadratureDivider, $rglobal[{_deviceNo}])") |
| 2076 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"ParameterSetAxisValue({_yAxis}, AxisParameter.PrimaryEmulatedQuadratureDivider, $rglobal[{_deviceNo + 1}])") |
| 2079 | if | 조건에 따라 분기합니다: if (_scanPlannerStageEncoderMode) |
| 2081 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"ParameterSetAxisValue({_xAxis}, AxisParameter.PrimaryEmulatedQuadratureDivider, ParameterGetAxisValue({_xAxis}, AxisParameter.CountsPerUnit) / $StageEncoder)") |
| 2082 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"ParameterSetAxisValue({_yAxis}, AxisParameter.PrimaryEmulatedQuadratureDivider, ParameterGetAxisValue({_yAxis}, AxisParameter.CountsPerUnit) / $StageEncoder)") |
| 2085 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"PsoReset({_laserAxis})") |
| 2086 | if | 조건에 따라 분기합니다: if (psoMode == EN_AEROTECH_PSO_MODE.Unused) |
| 2088 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetPSOOnOff(false) |
| 2089 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LaserAuto() |
| 2090 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 2093 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"PsoDistanceConfigureInputs({_laserAxis}, [PsoDistanceInput.GL4PrimaryFeedbackAxis1Encoder0, PsoDistanceInput.GL4IfovFeedbackAxis2])") |
| 2094 | if | 조건에 따라 분기합니다: if (mode == EN_AEROTECH_MODE.Mof) |
| 2096 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"PsoDistanceConfigureFixedDistance({_laserAxis}, Round( UnitsToCounts({_laserAxis}, {Format(pulseDistance)}) / $Cpu{_xAxis} ))") |
| 2096 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(pulseDistance) |
| 2098 | else | 앞 조건이 거짓인 경로입니다: else |
| 2100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"PsoDistanceConfigureFixedDistance({_laserAxis}, Round( UnitsToCounts({_laserAxis}, {Format(pulseDistance)}) / $rglobal[{_deviceNo}] ))") |
| 2100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(pulseDistance) |
| 2103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"PsoDistanceCounterOn({_laserAxis})") |
| 2104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"PsoDistanceEventsOn({_laserAxis})") |
| 2105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"PsoDistanceConfigureCounterReset({_laserAxis}, PsoDistanceCounterResetMask.ResetWhenLaserOff)") |
| 2106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"PsoWaveformConfigureMode({_laserAxis}, PsoWaveformMode.Pulse)") |
| 2107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"PsoWaveformConfigurePulseFixedTotalTime({_laserAxis}, {Format(totalTime)})") |
| 2107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(totalTime) |
| 2108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"PsoWaveformConfigurePulseFixedOnTime({_laserAxis},{Format(laserOnTime)})") |
| 2108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(laserOnTime) |
| 2109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"PsoWaveformConfigurePulseFixedCount({_laserAxis}, 1)") |
| 2110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"PsoWaveformApplyPulseConfiguration({_laserAxis})") |
| 2111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetPSOOnOff(true) |
| 2112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"PsoOutputConfigureSource({_laserAxis}, PsoOutputSource.Waveform)") |
| 2113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"PsoOutputConfigureOutput({_laserAxis}, PsoOutputPin.GL4LaserOutput0)") |
| 2114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"PsoEventConfigureMask({_laserAxis}, PsoEventMask.LaserMask)") |
| 2115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LaserAuto() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetPSO"]
 N0["L2053 if"]
 M -->|포함| N0
 N1["L2058 if"]
 M -->|포함| N1
 N2["L2066 else"]
 N1 -->|포함| N2
 N3["L2066 if"]
 N1 -->|포함| N3
 N4["L2070 else"]
 N2 -->|포함| N4
 N5["L2079 if"]
 M -->|포함| N5
 N6["L2086 if"]
 M -->|포함| N6
 N7["L2094 if"]
 M -->|포함| N7
 N8["L2098 else"]
 N7 -->|포함| N8
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetPSODistance` · L2118–2121

[Drilling.File/Script/CAutomation1ScriptFile.cs:2118–2121](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2118-L2121)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetPSODistance(double) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| pulseDistance | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2120 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2120 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"PsoDistanceConfigureFixedDistance({_laserAxis}, Round(UnitsToCounts({_laserAxis}, {Format(pulseDistance)}) / ParameterGetAxisValue({_laserAxis}, AxisParameter.PrimaryEmulatedQuadratureDivider)))") |
| 2120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(pulseDistance) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetPSOOnOff` · L2123–2126

[Drilling.File/Script/CAutomation1ScriptFile.cs:2123–2126](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2123-L2126)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetPSOOnOff(bool) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| on | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2088–2088](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2088-L2088) | SetPSOOnOff | True |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2111–2111](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2111-L2111) | SetPSOOnOff | True |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2125 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add(on ? $"PsoWaveformOn({_laserAxis})" : $"PsoWaveformOff({_laserAxis})") |
| 2125 | conditional-expression | 조건에 따라 결과식을 선택합니다: on ? $"PsoWaveformOn({_laserAxis})" : $"PsoWaveformOff({_laserAxis})" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetPSOChangePower` · L2128–2131

[Drilling.File/Script/CAutomation1ScriptFile.cs:2128–2131](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2128-L2131)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetPSOChangePower(double, double) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| frequencyKhz | double | None | False /  |
| powerPercent | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetPSOFire` · L2133–2136

[Drilling.File/Script/CAutomation1ScriptFile.cs:2133–2136](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2133-L2136)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetPSOFire(double, double, int, double, Drilling.Common.Station.EN_AEROTECH_MODE) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| totalTime | double | None | False /  |
| laserOnTime | double | None | False /  |
| count | int | None | False /  |
| delay | double | None | False /  |
| mode | Drilling.Common.Station.EN_AEROTECH_MODE | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetPSOLaserWindowMask` · L2138–2141

[Drilling.File/Script/CAutomation1ScriptFile.cs:2138–2141](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2138-L2141)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetPSOLaserWindowMask(bool, double, double) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| on | bool | None | False /  |
| windowStartRange | double | None | True / 0 |
| windowEndRange | double | None | True / 0 |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DeclareEncoderVariable` · L2143–2145

[Drilling.File/Script/CAutomation1ScriptFile.cs:2143–2145](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2143-L2145)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.DeclareEncoderVariable(string, bool) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | string | None | True / "" |
| useFeedback | bool | None | True / false |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InitDeclareVariable` · L2147–2154

[Drilling.File/Script/CAutomation1ScriptFile.cs:2147–2154](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2147-L2154)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.InitDeclareVariable() |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2149 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2150 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2151 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2152 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2153 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"var $EncoderScale{_xAxis} as real") |
| 2150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"var $EncoderScale{_yAxis} as real") |
| 2151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"var $Cpu{_xAxis} as real") |
| 2152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"var $Cpu{_yAxis} as real") |
| 2153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add("var $StageEncoder as real") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InitDeclareVariableIFOV` · L2156–2159

[Drilling.File/Script/CAutomation1ScriptFile.cs:2156–2159](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2156-L2159)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.InitDeclareVariableIFOV() |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetWaitForEncoder` · L2161–2167

[Drilling.File/Script/CAutomation1ScriptFile.cs:2161–2167](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2161-L2167)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetWaitForEncoder(string, double, bool) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | string | None | False /  |
| position | double | None | False /  |
| directionPlus | bool | None | True / true |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2163 | NormalizeAxis | resolved | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.NormalizeAxis(string?, string) · Drilling.File/Script/CAutomation1ScriptFile.cs:2514 |
| 2166 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2166 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxis(axis, _xAxis) |
| 2163 | local-declaration | 지역 변수를 선언합니다: var encoderAxis = NormalizeAxis(axis, _xAxis); |
| 2163 | variable-initializer | 변수의 초기값을 지정합니다: encoderAxis = NormalizeAxis(axis, _xAxis) |
| 2164 | conditional-expression | 조건에 따라 결과식을 선택합니다: directionPlus ? ">" : "<" |
| 2164 | local-declaration | 지역 변수를 선언합니다: var op = directionPlus ? ">" : "<"; |
| 2164 | variable-initializer | 변수의 초기값을 지정합니다: op = directionPlus ? ">" : "<" |
| 2165 | conditional-expression | 조건에 따라 결과식을 선택합니다: directionPlus ? position : -position |
| 2165 | local-declaration | 지역 변수를 선언합니다: var offset = directionPlus ? position : -position; |
| 2165 | variable-initializer | 변수의 초기값을 지정합니다: offset = directionPlus ? position : -position |
| 2166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"wait(StatusGetAxisItem({encoderAxis}, AxisStatusItem.AuxiliaryFeedback) {op} {Format(offset)})") |
| 2166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(offset) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetWaitForEncoder` · L2169–2194

[Drilling.File/Script/CAutomation1ScriptFile.cs:2169–2194](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2169-L2194)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetWaitForEncoder(string, bool, double, double, double) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | string | None | False /  |
| directionPlus | bool | None | False /  |
| position | double | None | False /  |
| limit | double | None | False /  |
| encoderScale | double | None | True / 1 |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2171 | NormalizeAxis | resolved | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.NormalizeAxis(string?, string) · Drilling.File/Script/CAutomation1ScriptFile.cs:2514 |
| 2174 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2174 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 2174 | Math.Abs | resolved | double System.Math.Abs(double) |
| 2178 | Math.Abs | resolved | double System.Math.Abs(double) |
| 2178 | Math.Abs | resolved | double System.Math.Abs(double) |
| 2180 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2180 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 2180 | Math.Abs | resolved | double System.Math.Abs(double) |
| 2180 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 2180 | Math.Abs | resolved | double System.Math.Abs(double) |
| 2187 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2187 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 2192 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2192 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxis(axis, _xAxis) |
| 2171 | local-declaration | 지역 변수를 선언합니다: var encoderAxis = NormalizeAxis(axis, _xAxis); |
| 2171 | variable-initializer | 변수의 초기값을 지정합니다: encoderAxis = NormalizeAxis(axis, _xAxis) |
| 2172 | if | 조건에 따라 분기합니다: if (_scanPlannerStageEncoderMode) |
| 2174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"wait(Abs(StatusGetAxisItem({_yAxis}, AxisStatusItem.AuxiliaryFeedback)) > $StageEncoder * {Format(Math.Abs(position))})") |
| 2174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(Math.Abs(position)) |
| 2174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(position) |
| 2175 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 2178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(encoderScale) |
| 2178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(encoderScale - 1.0) |
| 2178 | if | 조건에 따라 분기합니다: if (Math.Abs(encoderScale) > 0.000001 && Math.Abs(encoderScale - 1.0) > 0.000001) |
| 2180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"wait(Abs(StatusGetAxisItem({_yAxis}, AxisStatusItem.AuxiliaryFeedback)) > {Format(Math.Abs(encoderScale))} * {Format(Math.Abs(position))})") |
| 2180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(Math.Abs(encoderScale)) |
| 2180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(encoderScale) |
| 2180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(Math.Abs(position)) |
| 2180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(position) |
| 2181 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 2184 | if | 조건에 따라 분기합니다: if (directionPlus) |
| 2186 | local-declaration | 지역 변수를 선언합니다: var posEncoder = (position - limit) * encoderScale; |
| 2186 | variable-initializer | 변수의 초기값을 지정합니다: posEncoder = (position - limit) * encoderScale |
| 2187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"wait(StatusGetAxisItem({encoderAxis}, AxisStatusItem.PositionFeedback) >= {Format(posEncoder)})") |
| 2187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(posEncoder) |
| 2189 | else | 앞 조건이 거짓인 경로입니다: else |
| 2191 | local-declaration | 지역 변수를 선언합니다: var posEncoder = (position + limit) * encoderScale; |
| 2191 | variable-initializer | 변수의 초기값을 지정합니다: posEncoder = (position + limit) * encoderScale |
| 2192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"wait(StatusGetAxisItem({encoderAxis}, AxisStatusItem.PositionFeedback) <= {Format(posEncoder)})") |
| 2192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(posEncoder) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetWaitForEncoder"]
 N0["L2172 if"]
 M -->|포함| N0
 N1["L2178 if"]
 M -->|포함| N1
 N2["L2184 if"]
 M -->|포함| N2
 N3["L2189 else"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetWaitForEncoder2Axis` · L2196–2210

[Drilling.File/Script/CAutomation1ScriptFile.cs:2196–2210](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2196-L2210)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetWaitForEncoder2Axis(string, string, bool, double, double, double, double) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axisX | string | None | False /  |
| axisY | string | None | False /  |
| inToOut | bool | None | False /  |
| posX | double | None | False /  |
| posY | double | None | False /  |
| limitX | double | None | False /  |
| limitY | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2198 | NormalizeAxis | resolved | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.NormalizeAxis(string?, string) · Drilling.File/Script/CAutomation1ScriptFile.cs:2514 |
| 2199 | NormalizeAxis | resolved | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.NormalizeAxis(string?, string) · Drilling.File/Script/CAutomation1ScriptFile.cs:2514 |
| 2202 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2202 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 2202 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 2202 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 2202 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 2206 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2206 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 2206 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 2206 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 2206 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 2209 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxis(axisX, _stageXAxis) |
| 2198 | local-declaration | 지역 변수를 선언합니다: var x = NormalizeAxis(axisX, _stageXAxis); |
| 2198 | variable-initializer | 변수의 초기값을 지정합니다: x = NormalizeAxis(axisX, _stageXAxis) |
| 2199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxis(axisY, _stageYAxis) |
| 2199 | local-declaration | 지역 변수를 선언합니다: var y = NormalizeAxis(axisY, _stageYAxis); |
| 2199 | variable-initializer | 변수의 초기값을 지정합니다: y = NormalizeAxis(axisY, _stageYAxis) |
| 2200 | if | 조건에 따라 분기합니다: if (inToOut) |
| 2202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"while(StatusGetAxisItem({x}, AxisStatusItem.PositionFeedback) > {Format(posX - limitX)} && StatusGetAxisItem({x}, AxisStatusItem.PositionFeedback) < {Format(posX + limitX)} && StatusGetAxisItem({y}, AxisStat… |
| 2202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(posX - limitX) |
| 2202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(posX + limitX) |
| 2202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(posY - limitY) |
| 2202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(posY + limitY) |
| 2204 | else | 앞 조건이 거짓인 경로입니다: else |
| 2206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"while(!(StatusGetAxisItem({x}, AxisStatusItem.PositionFeedback) > {Format(posX - limitX)} && StatusGetAxisItem({x}, AxisStatusItem.PositionFeedback) < {Format(posX + limitX)}) &#124;&#124; !(StatusGetAxisItem({y}, Axi… |
| 2206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(posX - limitX) |
| 2206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(posX + limitX) |
| 2206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(posY - limitY) |
| 2206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(posY + limitY) |
| 2209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add("end") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetWaitForEncoder2Axis"]
 N0["L2200 if"]
 M -->|포함| N0
 N1["L2204 else"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetWaitForStartAxis2` · L2212–2235

[Drilling.File/Script/CAutomation1ScriptFile.cs:2212–2235](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2212-L2235)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetWaitForStartAxis2(string, string, bool, double, double, double, double) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axisX | string | None | False /  |
| axisY | string | None | False /  |
| inToOut | bool | None | False /  |
| posX | double | None | False /  |
| posY | double | None | False /  |
| limitX | double | None | False /  |
| limitY | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2214 | NormalizeAxis | resolved | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.NormalizeAxis(string?, string) · Drilling.File/Script/CAutomation1ScriptFile.cs:2514 |
| 2215 | NormalizeAxis | resolved | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.NormalizeAxis(string?, string) · Drilling.File/Script/CAutomation1ScriptFile.cs:2514 |
| 2216 | IsUsableAxis | resolved | bool Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.IsUsableAxis(string?) · Drilling.File/Script/CAutomation1ScriptFile.cs:2519 |
| 2216 | IsUsableAxis | resolved | bool Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.IsUsableAxis(string?) · Drilling.File/Script/CAutomation1ScriptFile.cs:2519 |
| 2218 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2218 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 2219 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2223 | IsUsableAxis | resolved | bool Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.IsUsableAxis(string?) · Drilling.File/Script/CAutomation1ScriptFile.cs:2519 |
| 2223 | IsUsableAxis | resolved | bool Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.IsUsableAxis(string?) · Drilling.File/Script/CAutomation1ScriptFile.cs:2519 |
| 2225 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2225 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 2226 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2230 | IsUsableAxis | resolved | bool Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.IsUsableAxis(string?) · Drilling.File/Script/CAutomation1ScriptFile.cs:2519 |
| 2230 | IsUsableAxis | resolved | bool Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.IsUsableAxis(string?) · Drilling.File/Script/CAutomation1ScriptFile.cs:2519 |
| 2232 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2232 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 2232 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 2233 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxis(axisX, "NONE") |
| 2214 | local-declaration | 지역 변수를 선언합니다: var x = NormalizeAxis(axisX, "NONE"); |
| 2214 | variable-initializer | 변수의 초기값을 지정합니다: x = NormalizeAxis(axisX, "NONE") |
| 2215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxis(axisY, "NONE") |
| 2215 | local-declaration | 지역 변수를 선언합니다: var y = NormalizeAxis(axisY, "NONE"); |
| 2215 | variable-initializer | 변수의 초기값을 지정합니다: y = NormalizeAxis(axisY, "NONE") |
| 2216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsUsableAxis(x) |
| 2216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsUsableAxis(y) |
| 2216 | if | 조건에 따라 분기합니다: if (!IsUsableAxis(x) && IsUsableAxis(y)) |
| 2218 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"while(Abs(StatusGetAxisItem({y}, AxisStatusItem.PositionFeedback) - {Format(posY)}) < 0.005)") |
| 2218 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(posY) |
| 2219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add("end") |
| 2220 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 2223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsUsableAxis(y) |
| 2223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsUsableAxis(x) |
| 2223 | if | 조건에 따라 분기합니다: if (!IsUsableAxis(y) && IsUsableAxis(x)) |
| 2225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"while(Abs(StatusGetAxisItem({x}, AxisStatusItem.PositionFeedback) - {Format(posX)}) < 0.005)") |
| 2225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(posX) |
| 2226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add("end") |
| 2227 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 2230 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsUsableAxis(x) |
| 2230 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsUsableAxis(y) |
| 2230 | if | 조건에 따라 분기합니다: if (IsUsableAxis(x) && IsUsableAxis(y)) |
| 2232 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"while(Abs(StatusGetAxisItem({x}, AxisStatusItem.PositionFeedback) - {Format(posX)}) < 0.01 && Abs(StatusGetAxisItem({y}, AxisStatusItem.PositionFeedback) - {Format(posY)}) < 0.01)") |
| 2232 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(posX) |
| 2232 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(posY) |
| 2233 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add("end") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetWaitForStartAxis2"]
 N0["L2216 if"]
 M -->|포함| N0
 N1["L2223 if"]
 M -->|포함| N1
 N2["L2230 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetEncoderScaleFactor` · L2237–2247

[Drilling.File/Script/CAutomation1ScriptFile.cs:2237–2247](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2237-L2247)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetEncoderScaleFactor(string, string, int) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| galvoAxis | string | None | False /  |
| encoderAxis | string | None | False /  |
| scale | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2244 | NormalizeAxis | resolved | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.NormalizeAxis(string?, string) · Drilling.File/Script/CAutomation1ScriptFile.cs:2514 |
| 2245 | NormalizeAxis | resolved | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.NormalizeAxis(string?, string) · Drilling.File/Script/CAutomation1ScriptFile.cs:2514 |
| 2246 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2239 | if | 조건에 따라 분기합니다: if (scale == 0) |
| 2241 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 2244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxis(galvoAxis, _laserAxis) |
| 2244 | local-declaration | 지역 변수를 선언합니다: var galvo = NormalizeAxis(galvoAxis, _laserAxis); |
| 2244 | variable-initializer | 변수의 초기값을 지정합니다: galvo = NormalizeAxis(galvoAxis, _laserAxis) |
| 2245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxis(encoderAxis, _xAxis) |
| 2245 | local-declaration | 지역 변수를 선언합니다: var encoder = NormalizeAxis(encoderAxis, _xAxis); |
| 2245 | variable-initializer | 변수의 초기값을 지정합니다: encoder = NormalizeAxis(encoderAxis, _xAxis) |
| 2246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"GalvoEncoderScaleFactorSet({galvo}, ParameterGetAxisValue({encoder}, AxisParameter.CountsPerUnit) / {scale})") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetEncoderScaleFactor"]
 N0["L2239 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetEncoderScaleFactor` · L2249–2256

[Drilling.File/Script/CAutomation1ScriptFile.cs:2249–2256](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2249-L2256)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetEncoderScaleFactor(string, string, bool) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| galvoAxis | string | None | False /  |
| encoderAxis | string | None | False /  |
| directionPlus | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2251 | NormalizeAxis | resolved | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.NormalizeAxis(string?, string) · Drilling.File/Script/CAutomation1ScriptFile.cs:2514 |
| 2252 | NormalizeAxis | resolved | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.NormalizeAxis(string?, string) · Drilling.File/Script/CAutomation1ScriptFile.cs:2514 |
| 2254 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2255 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2251 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxis(galvoAxis, _laserAxis) |
| 2251 | local-declaration | 지역 변수를 선언합니다: var galvo = NormalizeAxis(galvoAxis, _laserAxis); |
| 2251 | variable-initializer | 변수의 초기값을 지정합니다: galvo = NormalizeAxis(galvoAxis, _laserAxis) |
| 2252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxis(encoderAxis, _stageXAxis) |
| 2252 | local-declaration | 지역 변수를 선언합니다: var encoder = NormalizeAxis(encoderAxis, _stageXAxis); |
| 2252 | variable-initializer | 변수의 초기값을 지정합니다: encoder = NormalizeAxis(encoderAxis, _stageXAxis) |
| 2253 | conditional-expression | 조건에 따라 결과식을 선택합니다: directionPlus ? "" : " * -1" |
| 2253 | local-declaration | 지역 변수를 선언합니다: var sign = directionPlus ? "" : " * -1"; |
| 2253 | variable-initializer | 변수의 초기값을 지정합니다: sign = directionPlus ? "" : " * -1" |
| 2254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"$EncoderScale{galvo} = ParameterGetAxisValue({galvo},AxisParameter.CountsPerUnit) / (ParameterGetAxisValue({encoder},AxisParameter.CountsPerUnit) / ParameterGetAxisValue({encoder},AxisParameter.AuxiliaryEmul… |
| 2255 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"GalvoEncoderScaleFactorSet({galvo}, $EncoderScale{galvo})") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetEncoderScaleFactor` · L2258–2269

[Drilling.File/Script/CAutomation1ScriptFile.cs:2258–2269](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2258-L2269)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetEncoderScaleFactor(string, string, double, double, bool) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| galvoAxis | string | None | False /  |
| encoderAxis | string | None | False /  |
| encoderX | double | None | False /  |
| encoderY | double | None | False /  |
| directionPlus | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2260 | Math.Abs | resolved | double System.Math.Abs(double) |
| 2265 | NormalizeAxis | resolved | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.NormalizeAxis(string?, string) · Drilling.File/Script/CAutomation1ScriptFile.cs:2514 |
| 2267 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2267 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 2267 | Math.Abs | resolved | double System.Math.Abs(double) |
| 2268 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2260 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(encoderX) |
| 2260 | if | 조건에 따라 분기합니다: if (Math.Abs(encoderX) < 0.000001) |
| 2262 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 2265 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxis(galvoAxis, _laserAxis) |
| 2265 | local-declaration | 지역 변수를 선언합니다: var galvo = NormalizeAxis(galvoAxis, _laserAxis); |
| 2265 | variable-initializer | 변수의 초기값을 지정합니다: galvo = NormalizeAxis(galvoAxis, _laserAxis) |
| 2266 | conditional-expression | 조건에 따라 결과식을 선택합니다: directionPlus ? "" : "-" |
| 2266 | local-declaration | 지역 변수를 선언합니다: var sign = directionPlus ? "" : "-"; |
| 2266 | variable-initializer | 변수의 초기값을 지정합니다: sign = directionPlus ? "" : "-" |
| 2267 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"$EncoderScale{galvo} = ParameterGetAxisValue({galvo},AxisParameter.CountsPerUnit) / {Format(Math.Abs(encoderX))}") |
| 2267 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(Math.Abs(encoderX)) |
| 2267 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(encoderX) |
| 2268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"GalvoEncoderScaleFactorSet({galvo}, {sign}$EncoderScale{galvo})") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetEncoderScaleFactor"]
 N0["L2260 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetEncoderScaleFactorByPrimaryDivider` · L2271–2283

[Drilling.File/Script/CAutomation1ScriptFile.cs:2271–2283](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2271-L2283)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetEncoderScaleFactorByPrimaryDivider(string, string, bool) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| galvoAxis | string | None | False /  |
| encoderAxis | string | None | False /  |
| directionPlus | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2273 | NormalizeAxis | resolved | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.NormalizeAxis(string?, string) · Drilling.File/Script/CAutomation1ScriptFile.cs:2514 |
| 2274 | NormalizeAxis | resolved | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.NormalizeAxis(string?, string) · Drilling.File/Script/CAutomation1ScriptFile.cs:2514 |
| 2275 | IsUsableAxis | resolved | bool Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.IsUsableAxis(string?) · Drilling.File/Script/CAutomation1ScriptFile.cs:2519 |
| 2281 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2282 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxis(galvoAxis, _laserAxis) |
| 2273 | local-declaration | 지역 변수를 선언합니다: var galvo = NormalizeAxis(galvoAxis, _laserAxis); |
| 2273 | variable-initializer | 변수의 초기값을 지정합니다: galvo = NormalizeAxis(galvoAxis, _laserAxis) |
| 2274 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxis(encoderAxis, "NONE") |
| 2274 | local-declaration | 지역 변수를 선언합니다: var encoder = NormalizeAxis(encoderAxis, "NONE"); |
| 2274 | variable-initializer | 변수의 초기값을 지정합니다: encoder = NormalizeAxis(encoderAxis, "NONE") |
| 2275 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsUsableAxis(encoder) |
| 2275 | if | 조건에 따라 분기합니다: if (!IsUsableAxis(encoder)) |
| 2277 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 2280 | conditional-expression | 조건에 따라 결과식을 선택합니다: directionPlus ? "" : " * -1" |
| 2280 | local-declaration | 지역 변수를 선언합니다: var sign = directionPlus ? "" : " * -1"; |
| 2280 | variable-initializer | 변수의 초기값을 지정합니다: sign = directionPlus ? "" : " * -1" |
| 2281 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"$EncoderScale{galvo} = ParameterGetAxisValue({galvo}, AxisParameter.CountsPerUnit) / (ParameterGetAxisValue({encoder}, AxisParameter.CountsPerUnit) / ParameterGetAxisValue({encoder}, AxisParameter.PrimaryEmu… |
| 2282 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"GalvoEncoderScaleFactorSet({galvo}, $EncoderScale{galvo})") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetEncoderScaleFactorByPrimaryDivider"]
 N0["L2275 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InitEncoderCount` · L2285–2289

[Drilling.File/Script/CAutomation1ScriptFile.cs:2285–2289](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2285-L2289)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.InitEncoderCount(string) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| galvoAxis | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2287 | NormalizeAxis | resolved | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.NormalizeAxis(string?, string) · Drilling.File/Script/CAutomation1ScriptFile.cs:2514 |
| 2288 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2287 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxis(galvoAxis, _laserAxis) |
| 2287 | local-declaration | 지역 변수를 선언합니다: var galvo = NormalizeAxis(galvoAxis, _laserAxis); |
| 2287 | variable-initializer | 변수의 초기값을 지정합니다: galvo = NormalizeAxis(galvoAxis, _laserAxis) |
| 2288 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"DriveSetAuxiliaryFeedback({galvo}, 0)") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EncoderNotFeedback` · L2291–2295

[Drilling.File/Script/CAutomation1ScriptFile.cs:2291–2295](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2291-L2295)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.EncoderNotFeedback(string) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2293 | NormalizeAxis | resolved | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.NormalizeAxis(string?, string) · Drilling.File/Script/CAutomation1ScriptFile.cs:2514 |
| 2294 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxis(axis, _stageXAxis) |
| 2293 | local-declaration | 지역 변수를 선언합니다: var encoderAxis = NormalizeAxis(axis, _stageXAxis); |
| 2293 | variable-initializer | 변수의 초기값을 지정합니다: encoderAxis = NormalizeAxis(axis, _stageXAxis) |
| 2294 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"DriveEncoderOutputOff({encoderAxis}, 0)") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReleaseEncoderScaleFactor` · L2297–2301

[Drilling.File/Script/CAutomation1ScriptFile.cs:2297–2301](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2297-L2301)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.ReleaseEncoderScaleFactor(string) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| galvoAxis | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2299 | NormalizeAxis | resolved | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.NormalizeAxis(string?, string) · Drilling.File/Script/CAutomation1ScriptFile.cs:2514 |
| 2300 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2299 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxis(galvoAxis, _laserAxis) |
| 2299 | local-declaration | 지역 변수를 선언합니다: var galvo = NormalizeAxis(galvoAxis, _laserAxis); |
| 2299 | variable-initializer | 변수의 초기값을 지정합니다: galvo = NormalizeAxis(galvoAxis, _laserAxis) |
| 2300 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"GalvoEncoderScaleFactorSet({galvo}, 0)") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LaserAuto` · L2303–2306

[Drilling.File/Script/CAutomation1ScriptFile.cs:2303–2306](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2303-L2306)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.LaserAuto() |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2089–2089](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2089-L2089) | LaserAuto | True |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2115–2115](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2115-L2115) | LaserAuto | True |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2305 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"GalvoLaserOutput({_laserAxis}, GalvoLaser.Auto)") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LaserOn` · L2308–2311

[Drilling.File/Script/CAutomation1ScriptFile.cs:2308–2311](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2308-L2311)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.LaserOn() |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2310 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2310 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"GalvoLaserOutput({_laserAxis}, GalvoLaser.On)") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LaserOff` · L2313–2316

[Drilling.File/Script/CAutomation1ScriptFile.cs:2313–2316](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2313-L2316)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.LaserOff() |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2387–2387](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2387-L2387) | LaserOff | True |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2315 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2315 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"GalvoLaserOutput({_laserAxis}, GalvoLaser.Off)") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PsoLaserControl` · L2318–2321

[Drilling.File/Script/CAutomation1ScriptFile.cs:2318–2321](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2318-L2321)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.PsoLaserControl(bool, bool) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| on | bool | None | False /  |
| manual | bool | None | True / false |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LaserFire` · L2323–2326

[Drilling.File/Script/CAutomation1ScriptFile.cs:2323–2326](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2323-L2326)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.LaserFire(bool) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| on | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Jump` · L2328–2340

[Drilling.File/Script/CAutomation1ScriptFile.cs:2328–2340](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2328-L2340)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.Jump(double, double) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| x | double | None | False /  |
| y | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2365–2365](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2365-L2365) | Jump | True |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2336 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2336 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 2336 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 2337 | AddMoveTactTime | resolved | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.AddMoveTactTime(double, double, double) · Drilling.File/Script/CAutomation1ScriptFile.cs:2503 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2330 | if | 조건에 따라 분기합니다: if (!(x == 0.0 && y == 0.0) && _currentX == x && _currentY == y) |
| 2332 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 2336 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"MoveRapid([{_xAxis}, {_yAxis}], [{Format(x)}, {Format(y)}])") |
| 2336 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(x) |
| 2336 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(y) |
| 2337 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddMoveTactTime(x, y, _jumpSpeedMeterPerSec) |
| 2338 | assignment | 값을 대상에 대입합니다: _currentX = x |
| 2339 | assignment | 값을 대상에 대입합니다: _currentY = y |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Jump"]
 N0["L2330 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Mark` · L2342–2354

[Drilling.File/Script/CAutomation1ScriptFile.cs:2342–2354](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2342-L2354)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.Mark(double, double) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| x | double | None | False /  |
| y | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2370–2370](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2370-L2370) | Mark | True |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2350 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2350 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 2350 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 2351 | AddMoveTactTime | resolved | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.AddMoveTactTime(double, double, double) · Drilling.File/Script/CAutomation1ScriptFile.cs:2503 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2344 | if | 조건에 따라 분기합니다: if (_currentX == x && _currentY == y) |
| 2346 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 2350 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"MoveLinear([{_xAxis}, {_yAxis}], [{Format(x)}, {Format(y)}])") |
| 2350 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(x) |
| 2350 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(y) |
| 2351 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddMoveTactTime(x, y, _markSpeedMeterPerSec) |
| 2352 | assignment | 값을 대상에 대입합니다: _currentX = x |
| 2353 | assignment | 값을 대상에 대입합니다: _currentY = y |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Mark"]
 N0["L2344 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GCodeMove` · L2356–2361

[Drilling.File/Script/CAutomation1ScriptFile.cs:2356–2361](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2356-L2361)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.GCodeMove(double, double) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| x | double | None | False /  |
| y | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1602–1602](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1602-L1602) | GCodeMove | True |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2358 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2358 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 2358 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"G0 {_xAxis} {Format(x)} {_yAxis} {Format(y)}") |
| 2358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(x) |
| 2358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(y) |
| 2359 | assignment | 값을 대상에 대입합니다: _currentX = x |
| 2360 | assignment | 값을 대상에 대입합니다: _currentY = y |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `JumpRel` · L2363–2366

[Drilling.File/Script/CAutomation1ScriptFile.cs:2363–2366](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2363-L2366)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.JumpRel(double, double) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| x | double | None | False /  |
| y | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2365 | Jump | resolved · 동적 구현 선택 가능 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.Jump(double, double) · Drilling.File/Script/CAutomation1ScriptFile.cs:2328 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2365 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Jump(_currentX + x, _currentY + y) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `MarkRel` · L2368–2371

[Drilling.File/Script/CAutomation1ScriptFile.cs:2368–2371](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2368-L2371)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.MarkRel(double, double) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| x | double | None | False /  |
| y | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2370 | Mark | resolved · 동적 구현 선택 가능 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.Mark(double, double) · Drilling.File/Script/CAutomation1ScriptFile.cs:2342 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2370 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Mark(_currentX + x, _currentY + y) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Arc` · L2373–2382

[Drilling.File/Script/CAutomation1ScriptFile.cs:2373–2382](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2373-L2382)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.Arc(double, double, double, double, double, double, double) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| startX | double | None | False /  |
| startY | double | None | False /  |
| endX | double | None | False /  |
| endY | double | None | False /  |
| centerX | double | None | False /  |
| centerY | double | None | False /  |
| angle | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2379 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2379 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 2379 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 2379 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 2379 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2375 | local-declaration | 지역 변수를 선언합니다: var i = centerX - startX; |
| 2375 | variable-initializer | 변수의 초기값을 지정합니다: i = centerX - startX |
| 2376 | local-declaration | 지역 변수를 선언합니다: var j = centerY - startY; |
| 2376 | variable-initializer | 변수의 초기값을 지정합니다: j = centerY - startY |
| 2377 | conditional-expression | 조건에 따라 결과식을 선택합니다: angle >= 0.0 ? "MoveCw" : "MoveCcw" |
| 2377 | local-declaration | 지역 변수를 선언합니다: var command = angle >= 0.0 ? "MoveCw" : "MoveCcw"; |
| 2377 | variable-initializer | 변수의 초기값을 지정합니다: command = angle >= 0.0 ? "MoveCw" : "MoveCcw" |
| 2379 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"{command}([{_xAxis}, {_yAxis}], [{Format(endX)}, {Format(endY)}], [{Format(i)}, {Format(j)}])") |
| 2379 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(endX) |
| 2379 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(endY) |
| 2379 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(i) |
| 2379 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(j) |
| 2380 | assignment | 값을 대상에 대입합니다: _currentX = endX |
| 2381 | assignment | 값을 대상에 대입합니다: _currentY = endY |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `JumpLinear` · L2384–2393

[Drilling.File/Script/CAutomation1ScriptFile.cs:2384–2393](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2384-L2393)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.JumpLinear(double, double) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| x | double | None | False /  |
| y | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2386 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2386 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 2387 | LaserOff | resolved · 동적 구현 선택 가능 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.LaserOff() · Drilling.File/Script/CAutomation1ScriptFile.cs:2313 |
| 2389 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2389 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 2389 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |
| 2390 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2390 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2386 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"SetupCoordinatedSpeed({Format(_jumpSpeedMeterPerSec * 1000.0)})") |
| 2386 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(_jumpSpeedMeterPerSec * 1000.0) |
| 2387 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LaserOff() |
| 2389 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"MoveLinear([{_xAxis}, {_yAxis}], [{Format(x)}, {Format(y)}])") |
| 2389 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(x) |
| 2389 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(y) |
| 2390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"SetupCoordinatedSpeed({Format(_markSpeedMeterPerSec * 1000.0)})") |
| 2390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(_markSpeedMeterPerSec * 1000.0) |
| 2391 | assignment | 값을 대상에 대입합니다: _currentX = x |
| 2392 | assignment | 값을 대상에 대입합니다: _currentY = y |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `WaitMoveDone` · L2395–2398

[Drilling.File/Script/CAutomation1ScriptFile.cs:2395–2398](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2395-L2398)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.WaitMoveDone() |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2060–2060](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2060-L2060) | WaitMoveDone | True |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2072–2072](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2072-L2072) | WaitMoveDone | True |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2397 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2397 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"WaitForMotionDone([{_xAxis}, {_yAxis}])") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Dwell` · L2400–2408

[Drilling.File/Script/CAutomation1ScriptFile.cs:2400–2408](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2400-L2408)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.Dwell(double) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| delay | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2407 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2407 | Format | resolved | string Drilling.File.Script.CAutomation1ScriptFile.Format(double) · Drilling.File/Script/CAutomation1ScriptFile.cs:1354 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2402 | if | 조건에 따라 분기합니다: if (delay <= 0.0) |
| 2404 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 2407 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"Dwell({Format(delay)})") |
| 2407 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(delay) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Dwell"]
 N0["L2402 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EnableAxisPair` · L2410–2413

[Drilling.File/Script/CAutomation1ScriptFile.cs:2410–2413](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2410-L2413)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.EnableAxisPair() |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2412 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2412 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"Enable([{_xAxis}, {_yAxis}])") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DisableAxisPair` · L2415–2418

[Drilling.File/Script/CAutomation1ScriptFile.cs:2415–2418](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2415-L2418)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.DisableAxisPair() |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2417 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2417 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"Disable([{_xAxis}, {_yAxis}])") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FaultAckAxisPair` · L2420–2423

[Drilling.File/Script/CAutomation1ScriptFile.cs:2420–2423](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2420-L2423)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.FaultAckAxisPair() |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `HomeAxisPair` · L2425–2428

[Drilling.File/Script/CAutomation1ScriptFile.cs:2425–2428](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2425-L2428)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.HomeAxisPair() |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2427 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2427 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"Home([{_xAxis}, {_yAxis}])") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OffsetClearAxisPair` · L2430–2433

[Drilling.File/Script/CAutomation1ScriptFile.cs:2430–2433](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2430-L2433)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.OffsetClearAxisPair() |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OffsetSetAxisPair` · L2435–2438

[Drilling.File/Script/CAutomation1ScriptFile.cs:2435–2438](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2435-L2438)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.OffsetSetAxisPair(double, double) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| x | double | None | False /  |
| y | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetSignalLogTrigger` · L2440–2443

[Drilling.File/Script/CAutomation1ScriptFile.cs:2440–2443](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2440-L2443)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetSignalLogTrigger(bool) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| use | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ProgramStart` · L2445–2448

[Drilling.File/Script/CAutomation1ScriptFile.cs:2445–2448](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2445-L2448)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.ProgramStart() |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2447 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2447 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add("program") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ProgramEnd` · L2450–2453

[Drilling.File/Script/CAutomation1ScriptFile.cs:2450–2453](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2450-L2453)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.ProgramEnd() |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2452 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2452 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add("end") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BufferedEnd` · L2455–2458

[Drilling.File/Script/CAutomation1ScriptFile.cs:2455–2458](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2455-L2458)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.BufferedEnd() |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2457 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2457 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add("CommandQueueStop()") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `WaitInpos` · L2460–2463

[Drilling.File/Script/CAutomation1ScriptFile.cs:2460–2463](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2460-L2463)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.WaitInpos() |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetHomePos` · L2465–2468

[Drilling.File/Script/CAutomation1ScriptFile.cs:2465–2468](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2465-L2468)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetHomePos() |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetGalvoPosZero` · L2470–2475

[Drilling.File/Script/CAutomation1ScriptFile.cs:2470–2475](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2470-L2475)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.SetGalvoPosZero() |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2472 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2472 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add($"MoveRapid([{_xAxis}, {_yAxis}], [0, 0])") |
| 2473 | assignment | 값을 대상에 대입합니다: _currentX = 0.0 |
| 2474 | assignment | 값을 대상에 대입합니다: _currentY = 0.0 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `End` · L2477–2488

[Drilling.File/Script/CAutomation1ScriptFile.cs:2477–2488](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2477-L2488)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.End(bool) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| bufferedRun | bool | None | True / false |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2495–2495](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2495-L2495) | End | True |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2481 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 2484 | _lines[^1].Trim().Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 2484 | _lines[^1].Trim | resolved | string string.Trim() |
| 2486 | _lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2479 | if | 조건에 따라 분기합니다: if (bufferedRun) |
| 2481 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add("CommandQueueStop()") |
| 2484 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines[^1].Trim().Equals("end", StringComparison.OrdinalIgnoreCase) |
| 2484 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines[^1].Trim() |
| 2484 | if | 조건에 따라 분기합니다: if (_lines.Count == 0 &#124;&#124; !_lines[^1].Trim().Equals("end", StringComparison.OrdinalIgnoreCase)) |
| 2486 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines.Add("end") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["End"]
 N0["L2479 if"]
 M -->|포함| N0
 N1["L2484 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Save` · L2490–2501

[Drilling.File/Script/CAutomation1ScriptFile.cs:2490–2501](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2490-L2501)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Station.ST_SCRIPT_BUILD_RESULT Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.Save(System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | Drilling.Common.Station.ST_SCRIPT_BUILD_RESULT |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2492 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 2493 | _lines[^1].Trim().Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 2493 | _lines[^1].Trim | resolved | string string.Trim() |
| 2495 | End | resolved · 동적 구현 선택 가능 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.End(bool) · Drilling.File/Script/CAutomation1ScriptFile.cs:2477 |
| 2498 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 2499 | System.IO.File.WriteAllLines | resolved | void System.IO.File.WriteAllLines(string, System.Collections.Generic.IEnumerable<string>, System.Text.Encoding) |
| 2500 | new ST_SCRIPT_BUILD_RESULT | resolved | Drilling.Common.Station.ST_SCRIPT_BUILD_RESULT.ST_SCRIPT_BUILD_RESULT(string, string, int, System.DateTimeOffset, System.Collections.Generic.IReadOnlyList<Drilling.Common.Station.ST_HEAD_SCRIPT_RESULT>) · Drilling.Common/Station/CStationManager.cs:339 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2492 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 2493 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines[^1].Trim().Equals("end", StringComparison.OrdinalIgnoreCase) |
| 2493 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lines[^1].Trim() |
| 2493 | if | 조건에 따라 분기합니다: if (_lines.Count == 0 &#124;&#124; !_lines[^1].Trim().Equals("end", StringComparison.OrdinalIgnoreCase)) |
| 2495 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: End() |
| 2498 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(_scriptDirectory) |
| 2499 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllLines(FilePath, _lines, Encoding.UTF8) |
| 2500 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_SCRIPT_BUILD_RESULT(FileName, FilePath, _pointCount, _createdAt, []) |
| 2500 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_SCRIPT_BUILD_RESULT(FileName, FilePath, _pointCount, _createdAt, []); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Save"]
 N0["L2493 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AddMoveTactTime` · L2503–2512

[Drilling.File/Script/CAutomation1ScriptFile.cs:2503–2512](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2503-L2512)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.AddMoveTactTime(double, double, double) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| nextX | double | None | False /  |
| nextY | double | None | False /  |
| speed | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2337–2337](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2337-L2337) | AddMoveTactTime | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2351–2351](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2351-L2351) | AddMoveTactTime | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2510 | Math.Sqrt | resolved | double System.Math.Sqrt(double) |
| 2510 | Math.Pow | resolved | double System.Math.Pow(double, double) |
| 2510 | Math.Pow | resolved | double System.Math.Pow(double, double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2505 | if | 조건에 따라 분기합니다: if (speed <= 0.0) |
| 2507 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 2510 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sqrt(Math.Pow(nextY - _currentY, 2) + Math.Pow(nextX - _currentX, 2)) |
| 2510 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Pow(nextY - _currentY, 2) |
| 2510 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Pow(nextX - _currentX, 2) |
| 2510 | local-declaration | 지역 변수를 선언합니다: var distance = Math.Sqrt(Math.Pow(nextY - _currentY, 2) + Math.Pow(nextX - _currentX, 2)); |
| 2510 | variable-initializer | 변수의 초기값을 지정합니다: distance = Math.Sqrt(Math.Pow(nextY - _currentY, 2) + Math.Pow(nextX - _currentX, 2)) |
| 2511 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: _tactTime += distance / (speed * 1000.0) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AddMoveTactTime"]
 N0["L2505 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NormalizeAxis` · L2514–2517

[Drilling.File/Script/CAutomation1ScriptFile.cs:2514–2517](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2514-L2517)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.NormalizeAxis(string?, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | string? | None | False /  |
| defaultAxis | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1607–1607](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1607-L1607) | NormalizeAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1608–1608](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1608-L1608) | NormalizeAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1609–1609](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1609-L1609) | NormalizeAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1614–1614](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1614-L1614) | NormalizeAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1615–1615](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1615-L1615) | NormalizeAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1849–1849](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1849-L1849) | NormalizeAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1849–1849](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1849-L1849) | NormalizeAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1916–1916](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1916-L1916) | NormalizeAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1994–1994](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1994-L1994) | NormalizeAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1995–1995](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1995-L1995) | NormalizeAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2009–2009](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2009-L2009) | NormalizeAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2163–2163](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2163-L2163) | NormalizeAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2171–2171](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2171-L2171) | NormalizeAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2198–2198](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2198-L2198) | NormalizeAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2199–2199](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2199-L2199) | NormalizeAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2214–2214](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2214-L2214) | NormalizeAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2215–2215](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2215-L2215) | NormalizeAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2244–2244](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2244-L2244) | NormalizeAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2245–2245](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2245-L2245) | NormalizeAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2251–2251](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2251-L2251) | NormalizeAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2252–2252](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2252-L2252) | NormalizeAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2265–2265](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2265-L2265) | NormalizeAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2273–2273](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2273-L2273) | NormalizeAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2274–2274](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2274-L2274) | NormalizeAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2287–2287](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2287-L2287) | NormalizeAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2293–2293](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2293-L2293) | NormalizeAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2299–2299](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2299-L2299) | NormalizeAxis | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2516 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 2516 | axis.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2516 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(axis) |
| 2516 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: axis.Trim() |
| 2516 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(axis) ? defaultAxis : axis.Trim() |
| 2516 | return | 호출자에게 값 또는 제어를 반환합니다: return string.IsNullOrWhiteSpace(axis) ? defaultAxis : axis.Trim(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsUsableAxis` · L2519–2522

[Drilling.File/Script/CAutomation1ScriptFile.cs:2519–2522](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2519-L2522)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.File.Script.CAutomation1ScriptFile.CAutomation1Script.IsUsableAxis(string?) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.File/Script/CAutomation1ScriptFile.cs:62026:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | string? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1714–1714](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1714-L1714) | IsUsableAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1719–1719](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1719-L1719) | IsUsableAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1757–1757](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1757-L1757) | IsUsableAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1762–1762](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1762-L1762) | IsUsableAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1767–1767](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1767-L1767) | IsUsableAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1773–1773](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1773-L1773) | IsUsableAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1784–1784](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1784-L1784) | IsUsableAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1791–1791](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1791-L1791) | IsUsableAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1801–1801](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1801-L1801) | IsUsableAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1806–1806](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1806-L1806) | IsUsableAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1814–1814](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1814-L1814) | IsUsableAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1819–1819](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1819-L1819) | IsUsableAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1947–1947](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1947-L1947) | IsUsableAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1955–1955](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1955-L1955) | IsUsableAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:1996–1996](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L1996-L1996) | IsUsableAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2001–2001](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2001-L2001) | IsUsableAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2010–2010](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2010-L2010) | IsUsableAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2028–2028](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2028-L2028) | IsUsableAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2033–2033](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2033-L2033) | IsUsableAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2216–2216](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2216-L2216) | IsUsableAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2216–2216](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2216-L2216) | IsUsableAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2223–2223](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2223-L2223) | IsUsableAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2223–2223](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2223-L2223) | IsUsableAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2230–2230](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2230-L2230) | IsUsableAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2230–2230](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2230-L2230) | IsUsableAxis | False |
| [Drilling.File/Script/CAutomation1ScriptFile.cs:2275–2275](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Script/CAutomation1ScriptFile.cs#L2275-L2275) | IsUsableAxis | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 2521 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 2521 | axis.Trim().Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 2521 | axis.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 2521 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(axis) |
| 2521 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: axis.Trim().Equals("NONE", StringComparison.OrdinalIgnoreCase) |
| 2521 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: axis.Trim() |
| 2521 | return | 호출자에게 값 또는 제어를 반환합니다: return !string.IsNullOrWhiteSpace(axis) && !axis.Trim().Equals("NONE", StringComparison.OrdinalIgnoreCase); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.File/Script/CAutomation1ScriptFile.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
