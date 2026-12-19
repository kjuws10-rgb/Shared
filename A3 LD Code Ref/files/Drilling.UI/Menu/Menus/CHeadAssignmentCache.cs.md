# Drilling.UI/Menu/Menus/CHeadAssignmentCache.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | f5126ea4caf51660a4c20e40aceaacddb32e705d |
| 원본 SHA256 | 44572f7f04c858437190c786bcbfc85537c03a7ae1f30517539e4392b6e846cf |
| 파일 분류 | code |
| 원본 크기/행 | 4,172 bytes / 79 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentCache.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../../diagrams/files/87692a4d7583b8caecf7.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CHeadAssignmentCache | ClassDeclaration | 6–79 | CHeadAssignmentCache |
| Scope | RecordStructDeclaration | 8–9 | Scope |
| Counts | RecordDeclaration | 10–10 | Counts |
| Entry | RecordDeclaration | 11–12 | Entry |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| _last | FieldDeclaration | L15–15 | System.Collections.Generic.Dictionary<int, Drilling.UI.Menu.Menus.CHeadAssignmentCache.Entry>? Drilling.UI.Menu.Menus.CHeadAssignmentCache._last |
| GetCounts | MethodDeclaration | L17–58 | Drilling.UI.Menu.Menus.CHeadAssignmentCache.Counts Drilling.UI.Menu.Menus.CHeadAssignmentCache.GetCounts(Drilling.UI.Menu.Menus.CHeadAssignmentCache.Scope, (double Start, double End, double Center)[], Drilling.Common.Recipe.ST_CELL_PATTERN_DEFINITION, System.Collections.Generic.IReadOnlyDictionary<int, long>) |
| FindHead | MethodDeclaration | L60–78 | int Drilling.UI.Menu.Menus.CHeadAssignmentCache.FindHead(double, (double Start, double End, double Center)[], long[]) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `_last` · L15–15

[Drilling.UI/Menu/Menus/CHeadAssignmentCache.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentCache.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<int, Drilling.UI.Menu.Menus.CHeadAssignmentCache.Entry>? Drilling.UI.Menu.Menus.CHeadAssignmentCache._last |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.Dictionary<int, Drilling.UI.Menu.Menus.CHeadAssignmentCache.Entry>? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CHeadAssignmentCache.cs:124:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetCounts` · L17–58

[Drilling.UI/Menu/Menus/CHeadAssignmentCache.cs:17–58](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentCache.cs#L17-L58)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CHeadAssignmentCache.Counts Drilling.UI.Menu.Menus.CHeadAssignmentCache.GetCounts(Drilling.UI.Menu.Menus.CHeadAssignmentCache.Scope, (double Start, double End, double Center)[], Drilling.Common.Recipe.ST_CELL_PATTERN_DEFINITION, System.Collections.Generic.IReadOnlyDictionary<int, long>) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CHeadAssignmentCache.Counts |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CHeadAssignmentCache.cs:124:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| scope | Drilling.UI.Menu.Menus.CHeadAssignmentCache.Scope | None | False /  |
| fields | (double Start, double End, double Center)[] | None | False /  |
| definition | Drilling.Common.Recipe.ST_CELL_PATTERN_DEFINITION | None | False /  |
| assigned | System.Collections.Generic.IReadOnlyDictionary<int, long> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:168–168](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L168-L168) | CHeadAssignmentCache.GetCounts | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 20 | new | resolved | System.Collections.Generic.Dictionary<int, Drilling.UI.Menu.Menus.CHeadAssignmentCache.Entry>.Dictionary() |
| 25 | cache.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<int, Drilling.UI.Menu.Menus.CHeadAssignmentCache.Entry>.TryGetValue(int, out Drilling.UI.Menu.Menus.CHeadAssignmentCache.Entry) |
| 26 | entry.Fields.AsSpan().SequenceEqual | resolved | bool System.ReadOnlySpan<(double Start, double End, double Center)>.SequenceEqual<(double Start, double End, double Center)>(System.ReadOnlySpan<(double Start, double End, double Center)>) |
| 26 | entry.Fields.AsSpan | resolved | System.Span<(double Start, double End, double Center)> (double Start, double End, double Center)[].AsSpan<(double Start, double End, double Center)>() |
| 26 | entry.Previous.AsSpan().SequenceEqual | resolved | bool System.ReadOnlySpan<long>.SequenceEqual<long>(System.ReadOnlySpan<long>) |
| 26 | entry.Previous.AsSpan | resolved | System.Span<long> long[].AsSpan<long>() |
| 29 | CCellPatternCalculator.Calculate | resolved | Drilling.Common.Recipe.ST_CELL_PATTERN_LAYOUT Drilling.Common.Recipe.CCellPatternCalculator.Calculate(Drilling.Common.Recipe.ST_CELL_PATTERN_DEFINITION) · Drilling.Common/Recipe/CCellPatternCalculator.cs:65 |
| 30 | assigned.Keys.ToDictionary | resolved | System.Collections.Generic.Dictionary<int, long> System.Collections.Generic.IEnumerable<int>.ToDictionary<int, int, long>(System.Func<int, int>, System.Func<int, long>) |
| 31 | new | resolved | Drilling.UI.Menu.Menus.CHeadAssignmentCache.Counts.Counts(long, long, System.Collections.Generic.IReadOnlyDictionary<int, long>, string?) · Drilling.UI/Menu/Menus/CHeadAssignmentCache.cs:10 |
| 33 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 34 | new | resolved | Drilling.UI.Menu.Menus.CHeadAssignmentCache.Counts.Counts(long, long, System.Collections.Generic.IReadOnlyDictionary<int, long>, string?) · Drilling.UI/Menu/Menus/CHeadAssignmentCache.cs:10 |
| 37 | scope.Shift.GetValueOrDefault | resolved | (double X, double Y) (double X, double Y)?.GetValueOrDefault() |
| 38 | previous.Clone | resolved | object System.Array.Clone() |
| 48 | FindHead | resolved | int Drilling.UI.Menu.Menus.CHeadAssignmentCache.FindHead(double, (double Start, double End, double Center)[], long[]) · Drilling.UI/Menu/Menus/CHeadAssignmentCache.cs:60 |
| 54 | new Counts | resolved | Drilling.UI.Menu.Menus.CHeadAssignmentCache.Counts.Counts(long, long, System.Collections.Generic.IReadOnlyDictionary<int, long>, string?) · Drilling.UI/Menu/Menus/CHeadAssignmentCache.cs:10 |
| 55 | cache.ContainsKey | resolved | bool System.Collections.Generic.Dictionary<int, Drilling.UI.Menu.Menus.CHeadAssignmentCache.Entry>.ContainsKey(int) |
| 55 | cache.Clear | resolved | void System.Collections.Generic.Dictionary<int, Drilling.UI.Menu.Menus.CHeadAssignmentCache.Entry>.Clear() |
| 56 | new | resolved | Drilling.UI.Menu.Menus.CHeadAssignmentCache.Entry.Entry(Drilling.UI.Menu.Menus.CHeadAssignmentCache.Scope, Drilling.Common.Recipe.ST_CELL_PATTERN_DEFINITION, (double Start, double End, double Center)[], long[], Drilling.UI.Menu.Menus.CHeadAssignmentCache.Counts) · Drilling.UI/Menu/Menus/CHeadAssignmentCache.cs:11 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 20 | assignment | 값을 대상에 대입합니다: _last ??= new() |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 20 | local-declaration | 지역 변수를 선언합니다: var cache = _last ??= new(); |
| 20 | variable-initializer | 변수의 초기값을 지정합니다: cache = _last ??= new() |
| 21 | local-declaration | 지역 변수를 선언합니다: int cell = definition.CellNo; |
| 21 | variable-initializer | 변수의 초기값을 지정합니다: cell = definition.CellNo |
| 23 | local-declaration | 지역 변수를 선언합니다: var previous = new long[fields.Length + 1]; |
| 23 | variable-initializer | 변수의 초기값을 지정합니다: previous = new long[fields.Length + 1] |
| 24 | assignment | 값을 대상에 대입합니다: previous[pair.Key] = pair.Value |
| 24 | foreach | 컬렉션 요소를 순회합니다: foreach (var pair in assigned) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cache.TryGetValue(cell, out var entry) |
| 25 | if | 조건에 따라 분기합니다: if (cache.TryGetValue(cell, out var entry) && entry.Scope == scope && entry.Definition == definition && entry.Fields.AsSpan().SequenceEqual(fields) && entry.Previous.AsSpan().SequenceEqual(previous)) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entry.Fields.AsSpan().SequenceEqual(fields) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entry.Fields.AsSpan() |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entry.Previous.AsSpan().SequenceEqual(previous) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entry.Previous.AsSpan() |
| 27 | return | 호출자에게 값 또는 제어를 반환합니다: return entry.Counts; |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCellPatternCalculator.Calculate(definition) |
| 29 | local-declaration | 지역 변수를 선언합니다: var layout = CCellPatternCalculator.Calculate(definition); |
| 29 | variable-initializer | 변수의 초기값을 지정합니다: layout = CCellPatternCalculator.Calculate(definition) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: assigned.Keys.ToDictionary(head => head, _ => 0L) |
| 30 | local-declaration | 지역 변수를 선언합니다: var counts = assigned.Keys.ToDictionary(head => head, _ => 0L); |
| 30 | variable-initializer | 변수의 초기값을 지정합니다: counts = assigned.Keys.ToDictionary(head => head, _ => 0L) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(0, 0, counts, layout.ValidationMessage) |
| 31 | if | 조건에 따라 분기합니다: if (!layout.IsValid) |
| 31 | return | 호출자에게 값 또는 제어를 반환합니다: return new(0, 0, counts, layout.ValidationMessage); |
| 32 | local-declaration | 지역 변수를 선언합니다: double radius = layout.BeamHalfSpanMillimeters + definition.PixelSizeMillimeters / 2.0; |
| 32 | variable-initializer | 변수의 초기값을 지정합니다: radius = layout.BeamHalfSpanMillimeters + definition.PixelSizeMillimeters / 2.0 |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(radius) |
| 33 | if | 조건에 따라 분기합니다: if (!double.IsFinite(radius) &#124;&#124; radius < 0) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(0, 0, counts, $"Cell{cell} preview radius must be a finite value greater than or equal to 0. Current value: {radius}") |
| 34 | return | 호출자에게 값 또는 제어를 반환합니다: return new(0, 0, counts, $"Cell{cell} preview radius must be a finite value greater than or equal to 0. Current value: {radius}"); |
| 36 | local-declaration | 지역 변수를 선언합니다: const double tolerance = 0.000001; |
| 36 | variable-initializer | 변수의 초기값을 지정합니다: tolerance = 0.000001 |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scope.Shift.GetValueOrDefault() |
| 37 | local-declaration | 지역 변수를 선언합니다: var shift = scope.Shift.GetValueOrDefault(); |
| 37 | variable-initializer | 변수의 초기값을 지정합니다: shift = scope.Shift.GetValueOrDefault() |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: previous.Clone() |
| 38 | local-declaration | 지역 변수를 선언합니다: var totals = (long[])previous.Clone(); |
| 38 | variable-initializer | 변수의 초기값을 지정합니다: totals = (long[])previous.Clone() |
| 39 | local-declaration | 지역 변수를 선언합니다: long unassigned = 0; |
| 39 | variable-initializer | 변수의 초기값을 지정합니다: unassigned = 0 |
| 40 | foreach | 컬렉션 요소를 순회합니다: foreach (var point in layout.ShotCenters) |
| 42 | local-declaration | 지역 변수를 선언합니다: double x = point.DesignX + shift.X; |
| 42 | variable-initializer | 변수의 초기값을 지정합니다: x = point.DesignX + shift.X |
| 43 | local-declaration | 지역 변수를 선언합니다: double y = point.DesignY - shift.Y; |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: y = point.DesignY - shift.Y |
| 44 | conditional-expression | 조건에 따라 결과식을 선택합니다: scope.Shift.HasValue ? x >= -tolerance && x <= scope.Width + tolerance && y >= -tolerance && y <= scope.Height + tolerance : x - radius >= 0 && x + radius <= scope.Width && y - radius >= 0 && y + radius <= scope.Height |
| 44 | local-declaration | 지역 변수를 선언합니다: bool inside = scope.Shift.HasValue ? x >= -tolerance && x <= scope.Width + tolerance && y >= -tolerance && y <= scope.Height + tolerance : x - radius >= 0 && x + radius <= scope.Width && y - radius >= 0 && y + radius <= scope.Heig |
| 44 | variable-initializer | 변수의 초기값을 지정합니다: inside = scope.Shift.HasValue ? x >= -tolerance && x <= scope.Width + tolerance && y >= -tolerance && y <= scope.Height + tolerance : x - radius >= 0 && x + radius <= scope.Width && y - radius >= 0 && y + radius <= scope.Height |
| 47 | continue | 다음 반복으로 진행합니다: continue; |
| 47 | if | 조건에 따라 분기합니다: if (!inside) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FindHead(x + scope.ReferenceX, fields, totals) |
| 48 | local-declaration | 지역 변수를 선언합니다: int head = FindHead(x + scope.ReferenceX, fields, totals); |
| 48 | variable-initializer | 변수의 초기값을 지정합니다: head = FindHead(x + scope.ReferenceX, fields, totals) |
| 49 | continue | 다음 반복으로 진행합니다: continue; |
| 49 | if | 조건에 따라 분기합니다: if (head == 0 &#124;&#124; (scope.Enabled & (1 << head)) == 0) |
| 53 | assignment | 값을 대상에 대입합니다: counts[head] = totals[head] - previous[head] |
| 53 | foreach | 컬렉션 요소를 순회합니다: foreach (int head in assigned.Keys) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Counts(layout.ShotCenters.Count, unassigned, counts) |
| 54 | local-declaration | 지역 변수를 선언합니다: var result = new Counts(layout.ShotCenters.Count, unassigned, counts); |
| 54 | variable-initializer | 변수의 초기값을 지정합니다: result = new Counts(layout.ShotCenters.Count, unassigned, counts) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cache.ContainsKey(cell) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cache.Clear() |
| 55 | if | 조건에 따라 분기합니다: if (cache.Count >= 256 && !cache.ContainsKey(cell)) |
| 56 | assignment | 값을 대상에 대입합니다: cache[cell] = new(scope, definition, fields, previous, result) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(scope, definition, fields, previous, result) |
| 57 | return | 호출자에게 값 또는 제어를 반환합니다: return result; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetCounts"]
 N0["L24 foreach"]
 M -->|포함| N0
 N1["L25 if"]
 M -->|포함| N1
 N2["L31 if"]
 M -->|포함| N2
 N3["L33 if"]
 M -->|포함| N3
 N4["L40 foreach"]
 M -->|포함| N4
 N5["L47 if"]
 N4 -->|포함| N5
 N6["L49 if"]
 N4 -->|포함| N6
 N7["L53 foreach"]
 M -->|포함| N7
 N8["L55 if"]
 M -->|포함| N8
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FindHead` · L60–78

[Drilling.UI/Menu/Menus/CHeadAssignmentCache.cs:60–78](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentCache.cs#L60-L78)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Menu.Menus.CHeadAssignmentCache.FindHead(double, (double Start, double End, double Center)[], long[]) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CHeadAssignmentCache.cs:124:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| x | double | None | False /  |
| fields | (double Start, double End, double Center)[] | None | False /  |
| totals | long[] | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CHeadAssignmentCache.cs:48–48](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentCache.cs#L48-L48) | FindHead | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 69 | Math.Abs | resolved | double System.Math.Abs(double) |
| 70 | distance.CompareTo | resolved | int double.CompareTo(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 62 | local-declaration | 지역 변수를 선언합니다: int best = 0; |
| 62 | variable-initializer | 변수의 초기값을 지정합니다: best = 0 |
| 63 | local-declaration | 지역 변수를 선언합니다: double nearest = 0; |
| 63 | variable-initializer | 변수의 초기값을 지정합니다: nearest = 0 |
| 65 | variable-initializer | 변수의 초기값을 지정합니다: i = 0 |
| 65 | for | 초기화·조건·증감이 있는 반복입니다: for (int i = 0; i < fields.Length; i++) |
| 67 | local-declaration | 지역 변수를 선언합니다: var field = fields[i]; |
| 67 | variable-initializer | 변수의 초기값을 지정합니다: field = fields[i] |
| 68 | continue | 다음 반복으로 진행합니다: continue; |
| 68 | if | 조건에 따라 분기합니다: if (x < field.Start &#124;&#124; x > field.End) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(x - field.Center) |
| 69 | local-declaration | 지역 변수를 선언합니다: double distance = Math.Abs(x - field.Center); |
| 69 | variable-initializer | 변수의 초기값을 지정합니다: distance = Math.Abs(x - field.Center) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: distance.CompareTo(nearest) |
| 70 | local-declaration | 지역 변수를 선언합니다: int order = distance.CompareTo(nearest); |
| 70 | variable-initializer | 변수의 초기값을 지정합니다: order = distance.CompareTo(nearest) |
| 71 | if | 조건에 따라 분기합니다: if (best == 0 &#124;&#124; order < 0 &#124;&#124; (order == 0 && totals[i + 1] < totals[best])) |
| 73 | assignment | 값을 대상에 대입합니다: best = i + 1 |
| 74 | assignment | 값을 대상에 대입합니다: nearest = distance |
| 77 | return | 호출자에게 값 또는 제어를 반환합니다: return best; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FindHead"]
 N0["L65 for"]
 M -->|포함| N0
 N1["L68 if"]
 N0 -->|포함| N1
 N2["L71 if"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/Drilling.UI/Menu/Menus/CHeadAssignmentCache.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
