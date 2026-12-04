# tests/ManualInspection/ExternalResultsHarness/HardeningCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 1ae1e0ec14397888be6f3d084c575f7c210c34af |
| 원본 SHA256 | d246996dc4c755a493adb15c7bb2884ec30c00f83f8f1f016bf19f413990798f |
| 파일 분류 | code |
| 원본 크기/행 | 6,196 bytes / 88 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/ExternalResultsHarness/HardeningCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/72cc90216abdbb148a1d.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 3–88 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunHardeningChecks | MethodDeclaration | L5–87 | void Program.RunHardeningChecks() |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunHardeningChecks` · L5–87

[tests/ManualInspection/ExternalResultsHarness/HardeningCases.cs:5–87](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/ExternalResultsHarness/HardeningCases.cs#L5-L87)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunHardeningChecks() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/ExternalResultsHarness/HardeningCases.cs:33:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 7 | Check | candidate | OverloadResolutionFailure |
| 7 | True | candidate | OverloadResolutionFailure |
| 7 | Merge | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 7 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 7 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 8 | Check | candidate | OverloadResolutionFailure |
| 9 | True | candidate | OverloadResolutionFailure |
| 9 | Merge(File("later-file.csv", Row() with { SavedAt = Start.AddTicks(-1) }, Row(2, minute: 5))).Rows.Keys.Single().Contains | resolved | bool string.Contains(string) |
| 9 | Merge(File("later-file.csv", Row() with { SavedAt = Start.AddTicks(-1) }, Row(2, minute: 5))).Rows.Keys.Single | resolved | string System.Collections.Generic.IEnumerable<string>.Single<string>() |
| 9 | Merge | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 9 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 9 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 9 | Start.AddTicks | resolved | System.DateTimeOffset System.DateTimeOffset.AddTicks(long) |
| 9 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 10 | Merge | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 10 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 10 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 10 | Start.AddTicks | resolved | System.DateTimeOffset System.DateTimeOffset.AddTicks(long) |
| 10 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 11 | Check | candidate | OverloadResolutionFailure |
| 13 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 13 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 13 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 14 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 14 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 15 | Merge | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 16 | True | candidate | OverloadResolutionFailure |
| 16 | CManualInspectionResultProjection.RowKey | resolved | string Drilling.Common.Review.CManualInspectionResultProjection.RowKey(int, string, int) · Drilling.Common/Review/CManualInspectionResultProjection.cs:30 |
| 16 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |
| 18 | Check | candidate | OverloadResolutionFailure |
| 20 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 20 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 20 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 20 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 20 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 20 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 21 | Merge(files).Rows.OrderBy(p => p.Key).Select(p => (p.Key, p.Value.Row, p.Value.FilePath)).ToArray | resolved | (string Key, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW Row, string FilePath)[] System.Collections.Generic.IEnumerable<(string Key, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW Row, string FilePath)>.ToArray<(string Key, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW Row, string FilePath)>() |
| 21 | Merge(files).Rows.OrderBy(p => p.Key).Select | resolved | System.Collections.Generic.IEnumerable<(string Key, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW Row, string FilePath)> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>>.Select<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>, (string Key, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW Row, string FilePath)>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>, (string Key, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW Row, string FilePath)>) |
| 21 | Merge(files).Rows.OrderBy | resolved | System.Linq.IOrderedEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>>.OrderBy<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>, string>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>, string>) |
| 21 | Merge | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 22 | files.Reverse().ToArray | resolved | Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA>.ToArray<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA>() |
| 22 | files.Reverse | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA> Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA[].Reverse<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA>() |
| 23 | True | candidate | OverloadResolutionFailure |
| 23 | Merge(permutation).Rows.OrderBy(p => p.Key).Select(p => (p.Key, p.Value.Row, p.Value.FilePath)).SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<(string Key, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW Row, string FilePath)>.SequenceEqual<(string Key, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW Row, string FilePath)>(System.Collections.Generic.IEnumerable<(string Key, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW Row, string FilePath)>) |
| 23 | Merge(permutation).Rows.OrderBy(p => p.Key).Select | resolved | System.Collections.Generic.IEnumerable<(string Key, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW Row, string FilePath)> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>>.Select<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>, (string Key, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW Row, string FilePath)>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>, (string Key, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW Row, string FilePath)>) |
| 23 | Merge(permutation).Rows.OrderBy | resolved | System.Linq.IOrderedEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>>.OrderBy<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>, string>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>, string>) |
| 23 | Merge | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | Check | candidate | OverloadResolutionFailure |
| 27 | Merge | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 28 | True | candidate | OverloadResolutionFailure |
| 30 | Check | candidate | OverloadResolutionFailure |
| 32 | Merge | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | True | candidate | OverloadResolutionFailure |
| 33 | result.Rows.Values.Single | resolved | Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>.Single<Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>() |
| 35 | Check | candidate | OverloadResolutionFailure |
| 37 | Merge | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | True | candidate | OverloadResolutionFailure |
| 38 | result.Rows.Values.Single | resolved | Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>.Single<Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>() |
| 40 | Check | candidate | OverloadResolutionFailure |
| 42 | Merge | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | True | candidate | OverloadResolutionFailure |
| 45 | Check | candidate | OverloadResolutionFailure |
| 48 | True | candidate | OverloadResolutionFailure |
| 48 | CManualInspectionResultProjection.Merge | resolved | Drilling.Common.Review.ST_MANUAL_RESULT_PROJECTION Drilling.Common.Review.CManualInspectionResultProjection.Merge(Drilling.Common.Review.ST_MANUAL_RESULT_FRAME, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT>, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>) · Drilling.Common/Review/CManualInspectionResultProjection.cs:43 |
| 48 | new | resolved | Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT.ST_MANUAL_EXTERNAL_RESULT(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA, string) · Drilling.Common/Review/CManualInspectionResultProjection.cs:20 |
| 48 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | Target | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | Check | candidate | OverloadResolutionFailure |
| 53 | True | candidate | OverloadResolutionFailure |
| 53 | CManualInspectionResultProjection.Merge | resolved | Drilling.Common.Review.ST_MANUAL_RESULT_PROJECTION Drilling.Common.Review.CManualInspectionResultProjection.Merge(Drilling.Common.Review.ST_MANUAL_RESULT_FRAME, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT>, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>) · Drilling.Common/Review/CManualInspectionResultProjection.cs:43 |
| 53 | new | resolved | Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT.ST_MANUAL_EXTERNAL_RESULT(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA, string) · Drilling.Common/Review/CManualInspectionResultProjection.cs:20 |
| 53 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | Target | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | Check | candidate | OverloadResolutionFailure |
| 57 | Target | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | True | candidate | OverloadResolutionFailure |
| 59 | CManualInspectionResultProjection.Merge | resolved | Drilling.Common.Review.ST_MANUAL_RESULT_PROJECTION Drilling.Common.Review.CManualInspectionResultProjection.Merge(Drilling.Common.Review.ST_MANUAL_RESULT_FRAME, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT>, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>) · Drilling.Common/Review/CManualInspectionResultProjection.cs:43 |
| 59 | new | resolved | Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT.ST_MANUAL_EXTERNAL_RESULT(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA, string) · Drilling.Common/Review/CManualInspectionResultProjection.cs:20 |
| 59 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | Check | candidate | OverloadResolutionFailure |
| 62 | True | candidate | OverloadResolutionFailure |
| 62 | Merge | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | Check | candidate | OverloadResolutionFailure |
| 65 | Merge | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | True | candidate | OverloadResolutionFailure |
| 66 | result.Rows.Values.Single | resolved | Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>.Single<Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>() |
| 68 | Check | candidate | OverloadResolutionFailure |
| 70 | Merge | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | True | candidate | OverloadResolutionFailure |
| 71 | result.Rows.Values.Single | resolved | Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>.Single<Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>() |
| 71 | result.Rows.Values.Single | resolved | Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>.Single<Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>() |
| 73 | Check | candidate | OverloadResolutionFailure |
| 75 | CManualInspectionResultProjection.Merge | resolved | Drilling.Common.Review.ST_MANUAL_RESULT_PROJECTION Drilling.Common.Review.CManualInspectionResultProjection.Merge(Drilling.Common.Review.ST_MANUAL_RESULT_FRAME, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT>, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>) · Drilling.Common/Review/CManualInspectionResultProjection.cs:43 |
| 76 | new | resolved | Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT.ST_MANUAL_EXTERNAL_RESULT(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA, string) · Drilling.Common/Review/CManualInspectionResultProjection.cs:20 |
| 76 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | new | resolved | Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT.ST_MANUAL_EXTERNAL_RESULT(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA, string) · Drilling.Common/Review/CManualInspectionResultProjection.cs:20 |
| 76 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | new | resolved | Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT.ST_MANUAL_EXTERNAL_RESULT(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA, string) · Drilling.Common/Review/CManualInspectionResultProjection.cs:20 |
| 76 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | Target | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | Target | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | Target | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 78 | True | candidate | OverloadResolutionFailure |
| 78 | merged.Rows.Values.Select(p => (p.FilePath, p.Origin)).ToHashSet().SetEquals | resolved | bool System.Collections.Generic.HashSet<(string FilePath, string Origin)>.SetEquals(System.Collections.Generic.IEnumerable<(string FilePath, string Origin)>) |
| 78 | merged.Rows.Values.Select(p => (p.FilePath, p.Origin)).ToHashSet | resolved | System.Collections.Generic.HashSet<(string FilePath, string Origin)> System.Collections.Generic.IEnumerable<(string FilePath, string Origin)>.ToHashSet<(string FilePath, string Origin)>() |
| 78 | merged.Rows.Values.Select | resolved | System.Collections.Generic.IEnumerable<(string FilePath, string Origin)> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>.Select<Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION, (string FilePath, string Origin)>(System.Func<Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION, (string FilePath, string Origin)>) |
| 80 | Check | candidate | OverloadResolutionFailure |
| 83 | CManualInspectionResultProjection.Merge | resolved | Drilling.Common.Review.ST_MANUAL_RESULT_PROJECTION Drilling.Common.Review.CManualInspectionResultProjection.Merge(Drilling.Common.Review.ST_MANUAL_RESULT_FRAME, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT>, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>) · Drilling.Common/Review/CManualInspectionResultProjection.cs:43 |
| 83 | new | resolved | Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT.ST_MANUAL_EXTERNAL_RESULT(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA, string) · Drilling.Common/Review/CManualInspectionResultProjection.cs:20 |
| 83 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | Target | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | Target | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | True | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 7 | assignment | 값을 대상에 대입합니다: SavedAt = Start |
| 7 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("hardening_run_cutoff_exact_time_is_inclusive", () => True(Merge(File("at-cutoff.csv", Row() with { SavedAt = Start })).Rows.Count == 1)) |
| 7 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Merge(File("at-cutoff.csv", Row() with { SavedAt = Start })).Rows.Count == 1) |
| 7 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("at-cutoff.csv", Row() with { SavedAt = Start })) |
| 7 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("at-cutoff.csv", Row() with { SavedAt = Start }) |
| 7 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row() |
| 8 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("hardening_one_tick_before_cutoff_cannot_enter_through_later_file", () => True(Merge(File("later-file.csv", Row() with { SavedAt = Start.AddTicks(-1) }, Row(2, minute: 5))).Rows.Keys.Single().Contains("B11") && Mer… |
| 9 | assignment | 값을 대상에 대입합니다: SavedAt = Start.AddTicks(-1) |
| 9 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("later-file.csv", Row() with { SavedAt = Start.AddTicks(-1) }, Row(2, minute: 5))).Rows.Keys.Single().Contains("B11") |
| 9 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("later-file.csv", Row() with { SavedAt = Start.AddTicks(-1) }, Row(2, minute: 5))).Rows.Keys.Single() |
| 9 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("later-file.csv", Row() with { SavedAt = Start.AddTicks(-1) }, Row(2, minute: 5))) |
| 9 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("later-file.csv", Row() with { SavedAt = Start.AddTicks(-1) }, Row(2, minute: 5)) |
| 9 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row() |
| 9 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Start.AddTicks(-1) |
| 9 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(2, minute: 5) |
| 9 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Merge(File("later-file.csv", Row() with { SavedAt = Start.AddTicks(-1) }, Row(2, minute: 5))).Rows.Keys.Single().Contains("B11") && Merge(File("later-file.csv", Row() with { SavedAt = Start.AddTicks(-1) }, Row(2, mi… |
| 10 | assignment | 값을 대상에 대입합니다: SavedAt = Start.AddTicks(-1) |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("later-file.csv", Row() with { SavedAt = Start.AddTicks(-1) }, Row(2, minute: 5))) |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("later-file.csv", Row() with { SavedAt = Start.AddTicks(-1) }, Row(2, minute: 5)) |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row() |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Start.AddTicks(-1) |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(2, minute: 5) |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("hardening_row_timestamp_decides_across_newer_file_save", () => { var olderRowLaterFile = File("newer-file.csv", Row() with { ErrorX = .100 }, Row(2, minute: 8)); var latestRowEarlierFile = File("latest-observation… |
| 13 | assignment | 값을 대상에 대입합니다: ErrorX = .100 |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("newer-file.csv", Row() with { ErrorX = .100 }, Row(2, minute: 8)) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row() |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(2, minute: 8) |
| 13 | local-declaration | 지역 변수를 선언합니다: var olderRowLaterFile = File("newer-file.csv", Row() with { ErrorX = .100 }, Row(2, minute: 8)); |
| 13 | variable-initializer | 변수의 초기값을 지정합니다: olderRowLaterFile = File("newer-file.csv", Row() with { ErrorX = .100 }, Row(2, minute: 8)) |
| 14 | assignment | 값을 대상에 대입합니다: ErrorX = .006 |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("latest-observation.csv", Row(minute: 6) with { ErrorX = .006 }) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(minute: 6) |
| 14 | local-declaration | 지역 변수를 선언합니다: var latestRowEarlierFile = File("latest-observation.csv", Row(minute: 6) with { ErrorX = .006 }); |
| 14 | variable-initializer | 변수의 초기값을 지정합니다: latestRowEarlierFile = File("latest-observation.csv", Row(minute: 6) with { ErrorX = .006 }) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(olderRowLaterFile, latestRowEarlierFile) |
| 15 | local-declaration | 지역 변수를 선언합니다: var merged = Merge(olderRowLaterFile, latestRowEarlierFile); |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: merged = Merge(olderRowLaterFile, latestRowEarlierFile) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(merged.Rows[CManualInspectionResultProjection.RowKey(1, CReviewShotNameFormatter.ToMatrixName(1, 20), 11)].Row.ErrorX == .006) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionResultProjection.RowKey(1, CReviewShotNameFormatter.ToMatrixName(1, 20), 11) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(1, 20) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("hardening_file_order_permutations_produce_identical_current_observation", () => { var files = new[] { File("rough.csv", Row()), File("fine.csv", Row(minute: 2)), File("auto.csv", Row(2, minute: 3)) }; var expected… |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("rough.csv", Row()) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row() |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("fine.csv", Row(minute: 2)) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(minute: 2) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("auto.csv", Row(2, minute: 3)) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(2, minute: 3) |
| 20 | local-declaration | 지역 변수를 선언합니다: var files = new[] { File("rough.csv", Row()), File("fine.csv", Row(minute: 2)), File("auto.csv", Row(2, minute: 3)) }; |
| 20 | variable-initializer | 변수의 초기값을 지정합니다: files = new[] { File("rough.csv", Row()), File("fine.csv", Row(minute: 2)), File("auto.csv", Row(2, minute: 3)) } |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(files).Rows.OrderBy(p => p.Key).Select(p => (p.Key, p.Value.Row, p.Value.FilePath)).ToArray() |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(files).Rows.OrderBy(p => p.Key).Select(p => (p.Key, p.Value.Row, p.Value.FilePath)) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(files).Rows.OrderBy(p => p.Key) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(files) |
| 21 | local-declaration | 지역 변수를 선언합니다: var expected = Merge(files).Rows.OrderBy(p => p.Key).Select(p => (p.Key, p.Value.Row, p.Value.FilePath)).ToArray(); |
| 21 | variable-initializer | 변수의 초기값을 지정합니다: expected = Merge(files).Rows.OrderBy(p => p.Key).Select(p => (p.Key, p.Value.Row, p.Value.FilePath)).ToArray() |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: files.Reverse().ToArray() |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: files.Reverse() |
| 22 | foreach | 컬렉션 요소를 순회합니다: foreach (var permutation in new[] { files.Reverse().ToArray(), new[] { files[1], files[2], files[0] }, new[] { files[2], files[0], files[1] } }) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Merge(permutation).Rows.OrderBy(p => p.Key).Select(p => (p.Key, p.Value.Row, p.Value.FilePath)).SequenceEqual(expected)) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(permutation).Rows.OrderBy(p => p.Key).Select(p => (p.Key, p.Value.Row, p.Value.FilePath)).SequenceEqual(expected) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(permutation).Rows.OrderBy(p => p.Key).Select(p => (p.Key, p.Value.Row, p.Value.FilePath)) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(permutation).Rows.OrderBy(p => p.Key) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(permutation) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("hardening_duplicate_beam_fallback_rejects_file_atomically", () => { var result = Merge(File("duplicate-fallback.csv", Row(beam: 0), Row(beam: 11), Row(2))); True(result.RejectedFileCount == 1 && result.Rows.Count … |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("duplicate-fallback.csv", Row(beam: 0), Row(beam: 11), Row(2))) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("duplicate-fallback.csv", Row(beam: 0), Row(beam: 11), Row(2)) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(beam: 0) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(beam: 11) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(2) |
| 27 | local-declaration | 지역 변수를 선언합니다: var result = Merge(File("duplicate-fallback.csv", Row(beam: 0), Row(beam: 11), Row(2))); |
| 27 | variable-initializer | 변수의 초기값을 지정합니다: result = Merge(File("duplicate-fallback.csv", Row(beam: 0), Row(beam: 11), Row(2))) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(result.RejectedFileCount == 1 && result.Rows.Count == 0) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("hardening_previous_product_rows_never_join_current_cell_even_at_newest_time", () => { var result = Merge(File("previous-product.csv", Row(minute: 10)) with { GlassId = "GLASS-2" }, File("current-product.csv", Row(… |
| 32 | assignment | 값을 대상에 대입합니다: GlassId = "GLASS-2" |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("previous-product.csv", Row(minute: 10)) with { GlassId = "GLASS-2" }, File("current-product.csv", Row())) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("previous-product.csv", Row(minute: 10)) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(minute: 10) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("current-product.csv", Row()) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row() |
| 32 | local-declaration | 지역 변수를 선언합니다: var result = Merge(File("previous-product.csv", Row(minute: 10)) with { GlassId = "GLASS-2" }, File("current-product.csv", Row())); |
| 32 | variable-initializer | 변수의 초기값을 지정합니다: result = Merge(File("previous-product.csv", Row(minute: 10)) with { GlassId = "GLASS-2" }, File("current-product.csv", Row())) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(result.RejectedFileCount == 1 && result.Rows.Values.Single().FilePath == "current-product.csv") |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: result.Rows.Values.Single() |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("hardening_row_from_other_recipe_cannot_shadow_earlier_valid_row", () => { var result = Merge(File("bad-recipe.csv", Row(minute: 10) with { RecipeId = "OTHER" }), File("valid.csv", Row())); True(result.Rows.Values.… |
| 37 | assignment | 값을 대상에 대입합니다: RecipeId = "OTHER" |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("bad-recipe.csv", Row(minute: 10) with { RecipeId = "OTHER" }), File("valid.csv", Row())) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("bad-recipe.csv", Row(minute: 10) with { RecipeId = "OTHER" }) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(minute: 10) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("valid.csv", Row()) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row() |
| 37 | local-declaration | 지역 변수를 선언합니다: var result = Merge(File("bad-recipe.csv", Row(minute: 10) with { RecipeId = "OTHER" }), File("valid.csv", Row())); |
| 37 | variable-initializer | 변수의 초기값을 지정합니다: result = Merge(File("bad-recipe.csv", Row(minute: 10) with { RecipeId = "OTHER" }), File("valid.csv", Row())) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(result.Rows.Values.Single().FilePath == "valid.csv" && result.RejectedRowCount == 1) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: result.Rows.Values.Single() |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("hardening_recipe_and_glass_case_are_identity_insensitive", () => { var result = Merge(File("same-case.csv", Row() with { RecipeId = "r" }) with { RecipeId = "r", GlassId = "glass-1" }); True(result.Rows.Count == 1… |
| 42 | assignment | 값을 대상에 대입합니다: RecipeId = "r" |
| 42 | assignment | 값을 대상에 대입합니다: RecipeId = "r" |
| 42 | assignment | 값을 대상에 대입합니다: GlassId = "glass-1" |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("same-case.csv", Row() with { RecipeId = "r" }) with { RecipeId = "r", GlassId = "glass-1" }) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("same-case.csv", Row() with { RecipeId = "r" }) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row() |
| 42 | local-declaration | 지역 변수를 선언합니다: var result = Merge(File("same-case.csv", Row() with { RecipeId = "r" }) with { RecipeId = "r", GlassId = "glass-1" }); |
| 42 | variable-initializer | 변수의 초기값을 지정합니다: result = Merge(File("same-case.csv", Row() with { RecipeId = "r" }) with { RecipeId = "r", GlassId = "glass-1" }) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(result.Rows.Count == 1) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("hardening_invalid_current_shift_disables_entire_automatic_projection", () => { foreach (var invalid in new[] { double.NaN, double.PositiveInfinity, double.NegativeInfinity }) True(CManualInspectionResultProjection… |
| 47 | foreach | 컬렉션 요소를 순회합니다: foreach (var invalid in new[] { double.NaN, double.PositiveInfinity, double.NegativeInfinity }) |
| 48 | assignment | 값을 대상에 대입합니다: ShiftYmm = invalid |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(CManualInspectionResultProjection.Merge(Frame with { ShiftYmm = invalid }, [new(File("f.csv", Row()), "FINE")], [Target()]).Rows.Count == 0) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionResultProjection.Merge(Frame with { ShiftYmm = invalid }, [new(File("f.csv", Row()), "FINE")], [Target()]) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(File("f.csv", Row()), "FINE") |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("f.csv", Row()) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row() |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Target() |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("hardening_unknown_current_product_names_disable_automatic_projection", () => { foreach (var unknown in new[] { "", " ", "UNKNOWN", " none ", "-", "Unlinked" }) True(CManualInspectionResultProjection.Merge(Frame wi… |
| 52 | foreach | 컬렉션 요소를 순회합니다: foreach (var unknown in new[] { "", " ", "UNKNOWN", " none ", "-", "Unlinked" }) |
| 53 | assignment | 값을 대상에 대입합니다: GlassId = unknown |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(CManualInspectionResultProjection.Merge(Frame with { GlassId = unknown }, [new(File("f.csv", Row()), "FINE")], [Target()]).Rows.Count == 0) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionResultProjection.Merge(Frame with { GlassId = unknown }, [new(File("f.csv", Row()), "FINE")], [Target()]) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(File("f.csv", Row()), "FINE") |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("f.csv", Row()) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row() |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Target() |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("hardening_same_coordinates_do_not_cross_cell_or_beam_identity", () => { var onlyOneTarget = new[] { Target() }; foreach (var mismatch in new[] { Row(cell: 2), Row(beam: 1) }) True(CManualInspectionResultProjection… |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Target() |
| 57 | local-declaration | 지역 변수를 선언합니다: var onlyOneTarget = new[] { Target() }; |
| 57 | variable-initializer | 변수의 초기값을 지정합니다: onlyOneTarget = new[] { Target() } |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(cell: 2) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(beam: 1) |
| 58 | foreach | 컬렉션 요소를 순회합니다: foreach (var mismatch in new[] { Row(cell: 2), Row(beam: 1) }) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(CManualInspectionResultProjection.Merge(Frame, [new(File("foreign-slot.csv", mismatch), "AUTO")], onlyOneTarget).Rows.Count == 0) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionResultProjection.Merge(Frame, [new(File("foreign-slot.csv", mismatch), "AUTO")], onlyOneTarget) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(File("foreign-slot.csv", mismatch), "AUTO") |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("foreign-slot.csv", mismatch) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("hardening_geometry_just_outside_tolerance_is_excluded", () => True(Merge(File("geometry.csv", Row() with { DesignX = 1.0000011 })).Rows.Count == 0)) |
| 62 | assignment | 값을 대상에 대입합니다: DesignX = 1.0000011 |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Merge(File("geometry.csv", Row() with { DesignX = 1.0000011 })).Rows.Count == 0) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("geometry.csv", Row() with { DesignX = 1.0000011 })) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("geometry.csv", Row() with { DesignX = 1.0000011 }) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row() |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("hardening_newest_invalid_numeric_cannot_erase_old_valid_observation", () => { var result = Merge(File("old-valid.csv", Row()), File("new-invalid.csv", Row(minute: 4) with { ErrorY = double.NaN })); True(result.Row… |
| 65 | assignment | 값을 대상에 대입합니다: ErrorY = double.NaN |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("old-valid.csv", Row()), File("new-invalid.csv", Row(minute: 4) with { ErrorY = double.NaN })) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("old-valid.csv", Row()) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row() |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("new-invalid.csv", Row(minute: 4) with { ErrorY = double.NaN }) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(minute: 4) |
| 65 | local-declaration | 지역 변수를 선언합니다: var result = Merge(File("old-valid.csv", Row()), File("new-invalid.csv", Row(minute: 4) with { ErrorY = double.NaN })); |
| 65 | variable-initializer | 변수의 초기값을 지정합니다: result = Merge(File("old-valid.csv", Row()), File("new-invalid.csv", Row(minute: 4) with { ErrorY = double.NaN })) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(result.Rows.Values.Single().FilePath == "old-valid.csv" && result.RejectedRowCount == 1) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: result.Rows.Values.Single() |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("hardening_error_remains_error_when_numeric_payload_is_zero", () => { var result = Merge(File("prior-ok.csv", Row()), File("failed.csv", Row(source: "ERROR", judge: "ERROR", minute: 5) with { ErrorX = 0, ErrorY = 0… |
| 70 | assignment | 값을 대상에 대입합니다: ErrorX = 0 |
| 70 | assignment | 값을 대상에 대입합니다: ErrorY = 0 |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("prior-ok.csv", Row()), File("failed.csv", Row(source: "ERROR", judge: "ERROR", minute: 5) with { ErrorX = 0, ErrorY = 0 })) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("prior-ok.csv", Row()) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row() |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("failed.csv", Row(source: "ERROR", judge: "ERROR", minute: 5) with { ErrorX = 0, ErrorY = 0 }) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(source: "ERROR", judge: "ERROR", minute: 5) |
| 70 | local-declaration | 지역 변수를 선언합니다: var result = Merge(File("prior-ok.csv", Row()), File("failed.csv", Row(source: "ERROR", judge: "ERROR", minute: 5) with { ErrorX = 0, ErrorY = 0 })); |
| 70 | variable-initializer | 변수의 초기값을 지정합니다: result = Merge(File("prior-ok.csv", Row()), File("failed.csv", Row(source: "ERROR", judge: "ERROR", minute: 5) with { ErrorX = 0, ErrorY = 0 })) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(result.Rows.Values.Single().Row.Judge == "ERROR" && result.Rows.Values.Single().Row.ResultSource == "ERROR") |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: result.Rows.Values.Single() |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: result.Rows.Values.Single() |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("hardening_per_row_origin_and_file_provenance_survive_multimenu_merge", () => { var merged = CManualInspectionResultProjection.Merge(Frame, [new(File("rough.csv", Row()), "ROUGH"), new(File("fine.csv", Row(2)), "FI… |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionResultProjection.Merge(Frame, [new(File("rough.csv", Row()), "ROUGH"), new(File("fine.csv", Row(2)), "FINE"), new(File("auto.csv", Row(cell: 2)), "AUTO")], [Target(), Target(2), Target(1, 2)]) |
| 75 | local-declaration | 지역 변수를 선언합니다: var merged = CManualInspectionResultProjection.Merge(Frame, [new(File("rough.csv", Row()), "ROUGH"), new(File("fine.csv", Row(2)), "FINE"), new(File("auto.csv", Row(cell: 2)), "AUTO")], [Target(), Target(2), Target(1, 2)]); |
| 75 | variable-initializer | 변수의 초기값을 지정합니다: merged = CManualInspectionResultProjection.Merge(Frame, [new(File("rough.csv", Row()), "ROUGH"), new(File("fine.csv", Row(2)), "FINE"), new(File("auto.csv", Row(cell: 2)), "AUTO")], [Target(), Target(2), Target(1, 2)]) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(File("rough.csv", Row()), "ROUGH") |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("rough.csv", Row()) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row() |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(File("fine.csv", Row(2)), "FINE") |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("fine.csv", Row(2)) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(2) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(File("auto.csv", Row(cell: 2)), "AUTO") |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("auto.csv", Row(cell: 2)) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(cell: 2) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Target() |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Target(2) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Target(1, 2) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(merged.Rows.Values.Select(p => (p.FilePath, p.Origin)).ToHashSet().SetEquals(new[] { ("rough.csv", "ROUGH"), ("fine.csv", "FINE"), ("auto.csv", "AUTO") })) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: merged.Rows.Values.Select(p => (p.FilePath, p.Origin)).ToHashSet().SetEquals(new[] { ("rough.csv", "ROUGH"), ("fine.csv", "FINE"), ("auto.csv", "AUTO") }) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: merged.Rows.Values.Select(p => (p.FilePath, p.Origin)).ToHashSet() |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: merged.Rows.Values.Select(p => (p.FilePath, p.Origin)) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("hardening_ambiguous_current_target_identity_fails_closed", () => { var rejected = false; try { CManualInspectionResultProjection.Merge(Frame, [new(File("f.csv", Row()), "FINE")], [Target(), Target()]); } catch (Ar… |
| 82 | local-declaration | 지역 변수를 선언합니다: var rejected = false; |
| 82 | variable-initializer | 변수의 초기값을 지정합니다: rejected = false |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionResultProjection.Merge(Frame, [new(File("f.csv", Row()), "FINE")], [Target(), Target()]) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(File("f.csv", Row()), "FINE") |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("f.csv", Row()) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row() |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Target() |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Target() |
| 83 | try | 예외 처리 범위입니다: try |
| 84 | assignment | 값을 대상에 대입합니다: rejected = true |
| 84 | catch | 지정 예외를 처리합니다: catch (ArgumentException) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(rejected) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunHardeningChecks"]
 N0["L22 foreach"]
 M -->|포함| N0
 N1["L47 foreach"]
 M -->|포함| N1
 N2["L52 foreach"]
 M -->|포함| N2
 N3["L58 foreach"]
 M -->|포함| N3
 N4["L83 try"]
 M -->|포함| N4
 N5["L84 catch"]
 N4 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/ExternalResultsHarness/HardeningCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
