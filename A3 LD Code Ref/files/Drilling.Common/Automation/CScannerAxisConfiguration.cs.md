# Drilling.Common/Automation/CScannerAxisConfiguration.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 9864b096b93ac57652014d5b64393d6f3bd50097 |
| 원본 SHA256 | afd3212f1e713ceb712a4da4c3e2a9e09af6fccd84386c951337c684e2bfe4e2 |
| 파일 분류 | code |
| 원본 크기/행 | 13,267 bytes / 339 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../diagrams/files/8c2e07dbb006ef66ff56.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CScannerAxisConfiguration | ClassDeclaration | 6–328 | CScannerAxisConfiguration |
| ST_SCANNER_AXIS_SETTING | RecordStructDeclaration | 330–339 | ST_SCANNER_AXIS_SETTING |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| ControllerAxisMismatchTitle | MethodDeclaration | L8–9 | string Drilling.Common.Automation.CScannerAxisConfiguration.ControllerAxisMismatchTitle(int) |
| GetControllerAxisMismatch | MethodDeclaration | L11–29 | string? Drilling.Common.Automation.CScannerAxisConfiguration.GetControllerAxisMismatch(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, int, System.Collections.Generic.IReadOnlyList<string>) |
| BuildAxisDefinitions | MethodDeclaration | L31–50 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING> Drilling.Common.Automation.CScannerAxisConfiguration.BuildAxisDefinitions(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, int) |
| BuildAxisDefinitions | MethodDeclaration | L52–71 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING> Drilling.Common.Automation.CScannerAxisConfiguration.BuildAxisDefinitions(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) |
| AppendScannerZAxisDefinition | MethodDeclaration | L73–83 | void Drilling.Common.Automation.CScannerAxisConfiguration.AppendScannerZAxisDefinition(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, int, int, int, System.Collections.Generic.List<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING>) |
| AppendScannerZAxisDefinition | MethodDeclaration | L85–95 | void Drilling.Common.Automation.CScannerAxisConfiguration.AppendScannerZAxisDefinition(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, int, int, System.Collections.Generic.List<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING>) |
| CreateUnusedAxisDefinition | MethodDeclaration | L97–100 | Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING Drilling.Common.Automation.CScannerAxisConfiguration.CreateUnusedAxisDefinition(int, int, string, int) |
| CreateAxisDefinition | MethodDeclaration | L102–112 | Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING Drilling.Common.Automation.CScannerAxisConfiguration.CreateAxisDefinition(int, int, string, string, int, bool) |
| ValidateConfiguredAxisName | MethodDeclaration | L114–132 | string Drilling.Common.Automation.CScannerAxisConfiguration.ValidateConfiguredAxisName(int, string, string) |
| IsAllAsciiDigits | MethodDeclaration | L134–150 | bool Drilling.Common.Automation.CScannerAxisConfiguration.IsAllAsciiDigits(string) |
| IsAutomationAxisName | MethodDeclaration | L152–168 | bool Drilling.Common.Automation.CScannerAxisConfiguration.IsAutomationAxisName(string) |
| BuildEnabledHeadNumbers | MethodDeclaration | L170–182 | System.Collections.Generic.IReadOnlyList<int> Drilling.Common.Automation.CScannerAxisConfiguration.BuildEnabledHeadNumbers(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, int) |
| IsHeadEnabled | MethodDeclaration | L184–187 | bool Drilling.Common.Automation.CScannerAxisConfiguration.IsHeadEnabled(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, int) |
| IsHeadEnabled | MethodDeclaration | L189–192 | bool Drilling.Common.Automation.CScannerAxisConfiguration.IsHeadEnabled(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) |
| ReadHeadSettingText | MethodDeclaration | L194–215 | string Drilling.Common.Automation.CScannerAxisConfiguration.ReadHeadSettingText(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, string, int, params string[]) |
| ReadHeadSettingBool | MethodDeclaration | L217–245 | bool Drilling.Common.Automation.CScannerAxisConfiguration.ReadHeadSettingBool(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, bool, int, params string[]) |
| ReadHeadSettingInt | MethodDeclaration | L247–268 | int Drilling.Common.Automation.CScannerAxisConfiguration.ReadHeadSettingInt(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, int, int, params string[]) |
| ReadHeadSettingText | MethodDeclaration | L270–283 | string Drilling.Common.Automation.CScannerAxisConfiguration.ReadHeadSettingText(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, int, params string[]) |
| ReadHeadSettingBool | MethodDeclaration | L285–310 | bool Drilling.Common.Automation.CScannerAxisConfiguration.ReadHeadSettingBool(System.Collections.Generic.IReadOnlyDictionary<string, string>, bool, int, params string[]) |
| ReadHeadSettingInt | MethodDeclaration | L312–325 | int Drilling.Common.Automation.CScannerAxisConfiguration.ReadHeadSettingInt(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, int, params string[]) |
| NormalizeHeadNo | MethodDeclaration | L327–327 | int Drilling.Common.Automation.CScannerAxisConfiguration.NormalizeHeadNo(int) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `ControllerAxisMismatchTitle` · L8–9

[Drilling.Common/Automation/CScannerAxisConfiguration.cs:8–9](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L8-L9)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Automation.CScannerAxisConfiguration.ControllerAxisMismatchTitle(int) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Automation/CScannerAxisConfiguration.cs:194:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| automationNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Automation/CScannerAxisConfiguration.cs:27–27](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L27-L27) | ControllerAxisMismatchTitle | False |
| [Drilling.UI/Menu/Menus/CMenuSetting.cs:355–355](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuSetting.cs#L355-L355) | CScannerAxisConfiguration.ControllerAxisMismatchTitle | False |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetControllerAxisMismatch` · L11–29

[Drilling.Common/Automation/CScannerAxisConfiguration.cs:11–29](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L11-L29)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.Common.Automation.CScannerAxisConfiguration.GetControllerAxisMismatch(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, int, System.Collections.Generic.IReadOnlyList<string>) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.Common/Automation/CScannerAxisConfiguration.cs:194:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| settings | System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER> | None | False /  |
| automationNo | int | None | False /  |
| controllerAxes | System.Collections.Generic.IReadOnlyList<string> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Managers/CManager.cs:104–104](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Managers/CManager.cs#L104-L104) | CScannerAxisConfiguration.GetControllerAxisMismatch | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 14 | controllerAxes.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 15 | BuildEnabledHeadNumbers(settings) .SelectMany(headNo => BuildAxisDefinitions(settings, headNo)) .Where(axis => axis.IsUsed && axis.AutomationNo == automationNo) .Where(axis => axis.ConfigurationError.Length != 0 &#124;&#124; !actual.Contains(axis.AxisReference)) .Select(axis => axis.ConfigurationError.Length != 0 ? axis.ConfigurationError : $"H{axis.HeadNo:0… | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 15 | BuildEnabledHeadNumbers(settings) .SelectMany(headNo => BuildAxisDefinitions(settings, headNo)) .Where(axis => axis.IsUsed && axis.AutomationNo == automationNo) .Where(axis => axis.ConfigurationError.Length != 0 &#124;&#124; !actual.Contains(axis.AxisReference)) .Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING>.Select<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING, string>(System.Func<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING, string>) |
| 15 | BuildEnabledHeadNumbers(settings) .SelectMany(headNo => BuildAxisDefinitions(settings, headNo)) .Where(axis => axis.IsUsed && axis.AutomationNo == automationNo) .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING> System.Collections.Generic.IEnumerable<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING>.Where<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING>(System.Func<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING, bool>) |
| 15 | BuildEnabledHeadNumbers(settings) .SelectMany(headNo => BuildAxisDefinitions(settings, headNo)) .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING> System.Collections.Generic.IEnumerable<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING>.Where<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING>(System.Func<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING, bool>) |
| 15 | BuildEnabledHeadNumbers(settings) .SelectMany | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING> System.Collections.Generic.IEnumerable<int>.SelectMany<int, Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING>(System.Func<int, System.Collections.Generic.IEnumerable<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING>>) |
| 15 | BuildEnabledHeadNumbers | resolved | System.Collections.Generic.IReadOnlyList<int> Drilling.Common.Automation.CScannerAxisConfiguration.BuildEnabledHeadNumbers(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, int) · Drilling.Common/Automation/CScannerAxisConfiguration.cs:170 |
| 16 | BuildAxisDefinitions | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING> Drilling.Common.Automation.CScannerAxisConfiguration.BuildAxisDefinitions(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, int) · Drilling.Common/Automation/CScannerAxisConfiguration.cs:31 |
| 18 | actual.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 26 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 26 | actual.Order | resolved | System.Linq.IOrderedEnumerable<string> System.Collections.Generic.IEnumerable<string>.Order<string>(System.Collections.Generic.IComparer<string>?) |
| 27 | ControllerAxisMismatchTitle | resolved | string Drilling.Common.Automation.CScannerAxisConfiguration.ControllerAxisMismatchTitle(int) · Drilling.Common/Automation/CScannerAxisConfiguration.cs:8 |
| 28 | string.Join | resolved | string string.Join(string?, params string?[]) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: controllerAxes.ToHashSet(StringComparer.Ordinal) |
| 14 | local-declaration | 지역 변수를 선언합니다: var actual = controllerAxes.ToHashSet(StringComparer.Ordinal); |
| 14 | variable-initializer | 변수의 초기값을 지정합니다: actual = controllerAxes.ToHashSet(StringComparer.Ordinal) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildEnabledHeadNumbers(settings) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildEnabledHeadNumbers(settings) .SelectMany(headNo => BuildAxisDefinitions(settings, headNo)) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildEnabledHeadNumbers(settings) .SelectMany(headNo => BuildAxisDefinitions(settings, headNo)) .Where(axis => axis.IsUsed && axis.AutomationNo == automationNo) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildEnabledHeadNumbers(settings) .SelectMany(headNo => BuildAxisDefinitions(settings, headNo)) .Where(axis => axis.IsUsed && axis.AutomationNo == automationNo) .Where(axis => axis.ConfigurationError.Length != 0 &#124;&#124; !actu… |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildEnabledHeadNumbers(settings) .SelectMany(headNo => BuildAxisDefinitions(settings, headNo)) .Where(axis => axis.IsUsed && axis.AutomationNo == automationNo) .Where(axis => axis.ConfigurationError.Length != 0 &#124;&#124; !actu… |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildEnabledHeadNumbers(settings) .SelectMany(headNo => BuildAxisDefinitions(settings, headNo)) .Where(axis => axis.IsUsed && axis.AutomationNo == automationNo) .Where(axis => axis.ConfigurationError.Length != 0 &#124;&#124; !actu… |
| 15 | local-declaration | 지역 변수를 선언합니다: var mismatches = BuildEnabledHeadNumbers(settings) .SelectMany(headNo => BuildAxisDefinitions(settings, headNo)) .Where(axis => axis.IsUsed && axis.AutomationNo == automationNo) .Where(axis => axis.ConfigurationError.Length != 0 &#124; |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: mismatches = BuildEnabledHeadNumbers(settings) .SelectMany(headNo => BuildAxisDefinitions(settings, headNo)) .Where(axis => axis.IsUsed && axis.AutomationNo == automationNo) .Where(axis => axis.ConfigurationError.Length != 0 &#124;&#124; !a |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildAxisDefinitions(settings, headNo) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: actual.Contains(axis.AxisReference) |
| 19 | conditional-expression | 조건에 따라 결과식을 선택합니다: axis.ConfigurationError.Length != 0 ? axis.ConfigurationError : $"H{axis.HeadNo:00} {axis.AxisName}: {axis.AxisReference}" |
| 23 | if | 조건에 따라 분기합니다: if (mismatches.Length == 0) |
| 24 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(", ", actual.Order(StringComparer.Ordinal)) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: actual.Order(StringComparer.Ordinal) |
| 26 | conditional-expression | 조건에 따라 결과식을 선택합니다: actual.Count == 0 ? "없음" : string.Join(", ", actual.Order(StringComparer.Ordinal)) |
| 26 | local-declaration | 지역 변수를 선언합니다: var actualNames = actual.Count == 0 ? "없음" : string.Join(", ", actual.Order(StringComparer.Ordinal)); |
| 26 | variable-initializer | 변수의 초기값을 지정합니다: actualNames = actual.Count == 0 ? "없음" : string.Join(", ", actual.Order(StringComparer.Ordinal)) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ControllerAxisMismatchTitle(automationNo) |
| 27 | return | 호출자에게 값 또는 제어를 반환합니다: return $"{ControllerAxisMismatchTitle(automationNo)}\n\n" + $"Setting 축 확인:\n{string.Join("\n", mismatches)}\n\nA1Studio 축 목록: {actualNames}"; |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("\n", mismatches) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetControllerAxisMismatch"]
 N0["L23 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildAxisDefinitions` · L31–50

[Drilling.Common/Automation/CScannerAxisConfiguration.cs:31–50](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L31-L50)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING> Drilling.Common.Automation.CScannerAxisConfiguration.BuildAxisDefinitions(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, int) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING> |
| 소속 타입 | source:Drilling.Common/Automation/CScannerAxisConfiguration.cs:194:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| settings | System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER> | None | False /  |
| headNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Alarm/CAlarmManager.cs:609–609](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Alarm/CAlarmManager.cs#L609-L609) | CScannerAxisConfiguration.BuildAxisDefinitions | False |
| [Drilling.Common/Automation/CScannerAxisConfiguration.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L16-L16) | BuildAxisDefinitions | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:261–261](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/CPowerMeasureRun.cs#L261-L261) | CScannerAxisConfiguration.BuildAxisDefinitions | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:3830–3830](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L3830-L3830) | CScannerAxisConfiguration.BuildAxisDefinitions | False |
| [Drilling.UI/Menu/Menus/CScannerStatusSnapshotReader.cs:121–121](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CScannerStatusSnapshotReader.cs#L121-L121) | CScannerAxisConfiguration.BuildAxisDefinitions | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 33 | NormalizeHeadNo | resolved | int Drilling.Common.Automation.CScannerAxisConfiguration.NormalizeHeadNo(int) · Drilling.Common/Automation/CScannerAxisConfiguration.cs:327 |
| 34 | IsHeadEnabled | resolved | bool Drilling.Common.Automation.CScannerAxisConfiguration.IsHeadEnabled(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, int) · Drilling.Common/Automation/CScannerAxisConfiguration.cs:184 |
| 39 | ReadHeadSettingInt | resolved | int Drilling.Common.Automation.CScannerAxisConfiguration.ReadHeadSettingInt(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, int, int, params string[]) · Drilling.Common/Automation/CScannerAxisConfiguration.cs:247 |
| 40 | ReadHeadSettingText | resolved | string Drilling.Common.Automation.CScannerAxisConfiguration.ReadHeadSettingText(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, string, int, params string[]) · Drilling.Common/Automation/CScannerAxisConfiguration.cs:194 |
| 41 | ReadHeadSettingText | resolved | string Drilling.Common.Automation.CScannerAxisConfiguration.ReadHeadSettingText(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, string, int, params string[]) · Drilling.Common/Automation/CScannerAxisConfiguration.cs:194 |
| 42 | ReadHeadSettingInt | resolved | int Drilling.Common.Automation.CScannerAxisConfiguration.ReadHeadSettingInt(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, int, int, params string[]) · Drilling.Common/Automation/CScannerAxisConfiguration.cs:247 |
| 43 | new List<ST_SCANNER_AXIS_SETTING> | resolved | System.Collections.Generic.List<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING>.List(int) |
| 45 | CreateAxisDefinition | resolved | Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING Drilling.Common.Automation.CScannerAxisConfiguration.CreateAxisDefinition(int, int, string, string, int, bool) · Drilling.Common/Automation/CScannerAxisConfiguration.cs:102 |
| 46 | CreateAxisDefinition | resolved | Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING Drilling.Common.Automation.CScannerAxisConfiguration.CreateAxisDefinition(int, int, string, string, int, bool) · Drilling.Common/Automation/CScannerAxisConfiguration.cs:102 |
| 48 | AppendScannerZAxisDefinition | resolved | void Drilling.Common.Automation.CScannerAxisConfiguration.AppendScannerZAxisDefinition(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, int, int, int, System.Collections.Generic.List<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING>) · Drilling.Common/Automation/CScannerAxisConfiguration.cs:73 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeHeadNo(headNo) |
| 33 | local-declaration | 지역 변수를 선언합니다: var normalizedHeadNo = NormalizeHeadNo(headNo); |
| 33 | variable-initializer | 변수의 초기값을 지정합니다: normalizedHeadNo = NormalizeHeadNo(headNo) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsHeadEnabled(settings, normalizedHeadNo) |
| 34 | if | 조건에 따라 분기합니다: if (!IsHeadEnabled(settings, normalizedHeadNo)) |
| 36 | return | 호출자에게 값 또는 제어를 반환합니다: return[]; |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadHeadSettingInt(settings, normalizedHeadNo <= 4 ? 0 : 1, normalizedHeadNo, "AUTOMATION_NO") |
| 39 | conditional-expression | 조건에 따라 결과식을 선택합니다: normalizedHeadNo <= 4 ? 0 : 1 |
| 39 | local-declaration | 지역 변수를 선언합니다: var automationNo = ReadHeadSettingInt(settings, normalizedHeadNo <= 4 ? 0 : 1, normalizedHeadNo, "AUTOMATION_NO"); |
| 39 | variable-initializer | 변수의 초기값을 지정합니다: automationNo = ReadHeadSettingInt(settings, normalizedHeadNo <= 4 ? 0 : 1, normalizedHeadNo, "AUTOMATION_NO") |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadHeadSettingText(settings, "", normalizedHeadNo, "X_AXIS", "GX_AXIS") |
| 40 | local-declaration | 지역 변수를 선언합니다: var xAxis = ReadHeadSettingText(settings, "", normalizedHeadNo, "X_AXIS", "GX_AXIS"); |
| 40 | variable-initializer | 변수의 초기값을 지정합니다: xAxis = ReadHeadSettingText(settings, "", normalizedHeadNo, "X_AXIS", "GX_AXIS") |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadHeadSettingText(settings, "", normalizedHeadNo, "Y_AXIS", "GY_AXIS") |
| 41 | local-declaration | 지역 변수를 선언합니다: var yAxis = ReadHeadSettingText(settings, "", normalizedHeadNo, "Y_AXIS", "GY_AXIS"); |
| 41 | variable-initializer | 변수의 초기값을 지정합니다: yAxis = ReadHeadSettingText(settings, "", normalizedHeadNo, "Y_AXIS", "GY_AXIS") |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadHeadSettingInt(settings, 0, normalizedHeadNo, "SCANNER_AIO_NO") |
| 42 | local-declaration | 지역 변수를 선언합니다: var aioNo = ReadHeadSettingInt(settings, 0, normalizedHeadNo, "SCANNER_AIO_NO"); |
| 42 | variable-initializer | 변수의 초기값을 지정합니다: aioNo = ReadHeadSettingInt(settings, 0, normalizedHeadNo, "SCANNER_AIO_NO") |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<ST_SCANNER_AXIS_SETTING>(3) { CreateAxisDefinition(normalizedHeadNo, automationNo, "X", xAxis, aioNo), CreateAxisDefinition(normalizedHeadNo, automationNo, "Y", yAxis, aioNo) } |
| 43 | local-declaration | 지역 변수를 선언합니다: var definitions = new List<ST_SCANNER_AXIS_SETTING>(3) { CreateAxisDefinition(normalizedHeadNo, automationNo, "X", xAxis, aioNo), CreateAxisDefinition(normalizedHeadNo, automationNo, "Y", yAxis, aioNo) }; |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: definitions = new List<ST_SCANNER_AXIS_SETTING>(3) { CreateAxisDefinition(normalizedHeadNo, automationNo, "X", xAxis, aioNo), CreateAxisDefinition(normalizedHeadNo, automationNo, "Y", yAxis, aioNo) } |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateAxisDefinition(normalizedHeadNo, automationNo, "X", xAxis, aioNo) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateAxisDefinition(normalizedHeadNo, automationNo, "Y", yAxis, aioNo) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AppendScannerZAxisDefinition(settings, normalizedHeadNo, automationNo, aioNo, definitions) |
| 49 | return | 호출자에게 값 또는 제어를 반환합니다: return definitions; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildAxisDefinitions"]
 N0["L34 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildAxisDefinitions` · L52–71

[Drilling.Common/Automation/CScannerAxisConfiguration.cs:52–71](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L52-L71)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING> Drilling.Common.Automation.CScannerAxisConfiguration.BuildAxisDefinitions(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING> |
| 소속 타입 | source:Drilling.Common/Automation/CScannerAxisConfiguration.cs:194:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| headNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/InterLock/CInterLockManager.cs:131–131](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/InterLock/CInterLockManager.cs#L131-L131) | CScannerAxisConfiguration.BuildAxisDefinitions | False |
| [Drilling.UI/Menu/Menus/CScannerStatusSnapshotReader.cs:124–124](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CScannerStatusSnapshotReader.cs#L124-L124) | CScannerAxisConfiguration.BuildAxisDefinitions | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 54 | NormalizeHeadNo | resolved | int Drilling.Common.Automation.CScannerAxisConfiguration.NormalizeHeadNo(int) · Drilling.Common/Automation/CScannerAxisConfiguration.cs:327 |
| 55 | IsHeadEnabled | resolved | bool Drilling.Common.Automation.CScannerAxisConfiguration.IsHeadEnabled(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Automation/CScannerAxisConfiguration.cs:189 |
| 60 | ReadHeadSettingInt | resolved | int Drilling.Common.Automation.CScannerAxisConfiguration.ReadHeadSettingInt(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, int, params string[]) · Drilling.Common/Automation/CScannerAxisConfiguration.cs:312 |
| 61 | ReadHeadSettingText | resolved | string Drilling.Common.Automation.CScannerAxisConfiguration.ReadHeadSettingText(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, int, params string[]) · Drilling.Common/Automation/CScannerAxisConfiguration.cs:270 |
| 62 | ReadHeadSettingText | resolved | string Drilling.Common.Automation.CScannerAxisConfiguration.ReadHeadSettingText(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, int, params string[]) · Drilling.Common/Automation/CScannerAxisConfiguration.cs:270 |
| 63 | ReadHeadSettingInt | resolved | int Drilling.Common.Automation.CScannerAxisConfiguration.ReadHeadSettingInt(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, int, params string[]) · Drilling.Common/Automation/CScannerAxisConfiguration.cs:312 |
| 64 | new List<ST_SCANNER_AXIS_SETTING> | resolved | System.Collections.Generic.List<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING>.List(int) |
| 66 | CreateAxisDefinition | resolved | Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING Drilling.Common.Automation.CScannerAxisConfiguration.CreateAxisDefinition(int, int, string, string, int, bool) · Drilling.Common/Automation/CScannerAxisConfiguration.cs:102 |
| 67 | CreateAxisDefinition | resolved | Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING Drilling.Common.Automation.CScannerAxisConfiguration.CreateAxisDefinition(int, int, string, string, int, bool) · Drilling.Common/Automation/CScannerAxisConfiguration.cs:102 |
| 69 | AppendScannerZAxisDefinition | resolved | void Drilling.Common.Automation.CScannerAxisConfiguration.AppendScannerZAxisDefinition(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, int, int, System.Collections.Generic.List<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING>) · Drilling.Common/Automation/CScannerAxisConfiguration.cs:85 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeHeadNo(headNo) |
| 54 | local-declaration | 지역 변수를 선언합니다: var normalizedHeadNo = NormalizeHeadNo(headNo); |
| 54 | variable-initializer | 변수의 초기값을 지정합니다: normalizedHeadNo = NormalizeHeadNo(headNo) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsHeadEnabled(parameters, normalizedHeadNo) |
| 55 | if | 조건에 따라 분기합니다: if (!IsHeadEnabled(parameters, normalizedHeadNo)) |
| 57 | return | 호출자에게 값 또는 제어를 반환합니다: return[]; |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadHeadSettingInt(parameters, normalizedHeadNo <= 4 ? 0 : 1, normalizedHeadNo, "AUTOMATION_NO") |
| 60 | conditional-expression | 조건에 따라 결과식을 선택합니다: normalizedHeadNo <= 4 ? 0 : 1 |
| 60 | local-declaration | 지역 변수를 선언합니다: var automationNo = ReadHeadSettingInt(parameters, normalizedHeadNo <= 4 ? 0 : 1, normalizedHeadNo, "AUTOMATION_NO"); |
| 60 | variable-initializer | 변수의 초기값을 지정합니다: automationNo = ReadHeadSettingInt(parameters, normalizedHeadNo <= 4 ? 0 : 1, normalizedHeadNo, "AUTOMATION_NO") |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadHeadSettingText(parameters, "", normalizedHeadNo, "X_AXIS", "GX_AXIS") |
| 61 | local-declaration | 지역 변수를 선언합니다: var xAxis = ReadHeadSettingText(parameters, "", normalizedHeadNo, "X_AXIS", "GX_AXIS"); |
| 61 | variable-initializer | 변수의 초기값을 지정합니다: xAxis = ReadHeadSettingText(parameters, "", normalizedHeadNo, "X_AXIS", "GX_AXIS") |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadHeadSettingText(parameters, "", normalizedHeadNo, "Y_AXIS", "GY_AXIS") |
| 62 | local-declaration | 지역 변수를 선언합니다: var yAxis = ReadHeadSettingText(parameters, "", normalizedHeadNo, "Y_AXIS", "GY_AXIS"); |
| 62 | variable-initializer | 변수의 초기값을 지정합니다: yAxis = ReadHeadSettingText(parameters, "", normalizedHeadNo, "Y_AXIS", "GY_AXIS") |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadHeadSettingInt(parameters, 0, normalizedHeadNo, "SCANNER_AIO_NO") |
| 63 | local-declaration | 지역 변수를 선언합니다: var aioNo = ReadHeadSettingInt(parameters, 0, normalizedHeadNo, "SCANNER_AIO_NO"); |
| 63 | variable-initializer | 변수의 초기값을 지정합니다: aioNo = ReadHeadSettingInt(parameters, 0, normalizedHeadNo, "SCANNER_AIO_NO") |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<ST_SCANNER_AXIS_SETTING>(3) { CreateAxisDefinition(normalizedHeadNo, automationNo, "X", xAxis, aioNo), CreateAxisDefinition(normalizedHeadNo, automationNo, "Y", yAxis, aioNo) } |
| 64 | local-declaration | 지역 변수를 선언합니다: var definitions = new List<ST_SCANNER_AXIS_SETTING>(3) { CreateAxisDefinition(normalizedHeadNo, automationNo, "X", xAxis, aioNo), CreateAxisDefinition(normalizedHeadNo, automationNo, "Y", yAxis, aioNo) }; |
| 64 | variable-initializer | 변수의 초기값을 지정합니다: definitions = new List<ST_SCANNER_AXIS_SETTING>(3) { CreateAxisDefinition(normalizedHeadNo, automationNo, "X", xAxis, aioNo), CreateAxisDefinition(normalizedHeadNo, automationNo, "Y", yAxis, aioNo) } |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateAxisDefinition(normalizedHeadNo, automationNo, "X", xAxis, aioNo) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateAxisDefinition(normalizedHeadNo, automationNo, "Y", yAxis, aioNo) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AppendScannerZAxisDefinition(parameters, normalizedHeadNo, automationNo, aioNo, definitions) |
| 70 | return | 호출자에게 값 또는 제어를 반환합니다: return definitions; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildAxisDefinitions"]
 N0["L55 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AppendScannerZAxisDefinition` · L73–83

[Drilling.Common/Automation/CScannerAxisConfiguration.cs:73–83](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L73-L83)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Automation.CScannerAxisConfiguration.AppendScannerZAxisDefinition(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, int, int, int, System.Collections.Generic.List<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Automation/CScannerAxisConfiguration.cs:194:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| settings | System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER> | None | False /  |
| headNo | int | None | False /  |
| automationNo | int | None | False /  |
| aioNo | int | None | False /  |
| definitions | System.Collections.Generic.List<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Automation/CScannerAxisConfiguration.cs:48–48](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L48-L48) | AppendScannerZAxisDefinition | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 75 | ReadHeadSettingBool | resolved | bool Drilling.Common.Automation.CScannerAxisConfiguration.ReadHeadSettingBool(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, bool, int, params string[]) · Drilling.Common/Automation/CScannerAxisConfiguration.cs:217 |
| 77 | definitions.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING>.Add(Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING) |
| 77 | CreateUnusedAxisDefinition | resolved | Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING Drilling.Common.Automation.CScannerAxisConfiguration.CreateUnusedAxisDefinition(int, int, string, int) · Drilling.Common/Automation/CScannerAxisConfiguration.cs:97 |
| 81 | ReadHeadSettingText | resolved | string Drilling.Common.Automation.CScannerAxisConfiguration.ReadHeadSettingText(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, string, int, params string[]) · Drilling.Common/Automation/CScannerAxisConfiguration.cs:194 |
| 82 | definitions.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING>.Add(Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING) |
| 82 | CreateAxisDefinition | resolved | Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING Drilling.Common.Automation.CScannerAxisConfiguration.CreateAxisDefinition(int, int, string, string, int, bool) · Drilling.Common/Automation/CScannerAxisConfiguration.cs:102 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadHeadSettingBool(settings, false, headNo, "SCANNER_Z_USE", "Z_USE") |
| 75 | if | 조건에 따라 분기합니다: if (!ReadHeadSettingBool(settings, false, headNo, "SCANNER_Z_USE", "Z_USE")) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: definitions.Add(CreateUnusedAxisDefinition(headNo, automationNo, "Z", aioNo)) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateUnusedAxisDefinition(headNo, automationNo, "Z", aioNo) |
| 78 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadHeadSettingText(settings, "", headNo, "SCANNER_Z_AXIS", "Z_AXIS") |
| 81 | local-declaration | 지역 변수를 선언합니다: var zAxis = ReadHeadSettingText(settings, "", headNo, "SCANNER_Z_AXIS", "Z_AXIS"); |
| 81 | variable-initializer | 변수의 초기값을 지정합니다: zAxis = ReadHeadSettingText(settings, "", headNo, "SCANNER_Z_AXIS", "Z_AXIS") |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: definitions.Add(CreateAxisDefinition(headNo, automationNo, "Z", zAxis, aioNo, false)) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateAxisDefinition(headNo, automationNo, "Z", zAxis, aioNo, false) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AppendScannerZAxisDefinition"]
 N0["L75 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AppendScannerZAxisDefinition` · L85–95

[Drilling.Common/Automation/CScannerAxisConfiguration.cs:85–95](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L85-L95)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Automation.CScannerAxisConfiguration.AppendScannerZAxisDefinition(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, int, int, System.Collections.Generic.List<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Automation/CScannerAxisConfiguration.cs:194:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| headNo | int | None | False /  |
| automationNo | int | None | False /  |
| aioNo | int | None | False /  |
| definitions | System.Collections.Generic.List<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Automation/CScannerAxisConfiguration.cs:69–69](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L69-L69) | AppendScannerZAxisDefinition | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 87 | ReadHeadSettingBool | resolved | bool Drilling.Common.Automation.CScannerAxisConfiguration.ReadHeadSettingBool(System.Collections.Generic.IReadOnlyDictionary<string, string>, bool, int, params string[]) · Drilling.Common/Automation/CScannerAxisConfiguration.cs:285 |
| 89 | definitions.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING>.Add(Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING) |
| 89 | CreateUnusedAxisDefinition | resolved | Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING Drilling.Common.Automation.CScannerAxisConfiguration.CreateUnusedAxisDefinition(int, int, string, int) · Drilling.Common/Automation/CScannerAxisConfiguration.cs:97 |
| 93 | ReadHeadSettingText | resolved | string Drilling.Common.Automation.CScannerAxisConfiguration.ReadHeadSettingText(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, int, params string[]) · Drilling.Common/Automation/CScannerAxisConfiguration.cs:270 |
| 94 | definitions.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING>.Add(Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING) |
| 94 | CreateAxisDefinition | resolved | Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING Drilling.Common.Automation.CScannerAxisConfiguration.CreateAxisDefinition(int, int, string, string, int, bool) · Drilling.Common/Automation/CScannerAxisConfiguration.cs:102 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadHeadSettingBool(parameters, false, headNo, "SCANNER_Z_USE", "Z_USE") |
| 87 | if | 조건에 따라 분기합니다: if (!ReadHeadSettingBool(parameters, false, headNo, "SCANNER_Z_USE", "Z_USE")) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: definitions.Add(CreateUnusedAxisDefinition(headNo, automationNo, "Z", aioNo)) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateUnusedAxisDefinition(headNo, automationNo, "Z", aioNo) |
| 90 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadHeadSettingText(parameters, "", headNo, "SCANNER_Z_AXIS", "Z_AXIS") |
| 93 | local-declaration | 지역 변수를 선언합니다: var zAxis = ReadHeadSettingText(parameters, "", headNo, "SCANNER_Z_AXIS", "Z_AXIS"); |
| 93 | variable-initializer | 변수의 초기값을 지정합니다: zAxis = ReadHeadSettingText(parameters, "", headNo, "SCANNER_Z_AXIS", "Z_AXIS") |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: definitions.Add(CreateAxisDefinition(headNo, automationNo, "Z", zAxis, aioNo, false)) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateAxisDefinition(headNo, automationNo, "Z", zAxis, aioNo, false) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AppendScannerZAxisDefinition"]
 N0["L87 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateUnusedAxisDefinition` · L97–100

[Drilling.Common/Automation/CScannerAxisConfiguration.cs:97–100](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L97-L100)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING Drilling.Common.Automation.CScannerAxisConfiguration.CreateUnusedAxisDefinition(int, int, string, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING |
| 소속 타입 | source:Drilling.Common/Automation/CScannerAxisConfiguration.cs:194:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| headNo | int | None | False /  |
| automationNo | int | None | False /  |
| axisRole | string | None | False /  |
| aioNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Automation/CScannerAxisConfiguration.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L77-L77) | CreateUnusedAxisDefinition | False |
| [Drilling.Common/Automation/CScannerAxisConfiguration.cs:89–89](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L89-L89) | CreateUnusedAxisDefinition | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 99 | new ST_SCANNER_AXIS_SETTING | resolved | Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING.ST_SCANNER_AXIS_SETTING(int, int, string, string, int, string, bool, bool) · Drilling.Common/Automation/CScannerAxisConfiguration.cs:330 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_SCANNER_AXIS_SETTING(headNo, automationNo, axisRole, "NOT USE", aioNo, "", false, false) |
| 99 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_SCANNER_AXIS_SETTING(headNo, automationNo, axisRole, "NOT USE", aioNo, "", false, false); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateAxisDefinition` · L102–112

[Drilling.Common/Automation/CScannerAxisConfiguration.cs:102–112](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L102-L112)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING Drilling.Common.Automation.CScannerAxisConfiguration.CreateAxisDefinition(int, int, string, string, int, bool) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING |
| 소속 타입 | source:Drilling.Common/Automation/CScannerAxisConfiguration.cs:194:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| headNo | int | None | False /  |
| automationNo | int | None | False /  |
| axisRole | string | None | False /  |
| axisReference | string | None | False /  |
| aioNo | int | None | False /  |
| readExtendedStatus | bool | None | True / true |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Automation/CScannerAxisConfiguration.cs:45–45](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L45-L45) | CreateAxisDefinition | False |
| [Drilling.Common/Automation/CScannerAxisConfiguration.cs:46–46](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L46-L46) | CreateAxisDefinition | False |
| [Drilling.Common/Automation/CScannerAxisConfiguration.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L66-L66) | CreateAxisDefinition | False |
| [Drilling.Common/Automation/CScannerAxisConfiguration.cs:67–67](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L67-L67) | CreateAxisDefinition | False |
| [Drilling.Common/Automation/CScannerAxisConfiguration.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L82-L82) | CreateAxisDefinition | False |
| [Drilling.Common/Automation/CScannerAxisConfiguration.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L94-L94) | CreateAxisDefinition | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 104 | axisReference.Trim | resolved | string string.Trim() |
| 105 | ValidateConfiguredAxisName | resolved | string Drilling.Common.Automation.CScannerAxisConfiguration.ValidateConfiguredAxisName(int, string, string) · Drilling.Common/Automation/CScannerAxisConfiguration.cs:114 |
| 106 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 108 | new ST_SCANNER_AXIS_SETTING | resolved | Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING.ST_SCANNER_AXIS_SETTING(int, int, string, string, int, string, bool, bool) · Drilling.Common/Automation/CScannerAxisConfiguration.cs:330 |
| 111 | new ST_SCANNER_AXIS_SETTING | resolved | Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING.ST_SCANNER_AXIS_SETTING(int, int, string, string, int, string, bool, bool) · Drilling.Common/Automation/CScannerAxisConfiguration.cs:330 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: axisReference.Trim() |
| 104 | local-declaration | 지역 변수를 선언합니다: var normalizedAxisReference = axisReference.Trim(); |
| 104 | variable-initializer | 변수의 초기값을 지정합니다: normalizedAxisReference = axisReference.Trim() |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateConfiguredAxisName(headNo, axisRole, normalizedAxisReference) |
| 105 | local-declaration | 지역 변수를 선언합니다: var configurationError = ValidateConfiguredAxisName(headNo, axisRole, normalizedAxisReference); |
| 105 | variable-initializer | 변수의 초기값을 지정합니다: configurationError = ValidateConfiguredAxisName(headNo, axisRole, normalizedAxisReference) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(configurationError) |
| 106 | if | 조건에 따라 분기합니다: if (!string.IsNullOrWhiteSpace(configurationError)) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_SCANNER_AXIS_SETTING(headNo, automationNo, axisRole, "", aioNo, configurationError, true, readExtendedStatus) |
| 108 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_SCANNER_AXIS_SETTING(headNo, automationNo, axisRole, "", aioNo, configurationError, true, readExtendedStatus); |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_SCANNER_AXIS_SETTING(headNo, automationNo, axisRole, normalizedAxisReference, aioNo, "", true, readExtendedStatus) |
| 111 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_SCANNER_AXIS_SETTING(headNo, automationNo, axisRole, normalizedAxisReference, aioNo, "", true, readExtendedStatus); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CreateAxisDefinition"]
 N0["L106 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValidateConfiguredAxisName` · L114–132

[Drilling.Common/Automation/CScannerAxisConfiguration.cs:114–132](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L114-L132)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Automation.CScannerAxisConfiguration.ValidateConfiguredAxisName(int, string, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Automation/CScannerAxisConfiguration.cs:194:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| headNo | int | None | False /  |
| axisRole | string | None | False /  |
| axisReference | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Automation/CScannerAxisConfiguration.cs:105–105](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L105-L105) | ValidateConfiguredAxisName | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 116 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 116 | axisReference.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 121 | IsAllAsciiDigits | resolved | bool Drilling.Common.Automation.CScannerAxisConfiguration.IsAllAsciiDigits(string) · Drilling.Common/Automation/CScannerAxisConfiguration.cs:134 |
| 126 | IsAutomationAxisName | resolved | bool Drilling.Common.Automation.CScannerAxisConfiguration.IsAutomationAxisName(string) · Drilling.Common/Automation/CScannerAxisConfiguration.cs:152 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(axisReference) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: axisReference.Equals("-", StringComparison.Ordinal) |
| 116 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(axisReference) &#124;&#124; axisReference.Equals("-", StringComparison.Ordinal)) |
| 118 | return | 호출자에게 값 또는 제어를 반환합니다: return $"H{headNo:00} {axisRole} axis name is not configured."; |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsAllAsciiDigits(axisReference) |
| 121 | if | 조건에 따라 분기합니다: if (IsAllAsciiDigits(axisReference)) |
| 123 | return | 호출자에게 값 또는 제어를 반환합니다: return $"H{headNo:00} {axisRole} axis must be configured by axis name, not axis number: {axisReference}."; |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsAutomationAxisName(axisReference) |
| 126 | if | 조건에 따라 분기합니다: if (!IsAutomationAxisName(axisReference)) |
| 128 | return | 호출자에게 값 또는 제어를 반환합니다: return $"H{headNo:00} {axisRole} axis name is invalid: {axisReference}."; |
| 131 | return | 호출자에게 값 또는 제어를 반환합니다: return ""; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ValidateConfiguredAxisName"]
 N0["L116 if"]
 M -->|포함| N0
 N1["L121 if"]
 M -->|포함| N1
 N2["L126 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsAllAsciiDigits` · L134–150

[Drilling.Common/Automation/CScannerAxisConfiguration.cs:134–150](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L134-L150)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Automation.CScannerAxisConfiguration.IsAllAsciiDigits(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Automation/CScannerAxisConfiguration.cs:194:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Automation/CScannerAxisConfiguration.cs:121–121](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L121-L121) | IsAllAsciiDigits | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 143 | char.IsAsciiDigit | resolved | bool char.IsAsciiDigit(char) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 136 | if | 조건에 따라 분기합니다: if (value.Length == 0) |
| 138 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 141 | foreach | 컬렉션 요소를 순회합니다: foreach (var character in value) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: char.IsAsciiDigit(character) |
| 143 | if | 조건에 따라 분기합니다: if (!char.IsAsciiDigit(character)) |
| 145 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 149 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["IsAllAsciiDigits"]
 N0["L136 if"]
 M -->|포함| N0
 N1["L141 foreach"]
 M -->|포함| N1
 N2["L143 if"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsAutomationAxisName` · L152–168

[Drilling.Common/Automation/CScannerAxisConfiguration.cs:152–168](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L152-L168)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Automation.CScannerAxisConfiguration.IsAutomationAxisName(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Automation/CScannerAxisConfiguration.cs:194:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Automation/CScannerAxisConfiguration.cs:126–126](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L126-L126) | IsAutomationAxisName | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 154 | char.IsAsciiLetter | resolved | bool char.IsAsciiLetter(char) |
| 161 | char.IsAsciiLetter | resolved | bool char.IsAsciiLetter(char) |
| 161 | char.IsAsciiDigit | resolved | bool char.IsAsciiDigit(char) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: char.IsAsciiLetter(value[0]) |
| 154 | if | 조건에 따라 분기합니다: if (value.Length == 0 &#124;&#124; !char.IsAsciiLetter(value[0])) |
| 156 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 159 | foreach | 컬렉션 요소를 순회합니다: foreach (var character in value) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: char.IsAsciiLetter(character) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: char.IsAsciiDigit(character) |
| 161 | if | 조건에 따라 분기합니다: if (!char.IsAsciiLetter(character) && !char.IsAsciiDigit(character) && character != '_') |
| 163 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 167 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["IsAutomationAxisName"]
 N0["L154 if"]
 M -->|포함| N0
 N1["L159 foreach"]
 M -->|포함| N1
 N2["L161 if"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildEnabledHeadNumbers` · L170–182

[Drilling.Common/Automation/CScannerAxisConfiguration.cs:170–182](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L170-L182)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<int> Drilling.Common.Automation.CScannerAxisConfiguration.BuildEnabledHeadNumbers(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, int) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<int> |
| 소속 타입 | source:Drilling.Common/Automation/CScannerAxisConfiguration.cs:194:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| settings | System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER> | None | False /  |
| headCount | int | None | True / 8 |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Automation/CScannerAxisConfiguration.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L15-L15) | BuildEnabledHeadNumbers | False |
| [Drilling.UI/Menu/Menus/CScannerStatusSnapshotReader.cs:127–127](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CScannerStatusSnapshotReader.cs#L127-L127) | CScannerAxisConfiguration.BuildEnabledHeadNumbers | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 172 | new List<int> | resolved | System.Collections.Generic.List<int>.List(int) |
| 175 | IsHeadEnabled | resolved | bool Drilling.Common.Automation.CScannerAxisConfiguration.IsHeadEnabled(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, int) · Drilling.Common/Automation/CScannerAxisConfiguration.cs:184 |
| 177 | heads.Add | resolved | void System.Collections.Generic.List<int>.Add(int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<int>(headCount) |
| 172 | local-declaration | 지역 변수를 선언합니다: var heads = new List<int>(headCount); |
| 172 | variable-initializer | 변수의 초기값을 지정합니다: heads = new List<int>(headCount) |
| 173 | variable-initializer | 변수의 초기값을 지정합니다: headNo = 1 |
| 173 | for | 초기화·조건·증감이 있는 반복입니다: for (var headNo = 1; headNo <= headCount; headNo++) |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsHeadEnabled(settings, headNo) |
| 175 | if | 조건에 따라 분기합니다: if (IsHeadEnabled(settings, headNo)) |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads.Add(headNo) |
| 181 | return | 호출자에게 값 또는 제어를 반환합니다: return heads; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildEnabledHeadNumbers"]
 N0["L173 for"]
 M -->|포함| N0
 N1["L175 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsHeadEnabled` · L184–187

[Drilling.Common/Automation/CScannerAxisConfiguration.cs:184–187](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L184-L187)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Automation.CScannerAxisConfiguration.IsHeadEnabled(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, int) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Automation/CScannerAxisConfiguration.cs:194:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| settings | System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER> | None | False /  |
| headNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Automation/CScannerAxisConfiguration.cs:34–34](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L34-L34) | IsHeadEnabled | False |
| [Drilling.Common/Automation/CScannerAxisConfiguration.cs:175–175](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L175-L175) | IsHeadEnabled | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:259–259](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Interface/CPowerMeasureRun.cs#L259-L259) | CScannerAxisConfiguration.IsHeadEnabled | False |
| [Drilling.UI/Menu/Menus/CScannerStatusSnapshotReader.cs:130–130](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CScannerStatusSnapshotReader.cs#L130-L130) | CScannerAxisConfiguration.IsHeadEnabled | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 186 | ReadHeadSettingBool | resolved | bool Drilling.Common.Automation.CScannerAxisConfiguration.ReadHeadSettingBool(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, bool, int, params string[]) · Drilling.Common/Automation/CScannerAxisConfiguration.cs:217 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadHeadSettingBool(settings, true, headNo, "USE") |
| 186 | return | 호출자에게 값 또는 제어를 반환합니다: return ReadHeadSettingBool(settings, true, headNo, "USE"); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsHeadEnabled` · L189–192

[Drilling.Common/Automation/CScannerAxisConfiguration.cs:189–192](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L189-L192)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Automation.CScannerAxisConfiguration.IsHeadEnabled(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Automation/CScannerAxisConfiguration.cs:194:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| headNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Automation/CScannerAxisConfiguration.cs:55–55](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L55-L55) | IsHeadEnabled | False |
| [Drilling.Common/Correction/CDefaultOffsetCalibration.cs:269–269](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Correction/CDefaultOffsetCalibration.cs#L269-L269) | CScannerAxisConfiguration.IsHeadEnabled | False |
| [Drilling.UI/Menu/Menus/CScannerStatusSnapshotReader.cs:133–133](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CScannerStatusSnapshotReader.cs#L133-L133) | CScannerAxisConfiguration.IsHeadEnabled | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 191 | ReadHeadSettingBool | resolved | bool Drilling.Common.Automation.CScannerAxisConfiguration.ReadHeadSettingBool(System.Collections.Generic.IReadOnlyDictionary<string, string>, bool, int, params string[]) · Drilling.Common/Automation/CScannerAxisConfiguration.cs:285 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadHeadSettingBool(parameters, true, headNo, "USE") |
| 191 | return | 호출자에게 값 또는 제어를 반환합니다: return ReadHeadSettingBool(parameters, true, headNo, "USE"); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadHeadSettingText` · L194–215

[Drilling.Common/Automation/CScannerAxisConfiguration.cs:194–215](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L194-L215)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Automation.CScannerAxisConfiguration.ReadHeadSettingText(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, string, int, params string[]) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Automation/CScannerAxisConfiguration.cs:194:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| settings | System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER> | None | False /  |
| defaultValue | string | None | False /  |
| headNo | int | None | False /  |
| suffixes | string[] | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Automation/CScannerAxisConfiguration.cs:40–40](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L40-L40) | ReadHeadSettingText | False |
| [Drilling.Common/Automation/CScannerAxisConfiguration.cs:41–41](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L41-L41) | ReadHeadSettingText | False |
| [Drilling.Common/Automation/CScannerAxisConfiguration.cs:81–81](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L81-L81) | ReadHeadSettingText | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 202 | key.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 202 | key.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 207 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 209 | setting.Value.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 196 | local-declaration | 지역 변수를 선언합니다: var prefix = $"H{headNo:00}_"; |
| 196 | variable-initializer | 변수의 초기값을 지정합니다: prefix = $"H{headNo:00}_" |
| 197 | foreach | 컬렉션 요소를 순회합니다: foreach (var suffix in suffixes) |
| 199 | local-declaration | 지역 변수를 선언합니다: var key = prefix + suffix; |
| 199 | variable-initializer | 변수의 초기값을 지정합니다: key = prefix + suffix |
| 200 | foreach | 컬렉션 요소를 순회합니다: foreach (var setting in settings) |
| 202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: key.Equals(setting.Key, StringComparison.OrdinalIgnoreCase) |
| 202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: key.Equals(setting.Name, StringComparison.OrdinalIgnoreCase) |
| 202 | if | 조건에 따라 분기합니다: if (!key.Equals(setting.Key, StringComparison.OrdinalIgnoreCase) && !key.Equals(setting.Name, StringComparison.OrdinalIgnoreCase)) |
| 204 | continue | 다음 반복으로 진행합니다: continue; |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(setting.Value) |
| 207 | if | 조건에 따라 분기합니다: if (!string.IsNullOrWhiteSpace(setting.Value)) |
| 209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: setting.Value.Trim() |
| 209 | return | 호출자에게 값 또는 제어를 반환합니다: return setting.Value.Trim(); |
| 214 | return | 호출자에게 값 또는 제어를 반환합니다: return defaultValue; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadHeadSettingText"]
 N0["L197 foreach"]
 M -->|포함| N0
 N1["L200 foreach"]
 N0 -->|포함| N1
 N2["L202 if"]
 N1 -->|포함| N2
 N3["L207 if"]
 N1 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadHeadSettingBool` · L217–245

[Drilling.Common/Automation/CScannerAxisConfiguration.cs:217–245](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L217-L245)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Automation.CScannerAxisConfiguration.ReadHeadSettingBool(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, bool, int, params string[]) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Automation/CScannerAxisConfiguration.cs:194:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| settings | System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER> | None | False /  |
| defaultValue | bool | None | False /  |
| headNo | int | None | False /  |
| suffixes | string[] | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Automation/CScannerAxisConfiguration.cs:75–75](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L75-L75) | ReadHeadSettingBool | False |
| [Drilling.Common/Automation/CScannerAxisConfiguration.cs:186–186](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L186-L186) | ReadHeadSettingBool | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 225 | key.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 225 | key.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 230 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 235 | setting.Value.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 235 | setting.Value.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 219 | local-declaration | 지역 변수를 선언합니다: var prefix = $"H{headNo:00}_"; |
| 219 | variable-initializer | 변수의 초기값을 지정합니다: prefix = $"H{headNo:00}_" |
| 220 | foreach | 컬렉션 요소를 순회합니다: foreach (var suffix in suffixes) |
| 222 | local-declaration | 지역 변수를 선언합니다: var key = prefix + suffix; |
| 222 | variable-initializer | 변수의 초기값을 지정합니다: key = prefix + suffix |
| 223 | foreach | 컬렉션 요소를 순회합니다: foreach (var setting in settings) |
| 225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: key.Equals(setting.Key, StringComparison.OrdinalIgnoreCase) |
| 225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: key.Equals(setting.Name, StringComparison.OrdinalIgnoreCase) |
| 225 | if | 조건에 따라 분기합니다: if (!key.Equals(setting.Key, StringComparison.OrdinalIgnoreCase) && !key.Equals(setting.Name, StringComparison.OrdinalIgnoreCase)) |
| 227 | continue | 다음 반복으로 진행합니다: continue; |
| 230 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(setting.Value) |
| 230 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(setting.Value)) |
| 232 | return | 호출자에게 값 또는 제어를 반환합니다: return defaultValue; |
| 235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: setting.Value.Trim().ToUpperInvariant() |
| 235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: setting.Value.Trim() |
| 235 | return | 호출자에게 값 또는 제어를 반환합니다: return setting.Value.Trim().ToUpperInvariant() switch { "1" or "Y" or "YES" or "TRUE" or "ON" or "USE" => true, "0" or "N" or "NO" or "FALSE" or "OFF" or "SKIP" or "UNUSE" => false, _ => defaultValue }; |
| 235 | switch-expression | 값별 결과식을 선택합니다: setting.Value.Trim().ToUpperInvariant() switch { "1" or "Y" or "YES" or "TRUE" or "ON" or "USE" => true, "0" or "N" or "NO" or "FALSE" or "OFF" or "SKIP" or "UNUSE" => false, _ => defaultValue } |
| 244 | return | 호출자에게 값 또는 제어를 반환합니다: return defaultValue; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadHeadSettingBool"]
 N0["L220 foreach"]
 M -->|포함| N0
 N1["L223 foreach"]
 N0 -->|포함| N1
 N2["L225 if"]
 N1 -->|포함| N2
 N3["L230 if"]
 N1 -->|포함| N3
 N4["L235 switch-expression"]
 N1 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadHeadSettingInt` · L247–268

[Drilling.Common/Automation/CScannerAxisConfiguration.cs:247–268](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L247-L268)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Automation.CScannerAxisConfiguration.ReadHeadSettingInt(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, int, int, params string[]) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Automation/CScannerAxisConfiguration.cs:194:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| settings | System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER> | None | False /  |
| defaultValue | int | None | False /  |
| headNo | int | None | False /  |
| suffixes | string[] | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Automation/CScannerAxisConfiguration.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L39-L39) | ReadHeadSettingInt | False |
| [Drilling.Common/Automation/CScannerAxisConfiguration.cs:42–42](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L42-L42) | ReadHeadSettingInt | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 255 | key.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 255 | key.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 260 | int.TryParse | resolved | bool int.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 249 | local-declaration | 지역 변수를 선언합니다: var prefix = $"H{headNo:00}_"; |
| 249 | variable-initializer | 변수의 초기값을 지정합니다: prefix = $"H{headNo:00}_" |
| 250 | foreach | 컬렉션 요소를 순회합니다: foreach (var suffix in suffixes) |
| 252 | local-declaration | 지역 변수를 선언합니다: var key = prefix + suffix; |
| 252 | variable-initializer | 변수의 초기값을 지정합니다: key = prefix + suffix |
| 253 | foreach | 컬렉션 요소를 순회합니다: foreach (var setting in settings) |
| 255 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: key.Equals(setting.Key, StringComparison.OrdinalIgnoreCase) |
| 255 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: key.Equals(setting.Name, StringComparison.OrdinalIgnoreCase) |
| 255 | if | 조건에 따라 분기합니다: if (!key.Equals(setting.Key, StringComparison.OrdinalIgnoreCase) && !key.Equals(setting.Name, StringComparison.OrdinalIgnoreCase)) |
| 257 | continue | 다음 반복으로 진행합니다: continue; |
| 260 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(setting.Value, NumberStyles.Integer, CultureInfo.InvariantCulture, out var parsed) |
| 260 | if | 조건에 따라 분기합니다: if (int.TryParse(setting.Value, NumberStyles.Integer, CultureInfo.InvariantCulture, out var parsed)) |
| 262 | return | 호출자에게 값 또는 제어를 반환합니다: return parsed; |
| 267 | return | 호출자에게 값 또는 제어를 반환합니다: return defaultValue; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadHeadSettingInt"]
 N0["L250 foreach"]
 M -->|포함| N0
 N1["L253 foreach"]
 N0 -->|포함| N1
 N2["L255 if"]
 N1 -->|포함| N2
 N3["L260 if"]
 N1 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadHeadSettingText` · L270–283

[Drilling.Common/Automation/CScannerAxisConfiguration.cs:270–283](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L270-L283)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Automation.CScannerAxisConfiguration.ReadHeadSettingText(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, int, params string[]) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Automation/CScannerAxisConfiguration.cs:194:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| defaultValue | string | None | False /  |
| headNo | int | None | False /  |
| suffixes | string[] | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Automation/CScannerAxisConfiguration.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L61-L61) | ReadHeadSettingText | False |
| [Drilling.Common/Automation/CScannerAxisConfiguration.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L62-L62) | ReadHeadSettingText | False |
| [Drilling.Common/Automation/CScannerAxisConfiguration.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L93-L93) | ReadHeadSettingText | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 276 | parameters.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.TryGetValue(string, out string) |
| 276 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 278 | value.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 272 | local-declaration | 지역 변수를 선언합니다: var prefix = $"H{headNo:00}_"; |
| 272 | variable-initializer | 변수의 초기값을 지정합니다: prefix = $"H{headNo:00}_" |
| 273 | foreach | 컬렉션 요소를 순회합니다: foreach (var suffix in suffixes) |
| 275 | local-declaration | 지역 변수를 선언합니다: var key = prefix + suffix; |
| 275 | variable-initializer | 변수의 초기값을 지정합니다: key = prefix + suffix |
| 276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.TryGetValue(key, out var value) |
| 276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(value) |
| 276 | if | 조건에 따라 분기합니다: if (parameters.TryGetValue(key, out var value) && !string.IsNullOrWhiteSpace(value)) |
| 278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim() |
| 278 | return | 호출자에게 값 또는 제어를 반환합니다: return value.Trim(); |
| 282 | return | 호출자에게 값 또는 제어를 반환합니다: return defaultValue; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadHeadSettingText"]
 N0["L273 foreach"]
 M -->|포함| N0
 N1["L276 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadHeadSettingBool` · L285–310

[Drilling.Common/Automation/CScannerAxisConfiguration.cs:285–310](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L285-L310)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Automation.CScannerAxisConfiguration.ReadHeadSettingBool(System.Collections.Generic.IReadOnlyDictionary<string, string>, bool, int, params string[]) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Automation/CScannerAxisConfiguration.cs:194:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| defaultValue | bool | None | False /  |
| headNo | int | None | False /  |
| suffixes | string[] | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Automation/CScannerAxisConfiguration.cs:87–87](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L87-L87) | ReadHeadSettingBool | False |
| [Drilling.Common/Automation/CScannerAxisConfiguration.cs:191–191](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L191-L191) | ReadHeadSettingBool | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 291 | parameters.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.TryGetValue(string, out string) |
| 296 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 301 | value.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 301 | value.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 287 | local-declaration | 지역 변수를 선언합니다: var prefix = $"H{headNo:00}_"; |
| 287 | variable-initializer | 변수의 초기값을 지정합니다: prefix = $"H{headNo:00}_" |
| 288 | foreach | 컬렉션 요소를 순회합니다: foreach (var suffix in suffixes) |
| 290 | local-declaration | 지역 변수를 선언합니다: var key = prefix + suffix; |
| 290 | variable-initializer | 변수의 초기값을 지정합니다: key = prefix + suffix |
| 291 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.TryGetValue(key, out var value) |
| 291 | if | 조건에 따라 분기합니다: if (!parameters.TryGetValue(key, out var value)) |
| 293 | continue | 다음 반복으로 진행합니다: continue; |
| 296 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(value) |
| 296 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(value)) |
| 298 | return | 호출자에게 값 또는 제어를 반환합니다: return defaultValue; |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim().ToUpperInvariant() |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim() |
| 301 | return | 호출자에게 값 또는 제어를 반환합니다: return value.Trim().ToUpperInvariant() switch { "1" or "Y" or "YES" or "TRUE" or "ON" or "USE" => true, "0" or "N" or "NO" or "FALSE" or "OFF" or "SKIP" or "UNUSE" => false, _ => defaultValue }; |
| 301 | switch-expression | 값별 결과식을 선택합니다: value.Trim().ToUpperInvariant() switch { "1" or "Y" or "YES" or "TRUE" or "ON" or "USE" => true, "0" or "N" or "NO" or "FALSE" or "OFF" or "SKIP" or "UNUSE" => false, _ => defaultValue } |
| 309 | return | 호출자에게 값 또는 제어를 반환합니다: return defaultValue; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadHeadSettingBool"]
 N0["L288 foreach"]
 M -->|포함| N0
 N1["L291 if"]
 N0 -->|포함| N1
 N2["L296 if"]
 N0 -->|포함| N2
 N3["L301 switch-expression"]
 N0 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadHeadSettingInt` · L312–325

[Drilling.Common/Automation/CScannerAxisConfiguration.cs:312–325](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L312-L325)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Automation.CScannerAxisConfiguration.ReadHeadSettingInt(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, int, params string[]) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Automation/CScannerAxisConfiguration.cs:194:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| defaultValue | int | None | False /  |
| headNo | int | None | False /  |
| suffixes | string[] | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Automation/CScannerAxisConfiguration.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L60-L60) | ReadHeadSettingInt | False |
| [Drilling.Common/Automation/CScannerAxisConfiguration.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L63-L63) | ReadHeadSettingInt | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 318 | parameters.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.TryGetValue(string, out string) |
| 318 | int.TryParse | resolved | bool int.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 314 | local-declaration | 지역 변수를 선언합니다: var prefix = $"H{headNo:00}_"; |
| 314 | variable-initializer | 변수의 초기값을 지정합니다: prefix = $"H{headNo:00}_" |
| 315 | foreach | 컬렉션 요소를 순회합니다: foreach (var suffix in suffixes) |
| 317 | local-declaration | 지역 변수를 선언합니다: var key = prefix + suffix; |
| 317 | variable-initializer | 변수의 초기값을 지정합니다: key = prefix + suffix |
| 318 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.TryGetValue(key, out var value) |
| 318 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(value, NumberStyles.Integer, CultureInfo.InvariantCulture, out var parsed) |
| 318 | if | 조건에 따라 분기합니다: if (parameters.TryGetValue(key, out var value) && int.TryParse(value, NumberStyles.Integer, CultureInfo.InvariantCulture, out var parsed)) |
| 320 | return | 호출자에게 값 또는 제어를 반환합니다: return parsed; |
| 324 | return | 호출자에게 값 또는 제어를 반환합니다: return defaultValue; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadHeadSettingInt"]
 N0["L315 foreach"]
 M -->|포함| N0
 N1["L318 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NormalizeHeadNo` · L327–327

[Drilling.Common/Automation/CScannerAxisConfiguration.cs:327–327](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L327-L327)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Automation.CScannerAxisConfiguration.NormalizeHeadNo(int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Automation/CScannerAxisConfiguration.cs:194:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| headNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Automation/CScannerAxisConfiguration.cs:33–33](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L33-L33) | NormalizeHeadNo | False |
| [Drilling.Common/Automation/CScannerAxisConfiguration.cs:54–54](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.Common/Automation/CScannerAxisConfiguration.cs#L54-L54) | NormalizeHeadNo | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 327 | Math.Clamp | resolved | int System.Math.Clamp(int, int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 327 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(headNo, 1, 8) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.Common/Automation/CScannerAxisConfiguration.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
