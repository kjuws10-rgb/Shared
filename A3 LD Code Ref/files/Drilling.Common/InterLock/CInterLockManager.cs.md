# Drilling.Common/InterLock/CInterLockManager.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | f5126ea4caf51660a4c20e40aceaacddb32e705d |
| 원본 SHA256 | 5cc2e910bd8fc54365d41c37a1ca339e8c23034bda26240cb05b3440bbe1593e |
| 파일 분류 | code |
| 원본 크기/행 | 22,431 bytes / 360 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../diagrams/files/9b8cdb355066a6804291.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CInterLockManager | ClassDeclaration | 13–332 | CInterLockManager |
| ST_INTERLOCK_CHECK | RecordDeclaration | 124–124 | ST_INTERLOCK_CHECK |
| EN_INTERLOCK_TARGET | EnumDeclaration | 334–341 | EN_INTERLOCK_TARGET |
| EN_INTERLOCK_LEVEL | EnumDeclaration | 343–348 | EN_INTERLOCK_LEVEL |
| ST_AXIS_POSITION_LIMIT | RecordDeclaration | 350–350 | ST_AXIS_POSITION_LIMIT |
| ST_INTERLOCK_ITEM | RecordDeclaration | 351–356 | ST_INTERLOCK_ITEM |
| ST_INTERLOCK_RULE | RecordDeclaration | 358–358 | ST_INTERLOCK_RULE |
| ST_INTERLOCK_SUMMARY | RecordDeclaration | 359–359 | ST_INTERLOCK_SUMMARY |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| Rules | FieldDeclaration | L15–27 | System.Collections.Generic.IReadOnlyList<Drilling.Common.InterLock.ST_INTERLOCK_RULE> Drilling.Common.InterLock.CInterLockManager.Rules |
| Evaluate | MethodDeclaration | L28–29 | Drilling.Common.InterLock.ST_INTERLOCK_SUMMARY Drilling.Common.InterLock.CInterLockManager.Evaluate(Drilling.Common.Managers.ST_DEVICE_STATUS) |
| Evaluate | MethodDeclaration | L31–85 | Drilling.Common.InterLock.ST_INTERLOCK_SUMMARY Drilling.Common.InterLock.CInterLockManager.Evaluate(Drilling.Common.Managers.ST_DEVICE_STATUS, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.InterLock.ST_AXIS_POSITION_LIMIT>?) |
| EvaluateInterlockRule | LocalFunctionStatement | L33–36 | Drilling.Common.InterLock.CInterLockManager.ST_INTERLOCK_CHECK EvaluateInterlockRule(Drilling.Common.InterLock.ST_INTERLOCK_RULE) |
| SelectInterlockItem | LocalFunctionStatement | L39–45 | Drilling.Common.InterLock.ST_INTERLOCK_ITEM SelectInterlockItem(Drilling.Common.InterLock.CInterLockManager.ST_INTERLOCK_CHECK) |
| IsAlarmOn | LocalFunctionStatement | L48–51 | bool IsAlarmOn(Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS) |
| MatchesItem | LocalFunctionStatement | L75–78 | bool MatchesItem(Drilling.Common.InterLock.ST_INTERLOCK_ITEM) |
| EvaluateRule | MethodDeclaration | L87–102 | Drilling.Common.InterLock.CInterLockManager.ST_INTERLOCK_CHECK Drilling.Common.InterLock.CInterLockManager.EvaluateRule(Drilling.Common.InterLock.ST_INTERLOCK_RULE, Drilling.Common.Managers.ST_DEVICE_STATUS) |
| MatchesItem | LocalFunctionStatement | L89–92 | bool MatchesItem(Drilling.Common.Motion.ST_IO_STATUS) |
| IsTargetOk | MethodDeclaration | L104–117 | bool Drilling.Common.InterLock.CInterLockManager.IsTargetOk(System.Collections.Generic.IEnumerable<Drilling.Common.InterLock.CInterLockManager.ST_INTERLOCK_CHECK>, Drilling.Common.InterLock.EN_INTERLOCK_TARGET) |
| ShouldIncludeItem | LocalFunctionStatement | L106–109 | bool ShouldIncludeItem(Drilling.Common.InterLock.CInterLockManager.ST_INTERLOCK_CHECK) |
| IsIsOk | LocalFunctionStatement | L111–114 | bool IsIsOk(Drilling.Common.InterLock.CInterLockManager.ST_INTERLOCK_CHECK) |
| Rule | MethodDeclaration | L119–122 | Drilling.Common.InterLock.ST_INTERLOCK_RULE Drilling.Common.InterLock.CInterLockManager.Rule(string, string, bool, string, string, Drilling.Common.InterLock.EN_INTERLOCK_LEVEL, Drilling.Common.InterLock.EN_INTERLOCK_TARGET) |
| AxisPositionRangeSignal | FieldDeclaration | L126–126 | string Drilling.Common.InterLock.CInterLockManager.AxisPositionRangeSignal |
| AxisPositionLimitMinKey | FieldDeclaration | L127–127 | string Drilling.Common.InterLock.CInterLockManager.AxisPositionLimitMinKey |
| AxisPositionLimitMaxKey | FieldDeclaration | L128–128 | string Drilling.Common.InterLock.CInterLockManager.AxisPositionLimitMaxKey |
| AxisPositionLimitSetPosSuffix | FieldDeclaration | L129–129 | string Drilling.Common.InterLock.CInterLockManager.AxisPositionLimitSetPosSuffix |
| NormalizeAxisLimitKey | MethodDeclaration | L131–137 | string Drilling.Common.InterLock.CInterLockManager.NormalizeAxisLimitKey(string) |
| ReadAxisPositionLimits | MethodDeclaration | L139–161 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.InterLock.ST_AXIS_POSITION_LIMIT> Drilling.Common.InterLock.CInterLockManager.ReadAxisPositionLimits(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>) |
| LegacyScannerZHead | MethodDeclaration | L164–169 | int? Drilling.Common.InterLock.CInterLockManager.LegacyScannerZHead(string) |
| ScannerHeadNo | MethodDeclaration | L171–178 | int? Drilling.Common.InterLock.CInterLockManager.ScannerHeadNo(string) |
| TryGetAxisPositionLimit | MethodDeclaration | L180–188 | bool Drilling.Common.InterLock.CInterLockManager.TryGetAxisPositionLimit(System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.InterLock.ST_AXIS_POSITION_LIMIT>, Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS, out Drilling.Common.InterLock.ST_AXIS_POSITION_LIMIT) |
| EvaluateHeadUse | MethodDeclaration | L191–202 | System.Collections.Generic.IReadOnlyList<Drilling.Common.InterLock.ST_INTERLOCK_ITEM> Drilling.Common.InterLock.CInterLockManager.EvaluateHeadUse(System.Collections.Generic.IReadOnlyDictionary<string, string>?) |
| EvaluateDoeZ | MethodDeclaration | L205–247 | System.Collections.Generic.IReadOnlyList<Drilling.Common.InterLock.ST_INTERLOCK_ITEM> Drilling.Common.InterLock.CInterLockManager.EvaluateDoeZ(System.Collections.Generic.IReadOnlyDictionary<string, string>, System.Func<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING, Drilling.Common.Automation.ST_AUTOMATION_STATUS_SNAPSHOT<Drilling.Common.Automation.ST_AUTOMATION_AXIS_STATUS>>) |
| Add | LocalFunctionStatement | L213–213 | void Add(bool, string, string) |
| ReadDoeZNumber | MethodDeclaration | L249–253 | bool Drilling.Common.InterLock.CInterLockManager.ReadDoeZNumber(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, out double) |
| OpticPositionTolerance | FieldDeclaration | L257–257 | double Drilling.Common.InterLock.CInterLockManager.OpticPositionTolerance |
| EvaluateOptics | MethodDeclaration | L258–322 | System.Collections.Generic.IReadOnlyList<Drilling.Common.InterLock.ST_INTERLOCK_ITEM> Drilling.Common.InterLock.CInterLockManager.EvaluateOptics(System.Collections.Generic.IReadOnlyDictionary<string, string>, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_INTERFACE_DATA>, System.Func<int, Drilling.Common.Interface.ST_SHARED_DEVICE_SNAPSHOT<Drilling.Common.Interface.ST_LASER_STATUS>>, System.Func<int, Drilling.Common.Interface.ST_SHARED_DEVICE_SNAPSHOT<Drilling.Common.Interface.ST_BET_STATUS>>, System.Func<int, Drilling.Common.Interface.ST_ATTENUATOR_STATUS_SNAPSHOT>) |
| Add | LocalFunctionStatement | L272–272 | void Add(string, bool, string, string) |
| Registered | LocalFunctionStatement | L273–273 | bool Registered(Drilling.Common.Interface.EN_EQP_MODULE) |
| ReadOpticNumber | MethodDeclaration | L324–328 | bool Drilling.Common.InterLock.CInterLockManager.ReadOpticNumber(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, out double) |
| NearOpticPosition | MethodDeclaration | L330–330 | bool Drilling.Common.InterLock.CInterLockManager.NearOpticPosition(double, double) |
| None | EnumMemberDeclaration | L337–337 | Drilling.Common.InterLock.EN_INTERLOCK_TARGET.None |
| AutoRun | EnumMemberDeclaration | L338–338 | Drilling.Common.InterLock.EN_INTERLOCK_TARGET.AutoRun |
| ManualMove | EnumMemberDeclaration | L339–339 | Drilling.Common.InterLock.EN_INTERLOCK_TARGET.ManualMove |
| LaserOn | EnumMemberDeclaration | L340–340 | Drilling.Common.InterLock.EN_INTERLOCK_TARGET.LaserOn |
| Ok | EnumMemberDeclaration | L345–345 | Drilling.Common.InterLock.EN_INTERLOCK_LEVEL.Ok |
| Warn | EnumMemberDeclaration | L346–346 | Drilling.Common.InterLock.EN_INTERLOCK_LEVEL.Warn |
| Error | EnumMemberDeclaration | L347–347 | Drilling.Common.InterLock.EN_INTERLOCK_LEVEL.Error |
| Group | PropertyDeclaration | L353–353 | string Drilling.Common.InterLock.ST_INTERLOCK_ITEM.Group |
| get_Group | GetAccessorDeclaration | L353–353 | string Drilling.Common.InterLock.ST_INTERLOCK_ITEM.Group.get |
| set_Group | InitAccessorDeclaration | L353–353 | void Drilling.Common.InterLock.ST_INTERLOCK_ITEM.Group.init |
| BlocksAutoRun | PropertyDeclaration | L354–354 | bool Drilling.Common.InterLock.ST_INTERLOCK_ITEM.BlocksAutoRun |
| get_BlocksAutoRun | GetAccessorDeclaration | L354–354 | bool Drilling.Common.InterLock.ST_INTERLOCK_ITEM.BlocksAutoRun.get |
| set_BlocksAutoRun | InitAccessorDeclaration | L354–354 | void Drilling.Common.InterLock.ST_INTERLOCK_ITEM.BlocksAutoRun.init |
| HeadNo | PropertyDeclaration | L355–355 | int? Drilling.Common.InterLock.ST_INTERLOCK_ITEM.HeadNo |
| get_HeadNo | GetAccessorDeclaration | L355–355 | int? Drilling.Common.InterLock.ST_INTERLOCK_ITEM.HeadNo.get |
| set_HeadNo | InitAccessorDeclaration | L355–355 | void Drilling.Common.InterLock.ST_INTERLOCK_ITEM.HeadNo.init |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `Rules` · L15–27

[Drilling.Common/InterLock/CInterLockManager.cs:15–27](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L15-L27)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.InterLock.ST_INTERLOCK_RULE> Drilling.Common.InterLock.CInterLockManager.Rules |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.InterLock.ST_INTERLOCK_RULE> |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:367:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 16 | Rule | resolved | Drilling.Common.InterLock.ST_INTERLOCK_RULE Drilling.Common.InterLock.CInterLockManager.Rule(string, string, bool, string, string, Drilling.Common.InterLock.EN_INTERLOCK_LEVEL, Drilling.Common.InterLock.EN_INTERLOCK_TARGET) · Drilling.Common/InterLock/CInterLockManager.cs:119 |
| 17 | Rule | resolved | Drilling.Common.InterLock.ST_INTERLOCK_RULE Drilling.Common.InterLock.CInterLockManager.Rule(string, string, bool, string, string, Drilling.Common.InterLock.EN_INTERLOCK_LEVEL, Drilling.Common.InterLock.EN_INTERLOCK_TARGET) · Drilling.Common/InterLock/CInterLockManager.cs:119 |
| 18 | Rule | resolved | Drilling.Common.InterLock.ST_INTERLOCK_RULE Drilling.Common.InterLock.CInterLockManager.Rule(string, string, bool, string, string, Drilling.Common.InterLock.EN_INTERLOCK_LEVEL, Drilling.Common.InterLock.EN_INTERLOCK_TARGET) · Drilling.Common/InterLock/CInterLockManager.cs:119 |
| 19 | Rule | resolved | Drilling.Common.InterLock.ST_INTERLOCK_RULE Drilling.Common.InterLock.CInterLockManager.Rule(string, string, bool, string, string, Drilling.Common.InterLock.EN_INTERLOCK_LEVEL, Drilling.Common.InterLock.EN_INTERLOCK_TARGET) · Drilling.Common/InterLock/CInterLockManager.cs:119 |
| 20 | Rule | resolved | Drilling.Common.InterLock.ST_INTERLOCK_RULE Drilling.Common.InterLock.CInterLockManager.Rule(string, string, bool, string, string, Drilling.Common.InterLock.EN_INTERLOCK_LEVEL, Drilling.Common.InterLock.EN_INTERLOCK_TARGET) · Drilling.Common/InterLock/CInterLockManager.cs:119 |
| 21 | Rule | resolved | Drilling.Common.InterLock.ST_INTERLOCK_RULE Drilling.Common.InterLock.CInterLockManager.Rule(string, string, bool, string, string, Drilling.Common.InterLock.EN_INTERLOCK_LEVEL, Drilling.Common.InterLock.EN_INTERLOCK_TARGET) · Drilling.Common/InterLock/CInterLockManager.cs:119 |
| 22 | Rule | resolved | Drilling.Common.InterLock.ST_INTERLOCK_RULE Drilling.Common.InterLock.CInterLockManager.Rule(string, string, bool, string, string, Drilling.Common.InterLock.EN_INTERLOCK_LEVEL, Drilling.Common.InterLock.EN_INTERLOCK_TARGET) · Drilling.Common/InterLock/CInterLockManager.cs:119 |
| 23 | Rule | resolved | Drilling.Common.InterLock.ST_INTERLOCK_RULE Drilling.Common.InterLock.CInterLockManager.Rule(string, string, bool, string, string, Drilling.Common.InterLock.EN_INTERLOCK_LEVEL, Drilling.Common.InterLock.EN_INTERLOCK_TARGET) · Drilling.Common/InterLock/CInterLockManager.cs:119 |
| 24 | Rule | resolved | Drilling.Common.InterLock.ST_INTERLOCK_RULE Drilling.Common.InterLock.CInterLockManager.Rule(string, string, bool, string, string, Drilling.Common.InterLock.EN_INTERLOCK_LEVEL, Drilling.Common.InterLock.EN_INTERLOCK_TARGET) · Drilling.Common/InterLock/CInterLockManager.cs:119 |
| 25 | Rule | resolved | Drilling.Common.InterLock.ST_INTERLOCK_RULE Drilling.Common.InterLock.CInterLockManager.Rule(string, string, bool, string, string, Drilling.Common.InterLock.EN_INTERLOCK_LEVEL, Drilling.Common.InterLock.EN_INTERLOCK_TARGET) · Drilling.Common/InterLock/CInterLockManager.cs:119 |
| 26 | Rule | resolved | Drilling.Common.InterLock.ST_INTERLOCK_RULE Drilling.Common.InterLock.CInterLockManager.Rule(string, string, bool, string, string, Drilling.Common.InterLock.EN_INTERLOCK_LEVEL, Drilling.Common.InterLock.EN_INTERLOCK_TARGET) · Drilling.Common/InterLock/CInterLockManager.cs:119 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: Rules = [ Rule("Door", "DOOR_LOCK_SENSOR", true, "Closed", "Door is open", EN_INTERLOCK_LEVEL.Error, EN_INTERLOCK_TARGET.AutoRun &#124; EN_INTERLOCK_TARGET.ManualMove &#124; EN_INTERLOCK_TARGET.LaserOn), Rule("EMS", "EMS", true, "Normal", " |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rule("Door", "DOOR_LOCK_SENSOR", true, "Closed", "Door is open", EN_INTERLOCK_LEVEL.Error, EN_INTERLOCK_TARGET.AutoRun &#124; EN_INTERLOCK_TARGET.ManualMove &#124; EN_INTERLOCK_TARGET.LaserOn) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rule("EMS", "EMS", true, "Normal", "Emergency stop is active", EN_INTERLOCK_LEVEL.Error, EN_INTERLOCK_TARGET.AutoRun &#124; EN_INTERLOCK_TARGET.ManualMove &#124; EN_INTERLOCK_TARGET.LaserOn) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rule("Key Switch", "KEY_SWITCH_AUTO", true, "AUTO", "Key switch is not AUTO", EN_INTERLOCK_LEVEL.Warn, EN_INTERLOCK_TARGET.AutoRun) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rule("Laser Shutter", "LASER_SHUTTER_CLOSED", true, "SAFE", "Laser shutter is not closed", EN_INTERLOCK_LEVEL.Warn, EN_INTERLOCK_TARGET.LaserOn) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rule("Leak Sensor", "LEAK_SENSOR", true, "OK", "Leak sensor is active", EN_INTERLOCK_LEVEL.Error, EN_INTERLOCK_TARGET.AutoRun &#124; EN_INTERLOCK_TARGET.LaserOn) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rule("Smoke Temp", "SMOKE_TEMP", true, "OK", "Smoke or over temperature input is active", EN_INTERLOCK_LEVEL.Error, EN_INTERLOCK_TARGET.AutoRun &#124; EN_INTERLOCK_TARGET.LaserOn) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rule("PM Lock", "PM_LOCK", true, "READY", "PM lock is active", EN_INTERLOCK_LEVEL.Error, EN_INTERLOCK_TARGET.AutoRun &#124; EN_INTERLOCK_TARGET.ManualMove &#124; EN_INTERLOCK_TARGET.LaserOn) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rule("Scanner Ready", "SCANNER_READY", true, "READY", "Scanner ready signal is off", EN_INTERLOCK_LEVEL.Warn, EN_INTERLOCK_TARGET.AutoRun) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rule("Vision Ready", "VISION_READY", true, "READY", "Vision ready signal is off", EN_INTERLOCK_LEVEL.Warn, EN_INTERLOCK_TARGET.AutoRun) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rule("Panel In Position", "PANEL_IN_POSITION", true, "OK", "Panel is not in position", EN_INTERLOCK_LEVEL.Warn, EN_INTERLOCK_TARGET.AutoRun) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rule("Vacuum Check", "VACUUM_CHECK", true, "OK", "Vacuum check is off", EN_INTERLOCK_LEVEL.Warn, EN_INTERLOCK_TARGET.AutoRun) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Evaluate` · L28–29

[Drilling.Common/InterLock/CInterLockManager.cs:28–29](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L28-L29)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.InterLock.ST_INTERLOCK_SUMMARY Drilling.Common.InterLock.CInterLockManager.Evaluate(Drilling.Common.Managers.ST_DEVICE_STATUS) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.Common.InterLock.ST_INTERLOCK_SUMMARY |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:367:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| status | Drilling.Common.Managers.ST_DEVICE_STATUS | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Alarm/CAlarmManager.cs:460–460](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Alarm/CAlarmManager.cs#L460-L460) | interLocks.Evaluate | False |
| [Drilling.Common/Station/CStationProcess.cs:1374–1374](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Station/CStationProcess.cs#L1374-L1374) | _interLockManager.Evaluate | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:5471–5471](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L5471-L5471) | _interLockManager.Evaluate | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 29 | Evaluate | resolved | Drilling.Common.InterLock.ST_INTERLOCK_SUMMARY Drilling.Common.InterLock.CInterLockManager.Evaluate(Drilling.Common.Managers.ST_DEVICE_STATUS, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.InterLock.ST_AXIS_POSITION_LIMIT>?) · Drilling.Common/InterLock/CInterLockManager.cs:31 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Evaluate(status, null) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Evaluate` · L31–85

[Drilling.Common/InterLock/CInterLockManager.cs:31–85](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L31-L85)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.InterLock.ST_INTERLOCK_SUMMARY Drilling.Common.InterLock.CInterLockManager.Evaluate(Drilling.Common.Managers.ST_DEVICE_STATUS, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.InterLock.ST_AXIS_POSITION_LIMIT>?) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.Common.InterLock.ST_INTERLOCK_SUMMARY |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:367:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| status | Drilling.Common.Managers.ST_DEVICE_STATUS | None | False /  |
| axisPositionLimits | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.InterLock.ST_AXIS_POSITION_LIMIT>? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Alarm/CAlarmManager.cs:463–463](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Alarm/CAlarmManager.cs#L463-L463) | interLocks.Evaluate | False |
| [Drilling.Common/InterLock/CInterLockManager.cs:29–29](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L29-L29) | Evaluate | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 38 | Rules.Select(EvaluateInterlockRule).ToArray | resolved | Drilling.Common.InterLock.CInterLockManager.ST_INTERLOCK_CHECK[] System.Collections.Generic.IEnumerable<Drilling.Common.InterLock.CInterLockManager.ST_INTERLOCK_CHECK>.ToArray<Drilling.Common.InterLock.CInterLockManager.ST_INTERLOCK_CHECK>() |
| 38 | Rules.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.InterLock.CInterLockManager.ST_INTERLOCK_CHECK> System.Collections.Generic.IEnumerable<Drilling.Common.InterLock.ST_INTERLOCK_RULE>.Select<Drilling.Common.InterLock.ST_INTERLOCK_RULE, Drilling.Common.InterLock.CInterLockManager.ST_INTERLOCK_CHECK>(System.Func<Drilling.Common.InterLock.ST_INTERLOCK_RULE, Drilling.Common.InterLock.CInterLockManager.ST_INTERLOCK_CHECK>) |
| 47 | checks.Select(SelectInterlockItem).ToList | resolved | System.Collections.Generic.List<Drilling.Common.InterLock.ST_INTERLOCK_ITEM> System.Collections.Generic.IEnumerable<Drilling.Common.InterLock.ST_INTERLOCK_ITEM>.ToList<Drilling.Common.InterLock.ST_INTERLOCK_ITEM>() |
| 47 | checks.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.InterLock.ST_INTERLOCK_ITEM> System.Collections.Generic.IEnumerable<Drilling.Common.InterLock.CInterLockManager.ST_INTERLOCK_CHECK>.Select<Drilling.Common.InterLock.CInterLockManager.ST_INTERLOCK_CHECK, Drilling.Common.InterLock.ST_INTERLOCK_ITEM>(System.Func<Drilling.Common.InterLock.CInterLockManager.ST_INTERLOCK_CHECK, Drilling.Common.InterLock.ST_INTERLOCK_ITEM>) |
| 53 | status.Motors.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS>.Any<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS>(System.Func<Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS, bool>) |
| 56 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 57 | items.Add | resolved | void System.Collections.Generic.List<Drilling.Common.InterLock.ST_INTERLOCK_ITEM>.Add(Drilling.Common.InterLock.ST_INTERLOCK_ITEM) |
| 57 | new ST_INTERLOCK_ITEM | resolved | Drilling.Common.InterLock.ST_INTERLOCK_ITEM.ST_INTERLOCK_ITEM(string, Drilling.Common.InterLock.EN_INTERLOCK_LEVEL, string, string) · Drilling.Common/InterLock/CInterLockManager.cs:351 |
| 61 | TryGetAxisPositionLimit | resolved | bool Drilling.Common.InterLock.CInterLockManager.TryGetAxisPositionLimit(System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.InterLock.ST_AXIS_POSITION_LIMIT>, Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS, out Drilling.Common.InterLock.ST_AXIS_POSITION_LIMIT) · Drilling.Common/InterLock/CInterLockManager.cs:180 |
| 65 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 66 | items.Add | resolved | void System.Collections.Generic.List<Drilling.Common.InterLock.ST_INTERLOCK_ITEM>.Add(Drilling.Common.InterLock.ST_INTERLOCK_ITEM) |
| 66 | new ST_INTERLOCK_ITEM | resolved | Drilling.Common.InterLock.ST_INTERLOCK_ITEM.ST_INTERLOCK_ITEM(string, Drilling.Common.InterLock.EN_INTERLOCK_LEVEL, string, string) · Drilling.Common/InterLock/CInterLockManager.cs:351 |
| 68 | FormattableString.Invariant | resolved | string System.FormattableString.Invariant(System.FormattableString) |
| 69 | ScannerHeadNo | resolved | int? Drilling.Common.InterLock.CInterLockManager.ScannerHeadNo(string) · Drilling.Common/InterLock/CInterLockManager.cs:171 |
| 74 | items.Add | resolved | void System.Collections.Generic.List<Drilling.Common.InterLock.ST_INTERLOCK_ITEM>.Add(Drilling.Common.InterLock.ST_INTERLOCK_ITEM) |
| 74 | new ST_INTERLOCK_ITEM | resolved | Drilling.Common.InterLock.ST_INTERLOCK_ITEM.ST_INTERLOCK_ITEM(string, Drilling.Common.InterLock.EN_INTERLOCK_LEVEL, string, string) · Drilling.Common/InterLock/CInterLockManager.cs:351 |
| 80 | items.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.InterLock.ST_INTERLOCK_ITEM>.Any<Drilling.Common.InterLock.ST_INTERLOCK_ITEM>(System.Func<Drilling.Common.InterLock.ST_INTERLOCK_ITEM, bool>) |
| 81 | IsTargetOk | resolved | bool Drilling.Common.InterLock.CInterLockManager.IsTargetOk(System.Collections.Generic.IEnumerable<Drilling.Common.InterLock.CInterLockManager.ST_INTERLOCK_CHECK>, Drilling.Common.InterLock.EN_INTERLOCK_TARGET) · Drilling.Common/InterLock/CInterLockManager.cs:104 |
| 82 | IsTargetOk | resolved | bool Drilling.Common.InterLock.CInterLockManager.IsTargetOk(System.Collections.Generic.IEnumerable<Drilling.Common.InterLock.CInterLockManager.ST_INTERLOCK_CHECK>, Drilling.Common.InterLock.EN_INTERLOCK_TARGET) · Drilling.Common/InterLock/CInterLockManager.cs:104 |
| 83 | IsTargetOk | resolved | bool Drilling.Common.InterLock.CInterLockManager.IsTargetOk(System.Collections.Generic.IEnumerable<Drilling.Common.InterLock.CInterLockManager.ST_INTERLOCK_CHECK>, Drilling.Common.InterLock.EN_INTERLOCK_TARGET) · Drilling.Common/InterLock/CInterLockManager.cs:104 |
| 84 | new ST_INTERLOCK_SUMMARY | resolved | Drilling.Common.InterLock.ST_INTERLOCK_SUMMARY.ST_INTERLOCK_SUMMARY(bool, bool, bool, bool, System.Collections.Generic.IReadOnlyList<Drilling.Common.InterLock.ST_INTERLOCK_ITEM>) · Drilling.Common/InterLock/CInterLockManager.cs:359 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rules.Select(EvaluateInterlockRule).ToArray() |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rules.Select(EvaluateInterlockRule) |
| 38 | conditional-expression | 조건에 따라 결과식을 선택합니다: status.Io.Count == 0 ? [] : Rules.Select(EvaluateInterlockRule).ToArray() |
| 38 | local-declaration | 지역 변수를 선언합니다: ST_INTERLOCK_CHECK[] checks = status.Io.Count == 0 ? [] : Rules.Select(EvaluateInterlockRule).ToArray(); |
| 38 | variable-initializer | 변수의 초기값을 지정합니다: checks = status.Io.Count == 0 ? [] : Rules.Select(EvaluateInterlockRule).ToArray() |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: checks.Select(SelectInterlockItem).ToList() |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: checks.Select(SelectInterlockItem) |
| 47 | local-declaration | 지역 변수를 선언합니다: var items = checks.Select(SelectInterlockItem).ToList(); |
| 47 | variable-initializer | 변수의 초기값을 지정합니다: items = checks.Select(SelectInterlockItem).ToList() |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: status.Motors.Any(IsAlarmOn) |
| 53 | local-declaration | 지역 변수를 선언합니다: var motionOk = !status.Motors.Any(IsAlarmOn); |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: motionOk = !status.Motors.Any(IsAlarmOn) |
| 54 | foreach | 컬렉션 요소를 순회합니다: foreach (var axis in status.Motors) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(axis.Name) |
| 56 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(axis.Name) ? axis.AxisId : axis.Name |
| 56 | local-declaration | 지역 변수를 선언합니다: var axisName = string.IsNullOrWhiteSpace(axis.Name) ? axis.AxisId : axis.Name; |
| 56 | variable-initializer | 변수의 초기값을 지정합니다: axisName = string.IsNullOrWhiteSpace(axis.Name) ? axis.AxisId : axis.Name |
| 57 | conditional-expression | 조건에 따라 결과식을 선택합니다: axis.AlarmOn ? EN_INTERLOCK_LEVEL.Error : EN_INTERLOCK_LEVEL.Ok |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: items.Add(new ST_INTERLOCK_ITEM(axisName, axis.AlarmOn ? EN_INTERLOCK_LEVEL.Error : EN_INTERLOCK_LEVEL.Ok, axis.IsOffline ? "OFFLINE" : axis.AlarmOn ? "ALARM" : "READY", axis.IsOffline ? $"{axis.AxisId}: OFFLINE" : $"{ax… |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_INTERLOCK_ITEM(axisName, axis.AlarmOn ? EN_INTERLOCK_LEVEL.Error : EN_INTERLOCK_LEVEL.Ok, axis.IsOffline ? "OFFLINE" : axis.AlarmOn ? "ALARM" : "READY", axis.IsOffline ? $"{axis.AxisId}: OFFLINE" : $"{axis.AxisId}… |
| 58 | conditional-expression | 조건에 따라 결과식을 선택합니다: axis.IsOffline ? "OFFLINE" : axis.AlarmOn ? "ALARM" : "READY" |
| 58 | conditional-expression | 조건에 따라 결과식을 선택합니다: axis.AlarmOn ? "ALARM" : "READY" |
| 59 | assignment | 값을 대상에 대입합니다: Group = "MOTION" |
| 59 | assignment | 값을 대상에 대입합니다: BlocksAutoRun = axis.AlarmOn |
| 59 | conditional-expression | 조건에 따라 결과식을 선택합니다: axis.IsOffline ? $"{axis.AxisId}: OFFLINE" : $"{axis.AxisId}: Alarm {(axis.AlarmOn ? "ON" : "OFF")}" |
| 59 | conditional-expression | 조건에 따라 결과식을 선택합니다: axis.AlarmOn ? "ON" : "OFF" |
| 60 | if | 조건에 따라 분기합니다: if (!axis.IsOffline && axisPositionLimits is { Count: > 0 } && TryGetAxisPositionLimit(axisPositionLimits, axis, out var limit)) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetAxisPositionLimit(axisPositionLimits, axis, out var limit) |
| 63 | local-declaration | 지역 변수를 선언합니다: var lower = limit.SetPosition + limit.Min; |
| 63 | variable-initializer | 변수의 초기값을 지정합니다: lower = limit.SetPosition + limit.Min |
| 64 | local-declaration | 지역 변수를 선언합니다: var upper = limit.SetPosition + limit.Max; |
| 64 | variable-initializer | 변수의 초기값을 지정합니다: upper = limit.SetPosition + limit.Max |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(axis.CurrentPosition) |
| 65 | local-declaration | 지역 변수를 선언합니다: var inRange = double.IsFinite(axis.CurrentPosition) && axis.CurrentPosition >= lower && axis.CurrentPosition <= upper; |
| 65 | variable-initializer | 변수의 초기값을 지정합니다: inRange = double.IsFinite(axis.CurrentPosition) && axis.CurrentPosition >= lower && axis.CurrentPosition <= upper |
| 66 | conditional-expression | 조건에 따라 결과식을 선택합니다: inRange ? EN_INTERLOCK_LEVEL.Ok : EN_INTERLOCK_LEVEL.Warn |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: items.Add(new ST_INTERLOCK_ITEM(AxisPositionRangeSignal, inRange ? EN_INTERLOCK_LEVEL.Ok : EN_INTERLOCK_LEVEL.Warn, inRange ? "IN RANGE" : "POS NG", FormattableString.Invariant($"{axisName} 현재 {axis.CurrentPosition:0.###… |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_INTERLOCK_ITEM(AxisPositionRangeSignal, inRange ? EN_INTERLOCK_LEVEL.Ok : EN_INTERLOCK_LEVEL.Warn, inRange ? "IN RANGE" : "POS NG", FormattableString.Invariant($"{axisName} 현재 {axis.CurrentPosition:0.######} mm / … |
| 67 | conditional-expression | 조건에 따라 결과식을 선택합니다: inRange ? "IN RANGE" : "POS NG" |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormattableString.Invariant($"{axisName} 현재 {axis.CurrentPosition:0.######} mm / 기준 {limit.SetPosition:0.######} mm / 허용 {lower:0.######} ~ {upper:0.######} mm") |
| 69 | assignment | 값을 대상에 대입합니다: Group = "MOTION" |
| 69 | assignment | 값을 대상에 대입합니다: HeadNo = ScannerHeadNo(axisName) |
| 69 | assignment | 값을 대상에 대입합니다: BlocksAutoRun = false |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ScannerHeadNo(axisName) |
| 73 | local-declaration | 지역 변수를 선언합니다: var betOk = !status.Bet.AlarmOn; |
| 73 | variable-initializer | 변수의 초기값을 지정합니다: betOk = !status.Bet.AlarmOn |
| 74 | assignment | 값을 대상에 대입합니다: BlocksAutoRun = !betOk |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: items.Add(new ST_INTERLOCK_ITEM("BET", betOk ? EN_INTERLOCK_LEVEL.Ok : EN_INTERLOCK_LEVEL.Warn, betOk ? "READY" : "ALARM", betOk ? "Beam expander normal" : "Beam expander alarm is active") { BlocksAutoRun = !betOk }) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_INTERLOCK_ITEM("BET", betOk ? EN_INTERLOCK_LEVEL.Ok : EN_INTERLOCK_LEVEL.Warn, betOk ? "READY" : "ALARM", betOk ? "Beam expander normal" : "Beam expander alarm is active") { BlocksAutoRun = !betOk } |
| 74 | conditional-expression | 조건에 따라 결과식을 선택합니다: betOk ? EN_INTERLOCK_LEVEL.Ok : EN_INTERLOCK_LEVEL.Warn |
| 74 | conditional-expression | 조건에 따라 결과식을 선택합니다: betOk ? "READY" : "ALARM" |
| 74 | conditional-expression | 조건에 따라 결과식을 선택합니다: betOk ? "Beam expander normal" : "Beam expander alarm is active" |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: items.Any(MatchesItem) |
| 80 | local-declaration | 지역 변수를 선언합니다: var hasError = items.Any(MatchesItem); |
| 80 | variable-initializer | 변수의 초기값을 지정합니다: hasError = items.Any(MatchesItem) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsTargetOk(checks, EN_INTERLOCK_TARGET.AutoRun) |
| 81 | local-declaration | 지역 변수를 선언합니다: var canAutoRun = IsTargetOk(checks, EN_INTERLOCK_TARGET.AutoRun) && motionOk && betOk; |
| 81 | variable-initializer | 변수의 초기값을 지정합니다: canAutoRun = IsTargetOk(checks, EN_INTERLOCK_TARGET.AutoRun) && motionOk && betOk |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsTargetOk(checks, EN_INTERLOCK_TARGET.ManualMove) |
| 82 | local-declaration | 지역 변수를 선언합니다: var canManualMove = IsTargetOk(checks, EN_INTERLOCK_TARGET.ManualMove) && motionOk; |
| 82 | variable-initializer | 변수의 초기값을 지정합니다: canManualMove = IsTargetOk(checks, EN_INTERLOCK_TARGET.ManualMove) && motionOk |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsTargetOk(checks, EN_INTERLOCK_TARGET.LaserOn) |
| 83 | local-declaration | 지역 변수를 선언합니다: var canLaserOn = IsTargetOk(checks, EN_INTERLOCK_TARGET.LaserOn); |
| 83 | variable-initializer | 변수의 초기값을 지정합니다: canLaserOn = IsTargetOk(checks, EN_INTERLOCK_TARGET.LaserOn) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_INTERLOCK_SUMMARY(canAutoRun, canManualMove, canLaserOn, hasError, items) |
| 84 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_INTERLOCK_SUMMARY(canAutoRun, canManualMove, canLaserOn, hasError, items); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Evaluate"]
 N0["L54 foreach"]
 M -->|포함| N0
 N1["L60 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `EvaluateInterlockRule` · L33–36

[Drilling.Common/InterLock/CInterLockManager.cs:33–36](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L33-L36)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.InterLock.CInterLockManager.ST_INTERLOCK_CHECK EvaluateInterlockRule(Drilling.Common.InterLock.ST_INTERLOCK_RULE) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | Drilling.Common.InterLock.CInterLockManager.ST_INTERLOCK_CHECK |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:367:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| rule | Drilling.Common.InterLock.ST_INTERLOCK_RULE | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 35 | EvaluateRule | resolved | Drilling.Common.InterLock.CInterLockManager.ST_INTERLOCK_CHECK Drilling.Common.InterLock.CInterLockManager.EvaluateRule(Drilling.Common.InterLock.ST_INTERLOCK_RULE, Drilling.Common.Managers.ST_DEVICE_STATUS) · Drilling.Common/InterLock/CInterLockManager.cs:87 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EvaluateRule(rule, status) |
| 35 | return | 호출자에게 값 또는 제어를 반환합니다: return EvaluateRule(rule, status); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectInterlockItem` · L39–45

[Drilling.Common/InterLock/CInterLockManager.cs:39–45](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L39-L45)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.InterLock.ST_INTERLOCK_ITEM SelectInterlockItem(Drilling.Common.InterLock.CInterLockManager.ST_INTERLOCK_CHECK) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | Drilling.Common.InterLock.ST_INTERLOCK_ITEM |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:367:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| check | Drilling.Common.InterLock.CInterLockManager.ST_INTERLOCK_CHECK | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 43 | check.Rule.Targets.HasFlag | resolved | bool System.Enum.HasFlag(System.Enum) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 41 | return | 호출자에게 값 또는 제어를 반환합니다: return check.Item with { BlocksAutoRun = !check.IsOk && check.Rule.Targets.HasFlag(EN_INTERLOCK_TARGET.AutoRun) }; |
| 43 | assignment | 값을 대상에 대입합니다: BlocksAutoRun = !check.IsOk && check.Rule.Targets.HasFlag(EN_INTERLOCK_TARGET.AutoRun) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: check.Rule.Targets.HasFlag(EN_INTERLOCK_TARGET.AutoRun) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `IsAlarmOn` · L48–51

[Drilling.Common/InterLock/CInterLockManager.cs:48–51](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L48-L51)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool IsAlarmOn(Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:367:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 50 | return | 호출자에게 값 또는 제어를 반환합니다: return axis.AlarmOn; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `MatchesItem` · L75–78

[Drilling.Common/InterLock/CInterLockManager.cs:75–78](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L75-L78)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool MatchesItem(Drilling.Common.InterLock.ST_INTERLOCK_ITEM) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:367:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| item | Drilling.Common.InterLock.ST_INTERLOCK_ITEM | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 77 | return | 호출자에게 값 또는 제어를 반환합니다: return item.Level == EN_INTERLOCK_LEVEL.Error; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EvaluateRule` · L87–102

[Drilling.Common/InterLock/CInterLockManager.cs:87–102](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L87-L102)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.InterLock.CInterLockManager.ST_INTERLOCK_CHECK Drilling.Common.InterLock.CInterLockManager.EvaluateRule(Drilling.Common.InterLock.ST_INTERLOCK_RULE, Drilling.Common.Managers.ST_DEVICE_STATUS) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.Common.InterLock.CInterLockManager.ST_INTERLOCK_CHECK |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:367:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| rule | Drilling.Common.InterLock.ST_INTERLOCK_RULE | None | False /  |
| status | Drilling.Common.Managers.ST_DEVICE_STATUS | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/InterLock/CInterLockManager.cs:35–35](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L35-L35) | EvaluateRule | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 94 | status.Io.FirstOrDefault | resolved | Drilling.Common.Motion.ST_IO_STATUS? System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_IO_STATUS>.FirstOrDefault<Drilling.Common.Motion.ST_IO_STATUS>(System.Func<Drilling.Common.Motion.ST_IO_STATUS, bool>) |
| 97 | new ST_INTERLOCK_CHECK | resolved | Drilling.Common.InterLock.CInterLockManager.ST_INTERLOCK_CHECK.ST_INTERLOCK_CHECK(Drilling.Common.InterLock.ST_INTERLOCK_RULE, bool, Drilling.Common.InterLock.ST_INTERLOCK_ITEM) · Drilling.Common/InterLock/CInterLockManager.cs:124 |
| 97 | new ST_INTERLOCK_ITEM | resolved | Drilling.Common.InterLock.ST_INTERLOCK_ITEM.ST_INTERLOCK_ITEM(string, Drilling.Common.InterLock.EN_INTERLOCK_LEVEL, string, string) · Drilling.Common/InterLock/CInterLockManager.cs:351 |
| 101 | new ST_INTERLOCK_CHECK | resolved | Drilling.Common.InterLock.CInterLockManager.ST_INTERLOCK_CHECK.ST_INTERLOCK_CHECK(Drilling.Common.InterLock.ST_INTERLOCK_RULE, bool, Drilling.Common.InterLock.ST_INTERLOCK_ITEM) · Drilling.Common/InterLock/CInterLockManager.cs:124 |
| 101 | new ST_INTERLOCK_ITEM | resolved | Drilling.Common.InterLock.ST_INTERLOCK_ITEM.ST_INTERLOCK_ITEM(string, Drilling.Common.InterLock.EN_INTERLOCK_LEVEL, string, string) · Drilling.Common/InterLock/CInterLockManager.cs:351 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: status.Io.FirstOrDefault(MatchesItem) |
| 94 | local-declaration | 지역 변수를 선언합니다: var io = status.Io.FirstOrDefault(MatchesItem); |
| 94 | variable-initializer | 변수의 초기값을 지정합니다: io = status.Io.FirstOrDefault(MatchesItem) |
| 95 | if | 조건에 따라 분기합니다: if (io is null) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_INTERLOCK_CHECK(rule, false, new ST_INTERLOCK_ITEM(rule.Signal, EN_INTERLOCK_LEVEL.Warn, "UNKNOWN", $"{rule.IoId} is not registered")) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_INTERLOCK_ITEM(rule.Signal, EN_INTERLOCK_LEVEL.Warn, "UNKNOWN", $"{rule.IoId} is not registered") |
| 97 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_INTERLOCK_CHECK(rule, false, new ST_INTERLOCK_ITEM(rule.Signal, EN_INTERLOCK_LEVEL.Warn, "UNKNOWN", $"{rule.IoId} is not registered")); |
| 100 | local-declaration | 지역 변수를 선언합니다: var isOk = io.IsOn == rule.ExpectedOn; |
| 100 | variable-initializer | 변수의 초기값을 지정합니다: isOk = io.IsOn == rule.ExpectedOn |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_INTERLOCK_CHECK(rule, isOk, new ST_INTERLOCK_ITEM(rule.Signal, isOk ? EN_INTERLOCK_LEVEL.Ok : rule.NgLevel, isOk ? rule.OkState : (io.IsOn ? "ON" : "OFF"), isOk ? io.Name : rule.NgDetail)) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_INTERLOCK_ITEM(rule.Signal, isOk ? EN_INTERLOCK_LEVEL.Ok : rule.NgLevel, isOk ? rule.OkState : (io.IsOn ? "ON" : "OFF"), isOk ? io.Name : rule.NgDetail) |
| 101 | conditional-expression | 조건에 따라 결과식을 선택합니다: isOk ? EN_INTERLOCK_LEVEL.Ok : rule.NgLevel |
| 101 | conditional-expression | 조건에 따라 결과식을 선택합니다: isOk ? rule.OkState : (io.IsOn ? "ON" : "OFF") |
| 101 | conditional-expression | 조건에 따라 결과식을 선택합니다: io.IsOn ? "ON" : "OFF" |
| 101 | conditional-expression | 조건에 따라 결과식을 선택합니다: isOk ? io.Name : rule.NgDetail |
| 101 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_INTERLOCK_CHECK(rule, isOk, new ST_INTERLOCK_ITEM(rule.Signal, isOk ? EN_INTERLOCK_LEVEL.Ok : rule.NgLevel, isOk ? rule.OkState : (io.IsOn ? "ON" : "OFF"), isOk ? io.Name : rule.NgDetail)); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["EvaluateRule"]
 N0["L95 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `MatchesItem` · L89–92

[Drilling.Common/InterLock/CInterLockManager.cs:89–92](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L89-L92)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool MatchesItem(Drilling.Common.Motion.ST_IO_STATUS) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:367:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| channel | Drilling.Common.Motion.ST_IO_STATUS | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 91 | channel.Id.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 91 | channel.Address.Equals | resolved | bool string.Equals(string?, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: channel.Id.Equals(rule.IoId, StringComparison.OrdinalIgnoreCase) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: channel.Address.Equals(rule.IoId, StringComparison.OrdinalIgnoreCase) |
| 91 | return | 호출자에게 값 또는 제어를 반환합니다: return channel.Id.Equals(rule.IoId, StringComparison.OrdinalIgnoreCase) &#124;&#124; channel.Address.Equals(rule.IoId, StringComparison.OrdinalIgnoreCase); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsTargetOk` · L104–117

[Drilling.Common/InterLock/CInterLockManager.cs:104–117](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L104-L117)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.InterLock.CInterLockManager.IsTargetOk(System.Collections.Generic.IEnumerable<Drilling.Common.InterLock.CInterLockManager.ST_INTERLOCK_CHECK>, Drilling.Common.InterLock.EN_INTERLOCK_TARGET) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:367:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| checks | System.Collections.Generic.IEnumerable<Drilling.Common.InterLock.CInterLockManager.ST_INTERLOCK_CHECK> | None | False /  |
| target | Drilling.Common.InterLock.EN_INTERLOCK_TARGET | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/InterLock/CInterLockManager.cs:81–81](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L81-L81) | IsTargetOk | False |
| [Drilling.Common/InterLock/CInterLockManager.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L82-L82) | IsTargetOk | False |
| [Drilling.Common/InterLock/CInterLockManager.cs:83–83](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L83-L83) | IsTargetOk | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 116 | checks.Where(ShouldIncludeItem).All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.InterLock.CInterLockManager.ST_INTERLOCK_CHECK>.All<Drilling.Common.InterLock.CInterLockManager.ST_INTERLOCK_CHECK>(System.Func<Drilling.Common.InterLock.CInterLockManager.ST_INTERLOCK_CHECK, bool>) |
| 116 | checks.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.InterLock.CInterLockManager.ST_INTERLOCK_CHECK> System.Collections.Generic.IEnumerable<Drilling.Common.InterLock.CInterLockManager.ST_INTERLOCK_CHECK>.Where<Drilling.Common.InterLock.CInterLockManager.ST_INTERLOCK_CHECK>(System.Func<Drilling.Common.InterLock.CInterLockManager.ST_INTERLOCK_CHECK, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: checks.Where(ShouldIncludeItem).All(IsIsOk) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: checks.Where(ShouldIncludeItem) |
| 116 | return | 호출자에게 값 또는 제어를 반환합니다: return checks.Where(ShouldIncludeItem).All(IsIsOk); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ShouldIncludeItem` · L106–109

[Drilling.Common/InterLock/CInterLockManager.cs:106–109](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L106-L109)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool ShouldIncludeItem(Drilling.Common.InterLock.CInterLockManager.ST_INTERLOCK_CHECK) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:367:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| check | Drilling.Common.InterLock.CInterLockManager.ST_INTERLOCK_CHECK | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 108 | check.Rule.Targets.HasFlag | resolved | bool System.Enum.HasFlag(System.Enum) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: check.Rule.Targets.HasFlag(target) |
| 108 | return | 호출자에게 값 또는 제어를 반환합니다: return check.Rule.Targets.HasFlag(target); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `IsIsOk` · L111–114

[Drilling.Common/InterLock/CInterLockManager.cs:111–114](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L111-L114)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool IsIsOk(Drilling.Common.InterLock.CInterLockManager.ST_INTERLOCK_CHECK) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:367:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| check | Drilling.Common.InterLock.CInterLockManager.ST_INTERLOCK_CHECK | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 113 | return | 호출자에게 값 또는 제어를 반환합니다: return check.IsOk; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Rule` · L119–122

[Drilling.Common/InterLock/CInterLockManager.cs:119–122](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L119-L122)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.InterLock.ST_INTERLOCK_RULE Drilling.Common.InterLock.CInterLockManager.Rule(string, string, bool, string, string, Drilling.Common.InterLock.EN_INTERLOCK_LEVEL, Drilling.Common.InterLock.EN_INTERLOCK_TARGET) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.Common.InterLock.ST_INTERLOCK_RULE |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:367:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| signal | string | None | False /  |
| ioId | string | None | False /  |
| expectedOn | bool | None | False /  |
| okState | string | None | False /  |
| ngDetail | string | None | False /  |
| ngLevel | Drilling.Common.InterLock.EN_INTERLOCK_LEVEL | None | False /  |
| targets | Drilling.Common.InterLock.EN_INTERLOCK_TARGET | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/InterLock/CInterLockManager.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L16-L16) | Rule | False |
| [Drilling.Common/InterLock/CInterLockManager.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L17-L17) | Rule | False |
| [Drilling.Common/InterLock/CInterLockManager.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L18-L18) | Rule | False |
| [Drilling.Common/InterLock/CInterLockManager.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L19-L19) | Rule | False |
| [Drilling.Common/InterLock/CInterLockManager.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L20-L20) | Rule | False |
| [Drilling.Common/InterLock/CInterLockManager.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L21-L21) | Rule | False |
| [Drilling.Common/InterLock/CInterLockManager.cs:22–22](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L22-L22) | Rule | False |
| [Drilling.Common/InterLock/CInterLockManager.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L23-L23) | Rule | False |
| [Drilling.Common/InterLock/CInterLockManager.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L24-L24) | Rule | False |
| [Drilling.Common/InterLock/CInterLockManager.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L25-L25) | Rule | False |
| [Drilling.Common/InterLock/CInterLockManager.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L26-L26) | Rule | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 121 | new ST_INTERLOCK_RULE | resolved | Drilling.Common.InterLock.ST_INTERLOCK_RULE.ST_INTERLOCK_RULE(string, string, bool, string, string, Drilling.Common.InterLock.EN_INTERLOCK_LEVEL, Drilling.Common.InterLock.EN_INTERLOCK_TARGET) · Drilling.Common/InterLock/CInterLockManager.cs:358 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_INTERLOCK_RULE(signal, ioId, expectedOn, okState, ngDetail, ngLevel, targets) |
| 121 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_INTERLOCK_RULE(signal, ioId, expectedOn, okState, ngDetail, ngLevel, targets); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `AxisPositionRangeSignal` · L126–126

[Drilling.Common/InterLock/CInterLockManager.cs:126–126](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L126-L126)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.InterLock.CInterLockManager.AxisPositionRangeSignal |
| 접근/수식자 | Public / public, const |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:367:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 126 | variable-initializer | 변수의 초기값을 지정합니다: AxisPositionRangeSignal = "Axis Range" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `AxisPositionLimitMinKey` · L127–127

[Drilling.Common/InterLock/CInterLockManager.cs:127–127](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L127-L127)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.InterLock.CInterLockManager.AxisPositionLimitMinKey |
| 접근/수식자 | Public / public, const |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:367:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 127 | variable-initializer | 변수의 초기값을 지정합니다: AxisPositionLimitMinKey = "AXIS_POS_MIN" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `AxisPositionLimitMaxKey` · L128–128

[Drilling.Common/InterLock/CInterLockManager.cs:128–128](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L128-L128)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.InterLock.CInterLockManager.AxisPositionLimitMaxKey |
| 접근/수식자 | Public / public, const |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:367:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 128 | variable-initializer | 변수의 초기값을 지정합니다: AxisPositionLimitMaxKey = "AXIS_POS_MAX" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `AxisPositionLimitSetPosSuffix` · L129–129

[Drilling.Common/InterLock/CInterLockManager.cs:129–129](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L129-L129)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.InterLock.CInterLockManager.AxisPositionLimitSetPosSuffix |
| 접근/수식자 | Public / public, const |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:367:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 129 | variable-initializer | 변수의 초기값을 지정합니다: AxisPositionLimitSetPosSuffix = "_SET_POS" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NormalizeAxisLimitKey` · L131–137

[Drilling.Common/InterLock/CInterLockManager.cs:131–137](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L131-L137)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.InterLock.CInterLockManager.NormalizeAxisLimitKey(string) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:367:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| name | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/InterLock/CInterLockManager.cs:145–145](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L145-L145) | NormalizeAxisLimitKey | False |
| [Drilling.Common/InterLock/CInterLockManager.cs:173–173](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L173-L173) | NormalizeAxisLimitKey | False |
| [Drilling.Common/InterLock/CInterLockManager.cs:183–183](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L183-L183) | NormalizeAxisLimitKey | False |
| [Drilling.Common/InterLock/CInterLockManager.cs:184–184](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L184-L184) | NormalizeAxisLimitKey | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 133 | (name ?? "").Trim().ToUpperInvariant().ToCharArray | resolved | char[] string.ToCharArray() |
| 133 | (name ?? "").Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 133 | (name ?? "").Trim | resolved | string string.Trim() |
| 135 | char.IsLetterOrDigit | resolved | bool char.IsLetterOrDigit(char) |
| 136 | new string | resolved | string.String(char[]?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (name ?? "").Trim().ToUpperInvariant().ToCharArray() |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (name ?? "").Trim().ToUpperInvariant() |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (name ?? "").Trim() |
| 133 | local-declaration | 지역 변수를 선언합니다: var key = (name ?? "").Trim().ToUpperInvariant().ToCharArray(); |
| 133 | variable-initializer | 변수의 초기값을 지정합니다: key = (name ?? "").Trim().ToUpperInvariant().ToCharArray() |
| 134 | variable-initializer | 변수의 초기값을 지정합니다: index = 0 |
| 134 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 0; index < key.Length; index++) |
| 135 | assignment | 값을 대상에 대입합니다: key[index] = '_' |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: char.IsLetterOrDigit(key[index]) |
| 135 | if | 조건에 따라 분기합니다: if (!char.IsLetterOrDigit(key[index])) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new string(key) |
| 136 | return | 호출자에게 값 또는 제어를 반환합니다: return new string(key); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["NormalizeAxisLimitKey"]
 N0["L134 for"]
 M -->|포함| N0
 N1["L135 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadAxisPositionLimits` · L139–161

[Drilling.Common/InterLock/CInterLockManager.cs:139–161](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L139-L161)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.InterLock.ST_AXIS_POSITION_LIMIT> Drilling.Common.InterLock.CInterLockManager.ReadAxisPositionLimits(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.InterLock.ST_AXIS_POSITION_LIMIT> |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:367:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Alarm/CAlarmManager.cs:455–455](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Alarm/CAlarmManager.cs#L455-L455) | CInterLockManager.ReadAxisPositionLimits | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 141 | new Dictionary<string, double> | resolved | System.Collections.Generic.Dictionary<string, double>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 145 | NormalizeAxisLimitKey | resolved | string Drilling.Common.InterLock.CInterLockManager.NormalizeAxisLimitKey(string) · Drilling.Common/InterLock/CInterLockManager.cs:131 |
| 145 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 147 | key.EndsWith | resolved | bool string.EndsWith(string, System.StringComparison) |
| 148 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 148 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 152 | new Dictionary<string, ST_AXIS_POSITION_LIMIT> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.InterLock.ST_AXIS_POSITION_LIMIT>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 153 | settings.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, double>.TryGetValue(string, out double) |
| 153 | settings.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, double>.TryGetValue(string, out double) |
| 157 | key.EndsWith | resolved | bool string.EndsWith(string, System.StringComparison) |
| 158 | new | resolved | Drilling.Common.InterLock.ST_AXIS_POSITION_LIMIT.ST_AXIS_POSITION_LIMIT(double, double, double) · Drilling.Common/InterLock/CInterLockManager.cs:350 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, double>(StringComparer.OrdinalIgnoreCase) |
| 141 | local-declaration | 지역 변수를 선언합니다: var settings = new Dictionary<string, double>(StringComparer.OrdinalIgnoreCase); |
| 141 | variable-initializer | 변수의 초기값을 지정합니다: settings = new Dictionary<string, double>(StringComparer.OrdinalIgnoreCase) |
| 142 | foreach | 컬렉션 요소를 순회합니다: foreach (var parameter in parameters) |
| 144 | continue | 다음 반복으로 진행합니다: continue; |
| 144 | if | 조건에 따라 분기합니다: if (parameter.Section != EN_SETTING_TAB.Motor &#124;&#124; !parameter.Use) |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxisLimitKey(string.IsNullOrWhiteSpace(parameter.Key) ? parameter.Name : parameter.Key) |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(parameter.Key) |
| 145 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(parameter.Key) ? parameter.Name : parameter.Key |
| 145 | local-declaration | 지역 변수를 선언합니다: var key = NormalizeAxisLimitKey(string.IsNullOrWhiteSpace(parameter.Key) ? parameter.Name : parameter.Key); |
| 145 | variable-initializer | 변수의 초기값을 지정합니다: key = NormalizeAxisLimitKey(string.IsNullOrWhiteSpace(parameter.Key) ? parameter.Name : parameter.Key) |
| 146 | if | 조건에 따라 분기합니다: if (key != AxisPositionLimitMinKey && key != AxisPositionLimitMaxKey && !key.EndsWith(AxisPositionLimitSetPosSuffix, StringComparison.Ordinal)) |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: key.EndsWith(AxisPositionLimitSetPosSuffix, StringComparison.Ordinal) |
| 147 | continue | 다음 반복으로 진행합니다: continue; |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(parameter.Value, NumberStyles.Float, CultureInfo.InvariantCulture, out var value) |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(value) |
| 148 | if | 조건에 따라 분기합니다: if (double.TryParse(parameter.Value, NumberStyles.Float, CultureInfo.InvariantCulture, out var value) && double.IsFinite(value)) |
| 149 | assignment | 값을 대상에 대입합니다: settings[key] = value |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, ST_AXIS_POSITION_LIMIT>(StringComparer.OrdinalIgnoreCase) |
| 152 | local-declaration | 지역 변수를 선언합니다: var limits = new Dictionary<string, ST_AXIS_POSITION_LIMIT>(StringComparer.OrdinalIgnoreCase); |
| 152 | variable-initializer | 변수의 초기값을 지정합니다: limits = new Dictionary<string, ST_AXIS_POSITION_LIMIT>(StringComparer.OrdinalIgnoreCase) |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: settings.TryGetValue(AxisPositionLimitMinKey, out var min) |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: settings.TryGetValue(AxisPositionLimitMaxKey, out var max) |
| 153 | if | 조건에 따라 분기합니다: if (!settings.TryGetValue(AxisPositionLimitMinKey, out var min) &#124;&#124; !settings.TryGetValue(AxisPositionLimitMaxKey, out var max) &#124;&#124; min > 0 &#124;&#124; max < 0 &#124;&#124; (min == 0 && max == 0)) |
| 154 | return | 호출자에게 값 또는 제어를 반환합니다: return limits; |
| 155 | foreach | 컬렉션 요소를 순회합니다: foreach (var (key, position) in settings) { if (key.Length > AxisPositionLimitSetPosSuffix.Length && key.EndsWith(AxisPositionLimitSetPosSuffix, StringComparison.Ordinal)) limits[key[..^AxisPositionLimitSetPosSuffix.Length]] = new |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: key.EndsWith(AxisPositionLimitSetPosSuffix, StringComparison.Ordinal) |
| 157 | if | 조건에 따라 분기합니다: if (key.Length > AxisPositionLimitSetPosSuffix.Length && key.EndsWith(AxisPositionLimitSetPosSuffix, StringComparison.Ordinal)) |
| 158 | assignment | 값을 대상에 대입합니다: limits[key[..^AxisPositionLimitSetPosSuffix.Length]] = new(position, min, max) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(position, min, max) |
| 160 | return | 호출자에게 값 또는 제어를 반환합니다: return limits; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadAxisPositionLimits"]
 N0["L142 foreach"]
 M -->|포함| N0
 N1["L144 if"]
 N0 -->|포함| N1
 N2["L146 if"]
 N0 -->|포함| N2
 N3["L148 if"]
 N0 -->|포함| N3
 N4["L153 if"]
 M -->|포함| N4
 N5["L155 foreach"]
 M -->|포함| N5
 N6["L157 if"]
 N5 -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LegacyScannerZHead` · L164–169

[Drilling.Common/InterLock/CInterLockManager.cs:164–169](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L164-L169)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int? Drilling.Common.InterLock.CInterLockManager.LegacyScannerZHead(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int? |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:367:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| key | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/InterLock/CInterLockManager.cs:177–177](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L177-L177) | LegacyScannerZHead | False |
| [Drilling.Common/InterLock/CInterLockManager.cs:186–186](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L186-L186) | LegacyScannerZHead | False |
| [Drilling.Common/InterLock/CInterLockManager.cs:186–186](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L186-L186) | LegacyScannerZHead | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 167 | key.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 166 | local-declaration | 지역 변수를 선언합니다: const string prefix = "SCANNER_TILT_Z"; |
| 166 | variable-initializer | 변수의 초기값을 지정합니다: prefix = "SCANNER_TILT_Z" |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: key.StartsWith(prefix, StringComparison.Ordinal) |
| 167 | conditional-expression | 조건에 따라 결과식을 선택합니다: key.Length == prefix.Length + 1 && key.StartsWith(prefix, StringComparison.Ordinal) && key[^1] is >= '1' and <= '8' ? key[^1] - '0' : null |
| 167 | return | 호출자에게 값 또는 제어를 반환합니다: return key.Length == prefix.Length + 1 && key.StartsWith(prefix, StringComparison.Ordinal) && key[^1] is >= '1' and <= '8' ? key[^1] - '0' : null; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ScannerHeadNo` · L171–178

[Drilling.Common/InterLock/CInterLockManager.cs:171–178](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L171-L178)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int? Drilling.Common.InterLock.CInterLockManager.ScannerHeadNo(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int? |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:367:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axisName | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/InterLock/CInterLockManager.cs:69–69](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L69-L69) | ScannerHeadNo | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 173 | NormalizeAxisLimitKey | resolved | string Drilling.Common.InterLock.CInterLockManager.NormalizeAxisLimitKey(string) · Drilling.Common/InterLock/CInterLockManager.cs:131 |
| 175 | key.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 177 | LegacyScannerZHead | resolved | int? Drilling.Common.InterLock.CInterLockManager.LegacyScannerZHead(string) · Drilling.Common/InterLock/CInterLockManager.cs:164 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 173 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxisLimitKey(axisName) |
| 173 | local-declaration | 지역 변수를 선언합니다: var key = NormalizeAxisLimitKey(axisName); |
| 173 | variable-initializer | 변수의 초기값을 지정합니다: key = NormalizeAxisLimitKey(axisName) |
| 174 | local-declaration | 지역 변수를 선언합니다: const string prefix = "SCANNER"; |
| 174 | variable-initializer | 변수의 초기값을 지정합니다: prefix = "SCANNER" |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: key.StartsWith(prefix, StringComparison.Ordinal) |
| 175 | conditional-expression | 조건에 따라 결과식을 선택합니다: key.Length > prefix.Length + 1 && key.StartsWith(prefix, StringComparison.Ordinal) && key[prefix.Length] is >= '1' and <= '8' && key[prefix.Length + 1] == '_' ? key[prefix.Length] - '0' : LegacyScannerZHead(key) |
| 175 | return | 호출자에게 값 또는 제어를 반환합니다: return key.Length > prefix.Length + 1 && key.StartsWith(prefix, StringComparison.Ordinal) && key[prefix.Length] is >= '1' and <= '8' && key[prefix.Length + 1] == '_' ? key[prefix.Length] - '0' : LegacyScannerZHead(key); |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LegacyScannerZHead(key) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryGetAxisPositionLimit` · L180–188

[Drilling.Common/InterLock/CInterLockManager.cs:180–188](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L180-L188)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.InterLock.CInterLockManager.TryGetAxisPositionLimit(System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.InterLock.ST_AXIS_POSITION_LIMIT>, Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS, out Drilling.Common.InterLock.ST_AXIS_POSITION_LIMIT) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:367:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| limits | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.InterLock.ST_AXIS_POSITION_LIMIT> | None | False /  |
| axis | Drilling.Common.Motion.ST_MOTOR_AXIS_STATUS | None | False /  |
| limit | Drilling.Common.InterLock.ST_AXIS_POSITION_LIMIT | Out | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/InterLock/CInterLockManager.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L61-L61) | TryGetAxisPositionLimit | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 183 | NormalizeAxisLimitKey | resolved | string Drilling.Common.InterLock.CInterLockManager.NormalizeAxisLimitKey(string) · Drilling.Common/InterLock/CInterLockManager.cs:131 |
| 184 | NormalizeAxisLimitKey | resolved | string Drilling.Common.InterLock.CInterLockManager.NormalizeAxisLimitKey(string) · Drilling.Common/InterLock/CInterLockManager.cs:131 |
| 185 | limits.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.InterLock.ST_AXIS_POSITION_LIMIT>.TryGetValue(string, out Drilling.Common.InterLock.ST_AXIS_POSITION_LIMIT) |
| 185 | limits.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.InterLock.ST_AXIS_POSITION_LIMIT>.TryGetValue(string, out Drilling.Common.InterLock.ST_AXIS_POSITION_LIMIT) |
| 186 | LegacyScannerZHead | resolved | int? Drilling.Common.InterLock.CInterLockManager.LegacyScannerZHead(string) · Drilling.Common/InterLock/CInterLockManager.cs:164 |
| 186 | LegacyScannerZHead | resolved | int? Drilling.Common.InterLock.CInterLockManager.LegacyScannerZHead(string) · Drilling.Common/InterLock/CInterLockManager.cs:164 |
| 187 | limits.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.InterLock.ST_AXIS_POSITION_LIMIT>.TryGetValue(string, out Drilling.Common.InterLock.ST_AXIS_POSITION_LIMIT) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxisLimitKey(axis.Name) |
| 183 | local-declaration | 지역 변수를 선언합니다: var name = NormalizeAxisLimitKey(axis.Name); |
| 183 | variable-initializer | 변수의 초기값을 지정합니다: name = NormalizeAxisLimitKey(axis.Name) |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeAxisLimitKey(axis.AxisId) |
| 184 | local-declaration | 지역 변수를 선언합니다: var id = NormalizeAxisLimitKey(axis.AxisId); |
| 184 | variable-initializer | 변수의 초기값을 지정합니다: id = NormalizeAxisLimitKey(axis.AxisId) |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: limits.TryGetValue(name, out limit!) |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: limits.TryGetValue(id, out limit!) |
| 185 | if | 조건에 따라 분기합니다: if (limits.TryGetValue(name, out limit!) &#124;&#124; limits.TryGetValue(id, out limit!)) |
| 185 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LegacyScannerZHead(name) |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LegacyScannerZHead(id) |
| 186 | local-declaration | 지역 변수를 선언합니다: var head = LegacyScannerZHead(name) ?? LegacyScannerZHead(id); |
| 186 | variable-initializer | 변수의 초기값을 지정합니다: head = LegacyScannerZHead(name) ?? LegacyScannerZHead(id) |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: limits.TryGetValue($"SCANNER{head.Value}_Z", out limit!) |
| 187 | return | 호출자에게 값 또는 제어를 반환합니다: return head.HasValue && limits.TryGetValue($"SCANNER{head.Value}_Z", out limit!); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryGetAxisPositionLimit"]
 N0["L185 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EvaluateHeadUse` · L191–202

[Drilling.Common/InterLock/CInterLockManager.cs:191–202](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L191-L202)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.InterLock.ST_INTERLOCK_ITEM> Drilling.Common.InterLock.CInterLockManager.EvaluateHeadUse(System.Collections.Generic.IReadOnlyDictionary<string, string>?) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.InterLock.ST_INTERLOCK_ITEM> |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:367:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string>? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/CZeroDefenceRecipePlan.cs:316–316](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Review/CZeroDefenceRecipePlan.cs#L316-L316) | CInterLockManager.EvaluateHeadUse | False |
| [Drilling.Common/Station/CStationProcess.cs:1388–1388](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Station/CStationProcess.cs#L1388-L1388) | CInterLockManager.EvaluateHeadUse | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 191 | Enumerable.Range(1, 8).Select(head => { var key = $"H{head:00}_USE"; var value = parameters?.GetValueOrDefault(key)?.Trim(); var enabled = value?.ToUpperInvariant()is "ON" or "TRUE" or "1" or "YES"; var state = enabled ? "USE" : string.IsNullOrWhiteSpace(value) ? "NOT CONFIGURED" : "NOT USE"; return new ST_INTERLOCK_ITEM($"H{head:00} USE", enabled … | resolved | Drilling.Common.InterLock.ST_INTERLOCK_ITEM[] System.Collections.Generic.IEnumerable<Drilling.Common.InterLock.ST_INTERLOCK_ITEM>.ToArray<Drilling.Common.InterLock.ST_INTERLOCK_ITEM>() |
| 191 | Enumerable.Range(1, 8).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.InterLock.ST_INTERLOCK_ITEM> System.Collections.Generic.IEnumerable<int>.Select<int, Drilling.Common.InterLock.ST_INTERLOCK_ITEM>(System.Func<int, Drilling.Common.InterLock.ST_INTERLOCK_ITEM>) |
| 191 | Enumerable.Range | resolved | System.Collections.Generic.IEnumerable<int> System.Linq.Enumerable.Range(int, int) |
| 194 | .GetValueOrDefault | resolved | string? System.Collections.Generic.IReadOnlyDictionary<string, string>.GetValueOrDefault<string, string>(string) |
| 194 | .Trim | resolved | string string.Trim() |
| 195 | .ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 196 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 197 | new ST_INTERLOCK_ITEM | resolved | Drilling.Common.InterLock.ST_INTERLOCK_ITEM.ST_INTERLOCK_ITEM(string, Drilling.Common.InterLock.EN_INTERLOCK_LEVEL, string, string) · Drilling.Common/InterLock/CInterLockManager.cs:351 |
| 197 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(1, 8) |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(1, 8).Select(head => { var key = $"H{head:00}_USE"; var value = parameters?.GetValueOrDefault(key)?.Trim(); var enabled = value?.ToUpperInvariant()is "ON" or "TRUE" or "1" or "YES"; var state = enabled ?… |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(1, 8).Select(head => { var key = $"H{head:00}_USE"; var value = parameters?.GetValueOrDefault(key)?.Trim(); var enabled = value?.ToUpperInvariant()is "ON" or "TRUE" or "1" or "YES"; var state = enabled ?… |
| 193 | local-declaration | 지역 변수를 선언합니다: var key = $"H{head:00}_USE"; |
| 193 | variable-initializer | 변수의 초기값을 지정합니다: key = $"H{head:00}_USE" |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .GetValueOrDefault(key) |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Trim() |
| 194 | local-declaration | 지역 변수를 선언합니다: var value = parameters?.GetValueOrDefault(key)?.Trim(); |
| 194 | variable-initializer | 변수의 초기값을 지정합니다: value = parameters?.GetValueOrDefault(key)?.Trim() |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToUpperInvariant() |
| 195 | local-declaration | 지역 변수를 선언합니다: var enabled = value?.ToUpperInvariant()is "ON" or "TRUE" or "1" or "YES"; |
| 195 | variable-initializer | 변수의 초기값을 지정합니다: enabled = value?.ToUpperInvariant()is "ON" or "TRUE" or "1" or "YES" |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(value) |
| 196 | conditional-expression | 조건에 따라 결과식을 선택합니다: enabled ? "USE" : string.IsNullOrWhiteSpace(value) ? "NOT CONFIGURED" : "NOT USE" |
| 196 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(value) ? "NOT CONFIGURED" : "NOT USE" |
| 196 | local-declaration | 지역 변수를 선언합니다: var state = enabled ? "USE" : string.IsNullOrWhiteSpace(value) ? "NOT CONFIGURED" : "NOT USE"; |
| 196 | variable-initializer | 변수의 초기값을 지정합니다: state = enabled ? "USE" : string.IsNullOrWhiteSpace(value) ? "NOT CONFIGURED" : "NOT USE" |
| 197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(value) |
| 197 | conditional-expression | 조건에 따라 결과식을 선택합니다: enabled ? EN_INTERLOCK_LEVEL.Ok : EN_INTERLOCK_LEVEL.Error |
| 197 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(value) ? "미설정" : value |
| 197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_INTERLOCK_ITEM($"H{head:00} USE", enabled ? EN_INTERLOCK_LEVEL.Ok : EN_INTERLOCK_LEVEL.Error, state, $"{key} = {(string.IsNullOrWhiteSpace(value) ? "미설정" : value)}. AUTO는 HEAD 1~8이 모두 USE여야 합니다.") { HeadNo = head,… |
| 197 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_INTERLOCK_ITEM($"H{head:00} USE", enabled ? EN_INTERLOCK_LEVEL.Ok : EN_INTERLOCK_LEVEL.Error, state, $"{key} = {(string.IsNullOrWhiteSpace(value) ? "미설정" : value)}. AUTO는 HEAD 1~8이 모두 USE여야 합니다.") { HeadNo = head, Bl |
| 199 | assignment | 값을 대상에 대입합니다: HeadNo = head |
| 200 | assignment | 값을 대상에 대입합니다: BlocksAutoRun = !enabled |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EvaluateDoeZ` · L205–247

[Drilling.Common/InterLock/CInterLockManager.cs:205–247](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L205-L247)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.InterLock.ST_INTERLOCK_ITEM> Drilling.Common.InterLock.CInterLockManager.EvaluateDoeZ(System.Collections.Generic.IReadOnlyDictionary<string, string>, System.Func<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING, Drilling.Common.Automation.ST_AUTOMATION_STATUS_SNAPSHOT<Drilling.Common.Automation.ST_AUTOMATION_AXIS_STATUS>>) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.InterLock.ST_INTERLOCK_ITEM> |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:367:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| readSnapshot | System.Func<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING, Drilling.Common.Automation.ST_AUTOMATION_STATUS_SNAPSHOT<Drilling.Common.Automation.ST_AUTOMATION_AXIS_STATUS>> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Station/CStationProcess.cs:1377–1377](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Station/CStationProcess.cs#L1377-L1377) | CInterLockManager.EvaluateDoeZ | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 207 | new List<ST_INTERLOCK_ITEM> | resolved | System.Collections.Generic.List<Drilling.Common.InterLock.ST_INTERLOCK_ITEM>.List() |
| 210 | CScannerAxisConfiguration.BuildAxisDefinitions(parameters, head).FirstOrDefault | resolved | Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING System.Collections.Generic.IEnumerable<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING>.FirstOrDefault<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING>(System.Func<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING, bool>) |
| 210 | CScannerAxisConfiguration.BuildAxisDefinitions | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING> Drilling.Common.Automation.CScannerAxisConfiguration.BuildAxisDefinitions(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Automation/CScannerAxisConfiguration.cs:52 |
| 214 | string.IsNullOrEmpty | resolved | bool string.IsNullOrEmpty(string?) |
| 216 | Add | resolved | void Add(bool, string, string) · Drilling.Common/InterLock/CInterLockManager.cs:213 |
| 220 | ReadDoeZNumber | resolved | bool Drilling.Common.InterLock.CInterLockManager.ReadDoeZNumber(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, out double) · Drilling.Common/InterLock/CInterLockManager.cs:249 |
| 222 | Add | resolved | void Add(bool, string, string) · Drilling.Common/InterLock/CInterLockManager.cs:213 |
| 226 | ReadDoeZNumber | resolved | bool Drilling.Common.InterLock.CInterLockManager.ReadDoeZNumber(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, out double) · Drilling.Common/InterLock/CInterLockManager.cs:249 |
| 228 | Add | resolved | void Add(bool, string, string) · Drilling.Common/InterLock/CInterLockManager.cs:213 |
| 232 | readSnapshot | resolved · 동적 구현 선택 가능 | Drilling.Common.Automation.ST_AUTOMATION_STATUS_SNAPSHOT<Drilling.Common.Automation.ST_AUTOMATION_AXIS_STATUS> System.Func<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING, Drilling.Common.Automation.ST_AUTOMATION_STATUS_SNAPSHOT<Drilling.Common.Automation.ST_AUTOMATION_AXIS_STATUS>>.Invoke(Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING) |
| 233 | Stopwatch.GetElapsedTime | resolved | System.TimeSpan System.Diagnostics.Stopwatch.GetElapsedTime(long) |
| 234 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 237 | Add | resolved | void Add(bool, string, string) · Drilling.Common/InterLock/CInterLockManager.cs:213 |
| 242 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 242 | Math.Abs | resolved | double System.Math.Abs(double) |
| 243 | Add | resolved | void Add(bool, string, string) · Drilling.Common/InterLock/CInterLockManager.cs:213 |
| 243 | FormattableString.Invariant | resolved | string System.FormattableString.Invariant(System.FormattableString) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<ST_INTERLOCK_ITEM>() |
| 207 | local-declaration | 지역 변수를 선언합니다: var items = new List<ST_INTERLOCK_ITEM>(); |
| 207 | variable-initializer | 변수의 초기값을 지정합니다: items = new List<ST_INTERLOCK_ITEM>() |
| 208 | variable-initializer | 변수의 초기값을 지정합니다: head = 1 |
| 208 | for | 초기화·조건·증감이 있는 반복입니다: for (var head = 1; head <= 8; head++) |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CScannerAxisConfiguration.BuildAxisDefinitions(parameters, head).FirstOrDefault(axis => axis.AxisName == "Z" && axis.IsUsed) |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CScannerAxisConfiguration.BuildAxisDefinitions(parameters, head) |
| 210 | local-declaration | 지역 변수를 선언합니다: var axis = CScannerAxisConfiguration.BuildAxisDefinitions(parameters, head).FirstOrDefault(axis => axis.AxisName == "Z" && axis.IsUsed); |
| 210 | variable-initializer | 변수의 초기값을 지정합니다: axis = CScannerAxisConfiguration.BuildAxisDefinitions(parameters, head).FirstOrDefault(axis => axis.AxisName == "Z" && axis.IsUsed) |
| 211 | if | 조건에 따라 분기합니다: if (axis.HeadNo == 0) |
| 212 | continue | 다음 반복으로 진행합니다: continue; |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrEmpty(axis.ConfigurationError) |
| 214 | if | 조건에 따라 분기합니다: if (!string.IsNullOrEmpty(axis.ConfigurationError)) |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Add(false, "AXIS NG", axis.ConfigurationError) |
| 217 | continue | 다음 반복으로 진행합니다: continue; |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDoeZNumber(parameters, $"H{head:00}_DOE_Z_POSITION", out var target) |
| 220 | if | 조건에 따라 분기합니다: if (!ReadDoeZNumber(parameters, $"H{head:00}_DOE_Z_POSITION", out var target)) |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Add(false, "TARGET NG", "Recipe의 DOE Z 목표 위치를 확인해 주세요.") |
| 223 | continue | 다음 반복으로 진행합니다: continue; |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDoeZNumber(parameters, "DOE_Z_TOLERANCE", out var tolerance) |
| 226 | if | 조건에 따라 분기합니다: if (!ReadDoeZNumber(parameters, "DOE_Z_TOLERANCE", out var tolerance) &#124;&#124; tolerance < 0) |
| 228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Add(false, "SETTING NG", "Setting의 DOE Z Tolerance는 0 이상의 유한한 값이어야 합니다.") |
| 229 | continue | 다음 반복으로 진행합니다: continue; |
| 232 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: readSnapshot(axis) |
| 232 | local-declaration | 지역 변수를 선언합니다: var snapshot = readSnapshot(axis); |
| 232 | variable-initializer | 변수의 초기값을 지정합니다: snapshot = readSnapshot(axis) |
| 233 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetElapsedTime(snapshot.CollectedTimestamp) |
| 233 | conditional-expression | 조건에 따라 결과식을 선택합니다: snapshot.CollectedTimestamp > 0 ? Stopwatch.GetElapsedTime(snapshot.CollectedTimestamp) : DateTimeOffset.UtcNow - snapshot.UpdatedAt |
| 233 | local-declaration | 지역 변수를 선언합니다: var age = snapshot.CollectedTimestamp > 0 ? Stopwatch.GetElapsedTime(snapshot.CollectedTimestamp) : DateTimeOffset.UtcNow - snapshot.UpdatedAt; |
| 233 | variable-initializer | 변수의 초기값을 지정합니다: age = snapshot.CollectedTimestamp > 0 ? Stopwatch.GetElapsedTime(snapshot.CollectedTimestamp) : DateTimeOffset.UtcNow - snapshot.UpdatedAt |
| 234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(5) |
| 234 | local-declaration | 지역 변수를 선언합니다: var fresh = snapshot.UpdatedAt != default && age >= TimeSpan.Zero && age <= TimeSpan.FromSeconds(5); |
| 234 | variable-initializer | 변수의 초기값을 지정합니다: fresh = snapshot.UpdatedAt != default && age >= TimeSpan.Zero && age <= TimeSpan.FromSeconds(5) |
| 235 | if | 조건에 따라 분기합니다: if (snapshot.State != "OK" &#124;&#124; snapshot.Value is not { } status &#124;&#124; !fresh) |
| 237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Add(false, snapshot.State == "OK" ? "STALE" : snapshot.State, $"{axis.AxisReference}: 유효한 현재 위치 스냅샷이 필요합니다. {snapshot.Detail}") |
| 237 | conditional-expression | 조건에 따라 결과식을 선택합니다: snapshot.State == "OK" ? "STALE" : snapshot.State |
| 238 | continue | 다음 반복으로 진행합니다: continue; |
| 241 | local-declaration | 지역 변수를 선언합니다: var position = status.PositionFeedback; |
| 241 | variable-initializer | 변수의 초기값을 지정합니다: position = status.PositionFeedback |
| 242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(position) |
| 242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(position - target) |
| 242 | local-declaration | 지역 변수를 선언합니다: var ready = double.IsFinite(position) && Math.Abs(position - target) <= tolerance + 1e-9; |
| 242 | variable-initializer | 변수의 초기값을 지정합니다: ready = double.IsFinite(position) && Math.Abs(position - target) <= tolerance + 1e-9 |
| 243 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Add(ready, ready ? "OK" : "POSITION NG", FormattableString.Invariant($"{axis.AxisReference}: Current {position:0.######} mm / Recipe {target:0.######} mm; Tolerance ±{tolerance:0.######} mm")) |
| 243 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormattableString.Invariant($"{axis.AxisReference}: Current {position:0.######} mm / Recipe {target:0.######} mm; Tolerance ±{tolerance:0.######} mm") |
| 243 | conditional-expression | 조건에 따라 결과식을 선택합니다: ready ? "OK" : "POSITION NG" |
| 246 | return | 호출자에게 값 또는 제어를 반환합니다: return items; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["EvaluateDoeZ"]
 N0["L208 for"]
 M -->|포함| N0
 N1["L211 if"]
 N0 -->|포함| N1
 N2["L214 if"]
 N0 -->|포함| N2
 N3["L220 if"]
 N0 -->|포함| N3
 N4["L226 if"]
 N0 -->|포함| N4
 N5["L235 if"]
 N0 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Add` · L213–213

[Drilling.Common/InterLock/CInterLockManager.cs:213–213](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L213-L213)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Add(bool, string, string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:367:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| ready | bool | None | False /  |
| state | string | None | False /  |
| detail | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/InterLock/CInterLockManager.cs:216–216](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L216-L216) | Add | False |
| [Drilling.Common/InterLock/CInterLockManager.cs:222–222](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L222-L222) | Add | False |
| [Drilling.Common/InterLock/CInterLockManager.cs:228–228](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L228-L228) | Add | False |
| [Drilling.Common/InterLock/CInterLockManager.cs:237–237](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L237-L237) | Add | False |
| [Drilling.Common/InterLock/CInterLockManager.cs:243–243](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L243-L243) | Add | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 213 | items.Add | resolved | void System.Collections.Generic.List<Drilling.Common.InterLock.ST_INTERLOCK_ITEM>.Add(Drilling.Common.InterLock.ST_INTERLOCK_ITEM) |
| 213 | new | resolved | Drilling.Common.InterLock.ST_INTERLOCK_ITEM.ST_INTERLOCK_ITEM(string, Drilling.Common.InterLock.EN_INTERLOCK_LEVEL, string, string) · Drilling.Common/InterLock/CInterLockManager.cs:351 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 213 | assignment | 값을 대상에 대입합니다: Group = "HEAD" |
| 213 | assignment | 값을 대상에 대입합니다: HeadNo = head |
| 213 | assignment | 값을 대상에 대입합니다: BlocksAutoRun = !ready |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: items.Add(new("DOE Z Position", ready ? EN_INTERLOCK_LEVEL.Ok : EN_INTERLOCK_LEVEL.Error, state, detail) { Group = "HEAD", HeadNo = head, BlocksAutoRun = !ready }) |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("DOE Z Position", ready ? EN_INTERLOCK_LEVEL.Ok : EN_INTERLOCK_LEVEL.Error, state, detail) { Group = "HEAD", HeadNo = head, BlocksAutoRun = !ready } |
| 213 | conditional-expression | 조건에 따라 결과식을 선택합니다: ready ? EN_INTERLOCK_LEVEL.Ok : EN_INTERLOCK_LEVEL.Error |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadDoeZNumber` · L249–253

[Drilling.Common/InterLock/CInterLockManager.cs:249–253](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L249-L253)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.InterLock.CInterLockManager.ReadDoeZNumber(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, out double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:367:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| key | string | None | False /  |
| value | double | Out | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/InterLock/CInterLockManager.cs:220–220](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L220-L220) | ReadDoeZNumber | False |
| [Drilling.Common/InterLock/CInterLockManager.cs:226–226](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L226-L226) | ReadDoeZNumber | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 252 | parameters.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.TryGetValue(string, out string) |
| 252 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 252 | double.IsFinite | resolved | bool double.IsFinite(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 251 | assignment | 값을 대상에 대입합니다: value = 0 |
| 252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.TryGetValue(key, out var text) |
| 252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(text, NumberStyles.Float, CultureInfo.InvariantCulture, out value) |
| 252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(value) |
| 252 | return | 호출자에게 값 또는 제어를 반환합니다: return parameters.TryGetValue(key, out var text) && double.TryParse(text, NumberStyles.Float, CultureInfo.InvariantCulture, out value) && double.IsFinite(value); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `OpticPositionTolerance` · L257–257

[Drilling.Common/InterLock/CInterLockManager.cs:257–257](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L257-L257)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.InterLock.CInterLockManager.OpticPositionTolerance |
| 접근/수식자 | Public / public, const |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:367:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 257 | variable-initializer | 변수의 초기값을 지정합니다: OpticPositionTolerance = 0.01 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EvaluateOptics` · L258–322

[Drilling.Common/InterLock/CInterLockManager.cs:258–322](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L258-L322)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.InterLock.ST_INTERLOCK_ITEM> Drilling.Common.InterLock.CInterLockManager.EvaluateOptics(System.Collections.Generic.IReadOnlyDictionary<string, string>, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_INTERFACE_DATA>, System.Func<int, Drilling.Common.Interface.ST_SHARED_DEVICE_SNAPSHOT<Drilling.Common.Interface.ST_LASER_STATUS>>, System.Func<int, Drilling.Common.Interface.ST_SHARED_DEVICE_SNAPSHOT<Drilling.Common.Interface.ST_BET_STATUS>>, System.Func<int, Drilling.Common.Interface.ST_ATTENUATOR_STATUS_SNAPSHOT>) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.InterLock.ST_INTERLOCK_ITEM> |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:367:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| devices | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_INTERFACE_DATA> | None | False /  |
| laser | System.Func<int, Drilling.Common.Interface.ST_SHARED_DEVICE_SNAPSHOT<Drilling.Common.Interface.ST_LASER_STATUS>> | None | False /  |
| bet | System.Func<int, Drilling.Common.Interface.ST_SHARED_DEVICE_SNAPSHOT<Drilling.Common.Interface.ST_BET_STATUS>> | None | False /  |
| attenuator | System.Func<int, Drilling.Common.Interface.ST_ATTENUATOR_STATUS_SNAPSHOT> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Station/CStationProcess.cs:1377–1377](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Station/CStationProcess.cs#L1377-L1377) | CInterLockManager.EvaluateOptics | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 266 | new List<ST_INTERLOCK_ITEM> | resolved | System.Collections.Generic.List<Drilling.Common.InterLock.ST_INTERLOCK_ITEM>.List() |
| 269 | parameters.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.TryGetValue(string, out string) |
| 269 | use.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 269 | use.Trim | resolved | string string.Trim() |
| 274 | Registered | resolved | bool Registered(Drilling.Common.Interface.EN_EQP_MODULE) · Drilling.Common/InterLock/CInterLockManager.cs:273 |
| 276 | laser | resolved · 동적 구현 선택 가능 | Drilling.Common.Interface.ST_SHARED_DEVICE_SNAPSHOT<Drilling.Common.Interface.ST_LASER_STATUS> System.Func<int, Drilling.Common.Interface.ST_SHARED_DEVICE_SNAPSHOT<Drilling.Common.Interface.ST_LASER_STATUS>>.Invoke(int) |
| 279 | Add | resolved | void Add(string, bool, string, string) · Drilling.Common/InterLock/CInterLockManager.cs:272 |
| 280 | Add | resolved | void Add(string, bool, string, string) · Drilling.Common/InterLock/CInterLockManager.cs:272 |
| 281 | Add | resolved | void Add(string, bool, string, string) · Drilling.Common/InterLock/CInterLockManager.cs:272 |
| 284 | Registered | resolved | bool Registered(Drilling.Common.Interface.EN_EQP_MODULE) · Drilling.Common/InterLock/CInterLockManager.cs:273 |
| 286 | ReadOpticNumber | resolved | bool Drilling.Common.InterLock.CInterLockManager.ReadOpticNumber(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, out double) · Drilling.Common/InterLock/CInterLockManager.cs:324 |
| 286 | ReadOpticNumber | resolved | bool Drilling.Common.InterLock.CInterLockManager.ReadOpticNumber(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, out double) · Drilling.Common/InterLock/CInterLockManager.cs:324 |
| 287 | Add | resolved | void Add(string, bool, string, string) · Drilling.Common/InterLock/CInterLockManager.cs:272 |
| 290 | bet | resolved · 동적 구현 선택 가능 | Drilling.Common.Interface.ST_SHARED_DEVICE_SNAPSHOT<Drilling.Common.Interface.ST_BET_STATUS> System.Func<int, Drilling.Common.Interface.ST_SHARED_DEVICE_SNAPSHOT<Drilling.Common.Interface.ST_BET_STATUS>>.Invoke(int) |
| 292 | NearOpticPosition | resolved | bool Drilling.Common.InterLock.CInterLockManager.NearOpticPosition(double, double) · Drilling.Common/InterLock/CInterLockManager.cs:330 |
| 292 | NearOpticPosition | resolved | bool Drilling.Common.InterLock.CInterLockManager.NearOpticPosition(double, double) · Drilling.Common/InterLock/CInterLockManager.cs:330 |
| 293 | Add | resolved | void Add(string, bool, string, string) · Drilling.Common/InterLock/CInterLockManager.cs:272 |
| 296 | FormattableString.Invariant | resolved | string System.FormattableString.Invariant(System.FormattableString) |
| 302 | Registered | resolved | bool Registered(Drilling.Common.Interface.EN_EQP_MODULE) · Drilling.Common/InterLock/CInterLockManager.cs:273 |
| 304 | ReadOpticNumber | resolved | bool Drilling.Common.InterLock.CInterLockManager.ReadOpticNumber(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, out double) · Drilling.Common/InterLock/CInterLockManager.cs:324 |
| 305 | Add | resolved | void Add(string, bool, string, string) · Drilling.Common/InterLock/CInterLockManager.cs:272 |
| 308 | attenuator | resolved · 동적 구현 선택 가능 | Drilling.Common.Interface.ST_ATTENUATOR_STATUS_SNAPSHOT System.Func<int, Drilling.Common.Interface.ST_ATTENUATOR_STATUS_SNAPSHOT>.Invoke(int) |
| 310 | status.IsFresh | resolved | bool Drilling.Common.Interface.ST_ATTENUATOR_STATUS_SNAPSHOT.IsFresh(System.TimeSpan) · Drilling.Common/Interface/CInterfaceManager.cs:2606 |
| 310 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 310 | current.CommandState.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 310 | current.CommandState.Trim | resolved | string string.Trim() |
| 310 | NearOpticPosition | resolved | bool Drilling.Common.InterLock.CInterLockManager.NearOpticPosition(double, double) · Drilling.Common/InterLock/CInterLockManager.cs:330 |
| 311 | Add | resolved | void Add(string, bool, string, string) · Drilling.Common/InterLock/CInterLockManager.cs:272 |
| 314 | FormattableString.Invariant | resolved | string System.FormattableString.Invariant(System.FormattableString) |
| 315 | status.IsFresh | resolved | bool Drilling.Common.Interface.ST_ATTENUATOR_STATUS_SNAPSHOT.IsFresh(System.TimeSpan) · Drilling.Common/Interface/CInterfaceManager.cs:2606 |
| 315 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 266 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<ST_INTERLOCK_ITEM>() |
| 266 | local-declaration | 지역 변수를 선언합니다: var items = new List<ST_INTERLOCK_ITEM>(); |
| 266 | variable-initializer | 변수의 초기값을 지정합니다: items = new List<ST_INTERLOCK_ITEM>() |
| 267 | variable-initializer | 변수의 초기값을 지정합니다: head = 1 |
| 267 | for | 초기화·조건·증감이 있는 반복입니다: for (var head = 1; head <= 8; head++) |
| 269 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.TryGetValue($"H{head:00}_USE", out var use) |
| 269 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: use.Trim().ToUpperInvariant() |
| 269 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: use.Trim() |
| 269 | if | 조건에 따라 분기합니다: if (parameters.TryGetValue($"H{head:00}_USE", out var use) && use.Trim().ToUpperInvariant()is "OFF" or "FALSE" or "0" or "NO") |
| 270 | continue | 다음 반복으로 진행합니다: continue; |
| 271 | local-declaration | 지역 변수를 선언합니다: var name = $"H{head:00}"; |
| 271 | variable-initializer | 변수의 초기값을 지정합니다: name = $"H{head:00}" |
| 274 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Registered(EN_EQP_MODULE.TalonLaser) |
| 274 | if | 조건에 따라 분기합니다: if (Registered(EN_EQP_MODULE.TalonLaser)) |
| 276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: laser(head - 1) |
| 276 | local-declaration | 지역 변수를 선언합니다: var laserStatus = laser(head - 1); |
| 276 | variable-initializer | 변수의 초기값을 지정합니다: laserStatus = laser(head - 1) |
| 277 | local-declaration | 지역 변수를 선언합니다: var laserValid = laserStatus is { State: "OK", Value: not null }; |
| 277 | variable-initializer | 변수의 초기값을 지정합니다: laserValid = laserStatus is { State: "OK", Value: not null } |
| 278 | local-declaration | 지역 변수를 선언합니다: var value = laserStatus.Value; |
| 278 | variable-initializer | 변수의 초기값을 지정합니다: value = laserStatus.Value |
| 279 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Add("Laser ON", laserValid && value!.PowerOn, laserValid ? $"Laser={(value!.PowerOn ? "ON" : "OFF")}" : laserStatus.Detail, laserValid ? "OFF" : laserStatus.State) |
| 279 | conditional-expression | 조건에 따라 결과식을 선택합니다: laserValid ? $"Laser={(value!.PowerOn ? "ON" : "OFF")}" : laserStatus.Detail |
| 279 | conditional-expression | 조건에 따라 결과식을 선택합니다: value!.PowerOn ? "ON" : "OFF" |
| 279 | conditional-expression | 조건에 따라 결과식을 선택합니다: laserValid ? "OFF" : laserStatus.State |
| 280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Add("Laser Gate", laserValid && value!.GateOn, laserValid ? $"Gate={(value!.GateOn ? "OPEN" : "CLOSE")}" : laserStatus.Detail, laserValid ? "CLOSE" : laserStatus.State) |
| 280 | conditional-expression | 조건에 따라 결과식을 선택합니다: laserValid ? $"Gate={(value!.GateOn ? "OPEN" : "CLOSE")}" : laserStatus.Detail |
| 280 | conditional-expression | 조건에 따라 결과식을 선택합니다: value!.GateOn ? "OPEN" : "CLOSE" |
| 280 | conditional-expression | 조건에 따라 결과식을 선택합니다: laserValid ? "CLOSE" : laserStatus.State |
| 281 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Add("Laser Shutter", laserValid && value!.ShutterOpen, laserValid ? $"Shutter={(value!.ShutterOpen ? "OPEN" : "CLOSE")}" : laserStatus.Detail, laserValid ? "CLOSE" : laserStatus.State) |
| 281 | conditional-expression | 조건에 따라 결과식을 선택합니다: laserValid ? $"Shutter={(value!.ShutterOpen ? "OPEN" : "CLOSE")}" : laserStatus.Detail |
| 281 | conditional-expression | 조건에 따라 결과식을 선택합니다: value!.ShutterOpen ? "OPEN" : "CLOSE" |
| 281 | conditional-expression | 조건에 따라 결과식을 선택합니다: laserValid ? "CLOSE" : laserStatus.State |
| 284 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Registered(EN_EQP_MODULE.Bet) |
| 284 | if | 조건에 따라 분기합니다: if (Registered(EN_EQP_MODULE.Bet)) |
| 286 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadOpticNumber(parameters, $"{name}_BET_MAGNIFICATION", out var targetMag) |
| 286 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadOpticNumber(parameters, $"{name}_BET_DIVERGENCE", out var targetDiv) |
| 286 | if | 조건에 따라 분기합니다: if (!ReadOpticNumber(parameters, $"{name}_BET_MAGNIFICATION", out var targetMag) &#124;&#124; !ReadOpticNumber(parameters, $"{name}_BET_DIVERGENCE", out var targetDiv)) |
| 287 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Add("BET Position", false, "레시피의 BET MAG/DIV 목표값을 확인해 주세요.", "TARGET NG") |
| 288 | else | 앞 조건이 거짓인 경로입니다: else |
| 290 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bet(head - 1) |
| 290 | local-declaration | 지역 변수를 선언합니다: var status = bet(head - 1); |
| 290 | variable-initializer | 변수의 초기값을 지정합니다: status = bet(head - 1) |
| 291 | local-declaration | 지역 변수를 선언합니다: var current = status.Value; |
| 291 | variable-initializer | 변수의 초기값을 지정합니다: current = status.Value |
| 292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NearOpticPosition(current.CurrentMagnification, targetMag) |
| 292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NearOpticPosition(current.CurrentDivergence, targetDiv) |
| 292 | local-declaration | 지역 변수를 선언합니다: var ready = status.State == "OK" && current is { CommOk: true, AlarmOn: false, IsMoving: false, LastError: EN_BET_ERROR.Ok } && NearOpticPosition(current.CurrentMagnification, targetMag) && NearOpticPosition(current.CurrentDiverge |
| 292 | variable-initializer | 변수의 초기값을 지정합니다: ready = status.State == "OK" && current is { CommOk: true, AlarmOn: false, IsMoving: false, LastError: EN_BET_ERROR.Ok } && NearOpticPosition(current.CurrentMagnification, targetMag) && NearOpticPosition(current.CurrentDivergence, |
| 293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Add( "BET Position", ready, current is null ? status.Detail : FormattableString.Invariant($"MAG {current.CurrentMagnification:0.###} / Recipe {targetMag:0.###}, DIV {current.CurrentDivergence:0.###} / Recipe {targetDiv:0… |
| 296 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormattableString.Invariant($"MAG {current.CurrentMagnification:0.###} / Recipe {targetMag:0.###}, DIV {current.CurrentDivergence:0.###} / Recipe {targetDiv:0.###}; Tolerance ±{OpticPositionTolerance}; Moving={current.Is… |
| 296 | conditional-expression | 조건에 따라 결과식을 선택합니다: current is null ? status.Detail : FormattableString.Invariant($"MAG {current.CurrentMagnification:0.###} / Recipe {targetMag:0.###}, DIV {current.CurrentDivergence:0.###} / Recipe {targetDiv:0.###}; Tolerance ±{OpticPositionTolera |
| 297 | conditional-expression | 조건에 따라 결과식을 선택합니다: status.State == "OK" ? "POS NG" : status.State |
| 302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Registered(EN_EQP_MODULE.Attenuator) |
| 302 | if | 조건에 따라 분기합니다: if (Registered(EN_EQP_MODULE.Attenuator)) |
| 304 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadOpticNumber(parameters, $"{name}_ATTENUATOR_POSITION", out var targetAtt) |
| 304 | if | 조건에 따라 분기합니다: if (!ReadOpticNumber(parameters, $"{name}_ATTENUATOR_POSITION", out var targetAtt)) |
| 305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Add("ATT Position", false, "레시피의 ATT 목표각도를 확인해 주세요.", "TARGET NG") |
| 306 | else | 앞 조건이 거짓인 경로입니다: else |
| 308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: attenuator(head - 1) |
| 308 | local-declaration | 지역 변수를 선언합니다: var status = attenuator(head - 1); |
| 308 | variable-initializer | 변수의 초기값을 지정합니다: status = attenuator(head - 1) |
| 309 | local-declaration | 지역 변수를 선언합니다: var current = status?.Value; |
| 309 | variable-initializer | 변수의 초기값을 지정합니다: current = status?.Value |
| 310 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: status.IsFresh(TimeSpan.FromSeconds(2)) |
| 310 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(2) |
| 310 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: current.CommandState.Trim().ToUpperInvariant() |
| 310 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: current.CommandState.Trim() |
| 310 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NearOpticPosition(current.CurrentPosition, targetAtt) |
| 310 | local-declaration | 지역 변수를 선언합니다: var ready = status is { IsValid: true, IsInPosition: true } && status.IsFresh(TimeSpan.FromSeconds(2)) && current is not null && current.CommandState.Trim().ToUpperInvariant()is not ("MOVING" or "HOMING" or "BUSY") && NearOpticPos |
| 310 | variable-initializer | 변수의 초기값을 지정합니다: ready = status is { IsValid: true, IsInPosition: true } && status.IsFresh(TimeSpan.FromSeconds(2)) && current is not null && current.CommandState.Trim().ToUpperInvariant()is not ("MOVING" or "HOMING" or "BUSY") && NearOpticPositio |
| 311 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Add( "ATT Position", ready, current is null ? status?.Detail ?? "ATT가 등록되지 않았습니다." : FormattableString.Invariant($"Current {current.CurrentPosition:0.###}° / Recipe {targetAtt:0.###}°; Tolerance ±{OpticPositionTolerance}… |
| 314 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormattableString.Invariant($"Current {current.CurrentPosition:0.###}° / Recipe {targetAtt:0.###}°; Tolerance ±{OpticPositionTolerance}°; InPosition={status!.IsInPosition}, State={current.CommandState}") |
| 314 | conditional-expression | 조건에 따라 결과식을 선택합니다: current is null ? status?.Detail ?? "ATT가 등록되지 않았습니다." : FormattableString.Invariant($"Current {current.CurrentPosition:0.###}° / Recipe {targetAtt:0.###}°; Tolerance ±{OpticPositionTolerance}°; InPosition={status!.IsInPosition},  |
| 315 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: status.IsFresh(TimeSpan.FromSeconds(2)) |
| 315 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(2) |
| 315 | conditional-expression | 조건에 따라 결과식을 선택합니다: status is { IsValid: true } && !status.IsFresh(TimeSpan.FromSeconds(2)) ? "STALE" : status is { IsValid: true } ? "POS NG" : status?.State ?? "N/C" |
| 315 | conditional-expression | 조건에 따라 결과식을 선택합니다: status is { IsValid: true } ? "POS NG" : status?.State ?? "N/C" |
| 321 | return | 호출자에게 값 또는 제어를 반환합니다: return items; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["EvaluateOptics"]
 N0["L267 for"]
 M -->|포함| N0
 N1["L269 if"]
 N0 -->|포함| N1
 N2["L274 if"]
 N0 -->|포함| N2
 N3["L284 if"]
 N0 -->|포함| N3
 N4["L286 if"]
 N3 -->|포함| N4
 N5["L288 else"]
 N4 -->|포함| N5
 N6["L302 if"]
 N0 -->|포함| N6
 N7["L304 if"]
 N6 -->|포함| N7
 N8["L306 else"]
 N7 -->|포함| N8
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Add` · L272–272

[Drilling.Common/InterLock/CInterLockManager.cs:272–272](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L272-L272)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Add(string, bool, string, string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:367:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| signal | string | None | False /  |
| ready | bool | None | False /  |
| detail | string | None | False /  |
| state | string | None | True / "NOT READY" |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/InterLock/CInterLockManager.cs:279–279](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L279-L279) | Add | False |
| [Drilling.Common/InterLock/CInterLockManager.cs:280–280](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L280-L280) | Add | False |
| [Drilling.Common/InterLock/CInterLockManager.cs:281–281](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L281-L281) | Add | False |
| [Drilling.Common/InterLock/CInterLockManager.cs:287–287](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L287-L287) | Add | False |
| [Drilling.Common/InterLock/CInterLockManager.cs:293–298](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L293-L298) | Add | False |
| [Drilling.Common/InterLock/CInterLockManager.cs:305–305](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L305-L305) | Add | False |
| [Drilling.Common/InterLock/CInterLockManager.cs:311–316](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L311-L316) | Add | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 272 | items.Add | resolved | void System.Collections.Generic.List<Drilling.Common.InterLock.ST_INTERLOCK_ITEM>.Add(Drilling.Common.InterLock.ST_INTERLOCK_ITEM) |
| 272 | new | resolved | Drilling.Common.InterLock.ST_INTERLOCK_ITEM.ST_INTERLOCK_ITEM(string, Drilling.Common.InterLock.EN_INTERLOCK_LEVEL, string, string) · Drilling.Common/InterLock/CInterLockManager.cs:351 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 272 | assignment | 값을 대상에 대입합니다: HeadNo = head |
| 272 | assignment | 값을 대상에 대입합니다: BlocksAutoRun = !ready |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: items.Add(new($"{name} {signal}", ready ? EN_INTERLOCK_LEVEL.Ok : EN_INTERLOCK_LEVEL.Error, ready ? "READY" : state, detail) { HeadNo = head, BlocksAutoRun = !ready }) |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new($"{name} {signal}", ready ? EN_INTERLOCK_LEVEL.Ok : EN_INTERLOCK_LEVEL.Error, ready ? "READY" : state, detail) { HeadNo = head, BlocksAutoRun = !ready } |
| 272 | conditional-expression | 조건에 따라 결과식을 선택합니다: ready ? EN_INTERLOCK_LEVEL.Ok : EN_INTERLOCK_LEVEL.Error |
| 272 | conditional-expression | 조건에 따라 결과식을 선택합니다: ready ? "READY" : state |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Registered` · L273–273

[Drilling.Common/InterLock/CInterLockManager.cs:273–273](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L273-L273)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Registered(Drilling.Common.Interface.EN_EQP_MODULE) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:367:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| module | Drilling.Common.Interface.EN_EQP_MODULE | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/InterLock/CInterLockManager.cs:274–274](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L274-L274) | Registered | False |
| [Drilling.Common/InterLock/CInterLockManager.cs:284–284](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L284-L284) | Registered | False |
| [Drilling.Common/InterLock/CInterLockManager.cs:302–302](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L302-L302) | Registered | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 273 | devices.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_INTERFACE_DATA>.Any<Drilling.Common.Interface.ST_INTERFACE_DATA>(System.Func<Drilling.Common.Interface.ST_INTERFACE_DATA, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: devices.Any(device => device.Device == module && device.Number == head - 1) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadOpticNumber` · L324–328

[Drilling.Common/InterLock/CInterLockManager.cs:324–328](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L324-L328)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.InterLock.CInterLockManager.ReadOpticNumber(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, out double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:367:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| key | string | None | False /  |
| value | double | Out | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/InterLock/CInterLockManager.cs:286–286](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L286-L286) | ReadOpticNumber | False |
| [Drilling.Common/InterLock/CInterLockManager.cs:286–286](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L286-L286) | ReadOpticNumber | False |
| [Drilling.Common/InterLock/CInterLockManager.cs:304–304](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L304-L304) | ReadOpticNumber | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 327 | parameters.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.TryGetValue(string, out string) |
| 327 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 327 | double.IsFinite | resolved | bool double.IsFinite(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 326 | assignment | 값을 대상에 대입합니다: value = 0 |
| 327 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.TryGetValue(key, out var text) |
| 327 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(text, NumberStyles.Float, CultureInfo.InvariantCulture, out value) |
| 327 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(value) |
| 327 | return | 호출자에게 값 또는 제어를 반환합니다: return parameters.TryGetValue(key, out var text) && double.TryParse(text, NumberStyles.Float, CultureInfo.InvariantCulture, out value) && double.IsFinite(value); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NearOpticPosition` · L330–330

[Drilling.Common/InterLock/CInterLockManager.cs:330–330](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L330-L330)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.InterLock.CInterLockManager.NearOpticPosition(double, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:367:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| current | double | None | False /  |
| target | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/InterLock/CInterLockManager.cs:292–292](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L292-L292) | NearOpticPosition | False |
| [Drilling.Common/InterLock/CInterLockManager.cs:292–292](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L292-L292) | NearOpticPosition | False |
| [Drilling.Common/InterLock/CInterLockManager.cs:310–310](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L310-L310) | NearOpticPosition | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 330 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 330 | Math.Abs | resolved | double System.Math.Abs(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 330 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(current) |
| 330 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(current - target) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `None` · L337–337

[Drilling.Common/InterLock/CInterLockManager.cs:337–337](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L337-L337)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.InterLock.EN_INTERLOCK_TARGET.None |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.InterLock.EN_INTERLOCK_TARGET |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:21173:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `AutoRun` · L338–338

[Drilling.Common/InterLock/CInterLockManager.cs:338–338](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L338-L338)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.InterLock.EN_INTERLOCK_TARGET.AutoRun |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.InterLock.EN_INTERLOCK_TARGET |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:21173:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `ManualMove` · L339–339

[Drilling.Common/InterLock/CInterLockManager.cs:339–339](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L339-L339)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.InterLock.EN_INTERLOCK_TARGET.ManualMove |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.InterLock.EN_INTERLOCK_TARGET |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:21173:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `LaserOn` · L340–340

[Drilling.Common/InterLock/CInterLockManager.cs:340–340](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L340-L340)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.InterLock.EN_INTERLOCK_TARGET.LaserOn |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.InterLock.EN_INTERLOCK_TARGET |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:21173:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Ok` · L345–345

[Drilling.Common/InterLock/CInterLockManager.cs:345–345](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L345-L345)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.InterLock.EN_INTERLOCK_LEVEL.Ok |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.InterLock.EN_INTERLOCK_LEVEL |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:21326:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Warn` · L346–346

[Drilling.Common/InterLock/CInterLockManager.cs:346–346](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L346-L346)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.InterLock.EN_INTERLOCK_LEVEL.Warn |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.InterLock.EN_INTERLOCK_LEVEL |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:21326:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Error` · L347–347

[Drilling.Common/InterLock/CInterLockManager.cs:347–347](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L347-L347)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.InterLock.EN_INTERLOCK_LEVEL.Error |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.InterLock.EN_INTERLOCK_LEVEL |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:21326:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Group` · L353–353

[Drilling.Common/InterLock/CInterLockManager.cs:353–353](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L353-L353)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.InterLock.ST_INTERLOCK_ITEM.Group |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:21515:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Group` · L353–353

[Drilling.Common/InterLock/CInterLockManager.cs:353–353](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L353-L353)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.InterLock.ST_INTERLOCK_ITEM.Group.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:21515:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Group` · L353–353

[Drilling.Common/InterLock/CInterLockManager.cs:353–353](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L353-L353)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.InterLock.ST_INTERLOCK_ITEM.Group.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:21515:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `BlocksAutoRun` · L354–354

[Drilling.Common/InterLock/CInterLockManager.cs:354–354](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L354-L354)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.InterLock.ST_INTERLOCK_ITEM.BlocksAutoRun |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:21515:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_BlocksAutoRun` · L354–354

[Drilling.Common/InterLock/CInterLockManager.cs:354–354](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L354-L354)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.InterLock.ST_INTERLOCK_ITEM.BlocksAutoRun.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:21515:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_BlocksAutoRun` · L354–354

[Drilling.Common/InterLock/CInterLockManager.cs:354–354](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L354-L354)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.InterLock.ST_INTERLOCK_ITEM.BlocksAutoRun.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:21515:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `HeadNo` · L355–355

[Drilling.Common/InterLock/CInterLockManager.cs:355–355](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L355-L355)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int? Drilling.Common.InterLock.ST_INTERLOCK_ITEM.HeadNo |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int? |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:21515:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_HeadNo` · L355–355

[Drilling.Common/InterLock/CInterLockManager.cs:355–355](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L355-L355)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int? Drilling.Common.InterLock.ST_INTERLOCK_ITEM.HeadNo.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int? |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:21515:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_HeadNo` · L355–355

[Drilling.Common/InterLock/CInterLockManager.cs:355–355](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/InterLock/CInterLockManager.cs#L355-L355)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.InterLock.ST_INTERLOCK_ITEM.HeadNo.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/InterLock/CInterLockManager.cs:21515:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.Common/InterLock/CInterLockManager.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
