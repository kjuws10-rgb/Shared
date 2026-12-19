# Drilling.File/PowerTable/CPowerUnifiedLogFile.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | f5126ea4caf51660a4c20e40aceaacddb32e705d |
| 원본 SHA256 | 0379af4c6c01f8c5916090bdc48e4baf7d6fdc088f880ad06d9bdbf4438550ad |
| 파일 분류 | code |
| 원본 크기/행 | 19,773 bytes / 338 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs) |

## 파일의 역할과 읽는 순서

정의·설정·레시피·결과·스크립트의 파일 입출력과 데이터 형식을 담당합니다. 저장 필드를 통신 송신 필드로 단정하지 않습니다.

![파일 관계도](../../../diagrams/files/c177b0ac504cff663332.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CPowerUnifiedLogFile | ClassDeclaration | 10–338 | CPowerUnifiedLogFile |
| CompactLines | ClassDeclaration | 229–296 | CompactLines |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| Utf8 | FieldDeclaration | L12–12 | System.Text.UTF8Encoding Drilling.File.PowerTable.CPowerUnifiedLogFile.Utf8 |
| DefaultLockTimeout | FieldDeclaration | L13–13 | System.TimeSpan Drilling.File.PowerTable.CPowerUnifiedLogFile.DefaultLockTimeout |
| FormatHeader | FieldDeclaration | L14–14 | string Drilling.File.PowerTable.CPowerUnifiedLogFile.FormatHeader |
| MaxLineLength | FieldDeclaration | L15–15 | int Drilling.File.PowerTable.CPowerUnifiedLogFile.MaxLineLength |
| LegacyFormatHeader | FieldDeclaration | L16–16 | string Drilling.File.PowerTable.CPowerUnifiedLogFile.LegacyFormatHeader |
| GetRunTag | MethodDeclaration | L19–23 | string Drilling.File.PowerTable.CPowerUnifiedLogFile.GetRunTag(string) |
| GetPath | MethodDeclaration | L25–31 | string Drilling.File.PowerTable.CPowerUnifiedLogFile.GetPath(string) |
| Append | MethodDeclaration | L38–93 | string Drilling.File.PowerTable.CPowerUnifiedLogFile.Append(string, Drilling.Common.Interface.ST_POWER_MEASURE_REPORT, System.TimeSpan?) |
| BuildBatch | MethodDeclaration | L95–183 | string Drilling.File.PowerTable.CPowerUnifiedLogFile.BuildBatch(Drilling.Common.Interface.ST_POWER_MEASURE_REPORT) |
| SuppressedTrace | MethodDeclaration | L185–187 | bool Drilling.File.PowerTable.CPowerUnifiedLogFile.SuppressedTrace(string) |
| SuppressedLifecycle | MethodDeclaration | L189–190 | bool Drilling.File.PowerTable.CPowerUnifiedLogFile.SuppressedLifecycle(string) |
| DecisionText | MethodDeclaration | L192–217 | string Drilling.File.PowerTable.CPowerUnifiedLogFile.DecisionText(Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION, string) |
| N | MethodDeclaration | L219–221 | string Drilling.File.PowerTable.CPowerUnifiedLogFile.N(double?, string) |
| S | MethodDeclaration | L222–223 | string Drilling.File.PowerTable.CPowerUnifiedLogFile.S(double?, string) |
| A | MethodDeclaration | L224–225 | string Drilling.File.PowerTable.CPowerUnifiedLogFile.A(double?) |
| SA | MethodDeclaration | L226–227 | string Drilling.File.PowerTable.CPowerUnifiedLogFile.SA(double?) |
| _text | FieldDeclaration | L231–231 | System.Text.StringBuilder Drilling.File.PowerTable.CPowerUnifiedLogFile.CompactLines._text |
| _actor | FieldDeclaration | L232–232 | string Drilling.File.PowerTable.CPowerUnifiedLogFile.CompactLines._actor |
| _tag | FieldDeclaration | L233–233 | string Drilling.File.PowerTable.CPowerUnifiedLogFile.CompactLines._tag |
| .ctor | ConstructorDeclaration | L234–239 | Drilling.File.PowerTable.CPowerUnifiedLogFile.CompactLines.CompactLines(Drilling.Common.Interface.ST_POWER_MEASURE_REPORT) |
| Add | MethodDeclaration | L241–263 | void Drilling.File.PowerTable.CPowerUnifiedLogFile.CompactLines.Add(System.DateTimeOffset, int?, string, string) |
| Split | MethodDeclaration | L265–278 | System.Collections.Generic.List<string> Drilling.File.PowerTable.CPowerUnifiedLogFile.CompactLines.Split(string, System.Func<int, int>) |
| EscapeText | MethodDeclaration | L281–294 | string Drilling.File.PowerTable.CPowerUnifiedLogFile.CompactLines.EscapeText(string) |
| ToString | MethodDeclaration | L295–295 | string Drilling.File.PowerTable.CPowerUnifiedLogFile.CompactLines.ToString() |
| OpenForAppend | MethodDeclaration | L298–310 | System.IO.FileStream Drilling.File.PowerTable.CPowerUnifiedLogFile.OpenForAppend(string, System.TimeSpan, System.Diagnostics.Stopwatch) |
| ValidateExistingFile | MethodDeclaration | L312–331 | void Drilling.File.PowerTable.CPowerUnifiedLogFile.ValidateExistingFile(System.IO.FileStream, string) |
| Remaining | MethodDeclaration | L333–334 | System.TimeSpan Drilling.File.PowerTable.CPowerUnifiedLogFile.Remaining(System.TimeSpan, System.Diagnostics.Stopwatch) |
| LockTimeout | MethodDeclaration | L336–337 | System.TimeoutException Drilling.File.PowerTable.CPowerUnifiedLogFile.LockTimeout(string, System.Exception?) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `Utf8` · L12–12

[Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:12–12](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L12-L12)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Text.UTF8Encoding Drilling.File.PowerTable.CPowerUnifiedLogFile.Utf8 |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | System.Text.UTF8Encoding |
| 소속 타입 | source:Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:299:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 12 | new | resolved | System.Text.UTF8Encoding.UTF8Encoding(bool, bool) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(false, true) |
| 12 | variable-initializer | 변수의 초기값을 지정합니다: Utf8 = new(false, true) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `DefaultLockTimeout` · L13–13

[Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L13-L13)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.TimeSpan Drilling.File.PowerTable.CPowerUnifiedLogFile.DefaultLockTimeout |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | System.TimeSpan |
| 소속 타입 | source:Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:299:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 13 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(5) |
| 13 | variable-initializer | 변수의 초기값을 지정합니다: DefaultLockTimeout = TimeSpan.FromSeconds(5) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `FormatHeader` · L14–14

[Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L14-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.PowerTable.CPowerUnifiedLogFile.FormatHeader |
| 접근/수식자 | Public / public, const |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:299:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 14 | variable-initializer | 변수의 초기값을 지정합니다: FormatHeader = "# A3 Power Correction Log &#124; CompactLog/1" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `MaxLineLength` · L15–15

[Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.File.PowerTable.CPowerUnifiedLogFile.MaxLineLength |
| 접근/수식자 | Public / public, const |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:299:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: MaxLineLength = 160 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `LegacyFormatHeader` · L16–16

[Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.PowerTable.CPowerUnifiedLogFile.LegacyFormatHeader |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:299:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: LegacyFormatHeader = "# A3 Power Correction Log &#124; TextLog/1" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetRunTag` · L19–23

[Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:19–23](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L19-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.PowerTable.CPowerUnifiedLogFile.GetRunTag(string) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:299:ClassDeclaration |

원본 XML 주석:

````xml
/// <summary>A short display tag of the entire ID, not a guarantee of collision-free identity.</summary>
````

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| runId | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:236–236](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L236-L236) | GetRunTag | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 21 | ArgumentException.ThrowIfNullOrWhiteSpace | resolved | void System.ArgumentException.ThrowIfNullOrWhiteSpace(string?, string?) |
| 22 | Convert.ToHexString(SHA256.HashData(Utf8.GetBytes(runId)))[..16].ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 22 | Convert.ToHexString | resolved | string System.Convert.ToHexString(byte[]) |
| 22 | SHA256.HashData | resolved | byte[] System.Security.Cryptography.SHA256.HashData(byte[]) |
| 22 | Utf8.GetBytes | resolved · 동적 구현 선택 가능 | byte[] System.Text.Encoding.GetBytes(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ArgumentException.ThrowIfNullOrWhiteSpace(runId) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(SHA256.HashData(Utf8.GetBytes(runId)))[..16].ToLowerInvariant() |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(SHA256.HashData(Utf8.GetBytes(runId))) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SHA256.HashData(Utf8.GetBytes(runId)) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Utf8.GetBytes(runId) |
| 22 | return | 호출자에게 값 또는 제어를 반환합니다: return Convert.ToHexString(SHA256.HashData(Utf8.GetBytes(runId)))[..16].ToLowerInvariant(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetPath` · L25–31

[Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:25–31](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L25-L31)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.PowerTable.CPowerUnifiedLogFile.GetPath(string) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:299:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| configRoot | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:48–48](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L48-L48) | GetPath | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 27 | ArgumentException.ThrowIfNullOrWhiteSpace | resolved | void System.ArgumentException.ThrowIfNullOrWhiteSpace(string?, string?) |
| 28 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |
| 28 | Path.TrimEndingDirectorySeparator | resolved | string System.IO.Path.TrimEndingDirectorySeparator(string) |
| 28 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 29 | new ArgumentException | resolved | System.ArgumentException.ArgumentException(string?, string?) |
| 29 | nameof | unresolved | None |
| 30 | Path.Combine | resolved | string System.IO.Path.Combine(string, string, string, string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ArgumentException.ThrowIfNullOrWhiteSpace(configRoot) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(Path.TrimEndingDirectorySeparator(Path.GetFullPath(configRoot))) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.TrimEndingDirectorySeparator(Path.GetFullPath(configRoot)) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(configRoot) |
| 28 | local-declaration | 지역 변수를 선언합니다: var directory = Path.GetDirectoryName(Path.TrimEndingDirectorySeparator(Path.GetFullPath(configRoot))) ?? throw new ArgumentException("Config 상위 폴더를 확인할 수 없습니다.", nameof(configRoot)); |
| 28 | variable-initializer | 변수의 초기값을 지정합니다: directory = Path.GetDirectoryName(Path.TrimEndingDirectorySeparator(Path.GetFullPath(configRoot))) ?? throw new ArgumentException("Config 상위 폴더를 확인할 수 없습니다.", nameof(configRoot)) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentException("Config 상위 폴더를 확인할 수 없습니다.", nameof(configRoot)) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(configRoot) |
| 29 | throw | 예외를 발생/전달합니다: throw new ArgumentException("Config 상위 폴더를 확인할 수 없습니다.", nameof(configRoot)) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory, "Log", "PowerMeasure", "PowerCorrection.log") |
| 30 | return | 호출자에게 값 또는 제어를 반환합니다: return Path.Combine(directory, "Log", "PowerMeasure", "PowerCorrection.log"); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Append` · L38–93

[Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:38–93](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L38-L93)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.PowerTable.CPowerUnifiedLogFile.Append(string, Drilling.Common.Interface.ST_POWER_MEASURE_REPORT, System.TimeSpan?) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:299:ClassDeclaration |

원본 XML 주석:

````xml
/// <summary>
    /// Appends one preformatted batch while holding both an inter-process mutex and the file's write handle.
    /// A caught write/flush failure truncates to the preceding length when the filesystem permits it.
    /// This is not crash/power-loss atomicity; an interrupted or externally edited file is never repaired silently.
    /// </summary>
````

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| configRoot | string | None | False /  |
| report | Drilling.Common.Interface.ST_POWER_MEASURE_REPORT | None | False /  |
| lockTimeout | System.TimeSpan? | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/PowerTable/CPowerTableFile.cs:40–40](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerTableFile.cs#L40-L40) | CPowerUnifiedLogFile.Append | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs#L92-L92) | Drilling.File.PowerTable.CPowerUnifiedLogFile.Append | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 40 | ArgumentNullException.ThrowIfNull | resolved | void System.ArgumentNullException.ThrowIfNull(object?, string?) |
| 41 | ArgumentNullException.ThrowIfNull | resolved | void System.ArgumentNullException.ThrowIfNull(object?, string?) |
| 42 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 43 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 46 | new ArgumentOutOfRangeException | resolved | System.ArgumentOutOfRangeException.ArgumentOutOfRangeException(string?, string?) |
| 46 | nameof | unresolved | None |
| 48 | GetPath | resolved | string Drilling.File.PowerTable.CPowerUnifiedLogFile.GetPath(string) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:25 |
| 49 | BuildBatch | resolved | string Drilling.File.PowerTable.CPowerUnifiedLogFile.BuildBatch(Drilling.Common.Interface.ST_POWER_MEASURE_REPORT) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:95 |
| 51 | Utf8.GetBytes | resolved · 동적 구현 선택 가능 | byte[] System.Text.Encoding.GetBytes(string) |
| 52 | Stopwatch.StartNew | resolved | System.Diagnostics.Stopwatch System.Diagnostics.Stopwatch.StartNew() |
| 53 | OperatingSystem.IsWindows | resolved | bool System.OperatingSystem.IsWindows() |
| 53 | path.ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 54 | Convert.ToHexString | resolved | string System.Convert.ToHexString(byte[]) |
| 54 | SHA256.HashData | resolved | byte[] System.Security.Cryptography.SHA256.HashData(byte[]) |
| 54 | Utf8.GetBytes | resolved · 동적 구현 선택 가능 | byte[] System.Text.Encoding.GetBytes(string) |
| 55 | OperatingSystem.IsWindows | resolved | bool System.OperatingSystem.IsWindows() |
| 56 | new Mutex | resolved | System.Threading.Mutex.Mutex(bool, string?) |
| 60 | mutex.WaitOne | resolved · 동적 구현 선택 가능 | bool System.Threading.WaitHandle.WaitOne(System.TimeSpan) |
| 60 | Remaining | resolved | System.TimeSpan Drilling.File.PowerTable.CPowerUnifiedLogFile.Remaining(System.TimeSpan, System.Diagnostics.Stopwatch) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:333 |
| 62 | LockTimeout | resolved | System.TimeoutException Drilling.File.PowerTable.CPowerUnifiedLogFile.LockTimeout(string, System.Exception?) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:336 |
| 63 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 63 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |
| 64 | OpenForAppend | resolved | System.IO.FileStream Drilling.File.PowerTable.CPowerUnifiedLogFile.OpenForAppend(string, System.TimeSpan, System.Diagnostics.Stopwatch) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:298 |
| 66 | ValidateExistingFile | resolved | void Drilling.File.PowerTable.CPowerUnifiedLogFile.ValidateExistingFile(System.IO.FileStream, string) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:312 |
| 70 | stream.Write | resolved · 동적 구현 선택 가능 | void System.IO.FileStream.Write(System.ReadOnlySpan<byte>) |
| 70 | Utf8.GetBytes | resolved · 동적 구현 선택 가능 | byte[] System.Text.Encoding.GetBytes(string) |
| 71 | stream.Write | resolved · 동적 구현 선택 가능 | void System.IO.FileStream.Write(System.ReadOnlySpan<byte>) |
| 72 | stream.Flush | resolved · 동적 구현 선택 가능 | void System.IO.FileStream.Flush(bool) |
| 78 | stream.SetLength | resolved · 동적 구현 선택 가능 | void System.IO.FileStream.SetLength(long) |
| 79 | stream.Flush | resolved · 동적 구현 선택 가능 | void System.IO.FileStream.Flush(bool) |
| 83 | new IOException | resolved | System.IO.IOException.IOException(string?, System.Exception?) |
| 84 | new AggregateException | resolved | System.AggregateException.AggregateException(params System.Exception[]) |
| 88 | new IOException | resolved | System.IO.IOException.IOException(string?, System.Exception?) |
| 91 | mutex.ReleaseMutex | resolved | void System.Threading.Mutex.ReleaseMutex() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ArgumentNullException.ThrowIfNull(report) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ArgumentNullException.ThrowIfNull(report.Snapshot) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(report.Snapshot.RunId) |
| 42 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(report.Snapshot.RunId)) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("파워 보정 로그에는 비어 있지 않은 RunId가 필요합니다.") |
| 43 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("파워 보정 로그에는 비어 있지 않은 RunId가 필요합니다."); |
| 44 | local-declaration | 지역 변수를 선언합니다: var timeout = lockTimeout ?? DefaultLockTimeout; |
| 44 | variable-initializer | 변수의 초기값을 지정합니다: timeout = lockTimeout ?? DefaultLockTimeout |
| 45 | if | 조건에 따라 분기합니다: if (timeout <= TimeSpan.Zero &#124;&#124; timeout.TotalMilliseconds > int.MaxValue) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentOutOfRangeException(nameof(lockTimeout), "로그 잠금 대기는 유한한 양수여야 합니다.") |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(lockTimeout) |
| 46 | throw | 예외를 발생/전달합니다: throw new ArgumentOutOfRangeException(nameof(lockTimeout), "로그 잠금 대기는 유한한 양수여야 합니다."); |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetPath(configRoot) |
| 48 | local-declaration | 지역 변수를 선언합니다: var path = GetPath(configRoot); |
| 48 | variable-initializer | 변수의 초기값을 지정합니다: path = GetPath(configRoot) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildBatch(report) |
| 49 | local-declaration | 지역 변수를 선언합니다: var batch = BuildBatch(report); |
| 49 | variable-initializer | 변수의 초기값을 지정합니다: batch = BuildBatch(report) |
| 50 | if | 조건에 따라 분기합니다: if (batch.Length == 0) |
| 50 | return | 호출자에게 값 또는 제어를 반환합니다: return path; |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Utf8.GetBytes(batch) |
| 51 | local-declaration | 지역 변수를 선언합니다: var payload = Utf8.GetBytes(batch); |
| 51 | variable-initializer | 변수의 초기값을 지정합니다: payload = Utf8.GetBytes(batch) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.StartNew() |
| 52 | local-declaration | 지역 변수를 선언합니다: var clock = Stopwatch.StartNew(); |
| 52 | variable-initializer | 변수의 초기값을 지정합니다: clock = Stopwatch.StartNew() |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OperatingSystem.IsWindows() |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: path.ToUpperInvariant() |
| 53 | conditional-expression | 조건에 따라 결과식을 선택합니다: OperatingSystem.IsWindows() ? path.ToUpperInvariant() : path |
| 53 | local-declaration | 지역 변수를 선언합니다: var identity = OperatingSystem.IsWindows() ? path.ToUpperInvariant() : path; |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: identity = OperatingSystem.IsWindows() ? path.ToUpperInvariant() : path |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(SHA256.HashData(Utf8.GetBytes(identity))) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SHA256.HashData(Utf8.GetBytes(identity)) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Utf8.GetBytes(identity) |
| 54 | local-declaration | 지역 변수를 선언합니다: var hash = Convert.ToHexString(SHA256.HashData(Utf8.GetBytes(identity))); |
| 54 | variable-initializer | 변수의 초기값을 지정합니다: hash = Convert.ToHexString(SHA256.HashData(Utf8.GetBytes(identity))) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OperatingSystem.IsWindows() |
| 55 | conditional-expression | 조건에 따라 결과식을 선택합니다: OperatingSystem.IsWindows() ? @"Global\" : "" |
| 55 | local-declaration | 지역 변수를 선언합니다: var mutexName = (OperatingSystem.IsWindows() ? @"Global\" : "") + "A3PowerCorrection_" + hash; |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: mutexName = (OperatingSystem.IsWindows() ? @"Global\" : "") + "A3PowerCorrection_" + hash |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Mutex(false, mutexName) |
| 56 | using-declaration | 정리할 자원을 선언합니다: using var mutex = new Mutex(false, mutexName); |
| 56 | variable-initializer | 변수의 초기값을 지정합니다: mutex = new Mutex(false, mutexName) |
| 57 | local-declaration | 지역 변수를 선언합니다: var owned = false; |
| 57 | variable-initializer | 변수의 초기값을 지정합니다: owned = false |
| 58 | try | 예외 처리 범위입니다: try |
| 60 | assignment | 값을 대상에 대입합니다: owned = mutex.WaitOne(Remaining(timeout, clock)) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: mutex.WaitOne(Remaining(timeout, clock)) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Remaining(timeout, clock) |
| 60 | try | 예외 처리 범위입니다: try |
| 61 | assignment | 값을 대상에 대입합니다: owned = true |
| 61 | catch | 지정 예외를 처리합니다: catch (AbandonedMutexException) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LockTimeout(path) |
| 62 | if | 조건에 따라 분기합니다: if (!owned) |
| 62 | throw | 예외를 발생/전달합니다: throw LockTimeout(path); |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(Path.GetDirectoryName(path)!) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(path) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenForAppend(path, timeout, clock) |
| 64 | using-declaration | 정리할 자원을 선언합니다: using var stream = OpenForAppend(path, timeout, clock); |
| 64 | variable-initializer | 변수의 초기값을 지정합니다: stream = OpenForAppend(path, timeout, clock) |
| 65 | local-declaration | 지역 변수를 선언합니다: var originalLength = stream.Length; |
| 65 | variable-initializer | 변수의 초기값을 지정합니다: originalLength = stream.Length |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateExistingFile(stream, path) |
| 66 | if | 조건에 따라 분기합니다: if (originalLength > 0) |
| 67 | assignment | 값을 대상에 대입합니다: stream.Position = originalLength |
| 68 | try | 예외 처리 범위입니다: try |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stream.Write(Utf8.GetBytes(FormatHeader + "\r\n")) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Utf8.GetBytes(FormatHeader + "\r\n") |
| 70 | if | 조건에 따라 분기합니다: if (originalLength == 0) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stream.Write(payload) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stream.Flush(flushToDisk: true) |
| 74 | catch | 지정 예외를 처리합니다: catch (Exception appendError) |
| 76 | try | 예외 처리 범위입니다: try |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stream.SetLength(originalLength) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stream.Flush(flushToDisk: true) |
| 81 | catch | 지정 예외를 처리합니다: catch (Exception rollbackError) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException($"파워 보정 로그 추가와 기존 길이 복원이 모두 실패했습니다. 자동 재시도 전에 파일을 확인해 주세요: {path}", new AggregateException(appendError, rollbackError)) |
| 83 | local-declaration | 지역 변수를 선언합니다: var error = new IOException($"파워 보정 로그 추가와 기존 길이 복원이 모두 실패했습니다. 자동 재시도 전에 파일을 확인해 주세요: {path}", new AggregateException(appendError, rollbackError)); |
| 83 | variable-initializer | 변수의 초기값을 지정합니다: error = new IOException($"파워 보정 로그 추가와 기존 길이 복원이 모두 실패했습니다. 자동 재시도 전에 파일을 확인해 주세요: {path}", new AggregateException(appendError, rollbackError)) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new AggregateException(appendError, rollbackError) |
| 85 | assignment | 값을 대상에 대입합니다: error.Data["PowerLogRollbackFailed"] = true |
| 86 | throw | 예외를 발생/전달합니다: throw error; |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException($"파워 보정 로그 추가에 실패하여 기존 길이로 복원했습니다: {path}", appendError) |
| 88 | throw | 예외를 발생/전달합니다: throw new IOException($"파워 보정 로그 추가에 실패하여 기존 길이로 복원했습니다: {path}", appendError); |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: mutex.ReleaseMutex() |
| 91 | finally | 종료 정리 구간입니다: finally |
| 91 | if | 조건에 따라 분기합니다: if (owned) |
| 92 | return | 호출자에게 값 또는 제어를 반환합니다: return path; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Append"]
 N0["L42 if"]
 M -->|포함| N0
 N1["L45 if"]
 M -->|포함| N1
 N2["L50 if"]
 M -->|포함| N2
 N3["L58 try"]
 M -->|포함| N3
 N4["L60 try"]
 N3 -->|포함| N4
 N5["L61 catch"]
 N4 -->|포함| N5
 N6["L62 if"]
 N3 -->|포함| N6
 N7["L66 if"]
 N3 -->|포함| N7
 N8["L68 try"]
 N3 -->|포함| N8
 N9["L70 if"]
 N8 -->|포함| N9
 N10["L74 catch"]
 N8 -->|포함| N10
 N11["L76 try"]
 N10 -->|포함| N11
 N12["L81 catch"]
 N11 -->|포함| N12
 N13["L91 finally"]
 N3 -->|포함| N13
 N14["L91 if"]
 N3 -->|포함| N14
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildBatch` · L95–183

[Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:95–183](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L95-L183)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.PowerTable.CPowerUnifiedLogFile.BuildBatch(Drilling.Common.Interface.ST_POWER_MEASURE_REPORT) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:299:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| report | Drilling.Common.Interface.ST_POWER_MEASURE_REPORT | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:49–49](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L49-L49) | BuildBatch | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 97 | new CompactLines | resolved | Drilling.File.PowerTable.CPowerUnifiedLogFile.CompactLines.CompactLines(Drilling.Common.Interface.ST_POWER_MEASURE_REPORT) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:234 |
| 99 | report.Lifecycle.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_LIFECYCLE>.Any<Drilling.Common.Interface.ST_POWER_MEASURE_LIFECYCLE>(System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_LIFECYCLE, bool>) |
| 101 | lines.Add | resolved | void Drilling.File.PowerTable.CPowerUnifiedLogFile.CompactLines.Add(System.DateTimeOffset, int?, string, string) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:241 |
| 101 | report.StartedAt.ToLocalTime().ToString | resolved | string System.DateTimeOffset.ToString(string?, System.IFormatProvider?) |
| 101 | report.StartedAt.ToLocalTime | resolved | System.DateTimeOffset System.DateTimeOffset.ToLocalTime() |
| 103 | lines.Add | resolved | void Drilling.File.PowerTable.CPowerUnifiedLogFile.CompactLines.Add(System.DateTimeOffset, int?, string, string) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:241 |
| 104 | lines.Add | resolved | void Drilling.File.PowerTable.CPowerUnifiedLogFile.CompactLines.Add(System.DateTimeOffset, int?, string, string) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:241 |
| 105 | lines.Add | resolved | void Drilling.File.PowerTable.CPowerUnifiedLogFile.CompactLines.Add(System.DateTimeOffset, int?, string, string) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:241 |
| 107 | new HashSet<(int Head, string Event, string Detail)> | resolved | System.Collections.Generic.HashSet<(int Head, string Event, string Detail)>.HashSet() |
| 108 | new HashSet<(int Head, string Detail)> | resolved | System.Collections.Generic.HashSet<(int Head, string Detail)>.HashSet() |
| 113 | report.Simulation.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<int, bool>.TryGetValue(int, out bool) |
| 114 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 115 | head.Trace.FirstOrDefault | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_TRACE? System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_TRACE>.FirstOrDefault<Drilling.Common.Interface.ST_POWER_MEASURE_TRACE>(System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_TRACE, bool>) |
| 118 | head.Trace.FirstOrDefault | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_TRACE? System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_TRACE>.FirstOrDefault<Drilling.Common.Interface.ST_POWER_MEASURE_TRACE>(System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_TRACE, bool>) |
| 122 | lines.Add | resolved | void Drilling.File.PowerTable.CPowerUnifiedLogFile.CompactLines.Add(System.DateTimeOffset, int?, string, string) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:241 |
| 123 | N | resolved | string Drilling.File.PowerTable.CPowerUnifiedLogFile.N(double?, string) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:219 |
| 123 | N | resolved | string Drilling.File.PowerTable.CPowerUnifiedLogFile.N(double?, string) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:219 |
| 124 | A | resolved | string Drilling.File.PowerTable.CPowerUnifiedLogFile.A(double?) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:224 |
| 126 | report.Snapshot.Heads.SelectMany(head => head.Trace.Select(trace => (head, trace))) .OrderBy | resolved | System.Linq.IOrderedEnumerable<(Drilling.Common.Interface.ST_POWER_MEASURE_HEAD head, Drilling.Common.Interface.ST_POWER_MEASURE_TRACE trace)> System.Collections.Generic.IEnumerable<(Drilling.Common.Interface.ST_POWER_MEASURE_HEAD head, Drilling.Common.Interface.ST_POWER_MEASURE_TRACE trace)>.OrderBy<(Drilling.Common.Interface.ST_POWER_MEASURE_HEAD head, Drilling.Common.Interface.ST_POWER_MEASURE_TRACE trace), long>(System.Func<(Drilling.Common.Interface.ST_POWER_MEASURE_HEAD head, Drilling.Common.Interface.ST_POWER_MEASURE_TRACE trace), long>) |
| 126 | report.Snapshot.Heads.SelectMany | resolved | System.Collections.Generic.IEnumerable<(Drilling.Common.Interface.ST_POWER_MEASURE_HEAD head, Drilling.Common.Interface.ST_POWER_MEASURE_TRACE trace)> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_HEAD>.SelectMany<Drilling.Common.Interface.ST_POWER_MEASURE_HEAD, (Drilling.Common.Interface.ST_POWER_MEASURE_HEAD head, Drilling.Common.Interface.ST_POWER_MEASURE_TRACE trace)>(System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_HEAD, System.Collections.Generic.IEnumerable<(Drilling.Common.Interface.ST_POWER_MEASURE_HEAD head, Drilling.Common.Interface.ST_POWER_MEASURE_TRACE trace)>>) |
| 126 | head.Trace.Select | resolved | System.Collections.Generic.IEnumerable<(Drilling.Common.Interface.ST_POWER_MEASURE_HEAD head, Drilling.Common.Interface.ST_POWER_MEASURE_TRACE trace)> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_TRACE>.Select<Drilling.Common.Interface.ST_POWER_MEASURE_TRACE, (Drilling.Common.Interface.ST_POWER_MEASURE_HEAD head, Drilling.Common.Interface.ST_POWER_MEASURE_TRACE trace)>(System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_TRACE, (Drilling.Common.Interface.ST_POWER_MEASURE_HEAD head, Drilling.Common.Interface.ST_POWER_MEASURE_TRACE trace)>) |
| 131 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 136 | A | resolved | string Drilling.File.PowerTable.CPowerUnifiedLogFile.A(double?) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:224 |
| 136 | A | resolved | string Drilling.File.PowerTable.CPowerUnifiedLogFile.A(double?) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:224 |
| 138 | A | resolved | string Drilling.File.PowerTable.CPowerUnifiedLogFile.A(double?) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:224 |
| 138 | A | resolved | string Drilling.File.PowerTable.CPowerUnifiedLogFile.A(double?) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:224 |
| 138 | A | resolved | string Drilling.File.PowerTable.CPowerUnifiedLogFile.A(double?) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:224 |
| 139 | lines.Add | resolved | void Drilling.File.PowerTable.CPowerUnifiedLogFile.CompactLines.Add(System.DateTimeOffset, int?, string, string) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:241 |
| 140 | N | resolved | string Drilling.File.PowerTable.CPowerUnifiedLogFile.N(double?, string) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:219 |
| 140 | N | resolved | string Drilling.File.PowerTable.CPowerUnifiedLogFile.N(double?, string) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:219 |
| 140 | S | resolved | string Drilling.File.PowerTable.CPowerUnifiedLogFile.S(double?, string) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:222 |
| 143 | lines.Add | resolved | void Drilling.File.PowerTable.CPowerUnifiedLogFile.CompactLines.Add(System.DateTimeOffset, int?, string, string) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:241 |
| 143 | DecisionText | resolved | string Drilling.File.PowerTable.CPowerUnifiedLogFile.DecisionText(Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION, string) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:192 |
| 147 | causes.Add | resolved | bool System.Collections.Generic.HashSet<(int Head, string Event, string Detail)>.Add((int Head, string Event, string Detail)) |
| 148 | lines.Add | resolved | void Drilling.File.PowerTable.CPowerUnifiedLogFile.CompactLines.Add(System.DateTimeOffset, int?, string, string) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:241 |
| 149 | explained.Add | resolved | bool System.Collections.Generic.HashSet<(int Head, string Detail)>.Add((int Head, string Detail)) |
| 151 | SuppressedTrace | resolved | bool Drilling.File.PowerTable.CPowerUnifiedLogFile.SuppressedTrace(string) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:185 |
| 152 | lines.Add | resolved | void Drilling.File.PowerTable.CPowerUnifiedLogFile.CompactLines.Add(System.DateTimeOffset, int?, string, string) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:241 |
| 156 | head.Samples.LastOrDefault | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE? System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE>.LastOrDefault<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE>() |
| 159 | A | resolved | string Drilling.File.PowerTable.CPowerUnifiedLogFile.A(double?) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:224 |
| 159 | A | resolved | string Drilling.File.PowerTable.CPowerUnifiedLogFile.A(double?) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:224 |
| 160 | A | resolved | string Drilling.File.PowerTable.CPowerUnifiedLogFile.A(double?) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:224 |
| 161 | A | resolved | string Drilling.File.PowerTable.CPowerUnifiedLogFile.A(double?) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:224 |
| 161 | A | resolved | string Drilling.File.PowerTable.CPowerUnifiedLogFile.A(double?) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:224 |
| 163 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 164 | N | resolved | string Drilling.File.PowerTable.CPowerUnifiedLogFile.N(double?, string) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:219 |
| 164 | S | resolved | string Drilling.File.PowerTable.CPowerUnifiedLogFile.S(double?, string) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:222 |
| 165 | lines.Add | resolved | void Drilling.File.PowerTable.CPowerUnifiedLogFile.CompactLines.Add(System.DateTimeOffset, int?, string, string) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:241 |
| 166 | explained.Contains | resolved | bool System.Collections.Generic.HashSet<(int Head, string Detail)>.Contains((int Head, string Detail)) |
| 167 | lines.Add | resolved | void Drilling.File.PowerTable.CPowerUnifiedLogFile.CompactLines.Add(System.DateTimeOffset, int?, string, string) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:241 |
| 170 | report.Lifecycle.OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_LIFECYCLE> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_LIFECYCLE>.OrderBy<Drilling.Common.Interface.ST_POWER_MEASURE_LIFECYCLE, long>(System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_LIFECYCLE, long>) |
| 172 | SuppressedLifecycle | resolved | bool Drilling.File.PowerTable.CPowerUnifiedLogFile.SuppressedLifecycle(string) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:189 |
| 179 | lines.Add | resolved | void Drilling.File.PowerTable.CPowerUnifiedLogFile.CompactLines.Add(System.DateTimeOffset, int?, string, string) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:241 |
| 179 | item.Event.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 180 | item.Event.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 182 | lines.ToString | resolved · 동적 구현 선택 가능 | string Drilling.File.PowerTable.CPowerUnifiedLogFile.CompactLines.ToString() · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:295 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CompactLines(report) |
| 97 | local-declaration | 지역 변수를 선언합니다: var lines = new CompactLines(report); |
| 97 | variable-initializer | 변수의 초기값을 지정합니다: lines = new CompactLines(report) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: report.Lifecycle.Any(item => item.Sequence == 1) |
| 99 | if | 조건에 따라 분기합니다: if (report.IncludeHeadResults &#124;&#124; report.Lifecycle.Any(item => item.Sequence == 1)) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: report.StartedAt.ToLocalTime().ToString("yyyy-MM-dd zzz", CultureInfo.InvariantCulture) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: report.StartedAt.ToLocalTime() |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add(report.StartedAt, null, "기준", report.StartedAt.ToLocalTime().ToString("yyyy-MM-dd zzz", CultureInfo.InvariantCulture) + $" v{CPowerMeasureEvidence.SchemaVersion} 반올림:G7·각도4자리") |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add(report.StartedAt, null, "ID", report.Snapshot.RunId) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add(report.StartedAt, null, "모델", report.RecipeId.Length == 0 ? "(미지정)" : report.RecipeId) |
| 104 | conditional-expression | 조건에 따라 결과식을 선택합니다: report.RecipeId.Length == 0 ? "(미지정)" : report.RecipeId |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add(report.StartedAt, null, "경로", report.Source + " / " + report.Trigger) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<(int Head, string Event, string Detail)>() |
| 107 | local-declaration | 지역 변수를 선언합니다: var causes = new HashSet<(int Head, string Event, string Detail)>(); |
| 107 | variable-initializer | 변수의 초기값을 지정합니다: causes = new HashSet<(int Head, string Event, string Detail)>() |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<(int Head, string Detail)>() |
| 108 | local-declaration | 지역 변수를 선언합니다: var explained = new HashSet<(int Head, string Detail)>(); |
| 108 | variable-initializer | 변수의 초기값을 지정합니다: explained = new HashSet<(int Head, string Detail)>() |
| 109 | if | 조건에 따라 분기합니다: if (report.IncludeHeadResults) |
| 111 | foreach | 컬렉션 요소를 순회합니다: foreach (var head in report.Snapshot.Heads) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: report.Simulation.TryGetValue(head.Target.HeadNo, out var simulation) |
| 113 | if | 조건에 따라 분기합니다: if (!report.Simulation.TryGetValue(head.Target.HeadNo, out var simulation)) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"HEAD {head.Target.HeadNo:00}의 Simulation 구분이 없습니다.") |
| 114 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"HEAD {head.Target.HeadNo:00}의 Simulation 구분이 없습니다."); |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: head.Trace.FirstOrDefault(item => item.Event == "START") |
| 115 | local-declaration | 지역 변수를 선언합니다: var start = head.Trace.FirstOrDefault(item => item.Event == "START"); |
| 115 | variable-initializer | 변수의 초기값을 지정합니다: start = head.Trace.FirstOrDefault(item => item.Event == "START") |
| 116 | local-declaration | 지역 변수를 선언합니다: var monitor = report.Source == "MONITOR_POWER_TUNE"; |
| 116 | variable-initializer | 변수의 초기값을 지정합니다: monitor = report.Source == "MONITOR_POWER_TUNE" |
| 117 | conditional-expression | 조건에 따라 결과식을 선택합니다: monitor ? head.Trace.FirstOrDefault(item => item.Event == "INITIAL_POSITION")?.RequestedAngle : start?.Start?.Angle ?? start?.ActualAngle |
| 117 | local-declaration | 지역 변수를 선언합니다: var initial = head.InitialAngle ?? (monitor ? head.Trace.FirstOrDefault(item => item.Event == "INITIAL_POSITION")?.RequestedAngle : start?.Start?.Angle ?? start?.ActualAngle); |
| 117 | variable-initializer | 변수의 초기값을 지정합니다: initial = head.InitialAngle ?? (monitor ? head.Trace.FirstOrDefault(item => item.Event == "INITIAL_POSITION")?.RequestedAngle : start?.Start?.Angle ?? start?.ActualAngle) |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: head.Trace.FirstOrDefault(item => item.Event == "INITIAL_POSITION") |
| 120 | conditional-expression | 조건에 따라 결과식을 선택합니다: monitor &#124;&#124; start?.Start?.Angle.HasValue == true ? "시작요청" : "시작확인" |
| 120 | local-declaration | 지역 변수를 선언합니다: var basis = monitor &#124;&#124; start?.Start?.Angle.HasValue == true ? "시작요청" : "시작확인"; |
| 120 | variable-initializer | 변수의 초기값을 지정합니다: basis = monitor &#124;&#124; start?.Start?.Angle.HasValue == true ? "시작요청" : "시작확인" |
| 121 | local-declaration | 지역 변수를 선언합니다: var options = head.Target.Options; |
| 121 | variable-initializer | 변수의 초기값을 지정합니다: options = head.Target.Options |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add(start?.AtUtc ?? report.StartedAt, head.Target.HeadNo, "시작", $"센서{head.Target.PowerMeterNo} SIM={(simulation ? "Y" : "N")} 목표{N(head.Target.TargetPower)}W 허용±{N(options.Tolerance)}W " + $"{basis}{A(initial)} {op… |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: N(head.Target.TargetPower) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: N(options.Tolerance) |
| 123 | conditional-expression | 조건에 따라 결과식을 선택합니다: simulation ? "Y" : "N" |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: A(initial) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: report.Snapshot.Heads.SelectMany(head => head.Trace.Select(trace => (head, trace))) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: head.Trace.Select(trace => (head, trace)) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: report.Snapshot.Heads.SelectMany(head => head.Trace.Select(trace => (head, trace))) .OrderBy(item => item.trace.Sequence) |
| 126 | foreach | 컬렉션 요소를 순회합니다: foreach (var item in report.Snapshot.Heads.SelectMany(head => head.Trace.Select(trace => (head, trace))) .OrderBy(item => item.trace.Sequence)) |
| 129 | local-declaration | 지역 변수를 선언합니다: var trace = item.trace; |
| 129 | variable-initializer | 변수의 초기값을 지정합니다: trace = item.trace |
| 130 | if | 조건에 따라 분기합니다: if (trace.RunId != report.Snapshot.RunId &#124;&#124; trace.HeadNo != item.head.Target.HeadNo) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("파워 보정 Trace의 RunId/Head가 결과 Snapshot과 다릅니다.") |
| 131 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("파워 보정 Trace의 RunId/Head가 결과 Snapshot과 다릅니다."); |
| 132 | if | 조건에 따라 분기합니다: if (trace.Event == "MEASURED" && trace.Measurement is { } sample) |
| 134 | local-declaration | 지역 변수를 선언합니다: var requested = trace.RequestedAngle ?? sample.RequestedAngle; |
| 134 | variable-initializer | 변수의 초기값을 지정합니다: requested = trace.RequestedAngle ?? sample.RequestedAngle |
| 135 | conditional-expression | 조건에 따라 결과식을 선택합니다: trace.ReferenceAngleBasis == "REQUESTED_SETPOINT" ? $"요청{A(requested)} 관측{A(trace.ActualAngle)}" : requested.HasValue && requested != trace.ActualAngle ? $"요청{A(requested)} 확인{A(trace.ActualAngle)}" : "확인" + A(trace.ActualAngle) |
| 135 | local-declaration | 지역 변수를 선언합니다: var position = trace.ReferenceAngleBasis == "REQUESTED_SETPOINT" ? $"요청{A(requested)} 관측{A(trace.ActualAngle)}" : requested.HasValue && requested != trace.ActualAngle ? $"요청{A(requested)} 확인{A(trace.ActualAngle)}" : "확인" + A(trace |
| 135 | variable-initializer | 변수의 초기값을 지정합니다: position = trace.ReferenceAngleBasis == "REQUESTED_SETPOINT" ? $"요청{A(requested)} 관측{A(trace.ActualAngle)}" : requested.HasValue && requested != trace.ActualAngle ? $"요청{A(requested)} 확인{A(trace.ActualAngle)}" : "확인" + A(trace.Act |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: A(requested) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: A(trace.ActualAngle) |
| 137 | conditional-expression | 조건에 따라 결과식을 선택합니다: requested.HasValue && requested != trace.ActualAngle ? $"요청{A(requested)} 확인{A(trace.ActualAngle)}" : "확인" + A(trace.ActualAngle) |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: A(requested) |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: A(trace.ActualAngle) |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: A(trace.ActualAngle) |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add(trace.AtUtc, trace.HeadNo, "측정", $"{sample.Attempt}회 목표{N(trace.TargetPower)}W 평균{N(sample.Power)}W Δ{S(sample.Error)}W {sample.Result} {position}") |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: N(trace.TargetPower) |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: N(sample.Power) |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: S(sample.Error) |
| 142 | else | 앞 조건이 거짓인 경로입니다: else |
| 142 | if | 조건에 따라 분기합니다: if (trace.Event == "CORRECTION_DECISION" && trace.Decision is { } decision) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add(trace.AtUtc, trace.HeadNo, "계산", DecisionText(decision, trace.ReferenceAngleBasis)) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DecisionText(decision, trace.ReferenceAngleBasis) |
| 144 | else | 앞 조건이 거짓인 경로입니다: else |
| 144 | if | 조건에 따라 분기합니다: if (trace.Event is "HEAD_ERROR" or "HEAD_STOPPED" or "HEAD_NG") |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: causes.Add((trace.HeadNo, trace.Event, trace.Detail)) |
| 147 | if | 조건에 따라 분기합니다: if (causes.Add((trace.HeadNo, trace.Event, trace.Detail))) |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add(trace.AtUtc, trace.HeadNo, "오류", trace.Event + ": " + trace.Detail) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: explained.Add((trace.HeadNo, trace.Detail)) |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SuppressedTrace(trace.Event) |
| 151 | else | 앞 조건이 거짓인 경로입니다: else |
| 151 | if | 조건에 따라 분기합니다: if (!SuppressedTrace(trace.Event)) |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add(trace.AtUtc, trace.HeadNo, "상태", trace.Event + ": " + trace.Detail) |
| 154 | foreach | 컬렉션 요소를 순회합니다: foreach (var head in report.Snapshot.Heads) |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: head.Samples.LastOrDefault() |
| 156 | local-declaration | 지역 변수를 선언합니다: var last = head.Samples.LastOrDefault(); |
| 156 | variable-initializer | 변수의 초기값을 지정합니다: last = head.Samples.LastOrDefault() |
| 157 | local-declaration | 지역 변수를 선언합니다: var table = head.TableState switch { "NOT_APPLICABLE" => "N/A", "" => "미기록", _ => head.TableState }; |
| 157 | switch-expression | 값별 결과식을 선택합니다: head.TableState switch { "NOT_APPLICABLE" => "N/A", "" => "미기록", _ => head.TableState } |
| 157 | variable-initializer | 변수의 초기값을 지정합니다: table = head.TableState switch { "NOT_APPLICABLE" => "N/A", "" => "미기록", _ => head.TableState } |
| 158 | conditional-expression | 조건에 따라 결과식을 선택합니다: report.Source == "MONITOR_POWER_TUNE" ? $"요청{A(last?.RequestedAngle)} 관측{A(head.Angle)}" : last is null ? "최근확인" + A(head.Angle) : "측정확인" + A(last.Angle) + (head.Angle != last.Angle ? " 최근확인" + A(head.Angle) : "") |
| 158 | local-declaration | 지역 변수를 선언합니다: var position = report.Source == "MONITOR_POWER_TUNE" ? $"요청{A(last?.RequestedAngle)} 관측{A(head.Angle)}" : last is null ? "최근확인" + A(head.Angle) : "측정확인" + A(last.Angle) + (head.Angle != last.Angle ? " 최근확인" + A(head.Angle) : ""); |
| 158 | variable-initializer | 변수의 초기값을 지정합니다: position = report.Source == "MONITOR_POWER_TUNE" ? $"요청{A(last?.RequestedAngle)} 관측{A(head.Angle)}" : last is null ? "최근확인" + A(head.Angle) : "측정확인" + A(last.Angle) + (head.Angle != last.Angle ? " 최근확인" + A(head.Angle) : "") |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: A(last?.RequestedAngle) |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: A(head.Angle) |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: A(head.Angle) |
| 160 | conditional-expression | 조건에 따라 결과식을 선택합니다: last is null ? "최근확인" + A(head.Angle) : "측정확인" + A(last.Angle) + (head.Angle != last.Angle ? " 최근확인" + A(head.Angle) : "") |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: A(last.Angle) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: A(head.Angle) |
| 161 | conditional-expression | 조건에 따라 결과식을 선택합니다: head.Angle != last.Angle ? " 최근확인" + A(head.Angle) : "" |
| 162 | conditional-expression | 조건에 따라 결과식을 선택합니다: last is null ? $"측정없음 상태={head.State} 목표판정불가 {position} Table={table}" : !double.IsFinite(last.Power) ? $"실측무효 상태={head.State} 목표판정불가 {position} Table={table}" : $"{head.State} 평균{N(last.Power)}W Δ{S(last.Error)}W {position} Table |
| 162 | local-declaration | 지역 변수를 선언합니다: var result = last is null ? $"측정없음 상태={head.State} 목표판정불가 {position} Table={table}" : !double.IsFinite(last.Power) ? $"실측무효 상태={head.State} 목표판정불가 {position} Table={table}" : $"{head.State} 평균{N(last.Power)}W Δ{S(last.Error)}W {po |
| 162 | variable-initializer | 변수의 초기값을 지정합니다: result = last is null ? $"측정없음 상태={head.State} 목표판정불가 {position} Table={table}" : !double.IsFinite(last.Power) ? $"실측무효 상태={head.State} 목표판정불가 {position} Table={table}" : $"{head.State} 평균{N(last.Power)}W Δ{S(last.Error)}W {positi |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(last.Power) |
| 163 | conditional-expression | 조건에 따라 결과식을 선택합니다: !double.IsFinite(last.Power) ? $"실측무효 상태={head.State} 목표판정불가 {position} Table={table}" : $"{head.State} 평균{N(last.Power)}W Δ{S(last.Error)}W {position} Table={table}" |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: N(last.Power) |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: S(last.Error) |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add(report.FinishedAt, head.Target.HeadNo, "결과", result) |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: explained.Contains((head.Target.HeadNo, head.Message)) |
| 166 | if | 조건에 따라 분기합니다: if (head.State != "OK" && head.Message.Length > 0 && !explained.Contains((head.Target.HeadNo, head.Message))) |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add(report.FinishedAt, head.Target.HeadNo, "오류", head.State + ": " + head.Message) |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: report.Lifecycle.OrderBy(item => item.Sequence) |
| 170 | foreach | 컬렉션 요소를 순회합니다: foreach (var item in report.Lifecycle.OrderBy(item => item.Sequence)) |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SuppressedLifecycle(item.Event) |
| 172 | continue | 다음 반복으로 진행합니다: continue; |
| 172 | if | 조건에 따라 분기합니다: if (SuppressedLifecycle(item.Event)) |
| 173 | local-declaration | 지역 변수를 선언합니다: var message = item.Event switch { "SAVED" => "Recipe SAVED", "RELEASED" => "RELEASED 정리 완료", _ => item.Event + ": " + item.Detail }; |
| 173 | switch-expression | 값별 결과식을 선택합니다: item.Event switch { "SAVED" => "Recipe SAVED", "RELEASED" => "RELEASED 정리 완료", _ => item.Event + ": " + item.Detail } |
| 173 | variable-initializer | 변수의 초기값을 지정합니다: message = item.Event switch { "SAVED" => "Recipe SAVED", "RELEASED" => "RELEASED 정리 완료", _ => item.Event + ": " + item.Detail } |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Event.Contains("FAILED", StringComparison.Ordinal) |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add(item.AtUtc, null, item.Event.Contains("FAILED", StringComparison.Ordinal) &#124;&#124; item.Event.Contains("STOPPED", StringComparison.Ordinal) &#124;&#124; item.Event == "FAILED" ? "오류" : "상태", message) |
| 179 | conditional-expression | 조건에 따라 결과식을 선택합니다: item.Event.Contains("FAILED", StringComparison.Ordinal) &#124;&#124; item.Event.Contains("STOPPED", StringComparison.Ordinal) &#124;&#124; item.Event == "FAILED" ? "오류" : "상태" |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Event.Contains("STOPPED", StringComparison.Ordinal) |
| 182 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.ToString() |
| 182 | return | 호출자에게 값 또는 제어를 반환합니다: return lines.ToString(); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildBatch"]
 N0["L99 if"]
 M -->|포함| N0
 N1["L109 if"]
 M -->|포함| N1
 N2["L111 foreach"]
 N1 -->|포함| N2
 N3["L113 if"]
 N2 -->|포함| N3
 N4["L126 foreach"]
 N1 -->|포함| N4
 N5["L130 if"]
 N4 -->|포함| N5
 N6["L132 if"]
 N4 -->|포함| N6
 N7["L142 else"]
 N6 -->|포함| N7
 N8["L142 if"]
 N6 -->|포함| N8
 N9["L144 else"]
 N7 -->|포함| N9
 N10["L144 if"]
 N7 -->|포함| N10
 N11["L147 if"]
 N9 -->|포함| N11
 N12["L151 else"]
 N9 -->|포함| N12
 N13["L151 if"]
 N9 -->|포함| N13
 N14["L154 foreach"]
 N1 -->|포함| N14
 N15["L157 switch-expression"]
 N14 -->|포함| N15
 N16["L166 if"]
 N14 -->|포함| N16
 N17["L170 foreach"]
 M -->|포함| N17
 N18["L172 if"]
 N17 -->|포함| N18
 N19["L173 switch-expression"]
 N17 -->|포함| N19
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SuppressedTrace` · L185–187

[Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:185–187](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L185-L187)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.File.PowerTable.CPowerUnifiedLogFile.SuppressedTrace(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:299:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| name | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:151–151](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L151-L151) | SuppressedTrace | False |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SuppressedLifecycle` · L189–190

[Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:189–190](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L189-L190)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.File.PowerTable.CPowerUnifiedLogFile.SuppressedLifecycle(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:299:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| name | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:172–172](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L172-L172) | SuppressedLifecycle | False |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DecisionText` · L192–217

[Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:192–217](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L192-L217)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.PowerTable.CPowerUnifiedLogFile.DecisionText(Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:299:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| decision | Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION | None | False /  |
| basis | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:143–143](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L143-L143) | DecisionText | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 204 | SA | resolved | string Drilling.File.PowerTable.CPowerUnifiedLogFile.SA(double?) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:226 |
| 213 | decision.Method.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 214 | A | resolved | string Drilling.File.PowerTable.CPowerUnifiedLogFile.A(double?) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:224 |
| 215 | S | resolved | string Drilling.File.PowerTable.CPowerUnifiedLogFile.S(double?, string) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:222 |
| 215 | A | resolved | string Drilling.File.PowerTable.CPowerUnifiedLogFile.A(double?) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:224 |
| 215 | A | resolved | string Drilling.File.PowerTable.CPowerUnifiedLogFile.A(double?) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:224 |
| 216 | SA | resolved | string Drilling.File.PowerTable.CPowerUnifiedLogFile.SA(double?) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:226 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 194 | conditional-expression | 조건에 따라 결과식을 선택합니다: basis == "REQUESTED_SETPOINT" ? "현재요청" : "현재확인" |
| 194 | local-declaration | 지역 변수를 선언합니다: var current = basis == "REQUESTED_SETPOINT" ? "현재요청" : "현재확인"; |
| 194 | variable-initializer | 변수의 초기값을 지정합니다: current = basis == "REQUESTED_SETPOINT" ? "현재요청" : "현재확인" |
| 195 | local-declaration | 지역 변수를 선언합니다: var method = decision.Method switch { "MONITOR_GUARDED_BRACKET" => "모니터보간", "MONITOR_BOUNDARY_BISECTION" => "모니터반분", "NO_NEW_ANGLE" => "최선각유지", _ => decision.Method }; |
| 195 | switch-expression | 값별 결과식을 선택합니다: decision.Method switch { "MONITOR_GUARDED_BRACKET" => "모니터보간", "MONITOR_BOUNDARY_BISECTION" => "모니터반분", "NO_NEW_ANGLE" => "최선각유지", _ => decision.Method } |
| 195 | variable-initializer | 변수의 초기값을 지정합니다: method = decision.Method switch { "MONITOR_GUARDED_BRACKET" => "모니터보간", "MONITOR_BOUNDARY_BISECTION" => "모니터반분", "NO_NEW_ANGLE" => "최선각유지", _ => decision.Method } |
| 202 | local-declaration | 지역 변수를 선언합니다: var note = decision.Method switch { "PROBE" => " 기울기미사용 탐색" + SA(decision.ProbeStep), "NO_NEW_ANGLE" => " 새후보없음·기울기미사용", "MONITOR_BOUNDARY_BISECTION" => decision.SlopeRole == "REQUESTED_ANGLE_DIRECTION" ? " 기울기=방향용·경계반분" : " 기울기미사 |
| 202 | switch-expression | 값별 결과식을 선택합니다: decision.Method switch { "PROBE" => " 기울기미사용 탐색" + SA(decision.ProbeStep), "NO_NEW_ANGLE" => " 새후보없음·기울기미사용", "MONITOR_BOUNDARY_BISECTION" => decision.SlopeRole == "REQUESTED_ANGLE_DIRECTION" ? " 기울기=방향용·경계반분" : " 기울기미사용·경계반분", "M |
| 202 | variable-initializer | 변수의 초기값을 지정합니다: note = decision.Method switch { "PROBE" => " 기울기미사용 탐색" + SA(decision.ProbeStep), "NO_NEW_ANGLE" => " 새후보없음·기울기미사용", "MONITOR_BOUNDARY_BISECTION" => decision.SlopeRole == "REQUESTED_ANGLE_DIRECTION" ? " 기울기=방향용·경계반분" : " 기울기미사용·경계 |
| 204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SA(decision.ProbeStep) |
| 206 | conditional-expression | 조건에 따라 결과식을 선택합니다: decision.SlopeRole == "REQUESTED_ANGLE_DIRECTION" ? " 기울기=방향용·경계반분" : " 기울기미사용·경계반분" |
| 212 | if | 조건에 따라 분기합니다: if (decision.WasClamped) |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: decision.Method.StartsWith("MONITOR_", StringComparison.Ordinal) |
| 213 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: note += decision.Method.StartsWith("MONITOR_", StringComparison.Ordinal) ? " 후처리(raw" + A(decision.RawNextAngle) + ")" : " 범위제한" |
| 213 | conditional-expression | 조건에 따라 결과식을 선택합니다: decision.Method.StartsWith("MONITOR_", StringComparison.Ordinal) ? " 후처리(raw" + A(decision.RawNextAngle) + ")" : " 범위제한" |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: A(decision.RawNextAngle) |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: S(decision.SlopeWPerDegree, "미산출") |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: A(decision.CurrentAngle) |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: A(decision.NextAngle) |
| 215 | return | 호출자에게 값 또는 제어를 반환합니다: return $"{method} W/deg={S(decision.SlopeWPerDegree, "미산출")} {current}{A(decision.CurrentAngle)}→요청{A(decision.NextAngle)} " + $"Δ{SA(decision.RequestedDeltaAngle)}{note}"; |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SA(decision.RequestedDeltaAngle) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DecisionText"]
 N0["L195 switch-expression"]
 M -->|포함| N0
 N1["L202 switch-expression"]
 M -->|포함| N1
 N2["L212 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `N` · L219–221

[Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:219–221](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L219-L221)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.PowerTable.CPowerUnifiedLogFile.N(double?, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:299:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double? | None | False /  |
| missing | string | None | True / "\uBBF8\uD655\uC778" |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:123–123](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L123-L123) | N | False |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:123–123](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L123-L123) | N | False |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:140–140](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L140-L140) | N | False |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:140–140](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L140-L140) | N | False |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:164–164](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L164-L164) | N | False |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:223–223](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L223-L223) | N | False |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:223–223](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L223-L223) | N | False |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:224–224](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L224-L224) | N | False |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:226–226](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L226-L226) | N | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 220 | double.IsNaN | resolved | bool double.IsNaN(double) |
| 220 | double.IsPositiveInfinity | resolved | bool double.IsPositiveInfinity(double) |
| 221 | double.IsNegativeInfinity | resolved | bool double.IsNegativeInfinity(double) |
| 221 | value.Value.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 219 | conditional-expression | 조건에 따라 결과식을 선택합니다: value is null ? missing : double.IsNaN(value.Value) ? "NaN" : double.IsPositiveInfinity(value.Value) ? "+∞" : double.IsNegativeInfinity(value.Value) ? "-∞" : value.Value.ToString("G7", CultureInfo.InvariantCulture) |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsNaN(value.Value) |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsPositiveInfinity(value.Value) |
| 220 | conditional-expression | 조건에 따라 결과식을 선택합니다: double.IsNaN(value.Value) ? "NaN" : double.IsPositiveInfinity(value.Value) ? "+∞" : double.IsNegativeInfinity(value.Value) ? "-∞" : value.Value.ToString("G7", CultureInfo.InvariantCulture) |
| 220 | conditional-expression | 조건에 따라 결과식을 선택합니다: double.IsPositiveInfinity(value.Value) ? "+∞" : double.IsNegativeInfinity(value.Value) ? "-∞" : value.Value.ToString("G7", CultureInfo.InvariantCulture) |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsNegativeInfinity(value.Value) |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Value.ToString("G7", CultureInfo.InvariantCulture) |
| 221 | conditional-expression | 조건에 따라 결과식을 선택합니다: double.IsNegativeInfinity(value.Value) ? "-∞" : value.Value.ToString("G7", CultureInfo.InvariantCulture) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `S` · L222–223

[Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:222–223](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L222-L223)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.PowerTable.CPowerUnifiedLogFile.S(double?, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:299:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double? | None | False /  |
| missing | string | None | True / "\uBBF8\uD655\uC778" |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:140–140](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L140-L140) | S | False |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:164–164](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L164-L164) | S | False |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:215–215](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L215-L215) | S | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 222 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 223 | N | resolved | string Drilling.File.PowerTable.CPowerUnifiedLogFile.N(double?, string) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:219 |
| 223 | N | resolved | string Drilling.File.PowerTable.CPowerUnifiedLogFile.N(double?, string) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:219 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(value.Value) |
| 222 | conditional-expression | 조건에 따라 결과식을 선택합니다: value is > 0 && double.IsFinite(value.Value) ? "+" + N(value, missing) : N(value, missing) |
| 223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: N(value, missing) |
| 223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: N(value, missing) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `A` · L224–225

[Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:224–225](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L224-L225)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.PowerTable.CPowerUnifiedLogFile.A(double?) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:299:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:124–124](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L124-L124) | A | False |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:136–136](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L136-L136) | A | False |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:136–136](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L136-L136) | A | False |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:138–138](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L138-L138) | A | False |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:138–138](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L138-L138) | A | False |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:138–138](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L138-L138) | A | False |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:159–159](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L159-L159) | A | False |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:159–159](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L159-L159) | A | False |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:160–160](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L160-L160) | A | False |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:161–161](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L161-L161) | A | False |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:161–161](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L161-L161) | A | False |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:214–214](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L214-L214) | A | False |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:215–215](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L215-L215) | A | False |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:215–215](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L215-L215) | A | False |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:227–227](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L227-L227) | A | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 224 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 224 | N | resolved | string Drilling.File.PowerTable.CPowerUnifiedLogFile.N(double?, string) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:219 |
| 225 | value.Value.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(value.Value) |
| 224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: N(value) |
| 224 | conditional-expression | 조건에 따라 결과식을 선택합니다: value is null ? "미확인" : !double.IsFinite(value.Value) ? N(value) : value.Value.ToString("0.####", CultureInfo.InvariantCulture) + "°" |
| 224 | conditional-expression | 조건에 따라 결과식을 선택합니다: !double.IsFinite(value.Value) ? N(value) : value.Value.ToString("0.####", CultureInfo.InvariantCulture) + "°" |
| 225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Value.ToString("0.####", CultureInfo.InvariantCulture) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SA` · L226–227

[Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:226–227](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L226-L227)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.PowerTable.CPowerUnifiedLogFile.SA(double?) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:299:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:204–204](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L204-L204) | SA | False |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:216–216](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L216-L216) | SA | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 226 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 226 | N | resolved | string Drilling.File.PowerTable.CPowerUnifiedLogFile.N(double?, string) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:219 |
| 227 | A | resolved | string Drilling.File.PowerTable.CPowerUnifiedLogFile.A(double?) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:224 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(value.Value) |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: N(value) |
| 226 | conditional-expression | 조건에 따라 결과식을 선택합니다: value is null ? "미산출" : !double.IsFinite(value.Value) ? N(value) : (value > 0 ? "+" : "") + A(value) |
| 226 | conditional-expression | 조건에 따라 결과식을 선택합니다: !double.IsFinite(value.Value) ? N(value) : (value > 0 ? "+" : "") + A(value) |
| 227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: A(value) |
| 227 | conditional-expression | 조건에 따라 결과식을 선택합니다: value > 0 ? "+" : "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_text` · L231–231

[Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:231–231](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L231-L231)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Text.StringBuilder Drilling.File.PowerTable.CPowerUnifiedLogFile.CompactLines._text |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Text.StringBuilder |
| 소속 타입 | source:Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:13393:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 231 | new | resolved | System.Text.StringBuilder.StringBuilder() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 231 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 231 | variable-initializer | 변수의 초기값을 지정합니다: _text = new() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_actor` · L232–232

[Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:232–232](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L232-L232)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.PowerTable.CPowerUnifiedLogFile.CompactLines._actor |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:13393:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_tag` · L233–233

[Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:233–233](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L233-L233)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.PowerTable.CPowerUnifiedLogFile.CompactLines._tag |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:13393:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L234–239

[Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:234–239](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L234-L239)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.File.PowerTable.CPowerUnifiedLogFile.CompactLines.CompactLines(Drilling.Common.Interface.ST_POWER_MEASURE_REPORT) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:13393:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| report | Drilling.Common.Interface.ST_POWER_MEASURE_REPORT | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:97–97](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L97-L97) | new CompactLines | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 236 | GetRunTag | resolved | string Drilling.File.PowerTable.CPowerUnifiedLogFile.GetRunTag(string) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:19 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 236 | assignment | 값을 대상에 대입합니다: _tag = GetRunTag(report.Snapshot.RunId) |
| 236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetRunTag(report.Snapshot.RunId) |
| 237 | conditional-expression | 조건에 따라 결과식을 선택합니다: report.ExecutionMode.Length == 0 ? report.Origin : report.ExecutionMode |
| 237 | local-declaration | 지역 변수를 선언합니다: var mode = report.ExecutionMode.Length == 0 ? report.Origin : report.ExecutionMode; |
| 237 | variable-initializer | 변수의 초기값을 지정합니다: mode = report.ExecutionMode.Length == 0 ? report.Origin : report.ExecutionMode |
| 238 | assignment | 값을 대상에 대입합니다: _actor = report.Source == "MONITOR_POWER_TUNE" ? "모니터" : mode is "AUTO" or "AUTO TPM" ? "자동" : mode == "MANUAL" ? "수동" : "실행" |
| 238 | conditional-expression | 조건에 따라 결과식을 선택합니다: report.Source == "MONITOR_POWER_TUNE" ? "모니터" : mode is "AUTO" or "AUTO TPM" ? "자동" : mode == "MANUAL" ? "수동" : "실행" |
| 238 | conditional-expression | 조건에 따라 결과식을 선택합니다: mode is "AUTO" or "AUTO TPM" ? "자동" : mode == "MANUAL" ? "수동" : "실행" |
| 238 | conditional-expression | 조건에 따라 결과식을 선택합니다: mode == "MANUAL" ? "수동" : "실행" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Add` · L241–263

[Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:241–263](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L241-L263)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.PowerTable.CPowerUnifiedLogFile.CompactLines.Add(System.DateTimeOffset, int?, string, string) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:13393:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| time | System.DateTimeOffset | None | False /  |
| head | int? | None | False /  |
| label | string | None | False /  |
| message | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:101–102](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L101-L102) | lines.Add | False |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:103–103](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L103-L103) | lines.Add | False |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:104–104](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L104-L104) | lines.Add | False |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:105–105](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L105-L105) | lines.Add | False |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:122–124](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L122-L124) | lines.Add | False |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:139–140](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L139-L140) | lines.Add | False |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:143–143](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L143-L143) | lines.Add | False |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:148–148](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L148-L148) | lines.Add | False |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:152–152](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L152-L152) | lines.Add | False |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:165–165](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L165-L165) | lines.Add | False |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:167–167](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L167-L167) | lines.Add | False |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:179–180](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L179-L180) | lines.Add | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 243 | head.Value.ToString | resolved | string int.ToString(string?, System.IFormatProvider?) |
| 244 | time.ToLocalTime().ToString | resolved | string System.DateTimeOffset.ToString(string?, System.IFormatProvider?) |
| 244 | time.ToLocalTime | resolved | System.DateTimeOffset System.DateTimeOffset.ToLocalTime() |
| 246 | EscapeText | resolved | string Drilling.File.PowerTable.CPowerUnifiedLogFile.CompactLines.EscapeText(string) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:281 |
| 250 | _text.Append(lead).Append(body).Append | resolved | System.Text.StringBuilder System.Text.StringBuilder.Append(string?) |
| 250 | _text.Append(lead).Append | resolved | System.Text.StringBuilder System.Text.StringBuilder.Append(string?) |
| 250 | _text.Append | resolved | System.Text.StringBuilder System.Text.StringBuilder.Append(string?) |
| 257 | Split | resolved | System.Collections.Generic.List<string> Drilling.File.PowerTable.CPowerUnifiedLogFile.CompactLines.Split(string, System.Func<int, int>) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:265 |
| 262 | _text.Append(prefix).Append($" [{label} {index + 1}/{chunks.Count}] ").Append(chunks[index]).Append | resolved | System.Text.StringBuilder System.Text.StringBuilder.Append(string?) |
| 262 | _text.Append(prefix).Append($" [{label} {index + 1}/{chunks.Count}] ").Append | resolved | System.Text.StringBuilder System.Text.StringBuilder.Append(string?) |
| 262 | _text.Append(prefix).Append | resolved | System.Text.StringBuilder System.Text.StringBuilder.Append(ref System.Text.StringBuilder.AppendInterpolatedStringHandler) |
| 262 | _text.Append | resolved | System.Text.StringBuilder System.Text.StringBuilder.Append(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 243 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: head.Value.ToString("00", CultureInfo.InvariantCulture) |
| 243 | conditional-expression | 조건에 따라 결과식을 선택합니다: head is null ? "RUN" : "H" + head.Value.ToString("00", CultureInfo.InvariantCulture) |
| 243 | local-declaration | 지역 변수를 선언합니다: var position = head is null ? "RUN" : "H" + head.Value.ToString("00", CultureInfo.InvariantCulture); |
| 243 | variable-initializer | 변수의 초기값을 지정합니다: position = head is null ? "RUN" : "H" + head.Value.ToString("00", CultureInfo.InvariantCulture) |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: time.ToLocalTime().ToString("MM-dd HH:mm:ss.fff", CultureInfo.InvariantCulture) |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: time.ToLocalTime() |
| 244 | local-declaration | 지역 변수를 선언합니다: var prefix = time.ToLocalTime().ToString("MM-dd HH:mm:ss.fff", CultureInfo.InvariantCulture) + $" [{_actor}][#{_tag}][{position}]"; |
| 244 | variable-initializer | 변수의 초기값을 지정합니다: prefix = time.ToLocalTime().ToString("MM-dd HH:mm:ss.fff", CultureInfo.InvariantCulture) + $" [{_actor}][#{_tag}][{position}]" |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EscapeText(message) |
| 246 | local-declaration | 지역 변수를 선언합니다: var body = EscapeText(message); |
| 246 | variable-initializer | 변수의 초기값을 지정합니다: body = EscapeText(message) |
| 247 | local-declaration | 지역 변수를 선언합니다: var lead = prefix + " [" + label + "] "; |
| 247 | variable-initializer | 변수의 초기값을 지정합니다: lead = prefix + " [" + label + "] " |
| 248 | if | 조건에 따라 분기합니다: if (lead.Length + body.Length <= MaxLineLength) |
| 250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _text.Append(lead).Append(body).Append("\r\n") |
| 250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _text.Append(lead).Append(body) |
| 250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _text.Append(lead) |
| 251 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 253 | local-declaration | 지역 변수를 선언합니다: var count = 2; |
| 253 | variable-initializer | 변수의 초기값을 지정합니다: count = 2 |
| 254 | local-declaration | 지역 변수를 선언합니다: List<string> chunks; |
| 255 | while | 조건을 먼저 확인하며 반복합니다: while (true) |
| 257 | assignment | 값을 대상에 대입합니다: chunks = Split(body, index => MaxLineLength - (prefix + $" [{label} {index}/{count}] ").Length) |
| 257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Split(body, index => MaxLineLength - (prefix + $" [{label} {index}/{count}] ").Length) |
| 258 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 258 | if | 조건에 따라 분기합니다: if (chunks.Count == count) |
| 259 | assignment | 값을 대상에 대입합니다: count = chunks.Count |
| 261 | variable-initializer | 변수의 초기값을 지정합니다: index = 0 |
| 261 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 0; index < chunks.Count; index++) |
| 262 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _text.Append(prefix).Append($" [{label} {index + 1}/{chunks.Count}] ").Append(chunks[index]).Append("\r\n") |
| 262 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _text.Append(prefix).Append($" [{label} {index + 1}/{chunks.Count}] ").Append(chunks[index]) |
| 262 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _text.Append(prefix).Append($" [{label} {index + 1}/{chunks.Count}] ") |
| 262 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _text.Append(prefix) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Add"]
 N0["L248 if"]
 M -->|포함| N0
 N1["L255 while"]
 M -->|포함| N1
 N2["L258 if"]
 N1 -->|포함| N2
 N3["L261 for"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Split` · L265–278

[Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:265–278](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L265-L278)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.List<string> Drilling.File.PowerTable.CPowerUnifiedLogFile.CompactLines.Split(string, System.Func<int, int>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.List<string> |
| 소속 타입 | source:Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:13393:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| body | string | None | False /  |
| capacity | System.Func<int, int> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:257–257](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L257-L257) | Split | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 267 | new List<string> | resolved | System.Collections.Generic.List<string>.List() |
| 270 | capacity | resolved · 동적 구현 선택 가능 | int System.Func<int, int>.Invoke(int) |
| 271 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 272 | Math.Min | resolved | int System.Math.Min(int, int) |
| 273 | char.IsHighSurrogate | resolved | bool char.IsHighSurrogate(char) |
| 273 | char.IsLowSurrogate | resolved | bool char.IsLowSurrogate(char) |
| 274 | result.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 274 | body.Substring | resolved | string string.Substring(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 267 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<string>() |
| 267 | local-declaration | 지역 변수를 선언합니다: var result = new List<string>(); |
| 267 | variable-initializer | 변수의 초기값을 지정합니다: result = new List<string>() |
| 268 | variable-initializer | 변수의 초기값을 지정합니다: offset = 0 |
| 268 | for | 초기화·조건·증감이 있는 반복입니다: for (var offset = 0; offset < body.Length; ) |
| 270 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: capacity(result.Count + 1) |
| 270 | local-declaration | 지역 변수를 선언합니다: var limit = capacity(result.Count + 1); |
| 270 | variable-initializer | 변수의 초기값을 지정합니다: limit = capacity(result.Count + 1) |
| 271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("컴팩트 로그의 고정 머리말이 너무 깁니다.") |
| 271 | if | 조건에 따라 분기합니다: if (limit < 2) |
| 271 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("컴팩트 로그의 고정 머리말이 너무 깁니다."); |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(limit, body.Length - offset) |
| 272 | local-declaration | 지역 변수를 선언합니다: var count = Math.Min(limit, body.Length - offset); |
| 272 | variable-initializer | 변수의 초기값을 지정합니다: count = Math.Min(limit, body.Length - offset) |
| 273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: char.IsHighSurrogate(body[offset + count - 1]) |
| 273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: char.IsLowSurrogate(body[offset + count]) |
| 273 | if | 조건에 따라 분기합니다: if (offset + count < body.Length && char.IsHighSurrogate(body[offset + count - 1]) && char.IsLowSurrogate(body[offset + count])) |
| 274 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: result.Add(body.Substring(offset, count)) |
| 274 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: body.Substring(offset, count) |
| 275 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: offset += count |
| 277 | return | 호출자에게 값 또는 제어를 반환합니다: return result; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Split"]
 N0["L268 for"]
 M -->|포함| N0
 N1["L271 if"]
 N0 -->|포함| N1
 N2["L273 if"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EscapeText` · L281–294

[Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:281–294](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L281-L294)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.PowerTable.CPowerUnifiedLogFile.CompactLines.EscapeText(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:13393:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:246–246](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L246-L246) | EscapeText | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 283 | Utf8.GetByteCount | resolved · 동적 구현 선택 가능 | int System.Text.UTF8Encoding.GetByteCount(string) |
| 284 | new StringBuilder | resolved | System.Text.StringBuilder.StringBuilder(int) |
| 286 | text.Append | resolved | System.Text.StringBuilder System.Text.StringBuilder.Append(string?) |
| 290 | char.IsControl | resolved | bool char.IsControl(char) |
| 290 | ((int)character).ToString | resolved | string int.ToString(string?, System.IFormatProvider?) |
| 291 | character.ToString | resolved · 동적 구현 선택 가능 | string char.ToString() |
| 293 | text.ToString | resolved · 동적 구현 선택 가능 | string System.Text.StringBuilder.ToString() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 283 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Utf8.GetByteCount(value) |
| 284 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StringBuilder(value.Length) |
| 284 | local-declaration | 지역 변수를 선언합니다: var text = new StringBuilder(value.Length); |
| 284 | variable-initializer | 변수의 초기값을 지정합니다: text = new StringBuilder(value.Length) |
| 285 | foreach | 컬렉션 요소를 순회합니다: foreach (var character in value) |
| 286 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.Append(character switch { '\\' => "\\\\", '\r' => "\\r", '\n' => "\\n", '\t' => "\\t", '\u2028' => "\\u2028", '\u2029' => "\\u2029", _ when char.IsControl(character) => "\\u" + ((int)character).ToString("x4", Cultur… |
| 286 | switch-expression | 값별 결과식을 선택합니다: character switch { '\\' => "\\\\", '\r' => "\\r", '\n' => "\\n", '\t' => "\\t", '\u2028' => "\\u2028", '\u2029' => "\\u2029", _ when char.IsControl(character) => "\\u" + ((int)character).ToString("x4", CultureInfo.InvariantCulture |
| 290 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: char.IsControl(character) |
| 290 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((int)character).ToString("x4", CultureInfo.InvariantCulture) |
| 291 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: character.ToString() |
| 293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.ToString() |
| 293 | return | 호출자에게 값 또는 제어를 반환합니다: return text.ToString(); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["EscapeText"]
 N0["L285 foreach"]
 M -->|포함| N0
 N1["L286 switch-expression"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ToString` · L295–295

[Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:295–295](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L295-L295)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.PowerTable.CPowerUnifiedLogFile.CompactLines.ToString() |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:13393:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:182–182](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L182-L182) | lines.ToString | True |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 295 | _text.ToString | resolved · 동적 구현 선택 가능 | string System.Text.StringBuilder.ToString() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _text.ToString() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OpenForAppend` · L298–310

[Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:298–310](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L298-L310)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.IO.FileStream Drilling.File.PowerTable.CPowerUnifiedLogFile.OpenForAppend(string, System.TimeSpan, System.Diagnostics.Stopwatch) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.IO.FileStream |
| 소속 타입 | source:Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:299:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string | None | False /  |
| timeout | System.TimeSpan | None | False /  |
| clock | System.Diagnostics.Stopwatch | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:64–64](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L64-L64) | OpenForAppend | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 302 | new FileStream | resolved | System.IO.FileStream.FileStream(string, System.IO.FileMode, System.IO.FileAccess, System.IO.FileShare, int) |
| 305 | Remaining | resolved | System.TimeSpan Drilling.File.PowerTable.CPowerUnifiedLogFile.Remaining(System.TimeSpan, System.Diagnostics.Stopwatch) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:333 |
| 306 | LockTimeout | resolved | System.TimeoutException Drilling.File.PowerTable.CPowerUnifiedLogFile.LockTimeout(string, System.Exception?) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:336 |
| 307 | Thread.Sleep | resolved | void System.Threading.Thread.Sleep(System.TimeSpan) |
| 307 | TimeSpan.FromMilliseconds | resolved | System.TimeSpan System.TimeSpan.FromMilliseconds(long) |
| 307 | TimeSpan.FromMilliseconds | resolved | System.TimeSpan System.TimeSpan.FromMilliseconds(long) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 300 | while | 조건을 먼저 확인하며 반복합니다: while (true) |
| 302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FileStream(path, FileMode.OpenOrCreate, FileAccess.ReadWrite, FileShare.Read, bufferSize: 1) |
| 302 | return | 호출자에게 값 또는 제어를 반환합니다: return new FileStream(path, FileMode.OpenOrCreate, FileAccess.ReadWrite, FileShare.Read, bufferSize: 1); |
| 302 | try | 예외 처리 범위입니다: try |
| 303 | catch | 지정 예외를 처리합니다: catch (IOException error) when ((error.HResult & 0xffff) is 32 or 33) |
| 305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Remaining(timeout, clock) |
| 305 | local-declaration | 지역 변수를 선언합니다: var remaining = Remaining(timeout, clock); |
| 305 | variable-initializer | 변수의 초기값을 지정합니다: remaining = Remaining(timeout, clock) |
| 306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LockTimeout(path, error) |
| 306 | if | 조건에 따라 분기합니다: if (remaining <= TimeSpan.Zero) |
| 306 | throw | 예외를 발생/전달합니다: throw LockTimeout(path, error); |
| 307 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Thread.Sleep(remaining < TimeSpan.FromMilliseconds(25) ? remaining : TimeSpan.FromMilliseconds(25)) |
| 307 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromMilliseconds(25) |
| 307 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromMilliseconds(25) |
| 307 | conditional-expression | 조건에 따라 결과식을 선택합니다: remaining < TimeSpan.FromMilliseconds(25) ? remaining : TimeSpan.FromMilliseconds(25) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OpenForAppend"]
 N0["L300 while"]
 M -->|포함| N0
 N1["L302 try"]
 N0 -->|포함| N1
 N2["L303 catch"]
 N1 -->|포함| N2
 N3["L306 if"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValidateExistingFile` · L312–331

[Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:312–331](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L312-L331)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.PowerTable.CPowerUnifiedLogFile.ValidateExistingFile(System.IO.FileStream, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:299:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| stream | System.IO.FileStream | None | False /  |
| path | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L66-L66) | ValidateExistingFile | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 315 | new List<byte> | resolved | System.Collections.Generic.List<byte>.List() |
| 317 | stream.ReadByte | resolved · 동적 구현 선택 가능 | int System.IO.FileStream.ReadByte() |
| 320 | bytes.Add | resolved | void System.Collections.Generic.List<byte>.Add(byte) |
| 323 | Utf8.GetString(bytes.ToArray()).TrimStart('\uFEFF').TrimEnd | resolved | string string.TrimEnd(char) |
| 323 | Utf8.GetString(bytes.ToArray()).TrimStart | resolved | string string.TrimStart(char) |
| 323 | Utf8.GetString | resolved · 동적 구현 선택 가능 | string System.Text.Encoding.GetString(byte[]) |
| 323 | bytes.ToArray | resolved | byte[] System.Collections.Generic.List<byte>.ToArray() |
| 325 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?, System.Exception?) |
| 327 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 329 | stream.ReadByte | resolved · 동적 구현 선택 가능 | int System.IO.FileStream.ReadByte() |
| 330 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 314 | assignment | 값을 대상에 대입합니다: stream.Position = 0 |
| 315 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<byte>() |
| 315 | local-declaration | 지역 변수를 선언합니다: var bytes = new List<byte>(); |
| 315 | variable-initializer | 변수의 초기값을 지정합니다: bytes = new List<byte>() |
| 316 | local-declaration | 지역 변수를 선언합니다: var newline = false; |
| 316 | variable-initializer | 변수의 초기값을 지정합니다: newline = false |
| 317 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stream.ReadByte() |
| 317 | while | 조건을 먼저 확인하며 반복합니다: while (bytes.Count < 16384 && stream.ReadByte() is var next && next >= 0) |
| 319 | assignment | 값을 대상에 대입합니다: newline = true |
| 319 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 319 | if | 조건에 따라 분기합니다: if (next == '\n') |
| 320 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bytes.Add((byte)next) |
| 322 | local-declaration | 지역 변수를 선언합니다: string header; |
| 323 | assignment | 값을 대상에 대입합니다: header = Utf8.GetString(bytes.ToArray()).TrimStart('\uFEFF').TrimEnd('\r') |
| 323 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Utf8.GetString(bytes.ToArray()).TrimStart('\uFEFF').TrimEnd('\r') |
| 323 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Utf8.GetString(bytes.ToArray()).TrimStart('\uFEFF') |
| 323 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Utf8.GetString(bytes.ToArray()) |
| 323 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bytes.ToArray() |
| 323 | try | 예외 처리 범위입니다: try |
| 324 | catch | 지정 예외를 처리합니다: catch (DecoderFallbackException error) |
| 325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"기존 파워 보정 텍스트 로그 헤더가 유효한 UTF-8이 아닙니다. 덮어쓰지 않았습니다: {path}", error) |
| 325 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"기존 파워 보정 텍스트 로그 헤더가 유효한 UTF-8이 아닙니다. 덮어쓰지 않았습니다: {path}", error); |
| 326 | if | 조건에 따라 분기합니다: if (!newline &#124;&#124; (header != FormatHeader && header != LegacyFormatHeader)) |
| 327 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"기존 파워 보정 파일이 CompactLog/1 또는 TextLog/1 형식과 다릅니다. 덮어쓰지 않았습니다: {path}") |
| 327 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"기존 파워 보정 파일이 CompactLog/1 또는 TextLog/1 형식과 다릅니다. 덮어쓰지 않았습니다: {path}"); |
| 328 | assignment | 값을 대상에 대입합니다: stream.Position = stream.Length - 1 |
| 329 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stream.ReadByte() |
| 329 | if | 조건에 따라 분기합니다: if (stream.ReadByte() != '\n') |
| 330 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"기존 파워 보정 텍스트 로그 끝이 완전한 줄이 아닙니다. 복구 후 다시 시도해 주세요: {path}") |
| 330 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"기존 파워 보정 텍스트 로그 끝이 완전한 줄이 아닙니다. 복구 후 다시 시도해 주세요: {path}"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ValidateExistingFile"]
 N0["L317 while"]
 M -->|포함| N0
 N1["L319 if"]
 N0 -->|포함| N1
 N2["L323 try"]
 M -->|포함| N2
 N3["L324 catch"]
 N2 -->|포함| N3
 N4["L326 if"]
 M -->|포함| N4
 N5["L329 if"]
 M -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Remaining` · L333–334

[Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:333–334](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L333-L334)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.TimeSpan Drilling.File.PowerTable.CPowerUnifiedLogFile.Remaining(System.TimeSpan, System.Diagnostics.Stopwatch) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.TimeSpan |
| 소속 타입 | source:Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:299:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| timeout | System.TimeSpan | None | False /  |
| clock | System.Diagnostics.Stopwatch | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L60-L60) | Remaining | False |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:305–305](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L305-L305) | Remaining | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 334 | conditional-expression | 조건에 따라 결과식을 선택합니다: timeout > clock.Elapsed ? timeout - clock.Elapsed : TimeSpan.Zero |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LockTimeout` · L336–337

[Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:336–337](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L336-L337)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.TimeoutException Drilling.File.PowerTable.CPowerUnifiedLogFile.LockTimeout(string, System.Exception?) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.TimeoutException |
| 소속 타입 | source:Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:299:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string | None | False /  |
| inner | System.Exception? | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L62-L62) | LockTimeout | False |
| [Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:306–306](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs#L306-L306) | LockTimeout | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 337 | new | resolved | System.TimeoutException.TimeoutException(string?, System.Exception?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 337 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new($"파워 보정 로그 파일의 잠금 대기 시간이 초과되었습니다: {path}", inner) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.File/PowerTable/CPowerUnifiedLogFile.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
