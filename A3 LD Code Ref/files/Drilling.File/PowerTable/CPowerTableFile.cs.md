# Drilling.File/PowerTable/CPowerTableFile.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c685e8bb1d4a6561222c2760cabffde8882a1e21 |
| 원본 SHA256 | 253d1b876f897972fe9a9eda7f660dc62faf2925d4dd62e49ce49573f7ddc475 |
| 파일 분류 | code |
| 원본 크기/행 | 16,369 bytes / 256 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.File/PowerTable/CPowerTableFile.cs) |

## 파일의 역할과 읽는 순서

정의·설정·레시피·결과·스크립트의 파일 입출력과 데이터 형식을 담당합니다. 저장 필드를 통신 송신 필드로 단정하지 않습니다.

![파일 관계도](../../../diagrams/files/17ab20b31250492439b3.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CPowerTableFile | ClassDeclaration | 10–255 | CPowerTableFile: IPowerMeasureTable |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| _directory | FieldDeclaration | L13–13 | string Drilling.File.PowerTable.CPowerTableFile._directory |
| _initialDirectory | FieldDeclaration | L14–14 | string? Drilling.File.PowerTable.CPowerTableFile._initialDirectory |
| MeasurementLocks | FieldDeclaration | L15–15 | System.Collections.Concurrent.ConcurrentDictionary<string, object> Drilling.File.PowerTable.CPowerTableFile.MeasurementLocks |
| .ctor | ConstructorDeclaration | L19–28 | Drilling.File.PowerTable.CPowerTableFile.CPowerTableFile(string, bool) |
| CreateRun | MethodDeclaration | L32–33 | Drilling.Common.Interface.CPowerMeasureRun Drilling.File.PowerTable.CPowerTableFile.CreateRun(Drilling.Common.Managers.CManager, Drilling.Common.Managers.ST_RECIPE_DEFINITION, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET>, bool) |
| CreateRun | MethodDeclaration | L35–40 | Drilling.Common.Interface.CPowerMeasureRun Drilling.File.PowerTable.CPowerTableFile.CreateRun(Drilling.Common.Managers.CManager, Drilling.Common.Managers.ST_RECIPE_DEFINITION, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET>, bool, System.Action<string>?) |
| SaveReport | MethodDeclaration | L42–63 | string Drilling.File.PowerTable.CPowerTableFile.SaveReport(string, Drilling.Common.Interface.ST_POWER_MEASURE_REPORT) |
| GetPath | MethodDeclaration | L65–70 | string Drilling.File.PowerTable.CPowerTableFile.GetPath(int) |
| ResolveAttenuatorAngle | MethodDeclaration | L76–144 | double Drilling.File.PowerTable.CPowerTableFile.ResolveAttenuatorAngle(int, double, System.Threading.CancellationToken) |
| ReadNumber | MethodDeclaration | L146–152 | double Drilling.File.PowerTable.CPowerTableFile.ReadNumber(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, int) |
| Format | MethodDeclaration | L154–154 | string Drilling.File.PowerTable.CPowerTableFile.Format(double) |
| FindStart | MethodDeclaration | L157–194 | Drilling.Common.Interface.ST_POWER_MEASURE_START Drilling.File.PowerTable.CPowerTableFile.FindStart(int, double, System.Threading.CancellationToken) |
| SaveMeasurement | MethodDeclaration | L197–232 | void Drilling.File.PowerTable.CPowerTableFile.SaveMeasurement(int, double, double, System.Threading.CancellationToken) |
| LoadMeasurementPoints | MethodDeclaration | L234–253 | System.Collections.Generic.List<(double Angle, double Power)> Drilling.File.PowerTable.CPowerTableFile.LoadMeasurementPoints(string, System.Threading.CancellationToken) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `_directory` · L13–13

[Drilling.File/PowerTable/CPowerTableFile.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.File/PowerTable/CPowerTableFile.cs#L13-L13)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.PowerTable.CPowerTableFile._directory |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/PowerTable/CPowerTableFile.cs:316:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_initialDirectory` · L14–14

[Drilling.File/PowerTable/CPowerTableFile.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.File/PowerTable/CPowerTableFile.cs#L14-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.File.PowerTable.CPowerTableFile._initialDirectory |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.File/PowerTable/CPowerTableFile.cs:316:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `MeasurementLocks` · L15–15

[Drilling.File/PowerTable/CPowerTableFile.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.File/PowerTable/CPowerTableFile.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Concurrent.ConcurrentDictionary<string, object> Drilling.File.PowerTable.CPowerTableFile.MeasurementLocks |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | System.Collections.Concurrent.ConcurrentDictionary<string, object> |
| 소속 타입 | source:Drilling.File/PowerTable/CPowerTableFile.cs:316:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 15 | new | resolved | System.Collections.Concurrent.ConcurrentDictionary<string, object>.ConcurrentDictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.OrdinalIgnoreCase) |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: MeasurementLocks = new(StringComparer.OrdinalIgnoreCase) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L19–28

[Drilling.File/PowerTable/CPowerTableFile.cs:19–28](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.File/PowerTable/CPowerTableFile.cs#L19-L28)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.File.PowerTable.CPowerTableFile.CPowerTableFile(string, bool) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/PowerTable/CPowerTableFile.cs:316:ClassDeclaration |

원본 XML 주석:

````xml
/// <param name = "configRoot">The application's Config directory.</param>
````

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| configRoot | string | None | False /  |
| simulation | bool | None | True / false |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/PowerTable/CPowerTableFile.cs:38–38](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.File/PowerTable/CPowerTableFile.cs#L38-L38) | new CPowerTableFile | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:3701–3701](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L3701-L3701) | new Drilling.File.PowerTable.CPowerTableFile | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:3854–3854](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L3854-L3854) | new Drilling.File.PowerTable.CPowerTableFile | False |
| [Drilling.UI/Menu/Menus/CMenuManual.cs:4593–4593](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuManual.cs#L4593-L4593) | new CPowerTableFile | False |
| [Drilling.UI/Menu/Menus/CMenuManual.cs:6342–6342](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuManual.cs#L6342-L6342) | new CPowerTableFile | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 21 | ArgumentException.ThrowIfNullOrWhiteSpace | resolved | void System.ArgumentException.ThrowIfNullOrWhiteSpace(string?, string?) |
| 22 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 22 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 26 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ArgumentException.ThrowIfNullOrWhiteSpace(configRoot) |
| 22 | assignment | 값을 대상에 대입합니다: _directory = Path.GetFullPath(Path.Combine(configRoot, "PowerTable")) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(Path.Combine(configRoot, "PowerTable")) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(configRoot, "PowerTable") |
| 23 | if | 조건에 따라 분기합니다: if (simulation) |
| 25 | assignment | 값을 대상에 대입합니다: _initialDirectory = _directory |
| 26 | assignment | 값을 대상에 대입합니다: _directory = Path.Combine(_directory, "Simulation") |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_directory, "Simulation") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M[".ctor"]
 N0["L23 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateRun` · L32–33

[Drilling.File/PowerTable/CPowerTableFile.cs:32–33](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.File/PowerTable/CPowerTableFile.cs#L32-L33)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.CPowerMeasureRun Drilling.File.PowerTable.CPowerTableFile.CreateRun(Drilling.Common.Managers.CManager, Drilling.Common.Managers.ST_RECIPE_DEFINITION, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET>, bool) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.Common.Interface.CPowerMeasureRun |
| 소속 타입 | source:Drilling.File/PowerTable/CPowerTableFile.cs:316:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| manager | Drilling.Common.Managers.CManager | None | False /  |
| recipe | Drilling.Common.Managers.ST_RECIPE_DEFINITION | None | False /  |
| targets | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET> | None | False /  |
| automatic | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 33 | CreateRun | resolved | Drilling.Common.Interface.CPowerMeasureRun Drilling.File.PowerTable.CPowerTableFile.CreateRun(Drilling.Common.Managers.CManager, Drilling.Common.Managers.ST_RECIPE_DEFINITION, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET>, bool, System.Action<string>?) · Drilling.File/PowerTable/CPowerTableFile.cs:35 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateRun(manager, recipe, targets, automatic, onLogWarning: null) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateRun` · L35–40

[Drilling.File/PowerTable/CPowerTableFile.cs:35–40](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.File/PowerTable/CPowerTableFile.cs#L35-L40)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.CPowerMeasureRun Drilling.File.PowerTable.CPowerTableFile.CreateRun(Drilling.Common.Managers.CManager, Drilling.Common.Managers.ST_RECIPE_DEFINITION, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET>, bool, System.Action<string>?) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.Common.Interface.CPowerMeasureRun |
| 소속 타입 | source:Drilling.File/PowerTable/CPowerTableFile.cs:316:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| manager | Drilling.Common.Managers.CManager | None | False /  |
| recipe | Drilling.Common.Managers.ST_RECIPE_DEFINITION | None | False /  |
| targets | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET> | None | False /  |
| automatic | bool | None | False /  |
| onLogWarning | System.Action<string>? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/PowerTable/CPowerTableFile.cs:33–33](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.File/PowerTable/CPowerTableFile.cs#L33-L33) | CreateRun | False |
| [Drilling.UI/CRootView.cs:3286–3287](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/CRootView.cs#L3286-L3287) | Drilling.File.PowerTable.CPowerTableFile.CreateRun | False |
| [Drilling.UI/Menu/Menus/CMenuManual.cs:6352–6352](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuManual.cs#L6352-L6352) | CPowerTableFile.CreateRun | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 37 | new | resolved | Drilling.Common.Interface.CPowerMeasureRun.CPowerMeasureRun(Drilling.Common.Managers.CManager, Drilling.Common.Managers.ST_RECIPE_DEFINITION, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET>, bool, System.Func<int, bool, Drilling.Common.Interface.IPowerMeasureTable>, System.Action<Drilling.Common.Interface.ST_POWER_MEASURE_REPORT>, System.Action<Drilling.Common.Interface.ST_POWER_MEASURE_REPORT>?, System.Action<string>?) · Drilling.Common/Interface/CPowerMeasureRun.cs:9 |
| 38 | new CPowerTableFile | resolved | Drilling.File.PowerTable.CPowerTableFile.CPowerTableFile(string, bool) · Drilling.File/PowerTable/CPowerTableFile.cs:19 |
| 39 | SaveReport | resolved | string Drilling.File.PowerTable.CPowerTableFile.SaveReport(string, Drilling.Common.Interface.ST_POWER_MEASURE_REPORT) · Drilling.File/PowerTable/CPowerTableFile.cs:42 |
| 40 | CPowerUnifiedLogFile.Append | resolved | string Drilling.File.PowerTable.CPowerUnifiedLogFile.Append(string, Drilling.Common.Interface.ST_POWER_MEASURE_REPORT, System.TimeSpan?) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:38 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(manager, recipe, targets, automatic, (_, simulation) => new CPowerTableFile(manager.ConfigRoot, simulation), report => SaveReport(manager.ConfigRoot, report), report => CPowerUnifiedLogFile.Append(manager.ConfigRoot,… |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CPowerTableFile(manager.ConfigRoot, simulation) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveReport(manager.ConfigRoot, report) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CPowerUnifiedLogFile.Append(manager.ConfigRoot, report) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveReport` · L42–63

[Drilling.File/PowerTable/CPowerTableFile.cs:42–63](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.File/PowerTable/CPowerTableFile.cs#L42-L63)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.PowerTable.CPowerTableFile.SaveReport(string, Drilling.Common.Interface.ST_POWER_MEASURE_REPORT) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/PowerTable/CPowerTableFile.cs:316:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| configRoot | string | None | False /  |
| report | Drilling.Common.Interface.ST_POWER_MEASURE_REPORT | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/PowerTable/CPowerTableFile.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.File/PowerTable/CPowerTableFile.cs#L39-L39) | SaveReport | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 44 | new string | resolved | string.String(char[]?) |
| 44 | report.RecipeId.Select(c => Path.GetInvalidFileNameChars().Contains(c) ? '_' : c).ToArray | resolved | char[] System.Collections.Generic.IEnumerable<char>.ToArray<char>() |
| 44 | report.RecipeId.Select | resolved | System.Collections.Generic.IEnumerable<char> System.Collections.Generic.IEnumerable<char>.Select<char, char>(System.Func<char, char>) |
| 44 | Path.GetInvalidFileNameChars().Contains | resolved | bool System.ReadOnlySpan<char>.Contains<char>(char) |
| 44 | Path.GetInvalidFileNameChars | resolved | char[] System.IO.Path.GetInvalidFileNameChars() |
| 45 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 46 | Path.Combine | resolved | string System.IO.Path.Combine(string, string, string, string) |
| 46 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |
| 46 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 47 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 48 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 48 | Guid.NewGuid | resolved | System.Guid System.Guid.NewGuid() |
| 49 | new StringBuilder | resolved | System.Text.StringBuilder.StringBuilder(string?) |
| 52 | new | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE.ST_POWER_MEASURE_SAMPLE(int, double, double, double, string) · Drilling.Common/Interface/CPowerMeasureService.cs:358 |
| 55 | report.StartedAt.ToString | resolved | string System.DateTimeOffset.ToString(string?) |
| 55 | report.FinishedAt.ToString | resolved | string System.DateTimeOffset.ToString(string?) |
| 56 | text.AppendLine | resolved | System.Text.StringBuilder System.Text.StringBuilder.AppendLine(string?) |
| 56 | string.Join | resolved | string string.Join<string>(char, System.Collections.Generic.IEnumerable<string>) |
| 56 | fields.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<object?>.Select<object?, string>(System.Func<object?, string>) |
| 56 | Convert.ToString | resolved | string? System.Convert.ToString(object?, System.IFormatProvider?) |
| 56 | .Replace | resolved | string string.Replace(string, string?) |
| 60 | System.IO.File.WriteAllText | resolved | void System.IO.File.WriteAllText(string, string?, System.Text.Encoding) |
| 60 | text.ToString | resolved · 동적 구현 선택 가능 | string System.Text.StringBuilder.ToString() |
| 60 | new UTF8Encoding | resolved | System.Text.UTF8Encoding.UTF8Encoding(bool) |
| 60 | System.IO.File.Move | resolved | void System.IO.File.Move(string, string) |
| 61 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 61 | System.IO.File.Delete | resolved | void System.IO.File.Delete(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new string(report.RecipeId.Select(c => Path.GetInvalidFileNameChars().Contains(c) ? '_' : c).ToArray()) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: report.RecipeId.Select(c => Path.GetInvalidFileNameChars().Contains(c) ? '_' : c).ToArray() |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: report.RecipeId.Select(c => Path.GetInvalidFileNameChars().Contains(c) ? '_' : c) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetInvalidFileNameChars().Contains(c) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetInvalidFileNameChars() |
| 44 | conditional-expression | 조건에 따라 결과식을 선택합니다: Path.GetInvalidFileNameChars().Contains(c) ? '_' : c |
| 44 | local-declaration | 지역 변수를 선언합니다: var folder = new string(report.RecipeId.Select(c => Path.GetInvalidFileNameChars().Contains(c) ? '_' : c).ToArray()); |
| 44 | variable-initializer | 변수의 초기값을 지정합니다: folder = new string(report.RecipeId.Select(c => Path.GetInvalidFileNameChars().Contains(c) ? '_' : c).ToArray()) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("유효한 Recipe 이름이 필요합니다.") |
| 45 | if | 조건에 따라 분기합니다: if (folder is "" or "." or "..") |
| 45 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("유효한 Recipe 이름이 필요합니다."); |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(Path.GetDirectoryName(Path.GetFullPath(configRoot))!, "Data", "PowerMeasure", folder) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(Path.GetFullPath(configRoot)) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(configRoot) |
| 46 | local-declaration | 지역 변수를 선언합니다: var directory = Path.Combine(Path.GetDirectoryName(Path.GetFullPath(configRoot))!, "Data", "PowerMeasure", folder); |
| 46 | variable-initializer | 변수의 초기값을 지정합니다: directory = Path.Combine(Path.GetDirectoryName(Path.GetFullPath(configRoot))!, "Data", "PowerMeasure", folder) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(directory) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory, $"{report.Origin}_{report.StartedAt:yyyyMMdd_HHmmss_fff}_{Guid.NewGuid():N}.csv") |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid() |
| 48 | local-declaration | 지역 변수를 선언합니다: var path = Path.Combine(directory, $"{report.Origin}_{report.StartedAt:yyyyMMdd_HHmmss_fff}_{Guid.NewGuid():N}.csv"); |
| 48 | variable-initializer | 변수의 초기값을 지정합니다: path = Path.Combine(directory, $"{report.Origin}_{report.StartedAt:yyyyMMdd_HHmmss_fff}_{Guid.NewGuid():N}.csv") |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StringBuilder("Recipe,Origin,StartedAt,FinishedAt,Head,Sensor,Simulation,Target_W,Settle_ms,MeasureCount,Interval_ms,Tolerance_W,MaxAttempts,State,Attempt,ATT_deg,Power_W,Diff_W,Result,Message\r\n") |
| 49 | local-declaration | 지역 변수를 선언합니다: var text = new StringBuilder("Recipe,Origin,StartedAt,FinishedAt,Head,Sensor,Simulation,Target_W,Settle_ms,MeasureCount,Interval_ms,Tolerance_W,MaxAttempts,State,Attempt,ATT_deg,Power_W,Diff_W,Result,Message\r\n"); |
| 49 | variable-initializer | 변수의 초기값을 지정합니다: text = new StringBuilder("Recipe,Origin,StartedAt,FinishedAt,Head,Sensor,Simulation,Target_W,Settle_ms,MeasureCount,Interval_ms,Tolerance_W,MaxAttempts,State,Attempt,ATT_deg,Power_W,Diff_W,Result,Message\r\n") |
| 50 | foreach | 컬렉션 요소를 순회합니다: foreach (var head in report.Snapshot.Heads) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(0, head.Angle ?? double.NaN, head.Power ?? double.NaN, double.NaN, head.State) |
| 52 | conditional-expression | 조건에 따라 결과식을 선택합니다: head.Samples.Count > 0 ? head.Samples : new ST_POWER_MEASURE_SAMPLE[] { new(0, head.Angle ?? double.NaN, head.Power ?? double.NaN, double.NaN, head.State) } |
| 52 | local-declaration | 지역 변수를 선언합니다: var samples = head.Samples.Count > 0 ? head.Samples : new ST_POWER_MEASURE_SAMPLE[] { new(0, head.Angle ?? double.NaN, head.Power ?? double.NaN, double.NaN, head.State) }; |
| 52 | variable-initializer | 변수의 초기값을 지정합니다: samples = head.Samples.Count > 0 ? head.Samples : new ST_POWER_MEASURE_SAMPLE[] { new(0, head.Angle ?? double.NaN, head.Power ?? double.NaN, double.NaN, head.State) } |
| 53 | foreach | 컬렉션 요소를 순회합니다: foreach (var sample in samples) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: report.StartedAt.ToString("O") |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: report.FinishedAt.ToString("O") |
| 55 | local-declaration | 지역 변수를 선언합니다: object?[] fields = [report.RecipeId, report.Origin, report.StartedAt.ToString("O"), report.FinishedAt.ToString("O"), head.Target.HeadNo, head.Target.PowerMeterNo, report.Simulation[head.Target.HeadNo], head.Target.TargetPower, hea |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: fields = [report.RecipeId, report.Origin, report.StartedAt.ToString("O"), report.FinishedAt.ToString("O"), head.Target.HeadNo, head.Target.PowerMeterNo, report.Simulation[head.Target.HeadNo], head.Target.TargetPower, head.Target.O |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.AppendLine(string.Join(',', fields.Select(value => "\"" + Convert.ToString(value, CultureInfo.InvariantCulture)?.Replace("\"", "\"\"") + "\""))) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(',', fields.Select(value => "\"" + Convert.ToString(value, CultureInfo.InvariantCulture)?.Replace("\"", "\"\"") + "\"")) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields.Select(value => "\"" + Convert.ToString(value, CultureInfo.InvariantCulture)?.Replace("\"", "\"\"") + "\"") |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToString(value, CultureInfo.InvariantCulture) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Replace("\"", "\"\"") |
| 59 | local-declaration | 지역 변수를 선언합니다: var temp = path + ".tmp"; |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: temp = path + ".tmp" |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllText(temp, text.ToString(), new UTF8Encoding(true)) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.ToString() |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new UTF8Encoding(true) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Move(temp, path) |
| 60 | try | 예외 처리 범위입니다: try |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(temp) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Delete(temp) |
| 61 | finally | 종료 정리 구간입니다: finally |
| 61 | if | 조건에 따라 분기합니다: if (System.IO.File.Exists(temp)) |
| 62 | return | 호출자에게 값 또는 제어를 반환합니다: return path; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SaveReport"]
 N0["L45 if"]
 M -->|포함| N0
 N1["L50 foreach"]
 M -->|포함| N1
 N2["L53 foreach"]
 N1 -->|포함| N2
 N3["L60 try"]
 M -->|포함| N3
 N4["L61 finally"]
 N3 -->|포함| N4
 N5["L61 if"]
 N3 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetPath` · L65–70

[Drilling.File/PowerTable/CPowerTableFile.cs:65–70](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.File/PowerTable/CPowerTableFile.cs#L65-L70)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.PowerTable.CPowerTableFile.GetPath(int) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/PowerTable/CPowerTableFile.cs:316:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| headNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/PowerTable/CPowerTableFile.cs:81–81](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.File/PowerTable/CPowerTableFile.cs#L81-L81) | GetPath | False |
| [Drilling.File/PowerTable/CPowerTableFile.cs:160–160](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.File/PowerTable/CPowerTableFile.cs#L160-L160) | GetPath | False |
| [Drilling.File/PowerTable/CPowerTableFile.cs:199–199](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.File/PowerTable/CPowerTableFile.cs#L199-L199) | GetPath | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 68 | new ArgumentOutOfRangeException | resolved | System.ArgumentOutOfRangeException.ArgumentOutOfRangeException(string?, string?) |
| 68 | nameof | unresolved | None |
| 69 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 67 | if | 조건에 따라 분기합니다: if (headNo is < 1 or > 8) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentOutOfRangeException(nameof(headNo), "PowerTable의 Head 번호는 1~8이어야 합니다.") |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(headNo) |
| 68 | throw | 예외를 발생/전달합니다: throw new ArgumentOutOfRangeException(nameof(headNo), "PowerTable의 Head 번호는 1~8이어야 합니다."); |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_directory, $"HEAD{headNo:00}.csv") |
| 69 | return | 호출자에게 값 또는 제어를 반환합니다: return Path.Combine(_directory, $"HEAD{headNo:00}.csv"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetPath"]
 N0["L67 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResolveAttenuatorAngle` · L76–144

[Drilling.File/PowerTable/CPowerTableFile.cs:76–144](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.File/PowerTable/CPowerTableFile.cs#L76-L144)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.File.PowerTable.CPowerTableFile.ResolveAttenuatorAngle(int, double, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.File/PowerTable/CPowerTableFile.cs:316:ClassDeclaration |

원본 XML 주석:

````xml
/// <summary>
        /// Reads fresh table data, then returns an exact point or a linear interpolation.
        /// Ambiguous tables and powers outside the measured range are rejected; no extrapolation is performed.
        /// </summary>
````

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| headNo | int | None | False /  |
| powerWatts | double | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:3719–3719](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L3719-L3719) | table.ResolveAttenuatorAngle | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:3855–3855](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L3855-L3855) | table.ResolveAttenuatorAngle | False |
| [Drilling.UI/Menu/Menus/CMenuManual.cs:4597–4597](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuManual.cs#L4597-L4597) | table.ResolveAttenuatorAngle | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 80 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 81 | GetPath | resolved | string Drilling.File.PowerTable.CPowerTableFile.GetPath(int) · Drilling.File/PowerTable/CPowerTableFile.cs:65 |
| 82 | powerWatts.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 85 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 86 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 87 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 88 | new FileNotFoundException | resolved | System.IO.FileNotFoundException.FileNotFoundException(string?, string?) |
| 89 | CCsvParser.ValidateRequiredHeaders | resolved | void Drilling.File.Parser.CCsvParser.ValidateRequiredHeaders(string, string, System.Collections.Generic.IEnumerable<System.Collections.Generic.IEnumerable<string>>) · Drilling.File/Parser/CCsvParser.cs:280 |
| 90 | CCsvParser.Read | resolved | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>> Drilling.File.Parser.CCsvParser.Read(string) · Drilling.File/Parser/CCsvParser.cs:12 |
| 91 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 93 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 94 | new List<(double Angle, double Power)> | resolved | System.Collections.Generic.List<(double Angle, double Power)>.List(int) |
| 97 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 99 | ReadNumber | resolved | double Drilling.File.PowerTable.CPowerTableFile.ReadNumber(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, int) · Drilling.File/PowerTable/CPowerTableFile.cs:146 |
| 100 | ReadNumber | resolved | double Drilling.File.PowerTable.CPowerTableFile.ReadNumber(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, int) · Drilling.File/PowerTable/CPowerTableFile.cs:146 |
| 102 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 104 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 105 | points.Add | resolved | void System.Collections.Generic.List<(double Angle, double Power)>.Add((double Angle, double Power)) |
| 108 | points.Sort | resolved | void System.Collections.Generic.List<(double Angle, double Power)>.Sort(System.Comparison<(double Angle, double Power)>) |
| 108 | left.Angle.CompareTo | resolved | int double.CompareTo(double) |
| 109 | Math.Sign | resolved | int System.Math.Sign(double) |
| 113 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 113 | Format | resolved | string Drilling.File.PowerTable.CPowerTableFile.Format(double) · Drilling.File/PowerTable/CPowerTableFile.cs:154 |
| 114 | Math.Sign | resolved | int System.Math.Sign(double) |
| 115 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 118 | Math.Min | resolved | double System.Math.Min(double, double) |
| 119 | Math.Max | resolved | double System.Math.Max(double, double) |
| 121 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 121 | Format | resolved | string Drilling.File.PowerTable.CPowerTableFile.Format(double) · Drilling.File/PowerTable/CPowerTableFile.cs:154 |
| 121 | Format | resolved | string Drilling.File.PowerTable.CPowerTableFile.Format(double) · Drilling.File/PowerTable/CPowerTableFile.cs:154 |
| 124 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 131 | Math.Min | resolved | double System.Math.Min(double, double) |
| 131 | Math.Max | resolved | double System.Math.Max(double, double) |
| 138 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 142 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?, System.Exception?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetPath(headNo) |
| 81 | local-declaration | 지역 변수를 선언합니다: var path = GetPath(headNo); |
| 81 | variable-initializer | 변수의 초기값을 지정합니다: path = GetPath(headNo) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: powerWatts.ToString("R", CultureInfo.InvariantCulture) |
| 82 | local-declaration | 지역 변수를 선언합니다: var context = $"HEAD {headNo:00} PowerTable 변환 실패 (요청 {powerWatts.ToString("R", CultureInfo.InvariantCulture)} W).\n파일: {path}"; |
| 82 | variable-initializer | 변수의 초기값을 지정합니다: context = $"HEAD {headNo:00} PowerTable 변환 실패 (요청 {powerWatts.ToString("R", CultureInfo.InvariantCulture)} W).\n파일: {path}" |
| 83 | try | 예외 처리 범위입니다: try |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(powerWatts) |
| 85 | if | 조건에 따라 분기합니다: if (!double.IsFinite(powerWatts) &#124;&#124; powerWatts < 0) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("요청 출력은 0 이상의 유한한 W 값이어야 합니다.") |
| 86 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("요청 출력은 0 이상의 유한한 W 값이어야 합니다."); |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(path) |
| 87 | if | 조건에 따라 분기합니다: if (!System.IO.File.Exists(path)) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FileNotFoundException("PowerTable 파일이 없습니다.", path) |
| 88 | throw | 예외를 발생/전달합니다: throw new FileNotFoundException("PowerTable 파일이 없습니다.", path); |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.ValidateRequiredHeaders(path, "PowerTable", [["Attenuator_deg"], ["Power_W"]]) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Read(path) |
| 90 | local-declaration | 지역 변수를 선언합니다: var rows = CCsvParser.Read(path); |
| 90 | variable-initializer | 변수의 초기값을 지정합니다: rows = CCsvParser.Read(path) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 92 | if | 조건에 따라 분기합니다: if (rows.Count < 2) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("PowerTable에는 서로 다른 각도의 측정값이 최소 2개 필요합니다.") |
| 93 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("PowerTable에는 서로 다른 각도의 측정값이 최소 2개 필요합니다."); |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<(double Angle, double Power)>(rows.Count) |
| 94 | local-declaration | 지역 변수를 선언합니다: var points = new List<(double Angle, double Power)>(rows.Count); |
| 94 | variable-initializer | 변수의 초기값을 지정합니다: points = new List<(double Angle, double Power)>(rows.Count) |
| 95 | variable-initializer | 변수의 초기값을 지정합니다: index = 0 |
| 95 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 0; index < rows.Count; index++) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 98 | local-declaration | 지역 변수를 선언합니다: var row = rows[index]; |
| 98 | variable-initializer | 변수의 초기값을 지정합니다: row = rows[index] |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadNumber(row, "Attenuator_deg", index + 1) |
| 99 | local-declaration | 지역 변수를 선언합니다: var angle = ReadNumber(row, "Attenuator_deg", index + 1); |
| 99 | variable-initializer | 변수의 초기값을 지정합니다: angle = ReadNumber(row, "Attenuator_deg", index + 1) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadNumber(row, "Power_W", index + 1) |
| 100 | local-declaration | 지역 변수를 선언합니다: var power = ReadNumber(row, "Power_W", index + 1); |
| 100 | variable-initializer | 변수의 초기값을 지정합니다: power = ReadNumber(row, "Power_W", index + 1) |
| 101 | if | 조건에 따라 분기합니다: if (angle is < 0 or > 360) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"측정값 {index + 1}: ATT 각도는 0~360 deg 범위여야 합니다.") |
| 102 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"측정값 {index + 1}: ATT 각도는 0~360 deg 범위여야 합니다."); |
| 103 | if | 조건에 따라 분기합니다: if (power < 0) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"측정값 {index + 1}: Power_W는 0 이상이어야 합니다.") |
| 104 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"측정값 {index + 1}: Power_W는 0 이상이어야 합니다."); |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Add((angle, power)) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Sort((left, right) => left.Angle.CompareTo(right.Angle)) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: left.Angle.CompareTo(right.Angle) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sign(points[1].Power - points[0].Power) |
| 109 | local-declaration | 지역 변수를 선언합니다: var direction = Math.Sign(points[1].Power - points[0].Power); |
| 109 | variable-initializer | 변수의 초기값을 지정합니다: direction = Math.Sign(points[1].Power - points[0].Power) |
| 110 | variable-initializer | 변수의 초기값을 지정합니다: index = 1 |
| 110 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 1; index < points.Count; index++) |
| 112 | if | 조건에 따라 분기합니다: if (points[index].Angle == points[index - 1].Angle) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"ATT 각도 {Format(points[index].Angle)} deg가 중복되었습니다.") |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(points[index].Angle) |
| 113 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"ATT 각도 {Format(points[index].Angle)} deg가 중복되었습니다."); |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sign(points[index].Power - points[index - 1].Power) |
| 114 | if | 조건에 따라 분기합니다: if (direction == 0 &#124;&#124; Math.Sign(points[index].Power - points[index - 1].Power) != direction) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("ATT 각도 순서에 따른 W 값은 계속 증가하거나 계속 감소해야 합니다. 같은 W 값 또는 방향이 바뀌는 구간이 있어 목표 각도를 결정할 수 없습니다.") |
| 115 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("ATT 각도 순서에 따른 W 값은 계속 증가하거나 계속 감소해야 합니다. 같은 W 값 또는 방향이 바뀌는 구간이 있어 목표 각도를 결정할 수 없습니다."); |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(points[0].Power, points[^1].Power) |
| 118 | local-declaration | 지역 변수를 선언합니다: var minPower = Math.Min(points[0].Power, points[^1].Power); |
| 118 | variable-initializer | 변수의 초기값을 지정합니다: minPower = Math.Min(points[0].Power, points[^1].Power) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(points[0].Power, points[^1].Power) |
| 119 | local-declaration | 지역 변수를 선언합니다: var maxPower = Math.Max(points[0].Power, points[^1].Power); |
| 119 | variable-initializer | 변수의 초기값을 지정합니다: maxPower = Math.Max(points[0].Power, points[^1].Power) |
| 120 | if | 조건에 따라 분기합니다: if (powerWatts < minPower &#124;&#124; powerWatts > maxPower) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"요청 출력이 PowerTable 범위 {Format(minPower)}~{Format(maxPower)} W를 벗어났습니다.") |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(minPower) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(maxPower) |
| 121 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"요청 출력이 PowerTable 범위 {Format(minPower)}~{Format(maxPower)} W를 벗어났습니다."); |
| 122 | variable-initializer | 변수의 초기값을 지정합니다: index = 0 |
| 122 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 0; index < points.Count; index++) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 125 | local-declaration | 지역 변수를 선언합니다: var point = points[index]; |
| 125 | variable-initializer | 변수의 초기값을 지정합니다: point = points[index] |
| 126 | if | 조건에 따라 분기합니다: if (powerWatts == point.Power) |
| 127 | return | 호출자에게 값 또는 제어를 반환합니다: return point.Angle; |
| 128 | if | 조건에 따라 분기합니다: if (index == 0) |
| 129 | continue | 다음 반복으로 진행합니다: continue; |
| 130 | local-declaration | 지역 변수를 선언합니다: var previous = points[index - 1]; |
| 130 | variable-initializer | 변수의 초기값을 지정합니다: previous = points[index - 1] |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(previous.Power, point.Power) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(previous.Power, point.Power) |
| 131 | if | 조건에 따라 분기합니다: if (powerWatts > Math.Min(previous.Power, point.Power) && powerWatts < Math.Max(previous.Power, point.Power)) |
| 133 | local-declaration | 지역 변수를 선언합니다: var fraction = (powerWatts - previous.Power) / (point.Power - previous.Power); |
| 133 | variable-initializer | 변수의 초기값을 지정합니다: fraction = (powerWatts - previous.Power) / (point.Power - previous.Power) |
| 134 | return | 호출자에게 값 또는 제어를 반환합니다: return previous.Angle + (point.Angle - previous.Angle) * fraction; |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("요청 출력에 해당하는 ATT 각도를 찾을 수 없습니다.") |
| 138 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("요청 출력에 해당하는 ATT 각도를 찾을 수 없습니다."); |
| 140 | catch | 지정 예외를 처리합니다: catch (Exception exception) when (exception is InvalidDataException or IOException or UnauthorizedAccessException) |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"{context}\n{exception.Message}", exception) |
| 142 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"{context}\n{exception.Message}", exception); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ResolveAttenuatorAngle"]
 N0["L83 try"]
 M -->|포함| N0
 N1["L85 if"]
 N0 -->|포함| N1
 N2["L87 if"]
 N0 -->|포함| N2
 N3["L92 if"]
 N0 -->|포함| N3
 N4["L95 for"]
 N0 -->|포함| N4
 N5["L101 if"]
 N4 -->|포함| N5
 N6["L103 if"]
 N4 -->|포함| N6
 N7["L110 for"]
 N0 -->|포함| N7
 N8["L112 if"]
 N7 -->|포함| N8
 N9["L114 if"]
 N7 -->|포함| N9
 N10["L120 if"]
 N0 -->|포함| N10
 N11["L122 for"]
 N0 -->|포함| N11
 N12["L126 if"]
 N11 -->|포함| N12
 N13["L128 if"]
 N11 -->|포함| N13
 N14["L131 if"]
 N11 -->|포함| N14
 N15["L140 catch"]
 N0 -->|포함| N15
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadNumber` · L146–152

[Drilling.File/PowerTable/CPowerTableFile.cs:146–152](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.File/PowerTable/CPowerTableFile.cs#L146-L152)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.File.PowerTable.CPowerTableFile.ReadNumber(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.File/PowerTable/CPowerTableFile.cs:316:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| row | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| name | string | None | False /  |
| measurementNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/PowerTable/CPowerTableFile.cs:99–99](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.File/PowerTable/CPowerTableFile.cs#L99-L99) | ReadNumber | False |
| [Drilling.File/PowerTable/CPowerTableFile.cs:100–100](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.File/PowerTable/CPowerTableFile.cs#L100-L100) | ReadNumber | False |
| [Drilling.File/PowerTable/CPowerTableFile.cs:242–242](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.File/PowerTable/CPowerTableFile.cs#L242-L242) | ReadNumber | False |
| [Drilling.File/PowerTable/CPowerTableFile.cs:243–243](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.File/PowerTable/CPowerTableFile.cs#L243-L243) | ReadNumber | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 148 | CCsvParser.Get | resolved | string Drilling.File.Parser.CCsvParser.Get(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) · Drilling.File/Parser/CCsvParser.cs:168 |
| 149 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 149 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 150 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Get(row, name) |
| 148 | local-declaration | 지역 변수를 선언합니다: var text = CCsvParser.Get(row, name); |
| 148 | variable-initializer | 변수의 초기값을 지정합니다: text = CCsvParser.Get(row, name) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(text, NumberStyles.Float, CultureInfo.InvariantCulture, out var value) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(value) |
| 149 | if | 조건에 따라 분기합니다: if (!double.TryParse(text, NumberStyles.Float, CultureInfo.InvariantCulture, out var value) &#124;&#124; !double.IsFinite(value)) |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"측정값 {measurementNo}: {name}은 유한한 숫자여야 합니다. 소수점은 '.'을 사용하세요. 입력: {text}") |
| 150 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"측정값 {measurementNo}: {name}은 유한한 숫자여야 합니다. 소수점은 '.'을 사용하세요. 입력: {text}"); |
| 151 | return | 호출자에게 값 또는 제어를 반환합니다: return value; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadNumber"]
 N0["L149 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Format` · L154–154

[Drilling.File/PowerTable/CPowerTableFile.cs:154–154](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.File/PowerTable/CPowerTableFile.cs#L154-L154)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.PowerTable.CPowerTableFile.Format(double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/PowerTable/CPowerTableFile.cs:316:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/PowerTable/CPowerTableFile.cs:113–113](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.File/PowerTable/CPowerTableFile.cs#L113-L113) | Format | False |
| [Drilling.File/PowerTable/CPowerTableFile.cs:121–121](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.File/PowerTable/CPowerTableFile.cs#L121-L121) | Format | False |
| [Drilling.File/PowerTable/CPowerTableFile.cs:121–121](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.File/PowerTable/CPowerTableFile.cs#L121-L121) | Format | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 154 | value.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.ToString("R", CultureInfo.InvariantCulture) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FindStart` · L157–194

[Drilling.File/PowerTable/CPowerTableFile.cs:157–194](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.File/PowerTable/CPowerTableFile.cs#L157-L194)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.ST_POWER_MEASURE_START Drilling.File.PowerTable.CPowerTableFile.FindStart(int, double, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.Common.Interface.ST_POWER_MEASURE_START |
| 소속 타입 | source:Drilling.File/PowerTable/CPowerTableFile.cs:316:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| headNo | int | None | False /  |
| targetPower | double | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 159 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 160 | GetPath | resolved | string Drilling.File.PowerTable.CPowerTableFile.GetPath(int) · Drilling.File/PowerTable/CPowerTableFile.cs:65 |
| 161 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 162 | new ArgumentOutOfRangeException | resolved | System.ArgumentOutOfRangeException.ArgumentOutOfRangeException(string?) |
| 162 | nameof | unresolved | None |
| 164 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 165 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 168 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 169 | new | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_START.ST_POWER_MEASURE_START(double?, string) · Drilling.Common/Interface/CPowerMeasureService.cs:421 |
| 170 | LoadMeasurementPoints | resolved | System.Collections.Generic.List<(double Angle, double Power)> Drilling.File.PowerTable.CPowerTableFile.LoadMeasurementPoints(string, System.Threading.CancellationToken) · Drilling.File/PowerTable/CPowerTableFile.cs:234 |
| 171 | points.Where(p => p.Power == targetPower).ToArray | resolved | (double Angle, double Power)[] System.Collections.Generic.IEnumerable<(double Angle, double Power)>.ToArray<(double Angle, double Power)>() |
| 171 | points.Where | resolved | System.Collections.Generic.IEnumerable<(double Angle, double Power)> System.Collections.Generic.IEnumerable<(double Angle, double Power)>.Where<(double Angle, double Power)>(System.Func<(double Angle, double Power), bool>) |
| 173 | new | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_START.ST_POWER_MEASURE_START(double?, string) · Drilling.Common/Interface/CPowerMeasureService.cs:421 |
| 174 | new | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE.ST_POWER_MEASURE_REFERENCE(int?, double, double) · Drilling.Common/Interface/CPowerMeasureEvidence.cs:7 |
| 176 | new | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_START.ST_POWER_MEASURE_START(double?, string) · Drilling.Common/Interface/CPowerMeasureService.cs:421 |
| 177 | new List<(double Angle, ST_POWER_MEASURE_REFERENCE First, ST_POWER_MEASURE_REFERENCE Second)> | resolved | System.Collections.Generic.List<(double Angle, Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE First, Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE Second)>.List() |
| 182 | Math.Min | resolved | double System.Math.Min(double, double) |
| 182 | Math.Max | resolved | double System.Math.Max(double, double) |
| 183 | candidates.Add | resolved | void System.Collections.Generic.List<(double Angle, Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE First, Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE Second)>.Add((double Angle, Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE First, Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE Second)) |
| 183 | new | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE.ST_POWER_MEASURE_REFERENCE(int?, double, double) · Drilling.Common/Interface/CPowerMeasureEvidence.cs:7 |
| 183 | new | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE.ST_POWER_MEASURE_REFERENCE(int?, double, double) · Drilling.Common/Interface/CPowerMeasureEvidence.cs:7 |
| 186 | new | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_START.ST_POWER_MEASURE_START(double?, string) · Drilling.Common/Interface/CPowerMeasureService.cs:421 |
| 188 | new | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_START.ST_POWER_MEASURE_START(double?, string) · Drilling.Common/Interface/CPowerMeasureService.cs:421 |
| 192 | new | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_START.ST_POWER_MEASURE_START(double?, string) · Drilling.Common/Interface/CPowerMeasureService.cs:421 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetPath(headNo) |
| 160 | local-declaration | 지역 변수를 선언합니다: var path = GetPath(headNo); |
| 160 | variable-initializer | 변수의 초기값을 지정합니다: path = GetPath(headNo) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(targetPower) |
| 161 | if | 조건에 따라 분기합니다: if (!double.IsFinite(targetPower) &#124;&#124; targetPower < 0) |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentOutOfRangeException(nameof(targetPower)) |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(targetPower) |
| 162 | throw | 예외를 발생/전달합니다: throw new ArgumentOutOfRangeException(nameof(targetPower)); |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(path) |
| 164 | if | 조건에 따라 분기합니다: if (!System.IO.File.Exists(path) && _initialDirectory is not null) |
| 165 | assignment | 값을 대상에 대입합니다: path = Path.Combine(_initialDirectory, $"HEAD{headNo:00}.csv") |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_initialDirectory, $"HEAD{headNo:00}.csv") |
| 166 | try | 예외 처리 범위입니다: try |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(path) |
| 168 | if | 조건에 따라 분기합니다: if (!System.IO.File.Exists(path)) |
| 169 | assignment | 값을 대상에 대입합니다: SourcePath = path |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(null, "PowerTable 파일 없음") { SourcePath = path } |
| 169 | return | 호출자에게 값 또는 제어를 반환합니다: return new(null, "PowerTable 파일 없음") { SourcePath = path }; |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadMeasurementPoints(path, token) |
| 170 | local-declaration | 지역 변수를 선언합니다: var points = LoadMeasurementPoints(path, token); |
| 170 | variable-initializer | 변수의 초기값을 지정합니다: points = LoadMeasurementPoints(path, token) |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Where(p => p.Power == targetPower).ToArray() |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Where(p => p.Power == targetPower) |
| 171 | local-declaration | 지역 변수를 선언합니다: var exact = points.Where(p => p.Power == targetPower).ToArray(); |
| 171 | variable-initializer | 변수의 초기값을 지정합니다: exact = points.Where(p => p.Power == targetPower).ToArray() |
| 172 | if | 조건에 따라 분기합니다: if (exact.Length == 1) |
| 173 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(exact[0].Angle, "PowerTable 실측값") { Kind = "TABLE_EXACT", SourcePath = path, Reference1 = new(null, exact[0].Angle, exact[0].Power) } |
| 173 | return | 호출자에게 값 또는 제어를 반환합니다: return new(exact[0].Angle, "PowerTable 실측값") { Kind = "TABLE_EXACT", SourcePath = path, Reference1 = new(null, exact[0].Angle, exact[0].Power) }; |
| 174 | assignment | 값을 대상에 대입합니다: Kind = "TABLE_EXACT" |
| 174 | assignment | 값을 대상에 대입합니다: SourcePath = path |
| 174 | assignment | 값을 대상에 대입합니다: Reference1 = new(null, exact[0].Angle, exact[0].Power) |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(null, exact[0].Angle, exact[0].Power) |
| 175 | if | 조건에 따라 분기합니다: if (exact.Length > 1) |
| 176 | assignment | 값을 대상에 대입합니다: SourcePath = path |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(null, "목표 W에 해당하는 ATT 각도가 여러 개임") { SourcePath = path } |
| 176 | return | 호출자에게 값 또는 제어를 반환합니다: return new(null, "목표 W에 해당하는 ATT 각도가 여러 개임") { SourcePath = path }; |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<(double Angle, ST_POWER_MEASURE_REFERENCE First, ST_POWER_MEASURE_REFERENCE Second)>() |
| 177 | local-declaration | 지역 변수를 선언합니다: var candidates = new List<(double Angle, ST_POWER_MEASURE_REFERENCE First, ST_POWER_MEASURE_REFERENCE Second)>(); |
| 177 | variable-initializer | 변수의 초기값을 지정합니다: candidates = new List<(double Angle, ST_POWER_MEASURE_REFERENCE First, ST_POWER_MEASURE_REFERENCE Second)>() |
| 178 | variable-initializer | 변수의 초기값을 지정합니다: i = 1 |
| 178 | for | 초기화·조건·증감이 있는 반복입니다: for (var i = 1; i < points.Count; i++) |
| 180 | local-declaration | 지역 변수를 선언합니다: var a = points[i - 1]; |
| 180 | variable-initializer | 변수의 초기값을 지정합니다: a = points[i - 1] |
| 181 | local-declaration | 지역 변수를 선언합니다: var b = points[i]; |
| 181 | variable-initializer | 변수의 초기값을 지정합니다: b = points[i] |
| 182 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(a.Power, b.Power) |
| 182 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(a.Power, b.Power) |
| 182 | if | 조건에 따라 분기합니다: if (targetPower > Math.Min(a.Power, b.Power) && targetPower < Math.Max(a.Power, b.Power)) |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: candidates.Add((a.Angle + (targetPower - a.Power) * (b.Angle - a.Angle) / (b.Power - a.Power), new(null, a.Angle, a.Power), new(null, b.Angle, b.Power))) |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(null, a.Angle, a.Power) |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(null, b.Angle, b.Power) |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(candidates[0].Angle, "PowerTable 선형 보간") { Kind = "TABLE_INTERPOLATED", SourcePath = path, Reference1 = candidates[0].First, Reference2 = candidates[0].Second } |
| 186 | conditional-expression | 조건에 따라 결과식을 선택합니다: candidates.Count == 1 ? new(candidates[0].Angle, "PowerTable 선형 보간") { Kind = "TABLE_INTERPOLATED", SourcePath = path, Reference1 = candidates[0].First, Reference2 = candidates[0].Second } : new(null, candidates.Count == 0 ? "목표 W |
| 186 | return | 호출자에게 값 또는 제어를 반환합니다: return candidates.Count == 1 ? new(candidates[0].Angle, "PowerTable 선형 보간") { Kind = "TABLE_INTERPOLATED", SourcePath = path, Reference1 = candidates[0].First, Reference2 = candidates[0].Second } : new(null, candidates.Count == 0  |
| 187 | assignment | 값을 대상에 대입합니다: Kind = "TABLE_INTERPOLATED" |
| 187 | assignment | 값을 대상에 대입합니다: SourcePath = path |
| 187 | assignment | 값을 대상에 대입합니다: Reference1 = candidates[0].First |
| 187 | assignment | 값을 대상에 대입합니다: Reference2 = candidates[0].Second |
| 188 | assignment | 값을 대상에 대입합니다: SourcePath = path |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(null, candidates.Count == 0 ? "목표 W를 포함하는 PowerTable 구간 없음" : "목표 W에 해당하는 PowerTable 구간이 여러 개임") { SourcePath = path } |
| 188 | conditional-expression | 조건에 따라 결과식을 선택합니다: candidates.Count == 0 ? "목표 W를 포함하는 PowerTable 구간 없음" : "목표 W에 해당하는 PowerTable 구간이 여러 개임" |
| 190 | catch | 지정 예외를 처리합니다: catch (Exception error) when (error is InvalidDataException or IOException or UnauthorizedAccessException) |
| 192 | assignment | 값을 대상에 대입합니다: SourcePath = path |
| 192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(null, $"PowerTable 조회 불가: {error.Message}") { SourcePath = path } |
| 192 | return | 호출자에게 값 또는 제어를 반환합니다: return new(null, $"PowerTable 조회 불가: {error.Message}") { SourcePath = path }; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FindStart"]
 N0["L161 if"]
 M -->|포함| N0
 N1["L164 if"]
 M -->|포함| N1
 N2["L166 try"]
 M -->|포함| N2
 N3["L168 if"]
 N2 -->|포함| N3
 N4["L172 if"]
 N2 -->|포함| N4
 N5["L175 if"]
 N2 -->|포함| N5
 N6["L178 for"]
 N2 -->|포함| N6
 N7["L182 if"]
 N6 -->|포함| N7
 N8["L190 catch"]
 N2 -->|포함| N8
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveMeasurement` · L197–232

[Drilling.File/PowerTable/CPowerTableFile.cs:197–232](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.File/PowerTable/CPowerTableFile.cs#L197-L232)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.PowerTable.CPowerTableFile.SaveMeasurement(int, double, double, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/PowerTable/CPowerTableFile.cs:316:ClassDeclaration |

원본 XML 주석:

````xml
/// <summary>Keep the final measured W (not the requested W). Replace the same angle, otherwise insert.</summary>
````

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| headNo | int | None | False /  |
| angle | double | None | False /  |
| measuredPower | double | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 199 | GetPath | resolved | string Drilling.File.PowerTable.CPowerTableFile.GetPath(int) · Drilling.File/PowerTable/CPowerTableFile.cs:65 |
| 200 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 200 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 201 | new ArgumentException | resolved | System.ArgumentException.ArgumentException(string?) |
| 202 | MeasurementLocks.GetOrAdd | resolved | object System.Collections.Concurrent.ConcurrentDictionary<string, object>.GetOrAdd(string, System.Func<string, object>) |
| 202 | new object | resolved | object.Object() |
| 204 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 206 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 206 | LoadMeasurementPoints | resolved | System.Collections.Generic.List<(double Angle, double Power)> Drilling.File.PowerTable.CPowerTableFile.LoadMeasurementPoints(string, System.Threading.CancellationToken) · Drilling.File/PowerTable/CPowerTableFile.cs:234 |
| 207 | points.FindIndex | resolved | int System.Collections.Generic.List<(double Angle, double Power)>.FindIndex(System.Predicate<(double Angle, double Power)>) |
| 207 | Math.Abs | resolved | double System.Math.Abs(double) |
| 211 | points.Add | resolved | void System.Collections.Generic.List<(double Angle, double Power)>.Add((double Angle, double Power)) |
| 212 | points.Sort | resolved | void System.Collections.Generic.List<(double Angle, double Power)>.Sort(System.Comparison<(double Angle, double Power)>) |
| 212 | a.Angle.CompareTo | resolved | int double.CompareTo(double) |
| 213 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 213 | points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<(double Angle, double Power)>.Select<(double Angle, double Power), string>(System.Func<(double Angle, double Power), string>) |
| 213 | p.Angle.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 213 | p.Power.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 214 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 215 | Guid.NewGuid().ToString | resolved | string System.Guid.ToString(string?) |
| 215 | Guid.NewGuid | resolved | System.Guid System.Guid.NewGuid() |
| 218 | System.IO.File.WriteAllText | resolved | void System.IO.File.WriteAllText(string, string?, System.Text.Encoding) |
| 218 | new UTF8Encoding | resolved | System.Text.UTF8Encoding.UTF8Encoding(bool) |
| 219 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 221 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 222 | System.IO.File.Replace | resolved | void System.IO.File.Replace(string, string, string?) |
| 224 | System.IO.File.Move | resolved | void System.IO.File.Move(string, string) |
| 228 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 229 | System.IO.File.Delete | resolved | void System.IO.File.Delete(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetPath(headNo) |
| 199 | local-declaration | 지역 변수를 선언합니다: var path = GetPath(headNo); |
| 199 | variable-initializer | 변수의 초기값을 지정합니다: path = GetPath(headNo) |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(angle) |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(measuredPower) |
| 200 | if | 조건에 따라 분기합니다: if (!double.IsFinite(angle) &#124;&#124; angle is < 0 or > 360 &#124;&#124; !double.IsFinite(measuredPower) &#124;&#124; measuredPower < 0) |
| 201 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentException("PowerTable에는 유효한 ATT 각도(0~360°)와 측정 W(0 이상)만 저장할 수 있습니다.") |
| 201 | throw | 예외를 발생/전달합니다: throw new ArgumentException("PowerTable에는 유효한 ATT 각도(0~360°)와 측정 W(0 이상)만 저장할 수 있습니다."); |
| 202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MeasurementLocks.GetOrAdd(path, _ => new object ()) |
| 202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new object () |
| 202 | lock | 공유 상태의 임계 구역에 진입합니다: lock (MeasurementLocks.GetOrAdd(path, _ => new object ())) |
| 204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(path) |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadMeasurementPoints(path, token) |
| 206 | conditional-expression | 조건에 따라 결과식을 선택합니다: System.IO.File.Exists(path) ? LoadMeasurementPoints(path, token) : [] |
| 206 | local-declaration | 지역 변수를 선언합니다: var points = System.IO.File.Exists(path) ? LoadMeasurementPoints(path, token) : []; |
| 206 | variable-initializer | 변수의 초기값을 지정합니다: points = System.IO.File.Exists(path) ? LoadMeasurementPoints(path, token) : [] |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.FindIndex(p => Math.Abs(p.Angle - angle) <= 0.000001) |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(p.Angle - angle) |
| 207 | local-declaration | 지역 변수를 선언합니다: var index = points.FindIndex(p => Math.Abs(p.Angle - angle) <= 0.000001); |
| 207 | variable-initializer | 변수의 초기값을 지정합니다: index = points.FindIndex(p => Math.Abs(p.Angle - angle) <= 0.000001) |
| 208 | if | 조건에 따라 분기합니다: if (index >= 0) |
| 209 | assignment | 값을 대상에 대입합니다: points[index] = (angle, measuredPower) |
| 210 | else | 앞 조건이 거짓인 경로입니다: else |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Add((angle, measuredPower)) |
| 212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Sort((a, b) => a.Angle.CompareTo(b.Angle)) |
| 212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: a.Angle.CompareTo(b.Angle) |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("\r\n", points.Select(p => $"{p.Angle.ToString("R", CultureInfo.InvariantCulture)},{p.Power.ToString("R", CultureInfo.InvariantCulture)}")) |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(p => $"{p.Angle.ToString("R", CultureInfo.InvariantCulture)},{p.Power.ToString("R", CultureInfo.InvariantCulture)}") |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: p.Angle.ToString("R", CultureInfo.InvariantCulture) |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: p.Power.ToString("R", CultureInfo.InvariantCulture) |
| 213 | local-declaration | 지역 변수를 선언합니다: var text = "Attenuator_deg,Power_W\r\n" + string.Join("\r\n", points.Select(p => $"{p.Angle.ToString("R", CultureInfo.InvariantCulture)},{p.Power.ToString("R", CultureInfo.InvariantCulture)}")) + "\r\n"; |
| 213 | variable-initializer | 변수의 초기값을 지정합니다: text = "Attenuator_deg,Power_W\r\n" + string.Join("\r\n", points.Select(p => $"{p.Angle.ToString("R", CultureInfo.InvariantCulture)},{p.Power.ToString("R", CultureInfo.InvariantCulture)}")) + "\r\n" |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(_directory) |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid().ToString("N") |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid() |
| 215 | local-declaration | 지역 변수를 선언합니다: var temporary = path + "." + Guid.NewGuid().ToString("N") + ".tmp"; |
| 215 | variable-initializer | 변수의 초기값을 지정합니다: temporary = path + "." + Guid.NewGuid().ToString("N") + ".tmp" |
| 216 | try | 예외 처리 범위입니다: try |
| 218 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllText(temporary, text, new UTF8Encoding(false)) |
| 218 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new UTF8Encoding(false) |
| 219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(path) |
| 221 | if | 조건에 따라 분기합니다: if (System.IO.File.Exists(path)) |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Replace(temporary, path, path + ".bak") |
| 223 | else | 앞 조건이 거짓인 경로입니다: else |
| 224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Move(temporary, path) |
| 226 | finally | 종료 정리 구간입니다: finally |
| 228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(temporary) |
| 228 | if | 조건에 따라 분기합니다: if (System.IO.File.Exists(temporary)) |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Delete(temporary) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SaveMeasurement"]
 N0["L200 if"]
 M -->|포함| N0
 N1["L202 lock"]
 M -->|포함| N1
 N2["L208 if"]
 N1 -->|포함| N2
 N3["L210 else"]
 N2 -->|포함| N3
 N4["L216 try"]
 N1 -->|포함| N4
 N5["L221 if"]
 N4 -->|포함| N5
 N6["L223 else"]
 N5 -->|포함| N6
 N7["L226 finally"]
 N4 -->|포함| N7
 N8["L228 if"]
 N7 -->|포함| N8
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LoadMeasurementPoints` · L234–253

[Drilling.File/PowerTable/CPowerTableFile.cs:234–253](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.File/PowerTable/CPowerTableFile.cs#L234-L253)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.List<(double Angle, double Power)> Drilling.File.PowerTable.CPowerTableFile.LoadMeasurementPoints(string, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.List<(double Angle, double Power)> |
| 소속 타입 | source:Drilling.File/PowerTable/CPowerTableFile.cs:316:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/PowerTable/CPowerTableFile.cs:170–170](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.File/PowerTable/CPowerTableFile.cs#L170-L170) | LoadMeasurementPoints | False |
| [Drilling.File/PowerTable/CPowerTableFile.cs:206–206](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.File/PowerTable/CPowerTableFile.cs#L206-L206) | LoadMeasurementPoints | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 236 | CCsvParser.ValidateRequiredHeaders | resolved | void Drilling.File.Parser.CCsvParser.ValidateRequiredHeaders(string, string, System.Collections.Generic.IEnumerable<System.Collections.Generic.IEnumerable<string>>) · Drilling.File/Parser/CCsvParser.cs:280 |
| 237 | CCsvParser.Read | resolved | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>> Drilling.File.Parser.CCsvParser.Read(string) · Drilling.File/Parser/CCsvParser.cs:12 |
| 238 | new List<(double Angle, double Power)> | resolved | System.Collections.Generic.List<(double Angle, double Power)>.List() |
| 241 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 242 | ReadNumber | resolved | double Drilling.File.PowerTable.CPowerTableFile.ReadNumber(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, int) · Drilling.File/PowerTable/CPowerTableFile.cs:146 |
| 243 | ReadNumber | resolved | double Drilling.File.PowerTable.CPowerTableFile.ReadNumber(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, int) · Drilling.File/PowerTable/CPowerTableFile.cs:146 |
| 245 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 246 | points.Add | resolved | void System.Collections.Generic.List<(double Angle, double Power)>.Add((double Angle, double Power)) |
| 249 | points.Sort | resolved | void System.Collections.Generic.List<(double Angle, double Power)>.Sort(System.Comparison<(double Angle, double Power)>) |
| 249 | a.Angle.CompareTo | resolved | int double.CompareTo(double) |
| 250 | points.Select(p => p.Angle).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<double>.Count<double>() |
| 250 | points.Select(p => p.Angle).Distinct | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<double>.Distinct<double>() |
| 250 | points.Select | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<(double Angle, double Power)>.Select<(double Angle, double Power), double>(System.Func<(double Angle, double Power), double>) |
| 251 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.ValidateRequiredHeaders(path, "PowerTable", [["Attenuator_deg"], ["Power_W"]]) |
| 237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Read(path) |
| 237 | local-declaration | 지역 변수를 선언합니다: var rows = CCsvParser.Read(path); |
| 237 | variable-initializer | 변수의 초기값을 지정합니다: rows = CCsvParser.Read(path) |
| 238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<(double Angle, double Power)>() |
| 238 | local-declaration | 지역 변수를 선언합니다: var points = new List<(double Angle, double Power)>(); |
| 238 | variable-initializer | 변수의 초기값을 지정합니다: points = new List<(double Angle, double Power)>() |
| 239 | foreach | 컬렉션 요소를 순회합니다: foreach (var row in rows) |
| 241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadNumber(row, "Attenuator_deg", points.Count + 1) |
| 242 | local-declaration | 지역 변수를 선언합니다: var angle = ReadNumber(row, "Attenuator_deg", points.Count + 1); |
| 242 | variable-initializer | 변수의 초기값을 지정합니다: angle = ReadNumber(row, "Attenuator_deg", points.Count + 1) |
| 243 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadNumber(row, "Power_W", points.Count + 1) |
| 243 | local-declaration | 지역 변수를 선언합니다: var power = ReadNumber(row, "Power_W", points.Count + 1); |
| 243 | variable-initializer | 변수의 초기값을 지정합니다: power = ReadNumber(row, "Power_W", points.Count + 1) |
| 244 | if | 조건에 따라 분기합니다: if (angle is < 0 or > 360 &#124;&#124; power < 0) |
| 245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("PowerTable의 각도 또는 출력 범위가 올바르지 않습니다.") |
| 245 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("PowerTable의 각도 또는 출력 범위가 올바르지 않습니다."); |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Add((angle, power)) |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Sort((a, b) => a.Angle.CompareTo(b.Angle)) |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: a.Angle.CompareTo(b.Angle) |
| 250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(p => p.Angle).Distinct().Count() |
| 250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(p => p.Angle).Distinct() |
| 250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(p => p.Angle) |
| 250 | if | 조건에 따라 분기합니다: if (points.Select(p => p.Angle).Distinct().Count() != points.Count) |
| 251 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("PowerTable에 중복 ATT 각도가 있습니다.") |
| 251 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("PowerTable에 중복 ATT 각도가 있습니다."); |
| 252 | return | 호출자에게 값 또는 제어를 반환합니다: return points; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["LoadMeasurementPoints"]
 N0["L239 foreach"]
 M -->|포함| N0
 N1["L244 if"]
 N0 -->|포함| N1
 N2["L250 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.File/PowerTable/CPowerTableFile.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
