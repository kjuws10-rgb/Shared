# Drilling.File/JHMI/CConfigStructureFile.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | f5126ea4caf51660a4c20e40aceaacddb32e705d |
| 원본 SHA256 | b3ac1e6accdb3f2f086d9e3e4fdc56364997bbbe8c7f0eb832e0078806bbe7fe |
| 파일 분류 | code |
| 원본 크기/행 | 18,315 bytes / 473 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs) |

## 파일의 역할과 읽는 순서

정의·설정·레시피·결과·스크립트의 파일 입출력과 데이터 형식을 담당합니다. 저장 필드를 통신 송신 필드로 단정하지 않습니다.

![파일 관계도](../../../diagrams/files/ab550086c649b7ac6319.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CConfigStructureFile | ClassDeclaration | 5–473 | CConfigStructureFile: CConfigStructureFileBase |
| ST_REQUIRED_CSV | RecordDeclaration | 461–466 | ST_REQUIRED_CSV |
| ST_VALUE_CSV | RecordDeclaration | 467–472 | ST_VALUE_CSV |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| LastValidation | PropertyDeclaration | L7–7 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_CONFIG_FILE_STATUS> Drilling.File.JHMI.CConfigStructureFile.LastValidation |
| get_LastValidation | GetAccessorDeclaration | L7–7 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_CONFIG_FILE_STATUS> Drilling.File.JHMI.CConfigStructureFile.LastValidation.get |
| set_LastValidation | SetAccessorDeclaration | L7–7 | void Drilling.File.JHMI.CConfigStructureFile.LastValidation.set |
| RequiredCsvFiles | FieldDeclaration | L9–71 | System.Collections.Generic.IReadOnlyList<Drilling.File.JHMI.CConfigStructureFile.ST_REQUIRED_CSV> Drilling.File.JHMI.CConfigStructureFile.RequiredCsvFiles |
| OptionalValueFiles | FieldDeclaration | L72–72 | System.Collections.Generic.IReadOnlyList<Drilling.File.JHMI.CConfigStructureFile.ST_VALUE_CSV> Drilling.File.JHMI.CConfigStructureFile.OptionalValueFiles |
| Validate | MethodDeclaration | L73–101 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_CONFIG_FILE_STATUS>> Drilling.File.JHMI.CConfigStructureFile.Validate(System.Threading.CancellationToken) |
| CheckRoot | MethodDeclaration | L103–108 | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS Drilling.File.JHMI.CConfigStructureFile.CheckRoot() |
| EnsureDirectory | MethodDeclaration | L110–121 | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS Drilling.File.JHMI.CConfigStructureFile.EnsureDirectory(string, string, System.Threading.CancellationToken) |
| CheckCsv | MethodDeclaration | L123–142 | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS Drilling.File.JHMI.CConfigStructureFile.CheckCsv(Drilling.File.JHMI.CConfigStructureFile.ST_REQUIRED_CSV) |
| CheckValueCsv | MethodDeclaration | L144–163 | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS Drilling.File.JHMI.CConfigStructureFile.CheckValueCsv(Drilling.File.JHMI.CConfigStructureFile.ST_VALUE_CSV) |
| CheckRecipeValueFiles | MethodDeclaration | L165–173 | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS Drilling.File.JHMI.CConfigStructureFile.CheckRecipeValueFiles(System.Threading.CancellationToken) |
| MatchesCount | LocalFunctionStatement | L167–170 | bool MatchesCount(System.Collections.Generic.IReadOnlyList<string>) |
| CheckManualValueFiles | MethodDeclaration | L175–178 | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS Drilling.File.JHMI.CConfigStructureFile.CheckManualValueFiles(System.Threading.CancellationToken) |
| CheckCsvValueFiles | MethodDeclaration | L180–224 | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS Drilling.File.JHMI.CConfigStructureFile.CheckCsvValueFiles(string, string, string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyList<string>>, System.Action<string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>>, System.Threading.CancellationToken) |
| SelectPath | LocalFunctionStatement | L195–198 | string SelectPath(string) |
| CheckLineValueFiles | MethodDeclaration | L226–282 | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS Drilling.File.JHMI.CConfigStructureFile.CheckLineValueFiles(string, string, string, System.Func<System.Collections.Generic.IReadOnlyList<string>, bool>, string, System.Threading.CancellationToken) |
| SelectPath | LocalFunctionStatement | L241–244 | string SelectPath(string) |
| GetPath | MethodDeclaration | L284–287 | string Drilling.File.JHMI.CConfigStructureFile.GetPath(string) |
| NormalizePath | MethodDeclaration | L289–292 | string Drilling.File.JHMI.CConfigStructureFile.NormalizePath(string) |
| ValidateTabNameKey | MethodDeclaration | L294–302 | void Drilling.File.JHMI.CConfigStructureFile.ValidateTabNameKey(string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>) |
| SelectValue | LocalFunctionStatement | L296–299 | string SelectValue(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| ValidateDeviceNumberKey | MethodDeclaration | L304–312 | void Drilling.File.JHMI.CConfigStructureFile.ValidateDeviceNumberKey(string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>) |
| SelectValue | LocalFunctionStatement | L306–309 | string SelectValue(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| ValidateNameKey | MethodDeclaration | L314–322 | void Drilling.File.JHMI.CConfigStructureFile.ValidateNameKey(string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>) |
| SelectValue | LocalFunctionStatement | L316–319 | string SelectValue(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| ValidateGroupKey | MethodDeclaration | L324–332 | void Drilling.File.JHMI.CConfigStructureFile.ValidateGroupKey(string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>) |
| SelectValue | LocalFunctionStatement | L326–329 | string SelectValue(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| ValidateIdKey | MethodDeclaration | L334–342 | void Drilling.File.JHMI.CConfigStructureFile.ValidateIdKey(string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>) |
| SelectValue | LocalFunctionStatement | L336–339 | string SelectValue(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| ValidateIndexKey | MethodDeclaration | L344–352 | void Drilling.File.JHMI.CConfigStructureFile.ValidateIndexKey(string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>) |
| SelectValue | LocalFunctionStatement | L346–349 | string SelectValue(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| ValidateStepKey | MethodDeclaration | L354–362 | void Drilling.File.JHMI.CConfigStructureFile.ValidateStepKey(string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>) |
| SelectValue | LocalFunctionStatement | L356–359 | string SelectValue(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| ValidateUniqueKey | MethodDeclaration | L364–385 | void Drilling.File.JHMI.CConfigStructureFile.ValidateUniqueKey(string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>, System.Collections.Generic.IReadOnlyList<string>, System.Func<System.Collections.Generic.IReadOnlyDictionary<string, string>, string>) |
| GetFirstValue | MethodDeclaration | L387–399 | string Drilling.File.JHMI.CConfigStructureFile.GetFirstValue(System.Collections.Generic.IReadOnlyDictionary<string, string>, params string[]) |
| SplitCsvLine | MethodDeclaration | L401–439 | System.Collections.Generic.IReadOnlyList<string> Drilling.File.JHMI.CConfigStructureFile.SplitCsvLine(string, string, int) |
| Csv | MethodDeclaration | L441–449 | Drilling.File.JHMI.CConfigStructureFile.ST_REQUIRED_CSV Drilling.File.JHMI.CConfigStructureFile.Csv(string, string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyList<string>>, System.Action<string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>>) |
| ValueCsv | MethodDeclaration | L451–459 | Drilling.File.JHMI.CConfigStructureFile.ST_VALUE_CSV Drilling.File.JHMI.CConfigStructureFile.ValueCsv(string, string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyList<string>>, System.Action<string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>>) |

## 멤버별 상세 계약·호출·처리 해설

### PropertyDeclaration `LastValidation` · L7–7

[Drilling.File/JHMI/CConfigStructureFile.cs:7–7](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L7-L7)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_CONFIG_FILE_STATUS> Drilling.File.JHMI.CConfigStructureFile.LastValidation |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_CONFIG_FILE_STATUS> |
| 소속 타입 | source:Drilling.File/JHMI/CConfigStructureFile.cs:95:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_LastValidation` · L7–7

[Drilling.File/JHMI/CConfigStructureFile.cs:7–7](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L7-L7)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_CONFIG_FILE_STATUS> Drilling.File.JHMI.CConfigStructureFile.LastValidation.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_CONFIG_FILE_STATUS> |
| 소속 타입 | source:Drilling.File/JHMI/CConfigStructureFile.cs:95:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_LastValidation` · L7–7

[Drilling.File/JHMI/CConfigStructureFile.cs:7–7](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L7-L7)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.JHMI.CConfigStructureFile.LastValidation.set |
| 접근/수식자 | Private / private, set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/JHMI/CConfigStructureFile.cs:95:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_CONFIG_FILE_STATUS> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `RequiredCsvFiles` · L9–71

[Drilling.File/JHMI/CConfigStructureFile.cs:9–71](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L9-L71)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.File.JHMI.CConfigStructureFile.ST_REQUIRED_CSV> Drilling.File.JHMI.CConfigStructureFile.RequiredCsvFiles |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.File.JHMI.CConfigStructureFile.ST_REQUIRED_CSV> |
| 소속 타입 | source:Drilling.File/JHMI/CConfigStructureFile.cs:95:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 12 | Csv | resolved | Drilling.File.JHMI.CConfigStructureFile.ST_REQUIRED_CSV Drilling.File.JHMI.CConfigStructureFile.Csv(string, string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyList<string>>, System.Action<string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>>) · Drilling.File/JHMI/CConfigStructureFile.cs:441 |
| 36 | Csv | resolved | Drilling.File.JHMI.CConfigStructureFile.ST_REQUIRED_CSV Drilling.File.JHMI.CConfigStructureFile.Csv(string, string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyList<string>>, System.Action<string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>>) · Drilling.File/JHMI/CConfigStructureFile.cs:441 |
| 38 | Csv | resolved | Drilling.File.JHMI.CConfigStructureFile.ST_REQUIRED_CSV Drilling.File.JHMI.CConfigStructureFile.Csv(string, string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyList<string>>, System.Action<string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>>) · Drilling.File/JHMI/CConfigStructureFile.cs:441 |
| 58 | Csv | resolved | Drilling.File.JHMI.CConfigStructureFile.ST_REQUIRED_CSV Drilling.File.JHMI.CConfigStructureFile.Csv(string, string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyList<string>>, System.Action<string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>>) · Drilling.File/JHMI/CConfigStructureFile.cs:441 |
| 65 | Csv | resolved | Drilling.File.JHMI.CConfigStructureFile.ST_REQUIRED_CSV Drilling.File.JHMI.CConfigStructureFile.Csv(string, string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyList<string>>, System.Action<string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>>) · Drilling.File/JHMI/CConfigStructureFile.cs:441 |
| 67 | Csv | resolved | Drilling.File.JHMI.CConfigStructureFile.ST_REQUIRED_CSV Drilling.File.JHMI.CConfigStructureFile.Csv(string, string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyList<string>>, System.Action<string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>>) · Drilling.File/JHMI/CConfigStructureFile.cs:441 |
| 69 | Csv | resolved | Drilling.File.JHMI.CConfigStructureFile.ST_REQUIRED_CSV Drilling.File.JHMI.CConfigStructureFile.Csv(string, string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyList<string>>, System.Action<string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>>) · Drilling.File/JHMI/CConfigStructureFile.cs:441 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 9 | variable-initializer | 변수의 초기값을 지정합니다: RequiredCsvFiles = [ Csv( "JHMI_RCP", "JHMI_RCP.csv", [ ["TAB"], ["GROUP"], ["NAME"], ["DISPLAY NAME"], ["CIM NAME"], ["DATA TYPE"], ["UNIT"], ["SHOW"], ["USE"], ["VALUE"], ["SCALE"], ["CHANGE LIMIT"], ["MIN"], ["MAX"], ["DESCRIPT |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Csv( "JHMI_RCP", "JHMI_RCP.csv", [ ["TAB"], ["GROUP"], ["NAME"], ["DISPLAY NAME"], ["CIM NAME"], ["DATA TYPE"], ["UNIT"], ["SHOW"], ["USE"], ["VALUE"], ["SCALE"], ["CHANGE LIMIT"], ["MIN"], ["MAX"], ["DESCRIPTION"], ["OR… |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Csv("JHMI_SETTING", "JHMI_SETTING.csv", [["TAB"], ["GROUP"], ["NAME"], ["DISPLAY NAME"], ["DATA TYPE"], ["UNIT"], ["SHOW"], ["USE"], ["VALUE"], ["MIN"], ["MAX"], ["DESCRIPTION"]], ValidateTabNameKey) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Csv( "JHMI_INTERFACE", "JHMI_INTERFACE.csv", [ ["TYPE"], ["DEVICE"], ["NUMBER", "NO"], ["NICKNAME"], ["SYSTEM_SECTION", "SYSTEM SECTION", "SECTION"], ["AUTOCONNECTION", "AUTO_CONNECTION", "AUTO CONNECTION"], ["SIMUL", "S… |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Csv( "JHMI_MOTOR", "JHMI_MOTOR.csv", [["NAME", "MOTOR NAME", "AXIS NAME"], ["USE"], ["AXIS"], ["DEV TYPE", "DEVICE TYPE"], ["DEV NO", "DEVICE NO"], ["SCALE"], ["MAXVEL"], ["MAXACC"], ["MIN"], ["MAX"]], ValidateNameKey ) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Csv("JHMI_MELSEC_MAP", "JHMI_MELSEC_MAP.csv", CMelsecMapFile.RequiredHeaderGroups, ValidateIdKey) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Csv("JHMI_BET", "JHMI_BET.csv", [["INDEX"], ["DESCRIPTION"], ["DIV"], ["MAG"], ["SPOTSIZE"]], ValidateIndexKey) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Csv("JHMI_MANUAL_SCAN", "JHMI_MANUAL_SCAN.csv", [["NAME"], ["DISPLAY NAME"], ["DATA TYPE"], ["UNIT"], ["SHOW"], ["USE"], ["VALUE"], ["MIN"], ["MAX"], ["DESCRIPTION"], ["ORDER"]], ValidateNameKey) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `OptionalValueFiles` · L72–72

[Drilling.File/JHMI/CConfigStructureFile.cs:72–72](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L72-L72)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.File.JHMI.CConfigStructureFile.ST_VALUE_CSV> Drilling.File.JHMI.CConfigStructureFile.OptionalValueFiles |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.File.JHMI.CConfigStructureFile.ST_VALUE_CSV> |
| 소속 타입 | source:Drilling.File/JHMI/CConfigStructureFile.cs:95:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 72 | ValueCsv | resolved | Drilling.File.JHMI.CConfigStructureFile.ST_VALUE_CSV Drilling.File.JHMI.CConfigStructureFile.ValueCsv(string, string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyList<string>>, System.Action<string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>>) · Drilling.File/JHMI/CConfigStructureFile.cs:451 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValueCsv("Setting Value", "Setting\\Setting.csv", [["TAB"], ["NAME"], ["VALUE"]], ValidateTabNameKey) |
| 72 | variable-initializer | 변수의 초기값을 지정합니다: OptionalValueFiles = [ValueCsv("Setting Value", "Setting\\Setting.csv", [["TAB"], ["NAME"], ["VALUE"]], ValidateTabNameKey)] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Validate` · L73–101

[Drilling.File/JHMI/CConfigStructureFile.cs:73–101](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L73-L101)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_CONFIG_FILE_STATUS>> Drilling.File.JHMI.CConfigStructureFile.Validate(System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_CONFIG_FILE_STATUS>> |
| 소속 타입 | source:Drilling.File/JHMI/CConfigStructureFile.cs:95:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 75 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 76 | new List<ST_CONFIG_FILE_STATUS> | resolved | System.Collections.Generic.List<Drilling.Common.Managers.ST_CONFIG_FILE_STATUS>.List() |
| 78 | CheckRoot | resolved | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS Drilling.File.JHMI.CConfigStructureFile.CheckRoot() · Drilling.File/JHMI/CConfigStructureFile.cs:103 |
| 80 | statuses.AddRange | resolved | void System.Collections.Generic.List<Drilling.Common.Managers.ST_CONFIG_FILE_STATUS>.AddRange(System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_CONFIG_FILE_STATUS>) |
| 81 | EnsureDirectory | resolved | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS Drilling.File.JHMI.CConfigStructureFile.EnsureDirectory(string, string, System.Threading.CancellationToken) · Drilling.File/JHMI/CConfigStructureFile.cs:110 |
| 82 | EnsureDirectory | resolved | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS Drilling.File.JHMI.CConfigStructureFile.EnsureDirectory(string, string, System.Threading.CancellationToken) · Drilling.File/JHMI/CConfigStructureFile.cs:110 |
| 83 | EnsureDirectory | resolved | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS Drilling.File.JHMI.CConfigStructureFile.EnsureDirectory(string, string, System.Threading.CancellationToken) · Drilling.File/JHMI/CConfigStructureFile.cs:110 |
| 87 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 88 | statuses.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Managers.ST_CONFIG_FILE_STATUS>.Add(Drilling.Common.Managers.ST_CONFIG_FILE_STATUS) |
| 88 | CheckCsv | resolved | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS Drilling.File.JHMI.CConfigStructureFile.CheckCsv(Drilling.File.JHMI.CConfigStructureFile.ST_REQUIRED_CSV) · Drilling.File/JHMI/CConfigStructureFile.cs:123 |
| 93 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 94 | statuses.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Managers.ST_CONFIG_FILE_STATUS>.Add(Drilling.Common.Managers.ST_CONFIG_FILE_STATUS) |
| 94 | CheckValueCsv | resolved | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS Drilling.File.JHMI.CConfigStructureFile.CheckValueCsv(Drilling.File.JHMI.CConfigStructureFile.ST_VALUE_CSV) · Drilling.File/JHMI/CConfigStructureFile.cs:144 |
| 97 | statuses.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Managers.ST_CONFIG_FILE_STATUS>.Add(Drilling.Common.Managers.ST_CONFIG_FILE_STATUS) |
| 97 | CheckRecipeValueFiles | resolved | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS Drilling.File.JHMI.CConfigStructureFile.CheckRecipeValueFiles(System.Threading.CancellationToken) · Drilling.File/JHMI/CConfigStructureFile.cs:165 |
| 98 | statuses.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Managers.ST_CONFIG_FILE_STATUS>.Add(Drilling.Common.Managers.ST_CONFIG_FILE_STATUS) |
| 98 | CheckManualValueFiles | resolved | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS Drilling.File.JHMI.CConfigStructureFile.CheckManualValueFiles(System.Threading.CancellationToken) · Drilling.File/JHMI/CConfigStructureFile.cs:175 |
| 100 | Task.FromResult<IReadOnlyList<ST_CONFIG_FILE_STATUS>> | resolved | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_CONFIG_FILE_STATUS>> System.Threading.Tasks.Task.FromResult<System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_CONFIG_FILE_STATUS>>(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_CONFIG_FILE_STATUS>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<ST_CONFIG_FILE_STATUS> { CheckRoot() } |
| 76 | local-declaration | 지역 변수를 선언합니다: var statuses = new List<ST_CONFIG_FILE_STATUS> { CheckRoot() }; |
| 76 | variable-initializer | 변수의 초기값을 지정합니다: statuses = new List<ST_CONFIG_FILE_STATUS> { CheckRoot() } |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckRoot() |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: statuses.AddRange([ EnsureDirectory("RECIPE Directory", "RECIPE", cancellationToken), EnsureDirectory("Setting Directory", "Setting", cancellationToken), EnsureDirectory("Manual Directory", "Manual", cancellationToken) ]… |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnsureDirectory("RECIPE Directory", "RECIPE", cancellationToken) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnsureDirectory("Setting Directory", "Setting", cancellationToken) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnsureDirectory("Manual Directory", "Manual", cancellationToken) |
| 85 | foreach | 컬렉션 요소를 순회합니다: foreach (var csvFile in RequiredCsvFiles) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: statuses.Add(CheckCsv(csvFile)) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckCsv(csvFile) |
| 91 | foreach | 컬렉션 요소를 순회합니다: foreach (var valueFile in OptionalValueFiles) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: statuses.Add(CheckValueCsv(valueFile)) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckValueCsv(valueFile) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: statuses.Add(CheckRecipeValueFiles(cancellationToken)) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckRecipeValueFiles(cancellationToken) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: statuses.Add(CheckManualValueFiles(cancellationToken)) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckManualValueFiles(cancellationToken) |
| 99 | assignment | 값을 대상에 대입합니다: LastValidation = statuses |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.FromResult<IReadOnlyList<ST_CONFIG_FILE_STATUS>>(statuses) |
| 100 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.FromResult<IReadOnlyList<ST_CONFIG_FILE_STATUS>>(statuses); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Validate"]
 N0["L85 foreach"]
 M -->|포함| N0
 N1["L91 foreach"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CheckRoot` · L103–108

[Drilling.File/JHMI/CConfigStructureFile.cs:103–108](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L103-L108)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS Drilling.File.JHMI.CConfigStructureFile.CheckRoot() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS |
| 소속 타입 | source:Drilling.File/JHMI/CConfigStructureFile.cs:95:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/JHMI/CConfigStructureFile.cs:78–78](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L78-L78) | CheckRoot | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 105 | NormalizePath | resolved | string Drilling.File.JHMI.CConfigStructureFile.NormalizePath(string) · Drilling.File/JHMI/CConfigStructureFile.cs:289 |
| 106 | Directory.Exists | resolved | bool System.IO.Directory.Exists(string?) |
| 107 | new ST_CONFIG_FILE_STATUS | resolved | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS.ST_CONFIG_FILE_STATUS(string, string, bool, bool, bool, string) · Drilling.Common/Managers/CManager.cs:769 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizePath(configRoot) |
| 105 | local-declaration | 지역 변수를 선언합니다: var path = NormalizePath(configRoot); |
| 105 | variable-initializer | 변수의 초기값을 지정합니다: path = NormalizePath(configRoot) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Exists(path) |
| 106 | local-declaration | 지역 변수를 선언합니다: var exists = Directory.Exists(path); |
| 106 | variable-initializer | 변수의 초기값을 지정합니다: exists = Directory.Exists(path) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_CONFIG_FILE_STATUS("Config Root", path, true, exists, exists, exists ? "Config root found." : "Config root is missing.") |
| 107 | conditional-expression | 조건에 따라 결과식을 선택합니다: exists ? "Config root found." : "Config root is missing." |
| 107 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_CONFIG_FILE_STATUS("Config Root", path, true, exists, exists, exists ? "Config root found." : "Config root is missing."); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EnsureDirectory` · L110–121

[Drilling.File/JHMI/CConfigStructureFile.cs:110–121](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L110-L121)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS Drilling.File.JHMI.CConfigStructureFile.EnsureDirectory(string, string, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS |
| 소속 타입 | source:Drilling.File/JHMI/CConfigStructureFile.cs:95:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| itemName | string | None | False /  |
| relativePath | string | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/JHMI/CConfigStructureFile.cs:81–81](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L81-L81) | EnsureDirectory | False |
| [Drilling.File/JHMI/CConfigStructureFile.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L82-L82) | EnsureDirectory | False |
| [Drilling.File/JHMI/CConfigStructureFile.cs:83–83](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L83-L83) | EnsureDirectory | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 112 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 113 | GetPath | resolved | string Drilling.File.JHMI.CConfigStructureFile.GetPath(string) · Drilling.File/JHMI/CConfigStructureFile.cs:284 |
| 114 | Directory.Exists | resolved | bool System.IO.Directory.Exists(string?) |
| 117 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 120 | new ST_CONFIG_FILE_STATUS | resolved | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS.ST_CONFIG_FILE_STATUS(string, string, bool, bool, bool, string) · Drilling.Common/Managers/CManager.cs:769 |
| 120 | Directory.Exists | resolved | bool System.IO.Directory.Exists(string?) |
| 120 | Directory.Exists | resolved | bool System.IO.Directory.Exists(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetPath(relativePath) |
| 113 | local-declaration | 지역 변수를 선언합니다: var path = GetPath(relativePath); |
| 113 | variable-initializer | 변수의 초기값을 지정합니다: path = GetPath(relativePath) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Exists(path) |
| 114 | local-declaration | 지역 변수를 선언합니다: var existed = Directory.Exists(path); |
| 114 | variable-initializer | 변수의 초기값을 지정합니다: existed = Directory.Exists(path) |
| 115 | if | 조건에 따라 분기합니다: if (!existed) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(path) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_CONFIG_FILE_STATUS(itemName, path, true, Directory.Exists(path), Directory.Exists(path), existed ? "Directory found." : "Directory created.") |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Exists(path) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Exists(path) |
| 120 | conditional-expression | 조건에 따라 결과식을 선택합니다: existed ? "Directory found." : "Directory created." |
| 120 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_CONFIG_FILE_STATUS(itemName, path, true, Directory.Exists(path), Directory.Exists(path), existed ? "Directory found." : "Directory created."); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["EnsureDirectory"]
 N0["L115 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CheckCsv` · L123–142

[Drilling.File/JHMI/CConfigStructureFile.cs:123–142](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L123-L142)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS Drilling.File.JHMI.CConfigStructureFile.CheckCsv(Drilling.File.JHMI.CConfigStructureFile.ST_REQUIRED_CSV) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS |
| 소속 타입 | source:Drilling.File/JHMI/CConfigStructureFile.cs:95:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| csvFile | Drilling.File.JHMI.CConfigStructureFile.ST_REQUIRED_CSV | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/JHMI/CConfigStructureFile.cs:88–88](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L88-L88) | CheckCsv | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 125 | GetPath | resolved | string Drilling.File.JHMI.CConfigStructureFile.GetPath(string) · Drilling.File/JHMI/CConfigStructureFile.cs:284 |
| 126 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 128 | new ST_CONFIG_FILE_STATUS | resolved | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS.ST_CONFIG_FILE_STATUS(string, string, bool, bool, bool, string) · Drilling.Common/Managers/CManager.cs:769 |
| 133 | CCsvParser.ValidateRequiredHeaders | resolved | void Drilling.File.Parser.CCsvParser.ValidateRequiredHeaders(string, string, System.Collections.Generic.IEnumerable<System.Collections.Generic.IEnumerable<string>>) · Drilling.File/Parser/CCsvParser.cs:280 |
| 134 | CCsvParser.Read | resolved | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>> Drilling.File.Parser.CCsvParser.Read(string) · Drilling.File/Parser/CCsvParser.cs:12 |
| 135 | csvFile.RowValidator | resolved · 동적 구현 선택 가능 | void System.Action<string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>>.Invoke(string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>) |
| 136 | new ST_CONFIG_FILE_STATUS | resolved | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS.ST_CONFIG_FILE_STATUS(string, string, bool, bool, bool, string) · Drilling.Common/Managers/CManager.cs:769 |
| 140 | new ST_CONFIG_FILE_STATUS | resolved | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS.ST_CONFIG_FILE_STATUS(string, string, bool, bool, bool, string) · Drilling.Common/Managers/CManager.cs:769 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetPath(csvFile.RelativePath) |
| 125 | local-declaration | 지역 변수를 선언합니다: var path = GetPath(csvFile.RelativePath); |
| 125 | variable-initializer | 변수의 초기값을 지정합니다: path = GetPath(csvFile.RelativePath) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(path) |
| 126 | if | 조건에 따라 분기합니다: if (!System.IO.File.Exists(path)) |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_CONFIG_FILE_STATUS(csvFile.ItemName, path, true, false, false, "Required JHMI schema file is missing.") |
| 128 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_CONFIG_FILE_STATUS(csvFile.ItemName, path, true, false, false, "Required JHMI schema file is missing."); |
| 131 | try | 예외 처리 범위입니다: try |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.ValidateRequiredHeaders(path, csvFile.ItemName, csvFile.RequiredHeaderGroups) |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Read(path) |
| 134 | local-declaration | 지역 변수를 선언합니다: var rows = CCsvParser.Read(path); |
| 134 | variable-initializer | 변수의 초기값을 지정합니다: rows = CCsvParser.Read(path) |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: csvFile.RowValidator(csvFile.ItemName, rows) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_CONFIG_FILE_STATUS(csvFile.ItemName, path, true, true, true, $"CSV header and key structure OK. Rows={rows.Count}.") |
| 136 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_CONFIG_FILE_STATUS(csvFile.ItemName, path, true, true, true, $"CSV header and key structure OK. Rows={rows.Count}."); |
| 138 | catch | 지정 예외를 처리합니다: catch (Exception ex) when (ex is InvalidDataException or IOException or UnauthorizedAccessException) |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_CONFIG_FILE_STATUS(csvFile.ItemName, path, true, true, false, ex.Message) |
| 140 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_CONFIG_FILE_STATUS(csvFile.ItemName, path, true, true, false, ex.Message); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CheckCsv"]
 N0["L126 if"]
 M -->|포함| N0
 N1["L131 try"]
 M -->|포함| N1
 N2["L138 catch"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CheckValueCsv` · L144–163

[Drilling.File/JHMI/CConfigStructureFile.cs:144–163](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L144-L163)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS Drilling.File.JHMI.CConfigStructureFile.CheckValueCsv(Drilling.File.JHMI.CConfigStructureFile.ST_VALUE_CSV) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS |
| 소속 타입 | source:Drilling.File/JHMI/CConfigStructureFile.cs:95:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| valueFile | Drilling.File.JHMI.CConfigStructureFile.ST_VALUE_CSV | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/JHMI/CConfigStructureFile.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L94-L94) | CheckValueCsv | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 146 | GetPath | resolved | string Drilling.File.JHMI.CConfigStructureFile.GetPath(string) · Drilling.File/JHMI/CConfigStructureFile.cs:284 |
| 147 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 149 | new ST_CONFIG_FILE_STATUS | resolved | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS.ST_CONFIG_FILE_STATUS(string, string, bool, bool, bool, string) · Drilling.Common/Managers/CManager.cs:769 |
| 154 | CCsvParser.ValidateRequiredHeaders | resolved | void Drilling.File.Parser.CCsvParser.ValidateRequiredHeaders(string, string, System.Collections.Generic.IEnumerable<System.Collections.Generic.IEnumerable<string>>) · Drilling.File/Parser/CCsvParser.cs:280 |
| 155 | CCsvParser.Read | resolved | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>> Drilling.File.Parser.CCsvParser.Read(string) · Drilling.File/Parser/CCsvParser.cs:12 |
| 156 | valueFile.RowValidator | resolved · 동적 구현 선택 가능 | void System.Action<string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>>.Invoke(string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>) |
| 157 | new ST_CONFIG_FILE_STATUS | resolved | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS.ST_CONFIG_FILE_STATUS(string, string, bool, bool, bool, string) · Drilling.Common/Managers/CManager.cs:769 |
| 161 | new ST_CONFIG_FILE_STATUS | resolved | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS.ST_CONFIG_FILE_STATUS(string, string, bool, bool, bool, string) · Drilling.Common/Managers/CManager.cs:769 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetPath(valueFile.RelativePath) |
| 146 | local-declaration | 지역 변수를 선언합니다: var path = GetPath(valueFile.RelativePath); |
| 146 | variable-initializer | 변수의 초기값을 지정합니다: path = GetPath(valueFile.RelativePath) |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(path) |
| 147 | if | 조건에 따라 분기합니다: if (!System.IO.File.Exists(path)) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_CONFIG_FILE_STATUS(valueFile.ItemName, path, false, false, true, "Optional value file is not created yet.") |
| 149 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_CONFIG_FILE_STATUS(valueFile.ItemName, path, false, false, true, "Optional value file is not created yet."); |
| 152 | try | 예외 처리 범위입니다: try |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.ValidateRequiredHeaders(path, valueFile.ItemName, valueFile.RequiredHeaderGroups) |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Read(path) |
| 155 | local-declaration | 지역 변수를 선언합니다: var rows = CCsvParser.Read(path); |
| 155 | variable-initializer | 변수의 초기값을 지정합니다: rows = CCsvParser.Read(path) |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: valueFile.RowValidator(valueFile.ItemName, rows) |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_CONFIG_FILE_STATUS(valueFile.ItemName, path, false, true, true, $"CSV value structure OK. Rows={rows.Count}.") |
| 157 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_CONFIG_FILE_STATUS(valueFile.ItemName, path, false, true, true, $"CSV value structure OK. Rows={rows.Count}."); |
| 159 | catch | 지정 예외를 처리합니다: catch (Exception ex) when (ex is InvalidDataException or IOException or UnauthorizedAccessException) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_CONFIG_FILE_STATUS(valueFile.ItemName, path, false, true, false, ex.Message) |
| 161 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_CONFIG_FILE_STATUS(valueFile.ItemName, path, false, true, false, ex.Message); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CheckValueCsv"]
 N0["L147 if"]
 M -->|포함| N0
 N1["L152 try"]
 M -->|포함| N1
 N2["L159 catch"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CheckRecipeValueFiles` · L165–173

[Drilling.File/JHMI/CConfigStructureFile.cs:165–173](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L165-L173)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS Drilling.File.JHMI.CConfigStructureFile.CheckRecipeValueFiles(System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS |
| 소속 타입 | source:Drilling.File/JHMI/CConfigStructureFile.cs:95:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/JHMI/CConfigStructureFile.cs:97–97](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L97-L97) | CheckRecipeValueFiles | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 172 | CheckLineValueFiles | resolved | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS Drilling.File.JHMI.CConfigStructureFile.CheckLineValueFiles(string, string, string, System.Func<System.Collections.Generic.IReadOnlyList<string>, bool>, string, System.Threading.CancellationToken) · Drilling.File/JHMI/CConfigStructureFile.cs:226 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckLineValueFiles("Recipe Value Files", "RECIPE", "*.csv", MatchesCount, "Each recipe line must be TAB,NAME,VALUE.", cancellationToken) |
| 172 | return | 호출자에게 값 또는 제어를 반환합니다: return CheckLineValueFiles("Recipe Value Files", "RECIPE", "*.csv", MatchesCount, "Each recipe line must be TAB,NAME,VALUE.", cancellationToken); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `MatchesCount` · L167–170

[Drilling.File/JHMI/CConfigStructureFile.cs:167–170](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L167-L170)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool MatchesCount(System.Collections.Generic.IReadOnlyList<string>) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.File/JHMI/CConfigStructureFile.cs:95:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| lineFields | System.Collections.Generic.IReadOnlyList<string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 169 | return | 호출자에게 값 또는 제어를 반환합니다: return lineFields.Count >= 3; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CheckManualValueFiles` · L175–178

[Drilling.File/JHMI/CConfigStructureFile.cs:175–178](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L175-L178)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS Drilling.File.JHMI.CConfigStructureFile.CheckManualValueFiles(System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS |
| 소속 타입 | source:Drilling.File/JHMI/CConfigStructureFile.cs:95:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/JHMI/CConfigStructureFile.cs:98–98](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L98-L98) | CheckManualValueFiles | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 177 | CheckCsvValueFiles | resolved | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS Drilling.File.JHMI.CConfigStructureFile.CheckCsvValueFiles(string, string, string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyList<string>>, System.Action<string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>>, System.Threading.CancellationToken) · Drilling.File/JHMI/CConfigStructureFile.cs:180 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckCsvValueFiles("Manual Scan Files", "Manual", "*.scan", [["NAME"], ["VALUE"]], ValidateNameKey, cancellationToken) |
| 177 | return | 호출자에게 값 또는 제어를 반환합니다: return CheckCsvValueFiles("Manual Scan Files", "Manual", "*.scan", [["NAME"], ["VALUE"]], ValidateNameKey, cancellationToken); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CheckCsvValueFiles` · L180–224

[Drilling.File/JHMI/CConfigStructureFile.cs:180–224](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L180-L224)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS Drilling.File.JHMI.CConfigStructureFile.CheckCsvValueFiles(string, string, string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyList<string>>, System.Action<string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>>, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS |
| 소속 타입 | source:Drilling.File/JHMI/CConfigStructureFile.cs:95:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| itemName | string | None | False /  |
| relativeDirectory | string | None | False /  |
| pattern | string | None | False /  |
| requiredHeaderGroups | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyList<string>> | None | False /  |
| rowValidator | System.Action<string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>> | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/JHMI/CConfigStructureFile.cs:177–177](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L177-L177) | CheckCsvValueFiles | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 189 | GetPath | resolved | string Drilling.File.JHMI.CConfigStructureFile.GetPath(string) · Drilling.File/JHMI/CConfigStructureFile.cs:284 |
| 190 | Directory.Exists | resolved | bool System.IO.Directory.Exists(string?) |
| 192 | new ST_CONFIG_FILE_STATUS | resolved | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS.ST_CONFIG_FILE_STATUS(string, string, bool, bool, bool, string) · Drilling.Common/Managers/CManager.cs:769 |
| 200 | Directory.EnumerateFiles(directory, pattern).OrderBy(SelectPath, StringComparer.OrdinalIgnoreCase).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 200 | Directory.EnumerateFiles(directory, pattern).OrderBy | resolved | System.Linq.IOrderedEnumerable<string> System.Collections.Generic.IEnumerable<string>.OrderBy<string, string>(System.Func<string, string>, System.Collections.Generic.IComparer<string>?) |
| 200 | Directory.EnumerateFiles | resolved | System.Collections.Generic.IEnumerable<string> System.IO.Directory.EnumerateFiles(string, string) |
| 203 | new ST_CONFIG_FILE_STATUS | resolved | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS.ST_CONFIG_FILE_STATUS(string, string, bool, bool, bool, string) · Drilling.Common/Managers/CManager.cs:769 |
| 211 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 212 | CCsvParser.ValidateRequiredHeaders | resolved | void Drilling.File.Parser.CCsvParser.ValidateRequiredHeaders(string, string, System.Collections.Generic.IEnumerable<System.Collections.Generic.IEnumerable<string>>) · Drilling.File/Parser/CCsvParser.cs:280 |
| 213 | CCsvParser.Read | resolved | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>> Drilling.File.Parser.CCsvParser.Read(string) · Drilling.File/Parser/CCsvParser.cs:12 |
| 214 | rowValidator | resolved · 동적 구현 선택 가능 | void System.Action<string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>>.Invoke(string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>) |
| 218 | new ST_CONFIG_FILE_STATUS | resolved | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS.ST_CONFIG_FILE_STATUS(string, string, bool, bool, bool, string) · Drilling.Common/Managers/CManager.cs:769 |
| 222 | new ST_CONFIG_FILE_STATUS | resolved | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS.ST_CONFIG_FILE_STATUS(string, string, bool, bool, bool, string) · Drilling.Common/Managers/CManager.cs:769 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetPath(relativeDirectory) |
| 189 | local-declaration | 지역 변수를 선언합니다: var directory = GetPath(relativeDirectory); |
| 189 | variable-initializer | 변수의 초기값을 지정합니다: directory = GetPath(relativeDirectory) |
| 190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Exists(directory) |
| 190 | if | 조건에 따라 분기합니다: if (!Directory.Exists(directory)) |
| 192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_CONFIG_FILE_STATUS(itemName, directory, false, false, true, "Optional value directory is not created yet.") |
| 192 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_CONFIG_FILE_STATUS(itemName, directory, false, false, true, "Optional value directory is not created yet."); |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateFiles(directory, pattern).OrderBy(SelectPath, StringComparer.OrdinalIgnoreCase).ToArray() |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateFiles(directory, pattern).OrderBy(SelectPath, StringComparer.OrdinalIgnoreCase) |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateFiles(directory, pattern) |
| 200 | local-declaration | 지역 변수를 선언합니다: var files = Directory.EnumerateFiles(directory, pattern).OrderBy(SelectPath, StringComparer.OrdinalIgnoreCase).ToArray(); |
| 200 | variable-initializer | 변수의 초기값을 지정합니다: files = Directory.EnumerateFiles(directory, pattern).OrderBy(SelectPath, StringComparer.OrdinalIgnoreCase).ToArray() |
| 201 | if | 조건에 따라 분기합니다: if (files.Length == 0) |
| 203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_CONFIG_FILE_STATUS(itemName, directory, false, true, true, "No value file yet.") |
| 203 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_CONFIG_FILE_STATUS(itemName, directory, false, true, true, "No value file yet."); |
| 206 | try | 예외 처리 범위입니다: try |
| 208 | local-declaration | 지역 변수를 선언합니다: var rowCount = 0; |
| 208 | variable-initializer | 변수의 초기값을 지정합니다: rowCount = 0 |
| 209 | foreach | 컬렉션 요소를 순회합니다: foreach (var file in files) |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.ValidateRequiredHeaders(file, itemName, requiredHeaderGroups) |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Read(file) |
| 213 | local-declaration | 지역 변수를 선언합니다: var rows = CCsvParser.Read(file); |
| 213 | variable-initializer | 변수의 초기값을 지정합니다: rows = CCsvParser.Read(file) |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rowValidator(itemName, rows) |
| 215 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: rowCount += rows.Count |
| 218 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_CONFIG_FILE_STATUS(itemName, directory, false, true, true, $"CSV value files OK. Files={files.Length}, Rows={rowCount}.") |
| 218 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_CONFIG_FILE_STATUS(itemName, directory, false, true, true, $"CSV value files OK. Files={files.Length}, Rows={rowCount}."); |
| 220 | catch | 지정 예외를 처리합니다: catch (Exception ex) when (ex is InvalidDataException or IOException or UnauthorizedAccessException) |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_CONFIG_FILE_STATUS(itemName, directory, false, true, false, ex.Message) |
| 222 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_CONFIG_FILE_STATUS(itemName, directory, false, true, false, ex.Message); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CheckCsvValueFiles"]
 N0["L190 if"]
 M -->|포함| N0
 N1["L201 if"]
 M -->|포함| N1
 N2["L206 try"]
 M -->|포함| N2
 N3["L209 foreach"]
 N2 -->|포함| N3
 N4["L220 catch"]
 N2 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectPath` · L195–198

[Drilling.File/JHMI/CConfigStructureFile.cs:195–198](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L195-L198)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectPath(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/JHMI/CConfigStructureFile.cs:95:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 197 | return | 호출자에게 값 또는 제어를 반환합니다: return path; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CheckLineValueFiles` · L226–282

[Drilling.File/JHMI/CConfigStructureFile.cs:226–282](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L226-L282)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS Drilling.File.JHMI.CConfigStructureFile.CheckLineValueFiles(string, string, string, System.Func<System.Collections.Generic.IReadOnlyList<string>, bool>, string, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS |
| 소속 타입 | source:Drilling.File/JHMI/CConfigStructureFile.cs:95:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| itemName | string | None | False /  |
| relativeDirectory | string | None | False /  |
| pattern | string | None | False /  |
| lineValidator | System.Func<System.Collections.Generic.IReadOnlyList<string>, bool> | None | False /  |
| invalidMessage | string | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/JHMI/CConfigStructureFile.cs:172–172](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L172-L172) | CheckLineValueFiles | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 235 | GetPath | resolved | string Drilling.File.JHMI.CConfigStructureFile.GetPath(string) · Drilling.File/JHMI/CConfigStructureFile.cs:284 |
| 236 | Directory.Exists | resolved | bool System.IO.Directory.Exists(string?) |
| 238 | new ST_CONFIG_FILE_STATUS | resolved | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS.ST_CONFIG_FILE_STATUS(string, string, bool, bool, bool, string) · Drilling.Common/Managers/CManager.cs:769 |
| 246 | Directory.EnumerateFiles(directory, pattern).OrderBy(SelectPath, StringComparer.OrdinalIgnoreCase).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 246 | Directory.EnumerateFiles(directory, pattern).OrderBy | resolved | System.Linq.IOrderedEnumerable<string> System.Collections.Generic.IEnumerable<string>.OrderBy<string, string>(System.Func<string, string>, System.Collections.Generic.IComparer<string>?) |
| 246 | Directory.EnumerateFiles | resolved | System.Collections.Generic.IEnumerable<string> System.IO.Directory.EnumerateFiles(string, string) |
| 249 | new ST_CONFIG_FILE_STATUS | resolved | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS.ST_CONFIG_FILE_STATUS(string, string, bool, bool, bool, string) · Drilling.Common/Managers/CManager.cs:769 |
| 257 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 259 | CCsvParser.ReadLines | resolved | System.Collections.Generic.IReadOnlyList<string> Drilling.File.Parser.CCsvParser.ReadLines(string) · Drilling.File/Parser/CCsvParser.cs:147 |
| 262 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 268 | SplitCsvLine | resolved | System.Collections.Generic.IReadOnlyList<string> Drilling.File.JHMI.CConfigStructureFile.SplitCsvLine(string, string, int) · Drilling.File/JHMI/CConfigStructureFile.cs:401 |
| 269 | lineValidator | resolved · 동적 구현 선택 가능 | bool System.Func<System.Collections.Generic.IReadOnlyList<string>, bool>.Invoke(System.Collections.Generic.IReadOnlyList<string>) |
| 271 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 271 | Path.GetFileName | resolved | string? System.IO.Path.GetFileName(string?) |
| 276 | new ST_CONFIG_FILE_STATUS | resolved | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS.ST_CONFIG_FILE_STATUS(string, string, bool, bool, bool, string) · Drilling.Common/Managers/CManager.cs:769 |
| 280 | new ST_CONFIG_FILE_STATUS | resolved | Drilling.Common.Managers.ST_CONFIG_FILE_STATUS.ST_CONFIG_FILE_STATUS(string, string, bool, bool, bool, string) · Drilling.Common/Managers/CManager.cs:769 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetPath(relativeDirectory) |
| 235 | local-declaration | 지역 변수를 선언합니다: var directory = GetPath(relativeDirectory); |
| 235 | variable-initializer | 변수의 초기값을 지정합니다: directory = GetPath(relativeDirectory) |
| 236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Exists(directory) |
| 236 | if | 조건에 따라 분기합니다: if (!Directory.Exists(directory)) |
| 238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_CONFIG_FILE_STATUS(itemName, directory, false, false, true, "Optional value directory is not created yet.") |
| 238 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_CONFIG_FILE_STATUS(itemName, directory, false, false, true, "Optional value directory is not created yet."); |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateFiles(directory, pattern).OrderBy(SelectPath, StringComparer.OrdinalIgnoreCase).ToArray() |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateFiles(directory, pattern).OrderBy(SelectPath, StringComparer.OrdinalIgnoreCase) |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateFiles(directory, pattern) |
| 246 | local-declaration | 지역 변수를 선언합니다: var files = Directory.EnumerateFiles(directory, pattern).OrderBy(SelectPath, StringComparer.OrdinalIgnoreCase).ToArray(); |
| 246 | variable-initializer | 변수의 초기값을 지정합니다: files = Directory.EnumerateFiles(directory, pattern).OrderBy(SelectPath, StringComparer.OrdinalIgnoreCase).ToArray() |
| 247 | if | 조건에 따라 분기합니다: if (files.Length == 0) |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_CONFIG_FILE_STATUS(itemName, directory, false, true, true, "No value file yet.") |
| 249 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_CONFIG_FILE_STATUS(itemName, directory, false, true, true, "No value file yet."); |
| 252 | try | 예외 처리 범위입니다: try |
| 254 | local-declaration | 지역 변수를 선언합니다: var lineCount = 0; |
| 254 | variable-initializer | 변수의 초기값을 지정합니다: lineCount = 0 |
| 255 | foreach | 컬렉션 요소를 순회합니다: foreach (var file in files) |
| 257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 258 | local-declaration | 지역 변수를 선언합니다: var lineNo = 0; |
| 258 | variable-initializer | 변수의 초기값을 지정합니다: lineNo = 0 |
| 259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.ReadLines(file) |
| 259 | foreach | 컬렉션 요소를 순회합니다: foreach (var line in CCsvParser.ReadLines(file)) |
| 262 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(line) |
| 262 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(line)) |
| 264 | continue | 다음 반복으로 진행합니다: continue; |
| 268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitCsvLine(line, file, lineNo) |
| 268 | local-declaration | 지역 변수를 선언합니다: var fields = SplitCsvLine(line, file, lineNo); |
| 268 | variable-initializer | 변수의 초기값을 지정합니다: fields = SplitCsvLine(line, file, lineNo) |
| 269 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lineValidator(fields) |
| 269 | if | 조건에 따라 분기합니다: if (!lineValidator(fields)) |
| 271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"{itemName} validation failed. {Path.GetFileName(file)} row {lineNo}: {invalidMessage}") |
| 271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(file) |
| 271 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"{itemName} validation failed. {Path.GetFileName(file)} row {lineNo}: {invalidMessage}"); |
| 276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_CONFIG_FILE_STATUS(itemName, directory, false, true, true, $"Line value files OK. Files={files.Length}, Lines={lineCount}.") |
| 276 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_CONFIG_FILE_STATUS(itemName, directory, false, true, true, $"Line value files OK. Files={files.Length}, Lines={lineCount}."); |
| 278 | catch | 지정 예외를 처리합니다: catch (Exception ex) when (ex is InvalidDataException or IOException or UnauthorizedAccessException) |
| 280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_CONFIG_FILE_STATUS(itemName, directory, false, true, false, ex.Message) |
| 280 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_CONFIG_FILE_STATUS(itemName, directory, false, true, false, ex.Message); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CheckLineValueFiles"]
 N0["L236 if"]
 M -->|포함| N0
 N1["L247 if"]
 M -->|포함| N1
 N2["L252 try"]
 M -->|포함| N2
 N3["L255 foreach"]
 N2 -->|포함| N3
 N4["L259 foreach"]
 N3 -->|포함| N4
 N5["L262 if"]
 N4 -->|포함| N5
 N6["L269 if"]
 N4 -->|포함| N6
 N7["L278 catch"]
 N2 -->|포함| N7
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectPath` · L241–244

[Drilling.File/JHMI/CConfigStructureFile.cs:241–244](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L241-L244)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectPath(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/JHMI/CConfigStructureFile.cs:95:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 243 | return | 호출자에게 값 또는 제어를 반환합니다: return path; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetPath` · L284–287

[Drilling.File/JHMI/CConfigStructureFile.cs:284–287](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L284-L287)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.JHMI.CConfigStructureFile.GetPath(string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/JHMI/CConfigStructureFile.cs:95:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| relativePath | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/JHMI/CConfigStructureFile.cs:113–113](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L113-L113) | GetPath | False |
| [Drilling.File/JHMI/CConfigStructureFile.cs:125–125](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L125-L125) | GetPath | False |
| [Drilling.File/JHMI/CConfigStructureFile.cs:146–146](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L146-L146) | GetPath | False |
| [Drilling.File/JHMI/CConfigStructureFile.cs:189–189](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L189-L189) | GetPath | False |
| [Drilling.File/JHMI/CConfigStructureFile.cs:235–235](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L235-L235) | GetPath | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 286 | NormalizePath | resolved | string Drilling.File.JHMI.CConfigStructureFile.NormalizePath(string) · Drilling.File/JHMI/CConfigStructureFile.cs:289 |
| 286 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 286 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizePath(Path.Combine(configRoot, relativePath)) |
| 286 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(configRoot, relativePath) |
| 286 | return | 호출자에게 값 또는 제어를 반환합니다: return NormalizePath(Path.Combine(configRoot, relativePath)); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NormalizePath` · L289–292

[Drilling.File/JHMI/CConfigStructureFile.cs:289–292](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L289-L292)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.JHMI.CConfigStructureFile.NormalizePath(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/JHMI/CConfigStructureFile.cs:95:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/JHMI/CConfigStructureFile.cs:105–105](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L105-L105) | NormalizePath | False |
| [Drilling.File/JHMI/CConfigStructureFile.cs:286–286](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L286-L286) | NormalizePath | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 291 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 291 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(path) |
| 291 | return | 호출자에게 값 또는 제어를 반환합니다: return Path.GetFullPath(path); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValidateTabNameKey` · L294–302

[Drilling.File/JHMI/CConfigStructureFile.cs:294–302](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L294-L302)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.JHMI.CConfigStructureFile.ValidateTabNameKey(string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/JHMI/CConfigStructureFile.cs:95:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| tableName | string | None | False /  |
| rows | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 301 | ValidateUniqueKey | resolved | void Drilling.File.JHMI.CConfigStructureFile.ValidateUniqueKey(string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>, System.Collections.Generic.IReadOnlyList<string>, System.Func<System.Collections.Generic.IReadOnlyDictionary<string, string>, string>) · Drilling.File/JHMI/CConfigStructureFile.cs:364 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateUniqueKey(tableName, rows, ["TAB", "NAME"], SelectValue) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectValue` · L296–299

[Drilling.File/JHMI/CConfigStructureFile.cs:296–299](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L296-L299)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectValue(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/JHMI/CConfigStructureFile.cs:95:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| row | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 298 | CCsvParser.Get(row, "TAB").Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 298 | CCsvParser.Get(row, "TAB").Trim | resolved | string string.Trim() |
| 298 | CCsvParser.Get | resolved | string Drilling.File.Parser.CCsvParser.Get(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) · Drilling.File/Parser/CCsvParser.cs:168 |
| 298 | CCsvParser.Get(row, "NAME").Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 298 | CCsvParser.Get(row, "NAME").Trim | resolved | string string.Trim() |
| 298 | CCsvParser.Get | resolved | string Drilling.File.Parser.CCsvParser.Get(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) · Drilling.File/Parser/CCsvParser.cs:168 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Get(row, "TAB").Trim().ToUpperInvariant() |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Get(row, "TAB").Trim() |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Get(row, "TAB") |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Get(row, "NAME").Trim().ToUpperInvariant() |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Get(row, "NAME").Trim() |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Get(row, "NAME") |
| 298 | return | 호출자에게 값 또는 제어를 반환합니다: return $"{CCsvParser.Get(row, "TAB").Trim().ToUpperInvariant()}&#124;{CCsvParser.Get(row, "NAME").Trim().ToUpperInvariant()}"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValidateDeviceNumberKey` · L304–312

[Drilling.File/JHMI/CConfigStructureFile.cs:304–312](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L304-L312)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.JHMI.CConfigStructureFile.ValidateDeviceNumberKey(string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/JHMI/CConfigStructureFile.cs:95:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| tableName | string | None | False /  |
| rows | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 311 | ValidateUniqueKey | resolved | void Drilling.File.JHMI.CConfigStructureFile.ValidateUniqueKey(string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>, System.Collections.Generic.IReadOnlyList<string>, System.Func<System.Collections.Generic.IReadOnlyDictionary<string, string>, string>) · Drilling.File/JHMI/CConfigStructureFile.cs:364 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 311 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateUniqueKey(tableName, rows, ["DEVICE", "NUMBER"], SelectValue) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectValue` · L306–309

[Drilling.File/JHMI/CConfigStructureFile.cs:306–309](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L306-L309)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectValue(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/JHMI/CConfigStructureFile.cs:95:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| row | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 308 | CCsvParser.Get(row, "DEVICE").Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 308 | CCsvParser.Get(row, "DEVICE").Trim | resolved | string string.Trim() |
| 308 | CCsvParser.Get | resolved | string Drilling.File.Parser.CCsvParser.Get(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) · Drilling.File/Parser/CCsvParser.cs:168 |
| 308 | GetFirstValue(row, "NUMBER", "NO").Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 308 | GetFirstValue(row, "NUMBER", "NO").Trim | resolved | string string.Trim() |
| 308 | GetFirstValue | resolved | string Drilling.File.JHMI.CConfigStructureFile.GetFirstValue(System.Collections.Generic.IReadOnlyDictionary<string, string>, params string[]) · Drilling.File/JHMI/CConfigStructureFile.cs:387 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Get(row, "DEVICE").Trim().ToUpperInvariant() |
| 308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Get(row, "DEVICE").Trim() |
| 308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Get(row, "DEVICE") |
| 308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetFirstValue(row, "NUMBER", "NO").Trim().ToUpperInvariant() |
| 308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetFirstValue(row, "NUMBER", "NO").Trim() |
| 308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetFirstValue(row, "NUMBER", "NO") |
| 308 | return | 호출자에게 값 또는 제어를 반환합니다: return $"{CCsvParser.Get(row, "DEVICE").Trim().ToUpperInvariant()}&#124;{GetFirstValue(row, "NUMBER", "NO").Trim().ToUpperInvariant()}"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValidateNameKey` · L314–322

[Drilling.File/JHMI/CConfigStructureFile.cs:314–322](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L314-L322)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.JHMI.CConfigStructureFile.ValidateNameKey(string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/JHMI/CConfigStructureFile.cs:95:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| tableName | string | None | False /  |
| rows | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 321 | ValidateUniqueKey | resolved | void Drilling.File.JHMI.CConfigStructureFile.ValidateUniqueKey(string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>, System.Collections.Generic.IReadOnlyList<string>, System.Func<System.Collections.Generic.IReadOnlyDictionary<string, string>, string>) · Drilling.File/JHMI/CConfigStructureFile.cs:364 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateUniqueKey(tableName, rows, ["NAME"], SelectValue) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectValue` · L316–319

[Drilling.File/JHMI/CConfigStructureFile.cs:316–319](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L316-L319)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectValue(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/JHMI/CConfigStructureFile.cs:95:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| row | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 318 | CCsvParser.Get(row, "NAME").Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 318 | CCsvParser.Get(row, "NAME").Trim | resolved | string string.Trim() |
| 318 | CCsvParser.Get | resolved | string Drilling.File.Parser.CCsvParser.Get(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) · Drilling.File/Parser/CCsvParser.cs:168 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 318 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Get(row, "NAME").Trim().ToUpperInvariant() |
| 318 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Get(row, "NAME").Trim() |
| 318 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Get(row, "NAME") |
| 318 | return | 호출자에게 값 또는 제어를 반환합니다: return CCsvParser.Get(row, "NAME").Trim().ToUpperInvariant(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValidateGroupKey` · L324–332

[Drilling.File/JHMI/CConfigStructureFile.cs:324–332](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L324-L332)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.JHMI.CConfigStructureFile.ValidateGroupKey(string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/JHMI/CConfigStructureFile.cs:95:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| tableName | string | None | False /  |
| rows | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 331 | ValidateUniqueKey | resolved | void Drilling.File.JHMI.CConfigStructureFile.ValidateUniqueKey(string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>, System.Collections.Generic.IReadOnlyList<string>, System.Func<System.Collections.Generic.IReadOnlyDictionary<string, string>, string>) · Drilling.File/JHMI/CConfigStructureFile.cs:364 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 331 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateUniqueKey(tableName, rows, ["GROUP", "KEY"], SelectValue) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectValue` · L326–329

[Drilling.File/JHMI/CConfigStructureFile.cs:326–329](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L326-L329)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectValue(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/JHMI/CConfigStructureFile.cs:95:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| row | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 328 | CCsvParser.Get(row, "GROUP").Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 328 | CCsvParser.Get(row, "GROUP").Trim | resolved | string string.Trim() |
| 328 | CCsvParser.Get | resolved | string Drilling.File.Parser.CCsvParser.Get(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) · Drilling.File/Parser/CCsvParser.cs:168 |
| 328 | CCsvParser.Get(row, "KEY").Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 328 | CCsvParser.Get(row, "KEY").Trim | resolved | string string.Trim() |
| 328 | CCsvParser.Get | resolved | string Drilling.File.Parser.CCsvParser.Get(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) · Drilling.File/Parser/CCsvParser.cs:168 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Get(row, "GROUP").Trim().ToUpperInvariant() |
| 328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Get(row, "GROUP").Trim() |
| 328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Get(row, "GROUP") |
| 328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Get(row, "KEY").Trim().ToUpperInvariant() |
| 328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Get(row, "KEY").Trim() |
| 328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Get(row, "KEY") |
| 328 | return | 호출자에게 값 또는 제어를 반환합니다: return $"{CCsvParser.Get(row, "GROUP").Trim().ToUpperInvariant()}&#124;{CCsvParser.Get(row, "KEY").Trim().ToUpperInvariant()}"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValidateIdKey` · L334–342

[Drilling.File/JHMI/CConfigStructureFile.cs:334–342](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L334-L342)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.JHMI.CConfigStructureFile.ValidateIdKey(string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/JHMI/CConfigStructureFile.cs:95:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| tableName | string | None | False /  |
| rows | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 341 | ValidateUniqueKey | resolved | void Drilling.File.JHMI.CConfigStructureFile.ValidateUniqueKey(string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>, System.Collections.Generic.IReadOnlyList<string>, System.Func<System.Collections.Generic.IReadOnlyDictionary<string, string>, string>) · Drilling.File/JHMI/CConfigStructureFile.cs:364 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 341 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateUniqueKey(tableName, rows, ["ID"], SelectValue) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectValue` · L336–339

[Drilling.File/JHMI/CConfigStructureFile.cs:336–339](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L336-L339)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectValue(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/JHMI/CConfigStructureFile.cs:95:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| row | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 338 | CCsvParser.Get(row, "ID").Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 338 | CCsvParser.Get(row, "ID").Trim | resolved | string string.Trim() |
| 338 | CCsvParser.Get | resolved | string Drilling.File.Parser.CCsvParser.Get(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) · Drilling.File/Parser/CCsvParser.cs:168 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 338 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Get(row, "ID").Trim().ToUpperInvariant() |
| 338 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Get(row, "ID").Trim() |
| 338 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Get(row, "ID") |
| 338 | return | 호출자에게 값 또는 제어를 반환합니다: return CCsvParser.Get(row, "ID").Trim().ToUpperInvariant(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValidateIndexKey` · L344–352

[Drilling.File/JHMI/CConfigStructureFile.cs:344–352](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L344-L352)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.JHMI.CConfigStructureFile.ValidateIndexKey(string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/JHMI/CConfigStructureFile.cs:95:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| tableName | string | None | False /  |
| rows | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 351 | ValidateUniqueKey | resolved | void Drilling.File.JHMI.CConfigStructureFile.ValidateUniqueKey(string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>, System.Collections.Generic.IReadOnlyList<string>, System.Func<System.Collections.Generic.IReadOnlyDictionary<string, string>, string>) · Drilling.File/JHMI/CConfigStructureFile.cs:364 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 351 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateUniqueKey(tableName, rows, ["INDEX"], SelectValue) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectValue` · L346–349

[Drilling.File/JHMI/CConfigStructureFile.cs:346–349](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L346-L349)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectValue(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/JHMI/CConfigStructureFile.cs:95:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| row | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 348 | CCsvParser.Get(row, "INDEX").Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 348 | CCsvParser.Get(row, "INDEX").Trim | resolved | string string.Trim() |
| 348 | CCsvParser.Get | resolved | string Drilling.File.Parser.CCsvParser.Get(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) · Drilling.File/Parser/CCsvParser.cs:168 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 348 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Get(row, "INDEX").Trim().ToUpperInvariant() |
| 348 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Get(row, "INDEX").Trim() |
| 348 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Get(row, "INDEX") |
| 348 | return | 호출자에게 값 또는 제어를 반환합니다: return CCsvParser.Get(row, "INDEX").Trim().ToUpperInvariant(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValidateStepKey` · L354–362

[Drilling.File/JHMI/CConfigStructureFile.cs:354–362](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L354-L362)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.JHMI.CConfigStructureFile.ValidateStepKey(string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/JHMI/CConfigStructureFile.cs:95:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| tableName | string | None | False /  |
| rows | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 361 | ValidateUniqueKey | resolved | void Drilling.File.JHMI.CConfigStructureFile.ValidateUniqueKey(string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>, System.Collections.Generic.IReadOnlyList<string>, System.Func<System.Collections.Generic.IReadOnlyDictionary<string, string>, string>) · Drilling.File/JHMI/CConfigStructureFile.cs:364 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 361 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateUniqueKey(tableName, rows, ["STEP"], SelectValue) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectValue` · L356–359

[Drilling.File/JHMI/CConfigStructureFile.cs:356–359](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L356-L359)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectValue(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/JHMI/CConfigStructureFile.cs:95:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| row | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 358 | CCsvParser.Get(row, "STEP").Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 358 | CCsvParser.Get(row, "STEP").Trim | resolved | string string.Trim() |
| 358 | CCsvParser.Get | resolved | string Drilling.File.Parser.CCsvParser.Get(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) · Drilling.File/Parser/CCsvParser.cs:168 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Get(row, "STEP").Trim().ToUpperInvariant() |
| 358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Get(row, "STEP").Trim() |
| 358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Get(row, "STEP") |
| 358 | return | 호출자에게 값 또는 제어를 반환합니다: return CCsvParser.Get(row, "STEP").Trim().ToUpperInvariant(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValidateUniqueKey` · L364–385

[Drilling.File/JHMI/CConfigStructureFile.cs:364–385](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L364-L385)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.JHMI.CConfigStructureFile.ValidateUniqueKey(string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>, System.Collections.Generic.IReadOnlyList<string>, System.Func<System.Collections.Generic.IReadOnlyDictionary<string, string>, string>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/JHMI/CConfigStructureFile.cs:95:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| tableName | string | None | False /  |
| rows | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>> | None | False /  |
| displayKeyNames | System.Collections.Generic.IReadOnlyList<string> | None | False /  |
| createKey | System.Func<System.Collections.Generic.IReadOnlyDictionary<string, string>, string> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/JHMI/CConfigStructureFile.cs:301–301](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L301-L301) | ValidateUniqueKey | False |
| [Drilling.File/JHMI/CConfigStructureFile.cs:311–311](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L311-L311) | ValidateUniqueKey | False |
| [Drilling.File/JHMI/CConfigStructureFile.cs:321–321](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L321-L321) | ValidateUniqueKey | False |
| [Drilling.File/JHMI/CConfigStructureFile.cs:331–331](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L331-L331) | ValidateUniqueKey | False |
| [Drilling.File/JHMI/CConfigStructureFile.cs:341–341](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L341-L341) | ValidateUniqueKey | False |
| [Drilling.File/JHMI/CConfigStructureFile.cs:351–351](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L351-L351) | ValidateUniqueKey | False |
| [Drilling.File/JHMI/CConfigStructureFile.cs:361–361](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L361-L361) | ValidateUniqueKey | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 371 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEqualityComparer<string>?) |
| 374 | createKey | resolved · 동적 구현 선택 가능 | string System.Func<System.Collections.Generic.IReadOnlyDictionary<string, string>, string>.Invoke(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| 375 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 375 | key.Replace | resolved | string string.Replace(string, string?, System.StringComparison) |
| 380 | keys.Add | resolved | bool System.Collections.Generic.HashSet<string>.Add(string) |
| 382 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 382 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 371 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(StringComparer.OrdinalIgnoreCase) |
| 371 | local-declaration | 지역 변수를 선언합니다: var keys = new HashSet<string>(StringComparer.OrdinalIgnoreCase); |
| 371 | variable-initializer | 변수의 초기값을 지정합니다: keys = new HashSet<string>(StringComparer.OrdinalIgnoreCase) |
| 372 | foreach | 컬렉션 요소를 순회합니다: foreach (var row in rows) |
| 374 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: createKey(row) |
| 374 | local-declaration | 지역 변수를 선언합니다: var key = createKey(row); |
| 374 | variable-initializer | 변수의 초기값을 지정합니다: key = createKey(row) |
| 375 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(key.Replace("&#124;", "", StringComparison.Ordinal)) |
| 375 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: key.Replace("&#124;", "", StringComparison.Ordinal) |
| 375 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(key.Replace("&#124;", "", StringComparison.Ordinal))) |
| 377 | continue | 다음 반복으로 진행합니다: continue; |
| 380 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Add(key) |
| 380 | if | 조건에 따라 분기합니다: if (!keys.Add(key)) |
| 382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"{tableName} validation failed. Duplicated key: {string.Join("+", displayKeyNames)}={key}") |
| 382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("+", displayKeyNames) |
| 382 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"{tableName} validation failed. Duplicated key: {string.Join("+", displayKeyNames)}={key}"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ValidateUniqueKey"]
 N0["L372 foreach"]
 M -->|포함| N0
 N1["L375 if"]
 N0 -->|포함| N1
 N2["L380 if"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetFirstValue` · L387–399

[Drilling.File/JHMI/CConfigStructureFile.cs:387–399](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L387-L399)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.JHMI.CConfigStructureFile.GetFirstValue(System.Collections.Generic.IReadOnlyDictionary<string, string>, params string[]) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/JHMI/CConfigStructureFile.cs:95:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| row | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| names | string[] | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/JHMI/CConfigStructureFile.cs:308–308](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L308-L308) | GetFirstValue | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 391 | CCsvParser.Get | resolved | string Drilling.File.Parser.CCsvParser.Get(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) · Drilling.File/Parser/CCsvParser.cs:168 |
| 392 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 389 | foreach | 컬렉션 요소를 순회합니다: foreach (var name in names) |
| 391 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Get(row, name) |
| 391 | local-declaration | 지역 변수를 선언합니다: var value = CCsvParser.Get(row, name); |
| 391 | variable-initializer | 변수의 초기값을 지정합니다: value = CCsvParser.Get(row, name) |
| 392 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(value) |
| 392 | if | 조건에 따라 분기합니다: if (!string.IsNullOrWhiteSpace(value)) |
| 394 | return | 호출자에게 값 또는 제어를 반환합니다: return value; |
| 398 | return | 호출자에게 값 또는 제어를 반환합니다: return ""; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetFirstValue"]
 N0["L389 foreach"]
 M -->|포함| N0
 N1["L392 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SplitCsvLine` · L401–439

[Drilling.File/JHMI/CConfigStructureFile.cs:401–439](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L401-L439)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.File.JHMI.CConfigStructureFile.SplitCsvLine(string, string, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.File/JHMI/CConfigStructureFile.cs:95:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| line | string | None | False /  |
| path | string | None | False /  |
| lineNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/JHMI/CConfigStructureFile.cs:268–268](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L268-L268) | SplitCsvLine | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 403 | new List<string> | resolved | System.Collections.Generic.List<string>.List() |
| 404 | new System.Text.StringBuilder | resolved | System.Text.StringBuilder.StringBuilder() |
| 413 | value.Append | resolved | System.Text.StringBuilder System.Text.StringBuilder.Append(char) |
| 423 | fields.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 423 | value.ToString | resolved · 동적 구현 선택 가능 | string System.Text.StringBuilder.ToString() |
| 424 | value.Clear | resolved | System.Text.StringBuilder System.Text.StringBuilder.Clear() |
| 428 | value.Append | resolved | System.Text.StringBuilder System.Text.StringBuilder.Append(char) |
| 432 | fields.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 432 | value.ToString | resolved · 동적 구현 선택 가능 | string System.Text.StringBuilder.ToString() |
| 435 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 435 | Path.GetFileName | resolved | string? System.IO.Path.GetFileName(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<string>() |
| 403 | local-declaration | 지역 변수를 선언합니다: var fields = new List<string>(); |
| 403 | variable-initializer | 변수의 초기값을 지정합니다: fields = new List<string>() |
| 404 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new System.Text.StringBuilder() |
| 404 | local-declaration | 지역 변수를 선언합니다: var value = new System.Text.StringBuilder(); |
| 404 | variable-initializer | 변수의 초기값을 지정합니다: value = new System.Text.StringBuilder() |
| 405 | local-declaration | 지역 변수를 선언합니다: var inQuotes = false; |
| 405 | variable-initializer | 변수의 초기값을 지정합니다: inQuotes = false |
| 406 | variable-initializer | 변수의 초기값을 지정합니다: index = 0 |
| 406 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 0; index < line.Length; index++) |
| 408 | local-declaration | 지역 변수를 선언합니다: var current = line[index]; |
| 408 | variable-initializer | 변수의 초기값을 지정합니다: current = line[index] |
| 409 | if | 조건에 따라 분기합니다: if (current == '"') |
| 411 | if | 조건에 따라 분기합니다: if (inQuotes && index + 1 < line.Length && line[index + 1] == '"') |
| 413 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Append('"') |
| 416 | else | 앞 조건이 거짓인 경로입니다: else |
| 418 | assignment | 값을 대상에 대입합니다: inQuotes = !inQuotes |
| 421 | else | 앞 조건이 거짓인 경로입니다: else |
| 421 | if | 조건에 따라 분기합니다: if (current == ',' && !inQuotes) |
| 423 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields.Add(value.ToString()) |
| 423 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.ToString() |
| 424 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Clear() |
| 426 | else | 앞 조건이 거짓인 경로입니다: else |
| 428 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Append(current) |
| 432 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields.Add(value.ToString()) |
| 432 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.ToString() |
| 433 | if | 조건에 따라 분기합니다: if (inQuotes) |
| 435 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"CSV validation failed. {Path.GetFileName(path)} row {lineNo} has an unterminated quoted value.") |
| 435 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(path) |
| 435 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"CSV validation failed. {Path.GetFileName(path)} row {lineNo} has an unterminated quoted value."); |
| 438 | return | 호출자에게 값 또는 제어를 반환합니다: return fields; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SplitCsvLine"]
 N0["L406 for"]
 M -->|포함| N0
 N1["L409 if"]
 N0 -->|포함| N1
 N2["L411 if"]
 N1 -->|포함| N2
 N3["L416 else"]
 N2 -->|포함| N3
 N4["L421 else"]
 N1 -->|포함| N4
 N5["L421 if"]
 N1 -->|포함| N5
 N6["L426 else"]
 N4 -->|포함| N6
 N7["L433 if"]
 M -->|포함| N7
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Csv` · L441–449

[Drilling.File/JHMI/CConfigStructureFile.cs:441–449](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L441-L449)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.File.JHMI.CConfigStructureFile.ST_REQUIRED_CSV Drilling.File.JHMI.CConfigStructureFile.Csv(string, string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyList<string>>, System.Action<string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.File.JHMI.CConfigStructureFile.ST_REQUIRED_CSV |
| 소속 타입 | source:Drilling.File/JHMI/CConfigStructureFile.cs:95:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| itemName | string | None | False /  |
| relativePath | string | None | False /  |
| requiredHeaderGroups | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyList<string>> | None | False /  |
| rowValidator | System.Action<string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/JHMI/CConfigStructureFile.cs:12–34](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L12-L34) | Csv | False |
| [Drilling.File/JHMI/CConfigStructureFile.cs:36–36](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L36-L36) | Csv | False |
| [Drilling.File/JHMI/CConfigStructureFile.cs:38–56](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L38-L56) | Csv | False |
| [Drilling.File/JHMI/CConfigStructureFile.cs:58–63](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L58-L63) | Csv | False |
| [Drilling.File/JHMI/CConfigStructureFile.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L65-L65) | Csv | False |
| [Drilling.File/JHMI/CConfigStructureFile.cs:67–67](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L67-L67) | Csv | False |
| [Drilling.File/JHMI/CConfigStructureFile.cs:69–69](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L69-L69) | Csv | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 448 | new ST_REQUIRED_CSV | resolved | Drilling.File.JHMI.CConfigStructureFile.ST_REQUIRED_CSV.ST_REQUIRED_CSV(string, string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyList<string>>, System.Action<string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>>) · Drilling.File/JHMI/CConfigStructureFile.cs:461 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 448 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_REQUIRED_CSV(itemName, relativePath, requiredHeaderGroups, rowValidator) |
| 448 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_REQUIRED_CSV(itemName, relativePath, requiredHeaderGroups, rowValidator); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValueCsv` · L451–459

[Drilling.File/JHMI/CConfigStructureFile.cs:451–459](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L451-L459)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.File.JHMI.CConfigStructureFile.ST_VALUE_CSV Drilling.File.JHMI.CConfigStructureFile.ValueCsv(string, string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyList<string>>, System.Action<string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.File.JHMI.CConfigStructureFile.ST_VALUE_CSV |
| 소속 타입 | source:Drilling.File/JHMI/CConfigStructureFile.cs:95:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| itemName | string | None | False /  |
| relativePath | string | None | False /  |
| requiredHeaderGroups | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyList<string>> | None | False /  |
| rowValidator | System.Action<string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/JHMI/CConfigStructureFile.cs:72–72](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L72-L72) | ValueCsv | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 458 | new ST_VALUE_CSV | resolved | Drilling.File.JHMI.CConfigStructureFile.ST_VALUE_CSV.ST_VALUE_CSV(string, string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyList<string>>, System.Action<string, System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>>>) · Drilling.File/JHMI/CConfigStructureFile.cs:467 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 458 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_VALUE_CSV(itemName, relativePath, requiredHeaderGroups, rowValidator) |
| 458 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_VALUE_CSV(itemName, relativePath, requiredHeaderGroups, rowValidator); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.File/JHMI/CConfigStructureFile.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
