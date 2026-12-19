# Drilling.UI/CAppStartup.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | f5126ea4caf51660a4c20e40aceaacddb32e705d |
| 원본 SHA256 | 83d81b8c83fb2cd11d58811131ed2f82d4985501db00ae6ab5266d200d9d26e7 |
| 파일 분류 | code |
| 원본 크기/행 | 9,823 bytes / 214 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CAppStartup.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../diagrams/files/5af79c14a0bc4f6e3a47.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CAppStartup | ClassDeclaration | 14–214 | CAppStartup |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| EnvironmentRootVariable | FieldDeclaration | L16–16 | string Drilling.UI.CAppStartup.EnvironmentRootVariable |
| CreateMainViewModel | MethodDeclaration | L18–19 | Drilling.UI.CRootView Drilling.UI.CAppStartup.CreateMainViewModel(string) |
| CreateRoot | MethodDeclaration | L21–111 | Drilling.UI.CRootView Drilling.UI.CAppStartup.CreateRoot(string, Drilling.UI.CStartupProgress?) |
| StartupIssues | LocalFunctionStatement | L57–59 | string StartupIssues(int) |
| InitializeDevices | LocalFunctionStatement | L63–88 | System.Threading.Tasks.Task InitializeDevices() |
| WriteManagerStartupStatus | MethodDeclaration | L113–161 | int Drilling.UI.CAppStartup.WriteManagerStartupStatus(Drilling.Common.Managers.CManager, string, int) |
| ShouldIncludeItem | LocalFunctionStatement | L116–119 | bool ShouldIncludeItem(Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP) |
| SelectOrder | LocalFunctionStatement | L121–124 | int SelectOrder(Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP) |
| SelectOrder2 | LocalFunctionStatement | L155–158 | int SelectOrder2(Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP) |
| GetConfigRoot | MethodDeclaration | L163–196 | string Drilling.UI.CAppStartup.GetConfigRoot() |
| GetScriptDirectory | MethodDeclaration | L198–213 | string Drilling.UI.CAppStartup.GetScriptDirectory(string, Drilling.File.JHMI.CSettingFile) |
| MatchesItem | LocalFunctionStatement | L201–204 | bool MatchesItem(Drilling.Common.Managers.ST_SYSTEM_PARAMETER) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `EnvironmentRootVariable` · L16–16

[Drilling.UI/CAppStartup.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CAppStartup.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.CAppStartup.EnvironmentRootVariable |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/CAppStartup.cs:342:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: EnvironmentRootVariable = "A3_LD_ENV_ROOT" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateMainViewModel` · L18–19

[Drilling.UI/CAppStartup.cs:18–19](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CAppStartup.cs#L18-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.CRootView Drilling.UI.CAppStartup.CreateMainViewModel(string) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | Drilling.UI.CRootView |
| 소속 타입 | source:Drilling.UI/CAppStartup.cs:342:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| configRoot | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 19 | CreateRoot | resolved | Drilling.UI.CRootView Drilling.UI.CAppStartup.CreateRoot(string, Drilling.UI.CStartupProgress?) · Drilling.UI/CAppStartup.cs:21 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateRoot(configRoot, null) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateRoot` · L21–111

[Drilling.UI/CAppStartup.cs:21–111](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CAppStartup.cs#L21-L111)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.CRootView Drilling.UI.CAppStartup.CreateRoot(string, Drilling.UI.CStartupProgress?) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | Drilling.UI.CRootView |
| 소속 타입 | source:Drilling.UI/CAppStartup.cs:342:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| configRoot | string | None | False /  |
| startup | Drilling.UI.CStartupProgress? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CApp.xaml.cs:45–45](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L45-L45) | CAppStartup.CreateRoot | False |
| [Drilling.UI/CAppStartup.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CAppStartup.cs#L19-L19) | CreateRoot | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 23 | .Begin | resolved | void Drilling.UI.CStartupProgress.Begin(Drilling.UI.EN_STARTUP_STAGE, string) · Drilling.UI/CStartupProgress.cs:60 |
| 24 | new CSettingFile | resolved | Drilling.File.JHMI.CSettingFile.CSettingFile(string) · Drilling.File/JHMI/CSettingFile.cs:14 |
| 25 | new CConfigStructureFile | resolved | Drilling.File.JHMI.CConfigStructureFile.CConfigStructureFile(string) · Drilling.File/JHMI/CConfigStructureFile.cs:5 |
| 26 | new CAutomation1ScriptFile | resolved | Drilling.File.Script.CAutomation1ScriptFile.CAutomation1ScriptFile(string?) · Drilling.File/Script/CAutomation1ScriptFile.cs:30 |
| 26 | GetScriptDirectory | resolved | string Drilling.UI.CAppStartup.GetScriptDirectory(string, Drilling.File.JHMI.CSettingFile) · Drilling.UI/CAppStartup.cs:198 |
| 27 | new CManager | resolved | Drilling.Common.Managers.CManager.CManager(string, Drilling.Common.Managers.CRecipeFileBase, Drilling.Common.Managers.CSettingFileBase, Drilling.Common.Managers.CManualScanFileBase, Drilling.Common.Managers.CInterfaceFileBase, Drilling.Common.Interface.CBETFileBase, Drilling.Common.Motion.CMotorFileBase, Drilling.Common.Interface.CMelsecMapFileBase, Drilling.Common.Product.CProductFileBase, Drilling.Common.Review.CReviewResultFileBase, Drilling.Common.Review.CReviewOffsetFileBase, Drilling.Common.Log.CLogManager, Drilling.Common.Station.CAutomationScriptFileBase, bool?, Drilling.Common.Managers.CConfigStructureFileBase?, Drilling.Common.Alarm.CAlarmListFileBase?) · Drilling.Common/Managers/CManager.cs:50 |
| 29 | new CJhmiRecipeFile | resolved | Drilling.File.JHMI.CJhmiRecipeFile.CJhmiRecipeFile(string) · Drilling.File/JHMI/CJhmiRecipeFile.cs:16 |
| 31 | new CManualScanFile | resolved | Drilling.File.JHMI.CManualScanFile.CManualScanFile(string) · Drilling.File/JHMI/CManualScanFile.cs:11 |
| 32 | new CInterfaceFile | resolved | Drilling.File.JHMI.CInterfaceFile.CInterfaceFile(string) · Drilling.File/JHMI/CInterfaceFile.cs:12 |
| 33 | new CBETFile | resolved | Drilling.File.JHMI.CBETFile.CBETFile(string) · Drilling.File/JHMI/CBETFile.cs:11 |
| 34 | new CMotorFile | resolved | Drilling.File.JHMI.CMotorFile.CMotorFile(string) · Drilling.File/JHMI/CMotorFile.cs:11 |
| 35 | new CMelsecMapFile | resolved | Drilling.File.JHMI.CMelsecMapFile.CMelsecMapFile(string) · Drilling.File/JHMI/CMelsecMapFile.cs:7 |
| 36 | new CProductFile | resolved | Drilling.File.Product.CProductFile.CProductFile(string) · Drilling.File/Product/CProductFile.cs:6 |
| 37 | new CReviewResultFile | resolved | Drilling.File.ReviewResult.CReviewResultFile.CReviewResultFile(string) · Drilling.File/ReviewResult/CReviewResultFile.cs:9 |
| 38 | new CReviewOffsetFile | resolved | Drilling.File.ReviewOffset.CReviewOffsetFile.CReviewOffsetFile(string, System.Func<System.DateTimeOffset>?) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:67 |
| 39 | new CLogManager | resolved | Drilling.Common.Log.CLogManager.CLogManager(string) · Drilling.Common/Log/CLogManager.cs:54 |
| 42 | new CAlarmListFile | resolved | Drilling.File.JHMI.CAlarmListFile.CAlarmListFile(string) · Drilling.File/JHMI/CAlarmListFile.cs:6 |
| 44 | CUiLogService.Configure | resolved | void Drilling.UI.CUiLogService.Configure(Drilling.Common.Log.CLogManager) · Drilling.UI/CUiLogService.cs:17 |
| 44 | manager.Log | resolved | Drilling.Common.Log.CLogManager Drilling.Common.Managers.CManager.Log() · Drilling.Common/Managers/CManager.cs:384 |
| 45 | WriteManagerStartupStatus | resolved | int Drilling.UI.CAppStartup.WriteManagerStartupStatus(Drilling.Common.Managers.CManager, string, int) · Drilling.UI/CAppStartup.cs:113 |
| 47 | configFiles.LastValidation.Where(file => file.Required && !file.IsValid).ToArray | resolved | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS[] System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_CONFIG_FILE_STATUS>.ToArray<Drilling.Common.Managers.ST_CONFIG_FILE_STATUS>() |
| 47 | configFiles.LastValidation.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_CONFIG_FILE_STATUS> System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_CONFIG_FILE_STATUS>.Where<Drilling.Common.Managers.ST_CONFIG_FILE_STATUS>(System.Func<Drilling.Common.Managers.ST_CONFIG_FILE_STATUS, bool>) |
| 49 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 50 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 50 | invalid.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_CONFIG_FILE_STATUS>.Select<Drilling.Common.Managers.ST_CONFIG_FILE_STATUS, string>(System.Func<Drilling.Common.Managers.ST_CONFIG_FILE_STATUS, string>) |
| 51 | Path.GetFileName | resolved | string? System.IO.Path.GetFileName(string?) |
| 52 | Path.GetFileName | resolved | string? System.IO.Path.GetFileName(string?) |
| 53 | manager.StartupSteps.Where(s => s.Result == EN_MANAGER_STARTUP_RESULT.Failed).ToArray | resolved | Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP[] System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP>.ToArray<Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP>() |
| 53 | manager.StartupSteps.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP> System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP>.Where<Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP>(System.Func<Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP, bool>) |
| 55 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 56 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 56 | failures.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP>.Select<Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP, string>(System.Func<Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP, string>) |
| 60 | StartupIssues | resolved | string StartupIssues(int) · Drilling.UI/CAppStartup.cs:57 |
| 61 | .Complete | resolved | void Drilling.UI.CStartupProgress.Complete(Drilling.UI.EN_STARTUP_STAGE, string, bool) · Drilling.UI/CStartupProgress.cs:67 |
| 62 | .Begin | resolved | void Drilling.UI.CStartupProgress.Begin(Drilling.UI.EN_STARTUP_STAGE, string) · Drilling.UI/CStartupProgress.cs:60 |
| 91 | Task.Run | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Run(System.Func<System.Threading.Tasks.Task?>) |
| 92 | .Complete | resolved | void Drilling.UI.CStartupProgress.Complete(Drilling.UI.EN_STARTUP_STAGE, string, bool) · Drilling.UI/CStartupProgress.cs:67 |
| 93 | .Begin | resolved | void Drilling.UI.CStartupProgress.Begin(Drilling.UI.EN_STARTUP_STAGE, string) · Drilling.UI/CStartupProgress.cs:60 |
| 94 | new CRootView | resolved | Drilling.UI.CRootView.CRootView(Drilling.Common.Managers.CManager, Drilling.Common.Station.CStationManager, Drilling.Common.Interface.CInterfaceManager, Drilling.Common.Motion.CMotionManager, Drilling.Common.Alarm.CAlarmManager, Drilling.Common.InterLock.CInterLockManager, Drilling.Common.Managers.CManualScanFileBase, Drilling.Common.Managers.CRecipeManager, Drilling.Common.Managers.CSettingManager, Drilling.Common.Product.CProductManager, Drilling.Common.Review.CReviewManager, Drilling.Common.Station.CAutomationScriptFileBase, Drilling.UI.CStartupProgress?) · Drilling.UI/CRootView.cs:162 |
| 96 | manager.Station | resolved | Drilling.Common.Station.CStationManager Drilling.Common.Managers.CManager.Station() · Drilling.Common/Managers/CManager.cs:326 |
| 97 | manager.Interface | resolved | Drilling.Common.Interface.CInterfaceManager Drilling.Common.Managers.CManager.Interface() · Drilling.Common/Managers/CManager.cs:351 |
| 98 | manager.Motion | resolved | Drilling.Common.Motion.CMotionManager Drilling.Common.Managers.CManager.Motion() · Drilling.Common/Managers/CManager.cs:369 |
| 99 | manager.Alarm | resolved | Drilling.Common.Alarm.CAlarmManager Drilling.Common.Managers.CManager.Alarm() · Drilling.Common/Managers/CManager.cs:374 |
| 100 | manager.InterLock | resolved | Drilling.Common.InterLock.CInterLockManager Drilling.Common.Managers.CManager.InterLock() · Drilling.Common/Managers/CManager.cs:379 |
| 101 | manager.ManualScanFile | resolved | Drilling.Common.Managers.CManualScanFileBase Drilling.Common.Managers.CManager.ManualScanFile() · Drilling.Common/Managers/CManager.cs:399 |
| 102 | manager.Recipe | resolved | Drilling.Common.Managers.CRecipeManager Drilling.Common.Managers.CManager.Recipe() · Drilling.Common/Managers/CManager.cs:331 |
| 103 | manager.Setting | resolved | Drilling.Common.Managers.CSettingManager Drilling.Common.Managers.CManager.Setting() · Drilling.Common/Managers/CManager.cs:336 |
| 104 | manager.Product | resolved | Drilling.Common.Product.CProductManager Drilling.Common.Managers.CManager.Product() · Drilling.Common/Managers/CManager.cs:341 |
| 105 | manager.Review | resolved | Drilling.Common.Review.CReviewManager Drilling.Common.Managers.CManager.Review() · Drilling.Common/Managers/CManager.cs:346 |
| 109 | manager.StartBackgroundMonitoring | resolved | void Drilling.Common.Managers.CManager.StartBackgroundMonitoring() · Drilling.Common/Managers/CManager.cs:265 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Begin(EN_STARTUP_STAGE.Managers, "설정과 장비 정보를 읽고 있습니다.") |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CSettingFile(configRoot) |
| 24 | local-declaration | 지역 변수를 선언합니다: var settingFile = new CSettingFile(configRoot); |
| 24 | variable-initializer | 변수의 초기값을 지정합니다: settingFile = new CSettingFile(configRoot) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CConfigStructureFile(configRoot) |
| 25 | local-declaration | 지역 변수를 선언합니다: var configFiles = new CConfigStructureFile(configRoot); |
| 25 | variable-initializer | 변수의 초기값을 지정합니다: configFiles = new CConfigStructureFile(configRoot) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CAutomation1ScriptFile(GetScriptDirectory(configRoot, settingFile)) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetScriptDirectory(configRoot, settingFile) |
| 26 | local-declaration | 지역 변수를 선언합니다: var automationScriptFile = new CAutomation1ScriptFile(GetScriptDirectory(configRoot, settingFile)); |
| 26 | variable-initializer | 변수의 초기값을 지정합니다: automationScriptFile = new CAutomation1ScriptFile(GetScriptDirectory(configRoot, settingFile)) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManager( configRoot, new CJhmiRecipeFile(configRoot), settingFile, new CManualScanFile(configRoot), new CInterfaceFile(configRoot), new CBETFile(configRoot), new CMotorFile(configRoot), new CMelsecMapFile(configRoot… |
| 27 | local-declaration | 지역 변수를 선언합니다: var manager = new CManager( configRoot, new CJhmiRecipeFile(configRoot), settingFile, new CManualScanFile(configRoot), new CInterfaceFile(configRoot), new CBETFile(configRoot), new CMotorFile(configRoot), new CMelsecMapFile(config |
| 27 | variable-initializer | 변수의 초기값을 지정합니다: manager = new CManager( configRoot, new CJhmiRecipeFile(configRoot), settingFile, new CManualScanFile(configRoot), new CInterfaceFile(configRoot), new CBETFile(configRoot), new CMotorFile(configRoot), new CMelsecMapFile(configRoot |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CJhmiRecipeFile(configRoot) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualScanFile(configRoot) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CInterfaceFile(configRoot) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CBETFile(configRoot) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CMotorFile(configRoot) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CMelsecMapFile(configRoot) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CProductFile(configRoot) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CReviewResultFile(configRoot) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CReviewOffsetFile(configRoot) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CLogManager(configRoot) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CAlarmListFile(configRoot) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CUiLogService.Configure(manager.Log()) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.Log() |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WriteManagerStartupStatus(manager, "MANAGER_STARTUP_SEQUENCE", 0) |
| 45 | local-declaration | 지역 변수를 선언합니다: var lastLoggedStartupOrder = WriteManagerStartupStatus(manager, "MANAGER_STARTUP_SEQUENCE", 0); |
| 45 | variable-initializer | 변수의 초기값을 지정합니다: lastLoggedStartupOrder = WriteManagerStartupStatus(manager, "MANAGER_STARTUP_SEQUENCE", 0) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: configFiles.LastValidation.Where(file => file.Required && !file.IsValid).ToArray() |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: configFiles.LastValidation.Where(file => file.Required && !file.IsValid) |
| 47 | local-declaration | 지역 변수를 선언합니다: var invalid = configFiles.LastValidation.Where(file => file.Required && !file.IsValid).ToArray(); |
| 47 | variable-initializer | 변수의 초기값을 지정합니다: invalid = configFiles.LastValidation.Where(file => file.Required && !file.IsValid).ToArray() |
| 48 | if | 조건에 따라 분기합니다: if (invalid.Length > 0) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"필수 설정을 확인해 주세요.\n{configRoot}\n\n" + string.Join("\n", invalid.Select(file => !file.Exists ? $"• {Path.GetFileName(file.Path)} — 파일을 찾을 수 없습니다." : $"• {Path.GetFileName(file.Path)} — 형식 또는 읽기 오… |
| 49 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"필수 설정을 확인해 주세요.\n{configRoot}\n\n" + string.Join("\n", invalid.Select(file => !file.Exists ? $"• {Path.GetFileName(file.Path)} — 파일을 찾을 수 없습니다." : $"• {Path.GetFileName(file.Path)} — 형식 또는 읽기 오류\n  |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("\n", invalid.Select(file => !file.Exists ? $"• {Path.GetFileName(file.Path)} — 파일을 찾을 수 없습니다." : $"• {Path.GetFileName(file.Path)} — 형식 또는 읽기 오류\n {file.Message}")) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: invalid.Select(file => !file.Exists ? $"• {Path.GetFileName(file.Path)} — 파일을 찾을 수 없습니다." : $"• {Path.GetFileName(file.Path)} — 형식 또는 읽기 오류\n {file.Message}") |
| 50 | conditional-expression | 조건에 따라 결과식을 선택합니다: !file.Exists ? $"• {Path.GetFileName(file.Path)} — 파일을 찾을 수 없습니다." : $"• {Path.GetFileName(file.Path)} — 형식 또는 읽기 오류\n {file.Message}" |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(file.Path) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(file.Path) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.StartupSteps.Where(s => s.Result == EN_MANAGER_STARTUP_RESULT.Failed).ToArray() |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.StartupSteps.Where(s => s.Result == EN_MANAGER_STARTUP_RESULT.Failed) |
| 53 | local-declaration | 지역 변수를 선언합니다: var failures = manager.StartupSteps.Where(s => s.Result == EN_MANAGER_STARTUP_RESULT.Failed).ToArray(); |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: failures = manager.StartupSteps.Where(s => s.Result == EN_MANAGER_STARTUP_RESULT.Failed).ToArray() |
| 54 | if | 조건에 따라 분기합니다: if (failures.Length > 0) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("필수 설정 또는 초기 데이터를 불러오지 못했습니다.\n" + string.Join("\n", failures.Select(s => $"• {s.StepName} {s.Message}"))) |
| 55 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("필수 설정 또는 초기 데이터를 불러오지 못했습니다.\n" + string.Join("\n", failures.Select(s => $"• {s.StepName} {s.Message}"))); |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("\n", failures.Select(s => $"• {s.StepName} {s.Message}")) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: failures.Select(s => $"• {s.StepName} {s.Message}") |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StartupIssues(0) |
| 60 | local-declaration | 지역 변수를 선언합니다: var managerIssues = StartupIssues(0); |
| 60 | variable-initializer | 변수의 초기값을 지정합니다: managerIssues = StartupIssues(0) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Complete(EN_STARTUP_STAGE.Managers, managerIssues, managerIssues.Length > 0) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Begin(EN_STARTUP_STAGE.Devices, "백그라운드에서 장비 초기화를 시작합니다.") |
| 91 | assignment | 값을 대상에 대입합니다: _ = Task.Run(InitializeDevices) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(InitializeDevices) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Complete(EN_STARTUP_STAGE.Devices, "장비 초기화를 백그라운드에서 시작했습니다.") |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Begin(EN_STARTUP_STAGE.Menus, "메뉴와 화면 조작 항목을 생성하고 있습니다.") |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CRootView( manager, manager.Station(), manager.Interface(), manager.Motion(), manager.Alarm(), manager.InterLock(), manager.ManualScanFile(), manager.Recipe(), manager.Setting(), manager.Product(), manager.Review(), … |
| 94 | local-declaration | 지역 변수를 선언합니다: var rootView = new CRootView( manager, manager.Station(), manager.Interface(), manager.Motion(), manager.Alarm(), manager.InterLock(), manager.ManualScanFile(), manager.Recipe(), manager.Setting(), manager.Product(), manager.Revie |
| 94 | variable-initializer | 변수의 초기값을 지정합니다: rootView = new CRootView( manager, manager.Station(), manager.Interface(), manager.Motion(), manager.Alarm(), manager.InterLock(), manager.ManualScanFile(), manager.Recipe(), manager.Setting(), manager.Product(), manager.Review(), |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.Station() |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.Interface() |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.Motion() |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.Alarm() |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.InterLock() |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.ManualScanFile() |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.Recipe() |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.Setting() |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.Product() |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.Review() |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.StartBackgroundMonitoring() |
| 110 | return | 호출자에게 값 또는 제어를 반환합니다: return rootView; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CreateRoot"]
 N0["L48 if"]
 M -->|포함| N0
 N1["L54 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `StartupIssues` · L57–59

[Drilling.UI/CAppStartup.cs:57–59](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CAppStartup.cs#L57-L59)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string StartupIssues(int) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/CAppStartup.cs:342:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| afterOrder | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CAppStartup.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CAppStartup.cs#L60-L60) | StartupIssues | False |
| [Drilling.UI/CAppStartup.cs:70–70](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CAppStartup.cs#L70-L70) | StartupIssues | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 57 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 57 | manager.StartupSteps .Where(s => s.Order > afterOrder && s.Result != EN_MANAGER_STARTUP_RESULT.Ready) .Select(s => s.StepName).Distinct | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Distinct<string>() |
| 57 | manager.StartupSteps .Where(s => s.Order > afterOrder && s.Result != EN_MANAGER_STARTUP_RESULT.Ready) .Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP>.Select<Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP, string>(System.Func<Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP, string>) |
| 57 | manager.StartupSteps .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP> System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP>.Where<Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP>(System.Func<Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.StartupSteps .Where(s => s.Order > afterOrder && s.Result != EN_MANAGER_STARTUP_RESULT.Ready) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(", ", manager.StartupSteps .Where(s => s.Order > afterOrder && s.Result != EN_MANAGER_STARTUP_RESULT.Ready) .Select(s => s.StepName).Distinct()) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.StartupSteps .Where(s => s.Order > afterOrder && s.Result != EN_MANAGER_STARTUP_RESULT.Ready) .Select(s => s.StepName).Distinct() |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.StartupSteps .Where(s => s.Order > afterOrder && s.Result != EN_MANAGER_STARTUP_RESULT.Ready) .Select(s => s.StepName) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `InitializeDevices` · L63–88

[Drilling.UI/CAppStartup.cs:63–88](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CAppStartup.cs#L63-L88)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task InitializeDevices() |
| 접근/수식자 | Private / async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/CAppStartup.cs:342:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 65 | Stopwatch.StartNew | resolved | System.Diagnostics.Stopwatch System.Diagnostics.Stopwatch.StartNew() |
| 69 | manager.Initialize | resolved | System.Threading.Tasks.Task Drilling.Common.Managers.CManager.Initialize(System.Threading.CancellationToken) · Drilling.Common/Managers/CManager.cs:210 |
| 70 | StartupIssues | resolved | string StartupIssues(int) · Drilling.UI/CAppStartup.cs:57 |
| 72 | manager.Interface().GetInterfaceCommunicationList() .Where(x => x.AutoConnection && !x.IsSimulation && x.ConnectionState == EN_COMM_STATE.Offline) .ToArray | resolved | Drilling.Common.Interface.ST_INTERFACE_COMM_STATUS[] System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_INTERFACE_COMM_STATUS>.ToArray<Drilling.Common.Interface.ST_INTERFACE_COMM_STATUS>() |
| 72 | manager.Interface().GetInterfaceCommunicationList() .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_INTERFACE_COMM_STATUS> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_INTERFACE_COMM_STATUS>.Where<Drilling.Common.Interface.ST_INTERFACE_COMM_STATUS>(System.Func<Drilling.Common.Interface.ST_INTERFACE_COMM_STATUS, bool>) |
| 72 | manager.Interface().GetInterfaceCommunicationList | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_INTERFACE_COMM_STATUS> Drilling.Common.Interface.CInterfaceManager.GetInterfaceCommunicationList(Drilling.Common.Interface.EN_EQP_MODULE?) · Drilling.Common/Interface/CInterfaceManager.cs:526 |
| 72 | manager.Interface | resolved | Drilling.Common.Interface.CInterfaceManager Drilling.Common.Managers.CManager.Interface() · Drilling.Common/Managers/CManager.cs:351 |
| 76 | CProgramOpenLog.Write | resolved | void Drilling.Common.Log.CProgramOpenLog.Write(string, string) · Drilling.Common/Log/CLogManager.cs:1536 |
| 81 | CProgramOpenLog.Write | resolved | void Drilling.Common.Log.CProgramOpenLog.Write(string, System.Exception) · Drilling.Common/Log/CLogManager.cs:1531 |
| 85 | CProgramOpenLog.Write | resolved | void Drilling.Common.Log.CProgramOpenLog.Write(string, string) · Drilling.Common/Log/CLogManager.cs:1536 |
| 86 | WriteManagerStartupStatus | resolved | int Drilling.UI.CAppStartup.WriteManagerStartupStatus(Drilling.Common.Managers.CManager, string, int) · Drilling.UI/CAppStartup.cs:113 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.StartNew() |
| 65 | local-declaration | 지역 변수를 선언합니다: var timer = Stopwatch.StartNew(); |
| 65 | variable-initializer | 변수의 초기값을 지정합니다: timer = Stopwatch.StartNew() |
| 66 | local-declaration | 지역 변수를 선언합니다: string result = "FAILED"; |
| 66 | variable-initializer | 변수의 초기값을 지정합니다: result = "FAILED" |
| 67 | try | 예외 처리 범위입니다: try |
| 69 | await | 비동기 완료를 기다립니다: await manager.Initialize() |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.Initialize() |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StartupIssues(lastLoggedStartupOrder) |
| 70 | local-declaration | 지역 변수를 선언합니다: var issues = StartupIssues(lastLoggedStartupOrder); |
| 70 | variable-initializer | 변수의 초기값을 지정합니다: issues = StartupIssues(lastLoggedStartupOrder) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.Interface().GetInterfaceCommunicationList() |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.Interface() |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.Interface().GetInterfaceCommunicationList() .Where(x => x.AutoConnection && !x.IsSimulation && x.ConnectionState == EN_COMM_STATE.Offline) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.Interface().GetInterfaceCommunicationList() .Where(x => x.AutoConnection && !x.IsSimulation && x.ConnectionState == EN_COMM_STATE.Offline) .ToArray() |
| 72 | local-declaration | 지역 변수를 선언합니다: var offline = manager.Interface().GetInterfaceCommunicationList() .Where(x => x.AutoConnection && !x.IsSimulation && x.ConnectionState == EN_COMM_STATE.Offline) .ToArray(); |
| 72 | variable-initializer | 변수의 초기값을 지정합니다: offline = manager.Interface().GetInterfaceCommunicationList() .Where(x => x.AutoConnection && !x.IsSimulation && x.ConnectionState == EN_COMM_STATE.Offline) .ToArray() |
| 75 | foreach | 컬렉션 요소를 순회합니다: foreach (var device in offline) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CProgramOpenLog.Write("STARTUP_OFFLINE", $"{device.NickName} {device.InstanceKey} {device.LastError}") |
| 77 | assignment | 값을 대상에 대입합니다: result = issues.Length > 0 ? $"WARNING Steps={issues}" : offline.Length > 0 ? "OFFLINE" : "OK" |
| 77 | conditional-expression | 조건에 따라 결과식을 선택합니다: issues.Length > 0 ? $"WARNING Steps={issues}" : offline.Length > 0 ? "OFFLINE" : "OK" |
| 77 | conditional-expression | 조건에 따라 결과식을 선택합니다: offline.Length > 0 ? "OFFLINE" : "OK" |
| 79 | catch | 지정 예외를 처리합니다: catch (Exception exception) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CProgramOpenLog.Write("MANAGER_INITIALIZE_FAILED", exception) |
| 83 | finally | 종료 정리 구간입니다: finally |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CProgramOpenLog.Write("BACKGROUND_DEVICE_INIT", $"Result={result} DurationMs={timer.ElapsedMilliseconds} Blocking=False") |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WriteManagerStartupStatus(manager, "MANAGER_INITIALIZE_SEQUENCE", lastLoggedStartupOrder) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["InitializeDevices"]
 N0["L67 try"]
 M -->|포함| N0
 N1["L75 foreach"]
 N0 -->|포함| N1
 N2["L79 catch"]
 N0 -->|포함| N2
 N3["L83 finally"]
 N0 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `WriteManagerStartupStatus` · L113–161

[Drilling.UI/CAppStartup.cs:113–161](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CAppStartup.cs#L113-L161)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.CAppStartup.WriteManagerStartupStatus(Drilling.Common.Managers.CManager, string, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/CAppStartup.cs:342:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| manager | Drilling.Common.Managers.CManager | None | False /  |
| title | string | None | False /  |
| afterOrder | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CAppStartup.cs:45–45](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CAppStartup.cs#L45-L45) | WriteManagerStartupStatus | False |
| [Drilling.UI/CAppStartup.cs:86–86](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CAppStartup.cs#L86-L86) | WriteManagerStartupStatus | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 115 | manager.ConfigStatus | resolved | Drilling.Common.Managers.ST_CONFIG_LOAD_STATUS Drilling.Common.Managers.CManager.ConfigStatus() · Drilling.Common/Managers/CManager.cs:181 |
| 126 | status.StartupSteps.Where(ShouldIncludeItem).OrderBy(SelectOrder).ToArray | resolved | Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP[] System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP>.ToArray<Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP>() |
| 126 | status.StartupSteps.Where(ShouldIncludeItem).OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP> System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP>.OrderBy<Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP, int>(System.Func<Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP, int>) |
| 126 | status.StartupSteps.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP> System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP>.Where<Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP>(System.Func<Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP, bool>) |
| 127 | new StringBuilder | resolved | System.Text.StringBuilder.StringBuilder() |
| 128 | builder.AppendLine | resolved | System.Text.StringBuilder System.Text.StringBuilder.AppendLine(ref System.Text.StringBuilder.AppendInterpolatedStringHandler) |
| 129 | builder.AppendLine | resolved | System.Text.StringBuilder System.Text.StringBuilder.AppendLine(ref System.Text.StringBuilder.AppendInterpolatedStringHandler) |
| 130 | builder.AppendLine | resolved | System.Text.StringBuilder System.Text.StringBuilder.AppendLine(ref System.Text.StringBuilder.AppendInterpolatedStringHandler) |
| 131 | builder.AppendLine | resolved | System.Text.StringBuilder System.Text.StringBuilder.AppendLine(ref System.Text.StringBuilder.AppendInterpolatedStringHandler) |
| 132 | builder.AppendLine | resolved | System.Text.StringBuilder System.Text.StringBuilder.AppendLine(ref System.Text.StringBuilder.AppendInterpolatedStringHandler) |
| 135 | builder.AppendLine | resolved | System.Text.StringBuilder System.Text.StringBuilder.AppendLine(string?) |
| 141 | builder.AppendLine | resolved | System.Text.StringBuilder System.Text.StringBuilder.AppendLine(ref System.Text.StringBuilder.AppendInterpolatedStringHandler) |
| 147 | builder.AppendLine | resolved | System.Text.StringBuilder System.Text.StringBuilder.AppendLine(string?) |
| 150 | builder.AppendLine | resolved | System.Text.StringBuilder System.Text.StringBuilder.AppendLine(ref System.Text.StringBuilder.AppendInterpolatedStringHandler) |
| 154 | CProgramOpenLog.Write | resolved | void Drilling.Common.Log.CProgramOpenLog.Write(string, string) · Drilling.Common/Log/CLogManager.cs:1536 |
| 154 | builder.ToString().TrimEnd | resolved | string string.TrimEnd() |
| 154 | builder.ToString | resolved · 동적 구현 선택 가능 | string System.Text.StringBuilder.ToString() |
| 160 | status.StartupSteps.Max | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP>.Max<Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP>(System.Func<Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP, int>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.ConfigStatus() |
| 115 | local-declaration | 지역 변수를 선언합니다: var status = manager.ConfigStatus(); |
| 115 | variable-initializer | 변수의 초기값을 지정합니다: status = manager.ConfigStatus() |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: status.StartupSteps.Where(ShouldIncludeItem).OrderBy(SelectOrder).ToArray() |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: status.StartupSteps.Where(ShouldIncludeItem).OrderBy(SelectOrder) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: status.StartupSteps.Where(ShouldIncludeItem) |
| 126 | local-declaration | 지역 변수를 선언합니다: var steps = status.StartupSteps.Where(ShouldIncludeItem).OrderBy(SelectOrder).ToArray(); |
| 126 | variable-initializer | 변수의 초기값을 지정합니다: steps = status.StartupSteps.Where(ShouldIncludeItem).OrderBy(SelectOrder).ToArray() |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StringBuilder() |
| 127 | local-declaration | 지역 변수를 선언합니다: var builder = new StringBuilder(); |
| 127 | variable-initializer | 변수의 초기값을 지정합니다: builder = new StringBuilder() |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: builder.AppendLine($"ConfigRoot={status.ConfigRoot}") |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: builder.AppendLine($"InterfaceCount={status.InterfaceCount}") |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: builder.AppendLine($"MotorCount={status.MotorCount}") |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: builder.AppendLine($"MelsecMapCount={status.MelsecMapCount}") |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: builder.AppendLine($"ActiveProductLoaded={status.ActiveProductLoaded}") |
| 133 | if | 조건에 따라 분기합니다: if (steps.Length == 0) |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: builder.AppendLine("No additional manager startup step.") |
| 137 | else | 앞 조건이 거짓인 경로입니다: else |
| 139 | foreach | 컬렉션 요소를 순회합니다: foreach (var step in steps) |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: builder.AppendLine($"{step.Order:00} &#124; {step.Result} &#124; {step.StepName} &#124; {step.Message}") |
| 145 | if | 조건에 따라 분기합니다: if (status.StartupMessages.Count > 0) |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: builder.AppendLine("StartupMessages:") |
| 148 | foreach | 컬렉션 요소를 순회합니다: foreach (var message in status.StartupMessages) |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: builder.AppendLine($"- {message}") |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CProgramOpenLog.Write(title, builder.ToString().TrimEnd()) |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: builder.ToString().TrimEnd() |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: builder.ToString() |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: status.StartupSteps.Max(SelectOrder2) |
| 160 | conditional-expression | 조건에 따라 결과식을 선택합니다: status.StartupSteps.Count == 0 ? afterOrder : status.StartupSteps.Max(SelectOrder2) |
| 160 | return | 호출자에게 값 또는 제어를 반환합니다: return status.StartupSteps.Count == 0 ? afterOrder : status.StartupSteps.Max(SelectOrder2); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["WriteManagerStartupStatus"]
 N0["L133 if"]
 M -->|포함| N0
 N1["L137 else"]
 N0 -->|포함| N1
 N2["L139 foreach"]
 N1 -->|포함| N2
 N3["L145 if"]
 M -->|포함| N3
 N4["L148 foreach"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ShouldIncludeItem` · L116–119

[Drilling.UI/CAppStartup.cs:116–119](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CAppStartup.cs#L116-L119)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool ShouldIncludeItem(Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/CAppStartup.cs:342:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| step | Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 118 | return | 호출자에게 값 또는 제어를 반환합니다: return step.Order > afterOrder; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectOrder` · L121–124

[Drilling.UI/CAppStartup.cs:121–124](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CAppStartup.cs#L121-L124)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int SelectOrder(Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/CAppStartup.cs:342:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| step | Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 123 | return | 호출자에게 값 또는 제어를 반환합니다: return step.Order; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectOrder2` · L155–158

[Drilling.UI/CAppStartup.cs:155–158](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CAppStartup.cs#L155-L158)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int SelectOrder2(Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/CAppStartup.cs:342:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| step | Drilling.Common.Managers.ST_MANAGER_STARTUP_STEP | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 157 | return | 호출자에게 값 또는 제어를 반환합니다: return step.Order; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetConfigRoot` · L163–196

[Drilling.UI/CAppStartup.cs:163–196](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CAppStartup.cs#L163-L196)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.CAppStartup.GetConfigRoot() |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/CAppStartup.cs:342:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CApp.xaml.cs:38–38](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L38-L38) | CAppStartup.GetConfigRoot | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 165 | Environment.GetEnvironmentVariable | resolved | string? System.Environment.GetEnvironmentVariable(string) |
| 165 | .Trim | resolved | string string.Trim() |
| 166 | string.IsNullOrEmpty | resolved | bool string.IsNullOrEmpty(string?) |
| 168 | Path.IsPathFullyQualified | resolved | bool System.IO.Path.IsPathFullyQualified(string) |
| 170 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 173 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 173 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 174 | CProgramOpenLog.UseConfigRoot | resolved | void Drilling.Common.Log.CProgramOpenLog.UseConfigRoot(string) · Drilling.Common/Log/CLogManager.cs:1517 |
| 175 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 176 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 178 | new FileNotFoundException | resolved | System.IO.FileNotFoundException.FileNotFoundException(string?, string?) |
| 184 | new DirectoryInfo | resolved | System.IO.DirectoryInfo.DirectoryInfo(string) |
| 187 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 187 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 189 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 195 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Environment.GetEnvironmentVariable(EnvironmentRootVariable) |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Trim() |
| 165 | local-declaration | 지역 변수를 선언합니다: var configuredRoot = Environment.GetEnvironmentVariable(EnvironmentRootVariable)?.Trim(); |
| 165 | variable-initializer | 변수의 초기값을 지정합니다: configuredRoot = Environment.GetEnvironmentVariable(EnvironmentRootVariable)?.Trim() |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrEmpty(configuredRoot) |
| 166 | if | 조건에 따라 분기합니다: if (!string.IsNullOrEmpty(configuredRoot)) |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.IsPathFullyQualified(configuredRoot) |
| 168 | if | 조건에 따라 분기합니다: if (!Path.IsPathFullyQualified(configuredRoot)) |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"{EnvironmentRootVariable} must be an absolute path: {configuredRoot}") |
| 170 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"{EnvironmentRootVariable} must be an absolute path: {configuredRoot}"); |
| 173 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(Path.GetFullPath(configuredRoot), "Config") |
| 173 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(configuredRoot) |
| 173 | local-declaration | 지역 변수를 선언합니다: var configRoot = Path.Combine(Path.GetFullPath(configuredRoot), "Config"); |
| 173 | variable-initializer | 변수의 초기값을 지정합니다: configRoot = Path.Combine(Path.GetFullPath(configuredRoot), "Config") |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CProgramOpenLog.UseConfigRoot(configRoot) |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(configRoot, "JHMI_SETTING.csv") |
| 175 | local-declaration | 지역 변수를 선언합니다: var settingFile = Path.Combine(configRoot, "JHMI_SETTING.csv"); |
| 175 | variable-initializer | 변수의 초기값을 지정합니다: settingFile = Path.Combine(configRoot, "JHMI_SETTING.csv") |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(settingFile) |
| 176 | if | 조건에 따라 분기합니다: if (!System.IO.File.Exists(settingFile)) |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FileNotFoundException($"필수 설정 파일을 찾을 수 없습니다.\n{settingFile}", settingFile) |
| 178 | throw | 예외를 발생/전달합니다: throw new FileNotFoundException($"필수 설정 파일을 찾을 수 없습니다.\n{settingFile}", settingFile); |
| 181 | return | 호출자에게 값 또는 제어를 반환합니다: return configRoot; |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DirectoryInfo(AppContext.BaseDirectory) |
| 184 | local-declaration | 지역 변수를 선언합니다: var directory = new DirectoryInfo(AppContext.BaseDirectory); |
| 184 | variable-initializer | 변수의 초기값을 지정합니다: directory = new DirectoryInfo(AppContext.BaseDirectory) |
| 185 | while | 조건을 먼저 확인하며 반복합니다: while (directory is not null) |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(Path.Combine(directory.FullName, "Drilling.sln")) |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory.FullName, "Drilling.sln") |
| 187 | if | 조건에 따라 분기합니다: if (System.IO.File.Exists(Path.Combine(directory.FullName, "Drilling.sln"))) |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory.FullName, "Config") |
| 189 | return | 호출자에게 값 또는 제어를 반환합니다: return Path.Combine(directory.FullName, "Config"); |
| 192 | assignment | 값을 대상에 대입합니다: directory = directory.Parent |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(Environment.CurrentDirectory, "Config") |
| 195 | return | 호출자에게 값 또는 제어를 반환합니다: return Path.Combine(Environment.CurrentDirectory, "Config"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetConfigRoot"]
 N0["L166 if"]
 M -->|포함| N0
 N1["L168 if"]
 N0 -->|포함| N1
 N2["L176 if"]
 N0 -->|포함| N2
 N3["L185 while"]
 M -->|포함| N3
 N4["L187 if"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetScriptDirectory` · L198–213

[Drilling.UI/CAppStartup.cs:198–213](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CAppStartup.cs#L198-L213)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.CAppStartup.GetScriptDirectory(string, Drilling.File.JHMI.CSettingFile) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/CAppStartup.cs:342:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| configRoot | string | None | False /  |
| settingFile | Drilling.File.JHMI.CSettingFile | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CAppStartup.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CAppStartup.cs#L26-L26) | GetScriptDirectory | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 200 | Directory.GetParent | resolved | System.IO.DirectoryInfo? System.IO.Directory.GetParent(string) |
| 206 | settingFile.Load(EN_SETTING_TAB.Option).FirstOrDefault | resolved | Drilling.Common.Managers.ST_SYSTEM_PARAMETER? System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>.FirstOrDefault<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>(System.Func<Drilling.Common.Managers.ST_SYSTEM_PARAMETER, bool>) |
| 206 | settingFile.Load | candidate | OverloadResolutionFailure |
| 207 | string.IsNullOrWhiteSpace | candidate | OverloadResolutionFailure |
| 209 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 212 | Path.IsPathRooted | candidate | OverloadResolutionFailure |
| 212 | Path.GetFullPath | candidate | OverloadResolutionFailure |
| 212 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 212 | Path.Combine | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetParent(configRoot) |
| 200 | local-declaration | 지역 변수를 선언합니다: var projectRoot = Directory.GetParent(configRoot)?.FullName ?? configRoot; |
| 200 | variable-initializer | 변수의 초기값을 지정합니다: projectRoot = Directory.GetParent(configRoot)?.FullName ?? configRoot |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: settingFile.Load(EN_SETTING_TAB.Option).FirstOrDefault(MatchesItem) |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: settingFile.Load(EN_SETTING_TAB.Option) |
| 206 | local-declaration | 지역 변수를 선언합니다: var scriptPath = settingFile.Load(EN_SETTING_TAB.Option).FirstOrDefault(MatchesItem)?.Value; |
| 206 | variable-initializer | 변수의 초기값을 지정합니다: scriptPath = settingFile.Load(EN_SETTING_TAB.Option).FirstOrDefault(MatchesItem)?.Value |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(scriptPath) |
| 207 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(scriptPath)) |
| 209 | assignment | 값을 대상에 대입합니다: scriptPath = Path.Combine("Data", "Script") |
| 209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine("Data", "Script") |
| 212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.IsPathRooted(scriptPath) |
| 212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(scriptPath) |
| 212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(Path.Combine(projectRoot, scriptPath)) |
| 212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(projectRoot, scriptPath) |
| 212 | conditional-expression | 조건에 따라 결과식을 선택합니다: Path.IsPathRooted(scriptPath) ? Path.GetFullPath(scriptPath) : Path.GetFullPath(Path.Combine(projectRoot, scriptPath)) |
| 212 | return | 호출자에게 값 또는 제어를 반환합니다: return Path.IsPathRooted(scriptPath) ? Path.GetFullPath(scriptPath) : Path.GetFullPath(Path.Combine(projectRoot, scriptPath)); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetScriptDirectory"]
 N0["L207 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `MatchesItem` · L201–204

[Drilling.UI/CAppStartup.cs:201–204](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CAppStartup.cs#L201-L204)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool MatchesItem(Drilling.Common.Managers.ST_SYSTEM_PARAMETER) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/CAppStartup.cs:342:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameter | Drilling.Common.Managers.ST_SYSTEM_PARAMETER | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 203 | parameter.Key.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 203 | parameter.Name.Equals | resolved | bool string.Equals(string?, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameter.Key.Equals("LocalScriptPath", StringComparison.OrdinalIgnoreCase) |
| 203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameter.Name.Equals("LocalScriptPath", StringComparison.OrdinalIgnoreCase) |
| 203 | return | 호출자에게 값 또는 제어를 반환합니다: return parameter.Key.Equals("LocalScriptPath", StringComparison.OrdinalIgnoreCase) &#124;&#124; parameter.Name.Equals("LocalScriptPath", StringComparison.OrdinalIgnoreCase); |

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
