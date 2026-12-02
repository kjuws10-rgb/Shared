# Drilling.Common/Review/ManualInspection/CFineOffsetInterpolator.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 20f78e62955134bfb69f97bca39bf93ccfaaa30f |
| 원본 SHA256 | 90d71f0330d9b6f5e82369b742df3cc3082440b576ce9f72767afea2b94dc1c1 |
| 파일 분류 | code |
| 원본 크기/행 | 4,359 bytes / 86 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/ManualInspection/CFineOffsetInterpolator.cs) |

## 파일의 역할과 읽는 순서

리뷰 계획·측정·결과 해석 계층입니다. 물리 이동 좌표와 Vision 식별 패킷, 측정 저장의 역할을 별도로 확인합니다.

![파일 관계도](../../../../diagrams/files/fa763ee6bedf3a04a497.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| ST_FINE_INTERPOLATION_POINT | RecordStructDeclaration | 4–5 | ST_FINE_INTERPOLATION_POINT |
| ST_FINE_INTERPOLATION_RESULT | RecordStructDeclaration | 8–8 | ST_FINE_INTERPOLATION_RESULT |
| CFineOffsetInterpolator | ClassDeclaration | 14–86 | CFineOffsetInterpolator |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| Calculate | MethodDeclaration | L16–55 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_RESULT<T>> Drilling.Common.Review.ManualInspection.CFineOffsetInterpolator.Calculate<T>(System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>>, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>>) |
| ColumnKey | MethodDeclaration | L57–58 | (int Cell, double X) Drilling.Common.Review.ManualInspection.CFineOffsetInterpolator.ColumnKey<T>(Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>) |
| Interpolate | MethodDeclaration | L60–85 | double Drilling.Common.Review.ManualInspection.CFineOffsetInterpolator.Interpolate<T>(Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>[], double[], double) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `Calculate` · L16–55

[Drilling.Common/Review/ManualInspection/CFineOffsetInterpolator.cs:16–55](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/ManualInspection/CFineOffsetInterpolator.cs#L16-L55)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_RESULT<T>> Drilling.Common.Review.ManualInspection.CFineOffsetInterpolator.Calculate<T>(System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>>, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>>) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_RESULT<T>> |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CFineOffsetInterpolator.cs:578:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| targets | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>> | None | False /  |
| measurements | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/CReviewManager.cs:3651–3651](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/CReviewManager.cs#L3651-L3651) | CFineOffsetInterpolator.Calculate | False |
| [Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:575–575](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L575-L575) | CFineOffsetInterpolator.Calculate | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 20 | ArgumentNullException.ThrowIfNull | resolved | void System.ArgumentNullException.ThrowIfNull(object?, string?) |
| 21 | ArgumentNullException.ThrowIfNull | resolved | void System.ArgumentNullException.ThrowIfNull(object?, string?) |
| 23 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 24 | measurements.Concat(targets).Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>>.Any<Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>>(System.Func<Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>, bool>) |
| 24 | measurements.Concat | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>>.Concat<Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>>(System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>>) |
| 24 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 24 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 25 | measurements.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>>.Any<Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>>(System.Func<Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>, bool>) |
| 25 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 25 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 26 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 28 | measurements .GroupBy(ColumnKey) .ToDictionary | resolved | System.Collections.Generic.Dictionary<(int Cell, double X), Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>[]> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int Cell, double X), Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>>>.ToDictionary<System.Linq.IGrouping<(int Cell, double X), Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>>, (int Cell, double X), Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>[]>(System.Func<System.Linq.IGrouping<(int Cell, double X), Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>>, (int Cell, double X)>, System.Func<System.Linq.IGrouping<(int Cell, double X), Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>>, Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>[]>) |
| 28 | measurements .GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int Cell, double X), Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>>> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>>.GroupBy<Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>, (int Cell, double X)>(System.Func<Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>, (int Cell, double X)>) |
| 30 | group.OrderBy(point => point.DesignY).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>>.ToArray<Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>>() |
| 30 | group.OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>>.OrderBy<Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>, double>(System.Func<Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>, double>) |
| 31 | new List<ST_FINE_INTERPOLATION_RESULT<T>> | resolved | System.Collections.Generic.List<Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_RESULT<T>>.List() |
| 32 | targets.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int Cell, double X), Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>>> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>>.GroupBy<Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>, (int Cell, double X)>(System.Func<Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>, (int Cell, double X)>) |
| 35 | columns.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<(int Cell, double X), Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>[]>.TryGetValue((int Cell, double X), out Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>[]) |
| 37 | anchors.Select(point => Math.Round(point.DesignY, 6)).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<double>.Count<double>() |
| 37 | anchors.Select(point => Math.Round(point.DesignY, 6)).Distinct | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<double>.Distinct<double>() |
| 37 | anchors.Select | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>>.Select<Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>, double>(System.Func<Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>, double>) |
| 37 | Math.Round | resolved | double System.Math.Round(double, int) |
| 38 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 40 | anchors.Select(point => point.ErrorX).ToArray | resolved | double[] System.Collections.Generic.IEnumerable<double>.ToArray<double>() |
| 40 | anchors.Select | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>>.Select<Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>, double>(System.Func<Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>, double>) |
| 41 | anchors.Select(point => point.ErrorY).ToArray | resolved | double[] System.Collections.Generic.IEnumerable<double>.ToArray<double>() |
| 41 | anchors.Select | resolved | System.Collections.Generic.IEnumerable<double> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>>.Select<Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>, double>(System.Func<Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>, double>) |
| 44 | Interpolate | resolved | double Drilling.Common.Review.ManualInspection.CFineOffsetInterpolator.Interpolate<T>(Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>[], double[], double) · Drilling.Common/Review/ManualInspection/CFineOffsetInterpolator.cs:60 |
| 45 | Interpolate | resolved | double Drilling.Common.Review.ManualInspection.CFineOffsetInterpolator.Interpolate<T>(Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>[], double[], double) · Drilling.Common/Review/ManualInspection/CFineOffsetInterpolator.cs:60 |
| 46 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 46 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 47 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 48 | result.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_RESULT<T>>.Add(Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_RESULT<T>) |
| 48 | new | resolved | Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_RESULT<T>.ST_FINE_INTERPOLATION_RESULT(T, double, double) · Drilling.Common/Review/ManualInspection/CFineOffsetInterpolator.cs:8 |
| 53 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ArgumentNullException.ThrowIfNull(targets) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ArgumentNullException.ThrowIfNull(measurements) |
| 22 | if | 조건에 따라 분기합니다: if (measurements.Count == 0) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("검사 결과가 없습니다.") |
| 23 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("검사 결과가 없습니다."); |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: measurements.Concat(targets).Any(point => !double.IsFinite(point.DesignX) &#124;&#124; !double.IsFinite(point.DesignY)) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: measurements.Concat(targets) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(point.DesignX) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(point.DesignY) |
| 24 | if | 조건에 따라 분기합니다: if (measurements.Concat(targets).Any(point => !double.IsFinite(point.DesignX) &#124;&#124; !double.IsFinite(point.DesignY)) &#124;&#124; measurements.Any(point => !double.IsFinite(point.ErrorX) &#124;&#124; !double.IsFinite(point.ErrorY))) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: measurements.Any(point => !double.IsFinite(point.ErrorX) &#124;&#124; !double.IsFinite(point.ErrorY)) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(point.ErrorX) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(point.ErrorY) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Shot 좌표 또는 검사 결과가 올바르지 않습니다.") |
| 26 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Shot 좌표 또는 검사 결과가 올바르지 않습니다."); |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: measurements .GroupBy(ColumnKey) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: measurements .GroupBy(ColumnKey) .ToDictionary(group => group.Key, group => group.OrderBy(point => point.DesignY).ToArray()) |
| 28 | local-declaration | 지역 변수를 선언합니다: var columns = measurements .GroupBy(ColumnKey) .ToDictionary(group => group.Key, group => group.OrderBy(point => point.DesignY).ToArray()); |
| 28 | variable-initializer | 변수의 초기값을 지정합니다: columns = measurements .GroupBy(ColumnKey) .ToDictionary(group => group.Key, group => group.OrderBy(point => point.DesignY).ToArray()) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.OrderBy(point => point.DesignY).ToArray() |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: group.OrderBy(point => point.DesignY) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<ST_FINE_INTERPOLATION_RESULT<T>>() |
| 31 | local-declaration | 지역 변수를 선언합니다: var result = new List<ST_FINE_INTERPOLATION_RESULT<T>>(); |
| 31 | variable-initializer | 변수의 초기값을 지정합니다: result = new List<ST_FINE_INTERPOLATION_RESULT<T>>() |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.GroupBy(ColumnKey) |
| 32 | foreach | 컬렉션 요소를 순회합니다: foreach (var column in targets.GroupBy(ColumnKey)) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: columns.TryGetValue(column.Key, out var anchors) |
| 35 | if | 조건에 따라 분기합니다: if (!columns.TryGetValue(column.Key, out var anchors)) |
| 36 | continue | 다음 반복으로 진행합니다: continue; |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => Math.Round(point.DesignY, 6)).Distinct().Count() |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => Math.Round(point.DesignY, 6)).Distinct() |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => Math.Round(point.DesignY, 6)) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Round(point.DesignY, 6) |
| 37 | if | 조건에 따라 분기합니다: if (anchors.Select(point => Math.Round(point.DesignY, 6)).Distinct().Count() != anchors.Length) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Cell{column.Key.Cell:00}의 같은 열/Y에 중복 검사 결과가 있습니다.") |
| 38 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Cell{column.Key.Cell:00}의 같은 열/Y에 중복 검사 결과가 있습니다."); |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => point.ErrorX).ToArray() |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => point.ErrorX) |
| 40 | local-declaration | 지역 변수를 선언합니다: var xs = anchors.Select(point => point.ErrorX).ToArray(); |
| 40 | variable-initializer | 변수의 초기값을 지정합니다: xs = anchors.Select(point => point.ErrorX).ToArray() |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => point.ErrorY).ToArray() |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: anchors.Select(point => point.ErrorY) |
| 41 | local-declaration | 지역 변수를 선언합니다: var ys = anchors.Select(point => point.ErrorY).ToArray(); |
| 41 | variable-initializer | 변수의 초기값을 지정합니다: ys = anchors.Select(point => point.ErrorY).ToArray() |
| 42 | foreach | 컬렉션 요소를 순회합니다: foreach (var target in column) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interpolate(anchors, xs, target.DesignY) |
| 44 | local-declaration | 지역 변수를 선언합니다: var x = Interpolate(anchors, xs, target.DesignY); |
| 44 | variable-initializer | 변수의 초기값을 지정합니다: x = Interpolate(anchors, xs, target.DesignY) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interpolate(anchors, ys, target.DesignY) |
| 45 | local-declaration | 지역 변수를 선언합니다: var y = Interpolate(anchors, ys, target.DesignY); |
| 45 | variable-initializer | 변수의 초기값을 지정합니다: y = Interpolate(anchors, ys, target.DesignY) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(x) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(y) |
| 46 | if | 조건에 따라 분기합니다: if (!double.IsFinite(x) &#124;&#124; !double.IsFinite(y)) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("FINE 보간 결과가 올바르지 않습니다.") |
| 47 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("FINE 보간 결과가 올바르지 않습니다."); |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: result.Add(new(target.Value, x, y)) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(target.Value, x, y) |
| 52 | if | 조건에 따라 분기합니다: if (result.Count == 0) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("적용할 Shot이 없습니다.") |
| 53 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("적용할 Shot이 없습니다."); |
| 54 | return | 호출자에게 값 또는 제어를 반환합니다: return result; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Calculate"]
 N0["L22 if"]
 M -->|포함| N0
 N1["L24 if"]
 M -->|포함| N1
 N2["L32 foreach"]
 M -->|포함| N2
 N3["L35 if"]
 N2 -->|포함| N3
 N4["L37 if"]
 N2 -->|포함| N4
 N5["L42 foreach"]
 N2 -->|포함| N5
 N6["L46 if"]
 N5 -->|포함| N6
 N7["L52 if"]
 M -->|포함| N7
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ColumnKey` · L57–58

[Drilling.Common/Review/ManualInspection/CFineOffsetInterpolator.cs:57–58](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/ManualInspection/CFineOffsetInterpolator.cs#L57-L58)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (int Cell, double X) Drilling.Common.Review.ManualInspection.CFineOffsetInterpolator.ColumnKey<T>(Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | (int Cell, double X) |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CFineOffsetInterpolator.cs:578:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 58 | Math.Round | resolved | double System.Math.Round(double, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Round(point.DesignX, 6) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Interpolate` · L60–85

[Drilling.Common/Review/ManualInspection/CFineOffsetInterpolator.cs:60–85](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/ManualInspection/CFineOffsetInterpolator.cs#L60-L85)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Review.ManualInspection.CFineOffsetInterpolator.Interpolate<T>(Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>[], double[], double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CFineOffsetInterpolator.cs:578:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| anchors | Drilling.Common.Review.ManualInspection.ST_FINE_INTERPOLATION_POINT<T>[] | None | False /  |
| values | double[] | None | False /  |
| y | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/ManualInspection/CFineOffsetInterpolator.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/ManualInspection/CFineOffsetInterpolator.cs#L44-L44) | Interpolate | False |
| [Drilling.Common/Review/ManualInspection/CFineOffsetInterpolator.cs:45–45](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/ManualInspection/CFineOffsetInterpolator.cs#L45-L45) | Interpolate | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 71 | Math.Abs | resolved | double System.Math.Abs(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 62 | if | 조건에 따라 분기합니다: if (anchors.Length == 1) |
| 63 | return | 호출자에게 값 또는 제어를 반환합니다: return values[0]; |
| 64 | local-declaration | 지역 변수를 선언합니다: var origin = anchors[0].DesignY; |
| 64 | variable-initializer | 변수의 초기값을 지정합니다: origin = anchors[0].DesignY |
| 65 | local-declaration | 지역 변수를 선언합니다: var range = anchors[^1].DesignY - origin; |
| 65 | variable-initializer | 변수의 초기값을 지정합니다: range = anchors[^1].DesignY - origin |
| 66 | local-declaration | 지역 변수를 선언합니다: var at = (y - origin) / range; |
| 66 | variable-initializer | 변수의 초기값을 지정합니다: at = (y - origin) / range |
| 67 | local-declaration | 지역 변수를 선언합니다: var sum = 0.0; |
| 67 | variable-initializer | 변수의 초기값을 지정합니다: sum = 0.0 |
| 69 | variable-initializer | 변수의 초기값을 지정합니다: i = 0 |
| 69 | for | 초기화·조건·증감이 있는 반복입니다: for (var i = 0; i < anchors.Length; i++) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(y - anchors[i].DesignY) |
| 71 | if | 조건에 따라 분기합니다: if (Math.Abs(y - anchors[i].DesignY) < 1e-9) |
| 72 | return | 호출자에게 값 또는 제어를 반환합니다: return values[i]; |
| 73 | local-declaration | 지역 변수를 선언합니다: var node = (anchors[i].DesignY - origin) / range; |
| 73 | variable-initializer | 변수의 초기값을 지정합니다: node = (anchors[i].DesignY - origin) / range |
| 74 | local-declaration | 지역 변수를 선언합니다: var basis = 1.0; |
| 74 | variable-initializer | 변수의 초기값을 지정합니다: basis = 1.0 |
| 75 | variable-initializer | 변수의 초기값을 지정합니다: j = 0 |
| 75 | for | 초기화·조건·증감이 있는 반복입니다: for (var j = 0; j < anchors.Length; j++) |
| 77 | if | 조건에 따라 분기합니다: if (i == j) |
| 78 | continue | 다음 반복으로 진행합니다: continue; |
| 79 | local-declaration | 지역 변수를 선언합니다: var other = (anchors[j].DesignY - origin) / range; |
| 79 | variable-initializer | 변수의 초기값을 지정합니다: other = (anchors[j].DesignY - origin) / range |
| 80 | assignment | 값을 대상에 대입합니다: basis *= (at - other) / (node - other) |
| 82 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: sum += basis * values[i] |
| 84 | return | 호출자에게 값 또는 제어를 반환합니다: return sum; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Interpolate"]
 N0["L62 if"]
 M -->|포함| N0
 N1["L69 for"]
 M -->|포함| N1
 N2["L71 if"]
 N1 -->|포함| N2
 N3["L75 for"]
 N1 -->|포함| N3
 N4["L77 if"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/Drilling.Common/Review/ManualInspection/CFineOffsetInterpolator.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
