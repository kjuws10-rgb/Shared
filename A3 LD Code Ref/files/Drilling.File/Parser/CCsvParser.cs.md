# Drilling.File/Parser/CCsvParser.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | f5126ea4caf51660a4c20e40aceaacddb32e705d |
| 원본 SHA256 | 9c654dac09f9ff8afe9bfe48d2976730647dbe406d2d0c56bb70c47e441cb50e |
| 파일 분류 | code |
| 원본 크기/행 | 19,470 bytes / 553 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs) |

## 파일의 역할과 읽는 순서

정의·설정·레시피·결과·스크립트의 파일 입출력과 데이터 형식을 담당합니다. 저장 필드를 통신 송신 필드로 단정하지 않습니다.

![파일 관계도](../../../diagrams/files/922651588ea32377666d.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CCsvParser | ClassDeclaration | 5–553 | CCsvParser |
| CsvCursor | ClassDeclaration | 338–405 | CsvCursor |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| Utf8BomLength | FieldDeclaration | L7–7 | int Drilling.File.Parser.CCsvParser.Utf8BomLength |
| CsvWriteEncoding | FieldDeclaration | L8–8 | System.Text.Encoding Drilling.File.Parser.CCsvParser.CsvWriteEncoding |
| StrictUtf8Encoding | FieldDeclaration | L9–9 | System.Text.Encoding Drilling.File.Parser.CCsvParser.StrictUtf8Encoding |
| KoreanCsvEncoding | FieldDeclaration | L10–10 | System.Lazy<System.Text.Encoding> Drilling.File.Parser.CCsvParser.KoreanCsvEncoding |
| Read | MethodDeclaration | L12–13 | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>> Drilling.File.Parser.CCsvParser.Read(string) |
| Read | MethodDeclaration | L15–56 | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>> Drilling.File.Parser.CCsvParser.Read(string, System.Collections.Generic.IList<int>?) |
| SelectItem | LocalFunctionStatement | L28–31 | string SelectItem(string) |
| Write | MethodDeclaration | L58–94 | void Drilling.File.Parser.CCsvParser.Write(string, System.Collections.Generic.IReadOnlyList<string>, System.Collections.Generic.IEnumerable<System.Collections.Generic.IReadOnlyDictionary<string, string>>) |
| SelectKeys | LocalFunctionStatement | L61–64 | System.Collections.Generic.IEnumerable<string> SelectKeys(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| ShouldIncludeItem | LocalFunctionStatement | L66–69 | bool ShouldIncludeItem(string) |
| SelectItem | LocalFunctionStatement | L82–90 | string SelectItem(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| SelectItem | LocalFunctionStatement | L84–87 | string SelectItem(string) |
| Append | MethodDeclaration | L96–138 | void Drilling.File.Parser.CCsvParser.Append(string, System.Collections.Generic.IReadOnlyList<string>, System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| ReadLastByte | MethodDeclaration | L140–145 | byte Drilling.File.Parser.CCsvParser.ReadLastByte(System.IO.FileStream) |
| ReadLines | MethodDeclaration | L147–155 | System.Collections.Generic.IReadOnlyList<string> Drilling.File.Parser.CCsvParser.ReadLines(string) |
| WriteLines | MethodDeclaration | L157–166 | void Drilling.File.Parser.CCsvParser.WriteLines(string, System.Collections.Generic.IEnumerable<string>) |
| Get | MethodDeclaration | L168–171 | string Drilling.File.Parser.CCsvParser.Get(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) |
| GetFirst | MethodDeclaration | L173–185 | string Drilling.File.Parser.CCsvParser.GetFirst(System.Collections.Generic.IReadOnlyDictionary<string, string>, params string[]) |
| RequireText | MethodDeclaration | L187–196 | string Drilling.File.Parser.CCsvParser.RequireText(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, int, params string[]) |
| ReadInt | MethodDeclaration | L198–206 | int Drilling.File.Parser.CCsvParser.ReadInt(string, string, int, string, int) |
| ReadRequiredInt | MethodDeclaration | L208–217 | int Drilling.File.Parser.CCsvParser.ReadRequiredInt(string, string, int, string, bool) |
| ReadDouble | MethodDeclaration | L219–227 | double Drilling.File.Parser.CCsvParser.ReadDouble(string, string, int, string, double) |
| ReadBool | MethodDeclaration | L229–242 | bool Drilling.File.Parser.CCsvParser.ReadBool(string, bool) |
| ReadRequiredBool | MethodDeclaration | L244–251 | bool Drilling.File.Parser.CCsvParser.ReadRequiredBool(string, string, int, string) |
| ReadHeaders | MethodDeclaration | L253–278 | System.Collections.Generic.IReadOnlyList<string> Drilling.File.Parser.CCsvParser.ReadHeaders(string) |
| SelectItem | LocalFunctionStatement | L261–264 | string SelectItem(string) |
| ShouldIncludeItem | LocalFunctionStatement | L266–269 | bool ShouldIncludeItem(string) |
| ValidateRequiredHeaders | MethodDeclaration | L280–288 | void Drilling.File.Parser.CCsvParser.ValidateRequiredHeaders(string, string, System.Collections.Generic.IEnumerable<System.Collections.Generic.IEnumerable<string>>) |
| CheckRequiredHeaders | MethodDeclaration | L290–334 | void Drilling.File.Parser.CCsvParser.CheckRequiredHeaders(System.Collections.Generic.IReadOnlyList<string>, string, System.Collections.Generic.IEnumerable<System.Collections.Generic.IEnumerable<string>>) |
| ShouldIncludeItem | LocalFunctionStatement | L299–302 | bool ShouldIncludeItem(string) |
| SelectItem | LocalFunctionStatement | L304–307 | string SelectItem(string) |
| SelectValue | LocalFunctionStatement | L309–312 | string[] SelectValue(System.Collections.Generic.IEnumerable<string>) |
| MatchesItem | LocalFunctionStatement | L314–317 | bool MatchesItem(string) |
| MatchesLength | LocalFunctionStatement | L319–322 | bool MatchesLength(string[]) |
| SelectString | LocalFunctionStatement | L324–327 | string SelectString(string[]) |
| _path | FieldDeclaration | L340–340 | string Drilling.File.Parser.CCsvParser.CsvCursor._path |
| _text | FieldDeclaration | L341–341 | string Drilling.File.Parser.CCsvParser.CsvCursor._text |
| _headers | FieldDeclaration | L342–342 | string[] Drilling.File.Parser.CCsvParser.CsvCursor._headers |
| _fields | FieldDeclaration | L343–343 | System.Range[] Drilling.File.Parser.CCsvParser.CsvCursor._fields |
| _quoted | FieldDeclaration | L344–344 | System.Collections.Generic.List<string>? Drilling.File.Parser.CCsvParser.CsvCursor._quoted |
| _next | FieldDeclaration | L345–345 | int Drilling.File.Parser.CCsvParser.CsvCursor._next |
| _start | FieldDeclaration | L346–346 | int Drilling.File.Parser.CCsvParser.CsvCursor._start |
| _length | FieldDeclaration | L347–347 | int Drilling.File.Parser.CCsvParser.CsvCursor._length |
| _count | FieldDeclaration | L348–348 | int Drilling.File.Parser.CCsvParser.CsvCursor._count |
| LineNumber | PropertyDeclaration | L349–349 | int Drilling.File.Parser.CCsvParser.CsvCursor.LineNumber |
| get_LineNumber | GetAccessorDeclaration | L349–349 | int Drilling.File.Parser.CCsvParser.CsvCursor.LineNumber.get |
| set_LineNumber | SetAccessorDeclaration | L349–349 | void Drilling.File.Parser.CCsvParser.CsvCursor.LineNumber.set |
| .ctor | ConstructorDeclaration | L351–364 | Drilling.File.Parser.CCsvParser.CsvCursor.CsvCursor(string, string, System.Collections.Generic.IEnumerable<System.Collections.Generic.IEnumerable<string>>) |
| Column | MethodDeclaration | L366–367 | int Drilling.File.Parser.CCsvParser.CsvCursor.Column(string) |
| NextLine | MethodDeclaration | L369–383 | System.ReadOnlySpan<char> Drilling.File.Parser.CCsvParser.CsvCursor.NextLine() |
| Read | MethodDeclaration | L385–397 | bool Drilling.File.Parser.CCsvParser.CsvCursor.Read() |
| Field | MethodDeclaration | L399–404 | System.ReadOnlySpan<char> Drilling.File.Parser.CCsvParser.CsvCursor.Field(int) |
| GetExtra | MethodDeclaration | L407–426 | System.Collections.Generic.IReadOnlyDictionary<string, string> Drilling.File.Parser.CCsvParser.GetExtra(System.Collections.Generic.IReadOnlyDictionary<string, string>, System.Collections.Generic.IEnumerable<string>) |
| ShouldIncludeItem | LocalFunctionStatement | L410–413 | bool ShouldIncludeItem(System.Collections.Generic.KeyValuePair<string, string>) |
| SelectKey | LocalFunctionStatement | L415–418 | string SelectKey(System.Collections.Generic.KeyValuePair<string, string>) |
| SelectValue | LocalFunctionStatement | L420–423 | string SelectValue(System.Collections.Generic.KeyValuePair<string, string>) |
| ParseLine | MethodDeclaration | L428–466 | System.Collections.Generic.List<string> Drilling.File.Parser.CCsvParser.ParseLine(string, string, int) |
| ValidateHeaders | MethodDeclaration | L468–491 | void Drilling.File.Parser.CCsvParser.ValidateHeaders(string, System.Collections.Generic.IReadOnlyList<string>) |
| ShouldIncludeItem | LocalFunctionStatement | L476–479 | bool ShouldIncludeItem(System.Linq.IGrouping<string, string>) |
| SelectItem | LocalFunctionStatement | L481–484 | string SelectItem(System.Linq.IGrouping<string, string>) |
| Escape | MethodDeclaration | L493–501 | string Drilling.File.Parser.CCsvParser.Escape(string) |
| NormalizeHeader | MethodDeclaration | L503–506 | string Drilling.File.Parser.CCsvParser.NormalizeHeader(string) |
| ReadCsvText | MethodDeclaration | L508–529 | string Drilling.File.Parser.CCsvParser.ReadCsvText(string) |
| HasUtf8Bom | MethodDeclaration | L531–534 | bool Drilling.File.Parser.CCsvParser.HasUtf8Bom(System.Collections.Generic.IReadOnlyList<byte>) |
| SplitLines | MethodDeclaration | L536–546 | string[] Drilling.File.Parser.CCsvParser.SplitLines(string) |
| GetKoreanCsvEncoding | MethodDeclaration | L548–552 | System.Text.Encoding Drilling.File.Parser.CCsvParser.GetKoreanCsvEncoding() |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `Utf8BomLength` · L7–7

[Drilling.File/Parser/CCsvParser.cs:7–7](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L7-L7)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.File.Parser.CCsvParser.Utf8BomLength |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 7 | variable-initializer | 변수의 초기값을 지정합니다: Utf8BomLength = 3 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `CsvWriteEncoding` · L8–8

[Drilling.File/Parser/CCsvParser.cs:8–8](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L8-L8)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Text.Encoding Drilling.File.Parser.CCsvParser.CsvWriteEncoding |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | System.Text.Encoding |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 8 | new UTF8Encoding | resolved | System.Text.UTF8Encoding.UTF8Encoding(bool) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 8 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new UTF8Encoding(encoderShouldEmitUTF8Identifier: true) |
| 8 | variable-initializer | 변수의 초기값을 지정합니다: CsvWriteEncoding = new UTF8Encoding(encoderShouldEmitUTF8Identifier: true) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `StrictUtf8Encoding` · L9–9

[Drilling.File/Parser/CCsvParser.cs:9–9](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L9-L9)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Text.Encoding Drilling.File.Parser.CCsvParser.StrictUtf8Encoding |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | System.Text.Encoding |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 9 | new UTF8Encoding | resolved | System.Text.UTF8Encoding.UTF8Encoding(bool, bool) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 9 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new UTF8Encoding(encoderShouldEmitUTF8Identifier: false, throwOnInvalidBytes: true) |
| 9 | variable-initializer | 변수의 초기값을 지정합니다: StrictUtf8Encoding = new UTF8Encoding(encoderShouldEmitUTF8Identifier: false, throwOnInvalidBytes: true) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `KoreanCsvEncoding` · L10–10

[Drilling.File/Parser/CCsvParser.cs:10–10](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L10-L10)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Lazy<System.Text.Encoding> Drilling.File.Parser.CCsvParser.KoreanCsvEncoding |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | System.Lazy<System.Text.Encoding> |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 10 | new | resolved | System.Lazy<System.Text.Encoding>.Lazy(System.Func<System.Text.Encoding>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(GetKoreanCsvEncoding) |
| 10 | variable-initializer | 변수의 초기값을 지정합니다: KoreanCsvEncoding = new(GetKoreanCsvEncoding) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Read` · L12–13

[Drilling.File/Parser/CCsvParser.cs:12–13](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L12-L13)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>> Drilling.File.Parser.CCsvParser.Read(string) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>> |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/JHMI/CAlarmListFile.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CAlarmListFile.cs#L18-L18) | CCsvParser.Read | False |
| [Drilling.File/JHMI/CBETFile.cs:53–53](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CBETFile.cs#L53-L53) | CCsvParser.Read | False |
| [Drilling.File/JHMI/CConfigStructureFile.cs:134–134](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L134-L134) | CCsvParser.Read | False |
| [Drilling.File/JHMI/CConfigStructureFile.cs:155–155](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L155-L155) | CCsvParser.Read | False |
| [Drilling.File/JHMI/CConfigStructureFile.cs:213–213](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L213-L213) | CCsvParser.Read | False |
| [Drilling.File/JHMI/CInterfaceFile.cs:89–89](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CInterfaceFile.cs#L89-L89) | CCsvParser.Read | False |
| [Drilling.File/JHMI/CJhmiRecipeFile.cs:887–887](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CJhmiRecipeFile.cs#L887-L887) | CCsvParser.Read | False |
| [Drilling.File/JHMI/CManualScanFile.cs:69–69](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CManualScanFile.cs#L69-L69) | CCsvParser.Read | False |
| [Drilling.File/JHMI/CManualScanFile.cs:225–225](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CManualScanFile.cs#L225-L225) | CCsvParser.Read | False |
| [Drilling.File/JHMI/CManualScanFile.cs:272–272](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CManualScanFile.cs#L272-L272) | CCsvParser.Read | False |
| [Drilling.File/JHMI/CMelsecMapFile.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CMelsecMapFile.cs#L60-L60) | CCsvParser.Read | False |
| [Drilling.File/JHMI/CMotorFile.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CMotorFile.cs#L80-L80) | CCsvParser.Read | False |
| [Drilling.File/JHMI/CSettingFile.cs:208–208](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CSettingFile.cs#L208-L208) | CCsvParser.Read | False |
| [Drilling.File/JHMI/CSettingFile.cs:420–420](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CSettingFile.cs#L420-L420) | CCsvParser.Read | False |
| [Drilling.File/PowerTable/CPowerTableFile.cs:90–90](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerTableFile.cs#L90-L90) | CCsvParser.Read | False |
| [Drilling.File/PowerTable/CPowerTableFile.cs:237–237](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerTableFile.cs#L237-L237) | CCsvParser.Read | False |
| [Drilling.File/Product/CProductFile.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Product/CProductFile.cs#L21-L21) | CCsvParser.Read | False |
| [Drilling.File/Product/CProductFile.cs:204–204](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Product/CProductFile.cs#L204-L204) | CCsvParser.Read | False |
| [Drilling.File/ReviewResult/CReviewResultFile.cs:64–64](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewResult/CReviewResultFile.cs#L64-L64) | CCsvParser.Read | False |
| [Drilling.File/ReviewResult/CReviewResultFile.cs:266–266](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewResult/CReviewResultFile.cs#L266-L266) | CCsvParser.Read | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 13 | Read | resolved | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>> Drilling.File.Parser.CCsvParser.Read(string, System.Collections.Generic.IList<int>?) · Drilling.File/Parser/CCsvParser.cs:15 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Read(path, null) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Read` · L15–56

[Drilling.File/Parser/CCsvParser.cs:15–56](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L15-L56)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>> Drilling.File.Parser.CCsvParser.Read(string, System.Collections.Generic.IList<int>?) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>> |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string | None | False /  |
| rowNumbers | System.Collections.Generic.IList<int>? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Parser/CCsvParser.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L13-L13) | Read | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:733–733](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L733-L733) | CCsvParser.Read | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 17 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 22 | ReadLines | resolved | System.Collections.Generic.IReadOnlyList<string> Drilling.File.Parser.CCsvParser.ReadLines(string) · Drilling.File/Parser/CCsvParser.cs:147 |
| 33 | ParseLine(lines[0], path, 1).Select(SelectItem).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 33 | ParseLine(lines[0], path, 1).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Select<string, string>(System.Func<string, string>) |
| 33 | ParseLine | resolved | System.Collections.Generic.List<string> Drilling.File.Parser.CCsvParser.ParseLine(string, string, int) · Drilling.File/Parser/CCsvParser.cs:428 |
| 34 | ValidateHeaders | resolved | void Drilling.File.Parser.CCsvParser.ValidateHeaders(string, System.Collections.Generic.IReadOnlyList<string>) · Drilling.File/Parser/CCsvParser.cs:468 |
| 35 | new List<IReadOnlyDictionary<string, string>> | resolved | System.Collections.Generic.List<System.Collections.Generic.IReadOnlyDictionary<string, string>>.List() |
| 39 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 44 | ParseLine | resolved | System.Collections.Generic.List<string> Drilling.File.Parser.CCsvParser.ParseLine(string, string, int) · Drilling.File/Parser/CCsvParser.cs:428 |
| 45 | new Dictionary<string, string> | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 51 | rows.Add | resolved | void System.Collections.Generic.List<System.Collections.Generic.IReadOnlyDictionary<string, string>>.Add(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| 52 | .Add | resolved · 동적 구현 선택 가능 | void System.Collections.Generic.ICollection<int>.Add(int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(path) |
| 17 | if | 조건에 따라 분기합니다: if (!System.IO.File.Exists(path)) |
| 19 | return | 호출자에게 값 또는 제어를 반환합니다: return[]; |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadLines(path) |
| 22 | local-declaration | 지역 변수를 선언합니다: var lines = ReadLines(path); |
| 22 | variable-initializer | 변수의 초기값을 지정합니다: lines = ReadLines(path) |
| 23 | if | 조건에 따라 분기합니다: if (lines.Count == 0) |
| 25 | return | 호출자에게 값 또는 제어를 반환합니다: return[]; |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ParseLine(lines[0], path, 1).Select(SelectItem).ToArray() |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ParseLine(lines[0], path, 1).Select(SelectItem) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ParseLine(lines[0], path, 1) |
| 33 | local-declaration | 지역 변수를 선언합니다: var headers = ParseLine(lines[0], path, 1).Select(SelectItem).ToArray(); |
| 33 | variable-initializer | 변수의 초기값을 지정합니다: headers = ParseLine(lines[0], path, 1).Select(SelectItem).ToArray() |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateHeaders(path, headers) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<IReadOnlyDictionary<string, string>>() |
| 35 | local-declaration | 지역 변수를 선언합니다: var rows = new List<IReadOnlyDictionary<string, string>>(); |
| 35 | variable-initializer | 변수의 초기값을 지정합니다: rows = new List<IReadOnlyDictionary<string, string>>() |
| 36 | variable-initializer | 변수의 초기값을 지정합니다: lineIndex = 1 |
| 36 | for | 초기화·조건·증감이 있는 반복입니다: for (var lineIndex = 1; lineIndex < lines.Count; lineIndex++) |
| 38 | local-declaration | 지역 변수를 선언합니다: var line = lines[lineIndex]; |
| 38 | variable-initializer | 변수의 초기값을 지정합니다: line = lines[lineIndex] |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(line) |
| 39 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(line)) |
| 41 | continue | 다음 반복으로 진행합니다: continue; |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ParseLine(line, path, lineIndex + 1) |
| 44 | local-declaration | 지역 변수를 선언합니다: var fields = ParseLine(line, path, lineIndex + 1); |
| 44 | variable-initializer | 변수의 초기값을 지정합니다: fields = ParseLine(line, path, lineIndex + 1) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, string>(StringComparer.OrdinalIgnoreCase) |
| 45 | local-declaration | 지역 변수를 선언합니다: var row = new Dictionary<string, string>(StringComparer.OrdinalIgnoreCase); |
| 45 | variable-initializer | 변수의 초기값을 지정합니다: row = new Dictionary<string, string>(StringComparer.OrdinalIgnoreCase) |
| 46 | variable-initializer | 변수의 초기값을 지정합니다: index = 0 |
| 46 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 0; index < headers.Length; index++) |
| 48 | assignment | 값을 대상에 대입합니다: row[headers[index]] = index < fields.Count ? fields[index] : string.Empty |
| 48 | conditional-expression | 조건에 따라 결과식을 선택합니다: index < fields.Count ? fields[index] : string.Empty |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Add(row) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Add(lineIndex + 1) |
| 55 | return | 호출자에게 값 또는 제어를 반환합니다: return rows; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Read"]
 N0["L17 if"]
 M -->|포함| N0
 N1["L23 if"]
 M -->|포함| N1
 N2["L36 for"]
 M -->|포함| N2
 N3["L39 if"]
 N2 -->|포함| N3
 N4["L46 for"]
 N2 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectItem` · L28–31

[Drilling.File/Parser/CCsvParser.cs:28–31](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L28-L31)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectItem(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| header | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 30 | header.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: header.Trim() |
| 30 | return | 호출자에게 값 또는 제어를 반환합니다: return header.Trim(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Write` · L58–94

[Drilling.File/Parser/CCsvParser.cs:58–94](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L58-L94)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Parser.CCsvParser.Write(string, System.Collections.Generic.IReadOnlyList<string>, System.Collections.Generic.IEnumerable<System.Collections.Generic.IReadOnlyDictionary<string, string>>) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string | None | False /  |
| headers | System.Collections.Generic.IReadOnlyList<string> | None | False /  |
| rows | System.Collections.Generic.IEnumerable<System.Collections.Generic.IReadOnlyDictionary<string, string>> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Correction/CAlignOffsetLogFile.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Correction/CAlignOffsetLogFile.cs#L37-L37) | CCsvParser.Write | False |
| [Drilling.File/Correction/CAlignOffsetLogFile.cs:126–126](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Correction/CAlignOffsetLogFile.cs#L126-L126) | CCsvParser.Write | False |
| [Drilling.File/JHMI/CBETFile.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CBETFile.cs#L76-L76) | CCsvParser.Write | False |
| [Drilling.File/JHMI/CInterfaceFile.cs:75–75](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CInterfaceFile.cs#L75-L75) | CCsvParser.Write | False |
| [Drilling.File/JHMI/CManualScanFile.cs:146–146](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CManualScanFile.cs#L146-L146) | CCsvParser.Write | False |
| [Drilling.File/JHMI/CMelsecMapFile.cs:110–110](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CMelsecMapFile.cs#L110-L110) | CCsvParser.Write | False |
| [Drilling.File/JHMI/CMotorFile.cs:145–145](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CMotorFile.cs#L145-L145) | CCsvParser.Write | False |
| [Drilling.File/JHMI/CSettingFile.cs:442–442](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CSettingFile.cs#L442-L442) | CCsvParser.Write | False |
| [Drilling.File/Parser/CCsvParser.cs:103–103](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L103-L103) | Write | False |
| [Drilling.File/Product/CProductFile.cs:177–177](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Product/CProductFile.cs#L177-L177) | CCsvParser.Write | False |
| [Drilling.File/Product/CProductFile.cs:458–458](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Product/CProductFile.cs#L458-L458) | CCsvParser.Write | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:429–430](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L429-L430) | CCsvParser.Write | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:809–812](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L809-L812) | CCsvParser.Write | False |
| [Drilling.File/ReviewResult/CReviewResultFile.cs:150–150](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewResult/CReviewResultFile.cs#L150-L150) | CCsvParser.Write | False |
| [Drilling.File/ReviewResult/CReviewResultFile.cs:828–828](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewResult/CReviewResultFile.cs#L828-L828) | CCsvParser.Write | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 60 | rows.ToArray | resolved | System.Collections.Generic.IReadOnlyDictionary<string, string>[] System.Collections.Generic.IEnumerable<System.Collections.Generic.IReadOnlyDictionary<string, string>>.ToArray<System.Collections.Generic.IReadOnlyDictionary<string, string>>() |
| 71 | headers.Concat(rowList.SelectMany(SelectKeys).Where(ShouldIncludeItem)).Distinct(StringComparer.OrdinalIgnoreCase).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 71 | headers.Concat(rowList.SelectMany(SelectKeys).Where(ShouldIncludeItem)).Distinct | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Distinct<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 71 | headers.Concat | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Concat<string>(System.Collections.Generic.IEnumerable<string>) |
| 71 | rowList.SelectMany(SelectKeys).Where | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Where<string>(System.Func<string, bool>) |
| 71 | rowList.SelectMany | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<System.Collections.Generic.IReadOnlyDictionary<string, string>>.SelectMany<System.Collections.Generic.IReadOnlyDictionary<string, string>, string>(System.Func<System.Collections.Generic.IReadOnlyDictionary<string, string>, System.Collections.Generic.IEnumerable<string>>) |
| 72 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |
| 73 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 75 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 78 | new List<string> | resolved | System.Collections.Generic.List<string>.List() |
| 80 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 80 | outputHeaders.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Select<string, string>(System.Func<string, string>) |
| 92 | lines.AddRange | resolved | void System.Collections.Generic.List<string>.AddRange(System.Collections.Generic.IEnumerable<string>) |
| 92 | rowList.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<System.Collections.Generic.IReadOnlyDictionary<string, string>>.Select<System.Collections.Generic.IReadOnlyDictionary<string, string>, string>(System.Func<System.Collections.Generic.IReadOnlyDictionary<string, string>, string>) |
| 93 | WriteLines | resolved | void Drilling.File.Parser.CCsvParser.WriteLines(string, System.Collections.Generic.IEnumerable<string>) · Drilling.File/Parser/CCsvParser.cs:157 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.ToArray() |
| 60 | local-declaration | 지역 변수를 선언합니다: var rowList = rows.ToArray(); |
| 60 | variable-initializer | 변수의 초기값을 지정합니다: rowList = rows.ToArray() |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headers.Concat(rowList.SelectMany(SelectKeys).Where(ShouldIncludeItem)).Distinct(StringComparer.OrdinalIgnoreCase).ToArray() |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headers.Concat(rowList.SelectMany(SelectKeys).Where(ShouldIncludeItem)).Distinct(StringComparer.OrdinalIgnoreCase) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headers.Concat(rowList.SelectMany(SelectKeys).Where(ShouldIncludeItem)) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rowList.SelectMany(SelectKeys).Where(ShouldIncludeItem) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rowList.SelectMany(SelectKeys) |
| 71 | local-declaration | 지역 변수를 선언합니다: var outputHeaders = headers.Concat(rowList.SelectMany(SelectKeys).Where(ShouldIncludeItem)).Distinct(StringComparer.OrdinalIgnoreCase).ToArray(); |
| 71 | variable-initializer | 변수의 초기값을 지정합니다: outputHeaders = headers.Concat(rowList.SelectMany(SelectKeys).Where(ShouldIncludeItem)).Distinct(StringComparer.OrdinalIgnoreCase).ToArray() |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(path) |
| 72 | local-declaration | 지역 변수를 선언합니다: var directory = Path.GetDirectoryName(path); |
| 72 | variable-initializer | 변수의 초기값을 지정합니다: directory = Path.GetDirectoryName(path) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(directory) |
| 73 | if | 조건에 따라 분기합니다: if (!string.IsNullOrWhiteSpace(directory)) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(directory) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<string> { string.Join(",", outputHeaders.Select(Escape)) } |
| 78 | local-declaration | 지역 변수를 선언합니다: var lines = new List<string> { string.Join(",", outputHeaders.Select(Escape)) }; |
| 78 | variable-initializer | 변수의 초기값을 지정합니다: lines = new List<string> { string.Join(",", outputHeaders.Select(Escape)) } |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(",", outputHeaders.Select(Escape)) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: outputHeaders.Select(Escape) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.AddRange(rowList.Select(SelectItem)) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rowList.Select(SelectItem) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WriteLines(path, lines) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Write"]
 N0["L73 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectKeys` · L61–64

[Drilling.File/Parser/CCsvParser.cs:61–64](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L61-L64)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IEnumerable<string> SelectKeys(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | System.Collections.Generic.IEnumerable<string> |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| row | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 63 | return | 호출자에게 값 또는 제어를 반환합니다: return row.Keys; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ShouldIncludeItem` · L66–69

[Drilling.File/Parser/CCsvParser.cs:66–69](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L66-L69)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool ShouldIncludeItem(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| key | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 68 | headers.Contains | resolved | bool System.Collections.Generic.IEnumerable<string>.Contains<string>(string, System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headers.Contains(key, StringComparer.OrdinalIgnoreCase) |
| 68 | return | 호출자에게 값 또는 제어를 반환합니다: return !headers.Contains(key, StringComparer.OrdinalIgnoreCase); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectItem` · L82–90

[Drilling.File/Parser/CCsvParser.cs:82–90](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L82-L90)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectItem(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| row | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 89 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 89 | outputHeaders.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Select<string, string>(System.Func<string, string>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(",", outputHeaders.Select(SelectItem)) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: outputHeaders.Select(SelectItem) |
| 89 | return | 호출자에게 값 또는 제어를 반환합니다: return string.Join(",", outputHeaders.Select(SelectItem)); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectItem` · L84–87

[Drilling.File/Parser/CCsvParser.cs:84–87](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L84-L87)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectItem(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| header | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 86 | Escape | resolved | string Drilling.File.Parser.CCsvParser.Escape(string) · Drilling.File/Parser/CCsvParser.cs:493 |
| 86 | Get | resolved | string Drilling.File.Parser.CCsvParser.Get(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) · Drilling.File/Parser/CCsvParser.cs:168 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Escape(Get(row, header)) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Get(row, header) |
| 86 | return | 호출자에게 값 또는 제어를 반환합니다: return Escape(Get(row, header)); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Append` · L96–138

[Drilling.File/Parser/CCsvParser.cs:96–138](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L96-L138)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Parser.CCsvParser.Append(string, System.Collections.Generic.IReadOnlyList<string>, System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string | None | False /  |
| headers | System.Collections.Generic.IReadOnlyList<string> | None | False /  |
| row | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 101 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 101 | new FileInfo | resolved | System.IO.FileInfo.FileInfo(string) |
| 103 | Write | resolved | void Drilling.File.Parser.CCsvParser.Write(string, System.Collections.Generic.IReadOnlyList<string>, System.Collections.Generic.IEnumerable<System.Collections.Generic.IReadOnlyDictionary<string, string>>) · Drilling.File/Parser/CCsvParser.cs:58 |
| 107 | row.Keys.FirstOrDefault | resolved | string? System.Collections.Generic.IEnumerable<string>.FirstOrDefault<string>(System.Func<string, bool>) |
| 108 | headers.Contains | resolved | bool System.Collections.Generic.IEnumerable<string>.Contains<string>(string, System.Collections.Generic.IEqualityComparer<string>?) |
| 111 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 114 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 114 | headers.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Select<string, string>(System.Func<string, string>) |
| 114 | Escape | resolved | string Drilling.File.Parser.CCsvParser.Escape(string) · Drilling.File/Parser/CCsvParser.cs:493 |
| 114 | Get | resolved | string Drilling.File.Parser.CCsvParser.Get(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) · Drilling.File/Parser/CCsvParser.cs:168 |
| 115 | new FileStream | resolved | System.IO.FileStream.FileStream(string, System.IO.FileMode, System.IO.FileAccess, System.IO.FileShare) |
| 124 | ReadLastByte | resolved | byte Drilling.File.Parser.CCsvParser.ReadLastByte(System.IO.FileStream) · Drilling.File/Parser/CCsvParser.cs:140 |
| 128 | CsvWriteEncoding.GetBytes | resolved · 동적 구현 선택 가능 | byte[] System.Text.Encoding.GetBytes(string) |
| 129 | stream.Write | resolved · 동적 구현 선택 가능 | void System.IO.FileStream.Write(byte[], int, int) |
| 130 | stream.Flush | resolved · 동적 구현 선택 가능 | void System.IO.FileStream.Flush(bool) |
| 134 | stream.SetLength | resolved · 동적 구현 선택 가능 | void System.IO.FileStream.SetLength(long) |
| 135 | stream.Flush | resolved · 동적 구현 선택 가능 | void System.IO.FileStream.Flush(bool) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(path) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FileInfo(path) |
| 101 | if | 조건에 따라 분기합니다: if (!System.IO.File.Exists(path) &#124;&#124; new FileInfo(path).Length == 0) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Write(path, headers, [row]) |
| 104 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.Keys.FirstOrDefault(key => !headers.Contains(key, StringComparer.OrdinalIgnoreCase)) |
| 107 | local-declaration | 지역 변수를 선언합니다: var unexpected = row.Keys.FirstOrDefault(key => !headers.Contains(key, StringComparer.OrdinalIgnoreCase)); |
| 107 | variable-initializer | 변수의 초기값을 지정합니다: unexpected = row.Keys.FirstOrDefault(key => !headers.Contains(key, StringComparer.OrdinalIgnoreCase)) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headers.Contains(key, StringComparer.OrdinalIgnoreCase) |
| 109 | if | 조건에 따라 분기합니다: if (unexpected is not null) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"CSV append failed. Unexpected column: {unexpected}") |
| 111 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"CSV append failed. Unexpected column: {unexpected}"); |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(",", headers.Select(header => Escape(Get(row, header)))) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headers.Select(header => Escape(Get(row, header))) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Escape(Get(row, header)) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Get(row, header) |
| 114 | local-declaration | 지역 변수를 선언합니다: var line = string.Join(",", headers.Select(header => Escape(Get(row, header)))); |
| 114 | variable-initializer | 변수의 초기값을 지정합니다: line = string.Join(",", headers.Select(header => Escape(Get(row, header)))) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FileStream( path, FileMode.Open, FileAccess.ReadWrite, FileShare.Read) |
| 115 | using-declaration | 정리할 자원을 선언합니다: using var stream = new FileStream( path, FileMode.Open, FileAccess.ReadWrite, FileShare.Read); |
| 115 | variable-initializer | 변수의 초기값을 지정합니다: stream = new FileStream( path, FileMode.Open, FileAccess.ReadWrite, FileShare.Read) |
| 120 | local-declaration | 지역 변수를 선언합니다: var originalLength = stream.Length; |
| 120 | variable-initializer | 변수의 초기값을 지정합니다: originalLength = stream.Length |
| 121 | assignment | 값을 대상에 대입합니다: stream.Position = originalLength |
| 122 | try | 예외 처리 범위입니다: try |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadLastByte(stream) |
| 124 | conditional-expression | 조건에 따라 결과식을 선택합니다: originalLength > 0 && ReadLastByte(stream) != (byte)'\n' ? Environment.NewLine : "" |
| 124 | local-declaration | 지역 변수를 선언합니다: var prefix = originalLength > 0 && ReadLastByte(stream) != (byte)'\n' ? Environment.NewLine : ""; |
| 124 | variable-initializer | 변수의 초기값을 지정합니다: prefix = originalLength > 0 && ReadLastByte(stream) != (byte)'\n' ? Environment.NewLine : "" |
| 127 | assignment | 값을 대상에 대입합니다: stream.Position = originalLength |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CsvWriteEncoding.GetBytes(prefix + line + Environment.NewLine) |
| 128 | local-declaration | 지역 변수를 선언합니다: var bytes = CsvWriteEncoding.GetBytes(prefix + line + Environment.NewLine); |
| 128 | variable-initializer | 변수의 초기값을 지정합니다: bytes = CsvWriteEncoding.GetBytes(prefix + line + Environment.NewLine) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stream.Write(bytes, 0, bytes.Length) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stream.Flush(flushToDisk: true) |
| 132 | catch | 지정 예외를 처리합니다: catch  |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stream.SetLength(originalLength) |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stream.Flush(flushToDisk: true) |
| 136 | throw | 예외를 발생/전달합니다: throw; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Append"]
 N0["L101 if"]
 M -->|포함| N0
 N1["L109 if"]
 M -->|포함| N1
 N2["L122 try"]
 M -->|포함| N2
 N3["L132 catch"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadLastByte` · L140–145

[Drilling.File/Parser/CCsvParser.cs:140–145](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L140-L145)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | byte Drilling.File.Parser.CCsvParser.ReadLastByte(System.IO.FileStream) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | byte |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| stream | System.IO.FileStream | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Parser/CCsvParser.cs:124–124](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L124-L124) | ReadLastByte | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 143 | stream.ReadByte | resolved · 동적 구현 선택 가능 | int System.IO.FileStream.ReadByte() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 142 | assignment | 값을 대상에 대입합니다: stream.Position = stream.Length - 1 |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stream.ReadByte() |
| 143 | local-declaration | 지역 변수를 선언합니다: var value = stream.ReadByte(); |
| 143 | variable-initializer | 변수의 초기값을 지정합니다: value = stream.ReadByte() |
| 144 | conditional-expression | 조건에 따라 결과식을 선택합니다: value < 0 ? (byte)0 : (byte)value |
| 144 | return | 호출자에게 값 또는 제어를 반환합니다: return value < 0 ? (byte)0 : (byte)value; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadLines` · L147–155

[Drilling.File/Parser/CCsvParser.cs:147–155](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L147-L155)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.File.Parser.CCsvParser.ReadLines(string) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/JHMI/CConfigStructureFile.cs:259–259](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L259-L259) | CCsvParser.ReadLines | False |
| [Drilling.File/JHMI/CJhmiRecipeFile.cs:898–898](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CJhmiRecipeFile.cs#L898-L898) | CCsvParser.ReadLines | False |
| [Drilling.File/JHMI/CJhmiRecipeFile.cs:1431–1431](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CJhmiRecipeFile.cs#L1431-L1431) | CCsvParser.ReadLines | False |
| [Drilling.File/Parser/CCsvParser.cs:22–22](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L22-L22) | ReadLines | False |
| [Drilling.File/Parser/CCsvParser.cs:260–260](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L260-L260) | ReadLines | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 149 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 154 | SplitLines | resolved | string[] Drilling.File.Parser.CCsvParser.SplitLines(string) · Drilling.File/Parser/CCsvParser.cs:536 |
| 154 | ReadCsvText | resolved | string Drilling.File.Parser.CCsvParser.ReadCsvText(string) · Drilling.File/Parser/CCsvParser.cs:508 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(path) |
| 149 | if | 조건에 따라 분기합니다: if (!System.IO.File.Exists(path)) |
| 151 | return | 호출자에게 값 또는 제어를 반환합니다: return[]; |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SplitLines(ReadCsvText(path)) |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadCsvText(path) |
| 154 | return | 호출자에게 값 또는 제어를 반환합니다: return SplitLines(ReadCsvText(path)); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadLines"]
 N0["L149 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `WriteLines` · L157–166

[Drilling.File/Parser/CCsvParser.cs:157–166](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L157-L166)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Parser.CCsvParser.WriteLines(string, System.Collections.Generic.IEnumerable<string>) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string | None | False /  |
| lines | System.Collections.Generic.IEnumerable<string> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/JHMI/CJhmiRecipeFile.cs:228–228](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CJhmiRecipeFile.cs#L228-L228) | CCsvParser.WriteLines | False |
| [Drilling.File/JHMI/CJhmiRecipeFile.cs:347–347](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CJhmiRecipeFile.cs#L347-L347) | CCsvParser.WriteLines | False |
| [Drilling.File/Parser/CCsvParser.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L93-L93) | WriteLines | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 159 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |
| 160 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 162 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 165 | System.IO.File.WriteAllLines | resolved | void System.IO.File.WriteAllLines(string, System.Collections.Generic.IEnumerable<string>, System.Text.Encoding) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(path) |
| 159 | local-declaration | 지역 변수를 선언합니다: var directory = Path.GetDirectoryName(path); |
| 159 | variable-initializer | 변수의 초기값을 지정합니다: directory = Path.GetDirectoryName(path) |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(directory) |
| 160 | if | 조건에 따라 분기합니다: if (!string.IsNullOrWhiteSpace(directory)) |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(directory) |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllLines(path, lines, CsvWriteEncoding) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["WriteLines"]
 N0["L160 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Get` · L168–171

[Drilling.File/Parser/CCsvParser.cs:168–171](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L168-L171)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Parser.CCsvParser.Get(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| row | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| key | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/JHMI/CAlarmListFile.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CAlarmListFile.cs#L21-L21) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CAlarmListFile.cs:28–28](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CAlarmListFile.cs#L28-L28) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CAlarmListFile.cs:29–29](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CAlarmListFile.cs#L29-L29) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CAlarmListFile.cs:29–29](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CAlarmListFile.cs#L29-L29) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CAlarmListFile.cs:29–29](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CAlarmListFile.cs#L29-L29) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CBETFile.cs:40–40](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CBETFile.cs#L40-L40) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CBETFile.cs:45–45](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CBETFile.cs#L45-L45) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CBETFile.cs:45–45](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CBETFile.cs#L45-L45) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CBETFile.cs:45–45](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CBETFile.cs#L45-L45) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CBETFile.cs:45–45](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CBETFile.cs#L45-L45) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CConfigStructureFile.cs:298–298](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L298-L298) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CConfigStructureFile.cs:298–298](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L298-L298) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CConfigStructureFile.cs:308–308](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L308-L308) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CConfigStructureFile.cs:318–318](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L318-L318) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CConfigStructureFile.cs:328–328](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L328-L328) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CConfigStructureFile.cs:328–328](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L328-L328) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CConfigStructureFile.cs:338–338](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L338-L338) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CConfigStructureFile.cs:348–348](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L348-L348) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CConfigStructureFile.cs:358–358](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L358-L358) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CConfigStructureFile.cs:391–391](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L391-L391) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CInterfaceFile.cs:116–116](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CInterfaceFile.cs#L116-L116) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CJhmiRecipeFile.cs:862–862](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CJhmiRecipeFile.cs#L862-L862) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CJhmiRecipeFile.cs:863–863](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CJhmiRecipeFile.cs#L863-L863) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CJhmiRecipeFile.cs:864–864](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CJhmiRecipeFile.cs#L864-L864) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CJhmiRecipeFile.cs:865–865](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CJhmiRecipeFile.cs#L865-L865) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CJhmiRecipeFile.cs:865–865](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CJhmiRecipeFile.cs#L865-L865) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CJhmiRecipeFile.cs:866–866](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CJhmiRecipeFile.cs#L866-L866) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CJhmiRecipeFile.cs:866–866](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CJhmiRecipeFile.cs#L866-L866) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CJhmiRecipeFile.cs:867–867](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CJhmiRecipeFile.cs#L867-L867) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CJhmiRecipeFile.cs:868–868](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CJhmiRecipeFile.cs#L868-L868) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CJhmiRecipeFile.cs:869–869](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CJhmiRecipeFile.cs#L869-L869) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CJhmiRecipeFile.cs:870–870](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CJhmiRecipeFile.cs#L870-L870) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CJhmiRecipeFile.cs:871–871](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CJhmiRecipeFile.cs#L871-L871) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CJhmiRecipeFile.cs:872–872](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CJhmiRecipeFile.cs#L872-L872) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CJhmiRecipeFile.cs:873–873](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CJhmiRecipeFile.cs#L873-L873) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CJhmiRecipeFile.cs:874–874](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CJhmiRecipeFile.cs#L874-L874) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CJhmiRecipeFile.cs:875–875](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CJhmiRecipeFile.cs#L875-L875) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CJhmiRecipeFile.cs:876–876](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CJhmiRecipeFile.cs#L876-L876) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CJhmiRecipeFile.cs:877–877](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CJhmiRecipeFile.cs#L877-L877) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CManualScanFile.cs:56–56](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CManualScanFile.cs#L56-L56) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CManualScanFile.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CManualScanFile.cs#L61-L61) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CManualScanFile.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CManualScanFile.cs#L66-L66) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CManualScanFile.cs:202–202](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CManualScanFile.cs#L202-L202) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CManualScanFile.cs:204–204](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CManualScanFile.cs#L204-L204) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CManualScanFile.cs:207–207](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CManualScanFile.cs#L207-L207) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CManualScanFile.cs:208–208](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CManualScanFile.cs#L208-L208) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CManualScanFile.cs:210–210](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CManualScanFile.cs#L210-L210) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CManualScanFile.cs:211–211](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CManualScanFile.cs#L211-L211) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CManualScanFile.cs:212–212](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CManualScanFile.cs#L212-L212) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CManualScanFile.cs:213–213](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CManualScanFile.cs#L213-L213) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CManualScanFile.cs:214–214](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CManualScanFile.cs#L214-L214) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CManualScanFile.cs:215–215](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CManualScanFile.cs#L215-L215) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CManualScanFile.cs:216–216](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CManualScanFile.cs#L216-L216) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CManualScanFile.cs:259–259](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CManualScanFile.cs#L259-L259) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CManualScanFile.cs:264–264](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CManualScanFile.cs#L264-L264) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CManualScanFile.cs:269–269](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CManualScanFile.cs#L269-L269) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CSettingFile.cs:158–158](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CSettingFile.cs#L158-L158) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CSettingFile.cs:159–159](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CSettingFile.cs#L159-L159) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CSettingFile.cs:160–160](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CSettingFile.cs#L160-L160) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CSettingFile.cs:161–161](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CSettingFile.cs#L161-L161) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CSettingFile.cs:173–173](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CSettingFile.cs#L173-L173) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CSettingFile.cs:189–189](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CSettingFile.cs#L189-L189) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CSettingFile.cs:190–190](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CSettingFile.cs#L190-L190) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CSettingFile.cs:191–191](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CSettingFile.cs#L191-L191) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CSettingFile.cs:193–193](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CSettingFile.cs#L193-L193) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CSettingFile.cs:194–194](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CSettingFile.cs#L194-L194) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CSettingFile.cs:195–195](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CSettingFile.cs#L195-L195) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CSettingFile.cs:196–196](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CSettingFile.cs#L196-L196) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CSettingFile.cs:402–402](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CSettingFile.cs#L402-L402) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CSettingFile.cs:402–402](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CSettingFile.cs#L402-L402) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CSettingFile.cs:407–407](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CSettingFile.cs#L407-L407) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CSettingFile.cs:407–407](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CSettingFile.cs#L407-L407) | CCsvParser.Get | False |
| [Drilling.File/JHMI/CSettingFile.cs:417–417](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CSettingFile.cs#L417-L417) | CCsvParser.Get | False |
| [Drilling.File/Parser/CCsvParser.cs:86–86](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L86-L86) | Get | False |
| [Drilling.File/Parser/CCsvParser.cs:114–114](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L114-L114) | Get | False |
| [Drilling.File/Parser/CCsvParser.cs:177–177](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L177-L177) | Get | False |
| [Drilling.File/PowerTable/CPowerTableFile.cs:148–148](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerTableFile.cs#L148-L148) | CCsvParser.Get | False |
| [Drilling.File/Product/CProductFile.cs:29–29](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Product/CProductFile.cs#L29-L29) | CCsvParser.Get | False |
| [Drilling.File/Product/CProductFile.cs:333–333](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Product/CProductFile.cs#L333-L333) | CCsvParser.Get | False |
| [Drilling.File/Product/CProductFile.cs:338–338](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Product/CProductFile.cs#L338-L338) | CCsvParser.Get | False |
| [Drilling.File/Product/CProductFile.cs:343–343](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Product/CProductFile.cs#L343-L343) | CCsvParser.Get | False |
| [Drilling.File/Product/CProductFile.cs:353–353](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Product/CProductFile.cs#L353-L353) | CCsvParser.Get | False |
| [Drilling.File/Product/CProductFile.cs:435–435](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Product/CProductFile.cs#L435-L435) | CCsvParser.Get | False |
| [Drilling.File/Product/CProductFile.cs:443–443](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Product/CProductFile.cs#L443-L443) | CCsvParser.Get | False |
| [Drilling.File/Product/CProductFile.cs:444–444](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Product/CProductFile.cs#L444-L444) | CCsvParser.Get | False |
| [Drilling.File/Product/CProductFile.cs:445–445](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Product/CProductFile.cs#L445-L445) | CCsvParser.Get | False |
| [Drilling.File/Product/CProductFile.cs:446–446](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Product/CProductFile.cs#L446-L446) | CCsvParser.Get | False |
| [Drilling.File/Product/CProductFile.cs:447–447](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Product/CProductFile.cs#L447-L447) | CCsvParser.Get | False |
| [Drilling.File/Product/CProductFile.cs:448–448](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Product/CProductFile.cs#L448-L448) | CCsvParser.Get | False |
| [Drilling.File/Product/CProductFile.cs:449–449](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Product/CProductFile.cs#L449-L449) | CCsvParser.Get | False |
| [Drilling.File/ReviewResult/CReviewResultFile.cs:99–99](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewResult/CReviewResultFile.cs#L99-L99) | CCsvParser.Get | False |
| [Drilling.File/ReviewResult/CReviewResultFile.cs:100–100](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewResult/CReviewResultFile.cs#L100-L100) | CCsvParser.Get | False |
| [Drilling.File/ReviewResult/CReviewResultFile.cs:103–103](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewResult/CReviewResultFile.cs#L103-L103) | CCsvParser.Get | False |
| [Drilling.File/ReviewResult/CReviewResultFile.cs:104–104](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewResult/CReviewResultFile.cs#L104-L104) | CCsvParser.Get | False |
| [Drilling.File/ReviewResult/CReviewResultFile.cs:106–106](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewResult/CReviewResultFile.cs#L106-L106) | CCsvParser.Get | False |
| [Drilling.File/ReviewResult/CReviewResultFile.cs:527–527](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewResult/CReviewResultFile.cs#L527-L527) | CCsvParser.Get | False |
| [Drilling.File/ReviewResult/CReviewResultFile.cs:563–563](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewResult/CReviewResultFile.cs#L563-L563) | CCsvParser.Get | False |
| [Drilling.File/ReviewResult/CReviewResultFile.cs:588–588](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewResult/CReviewResultFile.cs#L588-L588) | CCsvParser.Get | False |
| [Drilling.File/ReviewResult/CReviewResultFile.cs:589–589](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewResult/CReviewResultFile.cs#L589-L589) | CCsvParser.Get | False |
| [Drilling.File/ReviewResult/CReviewResultFile.cs:590–590](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewResult/CReviewResultFile.cs#L590-L590) | CCsvParser.Get | False |
| [Drilling.File/ReviewResult/CReviewResultFile.cs:592–592](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewResult/CReviewResultFile.cs#L592-L592) | CCsvParser.Get | False |
| [Drilling.File/ReviewResult/CReviewResultFile.cs:703–703](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewResult/CReviewResultFile.cs#L703-L703) | CCsvParser.Get | False |
| [Drilling.File/ReviewResult/CReviewResultFile.cs:710–710](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewResult/CReviewResultFile.cs#L710-L710) | CCsvParser.Get | False |
| [Drilling.File/ReviewResult/CReviewResultFile.cs:752–752](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewResult/CReviewResultFile.cs#L752-L752) | CCsvParser.Get | False |
| [Drilling.File/ReviewResult/CReviewResultFile.cs:790–790](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewResult/CReviewResultFile.cs#L790-L790) | CCsvParser.Get | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 170 | row.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.TryGetValue(string, out string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.TryGetValue(key, out var value) |
| 170 | conditional-expression | 조건에 따라 결과식을 선택합니다: row.TryGetValue(key, out var value) ? value : string.Empty |
| 170 | return | 호출자에게 값 또는 제어를 반환합니다: return row.TryGetValue(key, out var value) ? value : string.Empty; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetFirst` · L173–185

[Drilling.File/Parser/CCsvParser.cs:173–185](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L173-L185)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Parser.CCsvParser.GetFirst(System.Collections.Generic.IReadOnlyDictionary<string, string>, params string[]) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| row | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| names | string[] | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/JHMI/CMelsecMapFile.cs:241–241](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CMelsecMapFile.cs#L241-L241) | CCsvParser.GetFirst | False |
| [Drilling.File/JHMI/CMotorFile.cs:255–255](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CMotorFile.cs#L255-L255) | CCsvParser.GetFirst | False |
| [Drilling.File/Parser/CCsvParser.cs:189–189](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L189-L189) | GetFirst | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 177 | Get | resolved | string Drilling.File.Parser.CCsvParser.Get(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) · Drilling.File/Parser/CCsvParser.cs:168 |
| 178 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 180 | value.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 175 | foreach | 컬렉션 요소를 순회합니다: foreach (var name in names) |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Get(row, name) |
| 177 | local-declaration | 지역 변수를 선언합니다: var value = Get(row, name); |
| 177 | variable-initializer | 변수의 초기값을 지정합니다: value = Get(row, name) |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(value) |
| 178 | if | 조건에 따라 분기합니다: if (!string.IsNullOrWhiteSpace(value)) |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim() |
| 180 | return | 호출자에게 값 또는 제어를 반환합니다: return value.Trim(); |
| 184 | return | 호출자에게 값 또는 제어를 반환합니다: return ""; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetFirst"]
 N0["L175 foreach"]
 M -->|포함| N0
 N1["L178 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RequireText` · L187–196

[Drilling.File/Parser/CCsvParser.cs:187–196](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L187-L196)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Parser.CCsvParser.RequireText(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, int, params string[]) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| row | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| tableName | string | None | False /  |
| rowNo | int | None | False /  |
| names | string[] | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/JHMI/CAlarmListFile.cs:22–22](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CAlarmListFile.cs#L22-L22) | CCsvParser.RequireText | False |
| [Drilling.File/JHMI/CAlarmListFile.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CAlarmListFile.cs#L23-L23) | CCsvParser.RequireText | False |
| [Drilling.File/JHMI/CInterfaceFile.cs:421–421](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CInterfaceFile.cs#L421-L421) | CCsvParser.RequireText | False |
| [Drilling.File/JHMI/CMelsecMapFile.cs:236–236](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CMelsecMapFile.cs#L236-L236) | CCsvParser.RequireText | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:740–744](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L740-L744) | CCsvParser.RequireText | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:745–749](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L745-L749) | CCsvParser.RequireText | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:757–761](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L757-L761) | CCsvParser.RequireText | False |
| [Drilling.File/ReviewResult/CReviewResultFile.cs:555–555](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewResult/CReviewResultFile.cs#L555-L555) | CCsvParser.RequireText | False |
| [Drilling.File/ReviewResult/CReviewResultFile.cs:561–561](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewResult/CReviewResultFile.cs#L561-L561) | CCsvParser.RequireText | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 189 | GetFirst | resolved | string Drilling.File.Parser.CCsvParser.GetFirst(System.Collections.Generic.IReadOnlyDictionary<string, string>, params string[]) · Drilling.File/Parser/CCsvParser.cs:173 |
| 190 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 192 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetFirst(row, names) |
| 189 | local-declaration | 지역 변수를 선언합니다: var value = GetFirst(row, names); |
| 189 | variable-initializer | 변수의 초기값을 지정합니다: value = GetFirst(row, names) |
| 190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(value) |
| 190 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(value)) |
| 192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"{tableName} validation failed. Row {rowNo} / {names[0]} cannot be empty.") |
| 192 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"{tableName} validation failed. Row {rowNo} / {names[0]} cannot be empty."); |
| 195 | return | 호출자에게 값 또는 제어를 반환합니다: return value; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RequireText"]
 N0["L190 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadInt` · L198–206

[Drilling.File/Parser/CCsvParser.cs:198–206](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L198-L206)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.File.Parser.CCsvParser.ReadInt(string, string, int, string, int) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |
| tableName | string | None | False /  |
| rowNo | int | None | False /  |
| fieldName | string | None | False /  |
| defaultValue | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/JHMI/CMelsecMapFile.cs:251–251](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CMelsecMapFile.cs#L251-L251) | CCsvParser.ReadInt | False |
| [Drilling.File/JHMI/CMotorFile.cs:271–271](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CMotorFile.cs#L271-L271) | CCsvParser.ReadInt | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 200 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 205 | int.TryParse | resolved | bool int.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out int) |
| 205 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(value) |
| 200 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(value)) |
| 202 | return | 호출자에게 값 또는 제어를 반환합니다: return defaultValue; |
| 205 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(value, NumberStyles.Integer, CultureInfo.InvariantCulture, out var result) |
| 205 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"{tableName} validation failed. Row {rowNo} / {fieldName} must be integer: {value}") |
| 205 | conditional-expression | 조건에 따라 결과식을 선택합니다: int.TryParse(value, NumberStyles.Integer, CultureInfo.InvariantCulture, out var result) ? result : throw new InvalidDataException($"{tableName} validation failed. Row {rowNo} / {fieldName} must be integer: {value}") |
| 205 | return | 호출자에게 값 또는 제어를 반환합니다: return int.TryParse(value, NumberStyles.Integer, CultureInfo.InvariantCulture, out var result) ? result : throw new InvalidDataException($"{tableName} validation failed. Row {rowNo} / {fieldName} must be integer: {value}"); |
| 205 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"{tableName} validation failed. Row {rowNo} / {fieldName} must be integer: {value}") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadInt"]
 N0["L200 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadRequiredInt` · L208–217

[Drilling.File/Parser/CCsvParser.cs:208–217](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L208-L217)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.File.Parser.CCsvParser.ReadRequiredInt(string, string, int, string, bool) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |
| tableName | string | None | False /  |
| rowNo | int | None | False /  |
| fieldName | string | None | False /  |
| allowNegative | bool | None | True / false |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/JHMI/CAlarmListFile.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CAlarmListFile.cs#L21-L21) | CCsvParser.ReadRequiredInt | False |
| [Drilling.File/JHMI/CInterfaceFile.cs:431–431](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CInterfaceFile.cs#L431-L431) | CCsvParser.ReadRequiredInt | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1016–1016](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L1016-L1016) | CCsvParser.ReadRequiredInt | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 210 | int.TryParse | resolved | bool int.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out int) |
| 213 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(value, NumberStyles.Integer, CultureInfo.InvariantCulture, out var result) |
| 210 | if | 조건에 따라 분기합니다: if (!int.TryParse(value, NumberStyles.Integer, CultureInfo.InvariantCulture, out var result) &#124;&#124; (!allowNegative && result < 0)) |
| 212 | conditional-expression | 조건에 따라 결과식을 선택합니다: allowNegative ? "" : " non-negative" |
| 212 | local-declaration | 지역 변수를 선언합니다: var signText = allowNegative ? "" : " non-negative"; |
| 212 | variable-initializer | 변수의 초기값을 지정합니다: signText = allowNegative ? "" : " non-negative" |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"{tableName} validation failed. Row {rowNo} / {fieldName} must be a{signText} integer.") |
| 213 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"{tableName} validation failed. Row {rowNo} / {fieldName} must be a{signText} integer."); |
| 216 | return | 호출자에게 값 또는 제어를 반환합니다: return result; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadRequiredInt"]
 N0["L210 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadDouble` · L219–227

[Drilling.File/Parser/CCsvParser.cs:219–227](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L219-L227)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.File.Parser.CCsvParser.ReadDouble(string, string, int, string, double) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |
| tableName | string | None | False /  |
| rowNo | int | None | False /  |
| fieldName | string | None | False /  |
| defaultValue | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/JHMI/CMelsecMapFile.cs:256–256](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CMelsecMapFile.cs#L256-L256) | CCsvParser.ReadDouble | False |
| [Drilling.File/JHMI/CMotorFile.cs:276–276](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CMotorFile.cs#L276-L276) | CCsvParser.ReadDouble | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 221 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 226 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 226 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(value) |
| 221 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(value)) |
| 223 | return | 호출자에게 값 또는 제어를 반환합니다: return defaultValue; |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out var result) |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"{tableName} validation failed. Row {rowNo} / {fieldName} must be number: {value}") |
| 226 | conditional-expression | 조건에 따라 결과식을 선택합니다: double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out var result) ? result : throw new InvalidDataException($"{tableName} validation failed. Row {rowNo} / {fieldName} must be number: {value}") |
| 226 | return | 호출자에게 값 또는 제어를 반환합니다: return double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out var result) ? result : throw new InvalidDataException($"{tableName} validation failed. Row {rowNo} / {fieldName} must be number: {value}"); |
| 226 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"{tableName} validation failed. Row {rowNo} / {fieldName} must be number: {value}") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadDouble"]
 N0["L221 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadBool` · L229–242

[Drilling.File/Parser/CCsvParser.cs:229–242](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L229-L242)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.File.Parser.CCsvParser.ReadBool(string, bool) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |
| defaultValue | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/JHMI/CMelsecMapFile.cs:246–246](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CMelsecMapFile.cs#L246-L246) | CCsvParser.ReadBool | False |
| [Drilling.File/JHMI/CMotorFile.cs:266–266](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CMotorFile.cs#L266-L266) | CCsvParser.ReadBool | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 231 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 236 | NormalizeHeader | resolved | string Drilling.File.Parser.CCsvParser.NormalizeHeader(string) · Drilling.File/Parser/CCsvParser.cs:503 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 231 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(value) |
| 231 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(value)) |
| 233 | return | 호출자에게 값 또는 제어를 반환합니다: return defaultValue; |
| 236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeHeader(value) |
| 236 | return | 호출자에게 값 또는 제어를 반환합니다: return NormalizeHeader(value) switch { "1" or "TRUE" or "ON" or "YES" or "USE" or "Y" => true, "0" or "FALSE" or "OFF" or "NO" or "NOTUSE" or "N" => false, _ => defaultValue }; |
| 236 | switch-expression | 값별 결과식을 선택합니다: NormalizeHeader(value) switch { "1" or "TRUE" or "ON" or "YES" or "USE" or "Y" => true, "0" or "FALSE" or "OFF" or "NO" or "NOTUSE" or "N" => false, _ => defaultValue } |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadBool"]
 N0["L231 if"]
 M -->|포함| N0
 N1["L236 switch-expression"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadRequiredBool` · L244–251

[Drilling.File/Parser/CCsvParser.cs:244–251](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L244-L251)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.File.Parser.CCsvParser.ReadRequiredBool(string, string, int, string) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |
| tableName | string | None | False /  |
| rowNo | int | None | False /  |
| fieldName | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/JHMI/CInterfaceFile.cs:426–426](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CInterfaceFile.cs#L426-L426) | CCsvParser.ReadRequiredBool | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 246 | NormalizeHeader | resolved | string Drilling.File.Parser.CCsvParser.NormalizeHeader(string) · Drilling.File/Parser/CCsvParser.cs:503 |
| 250 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeHeader(value) |
| 246 | return | 호출자에게 값 또는 제어를 반환합니다: return NormalizeHeader(value) switch { "1" or "TRUE" or "ON" or "YES" or "USE" or "Y" or "SIMUL" or "SIMULATION" or "SIM" => true, "0" or "FALSE" or "OFF" or "NO" or "NOTUSE" or "N" or "ONLINE" or "LIVE" or "REAL" => false, _ => t |
| 246 | switch-expression | 값별 결과식을 선택합니다: NormalizeHeader(value) switch { "1" or "TRUE" or "ON" or "YES" or "USE" or "Y" or "SIMUL" or "SIMULATION" or "SIM" => true, "0" or "FALSE" or "OFF" or "NO" or "NOTUSE" or "N" or "ONLINE" or "LIVE" or "REAL" => false, _ => throw ne |
| 250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"{tableName} validation failed. Row {rowNo} / {fieldName} must be 1/0 or ON/OFF.") |
| 250 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"{tableName} validation failed. Row {rowNo} / {fieldName} must be 1/0 or ON/OFF.") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadRequiredBool"]
 N0["L246 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadHeaders` · L253–278

[Drilling.File/Parser/CCsvParser.cs:253–278](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L253-L278)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.File.Parser.CCsvParser.ReadHeaders(string) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Parser/CCsvParser.cs:287–287](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L287-L287) | ReadHeaders | False |
| [Drilling.File/ReviewResult/CReviewResultFile.cs:234–234](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewResult/CReviewResultFile.cs#L234-L234) | CCsvParser.ReadHeaders | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 255 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 260 | ReadLines(path).FirstOrDefault | resolved | string? System.Collections.Generic.IEnumerable<string>.FirstOrDefault<string>() |
| 260 | ReadLines | resolved | System.Collections.Generic.IReadOnlyList<string> Drilling.File.Parser.CCsvParser.ReadLines(string) · Drilling.File/Parser/CCsvParser.cs:147 |
| 271 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 271 | ParseLine(firstLine, path, 1).Select(SelectItem).Where(ShouldIncludeItem).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 271 | ParseLine(firstLine, path, 1).Select(SelectItem).Where | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Where<string>(System.Func<string, bool>) |
| 271 | ParseLine(firstLine, path, 1).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Select<string, string>(System.Func<string, string>) |
| 271 | ParseLine | resolved | System.Collections.Generic.List<string> Drilling.File.Parser.CCsvParser.ParseLine(string, string, int) · Drilling.File/Parser/CCsvParser.cs:428 |
| 274 | ValidateHeaders | resolved | void Drilling.File.Parser.CCsvParser.ValidateHeaders(string, System.Collections.Generic.IReadOnlyList<string>) · Drilling.File/Parser/CCsvParser.cs:468 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 255 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(path) |
| 255 | if | 조건에 따라 분기합니다: if (!System.IO.File.Exists(path)) |
| 257 | return | 호출자에게 값 또는 제어를 반환합니다: return[]; |
| 260 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadLines(path).FirstOrDefault() |
| 260 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadLines(path) |
| 260 | local-declaration | 지역 변수를 선언합니다: var firstLine = ReadLines(path).FirstOrDefault(); |
| 260 | variable-initializer | 변수의 초기값을 지정합니다: firstLine = ReadLines(path).FirstOrDefault() |
| 271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(firstLine) |
| 271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ParseLine(firstLine, path, 1).Select(SelectItem).Where(ShouldIncludeItem).ToArray() |
| 271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ParseLine(firstLine, path, 1).Select(SelectItem).Where(ShouldIncludeItem) |
| 271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ParseLine(firstLine, path, 1).Select(SelectItem) |
| 271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ParseLine(firstLine, path, 1) |
| 271 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(firstLine) ? [] : ParseLine(firstLine, path, 1).Select(SelectItem).Where(ShouldIncludeItem).ToArray() |
| 271 | local-declaration | 지역 변수를 선언합니다: var headers = string.IsNullOrWhiteSpace(firstLine) ? [] : ParseLine(firstLine, path, 1).Select(SelectItem).Where(ShouldIncludeItem).ToArray(); |
| 271 | variable-initializer | 변수의 초기값을 지정합니다: headers = string.IsNullOrWhiteSpace(firstLine) ? [] : ParseLine(firstLine, path, 1).Select(SelectItem).Where(ShouldIncludeItem).ToArray() |
| 272 | if | 조건에 따라 분기합니다: if (headers.Length > 0) |
| 274 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateHeaders(path, headers) |
| 277 | return | 호출자에게 값 또는 제어를 반환합니다: return headers; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadHeaders"]
 N0["L255 if"]
 M -->|포함| N0
 N1["L272 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectItem` · L261–264

[Drilling.File/Parser/CCsvParser.cs:261–264](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L261-L264)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectItem(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| header | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 263 | header.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: header.Trim() |
| 263 | return | 호출자에게 값 또는 제어를 반환합니다: return header.Trim(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ShouldIncludeItem` · L266–269

[Drilling.File/Parser/CCsvParser.cs:266–269](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L266-L269)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool ShouldIncludeItem(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| header | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 268 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(header) |
| 268 | return | 호출자에게 값 또는 제어를 반환합니다: return !string.IsNullOrWhiteSpace(header); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValidateRequiredHeaders` · L280–288

[Drilling.File/Parser/CCsvParser.cs:280–288](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L280-L288)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Parser.CCsvParser.ValidateRequiredHeaders(string, string, System.Collections.Generic.IEnumerable<System.Collections.Generic.IEnumerable<string>>) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string | None | False /  |
| tableName | string | None | False /  |
| requiredHeaderGroups | System.Collections.Generic.IEnumerable<System.Collections.Generic.IEnumerable<string>> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/JHMI/CAlarmListFile.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CAlarmListFile.cs#L14-L14) | CCsvParser.ValidateRequiredHeaders | False |
| [Drilling.File/JHMI/CConfigStructureFile.cs:133–133](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L133-L133) | CCsvParser.ValidateRequiredHeaders | False |
| [Drilling.File/JHMI/CConfigStructureFile.cs:154–154](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L154-L154) | CCsvParser.ValidateRequiredHeaders | False |
| [Drilling.File/JHMI/CConfigStructureFile.cs:212–212](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CConfigStructureFile.cs#L212-L212) | CCsvParser.ValidateRequiredHeaders | False |
| [Drilling.File/JHMI/CInterfaceFile.cs:83–83](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CInterfaceFile.cs#L83-L83) | CCsvParser.ValidateRequiredHeaders | False |
| [Drilling.File/JHMI/CJhmiRecipeFile.cs:858–858](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CJhmiRecipeFile.cs#L858-L858) | CCsvParser.ValidateRequiredHeaders | False |
| [Drilling.File/JHMI/CMelsecMapFile.cs:34–34](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CMelsecMapFile.cs#L34-L34) | CCsvParser.ValidateRequiredHeaders | False |
| [Drilling.File/JHMI/CMotorFile.cs:59–59](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CMotorFile.cs#L59-L59) | CCsvParser.ValidateRequiredHeaders | False |
| [Drilling.File/JHMI/CSettingFile.cs:155–155](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CSettingFile.cs#L155-L155) | CCsvParser.ValidateRequiredHeaders | False |
| [Drilling.File/JHMI/CSettingFile.cs:397–397](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CSettingFile.cs#L397-L397) | CCsvParser.ValidateRequiredHeaders | False |
| [Drilling.File/PowerTable/CPowerTableFile.cs:89–89](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerTableFile.cs#L89-L89) | CCsvParser.ValidateRequiredHeaders | False |
| [Drilling.File/PowerTable/CPowerTableFile.cs:236–236](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/PowerTable/CPowerTableFile.cs#L236-L236) | CCsvParser.ValidateRequiredHeaders | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:728–731](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L728-L731) | CCsvParser.ValidateRequiredHeaders | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 282 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 284 | new FileNotFoundException | resolved | System.IO.FileNotFoundException.FileNotFoundException(string?, string?) |
| 287 | CheckRequiredHeaders | resolved | void Drilling.File.Parser.CCsvParser.CheckRequiredHeaders(System.Collections.Generic.IReadOnlyList<string>, string, System.Collections.Generic.IEnumerable<System.Collections.Generic.IEnumerable<string>>) · Drilling.File/Parser/CCsvParser.cs:290 |
| 287 | ReadHeaders | resolved | System.Collections.Generic.IReadOnlyList<string> Drilling.File.Parser.CCsvParser.ReadHeaders(string) · Drilling.File/Parser/CCsvParser.cs:253 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 282 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(path) |
| 282 | if | 조건에 따라 분기합니다: if (!System.IO.File.Exists(path)) |
| 284 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FileNotFoundException($"{tableName} file not found.", path) |
| 284 | throw | 예외를 발생/전달합니다: throw new FileNotFoundException($"{tableName} file not found.", path); |
| 287 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckRequiredHeaders(ReadHeaders(path), tableName, requiredHeaderGroups) |
| 287 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadHeaders(path) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ValidateRequiredHeaders"]
 N0["L282 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CheckRequiredHeaders` · L290–334

[Drilling.File/Parser/CCsvParser.cs:290–334](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L290-L334)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Parser.CCsvParser.CheckRequiredHeaders(System.Collections.Generic.IReadOnlyList<string>, string, System.Collections.Generic.IEnumerable<System.Collections.Generic.IEnumerable<string>>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| headers | System.Collections.Generic.IReadOnlyList<string> | None | False /  |
| tableName | string | None | False /  |
| requiredHeaderGroups | System.Collections.Generic.IEnumerable<System.Collections.Generic.IEnumerable<string>> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Parser/CCsvParser.cs:287–287](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L287-L287) | CheckRequiredHeaders | False |
| [Drilling.File/Parser/CCsvParser.cs:361–361](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L361-L361) | CheckRequiredHeaders | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 295 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 298 | headers.Select(NormalizeHeader).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 298 | headers.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Select<string, string>(System.Func<string, string>) |
| 329 | requiredHeaderGroups.Select(SelectValue).Where(MatchesLength).Select(SelectString).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 329 | requiredHeaderGroups.Select(SelectValue).Where(MatchesLength).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string[]>.Select<string[], string>(System.Func<string[], string>) |
| 329 | requiredHeaderGroups.Select(SelectValue).Where | resolved | System.Collections.Generic.IEnumerable<string[]> System.Collections.Generic.IEnumerable<string[]>.Where<string[]>(System.Func<string[], bool>) |
| 329 | requiredHeaderGroups.Select | resolved | System.Collections.Generic.IEnumerable<string[]> System.Collections.Generic.IEnumerable<System.Collections.Generic.IEnumerable<string>>.Select<System.Collections.Generic.IEnumerable<string>, string[]>(System.Func<System.Collections.Generic.IEnumerable<string>, string[]>) |
| 332 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 332 | string.Join | resolved | string string.Join(string?, params string?[]) |
| 332 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 293 | if | 조건에 따라 분기합니다: if (headers.Count == 0) |
| 295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"{tableName} validation failed. Header row is empty.") |
| 295 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"{tableName} validation failed. Header row is empty."); |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headers.Select(NormalizeHeader).ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headers.Select(NormalizeHeader) |
| 298 | local-declaration | 지역 변수를 선언합니다: var headerSet = headers.Select(NormalizeHeader).ToHashSet(StringComparer.OrdinalIgnoreCase); |
| 298 | variable-initializer | 변수의 초기값을 지정합니다: headerSet = headers.Select(NormalizeHeader).ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 329 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requiredHeaderGroups.Select(SelectValue).Where(MatchesLength).Select(SelectString).ToArray() |
| 329 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requiredHeaderGroups.Select(SelectValue).Where(MatchesLength).Select(SelectString) |
| 329 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requiredHeaderGroups.Select(SelectValue).Where(MatchesLength) |
| 329 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: requiredHeaderGroups.Select(SelectValue) |
| 329 | local-declaration | 지역 변수를 선언합니다: var missing = requiredHeaderGroups.Select(SelectValue).Where(MatchesLength).Select(SelectString).ToArray(); |
| 329 | variable-initializer | 변수의 초기값을 지정합니다: missing = requiredHeaderGroups.Select(SelectValue).Where(MatchesLength).Select(SelectString).ToArray() |
| 330 | if | 조건에 따라 분기합니다: if (missing.Length > 0) |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"{tableName} validation failed. Missing column(s): {string.Join(", ", missing)}. " + $"Available: {string.Join(", ", headers)}") |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(", ", missing) |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(", ", headers) |
| 332 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"{tableName} validation failed. Missing column(s): {string.Join(", ", missing)}. " + $"Available: {string.Join(", ", headers)}"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CheckRequiredHeaders"]
 N0["L293 if"]
 M -->|포함| N0
 N1["L330 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ShouldIncludeItem` · L299–302

[Drilling.File/Parser/CCsvParser.cs:299–302](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L299-L302)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool ShouldIncludeItem(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| header | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 301 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(header) |
| 301 | return | 호출자에게 값 또는 제어를 반환합니다: return !string.IsNullOrWhiteSpace(header); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectItem` · L304–307

[Drilling.File/Parser/CCsvParser.cs:304–307](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L304-L307)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectItem(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| header | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 306 | header.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: header.Trim() |
| 306 | return | 호출자에게 값 또는 제어를 반환합니다: return header.Trim(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectValue` · L309–312

[Drilling.File/Parser/CCsvParser.cs:309–312](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L309-L312)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string[] SelectValue(System.Collections.Generic.IEnumerable<string>) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string[] |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| group | System.Collections.Generic.IEnumerable<string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 311 | group.Where(ShouldIncludeItem).Select(SelectItem).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 311 | group.Where(ShouldIncludeItem).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Select<string, string>(System.Func<string, string>) |
| 311 | group.Where | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Where<string>(System.Func<string, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 311 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Where(ShouldIncludeItem).Select(SelectItem).ToArray() |
| 311 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Where(ShouldIncludeItem).Select(SelectItem) |
| 311 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Where(ShouldIncludeItem) |
| 311 | return | 호출자에게 값 또는 제어를 반환합니다: return group.Where(ShouldIncludeItem).Select(SelectItem).ToArray(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `MatchesItem` · L314–317

[Drilling.File/Parser/CCsvParser.cs:314–317](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L314-L317)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool MatchesItem(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| header | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 316 | headerSet.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 316 | NormalizeHeader | resolved | string Drilling.File.Parser.CCsvParser.NormalizeHeader(string) · Drilling.File/Parser/CCsvParser.cs:503 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 316 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headerSet.Contains(NormalizeHeader(header)) |
| 316 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeHeader(header) |
| 316 | return | 호출자에게 값 또는 제어를 반환합니다: return headerSet.Contains(NormalizeHeader(header)); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `MatchesLength` · L319–322

[Drilling.File/Parser/CCsvParser.cs:319–322](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L319-L322)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool MatchesLength(string[]) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| group | string[] | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 321 | group.Any | resolved | bool System.Collections.Generic.IEnumerable<string>.Any<string>(System.Func<string, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Any(MatchesItem) |
| 321 | return | 호출자에게 값 또는 제어를 반환합니다: return group.Length > 0 && !group.Any(MatchesItem); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectString` · L324–327

[Drilling.File/Parser/CCsvParser.cs:324–327](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L324-L327)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectString(string[]) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| group | string[] | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 326 | string.Join | resolved | string string.Join(string?, params string?[]) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 326 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(" or ", group) |
| 326 | return | 호출자에게 값 또는 제어를 반환합니다: return string.Join(" or ", group); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_path` · L340–340

[Drilling.File/Parser/CCsvParser.cs:340–340](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L340-L340)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Parser.CCsvParser.CsvCursor._path |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:11876:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_text` · L341–341

[Drilling.File/Parser/CCsvParser.cs:341–341](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L341-L341)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Parser.CCsvParser.CsvCursor._text |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:11876:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_headers` · L342–342

[Drilling.File/Parser/CCsvParser.cs:342–342](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L342-L342)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string[] Drilling.File.Parser.CCsvParser.CsvCursor._headers |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | string[] |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:11876:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_fields` · L343–343

[Drilling.File/Parser/CCsvParser.cs:343–343](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L343-L343)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Range[] Drilling.File.Parser.CCsvParser.CsvCursor._fields |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Range[] |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:11876:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_quoted` · L344–344

[Drilling.File/Parser/CCsvParser.cs:344–344](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L344-L344)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.List<string>? Drilling.File.Parser.CCsvParser.CsvCursor._quoted |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.List<string>? |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:11876:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_next` · L345–345

[Drilling.File/Parser/CCsvParser.cs:345–345](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L345-L345)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.File.Parser.CCsvParser.CsvCursor._next |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:11876:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_start` · L346–346

[Drilling.File/Parser/CCsvParser.cs:346–346](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L346-L346)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.File.Parser.CCsvParser.CsvCursor._start |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:11876:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_length` · L347–347

[Drilling.File/Parser/CCsvParser.cs:347–347](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L347-L347)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.File.Parser.CCsvParser.CsvCursor._length |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:11876:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_count` · L348–348

[Drilling.File/Parser/CCsvParser.cs:348–348](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L348-L348)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.File.Parser.CCsvParser.CsvCursor._count |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:11876:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `LineNumber` · L349–349

[Drilling.File/Parser/CCsvParser.cs:349–349](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L349-L349)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.File.Parser.CCsvParser.CsvCursor.LineNumber |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:11876:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_LineNumber` · L349–349

[Drilling.File/Parser/CCsvParser.cs:349–349](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L349-L349)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.File.Parser.CCsvParser.CsvCursor.LineNumber.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:11876:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_LineNumber` · L349–349

[Drilling.File/Parser/CCsvParser.cs:349–349](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L349-L349)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Parser.CCsvParser.CsvCursor.LineNumber.set |
| 접근/수식자 | Private / private, set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:11876:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L351–364

[Drilling.File/Parser/CCsvParser.cs:351–364](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L351-L364)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.File.Parser.CCsvParser.CsvCursor.CsvCursor(string, string, System.Collections.Generic.IEnumerable<System.Collections.Generic.IEnumerable<string>>) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:11876:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string | None | False /  |
| tableName | string | None | False /  |
| requiredHeaderGroups | System.Collections.Generic.IEnumerable<System.Collections.Generic.IEnumerable<string>> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:960–960](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L960-L960) | new CCsvParser.CsvCursor | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 354 | ReadCsvText | resolved | string Drilling.File.Parser.CCsvParser.ReadCsvText(string) · Drilling.File/Parser/CCsvParser.cs:508 |
| 355 | NextLine | resolved | System.ReadOnlySpan<char> Drilling.File.Parser.CCsvParser.CsvCursor.NextLine() · Drilling.File/Parser/CCsvParser.cs:369 |
| 356 | first.IsWhiteSpace | resolved | bool System.ReadOnlySpan<char>.IsWhiteSpace() |
| 356 | ParseLine(first.ToString(), path, 1).Select(h => h.Trim()).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 356 | ParseLine(first.ToString(), path, 1).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Select<string, string>(System.Func<string, string>) |
| 356 | ParseLine | resolved | System.Collections.Generic.List<string> Drilling.File.Parser.CCsvParser.ParseLine(string, string, int) · Drilling.File/Parser/CCsvParser.cs:428 |
| 356 | first.ToString | resolved · 동적 구현 선택 가능 | string System.ReadOnlySpan<char>.ToString() |
| 356 | h.Trim | resolved | string string.Trim() |
| 359 | _headers.Where(h => !string.IsNullOrWhiteSpace(h)).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 359 | _headers.Where | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Where<string>(System.Func<string, bool>) |
| 359 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 360 | ValidateHeaders | resolved | void Drilling.File.Parser.CCsvParser.ValidateHeaders(string, System.Collections.Generic.IReadOnlyList<string>) · Drilling.File/Parser/CCsvParser.cs:468 |
| 361 | CheckRequiredHeaders | resolved | void Drilling.File.Parser.CCsvParser.CheckRequiredHeaders(System.Collections.Generic.IReadOnlyList<string>, string, System.Collections.Generic.IEnumerable<System.Collections.Generic.IEnumerable<string>>) · Drilling.File/Parser/CCsvParser.cs:290 |
| 362 | ValidateHeaders | resolved | void Drilling.File.Parser.CCsvParser.ValidateHeaders(string, System.Collections.Generic.IReadOnlyList<string>) · Drilling.File/Parser/CCsvParser.cs:468 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 353 | assignment | 값을 대상에 대입합니다: _path = path |
| 354 | assignment | 값을 대상에 대입합니다: _text = ReadCsvText(path) |
| 354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadCsvText(path) |
| 355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NextLine() |
| 355 | local-declaration | 지역 변수를 선언합니다: var first = NextLine(); |
| 355 | variable-initializer | 변수의 초기값을 지정합니다: first = NextLine() |
| 356 | assignment | 값을 대상에 대입합니다: _headers = first.IsWhiteSpace() ? [] : ParseLine(first.ToString(), path, 1).Select(h => h.Trim()).ToArray() |
| 356 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: first.IsWhiteSpace() |
| 356 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ParseLine(first.ToString(), path, 1).Select(h => h.Trim()).ToArray() |
| 356 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ParseLine(first.ToString(), path, 1).Select(h => h.Trim()) |
| 356 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ParseLine(first.ToString(), path, 1) |
| 356 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: first.ToString() |
| 356 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: h.Trim() |
| 356 | conditional-expression | 조건에 따라 결과식을 선택합니다: first.IsWhiteSpace() ? [] : ParseLine(first.ToString(), path, 1).Select(h => h.Trim()).ToArray() |
| 359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _headers.Where(h => !string.IsNullOrWhiteSpace(h)).ToArray() |
| 359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _headers.Where(h => !string.IsNullOrWhiteSpace(h)) |
| 359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(h) |
| 359 | local-declaration | 지역 변수를 선언합니다: var named = _headers.Where(h => !string.IsNullOrWhiteSpace(h)).ToArray(); |
| 359 | variable-initializer | 변수의 초기값을 지정합니다: named = _headers.Where(h => !string.IsNullOrWhiteSpace(h)).ToArray() |
| 360 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateHeaders(path, named) |
| 361 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckRequiredHeaders(named, tableName, requiredHeaderGroups) |
| 362 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateHeaders(path, _headers) |
| 363 | assignment | 값을 대상에 대입합니다: _fields = new Range[_headers.Length + 1] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Column` · L366–367

[Drilling.File/Parser/CCsvParser.cs:366–367](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L366-L367)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.File.Parser.CCsvParser.CsvCursor.Column(string) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:11876:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| name | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1003–1003](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L1003-L1003) | csv.Column | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1004–1004](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L1004-L1004) | csv.Column | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1005–1005](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L1005-L1005) | csv.Column | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1006–1006](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L1006-L1006) | csv.Column | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1007–1007](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L1007-L1007) | csv.Column | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1008–1008](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L1008-L1008) | csv.Column | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1009–1009](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L1009-L1009) | csv.Column | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 367 | Array.FindIndex | resolved | int System.Array.FindIndex<string>(string[], System.Predicate<string>) |
| 367 | h.Equals | resolved | bool string.Equals(string?, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 367 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Array.FindIndex(_headers, h => h.Equals(name, StringComparison.OrdinalIgnoreCase)) |
| 367 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: h.Equals(name, StringComparison.OrdinalIgnoreCase) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NextLine` · L369–383

[Drilling.File/Parser/CCsvParser.cs:369–383](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L369-L383)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.ReadOnlySpan<char> Drilling.File.Parser.CCsvParser.CsvCursor.NextLine() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.ReadOnlySpan<char> |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:11876:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Parser/CCsvParser.cs:355–355](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L355-L355) | NextLine | False |
| [Drilling.File/Parser/CCsvParser.cs:389–389](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L389-L389) | NextLine | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 373 | _text.AsSpan | resolved | System.ReadOnlySpan<char> string?.AsSpan(int) |
| 374 | remaining.IndexOfAny | resolved | int System.ReadOnlySpan<char>.IndexOfAny<char>(char, char) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 372 | assignment | 값을 대상에 대입합니다: _start = _next |
| 373 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _text.AsSpan(_start) |
| 373 | local-declaration | 지역 변수를 선언합니다: var remaining = _text.AsSpan(_start); |
| 373 | variable-initializer | 변수의 초기값을 지정합니다: remaining = _text.AsSpan(_start) |
| 374 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: remaining.IndexOfAny('\r', '\n') |
| 374 | local-declaration | 지역 변수를 선언합니다: var end = remaining.IndexOfAny('\r', '\n'); |
| 374 | variable-initializer | 변수의 초기값을 지정합니다: end = remaining.IndexOfAny('\r', '\n') |
| 375 | if | 조건에 따라 분기합니다: if (end < 0) |
| 377 | assignment | 값을 대상에 대입합니다: _next = _text.Length |
| 378 | return | 호출자에게 값 또는 제어를 반환합니다: return remaining; |
| 380 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: _next += end + 1 |
| 381 | if | 조건에 따라 분기합니다: if (remaining[end] == '\r' && _next < _text.Length && _text[_next] == '\n') |
| 382 | return | 호출자에게 값 또는 제어를 반환합니다: return remaining[..end]; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["NextLine"]
 N0["L375 if"]
 M -->|포함| N0
 N1["L381 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Read` · L385–397

[Drilling.File/Parser/CCsvParser.cs:385–397](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L385-L397)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.File.Parser.CCsvParser.CsvCursor.Read() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:11876:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:966–966](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L966-L966) | csv.Read | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 389 | NextLine | resolved | System.ReadOnlySpan<char> Drilling.File.Parser.CCsvParser.CsvCursor.NextLine() · Drilling.File/Parser/CCsvParser.cs:369 |
| 390 | line.IsWhiteSpace | resolved | bool System.ReadOnlySpan<char>.IsWhiteSpace() |
| 392 | line.Contains | resolved | bool System.ReadOnlySpan<char>.Contains<char>(char) |
| 392 | ParseLine | resolved | System.Collections.Generic.List<string> Drilling.File.Parser.CCsvParser.ParseLine(string, string, int) · Drilling.File/Parser/CCsvParser.cs:428 |
| 392 | line.ToString | resolved · 동적 구현 선택 가능 | string System.ReadOnlySpan<char>.ToString() |
| 393 | line.Split | resolved | int System.ReadOnlySpan<char>.Split(System.Span<System.Range>, char, System.StringSplitOptions) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 387 | while | 조건을 먼저 확인하며 반복합니다: while (_next < _text.Length) |
| 389 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NextLine() |
| 389 | local-declaration | 지역 변수를 선언합니다: var line = NextLine(); |
| 389 | variable-initializer | 변수의 초기값을 지정합니다: line = NextLine() |
| 390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.IsWhiteSpace() |
| 390 | continue | 다음 반복으로 진행합니다: continue; |
| 390 | if | 조건에 따라 분기합니다: if (line.IsWhiteSpace()) |
| 391 | assignment | 값을 대상에 대입합니다: _length = line.Length |
| 392 | assignment | 값을 대상에 대입합니다: _quoted = line.Contains('"') ? ParseLine(line.ToString(), _path, LineNumber) : null |
| 392 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.Contains('"') |
| 392 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ParseLine(line.ToString(), _path, LineNumber) |
| 392 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.ToString() |
| 392 | conditional-expression | 조건에 따라 결과식을 선택합니다: line.Contains('"') ? ParseLine(line.ToString(), _path, LineNumber) : null |
| 393 | assignment | 값을 대상에 대입합니다: _count = _quoted?.Count ?? line.Split(_fields, ',') |
| 393 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.Split(_fields, ',') |
| 394 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 396 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Read"]
 N0["L387 while"]
 M -->|포함| N0
 N1["L390 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Field` · L399–404

[Drilling.File/Parser/CCsvParser.cs:399–404](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L399-L404)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.ReadOnlySpan<char> Drilling.File.Parser.CCsvParser.CsvCursor.Field(int) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.ReadOnlySpan<char> |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:11876:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| column | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1016–1016](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L1016-L1016) | row.Field | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1017–1017](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L1017-L1017) | row.Field | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1023–1023](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L1023-L1023) | row.Field | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1024–1024](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L1024-L1024) | row.Field | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1025–1025](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L1025-L1025) | row.Field | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1029–1029](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L1029-L1029) | row.Field | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1035–1035](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L1035-L1035) | row.Field | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 403 | _text.AsSpan | resolved | System.ReadOnlySpan<char> string?.AsSpan(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 401 | if | 조건에 따라 분기합니다: if ((uint)column >= (uint)_count) |
| 401 | return | 호출자에게 값 또는 제어를 반환합니다: return default; |
| 402 | if | 조건에 따라 분기합니다: if (_quoted is not null) |
| 402 | return | 호출자에게 값 또는 제어를 반환합니다: return _quoted[column]; |
| 403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _text.AsSpan(_start, _length) |
| 403 | return | 호출자에게 값 또는 제어를 반환합니다: return _text.AsSpan(_start, _length)[_fields[column]]; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Field"]
 N0["L401 if"]
 M -->|포함| N0
 N1["L402 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetExtra` · L407–426

[Drilling.File/Parser/CCsvParser.cs:407–426](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L407-L426)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<string, string> Drilling.File.Parser.CCsvParser.GetExtra(System.Collections.Generic.IReadOnlyDictionary<string, string>, System.Collections.Generic.IEnumerable<string>) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<string, string> |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| row | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| knownHeaders | System.Collections.Generic.IEnumerable<string> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/JHMI/CInterfaceFile.cs:103–103](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CInterfaceFile.cs#L103-L103) | CCsvParser.GetExtra | False |
| [Drilling.File/JHMI/CJhmiRecipeFile.cs:878–878](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CJhmiRecipeFile.cs#L878-L878) | CCsvParser.GetExtra | False |
| [Drilling.File/JHMI/CSettingFile.cs:198–198](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/JHMI/CSettingFile.cs#L198-L198) | CCsvParser.GetExtra | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 409 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEnumerable<string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 425 | row.Where(ShouldIncludeItem).ToDictionary | resolved | System.Collections.Generic.Dictionary<string, string> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>.ToDictionary<System.Collections.Generic.KeyValuePair<string, string>, string, string>(System.Func<System.Collections.Generic.KeyValuePair<string, string>, string>, System.Func<System.Collections.Generic.KeyValuePair<string, string>, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 425 | row.Where | resolved | System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>.Where<System.Collections.Generic.KeyValuePair<string, string>>(System.Func<System.Collections.Generic.KeyValuePair<string, string>, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 409 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(knownHeaders, StringComparer.OrdinalIgnoreCase) |
| 409 | local-declaration | 지역 변수를 선언합니다: var known = new HashSet<string>(knownHeaders, StringComparer.OrdinalIgnoreCase); |
| 409 | variable-initializer | 변수의 초기값을 지정합니다: known = new HashSet<string>(knownHeaders, StringComparer.OrdinalIgnoreCase) |
| 425 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.Where(ShouldIncludeItem).ToDictionary(SelectKey, SelectValue, StringComparer.OrdinalIgnoreCase) |
| 425 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.Where(ShouldIncludeItem) |
| 425 | return | 호출자에게 값 또는 제어를 반환합니다: return row.Where(ShouldIncludeItem).ToDictionary(SelectKey, SelectValue, StringComparer.OrdinalIgnoreCase); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ShouldIncludeItem` · L410–413

[Drilling.File/Parser/CCsvParser.cs:410–413](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L410-L413)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool ShouldIncludeItem(System.Collections.Generic.KeyValuePair<string, string>) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| item | System.Collections.Generic.KeyValuePair<string, string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 412 | known.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 412 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: known.Contains(item.Key) |
| 412 | return | 호출자에게 값 또는 제어를 반환합니다: return !known.Contains(item.Key); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectKey` · L415–418

[Drilling.File/Parser/CCsvParser.cs:415–418](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L415-L418)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectKey(System.Collections.Generic.KeyValuePair<string, string>) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| item | System.Collections.Generic.KeyValuePair<string, string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 417 | return | 호출자에게 값 또는 제어를 반환합니다: return item.Key; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectValue` · L420–423

[Drilling.File/Parser/CCsvParser.cs:420–423](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L420-L423)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectValue(System.Collections.Generic.KeyValuePair<string, string>) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| item | System.Collections.Generic.KeyValuePair<string, string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 422 | return | 호출자에게 값 또는 제어를 반환합니다: return item.Value; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ParseLine` · L428–466

[Drilling.File/Parser/CCsvParser.cs:428–466](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L428-L466)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.List<string> Drilling.File.Parser.CCsvParser.ParseLine(string, string, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.List<string> |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| line | string | None | False /  |
| path | string | None | False /  |
| lineNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Parser/CCsvParser.cs:33–33](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L33-L33) | ParseLine | False |
| [Drilling.File/Parser/CCsvParser.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L44-L44) | ParseLine | False |
| [Drilling.File/Parser/CCsvParser.cs:271–271](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L271-L271) | ParseLine | False |
| [Drilling.File/Parser/CCsvParser.cs:356–356](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L356-L356) | ParseLine | False |
| [Drilling.File/Parser/CCsvParser.cs:392–392](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L392-L392) | ParseLine | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 430 | new List<string> | resolved | System.Collections.Generic.List<string>.List() |
| 431 | new StringBuilder | resolved | System.Text.StringBuilder.StringBuilder() |
| 440 | value.Append | resolved | System.Text.StringBuilder System.Text.StringBuilder.Append(char) |
| 450 | fields.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 450 | value.ToString | resolved · 동적 구현 선택 가능 | string System.Text.StringBuilder.ToString() |
| 451 | value.Clear | resolved | System.Text.StringBuilder System.Text.StringBuilder.Clear() |
| 455 | value.Append | resolved | System.Text.StringBuilder System.Text.StringBuilder.Append(char) |
| 459 | fields.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 459 | value.ToString | resolved · 동적 구현 선택 가능 | string System.Text.StringBuilder.ToString() |
| 462 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 462 | Path.GetFileName | resolved | string? System.IO.Path.GetFileName(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 430 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<string>() |
| 430 | local-declaration | 지역 변수를 선언합니다: var fields = new List<string>(); |
| 430 | variable-initializer | 변수의 초기값을 지정합니다: fields = new List<string>() |
| 431 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StringBuilder() |
| 431 | local-declaration | 지역 변수를 선언합니다: var value = new StringBuilder(); |
| 431 | variable-initializer | 변수의 초기값을 지정합니다: value = new StringBuilder() |
| 432 | local-declaration | 지역 변수를 선언합니다: var inQuotes = false; |
| 432 | variable-initializer | 변수의 초기값을 지정합니다: inQuotes = false |
| 433 | variable-initializer | 변수의 초기값을 지정합니다: index = 0 |
| 433 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 0; index < line.Length; index++) |
| 435 | local-declaration | 지역 변수를 선언합니다: var current = line[index]; |
| 435 | variable-initializer | 변수의 초기값을 지정합니다: current = line[index] |
| 436 | if | 조건에 따라 분기합니다: if (current == '"') |
| 438 | if | 조건에 따라 분기합니다: if (inQuotes && index + 1 < line.Length && line[index + 1] == '"') |
| 440 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Append('"') |
| 443 | else | 앞 조건이 거짓인 경로입니다: else |
| 445 | assignment | 값을 대상에 대입합니다: inQuotes = !inQuotes |
| 448 | else | 앞 조건이 거짓인 경로입니다: else |
| 448 | if | 조건에 따라 분기합니다: if (current == ',' && !inQuotes) |
| 450 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields.Add(value.ToString()) |
| 450 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.ToString() |
| 451 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Clear() |
| 453 | else | 앞 조건이 거짓인 경로입니다: else |
| 455 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Append(current) |
| 459 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields.Add(value.ToString()) |
| 459 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.ToString() |
| 460 | if | 조건에 따라 분기합니다: if (inQuotes) |
| 462 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"CSV validation failed. {Path.GetFileName(path)} row {lineNo} has an unterminated quoted value.") |
| 462 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(path) |
| 462 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"CSV validation failed. {Path.GetFileName(path)} row {lineNo} has an unterminated quoted value."); |
| 465 | return | 호출자에게 값 또는 제어를 반환합니다: return fields; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ParseLine"]
 N0["L433 for"]
 M -->|포함| N0
 N1["L436 if"]
 N0 -->|포함| N1
 N2["L438 if"]
 N1 -->|포함| N2
 N3["L443 else"]
 N2 -->|포함| N3
 N4["L448 else"]
 N1 -->|포함| N4
 N5["L448 if"]
 N1 -->|포함| N5
 N6["L453 else"]
 N4 -->|포함| N6
 N7["L460 if"]
 M -->|포함| N7
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValidateHeaders` · L468–491

[Drilling.File/Parser/CCsvParser.cs:468–491](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L468-L491)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.Parser.CCsvParser.ValidateHeaders(string, System.Collections.Generic.IReadOnlyList<string>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string | None | False /  |
| headers | System.Collections.Generic.IReadOnlyList<string> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Parser/CCsvParser.cs:34–34](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L34-L34) | ValidateHeaders | False |
| [Drilling.File/Parser/CCsvParser.cs:274–274](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L274-L274) | ValidateHeaders | False |
| [Drilling.File/Parser/CCsvParser.cs:360–360](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L360-L360) | ValidateHeaders | False |
| [Drilling.File/Parser/CCsvParser.cs:362–362](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L362-L362) | ValidateHeaders | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 470 | headers.Select((header, index) => new { Header = header, Index = index + 1 }).Where(item => string.IsNullOrWhiteSpace(item.Header)).Select(item => item.Index).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 470 | headers.Select((header, index) => new { Header = header, Index = index + 1 }).Where(item => string.IsNullOrWhiteSpace(item.Header)).Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<<anonymous type: string Header, int Index>>.Select<<anonymous type: string Header, int Index>, int>(System.Func<<anonymous type: string Header, int Index>, int>) |
| 470 | headers.Select((header, index) => new { Header = header, Index = index + 1 }).Where | resolved | System.Collections.Generic.IEnumerable<<anonymous type: string Header, int Index>> System.Collections.Generic.IEnumerable<<anonymous type: string Header, int Index>>.Where<<anonymous type: string Header, int Index>>(System.Func<<anonymous type: string Header, int Index>, bool>) |
| 470 | headers.Select | resolved | System.Collections.Generic.IEnumerable<<anonymous type: string Header, int Index>> System.Collections.Generic.IEnumerable<string>.Select<string, <anonymous type: string Header, int Index>>(System.Func<string, int, <anonymous type: string Header, int Index>>) |
| 470 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 473 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 473 | Path.GetFileName | resolved | string? System.IO.Path.GetFileName(string?) |
| 473 | string.Join | resolved | string string.Join<int>(string?, System.Collections.Generic.IEnumerable<int>) |
| 486 | headers.GroupBy(NormalizeHeader, StringComparer.OrdinalIgnoreCase).Where(ShouldIncludeItem).Select(SelectItem).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 486 | headers.GroupBy(NormalizeHeader, StringComparer.OrdinalIgnoreCase).Where(ShouldIncludeItem).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, string>>.Select<System.Linq.IGrouping<string, string>, string>(System.Func<System.Linq.IGrouping<string, string>, string>) |
| 486 | headers.GroupBy(NormalizeHeader, StringComparer.OrdinalIgnoreCase).Where | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, string>> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, string>>.Where<System.Linq.IGrouping<string, string>>(System.Func<System.Linq.IGrouping<string, string>, bool>) |
| 486 | headers.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, string>> System.Collections.Generic.IEnumerable<string>.GroupBy<string, string>(System.Func<string, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 489 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 489 | Path.GetFileName | resolved | string? System.IO.Path.GetFileName(string?) |
| 489 | string.Join | resolved | string string.Join(string?, params string?[]) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 470 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headers.Select((header, index) => new { Header = header, Index = index + 1 }).Where(item => string.IsNullOrWhiteSpace(item.Header)).Select(item => item.Index).ToArray() |
| 470 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headers.Select((header, index) => new { Header = header, Index = index + 1 }).Where(item => string.IsNullOrWhiteSpace(item.Header)).Select(item => item.Index) |
| 470 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headers.Select((header, index) => new { Header = header, Index = index + 1 }).Where(item => string.IsNullOrWhiteSpace(item.Header)) |
| 470 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headers.Select((header, index) => new { Header = header, Index = index + 1 }) |
| 470 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(item.Header) |
| 470 | local-declaration | 지역 변수를 선언합니다: var emptyIndexes = headers.Select((header, index) => new { Header = header, Index = index + 1 }).Where(item => string.IsNullOrWhiteSpace(item.Header)).Select(item => item.Index).ToArray(); |
| 470 | variable-initializer | 변수의 초기값을 지정합니다: emptyIndexes = headers.Select((header, index) => new { Header = header, Index = index + 1 }).Where(item => string.IsNullOrWhiteSpace(item.Header)).Select(item => item.Index).ToArray() |
| 471 | if | 조건에 따라 분기합니다: if (emptyIndexes.Length > 0) |
| 473 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"CSV validation failed. {Path.GetFileName(path)} header column cannot be empty. Column(s): {string.Join(", ", emptyIndexes)}") |
| 473 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(path) |
| 473 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(", ", emptyIndexes) |
| 473 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"CSV validation failed. {Path.GetFileName(path)} header column cannot be empty. Column(s): {string.Join(", ", emptyIndexes)}"); |
| 486 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headers.GroupBy(NormalizeHeader, StringComparer.OrdinalIgnoreCase).Where(ShouldIncludeItem).Select(SelectItem).ToArray() |
| 486 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headers.GroupBy(NormalizeHeader, StringComparer.OrdinalIgnoreCase).Where(ShouldIncludeItem).Select(SelectItem) |
| 486 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headers.GroupBy(NormalizeHeader, StringComparer.OrdinalIgnoreCase).Where(ShouldIncludeItem) |
| 486 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headers.GroupBy(NormalizeHeader, StringComparer.OrdinalIgnoreCase) |
| 486 | local-declaration | 지역 변수를 선언합니다: var duplicatedHeaders = headers.GroupBy(NormalizeHeader, StringComparer.OrdinalIgnoreCase).Where(ShouldIncludeItem).Select(SelectItem).ToArray(); |
| 486 | variable-initializer | 변수의 초기값을 지정합니다: duplicatedHeaders = headers.GroupBy(NormalizeHeader, StringComparer.OrdinalIgnoreCase).Where(ShouldIncludeItem).Select(SelectItem).ToArray() |
| 487 | if | 조건에 따라 분기합니다: if (duplicatedHeaders.Length > 0) |
| 489 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"CSV validation failed. {Path.GetFileName(path)} has duplicated header(s): {string.Join(", ", duplicatedHeaders)}") |
| 489 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(path) |
| 489 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(", ", duplicatedHeaders) |
| 489 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"CSV validation failed. {Path.GetFileName(path)} has duplicated header(s): {string.Join(", ", duplicatedHeaders)}"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ValidateHeaders"]
 N0["L471 if"]
 M -->|포함| N0
 N1["L487 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ShouldIncludeItem` · L476–479

[Drilling.File/Parser/CCsvParser.cs:476–479](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L476-L479)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool ShouldIncludeItem(System.Linq.IGrouping<string, string>) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| group | System.Linq.IGrouping<string, string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 478 | group.Count | resolved | int System.Collections.Generic.IEnumerable<string>.Count<string>() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 478 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.Count() |
| 478 | return | 호출자에게 값 또는 제어를 반환합니다: return group.Count() > 1; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectItem` · L481–484

[Drilling.File/Parser/CCsvParser.cs:481–484](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L481-L484)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectItem(System.Linq.IGrouping<string, string>) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| group | System.Linq.IGrouping<string, string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 483 | group.First | resolved | string System.Collections.Generic.IEnumerable<string>.First<string>() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 483 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.First() |
| 483 | return | 호출자에게 값 또는 제어를 반환합니다: return group.First(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Escape` · L493–501

[Drilling.File/Parser/CCsvParser.cs:493–501](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L493-L501)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Parser.CCsvParser.Escape(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Parser/CCsvParser.cs:86–86](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L86-L86) | Escape | False |
| [Drilling.File/Parser/CCsvParser.cs:114–114](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L114-L114) | Escape | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 495 | value.Contains | resolved | bool string.Contains(char) |
| 495 | value.Contains | resolved | bool string.Contains(char) |
| 495 | value.Contains | resolved | bool string.Contains(char) |
| 495 | value.Contains | resolved | bool string.Contains(char) |
| 500 | value.Replace | resolved | string string.Replace(string, string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 495 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Contains(',') |
| 495 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Contains('"') |
| 495 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Contains('\r') |
| 495 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Contains('\n') |
| 495 | if | 조건에 따라 분기합니다: if (!value.Contains(',') && !value.Contains('"') && !value.Contains('\r') && !value.Contains('\n')) |
| 497 | return | 호출자에게 값 또는 제어를 반환합니다: return value; |
| 500 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Replace("\"", "\"\"") |
| 500 | return | 호출자에게 값 또는 제어를 반환합니다: return $"\"{value.Replace("\"", "\"\"")}\""; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Escape"]
 N0["L495 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NormalizeHeader` · L503–506

[Drilling.File/Parser/CCsvParser.cs:503–506](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L503-L506)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Parser.CCsvParser.NormalizeHeader(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Parser/CCsvParser.cs:236–236](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L236-L236) | NormalizeHeader | False |
| [Drilling.File/Parser/CCsvParser.cs:246–246](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L246-L246) | NormalizeHeader | False |
| [Drilling.File/Parser/CCsvParser.cs:316–316](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L316-L316) | NormalizeHeader | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 505 | value.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 505 | value.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 505 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim().ToUpperInvariant() |
| 505 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim() |
| 505 | return | 호출자에게 값 또는 제어를 반환합니다: return value.Trim().ToUpperInvariant(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadCsvText` · L508–529

[Drilling.File/Parser/CCsvParser.cs:508–529](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L508-L529)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Parser.CCsvParser.ReadCsvText(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Parser/CCsvParser.cs:154–154](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L154-L154) | ReadCsvText | False |
| [Drilling.File/Parser/CCsvParser.cs:354–354](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L354-L354) | ReadCsvText | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 510 | System.IO.File.ReadAllBytes | resolved | byte[] System.IO.File.ReadAllBytes(string) |
| 516 | HasUtf8Bom | resolved | bool Drilling.File.Parser.CCsvParser.HasUtf8Bom(System.Collections.Generic.IReadOnlyList<byte>) · Drilling.File/Parser/CCsvParser.cs:531 |
| 518 | StrictUtf8Encoding.GetString | resolved · 동적 구현 선택 가능 | string System.Text.Encoding.GetString(byte[], int, int) |
| 523 | StrictUtf8Encoding.GetString | resolved · 동적 구현 선택 가능 | string System.Text.Encoding.GetString(byte[]) |
| 527 | KoreanCsvEncoding.Value.GetString | resolved · 동적 구현 선택 가능 | string System.Text.Encoding.GetString(byte[]) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 510 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(path) |
| 510 | local-declaration | 지역 변수를 선언합니다: var bytes = System.IO.File.ReadAllBytes(path); |
| 510 | variable-initializer | 변수의 초기값을 지정합니다: bytes = System.IO.File.ReadAllBytes(path) |
| 511 | if | 조건에 따라 분기합니다: if (bytes.Length == 0) |
| 513 | return | 호출자에게 값 또는 제어를 반환합니다: return ""; |
| 516 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HasUtf8Bom(bytes) |
| 516 | if | 조건에 따라 분기합니다: if (HasUtf8Bom(bytes)) |
| 518 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StrictUtf8Encoding.GetString(bytes, Utf8BomLength, bytes.Length - Utf8BomLength) |
| 518 | return | 호출자에게 값 또는 제어를 반환합니다: return StrictUtf8Encoding.GetString(bytes, Utf8BomLength, bytes.Length - Utf8BomLength); |
| 521 | try | 예외 처리 범위입니다: try |
| 523 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StrictUtf8Encoding.GetString(bytes) |
| 523 | return | 호출자에게 값 또는 제어를 반환합니다: return StrictUtf8Encoding.GetString(bytes); |
| 525 | catch | 지정 예외를 처리합니다: catch (DecoderFallbackException) |
| 527 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KoreanCsvEncoding.Value.GetString(bytes) |
| 527 | return | 호출자에게 값 또는 제어를 반환합니다: return KoreanCsvEncoding.Value.GetString(bytes); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadCsvText"]
 N0["L511 if"]
 M -->|포함| N0
 N1["L516 if"]
 M -->|포함| N1
 N2["L521 try"]
 M -->|포함| N2
 N3["L525 catch"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `HasUtf8Bom` · L531–534

[Drilling.File/Parser/CCsvParser.cs:531–534](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L531-L534)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.File.Parser.CCsvParser.HasUtf8Bom(System.Collections.Generic.IReadOnlyList<byte>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| bytes | System.Collections.Generic.IReadOnlyList<byte> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Parser/CCsvParser.cs:516–516](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L516-L516) | HasUtf8Bom | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 533 | return | 호출자에게 값 또는 제어를 반환합니다: return bytes.Count >= Utf8BomLength && bytes[0] == 0xEF && bytes[1] == 0xBB && bytes[2] == 0xBF; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SplitLines` · L536–546

[Drilling.File/Parser/CCsvParser.cs:536–546](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L536-L546)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string[] Drilling.File.Parser.CCsvParser.SplitLines(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string[] |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| text | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Parser/CCsvParser.cs:154–154](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L154-L154) | SplitLines | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 538 | new StringReader | resolved | System.IO.StringReader.StringReader(string) |
| 539 | new List<string> | resolved | System.Collections.Generic.List<string>.List() |
| 540 | reader.ReadLine | resolved · 동적 구현 선택 가능 | string? System.IO.StringReader.ReadLine() |
| 542 | lines.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 545 | lines.ToArray | resolved | string[] System.Collections.Generic.List<string>.ToArray() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 538 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StringReader(text) |
| 538 | using-declaration | 정리할 자원을 선언합니다: using var reader = new StringReader(text); |
| 538 | variable-initializer | 변수의 초기값을 지정합니다: reader = new StringReader(text) |
| 539 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<string>() |
| 539 | local-declaration | 지역 변수를 선언합니다: var lines = new List<string>(); |
| 539 | variable-initializer | 변수의 초기값을 지정합니다: lines = new List<string>() |
| 540 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reader.ReadLine() |
| 540 | while | 조건을 먼저 확인하며 반복합니다: while (reader.ReadLine() is { } line) |
| 542 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.Add(line) |
| 545 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines.ToArray() |
| 545 | return | 호출자에게 값 또는 제어를 반환합니다: return lines.ToArray(); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SplitLines"]
 N0["L540 while"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetKoreanCsvEncoding` · L548–552

[Drilling.File/Parser/CCsvParser.cs:548–552](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.File/Parser/CCsvParser.cs#L548-L552)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Text.Encoding Drilling.File.Parser.CCsvParser.GetKoreanCsvEncoding() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Text.Encoding |
| 소속 타입 | source:Drilling.File/Parser/CCsvParser.cs:84:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 550 | Encoding.RegisterProvider | resolved | void System.Text.Encoding.RegisterProvider(System.Text.EncodingProvider) |
| 551 | Encoding.GetEncoding | resolved | System.Text.Encoding System.Text.Encoding.GetEncoding(int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 550 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Encoding.RegisterProvider(CodePagesEncodingProvider.Instance) |
| 551 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Encoding.GetEncoding(949) |
| 551 | return | 호출자에게 값 또는 제어를 반환합니다: return Encoding.GetEncoding(949); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.File/Parser/CCsvParser.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
