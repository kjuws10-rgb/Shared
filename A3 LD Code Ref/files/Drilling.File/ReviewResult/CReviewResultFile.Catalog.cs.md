# Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9 |
| 원본 SHA256 | 083032f929985a38f3c5b0fdfb6bf1c92d7566eefc52e7902c49180d3572f94b |
| 파일 분류 | code |
| 원본 크기/행 | 9,824 bytes / 203 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs) |

## 파일의 역할과 읽는 순서

정의·설정·레시피·결과·스크립트의 파일 입출력과 데이터 형식을 담당합니다. 저장 필드를 통신 송신 필드로 단정하지 않습니다.

![파일 관계도](../../../diagrams/files/16298f8d17d690ca836b.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CReviewResultFile | ClassDeclaration | 8–202 | CReviewResultFile |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| ManualResultDirectories | FieldDeclaration | L10–11 | string[] Drilling.File.ReviewResult.CReviewResultFile.ManualResultDirectories |
| ListCorrectionResults | MethodDeclaration | L13–18 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM>> Drilling.File.ReviewResult.CReviewResultFile.ListCorrectionResults(System.Threading.CancellationToken) |
| ReadResultCatalog | MethodDeclaration | L20–30 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM> Drilling.File.ReviewResult.CReviewResultFile.ReadResultCatalog(System.Threading.CancellationToken) |
| ReadManualCatalog | MethodDeclaration | L32–48 | void Drilling.File.ReviewResult.CReviewResultFile.ReadManualCatalog(System.Collections.Generic.List<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM>, System.Threading.CancellationToken) |
| ReadAutoCatalog | MethodDeclaration | L50–60 | void Drilling.File.ReviewResult.CReviewResultFile.ReadAutoCatalog(System.Collections.Generic.List<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM>, System.Threading.CancellationToken) |
| ReadZeroDefenceCatalog | MethodDeclaration | L62–85 | void Drilling.File.ReviewResult.CReviewResultFile.ReadZeroDefenceCatalog(System.Collections.Generic.List<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM>, System.Threading.CancellationToken) |
| AddFiles | MethodDeclaration | L87–101 | void Drilling.File.ReviewResult.CReviewResultFile.AddFiles(System.Collections.Generic.List<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM>, string, string, string, string, string, System.Threading.CancellationToken) |
| ReadCatalogItem | MethodDeclaration | L103–176 | Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM Drilling.File.ReviewResult.CReviewResultFile.ReadCatalogItem(string, string, string, string, string) |
| Value | MethodDeclaration | L178–178 | string Drilling.File.ReviewResult.CReviewResultFile.Value(System.Collections.Generic.IReadOnlyDictionary<string, string>, params string[]) |
| ValueOrFallback | MethodDeclaration | L180–188 | string Drilling.File.ReviewResult.CReviewResultFile.ValueOrFallback(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, params string[]) |
| ParseSavedAt | MethodDeclaration | L190–195 | System.DateTimeOffset Drilling.File.ReviewResult.CReviewResultFile.ParseSavedAt(string, System.DateTimeOffset) |
| NormalizeCatalogStatus | MethodDeclaration | L197–201 | string Drilling.File.ReviewResult.CReviewResultFile.NormalizeCatalogStatus(string) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `ManualResultDirectories` · L10–11

[Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:10–11](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs#L10-L11)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string[] Drilling.File.ReviewResult.CReviewResultFile.ManualResultDirectories |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | string[] |
| 소속 타입 | source:Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:180:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 10 | variable-initializer | 변수의 초기값을 지정합니다: ManualResultDirectories = [..CReviewResultCategory.ManualTypes, "ONE_SHOT", "ONE_LINE"] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ListCorrectionResults` · L13–18

[Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:13–18](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs#L13-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM>> Drilling.File.ReviewResult.CReviewResultFile.ListCorrectionResults(System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM>> |
| 소속 타입 | source:Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:180:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [tests/ManualInspection/BackendReadHarness/Program.cs:236–236](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/BackendReadHarness/Program.cs#L236-L236) | file.ListCorrectionResults | True |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 15 | Task.Run<IReadOnlyList<ST_REVIEW_RESULT_CATALOG_ITEM>> | resolved | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM>> System.Threading.Tasks.Task.Run<System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM>>(System.Func<System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM>>, System.Threading.CancellationToken) |
| 16 | ReadResultCatalog | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM> Drilling.File.ReviewResult.CReviewResultFile.ReadResultCatalog(System.Threading.CancellationToken) · Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:20 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run<IReadOnlyList<ST_REVIEW_RESULT_CATALOG_ITEM>>( () => ReadResultCatalog(cancellationToken), cancellationToken) |
| 15 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.Run<IReadOnlyList<ST_REVIEW_RESULT_CATALOG_ITEM>>( () => ReadResultCatalog(cancellationToken), cancellationToken); |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadResultCatalog(cancellationToken) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadResultCatalog` · L20–30

[Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:20–30](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs#L20-L30)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM> Drilling.File.ReviewResult.CReviewResultFile.ReadResultCatalog(System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM> |
| 소속 타입 | source:Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:180:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs#L16-L16) | ReadResultCatalog | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 22 | new List<ST_REVIEW_RESULT_CATALOG_ITEM> | resolved | System.Collections.Generic.List<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM>.List() |
| 23 | ReadManualCatalog | resolved | void Drilling.File.ReviewResult.CReviewResultFile.ReadManualCatalog(System.Collections.Generic.List<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM>, System.Threading.CancellationToken) · Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:32 |
| 24 | ReadAutoCatalog | resolved | void Drilling.File.ReviewResult.CReviewResultFile.ReadAutoCatalog(System.Collections.Generic.List<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM>, System.Threading.CancellationToken) · Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:50 |
| 25 | ReadZeroDefenceCatalog | resolved | void Drilling.File.ReviewResult.CReviewResultFile.ReadZeroDefenceCatalog(System.Collections.Generic.List<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM>, System.Threading.CancellationToken) · Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:62 |
| 26 | results .OrderByDescending(item => item.SavedAt) .ThenBy(item => item.FileName, StringComparer.OrdinalIgnoreCase) .ToArray | resolved | Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM>.ToArray<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM>() |
| 26 | results .OrderByDescending(item => item.SavedAt) .ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM> System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM>.ThenBy<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM, string>(System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM, string>, System.Collections.Generic.IComparer<string>?) |
| 26 | results .OrderByDescending | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM>.OrderByDescending<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM, System.DateTimeOffset>(System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM, System.DateTimeOffset>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<ST_REVIEW_RESULT_CATALOG_ITEM>() |
| 22 | local-declaration | 지역 변수를 선언합니다: var results = new List<ST_REVIEW_RESULT_CATALOG_ITEM>(); |
| 22 | variable-initializer | 변수의 초기값을 지정합니다: results = new List<ST_REVIEW_RESULT_CATALOG_ITEM>() |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadManualCatalog(results, cancellationToken) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadAutoCatalog(results, cancellationToken) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadZeroDefenceCatalog(results, cancellationToken) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: results .OrderByDescending(item => item.SavedAt) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: results .OrderByDescending(item => item.SavedAt) .ThenBy(item => item.FileName, StringComparer.OrdinalIgnoreCase) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: results .OrderByDescending(item => item.SavedAt) .ThenBy(item => item.FileName, StringComparer.OrdinalIgnoreCase) .ToArray() |
| 26 | return | 호출자에게 값 또는 제어를 반환합니다: return results .OrderByDescending(item => item.SavedAt) .ThenBy(item => item.FileName, StringComparer.OrdinalIgnoreCase) .ToArray(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadManualCatalog` · L32–48

[Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:32–48](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs#L32-L48)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.ReviewResult.CReviewResultFile.ReadManualCatalog(System.Collections.Generic.List<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM>, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:180:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| results | System.Collections.Generic.List<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM> | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs#L23-L23) | ReadManualCatalog | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 34 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 35 | Directory.Exists | resolved | bool System.IO.Directory.Exists(string?) |
| 37 | Directory.EnumerateDirectories | resolved | System.Collections.Generic.IEnumerable<string> System.IO.Directory.EnumerateDirectories(string) |
| 39 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 40 | Path.GetFileName | resolved | string? System.IO.Path.GetFileName(string?) |
| 43 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 44 | Directory.Exists | resolved | bool System.IO.Directory.Exists(string?) |
| 45 | AddFiles | resolved | void Drilling.File.ReviewResult.CReviewResultFile.AddFiles(System.Collections.Generic.List<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM>, string, string, string, string, string, System.Threading.CancellationToken) · Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:87 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_reviewRoot, "Manual") |
| 34 | local-declaration | 지역 변수를 선언합니다: var root = Path.Combine(_reviewRoot, "Manual"); |
| 34 | variable-initializer | 변수의 초기값을 지정합니다: root = Path.Combine(_reviewRoot, "Manual") |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Exists(root) |
| 35 | if | 조건에 따라 분기합니다: if (!Directory.Exists(root)) |
| 36 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateDirectories(root) |
| 37 | foreach | 컬렉션 요소를 순회합니다: foreach (var recipeDirectory in Directory.EnumerateDirectories(root)) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(recipeDirectory) |
| 40 | local-declaration | 지역 변수를 선언합니다: var recipeId = Path.GetFileName(recipeDirectory); |
| 40 | variable-initializer | 변수의 초기값을 지정합니다: recipeId = Path.GetFileName(recipeDirectory) |
| 41 | foreach | 컬렉션 요소를 순회합니다: foreach (var resultType in ManualResultDirectories) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(recipeDirectory, resultType) |
| 43 | local-declaration | 지역 변수를 선언합니다: var typeDirectory = Path.Combine(recipeDirectory, resultType); |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: typeDirectory = Path.Combine(recipeDirectory, resultType) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Exists(typeDirectory) |
| 44 | if | 조건에 따라 분기합니다: if (Directory.Exists(typeDirectory)) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddFiles(results, typeDirectory, "MANUAL", resultType, recipeId, "", cancellationToken) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadManualCatalog"]
 N0["L35 if"]
 M -->|포함| N0
 N1["L37 foreach"]
 M -->|포함| N1
 N2["L41 foreach"]
 N1 -->|포함| N2
 N3["L44 if"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadAutoCatalog` · L50–60

[Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:50–60](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs#L50-L60)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.ReviewResult.CReviewResultFile.ReadAutoCatalog(System.Collections.Generic.List<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM>, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:180:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| results | System.Collections.Generic.List<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM> | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs#L24-L24) | ReadAutoCatalog | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 52 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 53 | Directory.Exists | resolved | bool System.IO.Directory.Exists(string?) |
| 55 | Directory.EnumerateDirectories | resolved | System.Collections.Generic.IEnumerable<string> System.IO.Directory.EnumerateDirectories(string) |
| 57 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 58 | AddFiles | resolved | void Drilling.File.ReviewResult.CReviewResultFile.AddFiles(System.Collections.Generic.List<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM>, string, string, string, string, string, System.Threading.CancellationToken) · Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:87 |
| 58 | Path.GetFileName | resolved | string? System.IO.Path.GetFileName(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_reviewRoot, "Auto") |
| 52 | local-declaration | 지역 변수를 선언합니다: var root = Path.Combine(_reviewRoot, "Auto"); |
| 52 | variable-initializer | 변수의 초기값을 지정합니다: root = Path.Combine(_reviewRoot, "Auto") |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Exists(root) |
| 53 | if | 조건에 따라 분기합니다: if (!Directory.Exists(root)) |
| 54 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateDirectories(root) |
| 55 | foreach | 컬렉션 요소를 순회합니다: foreach (var recipeDirectory in Directory.EnumerateDirectories(root)) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddFiles(results, recipeDirectory, "AUTO", "AUTO", Path.GetFileName(recipeDirectory), "", cancellationToken) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(recipeDirectory) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadAutoCatalog"]
 N0["L53 if"]
 M -->|포함| N0
 N1["L55 foreach"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadZeroDefenceCatalog` · L62–85

[Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:62–85](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs#L62-L85)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.ReviewResult.CReviewResultFile.ReadZeroDefenceCatalog(System.Collections.Generic.List<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM>, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:180:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| results | System.Collections.Generic.List<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM> | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs#L25-L25) | ReadZeroDefenceCatalog | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 64 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 65 | Directory.Exists | resolved | bool System.IO.Directory.Exists(string?) |
| 67 | Directory.EnumerateDirectories | resolved | System.Collections.Generic.IEnumerable<string> System.IO.Directory.EnumerateDirectories(string) |
| 69 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 70 | Path.GetFileName | resolved | string? System.IO.Path.GetFileName(string?) |
| 71 | Directory.EnumerateDirectories | resolved | System.Collections.Generic.IEnumerable<string> System.IO.Directory.EnumerateDirectories(string) |
| 73 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 74 | Path.GetFileName | resolved | string? System.IO.Path.GetFileName(string?) |
| 75 | Directory.EnumerateFiles | resolved | System.Collections.Generic.IEnumerable<string> System.IO.Directory.EnumerateFiles(string, string, System.IO.SearchOption) |
| 77 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 78 | Path.GetFileNameWithoutExtension(filePath).Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 78 | Path.GetFileNameWithoutExtension | resolved | string? System.IO.Path.GetFileNameWithoutExtension(string?) |
| 81 | results.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM>.Add(Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM) |
| 81 | ReadCatalogItem | resolved | Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM Drilling.File.ReviewResult.CReviewResultFile.ReadCatalogItem(string, string, string, string, string) · Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:103 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_reviewRoot, "ZeroDefence") |
| 64 | local-declaration | 지역 변수를 선언합니다: var root = Path.Combine(_reviewRoot, "ZeroDefence"); |
| 64 | variable-initializer | 변수의 초기값을 지정합니다: root = Path.Combine(_reviewRoot, "ZeroDefence") |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Exists(root) |
| 65 | if | 조건에 따라 분기합니다: if (!Directory.Exists(root)) |
| 66 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateDirectories(root) |
| 67 | foreach | 컬렉션 요소를 순회합니다: foreach (var recipeDirectory in Directory.EnumerateDirectories(root)) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(recipeDirectory) |
| 70 | local-declaration | 지역 변수를 선언합니다: var recipeId = Path.GetFileName(recipeDirectory); |
| 70 | variable-initializer | 변수의 초기값을 지정합니다: recipeId = Path.GetFileName(recipeDirectory) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateDirectories(recipeDirectory) |
| 71 | foreach | 컬렉션 요소를 순회합니다: foreach (var glassDirectory in Directory.EnumerateDirectories(recipeDirectory)) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(glassDirectory) |
| 74 | local-declaration | 지역 변수를 선언합니다: var glassId = Path.GetFileName(glassDirectory); |
| 74 | variable-initializer | 변수의 초기값을 지정합니다: glassId = Path.GetFileName(glassDirectory) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateFiles(glassDirectory, "*.csv", System.IO.SearchOption.TopDirectoryOnly) |
| 75 | foreach | 컬렉션 요소를 순회합니다: foreach (var filePath in Directory.EnumerateFiles(glassDirectory, "*.csv", System.IO.SearchOption.TopDirectoryOnly)) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileNameWithoutExtension(filePath).Contains("FOLLOWUP", StringComparison.OrdinalIgnoreCase) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileNameWithoutExtension(filePath) |
| 78 | conditional-expression | 조건에 따라 결과식을 선택합니다: Path.GetFileNameWithoutExtension(filePath).Contains("FOLLOWUP", StringComparison.OrdinalIgnoreCase) ? "FOLLOWUP" : "ZERO_DEFENCE" |
| 78 | local-declaration | 지역 변수를 선언합니다: var resultType = Path.GetFileNameWithoutExtension(filePath).Contains("FOLLOWUP", StringComparison.OrdinalIgnoreCase) ? "FOLLOWUP" : "ZERO_DEFENCE"; |
| 78 | variable-initializer | 변수의 초기값을 지정합니다: resultType = Path.GetFileNameWithoutExtension(filePath).Contains("FOLLOWUP", StringComparison.OrdinalIgnoreCase) ? "FOLLOWUP" : "ZERO_DEFENCE" |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: results.Add(ReadCatalogItem(filePath, "ZERO_DEFENCE", resultType, recipeId, glassId)) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadCatalogItem(filePath, "ZERO_DEFENCE", resultType, recipeId, glassId) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadZeroDefenceCatalog"]
 N0["L65 if"]
 M -->|포함| N0
 N1["L67 foreach"]
 M -->|포함| N1
 N2["L71 foreach"]
 N1 -->|포함| N2
 N3["L75 foreach"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AddFiles` · L87–101

[Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:87–101](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs#L87-L101)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.ReviewResult.CReviewResultFile.AddFiles(System.Collections.Generic.List<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM>, string, string, string, string, string, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:180:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| results | System.Collections.Generic.List<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM> | None | False /  |
| directory | string | None | False /  |
| source | string | None | False /  |
| resultType | string | None | False /  |
| recipeId | string | None | False /  |
| glassId | string | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:45–45](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs#L45-L45) | AddFiles | False |
| [Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs#L58-L58) | AddFiles | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 96 | Directory.EnumerateFiles | resolved | System.Collections.Generic.IEnumerable<string> System.IO.Directory.EnumerateFiles(string, string, System.IO.SearchOption) |
| 98 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 99 | results.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM>.Add(Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM) |
| 99 | ReadCatalogItem | resolved | Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM Drilling.File.ReviewResult.CReviewResultFile.ReadCatalogItem(string, string, string, string, string) · Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:103 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateFiles(directory, "*.csv", System.IO.SearchOption.TopDirectoryOnly) |
| 96 | foreach | 컬렉션 요소를 순회합니다: foreach (var filePath in Directory.EnumerateFiles(directory, "*.csv", System.IO.SearchOption.TopDirectoryOnly)) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: results.Add(ReadCatalogItem(filePath, source, resultType, recipeId, glassId)) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadCatalogItem(filePath, source, resultType, recipeId, glassId) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AddFiles"]
 N0["L96 foreach"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadCatalogItem` · L103–176

[Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:103–176](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs#L103-L176)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM Drilling.File.ReviewResult.CReviewResultFile.ReadCatalogItem(string, string, string, string, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM |
| 소속 타입 | source:Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:180:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| filePath | string | None | False /  |
| source | string | None | False /  |
| resultType | string | None | False /  |
| fallbackRecipeId | string | None | False /  |
| fallbackGlassId | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:81–81](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs#L81-L81) | ReadCatalogItem | False |
| [Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:99–99](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs#L99-L99) | ReadCatalogItem | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 110 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 111 | Path.GetFileName | resolved | string? System.IO.Path.GetFileName(string?) |
| 112 | new DateTimeOffset | resolved | System.DateTimeOffset.DateTimeOffset(System.DateTime) |
| 112 | System.IO.File.GetLastWriteTime | resolved | System.DateTime System.IO.File.GetLastWriteTime(string) |
| 114 | CReviewResultCategory.Manual | resolved | string? Drilling.Common.Review.CReviewResultCategory.Manual(string?) · Drilling.Common/Review/CReviewResultCategory.cs:8 |
| 119 | new TextFieldParser | resolved | Microsoft.VisualBasic.FileIO.TextFieldParser.TextFieldParser(string, System.Text.Encoding, bool) |
| 125 | parser.SetDelimiters | resolved | void Microsoft.VisualBasic.FileIO.TextFieldParser.SetDelimiters(params string[]) |
| 126 | parser.ReadFields | resolved | string[] Microsoft.VisualBasic.FileIO.TextFieldParser.ReadFields() |
| 127 | parser.ReadFields | resolved | string[] Microsoft.VisualBasic.FileIO.TextFieldParser.ReadFields() |
| 128 | new Dictionary<string, string> | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 131 | headers[index].Trim().TrimStart | resolved | string string.TrimStart(char) |
| 131 | headers[index].Trim | resolved | string string.Trim() |
| 133 | values[index].Trim | resolved | string string.Trim() |
| 136 | ParseSavedAt | resolved | System.DateTimeOffset Drilling.File.ReviewResult.CReviewResultFile.ParseSavedAt(string, System.DateTimeOffset) · Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:190 |
| 136 | Value | resolved | string Drilling.File.ReviewResult.CReviewResultFile.Value(System.Collections.Generic.IReadOnlyDictionary<string, string>, params string[]) · Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:178 |
| 137 | int.TryParse | resolved | bool int.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out int) |
| 137 | Value | resolved | string Drilling.File.ReviewResult.CReviewResultFile.Value(System.Collections.Generic.IReadOnlyDictionary<string, string>, params string[]) · Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:178 |
| 140 | ValueOrFallback | resolved | string Drilling.File.ReviewResult.CReviewResultFile.ValueOrFallback(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, params string[]) · Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:180 |
| 141 | CReviewResultCategory.Manual | resolved | string? Drilling.Common.Review.CReviewResultCategory.Manual(string?) · Drilling.Common/Review/CReviewResultCategory.cs:8 |
| 145 | CReviewResultCategory.Manual | resolved | string? Drilling.Common.Review.CReviewResultCategory.Manual(string?) · Drilling.Common/Review/CReviewResultCategory.cs:8 |
| 146 | new ST_REVIEW_RESULT_CATALOG_ITEM | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 151 | ValueOrFallback | resolved | string Drilling.File.ReviewResult.CReviewResultFile.ValueOrFallback(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, params string[]) · Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:180 |
| 153 | NormalizeCatalogStatus | resolved | string Drilling.File.ReviewResult.CReviewResultFile.NormalizeCatalogStatus(string) · Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:197 |
| 153 | Value | resolved | string Drilling.File.ReviewResult.CReviewResultFile.Value(System.Collections.Generic.IReadOnlyDictionary<string, string>, params string[]) · Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:178 |
| 154 | ValueOrFallback | resolved | string Drilling.File.ReviewResult.CReviewResultFile.ValueOrFallback(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, params string[]) · Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:180 |
| 154 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 156 | ValueOrFallback | resolved | string Drilling.File.ReviewResult.CReviewResultFile.ValueOrFallback(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, params string[]) · Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:180 |
| 158 | Value | resolved | string Drilling.File.ReviewResult.CReviewResultFile.Value(System.Collections.Generic.IReadOnlyDictionary<string, string>, params string[]) · Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:178 |
| 162 | new ST_REVIEW_RESULT_CATALOG_ITEM | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 170 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(filePath) |
| 110 | local-declaration | 지역 변수를 선언합니다: var fullPath = Path.GetFullPath(filePath); |
| 110 | variable-initializer | 변수의 초기값을 지정합니다: fullPath = Path.GetFullPath(filePath) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(fullPath) |
| 111 | local-declaration | 지역 변수를 선언합니다: var fileName = Path.GetFileName(fullPath); |
| 111 | variable-initializer | 변수의 초기값을 지정합니다: fileName = Path.GetFileName(fullPath) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DateTimeOffset(System.IO.File.GetLastWriteTime(fullPath)) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.GetLastWriteTime(fullPath) |
| 112 | local-declaration | 지역 변수를 선언합니다: var fallbackSavedAt = new DateTimeOffset(System.IO.File.GetLastWriteTime(fullPath)); |
| 112 | variable-initializer | 변수의 초기값을 지정합니다: fallbackSavedAt = new DateTimeOffset(System.IO.File.GetLastWriteTime(fullPath)) |
| 113 | local-declaration | 지역 변수를 선언합니다: var manual = source == "MANUAL"; |
| 113 | variable-initializer | 변수의 초기값을 지정합니다: manual = source == "MANUAL" |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewResultCategory.Manual(resultType) |
| 114 | conditional-expression | 조건에 따라 결과식을 선택합니다: manual ? CReviewResultCategory.Manual(resultType) ?? resultType : resultType |
| 114 | local-declaration | 지역 변수를 선언합니다: var category = manual ? CReviewResultCategory.Manual(resultType) ?? resultType : resultType; |
| 114 | variable-initializer | 변수의 초기값을 지정합니다: category = manual ? CReviewResultCategory.Manual(resultType) ?? resultType : resultType |
| 115 | local-declaration | 지역 변수를 선언합니다: var legacySelect = manual && resultType is ("ONE_SHOT" or "ONE_LINE"); |
| 115 | variable-initializer | 변수의 초기값을 지정합니다: legacySelect = manual && resultType is ("ONE_SHOT" or "ONE_LINE") |
| 116 | conditional-expression | 조건에 따라 결과식을 선택합니다: legacySelect ? resultType : source |
| 116 | local-declaration | 지역 변수를 선언합니다: var defaultRunType = legacySelect ? resultType : source; |
| 116 | variable-initializer | 변수의 초기값을 지정합니다: defaultRunType = legacySelect ? resultType : source |
| 117 | try | 예외 처리 범위입니다: try |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TextFieldParser(fullPath, Encoding.UTF8, true) { TextFieldType = FieldType.Delimited, HasFieldsEnclosedInQuotes = true, TrimWhiteSpace = false } |
| 119 | using-declaration | 정리할 자원을 선언합니다: using var parser = new TextFieldParser(fullPath, Encoding.UTF8, true) { TextFieldType = FieldType.Delimited, HasFieldsEnclosedInQuotes = true, TrimWhiteSpace = false }; |
| 119 | variable-initializer | 변수의 초기값을 지정합니다: parser = new TextFieldParser(fullPath, Encoding.UTF8, true) { TextFieldType = FieldType.Delimited, HasFieldsEnclosedInQuotes = true, TrimWhiteSpace = false } |
| 121 | assignment | 값을 대상에 대입합니다: TextFieldType = FieldType.Delimited |
| 122 | assignment | 값을 대상에 대입합니다: HasFieldsEnclosedInQuotes = true |
| 123 | assignment | 값을 대상에 대입합니다: TrimWhiteSpace = false |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parser.SetDelimiters(",") |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parser.ReadFields() |
| 126 | local-declaration | 지역 변수를 선언합니다: var headers = parser.ReadFields() ?? []; |
| 126 | variable-initializer | 변수의 초기값을 지정합니다: headers = parser.ReadFields() ?? [] |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parser.ReadFields() |
| 127 | conditional-expression | 조건에 따라 결과식을 선택합니다: parser.EndOfData ? [] : parser.ReadFields() ?? [] |
| 127 | local-declaration | 지역 변수를 선언합니다: var values = parser.EndOfData ? [] : parser.ReadFields() ?? []; |
| 127 | variable-initializer | 변수의 초기값을 지정합니다: values = parser.EndOfData ? [] : parser.ReadFields() ?? [] |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, string>(StringComparer.OrdinalIgnoreCase) |
| 128 | local-declaration | 지역 변수를 선언합니다: var firstRow = new Dictionary<string, string>(StringComparer.OrdinalIgnoreCase); |
| 128 | variable-initializer | 변수의 초기값을 지정합니다: firstRow = new Dictionary<string, string>(StringComparer.OrdinalIgnoreCase) |
| 129 | variable-initializer | 변수의 초기값을 지정합니다: index = 0 |
| 129 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 0; index < headers.Length; index++) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headers[index].Trim().TrimStart('\uFEFF') |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headers[index].Trim() |
| 131 | local-declaration | 지역 변수를 선언합니다: var name = headers[index].Trim().TrimStart('\uFEFF'); |
| 131 | variable-initializer | 변수의 초기값을 지정합니다: name = headers[index].Trim().TrimStart('\uFEFF') |
| 132 | if | 조건에 따라 분기합니다: if (name.Length > 0) |
| 133 | assignment | 값을 대상에 대입합니다: firstRow[name] = index < values.Length ? values[index].Trim() : "" |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values[index].Trim() |
| 133 | conditional-expression | 조건에 따라 결과식을 선택합니다: index < values.Length ? values[index].Trim() : "" |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ParseSavedAt(Value(firstRow, "SAVED_AT", "SavedAt"), fallbackSavedAt) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Value(firstRow, "SAVED_AT", "SavedAt") |
| 136 | local-declaration | 지역 변수를 선언합니다: var savedAt = ParseSavedAt(Value(firstRow, "SAVED_AT", "SavedAt"), fallbackSavedAt); |
| 136 | variable-initializer | 변수의 초기값을 지정합니다: savedAt = ParseSavedAt(Value(firstRow, "SAVED_AT", "SavedAt"), fallbackSavedAt) |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(Value(firstRow, "TOTAL_COUNT"), NumberStyles.Integer, CultureInfo.InvariantCulture, out var count) |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Value(firstRow, "TOTAL_COUNT") |
| 137 | conditional-expression | 조건에 따라 결과식을 선택합니다: int.TryParse(Value(firstRow, "TOTAL_COUNT"), NumberStyles.Integer, CultureInfo.InvariantCulture, out var count) ? count : null |
| 137 | local-declaration | 지역 변수를 선언합니다: int? totalCount = int.TryParse(Value(firstRow, "TOTAL_COUNT"), NumberStyles.Integer, CultureInfo.InvariantCulture, out var count) ? count : null; |
| 137 | variable-initializer | 변수의 초기값을 지정합니다: totalCount = int.TryParse(Value(firstRow, "TOTAL_COUNT"), NumberStyles.Integer, CultureInfo.InvariantCulture, out var count) ? count : null |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValueOrFallback(firstRow, defaultRunType, "RUN_TYPE") |
| 140 | local-declaration | 지역 변수를 선언합니다: var runType = ValueOrFallback(firstRow, defaultRunType, "RUN_TYPE"); |
| 140 | variable-initializer | 변수의 초기값을 지정합니다: runType = ValueOrFallback(firstRow, defaultRunType, "RUN_TYPE") |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewResultCategory.Manual(runType) |
| 141 | if | 조건에 따라 분기합니다: if (legacySelect && CReviewResultCategory.Manual(runType) is null) |
| 142 | assignment | 값을 대상에 대입합니다: runType = resultType |
| 144 | if | 조건에 따라 분기합니다: if (manual && resultType == "ALL_SHOT") |
| 145 | assignment | 값을 대상에 대입합니다: category = CReviewResultCategory.Manual(runType) ?? category |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewResultCategory.Manual(runType) |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_REVIEW_RESULT_CATALOG_ITEM( fullPath, fileName, source, category, ValueOrFallback(firstRow, fallbackRecipeId, "RECIPE_ID", "Recipe"), savedAt, NormalizeCatalogStatus(Value(firstRow, "RESULT_STATUS", "ResultStatus"… |
| 146 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_REVIEW_RESULT_CATALOG_ITEM( fullPath, fileName, source, category, ValueOrFallback(firstRow, fallbackRecipeId, "RECIPE_ID", "Recipe"), savedAt, NormalizeCatalogStatus(Value(firstRow, "RESULT_STATUS", "ResultStatus", " |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValueOrFallback(firstRow, fallbackRecipeId, "RECIPE_ID", "Recipe") |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeCatalogStatus(Value(firstRow, "RESULT_STATUS", "ResultStatus", "STATE", "State")) |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Value(firstRow, "RESULT_STATUS", "ResultStatus", "STATE", "State") |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValueOrFallback(firstRow, string.IsNullOrWhiteSpace(fallbackGlassId) ? "UNLINKED" : fallbackGlassId, "GLASS_ID", "GLASS_NAME", "Glass") |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(fallbackGlassId) |
| 154 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(fallbackGlassId) ? "UNLINKED" : fallbackGlassId |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValueOrFallback(firstRow, "-", "METHOD", "INSPECTION_METHOD") |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Value(firstRow, "RESULT_MESSAGE", "DETAIL", "Detail") |
| 160 | catch | 지정 예외를 처리합니다: catch (Exception exception) when (exception is IOException or UnauthorizedAccessException or MalformedLineException or InvalidDataException) |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_REVIEW_RESULT_CATALOG_ITEM( fullPath, fileName, source, category, fallbackRecipeId, fallbackSavedAt, "INVALID", string.IsNullOrWhiteSpace(fallbackGlassId) ? "UNLINKED" : fallbackGlassId, defaultRunType, "-", null,… |
| 162 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_REVIEW_RESULT_CATALOG_ITEM( fullPath, fileName, source, category, fallbackRecipeId, fallbackSavedAt, "INVALID", string.IsNullOrWhiteSpace(fallbackGlassId) ? "UNLINKED" : fallbackGlassId, defaultRunType, "-", null, ex |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(fallbackGlassId) |
| 170 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(fallbackGlassId) ? "UNLINKED" : fallbackGlassId |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadCatalogItem"]
 N0["L117 try"]
 M -->|포함| N0
 N1["L129 for"]
 N0 -->|포함| N1
 N2["L132 if"]
 N1 -->|포함| N2
 N3["L141 if"]
 N0 -->|포함| N3
 N4["L144 if"]
 N0 -->|포함| N4
 N5["L160 catch"]
 N0 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Value` · L178–178

[Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:178–178](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs#L178-L178)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.ReviewResult.CReviewResultFile.Value(System.Collections.Generic.IReadOnlyDictionary<string, string>, params string[]) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:180:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| values | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| names | string[] | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:136–136](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs#L136-L136) | Value | False |
| [Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:137–137](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs#L137-L137) | Value | False |
| [Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:153–153](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs#L153-L153) | Value | False |
| [Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:158–158](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs#L158-L158) | Value | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 178 | ValueOrFallback | resolved | string Drilling.File.ReviewResult.CReviewResultFile.ValueOrFallback(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, params string[]) · Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:180 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValueOrFallback(values, "", names) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValueOrFallback` · L180–188

[Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:180–188](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs#L180-L188)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.ReviewResult.CReviewResultFile.ValueOrFallback(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, params string[]) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:180:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| values | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| fallback | string | None | False /  |
| names | string[] | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:140–140](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs#L140-L140) | ValueOrFallback | False |
| [Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:151–151](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs#L151-L151) | ValueOrFallback | False |
| [Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:154–154](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs#L154-L154) | ValueOrFallback | False |
| [Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:156–156](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs#L156-L156) | ValueOrFallback | False |
| [Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:178–178](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs#L178-L178) | ValueOrFallback | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 184 | values.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.TryGetValue(string, out string) |
| 184 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 182 | foreach | 컬렉션 요소를 순회합니다: foreach (var name in names) |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.TryGetValue(name, out var value) |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(value) |
| 184 | if | 조건에 따라 분기합니다: if (values.TryGetValue(name, out var value) && !string.IsNullOrWhiteSpace(value)) |
| 185 | return | 호출자에게 값 또는 제어를 반환합니다: return value; |
| 187 | return | 호출자에게 값 또는 제어를 반환합니다: return fallback; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ValueOrFallback"]
 N0["L182 foreach"]
 M -->|포함| N0
 N1["L184 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ParseSavedAt` · L190–195

[Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:190–195](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs#L190-L195)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.DateTimeOffset Drilling.File.ReviewResult.CReviewResultFile.ParseSavedAt(string, System.DateTimeOffset) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.DateTimeOffset |
| 소속 타입 | source:Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:180:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |
| fallback | System.DateTimeOffset | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:136–136](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs#L136-L136) | ParseSavedAt | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 192 | DateTimeOffset.TryParse | resolved | bool System.DateTimeOffset.TryParse(string?, System.IFormatProvider?, System.Globalization.DateTimeStyles, out System.DateTimeOffset) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.TryParse(value, CultureInfo.InvariantCulture, DateTimeStyles.AssumeLocal, out var savedAt) |
| 192 | conditional-expression | 조건에 따라 결과식을 선택합니다: DateTimeOffset.TryParse(value, CultureInfo.InvariantCulture, DateTimeStyles.AssumeLocal, out var savedAt) ? savedAt : fallback |
| 192 | return | 호출자에게 값 또는 제어를 반환합니다: return DateTimeOffset.TryParse(value, CultureInfo.InvariantCulture, DateTimeStyles.AssumeLocal, out var savedAt) ? savedAt : fallback; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NormalizeCatalogStatus` · L197–201

[Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:197–201](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs#L197-L201)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.ReviewResult.CReviewResultFile.NormalizeCatalogStatus(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:180:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:153–153](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs#L153-L153) | NormalizeCatalogStatus | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 199 | value.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 199 | value.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim().ToUpperInvariant() |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim() |
| 199 | local-declaration | 지역 변수를 선언합니다: var status = value.Trim().ToUpperInvariant(); |
| 199 | variable-initializer | 변수의 초기값을 지정합니다: status = value.Trim().ToUpperInvariant() |
| 200 | conditional-expression | 조건에 따라 결과식을 선택합니다: status.Length == 0 ? "UNKNOWN" : status |
| 200 | return | 호출자에게 값 또는 제어를 반환합니다: return status.Length == 0 ? "UNKNOWN" : status; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
