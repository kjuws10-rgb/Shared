# Drilling.File/Correction/CAlignOffsetLogFile.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 543678f2c0c5632cfffefca3a42214eb50f93a8c |
| 원본 SHA256 | 2ee409a303ddff55183a1db27cf336ba68a47a800357dba3952f55adc2e85079 |
| 파일 분류 | code |
| 원본 크기/행 | 10,317 bytes / 205 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Correction/CAlignOffsetLogFile.cs) |

## 파일의 역할과 읽는 순서

보정 계산·설정·원본/적용값의 관계를 다루는 계층입니다. 값의 좌표계와 단위는 호출부의 근거를 따릅니다.

![파일 관계도](../../../diagrams/files/a021fd71f00deee13a53.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CDefaultOffsetLogFile | ClassDeclaration | 8–71 | CDefaultOffsetLogFile |
| CAlignOffsetLogFile | ClassDeclaration | 73–205 | CAlignOffsetLogFile: CAlignOffsetLogFileBase |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| Headers | FieldDeclaration | L10–11 | string[] Drilling.File.Correction.CDefaultOffsetLogFile.Headers |
| Save | MethodDeclaration | L13–64 | System.Threading.Tasks.Task<string> Drilling.File.Correction.CDefaultOffsetLogFile.Save(Drilling.Common.Correction.ST_DEFAULT_OFFSET_LOG, System.Threading.CancellationToken) |
| BuildRow | LocalFunctionStatement | L48–63 | System.Collections.Generic.IReadOnlyDictionary<string, string> BuildRow(int) |
| Read | MethodDeclaration | L66–68 | decimal Drilling.File.Correction.CDefaultOffsetLogFile.Read(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) |
| Format | MethodDeclaration | L70–70 | string Drilling.File.Correction.CDefaultOffsetLogFile.Format(decimal) |
| Headers | FieldDeclaration | L75–107 | string[] Drilling.File.Correction.CAlignOffsetLogFile.Headers |
| RootPath | PropertyDeclaration | L109–109 | string Drilling.File.Correction.CAlignOffsetLogFile.RootPath |
| get_RootPath | GetAccessorDeclaration | L109–109 | string Drilling.File.Correction.CAlignOffsetLogFile.RootPath.get |
| Save | MethodDeclaration | L111–112 | System.Threading.Tasks.Task<string> Drilling.File.Correction.CAlignOffsetLogFile.Save(Drilling.Common.Correction.ST_ALIGN_OFFSET_LOG, System.Threading.CancellationToken) |
| SaveCore | MethodDeclaration | L114–189 | string Drilling.File.Correction.CAlignOffsetLogFile.SaveCore(Drilling.Common.Correction.ST_ALIGN_OFFSET_LOG, System.Threading.CancellationToken) |
| Rows | LocalFunctionStatement | L143–173 | System.Collections.Generic.IEnumerable<System.Collections.Generic.IReadOnlyDictionary<string, string>> Rows() |
| CommonRow | LocalFunctionStatement | L175–188 | System.Collections.Generic.Dictionary<string, string> CommonRow(string, double, double, double?, double?) |
| Number | MethodDeclaration | L191–191 | string Drilling.File.Correction.CAlignOffsetLogFile.Number(double?) |
| SafeRecipeName | MethodDeclaration | L193–204 | string Drilling.File.Correction.CAlignOffsetLogFile.SafeRecipeName(string) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `Headers` · L10–11

[Drilling.File/Correction/CAlignOffsetLogFile.cs:10–11](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Correction/CAlignOffsetLogFile.cs#L10-L11)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string[] Drilling.File.Correction.CDefaultOffsetLogFile.Headers |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | string[] |
| 소속 타입 | source:Drilling.File/Correction/CAlignOffsetLogFile.cs:165:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 10 | variable-initializer | 변수의 초기값을 지정합니다: Headers = ["HEAD", "BEFORE_X_MM", "BEFORE_Y_MM", "DELTA_X_MM", "DELTA_Y_MM", "AFTER_X_MM", "AFTER_Y_MM"] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Save` · L13–64

[Drilling.File/Correction/CAlignOffsetLogFile.cs:13–64](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Correction/CAlignOffsetLogFile.cs#L13-L64)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<string> Drilling.File.Correction.CDefaultOffsetLogFile.Save(Drilling.Common.Correction.ST_DEFAULT_OFFSET_LOG, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task<string> |
| 소속 타입 | source:Drilling.File/Correction/CAlignOffsetLogFile.cs:165:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| data | Drilling.Common.Correction.ST_DEFAULT_OFFSET_LOG | None | False /  |
| token | System.Threading.CancellationToken | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:4052–4053](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L4052-L4053) | new Drilling.File.Correction.CDefaultOffsetLogFile(_defaultManager!.ConfigRoot).Save | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 13 | Task.Run | resolved | System.Threading.Tasks.Task<string> System.Threading.Tasks.Task.Run<string>(System.Func<string>, System.Threading.CancellationToken) |
| 15 | data.Results.Select(result => result.Head).Distinct().Order().ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 15 | data.Results.Select(result => result.Head).Distinct().Order | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.Order<int>() |
| 15 | data.Results.Select(result => result.Head).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 15 | data.Results.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.Common.Correction.ST_DEFAULT_OFFSET_HEAD_RESULT>.Select<Drilling.Common.Correction.ST_DEFAULT_OFFSET_HEAD_RESULT, int>(System.Func<Drilling.Common.Correction.ST_DEFAULT_OFFSET_HEAD_RESULT, int>) |
| 19 | System.Text.RegularExpressions.Regex.Match | resolved | System.Text.RegularExpressions.Match System.Text.RegularExpressions.Regex.Match(string, string) |
| 21 | pair.Groups.Cast<System.Text.RegularExpressions.Group>().Skip(1) .Where(group => group.Success).Select(group => int.Parse(group.Value, CultureInfo.InvariantCulture)).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 21 | pair.Groups.Cast<System.Text.RegularExpressions.Group>().Skip(1) .Where(group => group.Success).Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<System.Text.RegularExpressions.Group>.Select<System.Text.RegularExpressions.Group, int>(System.Func<System.Text.RegularExpressions.Group, int>) |
| 21 | pair.Groups.Cast<System.Text.RegularExpressions.Group>().Skip(1) .Where | resolved | System.Collections.Generic.IEnumerable<System.Text.RegularExpressions.Group> System.Collections.Generic.IEnumerable<System.Text.RegularExpressions.Group>.Where<System.Text.RegularExpressions.Group>(System.Func<System.Text.RegularExpressions.Group, bool>) |
| 21 | pair.Groups.Cast<System.Text.RegularExpressions.Group>().Skip | resolved | System.Collections.Generic.IEnumerable<System.Text.RegularExpressions.Group> System.Collections.Generic.IEnumerable<System.Text.RegularExpressions.Group>.Skip<System.Text.RegularExpressions.Group>(int) |
| 21 | pair.Groups.Cast<System.Text.RegularExpressions.Group> | resolved | System.Collections.Generic.IEnumerable<System.Text.RegularExpressions.Group> System.Collections.IEnumerable.Cast<System.Text.RegularExpressions.Group>() |
| 22 | int.Parse | resolved | int int.Parse(string, System.IFormatProvider?) |
| 23 | targets.Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<int>.Count<int>() |
| 23 | targets.Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 23 | targets.Except(heads).Any | resolved | bool System.Collections.Generic.IEnumerable<int>.Any<int>() |
| 23 | targets.Except | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Except<int>(System.Collections.Generic.IEnumerable<int>) |
| 24 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 25 | targets.Order().ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 25 | targets.Order | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.Order<int>() |
| 27 | heads.Any | resolved | bool System.Collections.Generic.IEnumerable<int>.Any<int>(System.Func<int, bool>) |
| 28 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 30 | string.Concat | resolved | string string.Concat<char>(System.Collections.Generic.IEnumerable<char>) |
| 30 | data.Recipe.Select | resolved | System.Collections.Generic.IEnumerable<char> System.Collections.Generic.IEnumerable<char>.Select<char, char>(System.Func<char, char>) |
| 30 | Path.GetInvalidFileNameChars().Contains | resolved | bool System.ReadOnlySpan<char>.Contains<char>(char) |
| 30 | Path.GetInvalidFileNameChars | resolved | char[] System.IO.Path.GetInvalidFileNameChars() |
| 31 | new IOException | resolved | System.IO.IOException.IOException(string?) |
| 32 | Path.Combine | resolved | string System.IO.Path.Combine(string, string, string, string) |
| 32 | Directory.GetParent | resolved | System.IO.DirectoryInfo? System.IO.Directory.GetParent(string) |
| 32 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 33 | data.Time.ToString | resolved | string System.DateTimeOffset.ToString(string?, System.IFormatProvider?) |
| 34 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 34 | Guid.NewGuid | resolved | System.Guid System.Guid.NewGuid() |
| 37 | CCsvParser.Write | resolved | void Drilling.File.Parser.CCsvParser.Write(string, System.Collections.Generic.IReadOnlyList<string>, System.Collections.Generic.IEnumerable<System.Collections.Generic.IReadOnlyDictionary<string, string>>) · Drilling.File/Parser/CCsvParser.cs:58 |
| 37 | heads.Select | resolved | System.Collections.Generic.IEnumerable<System.Collections.Generic.IReadOnlyDictionary<string, string>> System.Collections.Generic.IEnumerable<int>.Select<int, System.Collections.Generic.IReadOnlyDictionary<string, string>>(System.Func<int, System.Collections.Generic.IReadOnlyDictionary<string, string>>) |
| 40 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 41 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 42 | System.IO.File.Move | resolved | void System.IO.File.Move(string, string) |
| 43 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 46 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 46 | System.IO.File.Delete | resolved | void System.IO.File.Delete(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => { var heads = data.Results.Select(result => result.Head).Distinct().Order().ToArray(); if (data.Action != "VERIFIED") { // 짝별 실행에서는 이전 그룹의 결과가 포함돼 있어도 이번 검증에 해당하는 Head만 기록한다. var pair = System.Text.Regular… |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: data.Results.Select(result => result.Head).Distinct().Order().ToArray() |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: data.Results.Select(result => result.Head).Distinct().Order() |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: data.Results.Select(result => result.Head).Distinct() |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: data.Results.Select(result => result.Head) |
| 15 | local-declaration | 지역 변수를 선언합니다: var heads = data.Results.Select(result => result.Head).Distinct().Order().ToArray(); |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: heads = data.Results.Select(result => result.Head).Distinct().Order().ToArray() |
| 16 | if | 조건에 따라 분기합니다: if (data.Action != "VERIFIED") |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.Text.RegularExpressions.Regex.Match(data.Action, @"\APAIR_(0[1-8])(?:_(0[1-8]))?_VERIFIED\z") |
| 19 | local-declaration | 지역 변수를 선언합니다: var pair = System.Text.RegularExpressions.Regex.Match(data.Action, @"\APAIR_(0[1-8])(?:_(0[1-8]))?_VERIFIED\z"); |
| 19 | variable-initializer | 변수의 초기값을 지정합니다: pair = System.Text.RegularExpressions.Regex.Match(data.Action, @"\APAIR_(0[1-8])(?:_(0[1-8]))?_VERIFIED\z") |
| 20 | if | 조건에 따라 분기합니다: if (!pair.Success) |
| 20 | return | 호출자에게 값 또는 제어를 반환합니다: return string.Empty; |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: pair.Groups.Cast<System.Text.RegularExpressions.Group>().Skip(1) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: pair.Groups.Cast<System.Text.RegularExpressions.Group>() |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: pair.Groups.Cast<System.Text.RegularExpressions.Group>().Skip(1) .Where(group => group.Success).Select(group => int.Parse(group.Value, CultureInfo.InvariantCulture)).ToArray() |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: pair.Groups.Cast<System.Text.RegularExpressions.Group>().Skip(1) .Where(group => group.Success).Select(group => int.Parse(group.Value, CultureInfo.InvariantCulture)) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: pair.Groups.Cast<System.Text.RegularExpressions.Group>().Skip(1) .Where(group => group.Success) |
| 21 | local-declaration | 지역 변수를 선언합니다: var targets = pair.Groups.Cast<System.Text.RegularExpressions.Group>().Skip(1) .Where(group => group.Success).Select(group => int.Parse(group.Value, CultureInfo.InvariantCulture)).ToArray(); |
| 21 | variable-initializer | 변수의 초기값을 지정합니다: targets = pair.Groups.Cast<System.Text.RegularExpressions.Group>().Skip(1) .Where(group => group.Success).Select(group => int.Parse(group.Value, CultureInfo.InvariantCulture)).ToArray() |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.Parse(group.Value, CultureInfo.InvariantCulture) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Distinct().Count() |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Distinct() |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Except(heads).Any() |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Except(heads) |
| 23 | if | 조건에 따라 분기합니다: if (targets.Distinct().Count() != targets.Length &#124;&#124; targets.Except(heads).Any()) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("Default Offset 검증 결과와 저장할 Head가 일치하지 않습니다.") |
| 24 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("Default Offset 검증 결과와 저장할 Head가 일치하지 않습니다."); |
| 25 | assignment | 값을 대상에 대입합니다: heads = targets.Order().ToArray() |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Order().ToArray() |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Order() |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads.Any(head => head is < 1 or > 8) |
| 27 | if | 조건에 따라 분기합니다: if (heads.Length == 0 &#124;&#124; heads.Any(head => head is < 1 or > 8)) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("Default Offset 검증이 완료된 Head를 확인해 주세요.") |
| 28 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("Default Offset 검증이 완료된 Head를 확인해 주세요."); |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Concat(data.Recipe.Select(c => Path.GetInvalidFileNameChars().Contains(c) ? '_' : c)) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: data.Recipe.Select(c => Path.GetInvalidFileNameChars().Contains(c) ? '_' : c) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetInvalidFileNameChars().Contains(c) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetInvalidFileNameChars() |
| 30 | conditional-expression | 조건에 따라 결과식을 선택합니다: Path.GetInvalidFileNameChars().Contains(c) ? '_' : c |
| 30 | local-declaration | 지역 변수를 선언합니다: var safeName = string.Concat(data.Recipe.Select(c => Path.GetInvalidFileNameChars().Contains(c) ? '_' : c)); |
| 30 | variable-initializer | 변수의 초기값을 지정합니다: safeName = string.Concat(data.Recipe.Select(c => Path.GetInvalidFileNameChars().Contains(c) ? '_' : c)) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("Default 결과의 레시피명을 확인해 주세요.") |
| 31 | if | 조건에 따라 분기합니다: if (safeName is "" or "." or "..") |
| 31 | throw | 예외를 발생/전달합니다: throw new IOException("Default 결과의 레시피명을 확인해 주세요."); |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(Directory.GetParent(Path.GetFullPath(configRoot))!.FullName, "Data", "DefaultOffset", safeName) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetParent(Path.GetFullPath(configRoot)) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(configRoot) |
| 32 | local-declaration | 지역 변수를 선언합니다: var directory = Path.Combine(Directory.GetParent(Path.GetFullPath(configRoot))!.FullName, "Data", "DefaultOffset", safeName); |
| 32 | variable-initializer | 변수의 초기값을 지정합니다: directory = Path.Combine(Directory.GetParent(Path.GetFullPath(configRoot))!.FullName, "Data", "DefaultOffset", safeName) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: data.Time.ToString("yyMMdd_HHmmss_fff", CultureInfo.InvariantCulture) |
| 33 | local-declaration | 지역 변수를 선언합니다: var name = data.Time.ToString("yyMMdd_HHmmss_fff", CultureInfo.InvariantCulture) + "_" + data.Action; |
| 33 | variable-initializer | 변수의 초기값을 지정합니다: name = data.Time.ToString("yyMMdd_HHmmss_fff", CultureInfo.InvariantCulture) + "_" + data.Action |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory, $".{Guid.NewGuid():N}.tmp") |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid() |
| 34 | local-declaration | 지역 변수를 선언합니다: var temporary = Path.Combine(directory, $".{Guid.NewGuid():N}.tmp"); |
| 34 | variable-initializer | 변수의 초기값을 지정합니다: temporary = Path.Combine(directory, $".{Guid.NewGuid():N}.tmp") |
| 35 | try | 예외 처리 범위입니다: try |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Write(temporary, Headers, heads.Select(BuildRow)) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads.Select(BuildRow) |
| 38 | variable-initializer | 변수의 초기값을 지정합니다: index = 0 |
| 38 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 0; ; index++) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory, index == 0 ? $"{name}.csv" : $"{name}_{index}.csv") |
| 41 | conditional-expression | 조건에 따라 결과식을 선택합니다: index == 0 ? $"{name}.csv" : $"{name}_{index}.csv" |
| 41 | local-declaration | 지역 변수를 선언합니다: var path = Path.Combine(directory, index == 0 ? $"{name}.csv" : $"{name}_{index}.csv"); |
| 41 | variable-initializer | 변수의 초기값을 지정합니다: path = Path.Combine(directory, index == 0 ? $"{name}.csv" : $"{name}_{index}.csv") |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Move(temporary, path) |
| 42 | return | 호출자에게 값 또는 제어를 반환합니다: return path; |
| 42 | try | 예외 처리 범위입니다: try |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(path) |
| 43 | catch | 지정 예외를 처리합니다: catch (IOException) when (System.IO.File.Exists(path)) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(temporary) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Delete(temporary) |
| 46 | finally | 종료 정리 구간입니다: finally |
| 46 | if | 조건에 따라 분기합니다: if (System.IO.File.Exists(temporary)) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Save"]
 N0["L16 if"]
 M -->|포함| N0
 N1["L20 if"]
 N0 -->|포함| N1
 N2["L23 if"]
 N0 -->|포함| N2
 N3["L27 if"]
 M -->|포함| N3
 N4["L31 if"]
 M -->|포함| N4
 N5["L35 try"]
 M -->|포함| N5
 N6["L38 for"]
 N5 -->|포함| N6
 N7["L42 try"]
 N6 -->|포함| N7
 N8["L43 catch"]
 N7 -->|포함| N8
 N9["L46 finally"]
 N5 -->|포함| N9
 N10["L46 if"]
 N5 -->|포함| N10
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `BuildRow` · L48–63

[Drilling.File/Correction/CAlignOffsetLogFile.cs:48–63](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Correction/CAlignOffsetLogFile.cs#L48-L63)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<string, string> BuildRow(int) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<string, string> |
| 소속 타입 | source:Drilling.File/Correction/CAlignOffsetLogFile.cs:165:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| head | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 51 | new Dictionary<string, string> | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary() |
| 55 | Read | resolved | decimal Drilling.File.Correction.CDefaultOffsetLogFile.Read(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) · Drilling.File/Correction/CAlignOffsetLogFile.cs:66 |
| 56 | Read | resolved | decimal Drilling.File.Correction.CDefaultOffsetLogFile.Read(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) · Drilling.File/Correction/CAlignOffsetLogFile.cs:66 |
| 58 | Format | resolved | string Drilling.File.Correction.CDefaultOffsetLogFile.Format(decimal) · Drilling.File/Correction/CAlignOffsetLogFile.cs:70 |
| 59 | Format | resolved | string Drilling.File.Correction.CDefaultOffsetLogFile.Format(decimal) · Drilling.File/Correction/CAlignOffsetLogFile.cs:70 |
| 60 | Format | resolved | string Drilling.File.Correction.CDefaultOffsetLogFile.Format(decimal) · Drilling.File/Correction/CAlignOffsetLogFile.cs:70 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 50 | local-declaration | 지역 변수를 선언합니다: var id = $"H{head:00}"; |
| 50 | variable-initializer | 변수의 초기값을 지정합니다: id = $"H{head:00}" |
| 51 | assignment | 값을 대상에 대입합니다: ["HEAD"] = id |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, string> { ["HEAD"] = id } |
| 51 | local-declaration | 지역 변수를 선언합니다: var row = new Dictionary<string, string> { ["HEAD"] = id }; |
| 51 | variable-initializer | 변수의 초기값을 지정합니다: row = new Dictionary<string, string> { ["HEAD"] = id } |
| 52 | foreach | 컬렉션 요소를 순회합니다: foreach (var axis in new[] { "X", "Y" }) |
| 54 | local-declaration | 지역 변수를 선언합니다: var key = $"{id}_DEFAULT_OFFSET_{axis}"; |
| 54 | variable-initializer | 변수의 초기값을 지정합니다: key = $"{id}_DEFAULT_OFFSET_{axis}" |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Read(data.Before, key) |
| 55 | local-declaration | 지역 변수를 선언합니다: var before = Read(data.Before, key); |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: before = Read(data.Before, key) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Read(data.After, key) |
| 56 | local-declaration | 지역 변수를 선언합니다: var after = Read(data.After, key); |
| 56 | variable-initializer | 변수의 초기값을 지정합니다: after = Read(data.After, key) |
| 58 | assignment | 값을 대상에 대입합니다: row[$"BEFORE_{axis}_MM"] = Format(before) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(before) |
| 59 | assignment | 값을 대상에 대입합니다: row[$"DELTA_{axis}_MM"] = Format(after - before) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(after - before) |
| 60 | assignment | 값을 대상에 대입합니다: row[$"AFTER_{axis}_MM"] = Format(after) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(after) |
| 62 | return | 호출자에게 값 또는 제어를 반환합니다: return row; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildRow"]
 N0["L52 foreach"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Read` · L66–68

[Drilling.File/Correction/CAlignOffsetLogFile.cs:66–68](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Correction/CAlignOffsetLogFile.cs#L66-L68)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | decimal Drilling.File.Correction.CDefaultOffsetLogFile.Read(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | decimal |
| 소속 타입 | source:Drilling.File/Correction/CAlignOffsetLogFile.cs:165:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| values | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| key | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Correction/CAlignOffsetLogFile.cs:55–55](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Correction/CAlignOffsetLogFile.cs#L55-L55) | Read | False |
| [Drilling.File/Correction/CAlignOffsetLogFile.cs:56–56](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Correction/CAlignOffsetLogFile.cs#L56-L56) | Read | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 67 | values.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.TryGetValue(string, out string) |
| 67 | decimal.TryParse | resolved | bool decimal.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out decimal) |
| 68 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.TryGetValue(key, out var text) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: decimal.TryParse(text, NumberStyles.Float, CultureInfo.InvariantCulture, out var value) |
| 67 | conditional-expression | 조건에 따라 결과식을 선택합니다: values.TryGetValue(key, out var text) && decimal.TryParse(text, NumberStyles.Float, CultureInfo.InvariantCulture, out var value) ? value : throw new InvalidDataException($"Default Offset 저장값을 확인해 주세요. ({key})") |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"Default Offset 저장값을 확인해 주세요. ({key})") |
| 68 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"Default Offset 저장값을 확인해 주세요. ({key})") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Format` · L70–70

[Drilling.File/Correction/CAlignOffsetLogFile.cs:70–70](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Correction/CAlignOffsetLogFile.cs#L70-L70)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Correction.CDefaultOffsetLogFile.Format(decimal) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Correction/CAlignOffsetLogFile.cs:165:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | decimal | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Correction/CAlignOffsetLogFile.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Correction/CAlignOffsetLogFile.cs#L58-L58) | Format | False |
| [Drilling.File/Correction/CAlignOffsetLogFile.cs:59–59](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Correction/CAlignOffsetLogFile.cs#L59-L59) | Format | False |
| [Drilling.File/Correction/CAlignOffsetLogFile.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Correction/CAlignOffsetLogFile.cs#L60-L60) | Format | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 70 | value.ToString | resolved | string decimal.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.ToString("0.00000#######################", CultureInfo.InvariantCulture) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Headers` · L75–107

[Drilling.File/Correction/CAlignOffsetLogFile.cs:75–107](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Correction/CAlignOffsetLogFile.cs#L75-L107)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string[] Drilling.File.Correction.CAlignOffsetLogFile.Headers |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | string[] |
| 소속 타입 | source:Drilling.File/Correction/CAlignOffsetLogFile.cs:3856:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 75 | variable-initializer | 변수의 초기값을 지정합니다: Headers = [ "RECIPE_NAME", "ACTION", "ALGORITHM", "APPLIED_AT", "LAST_LOAD_TIME", "SOURCE", "ROW_TYPE", "KEY_NAME", "INCLUDED", "CELL_NO", "SHOT_NAME", "DESIGN_X_MM", "DESIGN_Y_MM", "BASE_X_MM", "BASE_Y_MM", "LAST_LOAD_X_MM", "LAS |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `RootPath` · L109–109

[Drilling.File/Correction/CAlignOffsetLogFile.cs:109–109](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Correction/CAlignOffsetLogFile.cs#L109-L109)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Correction.CAlignOffsetLogFile.RootPath |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Correction/CAlignOffsetLogFile.cs:3856:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 109 | Path.Combine | resolved | string System.IO.Path.Combine(string, string, string) |
| 109 | Directory.GetParent | resolved | System.IO.DirectoryInfo? System.IO.Directory.GetParent(string) |
| 109 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(Directory.GetParent(Path.GetFullPath(configRoot))!.FullName, "Data", "AlignOffset") |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetParent(Path.GetFullPath(configRoot)) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(configRoot) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_RootPath` · L109–109

[Drilling.File/Correction/CAlignOffsetLogFile.cs:109–109](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Correction/CAlignOffsetLogFile.cs#L109-L109)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Correction.CAlignOffsetLogFile.RootPath.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Correction/CAlignOffsetLogFile.cs:3856:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Save` · L111–112

[Drilling.File/Correction/CAlignOffsetLogFile.cs:111–112](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Correction/CAlignOffsetLogFile.cs#L111-L112)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<string> Drilling.File.Correction.CAlignOffsetLogFile.Save(Drilling.Common.Correction.ST_ALIGN_OFFSET_LOG, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | System.Threading.Tasks.Task<string> |
| 소속 타입 | source:Drilling.File/Correction/CAlignOffsetLogFile.cs:3856:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| entry | Drilling.Common.Correction.ST_ALIGN_OFFSET_LOG | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 112 | Task.Run | resolved | System.Threading.Tasks.Task<string> System.Threading.Tasks.Task.Run<string>(System.Func<string>, System.Threading.CancellationToken) |
| 112 | SaveCore | resolved | string Drilling.File.Correction.CAlignOffsetLogFile.SaveCore(Drilling.Common.Correction.ST_ALIGN_OFFSET_LOG, System.Threading.CancellationToken) · Drilling.File/Correction/CAlignOffsetLogFile.cs:114 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => SaveCore(entry, cancellationToken), cancellationToken) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveCore(entry, cancellationToken) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveCore` · L114–189

[Drilling.File/Correction/CAlignOffsetLogFile.cs:114–189](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Correction/CAlignOffsetLogFile.cs#L114-L189)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Correction.CAlignOffsetLogFile.SaveCore(Drilling.Common.Correction.ST_ALIGN_OFFSET_LOG, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Correction/CAlignOffsetLogFile.cs:3856:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| entry | Drilling.Common.Correction.ST_ALIGN_OFFSET_LOG | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Correction/CAlignOffsetLogFile.cs:112–112](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Correction/CAlignOffsetLogFile.cs#L112-L112) | SaveCore | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 116 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 117 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 117 | SafeRecipeName | resolved | string Drilling.File.Correction.CAlignOffsetLogFile.SafeRecipeName(string) · Drilling.File/Correction/CAlignOffsetLogFile.cs:193 |
| 118 | entry.ChangedAt.ToString | resolved | string System.DateTimeOffset.ToString(string?, System.IFormatProvider?) |
| 119 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 120 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 120 | Guid.NewGuid | resolved | System.Guid System.Guid.NewGuid() |
| 121 | (entry.CalculatedOffsets.Count > 0 ? entry.CalculatedOffsets : entry.Shots) .ToDictionary | resolved | System.Collections.Generic.Dictionary<(int CellNo, string ShotName), Drilling.Common.Recipe.ST_ALIGN_SHOT_OFFSET> System.Collections.Generic.IEnumerable<Drilling.Common.Recipe.ST_ALIGN_SHOT_OFFSET>.ToDictionary<Drilling.Common.Recipe.ST_ALIGN_SHOT_OFFSET, (int CellNo, string ShotName)>(System.Func<Drilling.Common.Recipe.ST_ALIGN_SHOT_OFFSET, (int CellNo, string ShotName)>) |
| 123 | entry.ExcludedOffsets.Select(shot => (shot.CellNo, shot.ShotName)).ToHashSet | resolved | System.Collections.Generic.HashSet<(int CellNo, string ShotName)> System.Collections.Generic.IEnumerable<(int CellNo, string ShotName)>.ToHashSet<(int CellNo, string ShotName)>() |
| 123 | entry.ExcludedOffsets.Select | resolved | System.Collections.Generic.IEnumerable<(int CellNo, string ShotName)> System.Collections.Generic.IEnumerable<Drilling.Common.Recipe.ST_ALIGN_SHOT_OFFSET>.Select<Drilling.Common.Recipe.ST_ALIGN_SHOT_OFFSET, (int CellNo, string ShotName)>(System.Func<Drilling.Common.Recipe.ST_ALIGN_SHOT_OFFSET, (int CellNo, string ShotName)>) |
| 126 | CCsvParser.Write | resolved | void Drilling.File.Parser.CCsvParser.Write(string, System.Collections.Generic.IReadOnlyList<string>, System.Collections.Generic.IEnumerable<System.Collections.Generic.IReadOnlyDictionary<string, string>>) · Drilling.File/Parser/CCsvParser.cs:58 |
| 126 | Rows | resolved | System.Collections.Generic.IEnumerable<System.Collections.Generic.IReadOnlyDictionary<string, string>> Rows() · Drilling.File/Correction/CAlignOffsetLogFile.cs:143 |
| 127 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 130 | System.IO.File.Move | resolved | void System.IO.File.Move(string, string) |
| 131 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 134 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 140 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 140 | System.IO.File.Delete | resolved | void System.IO.File.Delete(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(RootPath, SafeRecipeName(entry.RecipeName)) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SafeRecipeName(entry.RecipeName) |
| 117 | local-declaration | 지역 변수를 선언합니다: var directory = Path.Combine(RootPath, SafeRecipeName(entry.RecipeName)); |
| 117 | variable-initializer | 변수의 초기값을 지정합니다: directory = Path.Combine(RootPath, SafeRecipeName(entry.RecipeName)) |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entry.ChangedAt.ToString("yyMMdd_HHmmss", CultureInfo.InvariantCulture) |
| 118 | local-declaration | 지역 변수를 선언합니다: var name = entry.ChangedAt.ToString("yyMMdd_HHmmss", CultureInfo.InvariantCulture); |
| 118 | variable-initializer | 변수의 초기값을 지정합니다: name = entry.ChangedAt.ToString("yyMMdd_HHmmss", CultureInfo.InvariantCulture) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory, name + ".csv") |
| 119 | local-declaration | 지역 변수를 선언합니다: var path = Path.Combine(directory, name + ".csv"); |
| 119 | variable-initializer | 변수의 초기값을 지정합니다: path = Path.Combine(directory, name + ".csv") |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory, $".{Guid.NewGuid():N}.tmp") |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid() |
| 120 | local-declaration | 지역 변수를 선언합니다: var temporaryPath = Path.Combine(directory, $".{Guid.NewGuid():N}.tmp"); |
| 120 | variable-initializer | 변수의 초기값을 지정합니다: temporaryPath = Path.Combine(directory, $".{Guid.NewGuid():N}.tmp") |
| 121 | conditional-expression | 조건에 따라 결과식을 선택합니다: entry.CalculatedOffsets.Count > 0 ? entry.CalculatedOffsets : entry.Shots |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (entry.CalculatedOffsets.Count > 0 ? entry.CalculatedOffsets : entry.Shots) .ToDictionary(shot => (shot.CellNo, shot.ShotName)) |
| 121 | local-declaration | 지역 변수를 선언합니다: var calculated = (entry.CalculatedOffsets.Count > 0 ? entry.CalculatedOffsets : entry.Shots) .ToDictionary(shot => (shot.CellNo, shot.ShotName)); |
| 121 | variable-initializer | 변수의 초기값을 지정합니다: calculated = (entry.CalculatedOffsets.Count > 0 ? entry.CalculatedOffsets : entry.Shots) .ToDictionary(shot => (shot.CellNo, shot.ShotName)) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entry.ExcludedOffsets.Select(shot => (shot.CellNo, shot.ShotName)).ToHashSet() |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entry.ExcludedOffsets.Select(shot => (shot.CellNo, shot.ShotName)) |
| 123 | local-declaration | 지역 변수를 선언합니다: var excluded = entry.ExcludedOffsets.Select(shot => (shot.CellNo, shot.ShotName)).ToHashSet(); |
| 123 | variable-initializer | 변수의 초기값을 지정합니다: excluded = entry.ExcludedOffsets.Select(shot => (shot.CellNo, shot.ShotName)).ToHashSet() |
| 124 | try | 예외 처리 범위입니다: try |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Write(temporaryPath, Headers, Rows()) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rows() |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 128 | variable-initializer | 변수의 초기값을 지정합니다: duplicate = 1 |
| 128 | for | 초기화·조건·증감이 있는 반복입니다: for (var duplicate = 1; ; duplicate++) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Move(temporaryPath, path) |
| 130 | return | 호출자에게 값 또는 제어를 반환합니다: return path; |
| 130 | try | 예외 처리 범위입니다: try |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(path) |
| 131 | catch | 지정 예외를 처리합니다: catch (IOException) when (System.IO.File.Exists(path)) |
| 134 | assignment | 값을 대상에 대입합니다: path = Path.Combine(directory, $"{name}_{duplicate}.csv") |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory, $"{name}_{duplicate}.csv") |
| 138 | finally | 종료 정리 구간입니다: finally |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(temporaryPath) |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Delete(temporaryPath) |
| 140 | if | 조건에 따라 분기합니다: if (System.IO.File.Exists(temporaryPath)) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SaveCore"]
 N0["L124 try"]
 M -->|포함| N0
 N1["L128 for"]
 N0 -->|포함| N1
 N2["L130 try"]
 N1 -->|포함| N2
 N3["L131 catch"]
 N2 -->|포함| N3
 N4["L138 finally"]
 N0 -->|포함| N4
 N5["L140 if"]
 N4 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Rows` · L143–173

[Drilling.File/Correction/CAlignOffsetLogFile.cs:143–173](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Correction/CAlignOffsetLogFile.cs#L143-L173)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IEnumerable<System.Collections.Generic.IReadOnlyDictionary<string, string>> Rows() |
| 접근/수식자 | Private /  |
| 반환/값 타입 | System.Collections.Generic.IEnumerable<System.Collections.Generic.IReadOnlyDictionary<string, string>> |
| 소속 타입 | source:Drilling.File/Correction/CAlignOffsetLogFile.cs:3856:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Correction/CAlignOffsetLogFile.cs:126–126](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Correction/CAlignOffsetLogFile.cs#L126-L126) | Rows | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 147 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 148 | CommonRow | resolved | System.Collections.Generic.Dictionary<string, string> CommonRow(string, double, double, double?, double?) · Drilling.File/Correction/CAlignOffsetLogFile.cs:175 |
| 151 | Number | resolved | string Drilling.File.Correction.CAlignOffsetLogFile.Number(double?) · Drilling.File/Correction/CAlignOffsetLogFile.cs:191 |
| 152 | Number | resolved | string Drilling.File.Correction.CAlignOffsetLogFile.Number(double?) · Drilling.File/Correction/CAlignOffsetLogFile.cs:191 |
| 153 | Number | resolved | string Drilling.File.Correction.CAlignOffsetLogFile.Number(double?) · Drilling.File/Correction/CAlignOffsetLogFile.cs:191 |
| 154 | Number | resolved | string Drilling.File.Correction.CAlignOffsetLogFile.Number(double?) · Drilling.File/Correction/CAlignOffsetLogFile.cs:191 |
| 155 | Number | resolved | string Drilling.File.Correction.CAlignOffsetLogFile.Number(double?) · Drilling.File/Correction/CAlignOffsetLogFile.cs:191 |
| 156 | Number | resolved | string Drilling.File.Correction.CAlignOffsetLogFile.Number(double?) · Drilling.File/Correction/CAlignOffsetLogFile.cs:191 |
| 161 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 162 | CommonRow | resolved | System.Collections.Generic.Dictionary<string, string> CommonRow(string, double, double, double?, double?) · Drilling.File/Correction/CAlignOffsetLogFile.cs:175 |
| 163 | shot.CellNo.ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 165 | excluded.Contains | resolved | bool System.Collections.Generic.HashSet<(int CellNo, string ShotName)>.Contains((int CellNo, string ShotName)) |
| 166 | calculated.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<(int CellNo, string ShotName), Drilling.Common.Recipe.ST_ALIGN_SHOT_OFFSET>.TryGetValue((int CellNo, string ShotName), out Drilling.Common.Recipe.ST_ALIGN_SHOT_OFFSET) |
| 168 | Number | resolved | string Drilling.File.Correction.CAlignOffsetLogFile.Number(double?) · Drilling.File/Correction/CAlignOffsetLogFile.cs:191 |
| 169 | Number | resolved | string Drilling.File.Correction.CAlignOffsetLogFile.Number(double?) · Drilling.File/Correction/CAlignOffsetLogFile.cs:191 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 145 | foreach | 컬렉션 요소를 순회합니다: foreach (var key in entry.Keys) |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CommonRow("KEY", key.DesignX, key.DesignY, key.OffsetX, key.OffsetY) |
| 148 | local-declaration | 지역 변수를 선언합니다: var row = CommonRow("KEY", key.DesignX, key.DesignY, key.OffsetX, key.OffsetY); |
| 148 | variable-initializer | 변수의 초기값을 지정합니다: row = CommonRow("KEY", key.DesignX, key.DesignY, key.OffsetX, key.OffsetY) |
| 149 | assignment | 값을 대상에 대입합니다: row["KEY_NAME"] = key.Name |
| 150 | assignment | 값을 대상에 대입합니다: row["INCLUDED"] = key.Included ? "1" : "0" |
| 150 | conditional-expression | 조건에 따라 결과식을 선택합니다: key.Included ? "1" : "0" |
| 151 | assignment | 값을 대상에 대입합니다: row["BASE_X_MM"] = Number(key.BaseX) |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number(key.BaseX) |
| 152 | assignment | 값을 대상에 대입합니다: row["BASE_Y_MM"] = Number(key.BaseY) |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number(key.BaseY) |
| 153 | assignment | 값을 대상에 대입합니다: row["LAST_LOAD_X_MM"] = Number(key.LastLoadX) |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number(key.LastLoadX) |
| 154 | assignment | 값을 대상에 대입합니다: row["LAST_LOAD_Y_MM"] = Number(key.LastLoadY) |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number(key.LastLoadY) |
| 155 | assignment | 값을 대상에 대입합니다: row["BASE_LOAD_X_MM"] = Number(key.BaseX - key.LastLoadX) |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number(key.BaseX - key.LastLoadX) |
| 156 | assignment | 값을 대상에 대입합니다: row["BASE_LOAD_Y_MM"] = Number(key.BaseY - key.LastLoadY) |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number(key.BaseY - key.LastLoadY) |
| 157 | yield | 열거값/종료를 전달합니다: yield return row; |
| 159 | foreach | 컬렉션 요소를 순회합니다: foreach (var shot in entry.Shots) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CommonRow("SHOT", shot.DesignX, shot.DesignY, shot.X, shot.Y) |
| 162 | local-declaration | 지역 변수를 선언합니다: var row = CommonRow("SHOT", shot.DesignX, shot.DesignY, shot.X, shot.Y); |
| 162 | variable-initializer | 변수의 초기값을 지정합니다: row = CommonRow("SHOT", shot.DesignX, shot.DesignY, shot.X, shot.Y) |
| 163 | assignment | 값을 대상에 대입합니다: row["CELL_NO"] = shot.CellNo.ToString(CultureInfo.InvariantCulture) |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: shot.CellNo.ToString(CultureInfo.InvariantCulture) |
| 164 | assignment | 값을 대상에 대입합니다: row["SHOT_NAME"] = shot.ShotName |
| 165 | assignment | 값을 대상에 대입합니다: row["APPLY_STATUS"] = entry.IsInit ? "INIT" : excluded.Contains((shot.CellNo, shot.ShotName)) ? "EXCLUDED_KEEP" : "APPLIED" |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: excluded.Contains((shot.CellNo, shot.ShotName)) |
| 165 | conditional-expression | 조건에 따라 결과식을 선택합니다: entry.IsInit ? "INIT" : excluded.Contains((shot.CellNo, shot.ShotName)) ? "EXCLUDED_KEEP" : "APPLIED" |
| 165 | conditional-expression | 조건에 따라 결과식을 선택합니다: excluded.Contains((shot.CellNo, shot.ShotName)) ? "EXCLUDED_KEEP" : "APPLIED" |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: calculated.TryGetValue((shot.CellNo, shot.ShotName), out var result) |
| 166 | if | 조건에 따라 분기합니다: if (calculated.TryGetValue((shot.CellNo, shot.ShotName), out var result)) |
| 168 | assignment | 값을 대상에 대입합니다: row["CALCULATED_OFFSET_X_MM"] = Number(result.X) |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number(result.X) |
| 169 | assignment | 값을 대상에 대입합니다: row["CALCULATED_OFFSET_Y_MM"] = Number(result.Y) |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number(result.Y) |
| 171 | yield | 열거값/종료를 전달합니다: yield return row; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Rows"]
 N0["L145 foreach"]
 M -->|포함| N0
 N1["L159 foreach"]
 M -->|포함| N1
 N2["L166 if"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `CommonRow` · L175–188

[Drilling.File/Correction/CAlignOffsetLogFile.cs:175–188](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Correction/CAlignOffsetLogFile.cs#L175-L188)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, string> CommonRow(string, double, double, double?, double?) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, string> |
| 소속 타입 | source:Drilling.File/Correction/CAlignOffsetLogFile.cs:3856:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| type | string | None | False /  |
| x | double | None | False /  |
| y | double | None | False /  |
| offsetX | double? | None | False /  |
| offsetY | double? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Correction/CAlignOffsetLogFile.cs:148–148](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Correction/CAlignOffsetLogFile.cs#L148-L148) | CommonRow | False |
| [Drilling.File/Correction/CAlignOffsetLogFile.cs:162–162](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Correction/CAlignOffsetLogFile.cs#L162-L162) | CommonRow | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 175 | new | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary() |
| 180 | entry.ChangedAt.ToString | resolved | string System.DateTimeOffset.ToString(string?, System.IFormatProvider?) |
| 181 | .ToString | resolved | string System.DateTimeOffset.ToString(string?, System.IFormatProvider?) |
| 183 | Number | resolved | string Drilling.File.Correction.CAlignOffsetLogFile.Number(double?) · Drilling.File/Correction/CAlignOffsetLogFile.cs:191 |
| 185 | Number | resolved | string Drilling.File.Correction.CAlignOffsetLogFile.Number(double?) · Drilling.File/Correction/CAlignOffsetLogFile.cs:191 |
| 185 | Number | resolved | string Drilling.File.Correction.CAlignOffsetLogFile.Number(double?) · Drilling.File/Correction/CAlignOffsetLogFile.cs:191 |
| 187 | Number | resolved | string Drilling.File.Correction.CAlignOffsetLogFile.Number(double?) · Drilling.File/Correction/CAlignOffsetLogFile.cs:191 |
| 187 | Number | resolved | string Drilling.File.Correction.CAlignOffsetLogFile.Number(double?) · Drilling.File/Correction/CAlignOffsetLogFile.cs:191 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { ["RECIPE_NAME"] = entry.RecipeName, ["ACTION"] = entry.IsInit ? "Init" : "Apply", ["ALGORITHM"] = entry.IsInit ? "" : CAlignInterpolation.AlgorithmName, ["APPLIED_AT"] = entry.ChangedAt.ToString("O", CultureInfo.… |
| 177 | assignment | 값을 대상에 대입합니다: ["RECIPE_NAME"] = entry.RecipeName |
| 178 | assignment | 값을 대상에 대입합니다: ["ACTION"] = entry.IsInit ? "Init" : "Apply" |
| 178 | conditional-expression | 조건에 따라 결과식을 선택합니다: entry.IsInit ? "Init" : "Apply" |
| 179 | assignment | 값을 대상에 대입합니다: ["ALGORITHM"] = entry.IsInit ? "" : CAlignInterpolation.AlgorithmName |
| 179 | conditional-expression | 조건에 따라 결과식을 선택합니다: entry.IsInit ? "" : CAlignInterpolation.AlgorithmName |
| 180 | assignment | 값을 대상에 대입합니다: ["APPLIED_AT"] = entry.ChangedAt.ToString("O", CultureInfo.InvariantCulture) |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entry.ChangedAt.ToString("O", CultureInfo.InvariantCulture) |
| 181 | assignment | 값을 대상에 대입합니다: ["LAST_LOAD_TIME"] = entry.LastLoadedAt?.ToString("O", CultureInfo.InvariantCulture) ?? "" |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString("O", CultureInfo.InvariantCulture) |
| 182 | assignment | 값을 대상에 대입합니다: ["SOURCE"] = entry.LastLoadedAt is null ? "NOT_LOADED" : entry.IsSimulation ? "SIMULATION" : "MELSEC" |
| 182 | conditional-expression | 조건에 따라 결과식을 선택합니다: entry.LastLoadedAt is null ? "NOT_LOADED" : entry.IsSimulation ? "SIMULATION" : "MELSEC" |
| 182 | conditional-expression | 조건에 따라 결과식을 선택합니다: entry.IsSimulation ? "SIMULATION" : "MELSEC" |
| 183 | assignment | 값을 대상에 대입합니다: ["TOLERANCE_MM"] = Number(entry.Tolerance) |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number(entry.Tolerance) |
| 184 | assignment | 값을 대상에 대입합니다: ["ROW_TYPE"] = type |
| 185 | assignment | 값을 대상에 대입합니다: ["DESIGN_X_MM"] = Number(x) |
| 185 | assignment | 값을 대상에 대입합니다: ["DESIGN_Y_MM"] = Number(y) |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number(x) |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number(y) |
| 187 | assignment | 값을 대상에 대입합니다: ["OFFSET_X_MM"] = Number(offsetX) |
| 187 | assignment | 값을 대상에 대입합니다: ["OFFSET_Y_MM"] = Number(offsetY) |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number(offsetX) |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number(offsetY) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Number` · L191–191

[Drilling.File/Correction/CAlignOffsetLogFile.cs:191–191](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Correction/CAlignOffsetLogFile.cs#L191-L191)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Correction.CAlignOffsetLogFile.Number(double?) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Correction/CAlignOffsetLogFile.cs:3856:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Correction/CAlignOffsetLogFile.cs:151–151](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Correction/CAlignOffsetLogFile.cs#L151-L151) | Number | False |
| [Drilling.File/Correction/CAlignOffsetLogFile.cs:152–152](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Correction/CAlignOffsetLogFile.cs#L152-L152) | Number | False |
| [Drilling.File/Correction/CAlignOffsetLogFile.cs:153–153](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Correction/CAlignOffsetLogFile.cs#L153-L153) | Number | False |
| [Drilling.File/Correction/CAlignOffsetLogFile.cs:154–154](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Correction/CAlignOffsetLogFile.cs#L154-L154) | Number | False |
| [Drilling.File/Correction/CAlignOffsetLogFile.cs:155–155](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Correction/CAlignOffsetLogFile.cs#L155-L155) | Number | False |
| [Drilling.File/Correction/CAlignOffsetLogFile.cs:156–156](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Correction/CAlignOffsetLogFile.cs#L156-L156) | Number | False |
| [Drilling.File/Correction/CAlignOffsetLogFile.cs:168–168](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Correction/CAlignOffsetLogFile.cs#L168-L168) | Number | False |
| [Drilling.File/Correction/CAlignOffsetLogFile.cs:169–169](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Correction/CAlignOffsetLogFile.cs#L169-L169) | Number | False |
| [Drilling.File/Correction/CAlignOffsetLogFile.cs:183–183](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Correction/CAlignOffsetLogFile.cs#L183-L183) | Number | False |
| [Drilling.File/Correction/CAlignOffsetLogFile.cs:185–185](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Correction/CAlignOffsetLogFile.cs#L185-L185) | Number | False |
| [Drilling.File/Correction/CAlignOffsetLogFile.cs:185–185](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Correction/CAlignOffsetLogFile.cs#L185-L185) | Number | False |
| [Drilling.File/Correction/CAlignOffsetLogFile.cs:187–187](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Correction/CAlignOffsetLogFile.cs#L187-L187) | Number | False |
| [Drilling.File/Correction/CAlignOffsetLogFile.cs:187–187](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Correction/CAlignOffsetLogFile.cs#L187-L187) | Number | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 191 | CAlignShotOffsetData.FormatValue | resolved | string Drilling.Common.Recipe.CAlignShotOffsetData.FormatValue(double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:715 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CAlignShotOffsetData.FormatValue(number) |
| 191 | conditional-expression | 조건에 따라 결과식을 선택합니다: value is { } number ? CAlignShotOffsetData.FormatValue(number) : "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SafeRecipeName` · L193–204

[Drilling.File/Correction/CAlignOffsetLogFile.cs:193–204](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Correction/CAlignOffsetLogFile.cs#L193-L204)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.Correction.CAlignOffsetLogFile.SafeRecipeName(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/Correction/CAlignOffsetLogFile.cs:3856:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| name | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/Correction/CAlignOffsetLogFile.cs:117–117](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/Correction/CAlignOffsetLogFile.cs#L117-L117) | SafeRecipeName | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 195 | Path.GetInvalidFileNameChars | resolved | char[] System.IO.Path.GetInvalidFileNameChars() |
| 196 | new string(name.Select(character => invalid.Contains(character) &#124;&#124; char.IsControl(character) ? '_' : character).ToArray()) .Trim().TrimEnd | resolved | string string.TrimEnd(char) |
| 196 | new string(name.Select(character => invalid.Contains(character) &#124;&#124; char.IsControl(character) ? '_' : character).ToArray()) .Trim | resolved | string string.Trim() |
| 196 | new string | resolved | string.String(char[]?) |
| 196 | name.Select(character => invalid.Contains(character) &#124;&#124; char.IsControl(character) ? '_' : character).ToArray | resolved | char[] System.Collections.Generic.IEnumerable<char>.ToArray<char>() |
| 196 | name.Select | resolved | System.Collections.Generic.IEnumerable<char> System.Collections.Generic.IEnumerable<char>.Select<char, char>(System.Func<char, char>) |
| 196 | invalid.Contains | resolved | bool System.ReadOnlySpan<char>.Contains<char>(char) |
| 196 | char.IsControl | resolved | bool char.IsControl(char) |
| 198 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 198 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 199 | result.Split('.')[0].ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 199 | result.Split | resolved | string[] string.Split(char, System.StringSplitOptions) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetInvalidFileNameChars() |
| 195 | local-declaration | 지역 변수를 선언합니다: var invalid = Path.GetInvalidFileNameChars(); |
| 195 | variable-initializer | 변수의 초기값을 지정합니다: invalid = Path.GetInvalidFileNameChars() |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new string(name.Select(character => invalid.Contains(character) &#124;&#124; char.IsControl(character) ? '_' : character).ToArray()) |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: name.Select(character => invalid.Contains(character) &#124;&#124; char.IsControl(character) ? '_' : character).ToArray() |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: name.Select(character => invalid.Contains(character) &#124;&#124; char.IsControl(character) ? '_' : character) |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: invalid.Contains(character) |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: char.IsControl(character) |
| 196 | conditional-expression | 조건에 따라 결과식을 선택합니다: invalid.Contains(character) &#124;&#124; char.IsControl(character) ? '_' : character |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new string(name.Select(character => invalid.Contains(character) &#124;&#124; char.IsControl(character) ? '_' : character).ToArray()) .Trim().TrimEnd('.') |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new string(name.Select(character => invalid.Contains(character) &#124;&#124; char.IsControl(character) ? '_' : character).ToArray()) .Trim() |
| 196 | local-declaration | 지역 변수를 선언합니다: var result = new string(name.Select(character => invalid.Contains(character) &#124;&#124; char.IsControl(character) ? '_' : character).ToArray()) .Trim().TrimEnd('.'); |
| 196 | variable-initializer | 변수의 초기값을 지정합니다: result = new string(name.Select(character => invalid.Contains(character) &#124;&#124; char.IsControl(character) ? '_' : character).ToArray()) .Trim().TrimEnd('.') |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(result) |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("Align Offset 로그의 레시피명이 없습니다.") |
| 198 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(result)) |
| 198 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("Align Offset 로그의 레시피명이 없습니다."); |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: result.Split('.')[0].ToUpperInvariant() |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: result.Split('.') |
| 199 | if | 조건에 따라 분기합니다: if (result.Split('.')[0].ToUpperInvariant() is "CON" or "PRN" or "AUX" or "NUL" or "COM1" or "COM2" or "COM3" or "COM4" or "COM5" or "COM6" or "COM7" or "COM8" or "COM9" or "LPT1" or "LPT2" or "LPT3" or "LPT4" or "LPT5" or "…) |
| 202 | assignment | 값을 대상에 대입합니다: result = "_" + result |
| 203 | return | 호출자에게 값 또는 제어를 반환합니다: return result; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SafeRecipeName"]
 N0["L198 if"]
 M -->|포함| N0
 N1["L199 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.File/Correction/CAlignOffsetLogFile.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
