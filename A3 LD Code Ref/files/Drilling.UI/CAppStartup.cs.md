# Drilling.UI/CAppStartup.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9 |
| 원본 SHA256 | 02172ecb456cba4324855551e35a47299667f971fed2890ed2c84382a1e90fd3 |
| 파일 분류 | code |
| 원본 크기/행 | 6,691 bytes / 172 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CAppStartup.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../diagrams/files/5af79c14a0bc4f6e3a47.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CAppStartup | ClassDeclaration | 12–172 | CAppStartup |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| EnvironmentRootVariable | FieldDeclaration | L14–14 | string Drilling.UI.CAppStartup.EnvironmentRootVariable |
| CreateMainViewModel | MethodDeclaration | L16–70 | Drilling.UI.CRootView Drilling.UI.CAppStartup.CreateMainViewModel(string) |
| SelectValue | LocalFunctionStatement | L39–51 | System.Threading.Tasks.Task SelectValue() |
| WriteManagerStartupStatus | MethodDeclaration | L72–120 | int Drilling.UI.CAppStartup.WriteManagerStartupStatus(Drilling.Common.Managers.CManager, string, int) |
| ShouldIncludeItem | LocalFunctionStatement | L75–78 | bool ShouldIncludeItem(Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP) |
| SelectOrder | LocalFunctionStatement | L80–83 | int SelectOrder(Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP) |
| SelectOrder2 | LocalFunctionStatement | L114–117 | int SelectOrder2(Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP) |
| GetConfigRoot | MethodDeclaration | L122–154 | string Drilling.UI.CAppStartup.GetConfigRoot() |
| GetScriptDirectory | MethodDeclaration | L156–171 | string Drilling.UI.CAppStartup.GetScriptDirectory(string, Drilling.File.JHMI.CSettingFile) |
| MatchesItem | LocalFunctionStatement | L159–162 | bool MatchesItem(Drilling.Common.Managers.ST_SYSTEM_PARAMETER) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `EnvironmentRootVariable` · L14–14

[Drilling.UI/CAppStartup.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CAppStartup.cs#L14-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.CAppStartup.EnvironmentRootVariable |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/CAppStartup.cs:281:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 14 | variable-initializer | 변수의 초기값을 지정합니다: EnvironmentRootVariable = "A3_LD_ENV_ROOT" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateMainViewModel` · L16–70

[Drilling.UI/CAppStartup.cs:16–70](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CAppStartup.cs#L16-L70)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.CRootView Drilling.UI.CAppStartup.CreateMainViewModel(string) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | Drilling.UI.CRootView |
| 소속 타입 | source:Drilling.UI/CAppStartup.cs:281:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| configRoot | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CApp.xaml.cs:36–36](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L36-L36) | CAppStartup.CreateMainViewModel | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 18 | new CSettingFile | resolved | Drilling.File.JHMI.CSettingFile.CSettingFile(string) · Drilling.File/JHMI/CSettingFile.cs:14 |
| 19 | new CAutomation1ScriptFile | resolved | Drilling.File.Script.CAutomation1ScriptFile.CAutomation1ScriptFile(string?) · Drilling.File/Script/CAutomation1ScriptFile.cs:27 |
| 19 | GetScriptDirectory | resolved | string Drilling.UI.CAppStartup.GetScriptDirectory(string, Drilling.File.JHMI.CSettingFile) · Drilling.UI/CAppStartup.cs:156 |
| 20 | new CManager | resolved | Drilling.Common.Managers.CManager.CManager(string, Drilling.Common.Managers.CRecipeFileBase, Drilling.Common.Managers.CSettingFileBase, Drilling.Common.Managers.CManualScanFileBase, Drilling.Common.Managers.CInterfaceFileBase, Drilling.Common.Interface.CBETFileBase, Drilling.Common.Motion.CMotorFileBase, Drilling.Common.Interface.CMelsecMapFileBase, Drilling.Common.Product.CProductFileBase, Drilling.Common.Review.CReviewResultFileBase, Drilling.Common.Review.CReviewOffsetFileBase, Drilling.Common.Log.CLogManager, Drilling.Common.Station.CAutomationScriptFileBase, bool?, Drilling.Common.Managers.CConfigStructureFileBase?, Drilling.Common.Alarm.CAlarmListFileBase?) · Drilling.Common/Managers/CManager.cs:50 |
| 22 | new CJhmiRecipeFile | resolved | Drilling.File.JHMI.CJhmiRecipeFile.CJhmiRecipeFile(string) · Drilling.File/JHMI/CJhmiRecipeFile.cs:16 |
| 24 | new CManualScanFile | resolved | Drilling.File.JHMI.CManualScanFile.CManualScanFile(string) · Drilling.File/JHMI/CManualScanFile.cs:11 |
| 25 | new CInterfaceFile | resolved | Drilling.File.JHMI.CInterfaceFile.CInterfaceFile(string) · Drilling.File/JHMI/CInterfaceFile.cs:12 |
| 26 | new CBETFile | resolved | Drilling.File.JHMI.CBETFile.CBETFile(string) · Drilling.File/JHMI/CBETFile.cs:11 |
| 27 | new CMotorFile | resolved | Drilling.File.JHMI.CMotorFile.CMotorFile(string) · Drilling.File/JHMI/CMotorFile.cs:11 |
| 28 | new CMelsecMapFile | resolved | Drilling.File.JHMI.CMelsecMapFile.CMelsecMapFile(string) · Drilling.File/JHMI/CMelsecMapFile.cs:7 |
| 29 | new CProductFile | resolved | Drilling.File.Product.CProductFile.CProductFile(string) · Drilling.File/Product/CProductFile.cs:6 |
| 30 | new CReviewResultFile | resolved | Drilling.File.ReviewResult.CReviewResultFile.CReviewResultFile(string) · Drilling.File/ReviewResult/CReviewResultFile.cs:9 |
| 31 | new CReviewOffsetFile | resolved | Drilling.File.ReviewOffset.CReviewOffsetFile.CReviewOffsetFile(string, System.Func<System.DateTimeOffset>?) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:67 |
| 32 | new CLogManager | resolved | Drilling.Common.Log.CLogManager.CLogManager(string) · Drilling.Common/Log/CLogManager.cs:54 |
| 34 | new CConfigStructureFile | resolved | Drilling.File.JHMI.CConfigStructureFile.CConfigStructureFile(string) · Drilling.File/JHMI/CConfigStructureFile.cs:5 |
| 35 | new CAlarmListFile | resolved | Drilling.File.JHMI.CAlarmListFile.CAlarmListFile(string) · Drilling.File/JHMI/CAlarmListFile.cs:6 |
| 37 | CUiLogService.Configure | resolved | void Drilling.UI.CUiLogService.Configure(Drilling.Common.Log.CLogManager) · Drilling.UI/CUiLogService.cs:17 |
| 37 | manager.Log | resolved | Drilling.Common.Log.CLogManager Drilling.Common.Managers.CManager.Log() · Drilling.Common/Managers/CManager.cs:382 |
| 38 | WriteManagerStartupStatus | resolved | int Drilling.UI.CAppStartup.WriteManagerStartupStatus(Drilling.Common.Managers.CManager, string, int) · Drilling.UI/CAppStartup.cs:72 |
| 53 | Task.Run | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Run(System.Func<System.Threading.Tasks.Task?>) |
| 54 | new CRootView | resolved | Drilling.UI.CRootView.CRootView(Drilling.Common.Managers.CManager, Drilling.Common.Station.CStationManager, Drilling.Common.Interface.CInterfaceManager, Drilling.Common.Motion.CMotionManager, Drilling.Common.Alarm.CAlarmManager, Drilling.Common.InterLock.CInterLockManager, Drilling.Common.Managers.CManualScanFileBase, Drilling.Common.Managers.CRecipeManager, Drilling.Common.Managers.CSettingManager, Drilling.Common.Product.CProductManager, Drilling.Common.Review.CReviewManager, Drilling.Common.Station.CAutomationScriptFileBase) · Drilling.UI/CRootView.cs:141 |
| 56 | manager.Station | resolved | Drilling.Common.Station.CStationManager Drilling.Common.Managers.CManager.Station() · Drilling.Common/Managers/CManager.cs:324 |
| 57 | manager.Interface | resolved | Drilling.Common.Interface.CInterfaceManager Drilling.Common.Managers.CManager.Interface() · Drilling.Common/Managers/CManager.cs:349 |
| 58 | manager.Motion | resolved | Drilling.Common.Motion.CMotionManager Drilling.Common.Managers.CManager.Motion() · Drilling.Common/Managers/CManager.cs:367 |
| 59 | manager.Alarm | resolved | Drilling.Common.Alarm.CAlarmManager Drilling.Common.Managers.CManager.Alarm() · Drilling.Common/Managers/CManager.cs:372 |
| 60 | manager.InterLock | resolved | Drilling.Common.InterLock.CInterLockManager Drilling.Common.Managers.CManager.InterLock() · Drilling.Common/Managers/CManager.cs:377 |
| 61 | manager.ManualScanFile | resolved | Drilling.Common.Managers.CManualScanFileBase Drilling.Common.Managers.CManager.ManualScanFile() · Drilling.Common/Managers/CManager.cs:397 |
| 62 | manager.Recipe | resolved | Drilling.Common.Managers.CRecipeManager Drilling.Common.Managers.CManager.Recipe() · Drilling.Common/Managers/CManager.cs:329 |
| 63 | manager.Setting | resolved | Drilling.Common.Managers.CSettingManager Drilling.Common.Managers.CManager.Setting() · Drilling.Common/Managers/CManager.cs:334 |
| 64 | manager.Product | resolved | Drilling.Common.Product.CProductManager Drilling.Common.Managers.CManager.Product() · Drilling.Common/Managers/CManager.cs:339 |
| 65 | manager.Review | resolved | Drilling.Common.Review.CReviewManager Drilling.Common.Managers.CManager.Review() · Drilling.Common/Managers/CManager.cs:344 |
| 68 | manager.StartBackgroundMonitoring | resolved | void Drilling.Common.Managers.CManager.StartBackgroundMonitoring() · Drilling.Common/Managers/CManager.cs:263 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CSettingFile(configRoot) |
| 18 | local-declaration | 지역 변수를 선언합니다: var settingFile = new CSettingFile(configRoot); |
| 18 | variable-initializer | 변수의 초기값을 지정합니다: settingFile = new CSettingFile(configRoot) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CAutomation1ScriptFile(GetScriptDirectory(configRoot, settingFile)) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetScriptDirectory(configRoot, settingFile) |
| 19 | local-declaration | 지역 변수를 선언합니다: var automationScriptFile = new CAutomation1ScriptFile(GetScriptDirectory(configRoot, settingFile)); |
| 19 | variable-initializer | 변수의 초기값을 지정합니다: automationScriptFile = new CAutomation1ScriptFile(GetScriptDirectory(configRoot, settingFile)) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManager( configRoot, new CJhmiRecipeFile(configRoot), settingFile, new CManualScanFile(configRoot), new CInterfaceFile(configRoot), new CBETFile(configRoot), new CMotorFile(configRoot), new CMelsecMapFile(configRoot… |
| 20 | local-declaration | 지역 변수를 선언합니다: var manager = new CManager( configRoot, new CJhmiRecipeFile(configRoot), settingFile, new CManualScanFile(configRoot), new CInterfaceFile(configRoot), new CBETFile(configRoot), new CMotorFile(configRoot), new CMelsecMapFile(config |
| 20 | variable-initializer | 변수의 초기값을 지정합니다: manager = new CManager( configRoot, new CJhmiRecipeFile(configRoot), settingFile, new CManualScanFile(configRoot), new CInterfaceFile(configRoot), new CBETFile(configRoot), new CMotorFile(configRoot), new CMelsecMapFile(configRoot |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CJhmiRecipeFile(configRoot) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualScanFile(configRoot) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CInterfaceFile(configRoot) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CBETFile(configRoot) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CMotorFile(configRoot) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CMelsecMapFile(configRoot) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CProductFile(configRoot) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CReviewResultFile(configRoot) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CReviewOffsetFile(configRoot) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CLogManager(configRoot) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CConfigStructureFile(configRoot) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CAlarmListFile(configRoot) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CUiLogService.Configure(manager.Log()) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.Log() |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WriteManagerStartupStatus(manager, "MANAGER_STARTUP_SEQUENCE", 0) |
| 38 | local-declaration | 지역 변수를 선언합니다: var lastLoggedStartupOrder = WriteManagerStartupStatus(manager, "MANAGER_STARTUP_SEQUENCE", 0); |
| 38 | variable-initializer | 변수의 초기값을 지정합니다: lastLoggedStartupOrder = WriteManagerStartupStatus(manager, "MANAGER_STARTUP_SEQUENCE", 0) |
| 53 | assignment | 값을 대상에 대입합니다: _ = Task.Run(SelectValue) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(SelectValue) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CRootView( manager, manager.Station(), manager.Interface(), manager.Motion(), manager.Alarm(), manager.InterLock(), manager.ManualScanFile(), manager.Recipe(), manager.Setting(), manager.Product(), manager.Review(), … |
| 54 | local-declaration | 지역 변수를 선언합니다: var rootView = new CRootView( manager, manager.Station(), manager.Interface(), manager.Motion(), manager.Alarm(), manager.InterLock(), manager.ManualScanFile(), manager.Recipe(), manager.Setting(), manager.Product(), manager.Revie |
| 54 | variable-initializer | 변수의 초기값을 지정합니다: rootView = new CRootView( manager, manager.Station(), manager.Interface(), manager.Motion(), manager.Alarm(), manager.InterLock(), manager.ManualScanFile(), manager.Recipe(), manager.Setting(), manager.Product(), manager.Review(), |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.Station() |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.Interface() |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.Motion() |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.Alarm() |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.InterLock() |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.ManualScanFile() |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.Recipe() |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.Setting() |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.Product() |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.Review() |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.StartBackgroundMonitoring() |
| 69 | return | 호출자에게 값 또는 제어를 반환합니다: return rootView; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectValue` · L39–51

[Drilling.UI/CAppStartup.cs:39–51](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CAppStartup.cs#L39-L51)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task SelectValue() |
| 접근/수식자 | Private / async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/CAppStartup.cs:281:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 43 | manager.Initialize | resolved | System.Threading.Tasks.Task Drilling.Common.Managers.CManager.Initialize(System.Threading.CancellationToken) · Drilling.Common/Managers/CManager.cs:208 |
| 44 | WriteManagerStartupStatus | resolved | int Drilling.UI.CAppStartup.WriteManagerStartupStatus(Drilling.Common.Managers.CManager, string, int) · Drilling.UI/CAppStartup.cs:72 |
| 48 | CProgramOpenLog.Write | resolved | void Drilling.Common.Log.CProgramOpenLog.Write(string, System.Exception) · Drilling.Common/Log/CLogManager.cs:1530 |
| 49 | WriteManagerStartupStatus | resolved | int Drilling.UI.CAppStartup.WriteManagerStartupStatus(Drilling.Common.Managers.CManager, string, int) · Drilling.UI/CAppStartup.cs:72 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 41 | try | 예외 처리 범위입니다: try |
| 43 | await | 비동기 완료를 기다립니다: await manager.Initialize() |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.Initialize() |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WriteManagerStartupStatus(manager, "MANAGER_INITIALIZE_SEQUENCE", lastLoggedStartupOrder) |
| 46 | catch | 지정 예외를 처리합니다: catch (Exception exception) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CProgramOpenLog.Write("MANAGER_INITIALIZE_FAILED", exception) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WriteManagerStartupStatus(manager, "MANAGER_INITIALIZE_SEQUENCE", lastLoggedStartupOrder) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SelectValue"]
 N0["L41 try"]
 M -->|포함| N0
 N1["L46 catch"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `WriteManagerStartupStatus` · L72–120

[Drilling.UI/CAppStartup.cs:72–120](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CAppStartup.cs#L72-L120)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.CAppStartup.WriteManagerStartupStatus(Drilling.Common.Managers.CManager, string, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/CAppStartup.cs:281:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| manager | Drilling.Common.Managers.CManager | None | False /  |
| title | string | None | False /  |
| afterOrder | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CAppStartup.cs:38–38](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CAppStartup.cs#L38-L38) | WriteManagerStartupStatus | False |
| [Drilling.UI/CAppStartup.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CAppStartup.cs#L44-L44) | WriteManagerStartupStatus | False |
| [Drilling.UI/CAppStartup.cs:49–49](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CAppStartup.cs#L49-L49) | WriteManagerStartupStatus | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 74 | manager.ConfigStatus | resolved | Drilling.Common.Managers.ST_CONFIG_LOAD_STATUS Drilling.Common.Managers.CManager.ConfigStatus() · Drilling.Common/Managers/CManager.cs:179 |
| 85 | status.StartupSteps.Where(ShouldIncludeItem).OrderBy(SelectOrder).ToArray | resolved | Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP[] System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP>.ToArray<Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP>() |
| 85 | status.StartupSteps.Where(ShouldIncludeItem).OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP> System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP>.OrderBy<Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP, int>(System.Func<Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP, int>) |
| 85 | status.StartupSteps.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP> System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP>.Where<Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP>(System.Func<Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP, bool>) |
| 86 | new StringBuilder | resolved | System.Text.StringBuilder.StringBuilder() |
| 87 | builder.AppendLine | resolved | System.Text.StringBuilder System.Text.StringBuilder.AppendLine(ref System.Text.StringBuilder.AppendInterpolatedStringHandler) |
| 88 | builder.AppendLine | resolved | System.Text.StringBuilder System.Text.StringBuilder.AppendLine(ref System.Text.StringBuilder.AppendInterpolatedStringHandler) |
| 89 | builder.AppendLine | resolved | System.Text.StringBuilder System.Text.StringBuilder.AppendLine(ref System.Text.StringBuilder.AppendInterpolatedStringHandler) |
| 90 | builder.AppendLine | resolved | System.Text.StringBuilder System.Text.StringBuilder.AppendLine(ref System.Text.StringBuilder.AppendInterpolatedStringHandler) |
| 91 | builder.AppendLine | resolved | System.Text.StringBuilder System.Text.StringBuilder.AppendLine(ref System.Text.StringBuilder.AppendInterpolatedStringHandler) |
| 94 | builder.AppendLine | resolved | System.Text.StringBuilder System.Text.StringBuilder.AppendLine(string?) |
| 100 | builder.AppendLine | resolved | System.Text.StringBuilder System.Text.StringBuilder.AppendLine(ref System.Text.StringBuilder.AppendInterpolatedStringHandler) |
| 106 | builder.AppendLine | resolved | System.Text.StringBuilder System.Text.StringBuilder.AppendLine(string?) |
| 109 | builder.AppendLine | resolved | System.Text.StringBuilder System.Text.StringBuilder.AppendLine(ref System.Text.StringBuilder.AppendInterpolatedStringHandler) |
| 113 | CProgramOpenLog.Write | resolved | void Drilling.Common.Log.CProgramOpenLog.Write(string, string) · Drilling.Common/Log/CLogManager.cs:1535 |
| 113 | builder.ToString().TrimEnd | resolved | string string.TrimEnd() |
| 113 | builder.ToString | resolved · 동적 구현 선택 가능 | string System.Text.StringBuilder.ToString() |
| 119 | status.StartupSteps.Max | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP>.Max<Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP>(System.Func<Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP, int>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.ConfigStatus() |
| 74 | local-declaration | 지역 변수를 선언합니다: var status = manager.ConfigStatus(); |
| 74 | variable-initializer | 변수의 초기값을 지정합니다: status = manager.ConfigStatus() |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: status.StartupSteps.Where(ShouldIncludeItem).OrderBy(SelectOrder).ToArray() |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: status.StartupSteps.Where(ShouldIncludeItem).OrderBy(SelectOrder) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: status.StartupSteps.Where(ShouldIncludeItem) |
| 85 | local-declaration | 지역 변수를 선언합니다: var steps = status.StartupSteps.Where(ShouldIncludeItem).OrderBy(SelectOrder).ToArray(); |
| 85 | variable-initializer | 변수의 초기값을 지정합니다: steps = status.StartupSteps.Where(ShouldIncludeItem).OrderBy(SelectOrder).ToArray() |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StringBuilder() |
| 86 | local-declaration | 지역 변수를 선언합니다: var builder = new StringBuilder(); |
| 86 | variable-initializer | 변수의 초기값을 지정합니다: builder = new StringBuilder() |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: builder.AppendLine($"ConfigRoot={status.ConfigRoot}") |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: builder.AppendLine($"InterfaceCount={status.InterfaceCount}") |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: builder.AppendLine($"MotorCount={status.MotorCount}") |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: builder.AppendLine($"MelsecMapCount={status.MelsecMapCount}") |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: builder.AppendLine($"ActiveProductLoaded={status.ActiveProductLoaded}") |
| 92 | if | 조건에 따라 분기합니다: if (steps.Length == 0) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: builder.AppendLine("No additional manager startup step.") |
| 96 | else | 앞 조건이 거짓인 경로입니다: else |
| 98 | foreach | 컬렉션 요소를 순회합니다: foreach (var step in steps) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: builder.AppendLine($"{step.Order:00} &#124; {step.Result} &#124; {step.StepName} &#124; {step.Message}") |
| 104 | if | 조건에 따라 분기합니다: if (status.StartupMessages.Count > 0) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: builder.AppendLine("StartupMessages:") |
| 107 | foreach | 컬렉션 요소를 순회합니다: foreach (var message in status.StartupMessages) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: builder.AppendLine($"- {message}") |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CProgramOpenLog.Write(title, builder.ToString().TrimEnd()) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: builder.ToString().TrimEnd() |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: builder.ToString() |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: status.StartupSteps.Max(SelectOrder2) |
| 119 | conditional-expression | 조건에 따라 결과식을 선택합니다: status.StartupSteps.Count == 0 ? afterOrder : status.StartupSteps.Max(SelectOrder2) |
| 119 | return | 호출자에게 값 또는 제어를 반환합니다: return status.StartupSteps.Count == 0 ? afterOrder : status.StartupSteps.Max(SelectOrder2); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["WriteManagerStartupStatus"]
 N0["L92 if"]
 M -->|포함| N0
 N1["L96 else"]
 N0 -->|포함| N1
 N2["L98 foreach"]
 N1 -->|포함| N2
 N3["L104 if"]
 M -->|포함| N3
 N4["L107 foreach"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ShouldIncludeItem` · L75–78

[Drilling.UI/CAppStartup.cs:75–78](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CAppStartup.cs#L75-L78)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool ShouldIncludeItem(Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/CAppStartup.cs:281:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| step | Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 77 | return | 호출자에게 값 또는 제어를 반환합니다: return step.Order > afterOrder; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectOrder` · L80–83

[Drilling.UI/CAppStartup.cs:80–83](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CAppStartup.cs#L80-L83)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int SelectOrder(Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/CAppStartup.cs:281:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| step | Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 82 | return | 호출자에게 값 또는 제어를 반환합니다: return step.Order; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectOrder2` · L114–117

[Drilling.UI/CAppStartup.cs:114–117](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CAppStartup.cs#L114-L117)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int SelectOrder2(Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/CAppStartup.cs:281:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| step | Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 116 | return | 호출자에게 값 또는 제어를 반환합니다: return step.Order; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetConfigRoot` · L122–154

[Drilling.UI/CAppStartup.cs:122–154](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CAppStartup.cs#L122-L154)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.CAppStartup.GetConfigRoot() |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/CAppStartup.cs:281:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CApp.xaml.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CApp.xaml.cs#L31-L31) | CAppStartup.GetConfigRoot | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 124 | Environment.GetEnvironmentVariable | resolved | string? System.Environment.GetEnvironmentVariable(string) |
| 124 | .Trim | resolved | string string.Trim() |
| 125 | string.IsNullOrEmpty | resolved | bool string.IsNullOrEmpty(string?) |
| 127 | Path.IsPathFullyQualified | resolved | bool System.IO.Path.IsPathFullyQualified(string) |
| 129 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 132 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 132 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 133 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 134 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 136 | new FileNotFoundException | resolved | System.IO.FileNotFoundException.FileNotFoundException(string?, string?) |
| 142 | new DirectoryInfo | resolved | System.IO.DirectoryInfo.DirectoryInfo(string) |
| 145 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 145 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 147 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 153 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Environment.GetEnvironmentVariable(EnvironmentRootVariable) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Trim() |
| 124 | local-declaration | 지역 변수를 선언합니다: var configuredRoot = Environment.GetEnvironmentVariable(EnvironmentRootVariable)?.Trim(); |
| 124 | variable-initializer | 변수의 초기값을 지정합니다: configuredRoot = Environment.GetEnvironmentVariable(EnvironmentRootVariable)?.Trim() |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrEmpty(configuredRoot) |
| 125 | if | 조건에 따라 분기합니다: if (!string.IsNullOrEmpty(configuredRoot)) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.IsPathFullyQualified(configuredRoot) |
| 127 | if | 조건에 따라 분기합니다: if (!Path.IsPathFullyQualified(configuredRoot)) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"{EnvironmentRootVariable} must be an absolute path: {configuredRoot}") |
| 129 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"{EnvironmentRootVariable} must be an absolute path: {configuredRoot}"); |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(Path.GetFullPath(configuredRoot), "Config") |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(configuredRoot) |
| 132 | local-declaration | 지역 변수를 선언합니다: var configRoot = Path.Combine(Path.GetFullPath(configuredRoot), "Config"); |
| 132 | variable-initializer | 변수의 초기값을 지정합니다: configRoot = Path.Combine(Path.GetFullPath(configuredRoot), "Config") |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(configRoot, "JHMI_SETTING.csv") |
| 133 | local-declaration | 지역 변수를 선언합니다: var settingFile = Path.Combine(configRoot, "JHMI_SETTING.csv"); |
| 133 | variable-initializer | 변수의 초기값을 지정합니다: settingFile = Path.Combine(configRoot, "JHMI_SETTING.csv") |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(settingFile) |
| 134 | if | 조건에 따라 분기합니다: if (!System.IO.File.Exists(settingFile)) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FileNotFoundException($"{EnvironmentRootVariable}: required configuration file was not found: {settingFile}", settingFile) |
| 136 | throw | 예외를 발생/전달합니다: throw new FileNotFoundException($"{EnvironmentRootVariable}: required configuration file was not found: {settingFile}", settingFile); |
| 139 | return | 호출자에게 값 또는 제어를 반환합니다: return configRoot; |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DirectoryInfo(AppContext.BaseDirectory) |
| 142 | local-declaration | 지역 변수를 선언합니다: var directory = new DirectoryInfo(AppContext.BaseDirectory); |
| 142 | variable-initializer | 변수의 초기값을 지정합니다: directory = new DirectoryInfo(AppContext.BaseDirectory) |
| 143 | while | 조건을 먼저 확인하며 반복합니다: while (directory is not null) |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(Path.Combine(directory.FullName, "Drilling.sln")) |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory.FullName, "Drilling.sln") |
| 145 | if | 조건에 따라 분기합니다: if (System.IO.File.Exists(Path.Combine(directory.FullName, "Drilling.sln"))) |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory.FullName, "Config") |
| 147 | return | 호출자에게 값 또는 제어를 반환합니다: return Path.Combine(directory.FullName, "Config"); |
| 150 | assignment | 값을 대상에 대입합니다: directory = directory.Parent |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(Environment.CurrentDirectory, "Config") |
| 153 | return | 호출자에게 값 또는 제어를 반환합니다: return Path.Combine(Environment.CurrentDirectory, "Config"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetConfigRoot"]
 N0["L125 if"]
 M -->|포함| N0
 N1["L127 if"]
 N0 -->|포함| N1
 N2["L134 if"]
 N0 -->|포함| N2
 N3["L143 while"]
 M -->|포함| N3
 N4["L145 if"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetScriptDirectory` · L156–171

[Drilling.UI/CAppStartup.cs:156–171](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CAppStartup.cs#L156-L171)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.CAppStartup.GetScriptDirectory(string, Drilling.File.JHMI.CSettingFile) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/CAppStartup.cs:281:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| configRoot | string | None | False /  |
| settingFile | Drilling.File.JHMI.CSettingFile | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CAppStartup.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CAppStartup.cs#L19-L19) | GetScriptDirectory | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 158 | Directory.GetParent | resolved | System.IO.DirectoryInfo? System.IO.Directory.GetParent(string) |
| 164 | settingFile.Load(EN_SETTING_TAB.Option).FirstOrDefault | resolved | Drilling.Common.Managers.ST_SYSTEM_PARAMETER? System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>.FirstOrDefault<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>(System.Func<Drilling.Common.Managers.ST_SYSTEM_PARAMETER, bool>) |
| 164 | settingFile.Load | candidate | OverloadResolutionFailure |
| 165 | string.IsNullOrWhiteSpace | candidate | OverloadResolutionFailure |
| 167 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 170 | Path.IsPathRooted | candidate | OverloadResolutionFailure |
| 170 | Path.GetFullPath | candidate | OverloadResolutionFailure |
| 170 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 170 | Path.Combine | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetParent(configRoot) |
| 158 | local-declaration | 지역 변수를 선언합니다: var projectRoot = Directory.GetParent(configRoot)?.FullName ?? configRoot; |
| 158 | variable-initializer | 변수의 초기값을 지정합니다: projectRoot = Directory.GetParent(configRoot)?.FullName ?? configRoot |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: settingFile.Load(EN_SETTING_TAB.Option).FirstOrDefault(MatchesItem) |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: settingFile.Load(EN_SETTING_TAB.Option) |
| 164 | local-declaration | 지역 변수를 선언합니다: var scriptPath = settingFile.Load(EN_SETTING_TAB.Option).FirstOrDefault(MatchesItem)?.Value; |
| 164 | variable-initializer | 변수의 초기값을 지정합니다: scriptPath = settingFile.Load(EN_SETTING_TAB.Option).FirstOrDefault(MatchesItem)?.Value |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(scriptPath) |
| 165 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(scriptPath)) |
| 167 | assignment | 값을 대상에 대입합니다: scriptPath = Path.Combine("Data", "Script") |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine("Data", "Script") |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.IsPathRooted(scriptPath) |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(scriptPath) |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(Path.Combine(projectRoot, scriptPath)) |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(projectRoot, scriptPath) |
| 170 | conditional-expression | 조건에 따라 결과식을 선택합니다: Path.IsPathRooted(scriptPath) ? Path.GetFullPath(scriptPath) : Path.GetFullPath(Path.Combine(projectRoot, scriptPath)) |
| 170 | return | 호출자에게 값 또는 제어를 반환합니다: return Path.IsPathRooted(scriptPath) ? Path.GetFullPath(scriptPath) : Path.GetFullPath(Path.Combine(projectRoot, scriptPath)); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetScriptDirectory"]
 N0["L165 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `MatchesItem` · L159–162

[Drilling.UI/CAppStartup.cs:159–162](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/CAppStartup.cs#L159-L162)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool MatchesItem(Drilling.Common.Managers.ST_SYSTEM_PARAMETER) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/CAppStartup.cs:281:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameter | Drilling.Common.Managers.ST_SYSTEM_PARAMETER | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 161 | parameter.Key.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 161 | parameter.Name.Equals | resolved | bool string.Equals(string?, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameter.Key.Equals("LocalScriptPath", StringComparison.OrdinalIgnoreCase) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameter.Name.Equals("LocalScriptPath", StringComparison.OrdinalIgnoreCase) |
| 161 | return | 호출자에게 값 또는 제어를 반환합니다: return parameter.Key.Equals("LocalScriptPath", StringComparison.OrdinalIgnoreCase) &#124;&#124; parameter.Name.Equals("LocalScriptPath", StringComparison.OrdinalIgnoreCase); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../annotated/Drilling.UI/CAppStartup.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
