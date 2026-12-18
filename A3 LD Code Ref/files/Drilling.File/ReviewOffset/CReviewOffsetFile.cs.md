# Drilling.File/ReviewOffset/CReviewOffsetFile.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 543678f2c0c5632cfffefca3a42214eb50f93a8c |
| 원본 SHA256 | aef7d4ad02e1f53926a11af2ad80ed3572de680b208e3c1f8deec7c4e15ccd5a |
| 파일 분류 | code |
| 원본 크기/행 | 53,587 bytes / 1,104 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs) |

## 파일의 역할과 읽는 순서

정의·설정·레시피·결과·스크립트의 파일 입출력과 데이터 형식을 담당합니다. 저장 필드를 통신 송신 필드로 단정하지 않습니다.

![파일 관계도](../../../diagrams/files/65da6aca58ad6467a3ff.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CReviewOffsetFile | ClassDeclaration | 10–1104 | CReviewOffsetFile: CReviewOffsetFileBase |
| ST_APPLY_HISTORY_CACHE | RecordDeclaration | 58–62 | ST_APPLY_HISTORY_CACHE |
| ST_RECIPE_APPLY_HISTORY_CACHE | RecordDeclaration | 64–65 | ST_RECIPE_APPLY_HISTORY_CACHE |
| OffsetColumns | ClassDeclaration | 1001–1010 | OffsetColumns |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| ApplyHistoryDirectoryName | FieldDeclaration | L12–12 | string Drilling.File.ReviewOffset.CReviewOffsetFile.ApplyHistoryDirectoryName |
| ApplyHistoryFileName | FieldDeclaration | L13–13 | string Drilling.File.ReviewOffset.CReviewOffsetFile.ApplyHistoryFileName |
| Headers | FieldDeclaration | L14–23 | System.Collections.Generic.IReadOnlyList<string> Drilling.File.ReviewOffset.CReviewOffsetFile.Headers |
| RequiredHeaderGroups | FieldDeclaration | L25–31 | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyList<string>> Drilling.File.ReviewOffset.CReviewOffsetFile.RequiredHeaderGroups |
| ApplyHistoryHeaders | FieldDeclaration | L33–38 | System.Collections.Generic.IReadOnlyList<string> Drilling.File.ReviewOffset.CReviewOffsetFile.ApplyHistoryHeaders |
| ApplyHistoryRequiredHeaderGroups | FieldDeclaration | L40–45 | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyList<string>> Drilling.File.ReviewOffset.CReviewOffsetFile.ApplyHistoryRequiredHeaderGroups |
| _applicationRoot | FieldDeclaration | L47–47 | string Drilling.File.ReviewOffset.CReviewOffsetFile._applicationRoot |
| _recipeRoot | FieldDeclaration | L48–48 | string Drilling.File.ReviewOffset.CReviewOffsetFile._recipeRoot |
| _now | FieldDeclaration | L49–49 | System.Func<System.DateTimeOffset> Drilling.File.ReviewOffset.CReviewOffsetFile._now |
| StoreLocks | FieldDeclaration | L50–50 | System.Collections.Concurrent.ConcurrentDictionary<string, System.Threading.SemaphoreSlim> Drilling.File.ReviewOffset.CReviewOffsetFile.StoreLocks |
| _fileLock | FieldDeclaration | L51–51 | System.Threading.SemaphoreSlim Drilling.File.ReviewOffset.CReviewOffsetFile._fileLock |
| _displayCache | FieldDeclaration | L52–52 | (string RecipeId, string Path, long Length, System.DateTime LastWrite, System.DateTime Created, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Value)? Drilling.File.ReviewOffset.CReviewOffsetFile._displayCache |
| _applyHistoryCache | FieldDeclaration | L53–54 | System.Collections.Generic.Dictionary<string, Drilling.File.ReviewOffset.CReviewOffsetFile.ST_APPLY_HISTORY_CACHE> Drilling.File.ReviewOffset.CReviewOffsetFile._applyHistoryCache |
| _recipeApplyHistoryCache | FieldDeclaration | L55–56 | System.Collections.Generic.Dictionary<string, Drilling.File.ReviewOffset.CReviewOffsetFile.ST_RECIPE_APPLY_HISTORY_CACHE> Drilling.File.ReviewOffset.CReviewOffsetFile._recipeApplyHistoryCache |
| .ctor | ConstructorDeclaration | L67–74 | Drilling.File.ReviewOffset.CReviewOffsetFile.CReviewOffsetFile(string, System.Func<System.DateTimeOffset>?) |
| RootPath | PropertyDeclaration | L76–76 | string Drilling.File.ReviewOffset.CReviewOffsetFile.RootPath |
| LoadLatestForDisplay | MethodDeclaration | L78–109 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Drilling.File.ReviewOffset.CReviewOffsetFile.LoadLatestForDisplay(string, System.Threading.CancellationToken) |
| LoadLatest | MethodDeclaration | L111–125 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Drilling.File.ReviewOffset.CReviewOffsetFile.LoadLatest(string, System.Threading.CancellationToken) |
| LoadLatestCore | MethodDeclaration | L127–152 | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Drilling.File.ReviewOffset.CReviewOffsetFile.LoadLatestCore(string, System.Threading.CancellationToken) |
| SaveNew | MethodDeclaration | L154–158 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Drilling.File.ReviewOffset.CReviewOffsetFile.SaveNew(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, System.Threading.CancellationToken) |
| SaveNewIfLatestUnchanged | MethodDeclaration | L160–163 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Drilling.File.ReviewOffset.CReviewOffsetFile.SaveNewIfLatestUnchanged(string, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, System.Threading.CancellationToken) |
| SaveNewWithExpected | MethodDeclaration | L165–179 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Drilling.File.ReviewOffset.CReviewOffsetFile.SaveNewWithExpected(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA?, System.Threading.CancellationToken) |
| FindSourceApplication | MethodDeclaration | L181–202 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION?> Drilling.File.ReviewOffset.CReviewOffsetFile.FindSourceApplication(string, string, System.Threading.CancellationToken) |
| SaveNewFromSource | MethodDeclaration | L204–210 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Drilling.File.ReviewOffset.CReviewOffsetFile.SaveNewFromSource(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, bool, System.Threading.CancellationToken) |
| SaveNewFromSourceIfUnchanged | MethodDeclaration | L212–216 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Drilling.File.ReviewOffset.CReviewOffsetFile.SaveNewFromSourceIfUnchanged(string, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, bool, System.Threading.CancellationToken) |
| SaveSourceWithExpected | MethodDeclaration | L218–289 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Drilling.File.ReviewOffset.CReviewOffsetFile.SaveSourceWithExpected(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, bool, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA?, System.Threading.CancellationToken) |
| FindCommittedSourceApplication | MethodDeclaration | L292–311 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION?> Drilling.File.ReviewOffset.CReviewOffsetFile.FindCommittedSourceApplication(string, string, System.Threading.CancellationToken) |
| SaveNewIfUnchanged | MethodDeclaration | L314–360 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Drilling.File.ReviewOffset.CReviewOffsetFile.SaveNewIfUnchanged(string, string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, System.Threading.CancellationToken, string?) |
| Full | LocalFunctionStatement | L332–332 | string Full(string) |
| VerifyExpectedBasis | MethodDeclaration | L364–389 | System.IO.FileStream? Drilling.File.ReviewOffset.CReviewOffsetFile.VerifyExpectedBasis(string, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA, System.Threading.CancellationToken) |
| Full | LocalFunctionStatement | L370–370 | string Full(string) |
| SaveNewCore | MethodDeclaration | L391–451 | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Drilling.File.ReviewOffset.CReviewOffsetFile.SaveNewCore(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, System.Threading.CancellationToken, System.DateTimeOffset?) |
| RollbackLatest | MethodDeclaration | L453–593 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_ROLLBACK_RESULT> Drilling.File.ReviewOffset.CReviewOffsetFile.RollbackLatest(string, string, System.Threading.CancellationToken) |
| EnumerateActiveFiles | MethodDeclaration | L595–600 | System.Collections.Generic.IEnumerable<string> Drilling.File.ReviewOffset.CReviewOffsetFile.EnumerateActiveFiles(string) |
| AcquireProcessLease | MethodDeclaration | L602–618 | System.Threading.Tasks.Task<System.IO.FileStream> Drilling.File.ReviewOffset.CReviewOffsetFile.AcquireProcessLease(System.Threading.CancellationToken) |
| HistoryFingerprint | MethodDeclaration | L620–634 | string Drilling.File.ReviewOffset.CReviewOffsetFile.HistoryFingerprint(string, System.Threading.CancellationToken) |
| OpenStableRead | MethodDeclaration | L636–636 | System.IO.FileStream Drilling.File.ReviewOffset.CReviewOffsetFile.OpenStableRead(string) |
| Digest | MethodDeclaration | L637–637 | string Drilling.File.ReviewOffset.CReviewOffsetFile.Digest(System.IO.Stream) |
| FileDigest | MethodDeclaration | L638–638 | string Drilling.File.ReviewOffset.CReviewOffsetFile.FileDigest(string) |
| WrittenValue | MethodDeclaration | L639–639 | double Drilling.File.ReviewOffset.CReviewOffsetFile.WrittenValue(double) |
| FindSourceApplicationAcrossHistory | MethodDeclaration | L641–681 | Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION? Drilling.File.ReviewOffset.CReviewOffsetFile.FindSourceApplicationAcrossHistory(string, string, System.Threading.CancellationToken) |
| UpdateRecipeApplyHistoryCache | MethodDeclaration | L683–703 | void Drilling.File.ReviewOffset.CReviewOffsetFile.UpdateRecipeApplyHistoryCache(string, Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION) |
| LoadApplyHistory | MethodDeclaration | L705–782 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION> Drilling.File.ReviewOffset.CReviewOffsetFile.LoadApplyHistory(string, System.Threading.CancellationToken) |
| AppendApplyHistory | MethodDeclaration | L784–795 | void Drilling.File.ReviewOffset.CReviewOffsetFile.AppendApplyHistory(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>, Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION, System.Threading.CancellationToken) |
| WriteApplyHistory | MethodDeclaration | L797–824 | void Drilling.File.ReviewOffset.CReviewOffsetFile.WriteApplyHistory(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>, System.Threading.CancellationToken) |
| UpdateApplyHistoryCache | MethodDeclaration | L826–847 | void Drilling.File.ReviewOffset.CReviewOffsetFile.UpdateApplyHistoryCache(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>) |
| ToApplyHistoryCsvRow | MethodDeclaration | L849–858 | System.Collections.Generic.IReadOnlyDictionary<string, string> Drilling.File.ReviewOffset.CReviewOffsetFile.ToApplyHistoryCsvRow(Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION) |
| GetApplyHistoryPath | MethodDeclaration | L860–870 | string Drilling.File.ReviewOffset.CReviewOffsetFile.GetApplyHistoryPath(string, System.DateTimeOffset) |
| NormalizeSourceIdentity | MethodDeclaration | L872–897 | string Drilling.File.ReviewOffset.CReviewOffsetFile.NormalizeSourceIdentity(string, bool) |
| NormalizeStoredSourceIdentity | MethodDeclaration | L899–905 | string Drilling.File.ReviewOffset.CReviewOffsetFile.NormalizeStoredSourceIdentity(string) |
| RequireRecipeId | MethodDeclaration | L907–916 | string Drilling.File.ReviewOffset.CReviewOffsetFile.RequireRecipeId(string, string) |
| CreateArchivePath | MethodDeclaration | L918–929 | string Drilling.File.ReviewOffset.CReviewOffsetFile.CreateArchivePath(string, string) |
| ReadSnapshotFile | MethodDeclaration | L933–940 | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Drilling.File.ReviewOffset.CReviewOffsetFile.ReadSnapshotFile(string, string, System.Threading.CancellationToken) |
| _lastParsed | FieldDeclaration | L942–942 | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA? Drilling.File.ReviewOffset.CReviewOffsetFile._lastParsed |
| Load | MethodDeclaration | L944–994 | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Drilling.File.ReviewOffset.CReviewOffsetFile.Load(string, string, System.Threading.CancellationToken) |
| GetRecipeOffsetDirectory | MethodDeclaration | L996–999 | string Drilling.File.ReviewOffset.CReviewOffsetFile.GetRecipeOffsetDirectory(string) |
| Cell | FieldDeclaration | L1003–1003 | int Drilling.File.ReviewOffset.CReviewOffsetFile.OffsetColumns.Cell |
| Shot | FieldDeclaration | L1004–1004 | int Drilling.File.ReviewOffset.CReviewOffsetFile.OffsetColumns.Shot |
| X | FieldDeclaration | L1005–1005 | int Drilling.File.ReviewOffset.CReviewOffsetFile.OffsetColumns.X |
| Y | FieldDeclaration | L1006–1006 | int Drilling.File.ReviewOffset.CReviewOffsetFile.OffsetColumns.Y |
| Space | FieldDeclaration | L1007–1007 | int Drilling.File.ReviewOffset.CReviewOffsetFile.OffsetColumns.Space |
| State | FieldDeclaration | L1008–1008 | int Drilling.File.ReviewOffset.CReviewOffsetFile.OffsetColumns.State |
| InitializedAt | FieldDeclaration | L1009–1009 | int Drilling.File.ReviewOffset.CReviewOffsetFile.OffsetColumns.InitializedAt |
| ToOffsetRow | MethodDeclaration | L1012–1050 | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW Drilling.File.ReviewOffset.CReviewOffsetFile.ToOffsetRow(Drilling.File.Parser.CCsvParser.CsvCursor, Drilling.File.ReviewOffset.CReviewOffsetFile.OffsetColumns, System.DateTimeOffset) |
| Number | LocalFunctionStatement | L1020–1022 | double Number(System.ReadOnlySpan<char>, string) |
| ToCsvRow | MethodDeclaration | L1052–1064 | System.Collections.Generic.IReadOnlyDictionary<string, string> Drilling.File.ReviewOffset.CReviewOffsetFile.ToCsvRow(Drilling.Common.Review.ST_REVIEW_OFFSET_ROW) |
| TryParseSavedAt | MethodDeclaration | L1066–1083 | System.DateTimeOffset? Drilling.File.ReviewOffset.CReviewOffsetFile.TryParseSavedAt(string) |
| NormalizeRecipeId | MethodDeclaration | L1085–1088 | string Drilling.File.ReviewOffset.CReviewOffsetFile.NormalizeRecipeId(string) |
| FormatDouble | MethodDeclaration | L1090–1093 | string Drilling.File.ReviewOffset.CReviewOffsetFile.FormatDouble(double) |
| SanitizeFileName | MethodDeclaration | L1095–1103 | string Drilling.File.ReviewOffset.CReviewOffsetFile.SanitizeFileName(string) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `ApplyHistoryDirectoryName` · L12–12

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:12–12](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L12-L12)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.ReviewOffset.CReviewOffsetFile.ApplyHistoryDirectoryName |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 12 | variable-initializer | 변수의 초기값을 지정합니다: ApplyHistoryDirectoryName = "_apply" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `ApplyHistoryFileName` · L13–13

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L13-L13)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.ReviewOffset.CReviewOffsetFile.ApplyHistoryFileName |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 13 | variable-initializer | 변수의 초기값을 지정합니다: ApplyHistoryFileName = "AppliedSources.csv" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Headers` · L14–23

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:14–23](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L14-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.File.ReviewOffset.CReviewOffsetFile.Headers |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 14 | variable-initializer | 변수의 초기값을 지정합니다: Headers = [ "CELLID", "SHOTID", "REVIEWOFFSETX", "REVIEWOFFSETY", "COORDINATE_SPACE", "MEASUREMENT_STATE", "MEASUREMENT_INITIALIZED_AT" ] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `RequiredHeaderGroups` · L25–31

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:25–31](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L25-L31)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyList<string>> Drilling.File.ReviewOffset.CReviewOffsetFile.RequiredHeaderGroups |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyList<string>> |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 25 | variable-initializer | 변수의 초기값을 지정합니다: RequiredHeaderGroups = [ ["CELLID"], ["SHOTID"], ["REVIEWOFFSETX"], ["REVIEWOFFSETY"] ] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `ApplyHistoryHeaders` · L33–38

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:33–38](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L33-L38)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.File.ReviewOffset.CReviewOffsetFile.ApplyHistoryHeaders |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 33 | variable-initializer | 변수의 초기값을 지정합니다: ApplyHistoryHeaders = [ "SOURCE_RESULT_FILE", "OFFSET_FILE", "APPLIED_AT" ] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `ApplyHistoryRequiredHeaderGroups` · L40–45

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:40–45](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L40-L45)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyList<string>> Drilling.File.ReviewOffset.CReviewOffsetFile.ApplyHistoryRequiredHeaderGroups |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyList<string>> |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 40 | variable-initializer | 변수의 초기값을 지정합니다: ApplyHistoryRequiredHeaderGroups = [ ["SOURCE_RESULT_FILE"], ["OFFSET_FILE"], ["APPLIED_AT"] ] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_applicationRoot` · L47–47

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:47–47](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L47-L47)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.ReviewOffset.CReviewOffsetFile._applicationRoot |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_recipeRoot` · L48–48

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:48–48](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L48-L48)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.ReviewOffset.CReviewOffsetFile._recipeRoot |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_now` · L49–49

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:49–49](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L49-L49)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<System.DateTimeOffset> Drilling.File.ReviewOffset.CReviewOffsetFile._now |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Func<System.DateTimeOffset> |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `StoreLocks` · L50–50

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:50–50](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L50-L50)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Concurrent.ConcurrentDictionary<string, System.Threading.SemaphoreSlim> Drilling.File.ReviewOffset.CReviewOffsetFile.StoreLocks |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | System.Collections.Concurrent.ConcurrentDictionary<string, System.Threading.SemaphoreSlim> |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 50 | new | resolved | System.Collections.Concurrent.ConcurrentDictionary<string, System.Threading.SemaphoreSlim>.ConcurrentDictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.OrdinalIgnoreCase) |
| 50 | variable-initializer | 변수의 초기값을 지정합니다: StoreLocks = new(StringComparer.OrdinalIgnoreCase) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_fileLock` · L51–51

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:51–51](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L51-L51)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.SemaphoreSlim Drilling.File.ReviewOffset.CReviewOffsetFile._fileLock |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Threading.SemaphoreSlim |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_displayCache` · L52–52

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:52–52](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L52-L52)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (string RecipeId, string Path, long Length, System.DateTime LastWrite, System.DateTime Created, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Value)? Drilling.File.ReviewOffset.CReviewOffsetFile._displayCache |
| 접근/수식자 | Private / private |
| 반환/값 타입 | (string RecipeId, string Path, long Length, System.DateTime LastWrite, System.DateTime Created, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Value)? |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_applyHistoryCache` · L53–54

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:53–54](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L53-L54)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, Drilling.File.ReviewOffset.CReviewOffsetFile.ST_APPLY_HISTORY_CACHE> Drilling.File.ReviewOffset.CReviewOffsetFile._applyHistoryCache |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, Drilling.File.ReviewOffset.CReviewOffsetFile.ST_APPLY_HISTORY_CACHE> |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 54 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.File.ReviewOffset.CReviewOffsetFile.ST_APPLY_HISTORY_CACHE>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: _applyHistoryCache = new(StringComparer.OrdinalIgnoreCase) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.OrdinalIgnoreCase) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_recipeApplyHistoryCache` · L55–56

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:55–56](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L55-L56)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, Drilling.File.ReviewOffset.CReviewOffsetFile.ST_RECIPE_APPLY_HISTORY_CACHE> Drilling.File.ReviewOffset.CReviewOffsetFile._recipeApplyHistoryCache |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, Drilling.File.ReviewOffset.CReviewOffsetFile.ST_RECIPE_APPLY_HISTORY_CACHE> |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 56 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.File.ReviewOffset.CReviewOffsetFile.ST_RECIPE_APPLY_HISTORY_CACHE>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: _recipeApplyHistoryCache = new(StringComparer.OrdinalIgnoreCase) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.OrdinalIgnoreCase) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L67–74

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:67–74](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L67-L74)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.File.ReviewOffset.CReviewOffsetFile.CReviewOffsetFile(string, System.Func<System.DateTimeOffset>?) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| configRoot | string | None | False /  |
| now | System.Func<System.DateTimeOffset>? | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CAppStartup.cs:38–38](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/CAppStartup.cs#L38-L38) | new CReviewOffsetFile | False |
| [tests/ManualInspection/BackendReadHarness/FinalOffsetParityCases.cs:99–99](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/FinalOffsetParityCases.cs#L99-L99) | new CReviewOffsetFile | False |
| [tests/ManualInspection/BackendReadHarness/MeasurementStateCases.cs:41–41](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/MeasurementStateCases.cs#L41-L41) | new CReviewOffsetFile | False |
| [tests/ManualInspection/BackendReadHarness/MeasurementStateCases.cs:105–105](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/MeasurementStateCases.cs#L105-L105) | new CReviewOffsetFile | False |
| [tests/ManualInspection/BackendReadHarness/Program.cs:348–348](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/Program.cs#L348-L348) | new | False |
| [tests/ManualInspection/BridgeWriterHarness/HardeningCases.cs:33–33](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BridgeWriterHarness/HardeningCases.cs#L33-L33) | new CReviewOffsetFile | False |
| [tests/ManualInspection/BridgeWriterHarness/HardeningCases.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BridgeWriterHarness/HardeningCases.cs#L44-L44) | new CReviewOffsetFile | False |
| [tests/ManualInspection/BridgeWriterHarness/HardeningCases.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BridgeWriterHarness/HardeningCases.cs#L62-L62) | new CReviewOffsetFile | False |
| [tests/ManualInspection/BridgeWriterHarness/HardeningCases.cs:70–70](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BridgeWriterHarness/HardeningCases.cs#L70-L70) | new CReviewOffsetFile | False |
| [tests/ManualInspection/BridgeWriterHarness/HardeningCases.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BridgeWriterHarness/HardeningCases.cs#L76-L76) | new CReviewOffsetFile | False |
| [tests/ManualInspection/BridgeWriterHarness/HardeningCases.cs:84–84](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BridgeWriterHarness/HardeningCases.cs#L84-L84) | new CReviewOffsetFile | False |
| [tests/ManualInspection/BridgeWriterHarness/HardeningCases.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BridgeWriterHarness/HardeningCases.cs#L92-L92) | new CReviewOffsetFile | False |
| [tests/ManualInspection/BridgeWriterHarness/Program.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BridgeWriterHarness/Program.cs#L21-L21) | new CReviewOffsetFile | False |
| [tests/ManualInspection/BridgeWriterHarness/Program.cs:157–157](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BridgeWriterHarness/Program.cs#L157-L157) | new CReviewOffsetFile | False |
| [tests/ManualInspection/BridgeWriterHarness/Program.cs:208–208](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BridgeWriterHarness/Program.cs#L208-L208) | new | False |
| [tests/ManualInspection/ControllerHarness/FirstLoadStateCases.cs:118–118](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/ControllerHarness/FirstLoadStateCases.cs#L118-L118) | new | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 69 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 70 | Directory.GetParent | resolved | System.IO.DirectoryInfo? System.IO.Directory.GetParent(string) |
| 71 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 72 | StoreLocks.GetOrAdd | resolved | System.Threading.SemaphoreSlim System.Collections.Concurrent.ConcurrentDictionary<string, System.Threading.SemaphoreSlim>.GetOrAdd(string, System.Func<string, System.Threading.SemaphoreSlim>) |
| 72 | new SemaphoreSlim | resolved | System.Threading.SemaphoreSlim.SemaphoreSlim(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(configRoot) |
| 69 | local-declaration | 지역 변수를 선언합니다: var normalizedConfigRoot = Path.GetFullPath(configRoot); |
| 69 | variable-initializer | 변수의 초기값을 지정합니다: normalizedConfigRoot = Path.GetFullPath(configRoot) |
| 70 | assignment | 값을 대상에 대입합니다: _applicationRoot = Directory.GetParent(normalizedConfigRoot)?.FullName ?? normalizedConfigRoot |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetParent(normalizedConfigRoot) |
| 71 | assignment | 값을 대상에 대입합니다: _recipeRoot = Path.Combine(normalizedConfigRoot, "RECIPE") |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(normalizedConfigRoot, "RECIPE") |
| 72 | assignment | 값을 대상에 대입합니다: _fileLock = StoreLocks.GetOrAdd(_recipeRoot, _ => new SemaphoreSlim(1, 1)) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StoreLocks.GetOrAdd(_recipeRoot, _ => new SemaphoreSlim(1, 1)) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new SemaphoreSlim(1, 1) |
| 73 | assignment | 값을 대상에 대입합니다: _now = now ?? (() => DateTimeOffset.Now) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `RootPath` · L76–76

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L76-L76)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.ReviewOffset.CReviewOffsetFile.RootPath |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LoadLatestForDisplay` · L78–109

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:78–109](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L78-L109)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Drilling.File.ReviewOffset.CReviewOffsetFile.LoadLatestForDisplay(string, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipeId | string | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 80 | _fileLock.WaitAsync(cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 80 | _fileLock.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 83 | NormalizeRecipeId | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.NormalizeRecipeId(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1085 |
| 84 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 84 | ST_REVIEW_OFFSET_FILE_DATA.Empty | candidate | OverloadResolutionFailure |
| 85 | GetRecipeOffsetDirectory | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.GetRecipeOffsetDirectory(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:996 |
| 86 | Directory.Exists | resolved | bool System.IO.Directory.Exists(string?) |
| 86 | EnumerateActiveFiles(directory).FirstOrDefault | resolved | string? System.Collections.Generic.IEnumerable<string>.FirstOrDefault<string>() |
| 86 | EnumerateActiveFiles | resolved | System.Collections.Generic.IEnumerable<string> Drilling.File.ReviewOffset.CReviewOffsetFile.EnumerateActiveFiles(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:595 |
| 90 | ST_REVIEW_OFFSET_FILE_DATA.Empty | candidate | OverloadResolutionFailure |
| 94 | new FileInfo | resolved | System.IO.FileInfo.FileInfo(string) |
| 99 | AcquireProcessLease(cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<System.IO.FileStream> System.Threading.Tasks.Task<System.IO.FileStream>.ConfigureAwait(bool) |
| 99 | AcquireProcessLease | resolved | System.Threading.Tasks.Task<System.IO.FileStream> Drilling.File.ReviewOffset.CReviewOffsetFile.AcquireProcessLease(System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:602 |
| 100 | Directory.Exists | resolved | bool System.IO.Directory.Exists(string?) |
| 100 | EnumerateActiveFiles(directory).FirstOrDefault | resolved | string? System.Collections.Generic.IEnumerable<string>.FirstOrDefault<string>() |
| 100 | EnumerateActiveFiles | resolved | System.Collections.Generic.IEnumerable<string> Drilling.File.ReviewOffset.CReviewOffsetFile.EnumerateActiveFiles(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:595 |
| 101 | ST_REVIEW_OFFSET_FILE_DATA.Empty | candidate | OverloadResolutionFailure |
| 102 | new FileInfo | resolved | System.IO.FileInfo.FileInfo(string) |
| 104 | Load | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Drilling.File.ReviewOffset.CReviewOffsetFile.Load(string, string, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:944 |
| 108 | _fileLock.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 80 | await | 비동기 완료를 기다립니다: await _fileLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _fileLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _fileLock.WaitAsync(cancellationToken) |
| 81 | try | 예외 처리 범위입니다: try |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeRecipeId(recipeId) |
| 83 | local-declaration | 지역 변수를 선언합니다: var id = NormalizeRecipeId(recipeId); |
| 83 | variable-initializer | 변수의 초기값을 지정합니다: id = NormalizeRecipeId(recipeId) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(id) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ST_REVIEW_OFFSET_FILE_DATA.Empty(id) |
| 84 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(id)) |
| 84 | return | 호출자에게 값 또는 제어를 반환합니다: return ST_REVIEW_OFFSET_FILE_DATA.Empty(id); |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetRecipeOffsetDirectory(id) |
| 85 | local-declaration | 지역 변수를 선언합니다: var directory = GetRecipeOffsetDirectory(id); |
| 85 | variable-initializer | 변수의 초기값을 지정합니다: directory = GetRecipeOffsetDirectory(id) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Exists(directory) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnumerateActiveFiles(directory).FirstOrDefault() |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnumerateActiveFiles(directory) |
| 86 | conditional-expression | 조건에 따라 결과식을 선택합니다: Directory.Exists(directory) ? EnumerateActiveFiles(directory).FirstOrDefault() : null |
| 86 | local-declaration | 지역 변수를 선언합니다: var path = Directory.Exists(directory) ? EnumerateActiveFiles(directory).FirstOrDefault() : null; |
| 86 | variable-initializer | 변수의 초기값을 지정합니다: path = Directory.Exists(directory) ? EnumerateActiveFiles(directory).FirstOrDefault() : null |
| 87 | if | 조건에 따라 분기합니다: if (path is null) |
| 89 | assignment | 값을 대상에 대입합니다: _displayCache = null |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ST_REVIEW_OFFSET_FILE_DATA.Empty(id) |
| 90 | return | 호출자에게 값 또는 제어를 반환합니다: return ST_REVIEW_OFFSET_FILE_DATA.Empty(id); |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FileInfo(path) |
| 94 | local-declaration | 지역 변수를 선언합니다: var info = new FileInfo(path); |
| 94 | variable-initializer | 변수의 초기값을 지정합니다: info = new FileInfo(path) |
| 95 | if | 조건에 따라 분기합니다: if (_displayCache is { } cached && cached.RecipeId == id && cached.Path == path && info.Exists && cached.Length == info.Length && cached.LastWrite == info.LastWriteTimeUtc && cached.Created == info.CreationTimeUtc) |
| 97 | return | 호출자에게 값 또는 제어를 반환합니다: return cached.Value; |
| 99 | await | 비동기 완료를 기다립니다: await AcquireProcessLease(cancellationToken).ConfigureAwait(false) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AcquireProcessLease(cancellationToken).ConfigureAwait(false) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AcquireProcessLease(cancellationToken) |
| 99 | using-declaration | 정리할 자원을 선언합니다: using var lease = await AcquireProcessLease(cancellationToken).ConfigureAwait(false); |
| 99 | variable-initializer | 변수의 초기값을 지정합니다: lease = await AcquireProcessLease(cancellationToken).ConfigureAwait(false) |
| 100 | assignment | 값을 대상에 대입합니다: path = Directory.Exists(directory) ? EnumerateActiveFiles(directory).FirstOrDefault() : null |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Exists(directory) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnumerateActiveFiles(directory).FirstOrDefault() |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnumerateActiveFiles(directory) |
| 100 | conditional-expression | 조건에 따라 결과식을 선택합니다: Directory.Exists(directory) ? EnumerateActiveFiles(directory).FirstOrDefault() : null |
| 101 | assignment | 값을 대상에 대입합니다: _displayCache = null |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ST_REVIEW_OFFSET_FILE_DATA.Empty(id) |
| 101 | if | 조건에 따라 분기합니다: if (path is null) |
| 101 | return | 호출자에게 값 또는 제어를 반환합니다: return ST_REVIEW_OFFSET_FILE_DATA.Empty(id); |
| 102 | assignment | 값을 대상에 대입합니다: info = new FileInfo(path) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FileInfo(path) |
| 103 | local-declaration | 지역 변수를 선언합니다: var stamp = (info.Length, info.LastWriteTimeUtc, info.CreationTimeUtc); |
| 103 | variable-initializer | 변수의 초기값을 지정합니다: stamp = (info.Length, info.LastWriteTimeUtc, info.CreationTimeUtc) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Load(id, path, cancellationToken) |
| 104 | local-declaration | 지역 변수를 선언합니다: var value = Load(id, path, cancellationToken); |
| 104 | variable-initializer | 변수의 초기값을 지정합니다: value = Load(id, path, cancellationToken) |
| 105 | assignment | 값을 대상에 대입합니다: _displayCache = (id, path, stamp.Length, stamp.LastWriteTimeUtc, stamp.CreationTimeUtc, value) |
| 106 | return | 호출자에게 값 또는 제어를 반환합니다: return value; |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _fileLock.Release() |
| 108 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["LoadLatestForDisplay"]
 N0["L81 try"]
 M -->|포함| N0
 N1["L84 if"]
 N0 -->|포함| N1
 N2["L87 if"]
 N0 -->|포함| N2
 N3["L95 if"]
 N0 -->|포함| N3
 N4["L101 if"]
 N0 -->|포함| N4
 N5["L108 finally"]
 N0 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LoadLatest` · L111–125

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:111–125](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L111-L125)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Drilling.File.ReviewOffset.CReviewOffsetFile.LoadLatest(string, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipeId | string | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 115 | _fileLock.WaitAsync(cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 115 | _fileLock.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 118 | AcquireProcessLease(cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<System.IO.FileStream> System.Threading.Tasks.Task<System.IO.FileStream>.ConfigureAwait(bool) |
| 118 | AcquireProcessLease | resolved | System.Threading.Tasks.Task<System.IO.FileStream> Drilling.File.ReviewOffset.CReviewOffsetFile.AcquireProcessLease(System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:602 |
| 119 | LoadLatestCore | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Drilling.File.ReviewOffset.CReviewOffsetFile.LoadLatestCore(string, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:127 |
| 123 | _fileLock.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 115 | await | 비동기 완료를 기다립니다: await _fileLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _fileLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _fileLock.WaitAsync(cancellationToken) |
| 116 | try | 예외 처리 범위입니다: try |
| 118 | await | 비동기 완료를 기다립니다: await AcquireProcessLease(cancellationToken).ConfigureAwait(false) |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AcquireProcessLease(cancellationToken).ConfigureAwait(false) |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AcquireProcessLease(cancellationToken) |
| 118 | using-declaration | 정리할 자원을 선언합니다: using var processLease = await AcquireProcessLease(cancellationToken).ConfigureAwait(false); |
| 118 | variable-initializer | 변수의 초기값을 지정합니다: processLease = await AcquireProcessLease(cancellationToken).ConfigureAwait(false) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadLatestCore(recipeId, cancellationToken) |
| 119 | return | 호출자에게 값 또는 제어를 반환합니다: return LoadLatestCore(recipeId, cancellationToken); |
| 121 | finally | 종료 정리 구간입니다: finally |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _fileLock.Release() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["LoadLatest"]
 N0["L116 try"]
 M -->|포함| N0
 N1["L121 finally"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LoadLatestCore` · L127–152

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:127–152](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L127-L152)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Drilling.File.ReviewOffset.CReviewOffsetFile.LoadLatestCore(string, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipeId | string | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:119–119](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L119-L119) | LoadLatestCore | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:324–324](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L324-L324) | LoadLatestCore | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:369–369](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L369-L369) | LoadLatestCore | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 131 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 133 | NormalizeRecipeId | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.NormalizeRecipeId(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1085 |
| 134 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 136 | ST_REVIEW_OFFSET_FILE_DATA.Empty | candidate | OverloadResolutionFailure |
| 139 | GetRecipeOffsetDirectory | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.GetRecipeOffsetDirectory(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:996 |
| 140 | Directory.Exists | resolved | bool System.IO.Directory.Exists(string?) |
| 142 | ST_REVIEW_OFFSET_FILE_DATA.Empty | candidate | OverloadResolutionFailure |
| 145 | EnumerateActiveFiles(directory).FirstOrDefault | resolved | string? System.Collections.Generic.IEnumerable<string>.FirstOrDefault<string>() |
| 145 | EnumerateActiveFiles | resolved | System.Collections.Generic.IEnumerable<string> Drilling.File.ReviewOffset.CReviewOffsetFile.EnumerateActiveFiles(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:595 |
| 146 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 148 | ST_REVIEW_OFFSET_FILE_DATA.Empty | candidate | OverloadResolutionFailure |
| 151 | Load | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Drilling.File.ReviewOffset.CReviewOffsetFile.Load(string, string, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:944 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeRecipeId(recipeId) |
| 133 | local-declaration | 지역 변수를 선언합니다: var normalizedRecipeId = NormalizeRecipeId(recipeId); |
| 133 | variable-initializer | 변수의 초기값을 지정합니다: normalizedRecipeId = NormalizeRecipeId(recipeId) |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(normalizedRecipeId) |
| 134 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(normalizedRecipeId)) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ST_REVIEW_OFFSET_FILE_DATA.Empty("") |
| 136 | return | 호출자에게 값 또는 제어를 반환합니다: return ST_REVIEW_OFFSET_FILE_DATA.Empty(""); |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetRecipeOffsetDirectory(normalizedRecipeId) |
| 139 | local-declaration | 지역 변수를 선언합니다: var directory = GetRecipeOffsetDirectory(normalizedRecipeId); |
| 139 | variable-initializer | 변수의 초기값을 지정합니다: directory = GetRecipeOffsetDirectory(normalizedRecipeId) |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Exists(directory) |
| 140 | if | 조건에 따라 분기합니다: if (!Directory.Exists(directory)) |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ST_REVIEW_OFFSET_FILE_DATA.Empty(normalizedRecipeId) |
| 142 | return | 호출자에게 값 또는 제어를 반환합니다: return ST_REVIEW_OFFSET_FILE_DATA.Empty(normalizedRecipeId); |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnumerateActiveFiles(directory).FirstOrDefault() |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnumerateActiveFiles(directory) |
| 145 | local-declaration | 지역 변수를 선언합니다: var latestFile = EnumerateActiveFiles(directory).FirstOrDefault(); |
| 145 | variable-initializer | 변수의 초기값을 지정합니다: latestFile = EnumerateActiveFiles(directory).FirstOrDefault() |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(latestFile) |
| 146 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(latestFile)) |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ST_REVIEW_OFFSET_FILE_DATA.Empty(normalizedRecipeId) |
| 148 | return | 호출자에게 값 또는 제어를 반환합니다: return ST_REVIEW_OFFSET_FILE_DATA.Empty(normalizedRecipeId); |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Load(normalizedRecipeId, latestFile, cancellationToken) |
| 151 | return | 호출자에게 값 또는 제어를 반환합니다: return Load(normalizedRecipeId, latestFile, cancellationToken); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["LoadLatestCore"]
 N0["L134 if"]
 M -->|포함| N0
 N1["L140 if"]
 M -->|포함| N1
 N2["L146 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveNew` · L154–158

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:154–158](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L154-L158)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Drilling.File.ReviewOffset.CReviewOffsetFile.SaveNew(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipeId | string | None | False /  |
| rows | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 158 | SaveNewWithExpected | resolved | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Drilling.File.ReviewOffset.CReviewOffsetFile.SaveNewWithExpected(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA?, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:165 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveNewWithExpected(recipeId,rows,null,cancellationToken) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveNewIfLatestUnchanged` · L160–163

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:160–163](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L160-L163)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Drilling.File.ReviewOffset.CReviewOffsetFile.SaveNewIfLatestUnchanged(string, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipeId | string | None | False /  |
| expected | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA | None | False /  |
| rows | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 163 | SaveNewWithExpected | resolved | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Drilling.File.ReviewOffset.CReviewOffsetFile.SaveNewWithExpected(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA?, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:165 |
| 163 | new ArgumentNullException | resolved | System.ArgumentNullException.ArgumentNullException(string?) |
| 163 | nameof | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveNewWithExpected(recipeId,rows,expected ?? throw new ArgumentNullException(nameof(expected)),cancellationToken) |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentNullException(nameof(expected)) |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(expected) |
| 163 | throw | 예외를 발생/전달합니다: throw new ArgumentNullException(nameof(expected)) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveNewWithExpected` · L165–179

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:165–179](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L165-L179)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Drilling.File.ReviewOffset.CReviewOffsetFile.SaveNewWithExpected(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA?, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipeId | string | None | False /  |
| rows | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> | None | False /  |
| expected | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA? | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:158–158](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L158-L158) | SaveNewWithExpected | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:163–163](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L163-L163) | SaveNewWithExpected | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 168 | _fileLock.WaitAsync(cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 168 | _fileLock.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 171 | AcquireProcessLease(cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<System.IO.FileStream> System.Threading.Tasks.Task<System.IO.FileStream>.ConfigureAwait(bool) |
| 171 | AcquireProcessLease | resolved | System.Threading.Tasks.Task<System.IO.FileStream> Drilling.File.ReviewOffset.CReviewOffsetFile.AcquireProcessLease(System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:602 |
| 172 | VerifyExpectedBasis | resolved | System.IO.FileStream? Drilling.File.ReviewOffset.CReviewOffsetFile.VerifyExpectedBasis(string, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:364 |
| 173 | SaveNewCore | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Drilling.File.ReviewOffset.CReviewOffsetFile.SaveNewCore(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, System.Threading.CancellationToken, System.DateTimeOffset?) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:391 |
| 177 | _fileLock.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 168 | await | 비동기 완료를 기다립니다: await _fileLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _fileLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _fileLock.WaitAsync(cancellationToken) |
| 169 | try | 예외 처리 범위입니다: try |
| 171 | await | 비동기 완료를 기다립니다: await AcquireProcessLease(cancellationToken).ConfigureAwait(false) |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AcquireProcessLease(cancellationToken).ConfigureAwait(false) |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AcquireProcessLease(cancellationToken) |
| 171 | using-declaration | 정리할 자원을 선언합니다: using var processLease = await AcquireProcessLease(cancellationToken).ConfigureAwait(false); |
| 171 | variable-initializer | 변수의 초기값을 지정합니다: processLease = await AcquireProcessLease(cancellationToken).ConfigureAwait(false) |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: VerifyExpectedBasis(recipeId,expected,cancellationToken) |
| 172 | conditional-expression | 조건에 따라 결과식을 선택합니다: expected is null ? null : VerifyExpectedBasis(recipeId,expected,cancellationToken) |
| 172 | using-declaration | 정리할 자원을 선언합니다: using var activeLease = expected is null ? null : VerifyExpectedBasis(recipeId,expected,cancellationToken); |
| 172 | variable-initializer | 변수의 초기값을 지정합니다: activeLease = expected is null ? null : VerifyExpectedBasis(recipeId,expected,cancellationToken) |
| 173 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveNewCore(recipeId, rows, cancellationToken) |
| 173 | return | 호출자에게 값 또는 제어를 반환합니다: return SaveNewCore(recipeId, rows, cancellationToken); |
| 175 | finally | 종료 정리 구간입니다: finally |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _fileLock.Release() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SaveNewWithExpected"]
 N0["L169 try"]
 M -->|포함| N0
 N1["L175 finally"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FindSourceApplication` · L181–202

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:181–202](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L181-L202)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION?> Drilling.File.ReviewOffset.CReviewOffsetFile.FindSourceApplication(string, string, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION?> |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipeId | string | None | False /  |
| sourceResultFile | string | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 186 | _fileLock.WaitAsync(cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 186 | _fileLock.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 189 | AcquireProcessLease(cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<System.IO.FileStream> System.Threading.Tasks.Task<System.IO.FileStream>.ConfigureAwait(bool) |
| 189 | AcquireProcessLease | resolved | System.Threading.Tasks.Task<System.IO.FileStream> Drilling.File.ReviewOffset.CReviewOffsetFile.AcquireProcessLease(System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:602 |
| 190 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 191 | RequireRecipeId | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.RequireRecipeId(string, string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:907 |
| 192 | NormalizeSourceIdentity | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.NormalizeSourceIdentity(string, bool) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:872 |
| 193 | FindSourceApplicationAcrossHistory | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION? Drilling.File.ReviewOffset.CReviewOffsetFile.FindSourceApplicationAcrossHistory(string, string, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:641 |
| 200 | _fileLock.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 186 | await | 비동기 완료를 기다립니다: await _fileLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _fileLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _fileLock.WaitAsync(cancellationToken) |
| 187 | try | 예외 처리 범위입니다: try |
| 189 | await | 비동기 완료를 기다립니다: await AcquireProcessLease(cancellationToken).ConfigureAwait(false) |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AcquireProcessLease(cancellationToken).ConfigureAwait(false) |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AcquireProcessLease(cancellationToken) |
| 189 | using-declaration | 정리할 자원을 선언합니다: using var processLease = await AcquireProcessLease(cancellationToken).ConfigureAwait(false); |
| 189 | variable-initializer | 변수의 초기값을 지정합니다: processLease = await AcquireProcessLease(cancellationToken).ConfigureAwait(false) |
| 190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RequireRecipeId(recipeId, "Review Offset 적용 이력 조회") |
| 191 | local-declaration | 지역 변수를 선언합니다: var normalizedRecipeId = RequireRecipeId(recipeId, "Review Offset 적용 이력 조회"); |
| 191 | variable-initializer | 변수의 초기값을 지정합니다: normalizedRecipeId = RequireRecipeId(recipeId, "Review Offset 적용 이력 조회") |
| 192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeSourceIdentity(sourceResultFile, requireExistingFile: false) |
| 192 | local-declaration | 지역 변수를 선언합니다: var sourceIdentity = NormalizeSourceIdentity(sourceResultFile, requireExistingFile: false); |
| 192 | variable-initializer | 변수의 초기값을 지정합니다: sourceIdentity = NormalizeSourceIdentity(sourceResultFile, requireExistingFile: false) |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FindSourceApplicationAcrossHistory( normalizedRecipeId, sourceIdentity, cancellationToken) |
| 193 | return | 호출자에게 값 또는 제어를 반환합니다: return FindSourceApplicationAcrossHistory( normalizedRecipeId, sourceIdentity, cancellationToken); |
| 198 | finally | 종료 정리 구간입니다: finally |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _fileLock.Release() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FindSourceApplication"]
 N0["L187 try"]
 M -->|포함| N0
 N1["L198 finally"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveNewFromSource` · L204–210

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:204–210](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L204-L210)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Drilling.File.ReviewOffset.CReviewOffsetFile.SaveNewFromSource(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, bool, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipeId | string | None | False /  |
| rows | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> | None | False /  |
| sourceResultFile | string | None | False /  |
| allowDuplicate | bool | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 210 | SaveSourceWithExpected | resolved | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Drilling.File.ReviewOffset.CReviewOffsetFile.SaveSourceWithExpected(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, bool, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA?, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:218 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveSourceWithExpected(recipeId,rows,sourceResultFile,allowDuplicate,null,cancellationToken) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveNewFromSourceIfUnchanged` · L212–216

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:212–216](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L212-L216)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Drilling.File.ReviewOffset.CReviewOffsetFile.SaveNewFromSourceIfUnchanged(string, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, bool, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipeId | string | None | False /  |
| expected | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA | None | False /  |
| rows | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> | None | False /  |
| sourceResultFile | string | None | False /  |
| allowDuplicate | bool | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 215 | SaveSourceWithExpected | resolved | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Drilling.File.ReviewOffset.CReviewOffsetFile.SaveSourceWithExpected(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, bool, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA?, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:218 |
| 216 | new ArgumentNullException | resolved | System.ArgumentNullException.ArgumentNullException(string?) |
| 216 | nameof | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveSourceWithExpected(recipeId,rows,sourceResultFile,allowDuplicate, expected ?? throw new ArgumentNullException(nameof(expected)),cancellationToken) |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentNullException(nameof(expected)) |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(expected) |
| 216 | throw | 예외를 발생/전달합니다: throw new ArgumentNullException(nameof(expected)) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveSourceWithExpected` · L218–289

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:218–289](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L218-L289)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Drilling.File.ReviewOffset.CReviewOffsetFile.SaveSourceWithExpected(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, bool, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA?, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipeId | string | None | False /  |
| rows | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> | None | False /  |
| sourceResultFile | string | None | False /  |
| allowDuplicate | bool | None | False /  |
| expected | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA? | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:210–210](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L210-L210) | SaveSourceWithExpected | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:215–216](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L215-L216) | SaveSourceWithExpected | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 222 | _fileLock.WaitAsync(cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 222 | _fileLock.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 225 | AcquireProcessLease(cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<System.IO.FileStream> System.Threading.Tasks.Task<System.IO.FileStream>.ConfigureAwait(bool) |
| 225 | AcquireProcessLease | resolved | System.Threading.Tasks.Task<System.IO.FileStream> Drilling.File.ReviewOffset.CReviewOffsetFile.AcquireProcessLease(System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:602 |
| 227 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 228 | RequireRecipeId | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.RequireRecipeId(string, string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:907 |
| 229 | VerifyExpectedBasis | resolved | System.IO.FileStream? Drilling.File.ReviewOffset.CReviewOffsetFile.VerifyExpectedBasis(string, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:364 |
| 230 | NormalizeSourceIdentity | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.NormalizeSourceIdentity(string, bool) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:872 |
| 231 | _now | resolved · 동적 구현 선택 가능 | System.DateTimeOffset System.Func<System.DateTimeOffset>.Invoke() |
| 232 | FindSourceApplicationAcrossHistory | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION? Drilling.File.ReviewOffset.CReviewOffsetFile.FindSourceApplicationAcrossHistory(string, string, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:641 |
| 238 | new CReviewOffsetDuplicateSourceException | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 241 | SaveNewCore | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Drilling.File.ReviewOffset.CReviewOffsetFile.SaveNewCore(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, System.Threading.CancellationToken, System.DateTimeOffset?) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:391 |
| 248 | GetApplyHistoryPath | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.GetApplyHistoryPath(string, System.DateTimeOffset) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:860 |
| 249 | LoadApplyHistory | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION> Drilling.File.ReviewOffset.CReviewOffsetFile.LoadApplyHistory(string, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:705 |
| 250 | new ST_REVIEW_OFFSET_SOURCE_APPLICATION | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 254 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 255 | AppendApplyHistory | resolved | void Drilling.File.ReviewOffset.CReviewOffsetFile.AppendApplyHistory(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>, Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:784 |
| 260 | UpdateRecipeApplyHistoryCache | resolved | void Drilling.File.ReviewOffset.CReviewOffsetFile.UpdateRecipeApplyHistoryCache(string, Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:683 |
| 267 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 269 | System.IO.File.Delete | resolved | void System.IO.File.Delete(string) |
| 274 | new AggregateException | resolved | System.AggregateException.AggregateException(string?, params System.Exception[]) |
| 280 | new IOException | resolved | System.IO.IOException.IOException(string?, System.Exception?) |
| 287 | _fileLock.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 222 | await | 비동기 완료를 기다립니다: await _fileLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _fileLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _fileLock.WaitAsync(cancellationToken) |
| 223 | try | 예외 처리 범위입니다: try |
| 225 | await | 비동기 완료를 기다립니다: await AcquireProcessLease(cancellationToken).ConfigureAwait(false) |
| 225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AcquireProcessLease(cancellationToken).ConfigureAwait(false) |
| 225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AcquireProcessLease(cancellationToken) |
| 225 | using-declaration | 정리할 자원을 선언합니다: using var processLease = await AcquireProcessLease(cancellationToken).ConfigureAwait(false); |
| 225 | variable-initializer | 변수의 초기값을 지정합니다: processLease = await AcquireProcessLease(cancellationToken).ConfigureAwait(false) |
| 227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RequireRecipeId(recipeId, "Review Offset 저장") |
| 228 | local-declaration | 지역 변수를 선언합니다: var normalizedRecipeId = RequireRecipeId(recipeId, "Review Offset 저장"); |
| 228 | variable-initializer | 변수의 초기값을 지정합니다: normalizedRecipeId = RequireRecipeId(recipeId, "Review Offset 저장") |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: VerifyExpectedBasis(normalizedRecipeId,expected,cancellationToken) |
| 229 | conditional-expression | 조건에 따라 결과식을 선택합니다: expected is null ? null : VerifyExpectedBasis(normalizedRecipeId,expected,cancellationToken) |
| 229 | using-declaration | 정리할 자원을 선언합니다: using var activeLease = expected is null ? null : VerifyExpectedBasis(normalizedRecipeId,expected,cancellationToken); |
| 229 | variable-initializer | 변수의 초기값을 지정합니다: activeLease = expected is null ? null : VerifyExpectedBasis(normalizedRecipeId,expected,cancellationToken) |
| 230 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeSourceIdentity(sourceResultFile, requireExistingFile: true) |
| 230 | local-declaration | 지역 변수를 선언합니다: var sourceIdentity = NormalizeSourceIdentity(sourceResultFile, requireExistingFile: true); |
| 230 | variable-initializer | 변수의 초기값을 지정합니다: sourceIdentity = NormalizeSourceIdentity(sourceResultFile, requireExistingFile: true) |
| 231 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _now() |
| 231 | local-declaration | 지역 변수를 선언합니다: var appliedAt = _now(); |
| 231 | variable-initializer | 변수의 초기값을 지정합니다: appliedAt = _now() |
| 232 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FindSourceApplicationAcrossHistory( normalizedRecipeId, sourceIdentity, cancellationToken) |
| 232 | local-declaration | 지역 변수를 선언합니다: var existing = FindSourceApplicationAcrossHistory( normalizedRecipeId, sourceIdentity, cancellationToken); |
| 232 | variable-initializer | 변수의 초기값을 지정합니다: existing = FindSourceApplicationAcrossHistory( normalizedRecipeId, sourceIdentity, cancellationToken) |
| 236 | if | 조건에 따라 분기합니다: if (existing is not null && !allowDuplicate) |
| 238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CReviewOffsetDuplicateSourceException(existing) |
| 238 | throw | 예외를 발생/전달합니다: throw new CReviewOffsetDuplicateSourceException(existing); |
| 241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveNewCore( normalizedRecipeId, rows, cancellationToken, appliedAt) |
| 241 | local-declaration | 지역 변수를 선언합니다: var saved = SaveNewCore( normalizedRecipeId, rows, cancellationToken, appliedAt); |
| 241 | variable-initializer | 변수의 초기값을 지정합니다: saved = SaveNewCore( normalizedRecipeId, rows, cancellationToken, appliedAt) |
| 246 | try | 예외 처리 범위입니다: try |
| 248 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetApplyHistoryPath(normalizedRecipeId, saved.SavedAt) |
| 248 | local-declaration | 지역 변수를 선언합니다: var historyPath = GetApplyHistoryPath(normalizedRecipeId, saved.SavedAt); |
| 248 | variable-initializer | 변수의 초기값을 지정합니다: historyPath = GetApplyHistoryPath(normalizedRecipeId, saved.SavedAt) |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadApplyHistory(historyPath, cancellationToken) |
| 249 | local-declaration | 지역 변수를 선언합니다: var historyRows = LoadApplyHistory(historyPath, cancellationToken); |
| 249 | variable-initializer | 변수의 초기값을 지정합니다: historyRows = LoadApplyHistory(historyPath, cancellationToken) |
| 250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_REVIEW_OFFSET_SOURCE_APPLICATION( sourceIdentity, saved.FileName, saved.SavedAt, Path.GetFullPath(historyPath)) |
| 250 | local-declaration | 지역 변수를 선언합니다: var application = new ST_REVIEW_OFFSET_SOURCE_APPLICATION( sourceIdentity, saved.FileName, saved.SavedAt, Path.GetFullPath(historyPath)); |
| 250 | variable-initializer | 변수의 초기값을 지정합니다: application = new ST_REVIEW_OFFSET_SOURCE_APPLICATION( sourceIdentity, saved.FileName, saved.SavedAt, Path.GetFullPath(historyPath)) |
| 254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(historyPath) |
| 255 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AppendApplyHistory( historyPath, historyRows, application, cancellationToken) |
| 260 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateRecipeApplyHistoryCache(normalizedRecipeId, application) |
| 261 | return | 호출자에게 값 또는 제어를 반환합니다: return saved; |
| 263 | catch | 지정 예외를 처리합니다: catch (Exception historyError) |
| 265 | try | 예외 처리 범위입니다: try |
| 267 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(saved.FilePath) |
| 267 | if | 조건에 따라 분기합니다: if (System.IO.File.Exists(saved.FilePath)) |
| 269 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Delete(saved.FilePath) |
| 272 | catch | 지정 예외를 처리합니다: catch (Exception cleanupError) |
| 274 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new AggregateException( "Review Offset 적용 이력 저장 실패 후 신규 Offset 파일 정리에도 실패했습니다.", historyError, cleanupError) |
| 274 | throw | 예외를 발생/전달합니다: throw new AggregateException( "Review Offset 적용 이력 저장 실패 후 신규 Offset 파일 정리에도 실패했습니다.", historyError, cleanupError); |
| 280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException( "Review Offset 적용 이력을 저장하지 못해 신규 Offset 파일 생성을 취소했습니다.", historyError) |
| 280 | throw | 예외를 발생/전달합니다: throw new IOException( "Review Offset 적용 이력을 저장하지 못해 신규 Offset 파일 생성을 취소했습니다.", historyError); |
| 285 | finally | 종료 정리 구간입니다: finally |
| 287 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _fileLock.Release() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SaveSourceWithExpected"]
 N0["L223 try"]
 M -->|포함| N0
 N1["L236 if"]
 N0 -->|포함| N1
 N2["L246 try"]
 N0 -->|포함| N2
 N3["L263 catch"]
 N2 -->|포함| N3
 N4["L265 try"]
 N3 -->|포함| N4
 N5["L267 if"]
 N4 -->|포함| N5
 N6["L272 catch"]
 N4 -->|포함| N6
 N7["L285 finally"]
 N0 -->|포함| N7
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FindCommittedSourceApplication` · L292–311

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:292–311](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L292-L311)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION?> Drilling.File.ReviewOffset.CReviewOffsetFile.FindCommittedSourceApplication(string, string, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION?> |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

원본 XML 주석:

````xml
/// <summary>Active duplicate-source history plus immutable evidence retained by a legacy rollback.</summary>
````

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipeId | string | None | False /  |
| sourceResultFile | string | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 295 | _fileLock.WaitAsync(cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 295 | _fileLock.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 298 | AcquireProcessLease(cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<System.IO.FileStream> System.Threading.Tasks.Task<System.IO.FileStream>.ConfigureAwait(bool) |
| 298 | AcquireProcessLease | resolved | System.Threading.Tasks.Task<System.IO.FileStream> Drilling.File.ReviewOffset.CReviewOffsetFile.AcquireProcessLease(System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:602 |
| 299 | RequireRecipeId | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.RequireRecipeId(string, string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:907 |
| 300 | NormalizeSourceIdentity | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.NormalizeSourceIdentity(string, bool) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:872 |
| 301 | FindSourceApplicationAcrossHistory | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION? Drilling.File.ReviewOffset.CReviewOffsetFile.FindSourceApplicationAcrossHistory(string, string, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:641 |
| 303 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 303 | GetRecipeOffsetDirectory | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.GetRecipeOffsetDirectory(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:996 |
| 304 | Directory.Exists | resolved | bool System.IO.Directory.Exists(string?) |
| 305 | Directory.EnumerateFiles(archive, "*.csv", SearchOption.TopDirectoryOnly) .SelectMany(path => LoadApplyHistory(path, cancellationToken)) .Where(row => row.SourceResultFile.Equals(source, StringComparison.OrdinalIgnoreCase)) .OrderByDescending(row => row.AppliedAt).FirstOrDefault | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION? System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>.FirstOrDefault<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>() |
| 305 | Directory.EnumerateFiles(archive, "*.csv", SearchOption.TopDirectoryOnly) .SelectMany(path => LoadApplyHistory(path, cancellationToken)) .Where(row => row.SourceResultFile.Equals(source, StringComparison.OrdinalIgnoreCase)) .OrderByDescending | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>.OrderByDescending<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION, System.DateTimeOffset>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION, System.DateTimeOffset>) |
| 305 | Directory.EnumerateFiles(archive, "*.csv", SearchOption.TopDirectoryOnly) .SelectMany(path => LoadApplyHistory(path, cancellationToken)) .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>.Where<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION, bool>) |
| 305 | Directory.EnumerateFiles(archive, "*.csv", SearchOption.TopDirectoryOnly) .SelectMany | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION> System.Collections.Generic.IEnumerable<string>.SelectMany<string, Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>(System.Func<string, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>>) |
| 305 | Directory.EnumerateFiles | resolved | System.Collections.Generic.IEnumerable<string> System.IO.Directory.EnumerateFiles(string, string, System.IO.SearchOption) |
| 306 | LoadApplyHistory | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION> Drilling.File.ReviewOffset.CReviewOffsetFile.LoadApplyHistory(string, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:705 |
| 307 | row.SourceResultFile.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 310 | _fileLock.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 295 | await | 비동기 완료를 기다립니다: await _fileLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _fileLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _fileLock.WaitAsync(cancellationToken) |
| 296 | try | 예외 처리 범위입니다: try |
| 298 | await | 비동기 완료를 기다립니다: await AcquireProcessLease(cancellationToken).ConfigureAwait(false) |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AcquireProcessLease(cancellationToken).ConfigureAwait(false) |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AcquireProcessLease(cancellationToken) |
| 298 | using-declaration | 정리할 자원을 선언합니다: using var processLease = await AcquireProcessLease(cancellationToken).ConfigureAwait(false); |
| 298 | variable-initializer | 변수의 초기값을 지정합니다: processLease = await AcquireProcessLease(cancellationToken).ConfigureAwait(false) |
| 299 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RequireRecipeId(recipeId, "Review Offset 저장 증거 조회") |
| 299 | local-declaration | 지역 변수를 선언합니다: var id = RequireRecipeId(recipeId, "Review Offset 저장 증거 조회"); |
| 299 | variable-initializer | 변수의 초기값을 지정합니다: id = RequireRecipeId(recipeId, "Review Offset 저장 증거 조회") |
| 300 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeSourceIdentity(sourceResultFile, requireExistingFile: false) |
| 300 | local-declaration | 지역 변수를 선언합니다: var source = NormalizeSourceIdentity(sourceResultFile, requireExistingFile: false); |
| 300 | variable-initializer | 변수의 초기값을 지정합니다: source = NormalizeSourceIdentity(sourceResultFile, requireExistingFile: false) |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FindSourceApplicationAcrossHistory(id, source, cancellationToken) |
| 301 | local-declaration | 지역 변수를 선언합니다: var current = FindSourceApplicationAcrossHistory(id, source, cancellationToken); |
| 301 | variable-initializer | 변수의 초기값을 지정합니다: current = FindSourceApplicationAcrossHistory(id, source, cancellationToken) |
| 302 | if | 조건에 따라 분기합니다: if (current is not null) |
| 302 | return | 호출자에게 값 또는 제어를 반환합니다: return current; |
| 303 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(GetRecipeOffsetDirectory(id), "_committed") |
| 303 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetRecipeOffsetDirectory(id) |
| 303 | local-declaration | 지역 변수를 선언합니다: var archive = Path.Combine(GetRecipeOffsetDirectory(id), "_committed"); |
| 303 | variable-initializer | 변수의 초기값을 지정합니다: archive = Path.Combine(GetRecipeOffsetDirectory(id), "_committed") |
| 304 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Exists(archive) |
| 304 | if | 조건에 따라 분기합니다: if (!Directory.Exists(archive)) |
| 304 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateFiles(archive, "*.csv", SearchOption.TopDirectoryOnly) |
| 305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateFiles(archive, "*.csv", SearchOption.TopDirectoryOnly) .SelectMany(path => LoadApplyHistory(path, cancellationToken)) |
| 305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateFiles(archive, "*.csv", SearchOption.TopDirectoryOnly) .SelectMany(path => LoadApplyHistory(path, cancellationToken)) .Where(row => row.SourceResultFile.Equals(source, StringComparison.OrdinalIgnoreCas… |
| 305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateFiles(archive, "*.csv", SearchOption.TopDirectoryOnly) .SelectMany(path => LoadApplyHistory(path, cancellationToken)) .Where(row => row.SourceResultFile.Equals(source, StringComparison.OrdinalIgnoreCas… |
| 305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateFiles(archive, "*.csv", SearchOption.TopDirectoryOnly) .SelectMany(path => LoadApplyHistory(path, cancellationToken)) .Where(row => row.SourceResultFile.Equals(source, StringComparison.OrdinalIgnoreCas… |
| 305 | return | 호출자에게 값 또는 제어를 반환합니다: return Directory.EnumerateFiles(archive, "*.csv", SearchOption.TopDirectoryOnly) .SelectMany(path => LoadApplyHistory(path, cancellationToken)) .Where(row => row.SourceResultFile.Equals(source, StringComparison.OrdinalIgnoreCase)) |
| 306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadApplyHistory(path, cancellationToken) |
| 307 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.SourceResultFile.Equals(source, StringComparison.OrdinalIgnoreCase) |
| 310 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _fileLock.Release() |
| 310 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FindCommittedSourceApplication"]
 N0["L296 try"]
 M -->|포함| N0
 N1["L302 if"]
 N0 -->|포함| N1
 N2["L304 if"]
 N0 -->|포함| N2
 N3["L310 finally"]
 N0 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveNewIfUnchanged` · L314–360

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:314–360](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L314-L360)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> Drilling.File.ReviewOffset.CReviewOffsetFile.SaveNewIfUnchanged(string, string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, System.Threading.CancellationToken, string?) |
| 접근/수식자 | Public / public, override, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA> |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

원본 XML 주석:

````xml
/// <summary>Compare-and-save for the new tab. All existing save/rollback entry points retain their behavior.</summary>
````

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipeId | string | None | False /  |
| expectedLatestFilePath | string | None | False /  |
| rows | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> | None | False /  |
| sourceResultFile | string | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |
| expectedLatestContentSha256 | string? | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 319 | _fileLock.WaitAsync(cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 319 | _fileLock.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 322 | AcquireProcessLease(cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<System.IO.FileStream> System.Threading.Tasks.Task<System.IO.FileStream>.ConfigureAwait(bool) |
| 322 | AcquireProcessLease | resolved | System.Threading.Tasks.Task<System.IO.FileStream> Drilling.File.ReviewOffset.CReviewOffsetFile.AcquireProcessLease(System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:602 |
| 323 | RequireRecipeId | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.RequireRecipeId(string, string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:907 |
| 324 | LoadLatestCore | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Drilling.File.ReviewOffset.CReviewOffsetFile.LoadLatestCore(string, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:127 |
| 327 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 327 | OpenStableRead | resolved | System.IO.FileStream Drilling.File.ReviewOffset.CReviewOffsetFile.OpenStableRead(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:636 |
| 328 | Digest | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.Digest(System.IO.Stream) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:637 |
| 330 | activeSha.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 331 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 333 | Full(latest.FilePath).Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 333 | Full | resolved | string Full(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:332 |
| 333 | Full | resolved | string Full(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:332 |
| 334 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 335 | NormalizeSourceIdentity | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.NormalizeSourceIdentity(string, bool) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:872 |
| 336 | FindSourceApplicationAcrossHistory | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION? Drilling.File.ReviewOffset.CReviewOffsetFile.FindSourceApplicationAcrossHistory(string, string, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:641 |
| 337 | new CReviewOffsetDuplicateSourceException | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 338 | _now | resolved · 동적 구현 선택 가능 | System.DateTimeOffset System.Func<System.DateTimeOffset>.Invoke() |
| 339 | SaveNewCore | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Drilling.File.ReviewOffset.CReviewOffsetFile.SaveNewCore(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, System.Threading.CancellationToken, System.DateTimeOffset?) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:391 |
| 342 | GetApplyHistoryPath | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.GetApplyHistoryPath(string, System.DateTimeOffset) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:860 |
| 343 | LoadApplyHistory | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION> Drilling.File.ReviewOffset.CReviewOffsetFile.LoadApplyHistory(string, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:705 |
| 344 | new ST_REVIEW_OFFSET_SOURCE_APPLICATION | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 344 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 345 | AppendApplyHistory | resolved | void Drilling.File.ReviewOffset.CReviewOffsetFile.AppendApplyHistory(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>, Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:784 |
| 346 | UpdateRecipeApplyHistoryCache | resolved | void Drilling.File.ReviewOffset.CReviewOffsetFile.UpdateRecipeApplyHistoryCache(string, Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:683 |
| 353 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 353 | System.IO.File.Delete | resolved | void System.IO.File.Delete(string) |
| 355 | new AggregateException | resolved | System.AggregateException.AggregateException(string?, params System.Exception[]) |
| 356 | new IOException | resolved | System.IO.IOException.IOException(string?, System.Exception?) |
| 359 | _fileLock.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 319 | await | 비동기 완료를 기다립니다: await _fileLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 319 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _fileLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 319 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _fileLock.WaitAsync(cancellationToken) |
| 320 | try | 예외 처리 범위입니다: try |
| 322 | await | 비동기 완료를 기다립니다: await AcquireProcessLease(cancellationToken).ConfigureAwait(false) |
| 322 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AcquireProcessLease(cancellationToken).ConfigureAwait(false) |
| 322 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AcquireProcessLease(cancellationToken) |
| 322 | using-declaration | 정리할 자원을 선언합니다: using var processLease = await AcquireProcessLease(cancellationToken).ConfigureAwait(false); |
| 322 | variable-initializer | 변수의 초기값을 지정합니다: processLease = await AcquireProcessLease(cancellationToken).ConfigureAwait(false) |
| 323 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RequireRecipeId(recipeId, "Manual Inspection 저장") |
| 323 | local-declaration | 지역 변수를 선언합니다: var id = RequireRecipeId(recipeId, "Manual Inspection 저장"); |
| 323 | variable-initializer | 변수의 초기값을 지정합니다: id = RequireRecipeId(recipeId, "Manual Inspection 저장") |
| 324 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadLatestCore(id, cancellationToken) |
| 324 | local-declaration | 지역 변수를 선언합니다: var latest = LoadLatestCore(id, cancellationToken); |
| 324 | variable-initializer | 변수의 초기값을 지정합니다: latest = LoadLatestCore(id, cancellationToken) |
| 327 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(latest.FilePath) |
| 327 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenStableRead(latest.FilePath) |
| 327 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(latest.FilePath) ? null : OpenStableRead(latest.FilePath) |
| 327 | using-declaration | 정리할 자원을 선언합니다: using var activeLease = string.IsNullOrWhiteSpace(latest.FilePath) ? null : OpenStableRead(latest.FilePath); |
| 327 | variable-initializer | 변수의 초기값을 지정합니다: activeLease = string.IsNullOrWhiteSpace(latest.FilePath) ? null : OpenStableRead(latest.FilePath) |
| 328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Digest(activeLease) |
| 328 | conditional-expression | 조건에 따라 결과식을 선택합니다: activeLease is null ? "" : Digest(activeLease) |
| 328 | local-declaration | 지역 변수를 선언합니다: var activeSha = activeLease is null ? "" : Digest(activeLease); |
| 328 | variable-initializer | 변수의 초기값을 지정합니다: activeSha = activeLease is null ? "" : Digest(activeLease) |
| 329 | if | 조건에 따라 분기합니다: if (activeSha != latest.ContentSha256 &#124;&#124; expectedLatestContentSha256 is not null && !activeSha.Equals(expectedLatestContentSha256, StringComparison.OrdinalIgnoreCase)) |
| 330 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: activeSha.Equals(expectedLatestContentSha256, StringComparison.OrdinalIgnoreCase) |
| 331 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("활성 Review Offset 파일 내용이 변경되었습니다. 최신 기준을 다시 불러오세요.") |
| 331 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("활성 Review Offset 파일 내용이 변경되었습니다. 최신 기준을 다시 불러오세요."); |
| 333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Full(latest.FilePath).Equals(Full(expectedLatestFilePath), StringComparison.OrdinalIgnoreCase) |
| 333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Full(latest.FilePath) |
| 333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Full(expectedLatestFilePath) |
| 333 | if | 조건에 따라 분기합니다: if (!Full(latest.FilePath).Equals(Full(expectedLatestFilePath), StringComparison.OrdinalIgnoreCase)) |
| 334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("활성 Review Offset이 변경되었습니다. 최신 기준으로 다시 계산하세요.") |
| 334 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("활성 Review Offset이 변경되었습니다. 최신 기준으로 다시 계산하세요."); |
| 335 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeSourceIdentity(sourceResultFile, requireExistingFile: true) |
| 335 | local-declaration | 지역 변수를 선언합니다: var source = NormalizeSourceIdentity(sourceResultFile, requireExistingFile: true); |
| 335 | variable-initializer | 변수의 초기값을 지정합니다: source = NormalizeSourceIdentity(sourceResultFile, requireExistingFile: true) |
| 336 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FindSourceApplicationAcrossHistory(id, source, cancellationToken) |
| 336 | local-declaration | 지역 변수를 선언합니다: var existing = FindSourceApplicationAcrossHistory(id, source, cancellationToken); |
| 336 | variable-initializer | 변수의 초기값을 지정합니다: existing = FindSourceApplicationAcrossHistory(id, source, cancellationToken) |
| 337 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CReviewOffsetDuplicateSourceException(existing) |
| 337 | if | 조건에 따라 분기합니다: if (existing is not null) |
| 337 | throw | 예외를 발생/전달합니다: throw new CReviewOffsetDuplicateSourceException(existing); |
| 338 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _now() |
| 338 | local-declaration | 지역 변수를 선언합니다: var at = _now(); |
| 338 | variable-initializer | 변수의 초기값을 지정합니다: at = _now() |
| 339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SaveNewCore(id, rows, cancellationToken, at) |
| 339 | local-declaration | 지역 변수를 선언합니다: var saved = SaveNewCore(id, rows, cancellationToken, at); |
| 339 | variable-initializer | 변수의 초기값을 지정합니다: saved = SaveNewCore(id, rows, cancellationToken, at) |
| 340 | try | 예외 처리 범위입니다: try |
| 342 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetApplyHistoryPath(id, saved.SavedAt) |
| 342 | local-declaration | 지역 변수를 선언합니다: var historyPath = GetApplyHistoryPath(id, saved.SavedAt); |
| 342 | variable-initializer | 변수의 초기값을 지정합니다: historyPath = GetApplyHistoryPath(id, saved.SavedAt) |
| 343 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadApplyHistory(historyPath, cancellationToken) |
| 343 | local-declaration | 지역 변수를 선언합니다: var history = LoadApplyHistory(historyPath, cancellationToken); |
| 343 | variable-initializer | 변수의 초기값을 지정합니다: history = LoadApplyHistory(historyPath, cancellationToken) |
| 344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_REVIEW_OFFSET_SOURCE_APPLICATION(source, saved.FileName, saved.SavedAt, Path.GetFullPath(historyPath)) |
| 344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(historyPath) |
| 344 | local-declaration | 지역 변수를 선언합니다: var application = new ST_REVIEW_OFFSET_SOURCE_APPLICATION(source, saved.FileName, saved.SavedAt, Path.GetFullPath(historyPath)); |
| 344 | variable-initializer | 변수의 초기값을 지정합니다: application = new ST_REVIEW_OFFSET_SOURCE_APPLICATION(source, saved.FileName, saved.SavedAt, Path.GetFullPath(historyPath)) |
| 345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AppendApplyHistory(historyPath, history, application, cancellationToken) |
| 346 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateRecipeApplyHistoryCache(id, application) |
| 349 | return | 호출자에게 값 또는 제어를 반환합니다: return saved; |
| 351 | catch | 지정 예외를 처리합니다: catch (Exception historyError) |
| 353 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(saved.FilePath) |
| 353 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Delete(saved.FilePath) |
| 353 | if | 조건에 따라 분기합니다: if (System.IO.File.Exists(saved.FilePath)) |
| 353 | try | 예외 처리 범위입니다: try |
| 354 | catch | 지정 예외를 처리합니다: catch (Exception cleanupError) |
| 355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new AggregateException("Manual Inspection 이력 실패 후 신규 Offset 정리에도 실패했습니다.", historyError, cleanupError) |
| 355 | throw | 예외를 발생/전달합니다: throw new AggregateException("Manual Inspection 이력 실패 후 신규 Offset 정리에도 실패했습니다.", historyError, cleanupError); |
| 356 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("적용 이력 저장 실패로 신규 Offset을 취소했습니다.", historyError) |
| 356 | throw | 예외를 발생/전달합니다: throw new IOException("적용 이력 저장 실패로 신규 Offset을 취소했습니다.", historyError); |
| 359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _fileLock.Release() |
| 359 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SaveNewIfUnchanged"]
 N0["L320 try"]
 M -->|포함| N0
 N1["L329 if"]
 N0 -->|포함| N1
 N2["L333 if"]
 N0 -->|포함| N2
 N3["L337 if"]
 N0 -->|포함| N3
 N4["L340 try"]
 N0 -->|포함| N4
 N5["L351 catch"]
 N4 -->|포함| N5
 N6["L353 if"]
 N7 -->|포함| N6
 N7["L353 try"]
 N5 -->|포함| N7
 N8["L354 catch"]
 N7 -->|포함| N8
 N9["L359 finally"]
 N0 -->|포함| N9
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Full` · L332–332

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:332–332](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L332-L332)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Full(string) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:333–333](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L333-L333) | Full | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:333–333](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L333-L333) | Full | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 332 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 332 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(path) |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(path) |
| 332 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(path) ? "" : Path.GetFullPath(path) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `VerifyExpectedBasis` · L364–389

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:364–389](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L364-L389)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.IO.FileStream? Drilling.File.ReviewOffset.CReviewOffsetFile.VerifyExpectedBasis(string, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.IO.FileStream? |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipeId | string | None | False /  |
| expected | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:172–172](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L172-L172) | VerifyExpectedBasis | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:229–229](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L229-L229) | VerifyExpectedBasis | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 366 | RequireRecipeId | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.RequireRecipeId(string, string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:907 |
| 367 | expected.RecipeId.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 368 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 369 | LoadLatestCore | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Drilling.File.ReviewOffset.CReviewOffsetFile.LoadLatestCore(string, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:127 |
| 371 | Full(latest.FilePath).Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 371 | Full | resolved | string Full(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:370 |
| 371 | Full | resolved | string Full(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:370 |
| 372 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 373 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 376 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 379 | OpenStableRead | resolved | System.IO.FileStream Drilling.File.ReviewOffset.CReviewOffsetFile.OpenStableRead(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:636 |
| 382 | Digest | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.Digest(System.IO.Stream) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:637 |
| 383 | digest.Equals | candidate | OverloadResolutionFailure |
| 384 | digest.Equals | candidate | OverloadResolutionFailure |
| 385 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 388 | lease.Dispose | resolved | void System.IO.Stream.Dispose() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 366 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RequireRecipeId(recipeId,"Review Offset 저장 기준") |
| 366 | local-declaration | 지역 변수를 선언합니다: var id=RequireRecipeId(recipeId,"Review Offset 저장 기준"); |
| 366 | variable-initializer | 변수의 초기값을 지정합니다: id=RequireRecipeId(recipeId,"Review Offset 저장 기준") |
| 367 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: expected.RecipeId.Equals(id,StringComparison.OrdinalIgnoreCase) |
| 367 | if | 조건에 따라 분기합니다: if (!expected.RecipeId.Equals(id,StringComparison.OrdinalIgnoreCase)) |
| 368 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Review Offset 계산 기준의 Recipe가 다릅니다.") |
| 368 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Review Offset 계산 기준의 Recipe가 다릅니다."); |
| 369 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadLatestCore(id,token) |
| 369 | local-declaration | 지역 변수를 선언합니다: var latest=LoadLatestCore(id,token); |
| 369 | variable-initializer | 변수의 초기값을 지정합니다: latest=LoadLatestCore(id,token) |
| 371 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Full(latest.FilePath).Equals(Full(expected.FilePath),StringComparison.OrdinalIgnoreCase) |
| 371 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Full(latest.FilePath) |
| 371 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Full(expected.FilePath) |
| 371 | if | 조건에 따라 분기합니다: if (!Full(latest.FilePath).Equals(Full(expected.FilePath),StringComparison.OrdinalIgnoreCase)) |
| 372 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("활성 Review Offset이 변경되었습니다. 최신 기준으로 다시 계산하세요.") |
| 372 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("활성 Review Offset이 변경되었습니다. 최신 기준으로 다시 계산하세요."); |
| 373 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(latest.FilePath) |
| 373 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(latest.FilePath)) |
| 375 | if | 조건에 따라 분기합니다: if (expected.ContentSha256.Length!=0 &#124;&#124; expected.Rows.Count!=0) |
| 376 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("비어 있는 Review Offset 계산 기준이 실제 파일과 다릅니다.") |
| 376 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("비어 있는 Review Offset 계산 기준이 실제 파일과 다릅니다."); |
| 377 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 379 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenStableRead(latest.FilePath) |
| 379 | local-declaration | 지역 변수를 선언합니다: var lease=OpenStableRead(latest.FilePath); |
| 379 | variable-initializer | 변수의 초기값을 지정합니다: lease=OpenStableRead(latest.FilePath) |
| 380 | try | 예외 처리 범위입니다: try |
| 382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Digest(lease) |
| 382 | local-declaration | 지역 변수를 선언합니다: var digest=Digest(lease); |
| 382 | variable-initializer | 변수의 초기값을 지정합니다: digest=Digest(lease) |
| 383 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: digest.Equals(latest.ContentSha256,StringComparison.OrdinalIgnoreCase) |
| 383 | if | 조건에 따라 분기합니다: if (!digest.Equals(latest.ContentSha256,StringComparison.OrdinalIgnoreCase) &#124;&#124; !digest.Equals(expected.ContentSha256,StringComparison.OrdinalIgnoreCase)) |
| 384 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: digest.Equals(expected.ContentSha256,StringComparison.OrdinalIgnoreCase) |
| 385 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("활성 Review Offset 파일 내용이 변경되었습니다. 최신 기준으로 다시 계산하세요.") |
| 385 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("활성 Review Offset 파일 내용이 변경되었습니다. 최신 기준으로 다시 계산하세요."); |
| 386 | return | 호출자에게 값 또는 제어를 반환합니다: return lease; |
| 388 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lease.Dispose() |
| 388 | catch | 지정 예외를 처리합니다: catch  |
| 388 | throw | 예외를 발생/전달합니다: throw; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["VerifyExpectedBasis"]
 N0["L367 if"]
 M -->|포함| N0
 N1["L371 if"]
 M -->|포함| N1
 N2["L373 if"]
 M -->|포함| N2
 N3["L375 if"]
 N2 -->|포함| N3
 N4["L380 try"]
 M -->|포함| N4
 N5["L383 if"]
 N4 -->|포함| N5
 N6["L388 catch"]
 N4 -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Full` · L370–370

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:370–370](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L370-L370)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Full(string) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:371–371](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L371-L371) | Full | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:371–371](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L371-L371) | Full | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 370 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 370 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 370 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(path) |
| 370 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(path) |
| 370 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(path)?"":Path.GetFullPath(path) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveNewCore` · L391–451

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:391–451](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L391-L451)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Drilling.File.ReviewOffset.CReviewOffsetFile.SaveNewCore(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, System.Threading.CancellationToken, System.DateTimeOffset?) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipeId | string | None | False /  |
| rows | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |
| fixedSavedAt | System.DateTimeOffset? | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:173–173](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L173-L173) | SaveNewCore | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:241–245](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L241-L245) | SaveNewCore | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:339–339](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L339-L339) | SaveNewCore | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 397 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 399 | NormalizeRecipeId | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.NormalizeRecipeId(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1085 |
| 400 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 402 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 406 | CReviewOffsetData.ValidateRows(rows, $"{normalizedRecipeId} (저장할 Review Offset)", token: cancellationToken) .Select(row => row with { ReviewOffsetX = WrittenValue(row.ReviewOffsetX), ReviewOffsetY = WrittenValue(row.ReviewOffsetY) }).ToArray | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.ToArray<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>() |
| 406 | CReviewOffsetData.ValidateRows(rows, $"{normalizedRecipeId} (저장할 Review Offset)", token: cancellationToken) .Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.Select<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>) |
| 406 | CReviewOffsetData.ValidateRows | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW[] Drilling.Common.Recipe.CReviewOffsetData.ValidateRows(System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, System.Collections.Generic.IReadOnlyList<int>?, System.Threading.CancellationToken) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1213 |
| 408 | WrittenValue | resolved | double Drilling.File.ReviewOffset.CReviewOffsetFile.WrittenValue(double) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:639 |
| 408 | WrittenValue | resolved | double Drilling.File.ReviewOffset.CReviewOffsetFile.WrittenValue(double) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:639 |
| 409 | rows.Any | candidate | OverloadResolutionFailure |
| 410 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 411 | (fixedSavedAt ?? _now()).ToLocalTime | resolved | System.DateTimeOffset System.DateTimeOffset.ToLocalTime() |
| 411 | _now | resolved · 동적 구현 선택 가능 | System.DateTimeOffset System.Func<System.DateTimeOffset>.Invoke() |
| 412 | GetRecipeOffsetDirectory | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.GetRecipeOffsetDirectory(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:996 |
| 413 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 414 | EnumerateActiveFiles(directory).Select(Path.GetFileName).FirstOrDefault | resolved | string? System.Collections.Generic.IEnumerable<string?>.FirstOrDefault<string?>() |
| 414 | EnumerateActiveFiles(directory).Select | resolved | System.Collections.Generic.IEnumerable<string?> System.Collections.Generic.IEnumerable<string>.Select<string, string?>(System.Func<string, string?>) |
| 414 | EnumerateActiveFiles | resolved | System.Collections.Generic.IEnumerable<string> Drilling.File.ReviewOffset.CReviewOffsetFile.EnumerateActiveFiles(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:595 |
| 415 | TryParseSavedAt | resolved | System.DateTimeOffset? Drilling.File.ReviewOffset.CReviewOffsetFile.TryParseSavedAt(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1066 |
| 416 | StringComparer.OrdinalIgnoreCase.Compare | resolved | int System.StringComparer.Compare(string?, string?) |
| 417 | latestAt.Value.AddMilliseconds | resolved | System.DateTimeOffset System.DateTimeOffset.AddMilliseconds(double) |
| 418 | StringComparer.OrdinalIgnoreCase.Compare | resolved | int System.StringComparer.Compare(string?, string?) |
| 419 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 420 | normalizedRows.Select(row => row with { MeasurementInitializedAt = row.IsMeasurementOffsetInitialized ? row.MeasurementInitializedAt ?? savedAt : null }).ToArray | unresolved | None |
| 420 | normalizedRows.Select | candidate | OverloadResolutionFailure |
| 424 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 424 | Guid.NewGuid | resolved | System.Guid System.Guid.NewGuid() |
| 429 | CCsvParser.Write | resolved | void Drilling.File.Parser.CCsvParser.Write(string, System.Collections.Generic.IReadOnlyList<string>, System.Collections.Generic.IEnumerable<System.Collections.Generic.IReadOnlyDictionary<string, string>>) · Drilling.File/Parser/CCsvParser.cs:58 |
| 429 | normalizedRows.OrderBy(row => row.CellId) .ThenBy(row => row.ShotId, StringComparer.OrdinalIgnoreCase).Select | resolved | System.Collections.Generic.IEnumerable<System.Collections.Generic.IReadOnlyDictionary<string, string>> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.Select<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, System.Collections.Generic.IReadOnlyDictionary<string, string>>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, System.Collections.Generic.IReadOnlyDictionary<string, string>>) |
| 429 | normalizedRows.OrderBy(row => row.CellId) .ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.ThenBy<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string>, System.Collections.Generic.IComparer<string>?) |
| 429 | normalizedRows.OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.OrderBy<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, int>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, int>) |
| 431 | OpenStableRead | resolved | System.IO.FileStream Drilling.File.ReviewOffset.CReviewOffsetFile.OpenStableRead(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:636 |
| 431 | Digest | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.Digest(System.IO.Stream) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:637 |
| 434 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 435 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 436 | System.IO.File.Move | resolved | void System.IO.File.Move(string, string, bool) |
| 437 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 437 | savedAt.AddMilliseconds | resolved | System.DateTimeOffset System.DateTimeOffset.AddMilliseconds(double) |
| 442 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 442 | System.IO.File.Delete | resolved | void System.IO.File.Delete(string) |
| 445 | new ST_REVIEW_OFFSET_FILE_DATA | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 447 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 448 | Path.GetFileName | resolved | string? System.IO.Path.GetFileName(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 397 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 399 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeRecipeId(recipeId) |
| 399 | local-declaration | 지역 변수를 선언합니다: var normalizedRecipeId = NormalizeRecipeId(recipeId); |
| 399 | variable-initializer | 변수의 초기값을 지정합니다: normalizedRecipeId = NormalizeRecipeId(recipeId) |
| 400 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(normalizedRecipeId) |
| 400 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(normalizedRecipeId)) |
| 402 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("Review Offset save failed. Recipe ID is empty.") |
| 402 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("Review Offset save failed. Recipe ID is empty."); |
| 406 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.ValidateRows(rows, $"{normalizedRecipeId} (저장할 Review Offset)", token: cancellationToken) |
| 406 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.ValidateRows(rows, $"{normalizedRecipeId} (저장할 Review Offset)", token: cancellationToken) .Select(row => row with { ReviewOffsetX = WrittenValue(row.ReviewOffsetX), ReviewOffsetY = WrittenValue(row.Revi… |
| 406 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.ValidateRows(rows, $"{normalizedRecipeId} (저장할 Review Offset)", token: cancellationToken) .Select(row => row with { ReviewOffsetX = WrittenValue(row.ReviewOffsetX), ReviewOffsetY = WrittenValue(row.Revi… |
| 406 | local-declaration | 지역 변수를 선언합니다: var normalizedRows = CReviewOffsetData.ValidateRows(rows, $"{normalizedRecipeId} (저장할 Review Offset)", token: cancellationToken) .Select(row => row with { ReviewOffsetX = WrittenValue(row.ReviewOffsetX), ReviewOffsetY = WrittenVal |
| 406 | variable-initializer | 변수의 초기값을 지정합니다: normalizedRows = CReviewOffsetData.ValidateRows(rows, $"{normalizedRecipeId} (저장할 Review Offset)", token: cancellationToken) .Select(row => row with { ReviewOffsetX = WrittenValue(row.ReviewOffsetX), ReviewOffsetY = WrittenValue(r |
| 408 | assignment | 값을 대상에 대입합니다: ReviewOffsetX = WrittenValue(row.ReviewOffsetX) |
| 408 | assignment | 값을 대상에 대입합니다: ReviewOffsetY = WrittenValue(row.ReviewOffsetY) |
| 408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WrittenValue(row.ReviewOffsetX) |
| 408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WrittenValue(row.ReviewOffsetY) |
| 409 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Any(row => row.IsMeasurementOffsetInitialized && (row.ReviewOffsetX != 0 &#124;&#124; row.ReviewOffsetY != 0)) |
| 409 | if | 조건에 따라 분기합니다: if (rows.Any(row => row.IsMeasurementOffsetInitialized && (row.ReviewOffsetX != 0 &#124;&#124; row.ReviewOffsetY != 0))) |
| 410 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("초기화된 측정 Offset은 X/Y 모두 0이어야 합니다.") |
| 410 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("초기화된 측정 Offset은 X/Y 모두 0이어야 합니다."); |
| 411 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (fixedSavedAt ?? _now()).ToLocalTime() |
| 411 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _now() |
| 411 | local-declaration | 지역 변수를 선언합니다: var savedAt = (fixedSavedAt ?? _now()).ToLocalTime(); |
| 411 | variable-initializer | 변수의 초기값을 지정합니다: savedAt = (fixedSavedAt ?? _now()).ToLocalTime() |
| 412 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetRecipeOffsetDirectory(normalizedRecipeId) |
| 412 | local-declaration | 지역 변수를 선언합니다: var directory = GetRecipeOffsetDirectory(normalizedRecipeId); |
| 412 | variable-initializer | 변수의 초기값을 지정합니다: directory = GetRecipeOffsetDirectory(normalizedRecipeId) |
| 413 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(directory) |
| 414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnumerateActiveFiles(directory).Select(Path.GetFileName).FirstOrDefault() |
| 414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnumerateActiveFiles(directory).Select(Path.GetFileName) |
| 414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnumerateActiveFiles(directory) |
| 414 | local-declaration | 지역 변수를 선언합니다: var latestName = EnumerateActiveFiles(directory).Select(Path.GetFileName).FirstOrDefault(); |
| 414 | variable-initializer | 변수의 초기값을 지정합니다: latestName = EnumerateActiveFiles(directory).Select(Path.GetFileName).FirstOrDefault() |
| 415 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryParseSavedAt(latestName) |
| 415 | conditional-expression | 조건에 따라 결과식을 선택합니다: latestName is null ? null : TryParseSavedAt(latestName) |
| 415 | local-declaration | 지역 변수를 선언합니다: var latestAt = latestName is null ? null : TryParseSavedAt(latestName); |
| 415 | variable-initializer | 변수의 초기값을 지정합니다: latestAt = latestName is null ? null : TryParseSavedAt(latestName) |
| 416 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StringComparer.OrdinalIgnoreCase.Compare($"{savedAt:yyyyMMdd_HHmmss_fff}_reviewoffset.csv", latestName) |
| 416 | if | 조건에 따라 분기합니다: if (latestAt.HasValue && StringComparer.OrdinalIgnoreCase.Compare($"{savedAt:yyyyMMdd_HHmmss_fff}_reviewoffset.csv", latestName) <= 0) |
| 417 | assignment | 값을 대상에 대입합니다: savedAt = latestAt.Value.AddMilliseconds(1) |
| 417 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: latestAt.Value.AddMilliseconds(1) |
| 418 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StringComparer.OrdinalIgnoreCase.Compare($"{savedAt:yyyyMMdd_HHmmss_fff}_reviewoffset.csv", latestName) |
| 418 | if | 조건에 따라 분기합니다: if (latestName is not null && StringComparer.OrdinalIgnoreCase.Compare($"{savedAt:yyyyMMdd_HHmmss_fff}_reviewoffset.csv", latestName) <= 0) |
| 419 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("현재 활성 Offset 파일명으로 신규 버전 순서를 확인할 수 없습니다. 파일명을 확인하세요.") |
| 419 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("현재 활성 Offset 파일명으로 신규 버전 순서를 확인할 수 없습니다. 파일명을 확인하세요."); |
| 420 | assignment | 값을 대상에 대입합니다: normalizedRows = normalizedRows.Select(row => row with { MeasurementInitializedAt = row.IsMeasurementOffsetInitialized ? row.MeasurementInitializedAt ?? savedAt : null }).ToArray() |
| 420 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: normalizedRows.Select(row => row with { MeasurementInitializedAt = row.IsMeasurementOffsetInitialized ? row.MeasurementInitializedAt ?? savedAt : null }).ToArray() |
| 420 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: normalizedRows.Select(row => row with { MeasurementInitializedAt = row.IsMeasurementOffsetInitialized ? row.MeasurementInitializedAt ?? savedAt : null }) |
| 422 | assignment | 값을 대상에 대입합니다: MeasurementInitializedAt = row.IsMeasurementOffsetInitialized ? row.MeasurementInitializedAt ?? savedAt : null |
| 422 | conditional-expression | 조건에 따라 결과식을 선택합니다: row.IsMeasurementOffsetInitialized ? row.MeasurementInitializedAt ?? savedAt : null |
| 424 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory, $".{Guid.NewGuid():N}.tmp") |
| 424 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid() |
| 424 | local-declaration | 지역 변수를 선언합니다: var temporary = Path.Combine(directory, $".{Guid.NewGuid():N}.tmp"); |
| 424 | variable-initializer | 변수의 초기값을 지정합니다: temporary = Path.Combine(directory, $".{Guid.NewGuid():N}.tmp") |
| 425 | local-declaration | 지역 변수를 선언합니다: string contentSha256; |
| 426 | local-declaration | 지역 변수를 선언합니다: string path; |
| 427 | try | 예외 처리 범위입니다: try |
| 429 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: normalizedRows.OrderBy(row => row.CellId) |
| 429 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Write(temporary, Headers, normalizedRows.OrderBy(row => row.CellId) .ThenBy(row => row.ShotId, StringComparer.OrdinalIgnoreCase).Select(ToCsvRow)) |
| 429 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: normalizedRows.OrderBy(row => row.CellId) .ThenBy(row => row.ShotId, StringComparer.OrdinalIgnoreCase).Select(ToCsvRow) |
| 429 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: normalizedRows.OrderBy(row => row.CellId) .ThenBy(row => row.ShotId, StringComparer.OrdinalIgnoreCase) |
| 431 | assignment | 값을 대상에 대입합니다: contentSha256 = Digest(immutable) |
| 431 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenStableRead(temporary) |
| 431 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Digest(immutable) |
| 431 | using | 자원 사용과 정리 범위를 지정합니다: using (var immutable = OpenStableRead(temporary)) |
| 431 | variable-initializer | 변수의 초기값을 지정합니다: immutable = OpenStableRead(temporary) |
| 432 | while | 조건을 먼저 확인하며 반복합니다: while (true) |
| 434 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 435 | assignment | 값을 대상에 대입합니다: path = Path.Combine(directory, $"{savedAt:yyyyMMdd_HHmmss_fff}_reviewoffset.csv") |
| 435 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory, $"{savedAt:yyyyMMdd_HHmmss_fff}_reviewoffset.csv") |
| 436 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 436 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Move(temporary, path, overwrite: false) |
| 436 | try | 예외 처리 범위입니다: try |
| 437 | assignment | 값을 대상에 대입합니다: savedAt = savedAt.AddMilliseconds(1) |
| 437 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(path) |
| 437 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: savedAt.AddMilliseconds(1) |
| 437 | catch | 지정 예외를 처리합니다: catch (IOException) when (System.IO.File.Exists(path)) |
| 440 | finally | 종료 정리 구간입니다: finally |
| 442 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(temporary) |
| 442 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Delete(temporary) |
| 442 | if | 조건에 따라 분기합니다: if (System.IO.File.Exists(temporary)) |
| 445 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_REVIEW_OFFSET_FILE_DATA( normalizedRecipeId, Path.GetFullPath(path), Path.GetFileName(path), savedAt, normalizedRows) { ContentSha256 = contentSha256, HasMeasurementStateMetadata = true } |
| 445 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_REVIEW_OFFSET_FILE_DATA( normalizedRecipeId, Path.GetFullPath(path), Path.GetFileName(path), savedAt, normalizedRows) { ContentSha256 = contentSha256, HasMeasurementStateMetadata = true }; |
| 447 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(path) |
| 448 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(path) |
| 450 | assignment | 값을 대상에 대입합니다: ContentSha256 = contentSha256 |
| 450 | assignment | 값을 대상에 대입합니다: HasMeasurementStateMetadata = true |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SaveNewCore"]
 N0["L400 if"]
 M -->|포함| N0
 N1["L409 if"]
 M -->|포함| N1
 N2["L416 if"]
 M -->|포함| N2
 N3["L418 if"]
 M -->|포함| N3
 N4["L427 try"]
 M -->|포함| N4
 N5["L431 using"]
 N4 -->|포함| N5
 N6["L432 while"]
 N4 -->|포함| N6
 N7["L436 try"]
 N6 -->|포함| N7
 N8["L437 catch"]
 N7 -->|포함| N8
 N9["L440 finally"]
 N4 -->|포함| N9
 N10["L442 if"]
 N9 -->|포함| N10
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RollbackLatest` · L453–593

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:453–593](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L453-L593)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_ROLLBACK_RESULT> Drilling.File.ReviewOffset.CReviewOffsetFile.RollbackLatest(string, string, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_OFFSET_ROLLBACK_RESULT> |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipeId | string | None | False /  |
| expectedLatestFilePath | string | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 458 | _fileLock.WaitAsync(cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 458 | _fileLock.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 461 | AcquireProcessLease(cancellationToken).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<System.IO.FileStream> System.Threading.Tasks.Task<System.IO.FileStream>.ConfigureAwait(bool) |
| 461 | AcquireProcessLease | resolved | System.Threading.Tasks.Task<System.IO.FileStream> Drilling.File.ReviewOffset.CReviewOffsetFile.AcquireProcessLease(System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:602 |
| 463 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 464 | NormalizeRecipeId | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.NormalizeRecipeId(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1085 |
| 465 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 467 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 470 | GetRecipeOffsetDirectory | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.GetRecipeOffsetDirectory(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:996 |
| 471 | Directory.Exists | resolved | bool System.IO.Directory.Exists(string?) |
| 472 | EnumerateActiveFiles(directory).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 472 | EnumerateActiveFiles | resolved | System.Collections.Generic.IEnumerable<string> Drilling.File.ReviewOffset.CReviewOffsetFile.EnumerateActiveFiles(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:595 |
| 476 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 479 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 480 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 482 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 483 | latestPath.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 485 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 488 | Load | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Drilling.File.ReviewOffset.CReviewOffsetFile.Load(string, string, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:944 |
| 490 | Load | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Drilling.File.ReviewOffset.CReviewOffsetFile.Load(string, string, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:944 |
| 491 | ST_REVIEW_OFFSET_FILE_DATA.Empty | candidate | OverloadResolutionFailure |
| 493 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 494 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 495 | CreateArchivePath | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.CreateArchivePath(string, string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:918 |
| 496 | GetApplyHistoryPath | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.GetApplyHistoryPath(string, System.DateTimeOffset) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:860 |
| 497 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 498 | LoadApplyHistory | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION> Drilling.File.ReviewOffset.CReviewOffsetFile.LoadApplyHistory(string, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:705 |
| 499 | originalHistory .Where(row => !row.OffsetFile.Equals(removed.FileName, StringComparison.OrdinalIgnoreCase)) .ToArray | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>.ToArray<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>() |
| 499 | originalHistory .Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>.Where<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION, bool>) |
| 500 | row.OffsetFile.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 507 | Path.Combine | resolved | string System.IO.Path.Combine(string, string, string) |
| 507 | Guid.NewGuid | resolved | System.Guid System.Guid.NewGuid() |
| 508 | WriteApplyHistory | resolved | void Drilling.File.ReviewOffset.CReviewOffsetFile.WriteApplyHistory(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:797 |
| 508 | originalHistory.Where(row => row.OffsetFile.Equals(removed.FileName, StringComparison.OrdinalIgnoreCase)).ToArray | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>.ToArray<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>() |
| 508 | originalHistory.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>.Where<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION, bool>) |
| 508 | row.OffsetFile.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 513 | System.IO.File.Move | resolved | void System.IO.File.Move(string, string, bool) |
| 517 | WriteApplyHistory | resolved | void Drilling.File.ReviewOffset.CReviewOffsetFile.WriteApplyHistory(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:797 |
| 520 | _recipeApplyHistoryCache.Remove | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.File.ReviewOffset.CReviewOffsetFile.ST_RECIPE_APPLY_HISTORY_CACHE>.Remove(string) |
| 522 | EnumerateActiveFiles(directory).FirstOrDefault | resolved | string? System.Collections.Generic.IEnumerable<string>.FirstOrDefault<string>() |
| 522 | EnumerateActiveFiles | resolved | System.Collections.Generic.IEnumerable<string> Drilling.File.ReviewOffset.CReviewOffsetFile.EnumerateActiveFiles(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:595 |
| 524 | string.Equals | resolved | bool string.Equals(string?, string?, System.StringComparison) |
| 525 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 525 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 529 | new IOException | resolved | System.IO.IOException.IOException(string?) |
| 534 | new List<Exception> | resolved | System.Collections.Generic.List<System.Exception>.List() |
| 539 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 539 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 541 | System.IO.File.Move | resolved | void System.IO.File.Move(string, string, bool) |
| 546 | recoveryErrors.Add | resolved | void System.Collections.Generic.List<System.Exception>.Add(System.Exception) |
| 556 | WriteApplyHistory | resolved | void Drilling.File.ReviewOffset.CReviewOffsetFile.WriteApplyHistory(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:797 |
| 558 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 560 | System.IO.File.Delete | resolved | void System.IO.File.Delete(string) |
| 561 | _applyHistoryCache.Remove | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.File.ReviewOffset.CReviewOffsetFile.ST_APPLY_HISTORY_CACHE>.Remove(string) |
| 561 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 566 | recoveryErrors.Add | resolved | void System.Collections.Generic.List<System.Exception>.Add(System.Exception) |
| 572 | _recipeApplyHistoryCache.Remove | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.File.ReviewOffset.CReviewOffsetFile.ST_RECIPE_APPLY_HISTORY_CACHE>.Remove(string) |
| 573 | new AggregateException | resolved | System.AggregateException.AggregateException(string?, System.Collections.Generic.IEnumerable<System.Exception>) |
| 575 | new[] { rollbackError }.Concat | resolved | System.Collections.Generic.IEnumerable<System.Exception> System.Collections.Generic.IEnumerable<System.Exception>.Concat<System.Exception>(System.Collections.Generic.IEnumerable<System.Exception>) |
| 578 | _recipeApplyHistoryCache.Remove | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.File.ReviewOffset.CReviewOffsetFile.ST_RECIPE_APPLY_HISTORY_CACHE>.Remove(string) |
| 582 | new ST_REVIEW_OFFSET_ROLLBACK_RESULT | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 586 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 591 | _fileLock.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 458 | await | 비동기 완료를 기다립니다: await _fileLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 458 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _fileLock.WaitAsync(cancellationToken).ConfigureAwait(false) |
| 458 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _fileLock.WaitAsync(cancellationToken) |
| 459 | try | 예외 처리 범위입니다: try |
| 461 | await | 비동기 완료를 기다립니다: await AcquireProcessLease(cancellationToken).ConfigureAwait(false) |
| 461 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AcquireProcessLease(cancellationToken).ConfigureAwait(false) |
| 461 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AcquireProcessLease(cancellationToken) |
| 461 | using-declaration | 정리할 자원을 선언합니다: using var processLease = await AcquireProcessLease(cancellationToken).ConfigureAwait(false); |
| 461 | variable-initializer | 변수의 초기값을 지정합니다: processLease = await AcquireProcessLease(cancellationToken).ConfigureAwait(false) |
| 463 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 464 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeRecipeId(recipeId) |
| 464 | local-declaration | 지역 변수를 선언합니다: var normalizedRecipeId = NormalizeRecipeId(recipeId); |
| 464 | variable-initializer | 변수의 초기값을 지정합니다: normalizedRecipeId = NormalizeRecipeId(recipeId) |
| 465 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(normalizedRecipeId) |
| 465 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(normalizedRecipeId)) |
| 467 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Review Offset rollback failed. Recipe ID is empty.") |
| 467 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Review Offset rollback failed. Recipe ID is empty."); |
| 470 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetRecipeOffsetDirectory(normalizedRecipeId) |
| 470 | local-declaration | 지역 변수를 선언합니다: var directory = GetRecipeOffsetDirectory(normalizedRecipeId); |
| 470 | variable-initializer | 변수의 초기값을 지정합니다: directory = GetRecipeOffsetDirectory(normalizedRecipeId) |
| 471 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Exists(directory) |
| 471 | conditional-expression | 조건에 따라 결과식을 선택합니다: Directory.Exists(directory) ? EnumerateActiveFiles(directory).ToArray() : [] |
| 471 | local-declaration | 지역 변수를 선언합니다: var activeFiles = Directory.Exists(directory) ? EnumerateActiveFiles(directory).ToArray() : []; |
| 471 | variable-initializer | 변수의 초기값을 지정합니다: activeFiles = Directory.Exists(directory) ? EnumerateActiveFiles(directory).ToArray() : [] |
| 472 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnumerateActiveFiles(directory).ToArray() |
| 472 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnumerateActiveFiles(directory) |
| 474 | if | 조건에 따라 분기합니다: if (activeFiles.Length == 0) |
| 476 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"{normalizedRecipeId} 레시피에 되돌릴 Review Offset 파일이 없습니다.") |
| 476 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"{normalizedRecipeId} 레시피에 되돌릴 Review Offset 파일이 없습니다."); |
| 479 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(activeFiles[0]) |
| 479 | local-declaration | 지역 변수를 선언합니다: var latestPath = Path.GetFullPath(activeFiles[0]); |
| 479 | variable-initializer | 변수의 초기값을 지정합니다: latestPath = Path.GetFullPath(activeFiles[0]) |
| 480 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(expectedLatestFilePath) |
| 480 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(expectedLatestFilePath) ? "" : Path.GetFullPath(expectedLatestFilePath) |
| 480 | local-declaration | 지역 변수를 선언합니다: var expectedPath = string.IsNullOrWhiteSpace(expectedLatestFilePath) ? "" : Path.GetFullPath(expectedLatestFilePath); |
| 480 | variable-initializer | 변수의 초기값을 지정합니다: expectedPath = string.IsNullOrWhiteSpace(expectedLatestFilePath) ? "" : Path.GetFullPath(expectedLatestFilePath) |
| 482 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(expectedLatestFilePath) |
| 483 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: latestPath.Equals(expectedPath, StringComparison.OrdinalIgnoreCase) |
| 483 | if | 조건에 따라 분기합니다: if (!latestPath.Equals(expectedPath, StringComparison.OrdinalIgnoreCase)) |
| 485 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("확인 중 최신 Review Offset 파일이 변경되었습니다. 현재 값을 다시 확인한 뒤 롤백해 주세요.") |
| 485 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("확인 중 최신 Review Offset 파일이 변경되었습니다. 현재 값을 다시 확인한 뒤 롤백해 주세요."); |
| 488 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Load(normalizedRecipeId, latestPath, cancellationToken) |
| 488 | local-declaration | 지역 변수를 선언합니다: var removed = Load(normalizedRecipeId, latestPath, cancellationToken); |
| 488 | variable-initializer | 변수의 초기값을 지정합니다: removed = Load(normalizedRecipeId, latestPath, cancellationToken) |
| 489 | conditional-expression | 조건에 따라 결과식을 선택합니다: activeFiles.Length > 1 ? Load(normalizedRecipeId, activeFiles[1], cancellationToken) : ST_REVIEW_OFFSET_FILE_DATA.Empty(normalizedRecipeId) |
| 489 | local-declaration | 지역 변수를 선언합니다: var current = activeFiles.Length > 1 ? Load(normalizedRecipeId, activeFiles[1], cancellationToken) : ST_REVIEW_OFFSET_FILE_DATA.Empty(normalizedRecipeId); |
| 489 | variable-initializer | 변수의 초기값을 지정합니다: current = activeFiles.Length > 1 ? Load(normalizedRecipeId, activeFiles[1], cancellationToken) : ST_REVIEW_OFFSET_FILE_DATA.Empty(normalizedRecipeId) |
| 490 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Load(normalizedRecipeId, activeFiles[1], cancellationToken) |
| 491 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ST_REVIEW_OFFSET_FILE_DATA.Empty(normalizedRecipeId) |
| 493 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory, "Rollback") |
| 493 | local-declaration | 지역 변수를 선언합니다: var rollbackDirectory = Path.Combine(directory, "Rollback"); |
| 493 | variable-initializer | 변수의 초기값을 지정합니다: rollbackDirectory = Path.Combine(directory, "Rollback") |
| 494 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(rollbackDirectory) |
| 495 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateArchivePath(rollbackDirectory, removed.FileName) |
| 495 | local-declaration | 지역 변수를 선언합니다: var archivedPath = CreateArchivePath(rollbackDirectory, removed.FileName); |
| 495 | variable-initializer | 변수의 초기값을 지정합니다: archivedPath = CreateArchivePath(rollbackDirectory, removed.FileName) |
| 496 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetApplyHistoryPath(normalizedRecipeId, removed.SavedAt) |
| 496 | local-declaration | 지역 변수를 선언합니다: var historyPath = GetApplyHistoryPath(normalizedRecipeId, removed.SavedAt); |
| 496 | variable-initializer | 변수의 초기값을 지정합니다: historyPath = GetApplyHistoryPath(normalizedRecipeId, removed.SavedAt) |
| 497 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(historyPath) |
| 497 | local-declaration | 지역 변수를 선언합니다: var historyExisted = System.IO.File.Exists(historyPath); |
| 497 | variable-initializer | 변수의 초기값을 지정합니다: historyExisted = System.IO.File.Exists(historyPath) |
| 498 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadApplyHistory(historyPath, cancellationToken) |
| 498 | local-declaration | 지역 변수를 선언합니다: var originalHistory = LoadApplyHistory(historyPath, cancellationToken); |
| 498 | variable-initializer | 변수의 초기값을 지정합니다: originalHistory = LoadApplyHistory(historyPath, cancellationToken) |
| 499 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: originalHistory .Where(row => !row.OffsetFile.Equals(removed.FileName, StringComparison.OrdinalIgnoreCase)) |
| 499 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: originalHistory .Where(row => !row.OffsetFile.Equals(removed.FileName, StringComparison.OrdinalIgnoreCase)) .ToArray() |
| 499 | local-declaration | 지역 변수를 선언합니다: var retainedHistory = originalHistory .Where(row => !row.OffsetFile.Equals(removed.FileName, StringComparison.OrdinalIgnoreCase)) .ToArray(); |
| 499 | variable-initializer | 변수의 초기값을 지정합니다: retainedHistory = originalHistory .Where(row => !row.OffsetFile.Equals(removed.FileName, StringComparison.OrdinalIgnoreCase)) .ToArray() |
| 500 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.OffsetFile.Equals(removed.FileName, StringComparison.OrdinalIgnoreCase) |
| 502 | local-declaration | 지역 변수를 선언합니다: var historyChanged = retainedHistory.Length != originalHistory.Count; |
| 502 | variable-initializer | 변수의 초기값을 지정합니다: historyChanged = retainedHistory.Length != originalHistory.Count |
| 503 | if | 조건에 따라 분기합니다: if (historyChanged) |
| 507 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory, "_committed", $"{Guid.NewGuid():N}.csv") |
| 507 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid() |
| 507 | local-declaration | 지역 변수를 선언합니다: var auditPath = Path.Combine(directory, "_committed", $"{Guid.NewGuid():N}.csv"); |
| 507 | variable-initializer | 변수의 초기값을 지정합니다: auditPath = Path.Combine(directory, "_committed", $"{Guid.NewGuid():N}.csv") |
| 508 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WriteApplyHistory(auditPath, originalHistory.Where(row => row.OffsetFile.Equals(removed.FileName, StringComparison.OrdinalIgnoreCase)).ToArray(), cancellationToken) |
| 508 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: originalHistory.Where(row => row.OffsetFile.Equals(removed.FileName, StringComparison.OrdinalIgnoreCase)).ToArray() |
| 508 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: originalHistory.Where(row => row.OffsetFile.Equals(removed.FileName, StringComparison.OrdinalIgnoreCase)) |
| 508 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.OffsetFile.Equals(removed.FileName, StringComparison.OrdinalIgnoreCase) |
| 510 | local-declaration | 지역 변수를 선언합니다: var offsetMoved = false; |
| 510 | variable-initializer | 변수의 초기값을 지정합니다: offsetMoved = false |
| 511 | try | 예외 처리 범위입니다: try |
| 513 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Move(latestPath, archivedPath, overwrite: false) |
| 514 | assignment | 값을 대상에 대입합니다: offsetMoved = true |
| 515 | if | 조건에 따라 분기합니다: if (historyChanged) |
| 517 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WriteApplyHistory(historyPath, retainedHistory, cancellationToken) |
| 520 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _recipeApplyHistoryCache.Remove(normalizedRecipeId) |
| 522 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnumerateActiveFiles(directory).FirstOrDefault() |
| 522 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnumerateActiveFiles(directory) |
| 522 | local-declaration | 지역 변수를 선언합니다: var latestAfterRollback = EnumerateActiveFiles(directory).FirstOrDefault(); |
| 522 | variable-initializer | 변수의 초기값을 지정합니다: latestAfterRollback = EnumerateActiveFiles(directory).FirstOrDefault() |
| 523 | local-declaration | 지역 변수를 선언합니다: var expectedCurrentPath = current.FilePath; |
| 523 | variable-initializer | 변수의 초기값을 지정합니다: expectedCurrentPath = current.FilePath |
| 524 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Equals( string.IsNullOrWhiteSpace(latestAfterRollback) ? "" : Path.GetFullPath(latestAfterRollback), expectedCurrentPath, StringComparison.OrdinalIgnoreCase) |
| 524 | if | 조건에 따라 분기합니다: if (!string.Equals( string.IsNullOrWhiteSpace(latestAfterRollback) ? "" : Path.GetFullPath(latestAfterRollback), expectedCurrentPath, StringComparison.OrdinalIgnoreCase)) |
| 525 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(latestAfterRollback) |
| 525 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(latestAfterRollback) |
| 525 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(latestAfterRollback) ? "" : Path.GetFullPath(latestAfterRollback) |
| 529 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("Review Offset 롤백 후 활성 파일 검증에 실패했습니다.") |
| 529 | throw | 예외를 발생/전달합니다: throw new IOException("Review Offset 롤백 후 활성 파일 검증에 실패했습니다."); |
| 532 | catch | 지정 예외를 처리합니다: catch (Exception rollbackError) |
| 534 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<Exception>() |
| 534 | local-declaration | 지역 변수를 선언합니다: var recoveryErrors = new List<Exception>(); |
| 534 | variable-initializer | 변수의 초기값을 지정합니다: recoveryErrors = new List<Exception>() |
| 535 | if | 조건에 따라 분기합니다: if (offsetMoved) |
| 537 | try | 예외 처리 범위입니다: try |
| 539 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(archivedPath) |
| 539 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(latestPath) |
| 539 | if | 조건에 따라 분기합니다: if (System.IO.File.Exists(archivedPath) && !System.IO.File.Exists(latestPath)) |
| 541 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Move(archivedPath, latestPath, overwrite: false) |
| 544 | catch | 지정 예외를 처리합니다: catch (Exception recoveryError) |
| 546 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: recoveryErrors.Add(recoveryError) |
| 550 | if | 조건에 따라 분기합니다: if (historyChanged) |
| 552 | try | 예외 처리 범위입니다: try |
| 554 | if | 조건에 따라 분기합니다: if (historyExisted) |
| 556 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WriteApplyHistory(historyPath, originalHistory, CancellationToken.None) |
| 558 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(historyPath) |
| 558 | else | 앞 조건이 거짓인 경로입니다: else |
| 558 | if | 조건에 따라 분기합니다: if (System.IO.File.Exists(historyPath)) |
| 560 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Delete(historyPath) |
| 561 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _applyHistoryCache.Remove(Path.GetFullPath(historyPath)) |
| 561 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(historyPath) |
| 564 | catch | 지정 예외를 처리합니다: catch (Exception recoveryError) |
| 566 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: recoveryErrors.Add(recoveryError) |
| 570 | if | 조건에 따라 분기합니다: if (recoveryErrors.Count > 0) |
| 572 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _recipeApplyHistoryCache.Remove(normalizedRecipeId) |
| 573 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new AggregateException( "Review Offset 롤백 실패 후 파일 상태 복구에도 실패했습니다.", new[] { rollbackError }.Concat(recoveryErrors)) |
| 573 | throw | 예외를 발생/전달합니다: throw new AggregateException( "Review Offset 롤백 실패 후 파일 상태 복구에도 실패했습니다.", new[] { rollbackError }.Concat(recoveryErrors)); |
| 575 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[] { rollbackError }.Concat(recoveryErrors) |
| 578 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _recipeApplyHistoryCache.Remove(normalizedRecipeId) |
| 579 | throw | 예외를 발생/전달합니다: throw; |
| 582 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_REVIEW_OFFSET_ROLLBACK_RESULT( normalizedRecipeId, removed.FileName, removed.SavedAt, Path.GetFullPath(archivedPath), current) |
| 582 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_REVIEW_OFFSET_ROLLBACK_RESULT( normalizedRecipeId, removed.FileName, removed.SavedAt, Path.GetFullPath(archivedPath), current); |
| 586 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(archivedPath) |
| 589 | finally | 종료 정리 구간입니다: finally |
| 591 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _fileLock.Release() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RollbackLatest"]
 N0["L459 try"]
 M -->|포함| N0
 N1["L465 if"]
 N0 -->|포함| N1
 N2["L474 if"]
 N0 -->|포함| N2
 N3["L483 if"]
 N0 -->|포함| N3
 N4["L503 if"]
 N0 -->|포함| N4
 N5["L511 try"]
 N0 -->|포함| N5
 N6["L515 if"]
 N5 -->|포함| N6
 N7["L524 if"]
 N5 -->|포함| N7
 N8["L532 catch"]
 N5 -->|포함| N8
 N9["L535 if"]
 N8 -->|포함| N9
 N10["L537 try"]
 N9 -->|포함| N10
 N11["L539 if"]
 N10 -->|포함| N11
 N12["L544 catch"]
 N10 -->|포함| N12
 N13["L550 if"]
 N8 -->|포함| N13
 N14["L552 try"]
 N13 -->|포함| N14
 N15["L554 if"]
 N14 -->|포함| N15
 N16["L558 else"]
 N15 -->|포함| N16
 N17["L558 if"]
 N15 -->|포함| N17
 N18["L564 catch"]
 N14 -->|포함| N18
 N19["L570 if"]
 N8 -->|포함| N19
 N20["L589 finally"]
 N0 -->|포함| N20
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EnumerateActiveFiles` · L595–600

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:595–600](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L595-L600)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IEnumerable<string> Drilling.File.ReviewOffset.CReviewOffsetFile.EnumerateActiveFiles(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.IEnumerable<string> |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| directory | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:86–86](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L86-L86) | EnumerateActiveFiles | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:100–100](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L100-L100) | EnumerateActiveFiles | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:145–145](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L145-L145) | EnumerateActiveFiles | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:414–414](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L414-L414) | EnumerateActiveFiles | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:472–472](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L472-L472) | EnumerateActiveFiles | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:522–522](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L522-L522) | EnumerateActiveFiles | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 597 | Directory .EnumerateFiles(directory, "*_reviewoffset.csv", SearchOption.TopDirectoryOnly) .OrderByDescending | resolved | System.Linq.IOrderedEnumerable<string> System.Collections.Generic.IEnumerable<string>.OrderByDescending<string, string?>(System.Func<string, string?>, System.Collections.Generic.IComparer<string?>?) |
| 597 | Directory .EnumerateFiles | resolved | System.Collections.Generic.IEnumerable<string> System.IO.Directory.EnumerateFiles(string, string, System.IO.SearchOption) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 597 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory .EnumerateFiles(directory, "*_reviewoffset.csv", SearchOption.TopDirectoryOnly) |
| 597 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory .EnumerateFiles(directory, "*_reviewoffset.csv", SearchOption.TopDirectoryOnly) .OrderByDescending(Path.GetFileName, StringComparer.OrdinalIgnoreCase) |
| 597 | return | 호출자에게 값 또는 제어를 반환합니다: return Directory .EnumerateFiles(directory, "*_reviewoffset.csv", SearchOption.TopDirectoryOnly) .OrderByDescending(Path.GetFileName, StringComparer.OrdinalIgnoreCase); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AcquireProcessLease` · L602–618

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:602–618](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L602-L618)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<System.IO.FileStream> Drilling.File.ReviewOffset.CReviewOffsetFile.AcquireProcessLease(System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task<System.IO.FileStream> |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:99–99](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L99-L99) | AcquireProcessLease | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:118–118](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L118-L118) | AcquireProcessLease | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:171–171](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L171-L171) | AcquireProcessLease | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:189–189](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L189-L189) | AcquireProcessLease | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:225–225](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L225-L225) | AcquireProcessLease | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:298–298](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L298-L298) | AcquireProcessLease | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:322–322](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L322-L322) | AcquireProcessLease | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:461–461](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L461-L461) | AcquireProcessLease | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 604 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 605 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 606 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 609 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 612 | new FileStream | resolved | System.IO.FileStream.FileStream(string, System.IO.FileMode, System.IO.FileAccess, System.IO.FileShare, int, System.IO.FileOptions) |
| 616 | Task.Delay(25, token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 616 | Task.Delay | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Delay(int, System.Threading.CancellationToken) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 604 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 605 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(_applicationRoot) |
| 606 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_applicationRoot, ".reviewoffset.lock.tmp") |
| 606 | local-declaration | 지역 변수를 선언합니다: var path = Path.Combine(_applicationRoot, ".reviewoffset.lock.tmp"); |
| 606 | variable-initializer | 변수의 초기값을 지정합니다: path = Path.Combine(_applicationRoot, ".reviewoffset.lock.tmp") |
| 607 | while | 조건을 먼저 확인하며 반복합니다: while (true) |
| 609 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 610 | try | 예외 처리 범위입니다: try |
| 612 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FileStream(path, FileMode.OpenOrCreate, FileAccess.ReadWrite, FileShare.None, 1, FileOptions.DeleteOnClose &#124; FileOptions.Asynchronous) |
| 612 | return | 호출자에게 값 또는 제어를 반환합니다: return new FileStream(path, FileMode.OpenOrCreate, FileAccess.ReadWrite, FileShare.None, 1, FileOptions.DeleteOnClose &#124; FileOptions.Asynchronous); |
| 615 | catch | 지정 예외를 처리합니다: catch (IOException error) when ((error.HResult & 0xffff) is 32 or 33 or 11) |
| 616 | await | 비동기 완료를 기다립니다: await Task.Delay(25, token).ConfigureAwait(false) |
| 616 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(25, token).ConfigureAwait(false) |
| 616 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(25, token) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["AcquireProcessLease"]
 N0["L607 while"]
 M -->|포함| N0
 N1["L610 try"]
 N0 -->|포함| N1
 N2["L615 catch"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `HistoryFingerprint` · L620–634

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:620–634](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L620-L634)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.ReviewOffset.CReviewOffsetFile.HistoryFingerprint(string, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipeId | string | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:646–646](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L646-L646) | HistoryFingerprint | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:674–674](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L674-L674) | HistoryFingerprint | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:695–695](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L695-L695) | HistoryFingerprint | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 622 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 622 | GetRecipeOffsetDirectory | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.GetRecipeOffsetDirectory(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:996 |
| 623 | Directory.Exists | resolved | bool System.IO.Directory.Exists(string?) |
| 624 | Directory.EnumerateFiles(directory, ApplyHistoryFileName, SearchOption.AllDirectories) .OrderBy(path => path, StringComparer.OrdinalIgnoreCase).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 624 | Directory.EnumerateFiles(directory, ApplyHistoryFileName, SearchOption.AllDirectories) .OrderBy | resolved | System.Linq.IOrderedEnumerable<string> System.Collections.Generic.IEnumerable<string>.OrderBy<string, string>(System.Func<string, string>, System.Collections.Generic.IComparer<string>?) |
| 624 | Directory.EnumerateFiles | resolved | System.Collections.Generic.IEnumerable<string> System.IO.Directory.EnumerateFiles(string, string, System.IO.SearchOption) |
| 626 | new List<string> | resolved | System.Collections.Generic.List<string>.List(int) |
| 629 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 630 | new FileInfo | resolved | System.IO.FileInfo.FileInfo(string) |
| 631 | stamps.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 631 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 631 | FileDigest | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.FileDigest(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:638 |
| 633 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 622 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(GetRecipeOffsetDirectory(recipeId), ApplyHistoryDirectoryName) |
| 622 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetRecipeOffsetDirectory(recipeId) |
| 622 | local-declaration | 지역 변수를 선언합니다: var directory = Path.Combine(GetRecipeOffsetDirectory(recipeId), ApplyHistoryDirectoryName); |
| 622 | variable-initializer | 변수의 초기값을 지정합니다: directory = Path.Combine(GetRecipeOffsetDirectory(recipeId), ApplyHistoryDirectoryName) |
| 623 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Exists(directory) |
| 623 | if | 조건에 따라 분기합니다: if (!Directory.Exists(directory)) |
| 623 | return | 호출자에게 값 또는 제어를 반환합니다: return ""; |
| 624 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateFiles(directory, ApplyHistoryFileName, SearchOption.AllDirectories) |
| 624 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateFiles(directory, ApplyHistoryFileName, SearchOption.AllDirectories) .OrderBy(path => path, StringComparer.OrdinalIgnoreCase).ToArray() |
| 624 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateFiles(directory, ApplyHistoryFileName, SearchOption.AllDirectories) .OrderBy(path => path, StringComparer.OrdinalIgnoreCase) |
| 624 | local-declaration | 지역 변수를 선언합니다: var files = Directory.EnumerateFiles(directory, ApplyHistoryFileName, SearchOption.AllDirectories) .OrderBy(path => path, StringComparer.OrdinalIgnoreCase).ToArray(); |
| 624 | variable-initializer | 변수의 초기값을 지정합니다: files = Directory.EnumerateFiles(directory, ApplyHistoryFileName, SearchOption.AllDirectories) .OrderBy(path => path, StringComparer.OrdinalIgnoreCase).ToArray() |
| 626 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<string>(files.Length) |
| 626 | local-declaration | 지역 변수를 선언합니다: var stamps = new List<string>(files.Length); |
| 626 | variable-initializer | 변수의 초기값을 지정합니다: stamps = new List<string>(files.Length) |
| 627 | foreach | 컬렉션 요소를 순회합니다: foreach (var path in files) |
| 629 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 630 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FileInfo(path) |
| 630 | local-declaration | 지역 변수를 선언합니다: var info = new FileInfo(path); |
| 630 | variable-initializer | 변수의 초기값을 지정합니다: info = new FileInfo(path) |
| 631 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stamps.Add(Path.GetFullPath(path) + "&#124;" + info.Length + "&#124;" + info.LastWriteTimeUtc.Ticks + "&#124;" + FileDigest(path)) |
| 631 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(path) |
| 631 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FileDigest(path) |
| 633 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("\n", stamps) |
| 633 | return | 호출자에게 값 또는 제어를 반환합니다: return string.Join("\n", stamps); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["HistoryFingerprint"]
 N0["L623 if"]
 M -->|포함| N0
 N1["L627 foreach"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OpenStableRead` · L636–636

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:636–636](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L636-L636)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.IO.FileStream Drilling.File.ReviewOffset.CReviewOffsetFile.OpenStableRead(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.IO.FileStream |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:327–327](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L327-L327) | OpenStableRead | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:379–379](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L379-L379) | OpenStableRead | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:431–431](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L431-L431) | OpenStableRead | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:638–638](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L638-L638) | OpenStableRead | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:716–716](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L716-L716) | OpenStableRead | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:950–950](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L950-L950) | OpenStableRead | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 636 | new | resolved | System.IO.FileStream.FileStream(string, System.IO.FileMode, System.IO.FileAccess, System.IO.FileShare) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 636 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(path, FileMode.Open, FileAccess.Read, FileShare.Read) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Digest` · L637–637

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:637–637](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L637-L637)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.ReviewOffset.CReviewOffsetFile.Digest(System.IO.Stream) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| stream | System.IO.Stream | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:328–328](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L328-L328) | Digest | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:382–382](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L382-L382) | Digest | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:431–431](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L431-L431) | Digest | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:638–638](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L638-L638) | Digest | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:717–717](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L717-L717) | Digest | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:951–951](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L951-L951) | Digest | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 637 | Convert.ToHexString(SHA256.HashData(stream)).ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 637 | Convert.ToHexString | resolved | string System.Convert.ToHexString(byte[]) |
| 637 | SHA256.HashData | resolved | byte[] System.Security.Cryptography.SHA256.HashData(System.IO.Stream) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 637 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(SHA256.HashData(stream)).ToLowerInvariant() |
| 637 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(SHA256.HashData(stream)) |
| 637 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SHA256.HashData(stream) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FileDigest` · L638–638

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:638–638](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L638-L638)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.ReviewOffset.CReviewOffsetFile.FileDigest(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:631–631](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L631-L631) | FileDigest | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:838–838](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L838-L838) | FileDigest | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 638 | OpenStableRead | resolved | System.IO.FileStream Drilling.File.ReviewOffset.CReviewOffsetFile.OpenStableRead(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:636 |
| 638 | Digest | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.Digest(System.IO.Stream) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:637 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 638 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenStableRead(path) |
| 638 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Digest(immutable) |
| 638 | return | 호출자에게 값 또는 제어를 반환합니다: return Digest(immutable); |
| 638 | using-declaration | 정리할 자원을 선언합니다: using var immutable = OpenStableRead(path); |
| 638 | variable-initializer | 변수의 초기값을 지정합니다: immutable = OpenStableRead(path) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `WrittenValue` · L639–639

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:639–639](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L639-L639)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.File.ReviewOffset.CReviewOffsetFile.WrittenValue(double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:408–408](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L408-L408) | WrittenValue | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:408–408](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L408-L408) | WrittenValue | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 639 | double.Parse | resolved | double double.Parse(string, System.IFormatProvider?) |
| 639 | FormatDouble | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.FormatDouble(double) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1090 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 639 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.Parse(FormatDouble(value), CultureInfo.InvariantCulture) |
| 639 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatDouble(value) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FindSourceApplicationAcrossHistory` · L641–681

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:641–681](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L641-L681)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION? Drilling.File.ReviewOffset.CReviewOffsetFile.FindSourceApplicationAcrossHistory(string, string, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION? |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipeId | string | None | False /  |
| sourceIdentity | string | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:193–196](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L193-L196) | FindSourceApplicationAcrossHistory | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:232–235](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L232-L235) | FindSourceApplicationAcrossHistory | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:301–301](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L301-L301) | FindSourceApplicationAcrossHistory | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:336–336](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L336-L336) | FindSourceApplicationAcrossHistory | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 646 | HistoryFingerprint | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.HistoryFingerprint(string, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:620 |
| 647 | _recipeApplyHistoryCache.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.File.ReviewOffset.CReviewOffsetFile.ST_RECIPE_APPLY_HISTORY_CACHE>.TryGetValue(string, out Drilling.File.ReviewOffset.CReviewOffsetFile.ST_RECIPE_APPLY_HISTORY_CACHE) |
| 650 | new Dictionary<string, ST_REVIEW_OFFSET_SOURCE_APPLICATION> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 652 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 653 | GetRecipeOffsetDirectory | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.GetRecipeOffsetDirectory(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:996 |
| 655 | Directory.Exists | resolved | bool System.IO.Directory.Exists(string?) |
| 657 | Directory.EnumerateFiles | resolved | System.Collections.Generic.IEnumerable<string> System.IO.Directory.EnumerateFiles(string, string, System.IO.SearchOption) |
| 662 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 663 | LoadApplyHistory | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION> Drilling.File.ReviewOffset.CReviewOffsetFile.LoadApplyHistory(string, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:705 |
| 665 | latestBySource.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>.TryGetValue(string, out Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION) |
| 674 | HistoryFingerprint | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.HistoryFingerprint(string, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:620 |
| 675 | new IOException | resolved | System.IO.IOException.IOException(string?) |
| 676 | new ST_RECIPE_APPLY_HISTORY_CACHE | resolved | Drilling.File.ReviewOffset.CReviewOffsetFile.ST_RECIPE_APPLY_HISTORY_CACHE.ST_RECIPE_APPLY_HISTORY_CACHE(string, System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:64 |
| 680 | cache.LatestBySource.GetValueOrDefault | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION? System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>.GetValueOrDefault<string, Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 646 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HistoryFingerprint(recipeId, cancellationToken) |
| 646 | local-declaration | 지역 변수를 선언합니다: var fingerprint = HistoryFingerprint(recipeId, cancellationToken); |
| 646 | variable-initializer | 변수의 초기값을 지정합니다: fingerprint = HistoryFingerprint(recipeId, cancellationToken) |
| 647 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _recipeApplyHistoryCache.TryGetValue(recipeId, out var cache) |
| 647 | if | 조건에 따라 분기합니다: if (!_recipeApplyHistoryCache.TryGetValue(recipeId, out var cache) &#124;&#124; cache.Fingerprint != fingerprint) |
| 650 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, ST_REVIEW_OFFSET_SOURCE_APPLICATION>( StringComparer.OrdinalIgnoreCase) |
| 650 | local-declaration | 지역 변수를 선언합니다: var latestBySource = new Dictionary<string, ST_REVIEW_OFFSET_SOURCE_APPLICATION>( StringComparer.OrdinalIgnoreCase); |
| 650 | variable-initializer | 변수의 초기값을 지정합니다: latestBySource = new Dictionary<string, ST_REVIEW_OFFSET_SOURCE_APPLICATION>( StringComparer.OrdinalIgnoreCase) |
| 652 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine( GetRecipeOffsetDirectory(recipeId), ApplyHistoryDirectoryName) |
| 652 | local-declaration | 지역 변수를 선언합니다: var applyDirectory = Path.Combine( GetRecipeOffsetDirectory(recipeId), ApplyHistoryDirectoryName); |
| 652 | variable-initializer | 변수의 초기값을 지정합니다: applyDirectory = Path.Combine( GetRecipeOffsetDirectory(recipeId), ApplyHistoryDirectoryName) |
| 653 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetRecipeOffsetDirectory(recipeId) |
| 655 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Exists(applyDirectory) |
| 655 | if | 조건에 따라 분기합니다: if (Directory.Exists(applyDirectory)) |
| 657 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateFiles( applyDirectory, ApplyHistoryFileName, SearchOption.AllDirectories) |
| 657 | foreach | 컬렉션 요소를 순회합니다: foreach (var historyPath in Directory.EnumerateFiles( applyDirectory, ApplyHistoryFileName, SearchOption.AllDirectories)) |
| 662 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 663 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadApplyHistory(historyPath, cancellationToken) |
| 663 | foreach | 컬렉션 요소를 순회합니다: foreach (var application in LoadApplyHistory(historyPath, cancellationToken)) |
| 665 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: latestBySource.TryGetValue(application.SourceResultFile, out var current) |
| 665 | if | 조건에 따라 분기합니다: if (!latestBySource.TryGetValue(application.SourceResultFile, out var current) &#124;&#124; application.AppliedAt > current.AppliedAt) |
| 668 | assignment | 값을 대상에 대입합니다: latestBySource[application.SourceResultFile] = application |
| 674 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HistoryFingerprint(recipeId, cancellationToken) |
| 674 | if | 조건에 따라 분기합니다: if (HistoryFingerprint(recipeId, cancellationToken) != fingerprint) |
| 675 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("Review Offset 적용 이력이 읽는 중 변경되었습니다. 다시 조회하세요.") |
| 675 | throw | 예외를 발생/전달합니다: throw new IOException("Review Offset 적용 이력이 읽는 중 변경되었습니다. 다시 조회하세요."); |
| 676 | assignment | 값을 대상에 대입합니다: cache = new ST_RECIPE_APPLY_HISTORY_CACHE(fingerprint, latestBySource) |
| 676 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_RECIPE_APPLY_HISTORY_CACHE(fingerprint, latestBySource) |
| 677 | assignment | 값을 대상에 대입합니다: _recipeApplyHistoryCache[recipeId] = cache |
| 680 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cache.LatestBySource.GetValueOrDefault(sourceIdentity) |
| 680 | return | 호출자에게 값 또는 제어를 반환합니다: return cache.LatestBySource.GetValueOrDefault(sourceIdentity); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FindSourceApplicationAcrossHistory"]
 N0["L647 if"]
 M -->|포함| N0
 N1["L655 if"]
 N0 -->|포함| N1
 N2["L657 foreach"]
 N1 -->|포함| N2
 N3["L663 foreach"]
 N2 -->|포함| N3
 N4["L665 if"]
 N3 -->|포함| N4
 N5["L674 if"]
 N0 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateRecipeApplyHistoryCache` · L683–703

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:683–703](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L683-L703)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.ReviewOffset.CReviewOffsetFile.UpdateRecipeApplyHistoryCache(string, Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipeId | string | None | False /  |
| application | Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:260–260](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L260-L260) | UpdateRecipeApplyHistoryCache | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:346–346](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L346-L346) | UpdateRecipeApplyHistoryCache | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 689 | _recipeApplyHistoryCache.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.File.ReviewOffset.CReviewOffsetFile.ST_RECIPE_APPLY_HISTORY_CACHE>.TryGetValue(string, out Drilling.File.ReviewOffset.CReviewOffsetFile.ST_RECIPE_APPLY_HISTORY_CACHE) |
| 695 | HistoryFingerprint | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.HistoryFingerprint(string, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:620 |
| 701 | _recipeApplyHistoryCache.Remove | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.File.ReviewOffset.CReviewOffsetFile.ST_RECIPE_APPLY_HISTORY_CACHE>.Remove(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 687 | try | 예외 처리 범위입니다: try |
| 689 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _recipeApplyHistoryCache.TryGetValue(recipeId, out var cache) |
| 689 | if | 조건에 따라 분기합니다: if (!_recipeApplyHistoryCache.TryGetValue(recipeId, out var cache)) |
| 691 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 694 | assignment | 값을 대상에 대입합니다: cache.LatestBySource[application.SourceResultFile] = application |
| 695 | assignment | 값을 대상에 대입합니다: _recipeApplyHistoryCache[recipeId] = cache with { Fingerprint = HistoryFingerprint(recipeId, CancellationToken.None) } |
| 695 | assignment | 값을 대상에 대입합니다: Fingerprint = HistoryFingerprint(recipeId, CancellationToken.None) |
| 695 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HistoryFingerprint(recipeId, CancellationToken.None) |
| 697 | catch | 지정 예외를 처리합니다: catch  |
| 701 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _recipeApplyHistoryCache.Remove(recipeId) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateRecipeApplyHistoryCache"]
 N0["L687 try"]
 M -->|포함| N0
 N1["L689 if"]
 N0 -->|포함| N1
 N2["L697 catch"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LoadApplyHistory` · L705–782

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:705–782](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L705-L782)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION> Drilling.File.ReviewOffset.CReviewOffsetFile.LoadApplyHistory(string, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION> |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| historyPath | string | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:249–249](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L249-L249) | LoadApplyHistory | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:306–306](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L306-L306) | LoadApplyHistory | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:343–343](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L343-L343) | LoadApplyHistory | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:498–498](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L498-L498) | LoadApplyHistory | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:663–663](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L663-L663) | LoadApplyHistory | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 709 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 710 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 712 | _applyHistoryCache.Remove | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.File.ReviewOffset.CReviewOffsetFile.ST_APPLY_HISTORY_CACHE>.Remove(string) |
| 716 | OpenStableRead | resolved | System.IO.FileStream Drilling.File.ReviewOffset.CReviewOffsetFile.OpenStableRead(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:636 |
| 717 | Digest | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.Digest(System.IO.Stream) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:637 |
| 718 | new FileInfo | resolved | System.IO.FileInfo.FileInfo(string) |
| 720 | _applyHistoryCache.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.File.ReviewOffset.CReviewOffsetFile.ST_APPLY_HISTORY_CACHE>.TryGetValue(string, out Drilling.File.ReviewOffset.CReviewOffsetFile.ST_APPLY_HISTORY_CACHE) |
| 728 | CCsvParser.ValidateRequiredHeaders | resolved | void Drilling.File.Parser.CCsvParser.ValidateRequiredHeaders(string, string, System.Collections.Generic.IEnumerable<System.Collections.Generic.IEnumerable<string>>) · Drilling.File/Parser/CCsvParser.cs:280 |
| 732 | new List<int> | resolved | System.Collections.Generic.List<int>.List() |
| 733 | CCsvParser.Read | resolved | System.Collections.Generic.IReadOnlyList<System.Collections.Generic.IReadOnlyDictionary<string, string>> Drilling.File.Parser.CCsvParser.Read(string, System.Collections.Generic.IList<int>?) · Drilling.File/Parser/CCsvParser.cs:15 |
| 734 | new List<ST_REVIEW_OFFSET_SOURCE_APPLICATION> | resolved | System.Collections.Generic.List<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>.List(int) |
| 737 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 740 | NormalizeStoredSourceIdentity | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.NormalizeStoredSourceIdentity(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:899 |
| 740 | CCsvParser.RequireText | resolved | string Drilling.File.Parser.CCsvParser.RequireText(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, int, params string[]) · Drilling.File/Parser/CCsvParser.cs:187 |
| 745 | CCsvParser.RequireText( row, "Review Offset 적용 이력", lineNo, "OFFSET_FILE").Trim | resolved | string string.Trim() |
| 745 | CCsvParser.RequireText | resolved | string Drilling.File.Parser.CCsvParser.RequireText(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, int, params string[]) · Drilling.File/Parser/CCsvParser.cs:187 |
| 750 | offsetFile.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 750 | Path.GetFileName | resolved | string? System.IO.Path.GetFileName(string?) |
| 751 | offsetFile.EndsWith | resolved | bool string.EndsWith(string, System.StringComparison) |
| 753 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 757 | CCsvParser.RequireText | resolved | string Drilling.File.Parser.CCsvParser.RequireText(System.Collections.Generic.IReadOnlyDictionary<string, string>, string, int, params string[]) · Drilling.File/Parser/CCsvParser.cs:187 |
| 762 | DateTimeOffset.TryParse | resolved | bool System.DateTimeOffset.TryParse(string?, System.IFormatProvider?, System.Globalization.DateTimeStyles, out System.DateTimeOffset) |
| 768 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 772 | rows.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>.Add(Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION) |
| 772 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 779 | rows.ToArray | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION[] System.Collections.Generic.List<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>.ToArray() |
| 780 | UpdateApplyHistoryCache | resolved | void Drilling.File.ReviewOffset.CReviewOffsetFile.UpdateApplyHistoryCache(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:826 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 709 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(historyPath) |
| 709 | local-declaration | 지역 변수를 선언합니다: var fullPath = Path.GetFullPath(historyPath); |
| 709 | variable-initializer | 변수의 초기값을 지정합니다: fullPath = Path.GetFullPath(historyPath) |
| 710 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(fullPath) |
| 710 | if | 조건에 따라 분기합니다: if (!System.IO.File.Exists(fullPath)) |
| 712 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _applyHistoryCache.Remove(fullPath) |
| 713 | return | 호출자에게 값 또는 제어를 반환합니다: return []; |
| 716 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenStableRead(fullPath) |
| 716 | using-declaration | 정리할 자원을 선언합니다: using var immutable = OpenStableRead(fullPath); |
| 716 | variable-initializer | 변수의 초기값을 지정합니다: immutable = OpenStableRead(fullPath) |
| 717 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Digest(immutable) |
| 717 | local-declaration | 지역 변수를 선언합니다: var contentSha256 = Digest(immutable); |
| 717 | variable-initializer | 변수의 초기값을 지정합니다: contentSha256 = Digest(immutable) |
| 718 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FileInfo(fullPath) |
| 718 | local-declaration | 지역 변수를 선언합니다: var fileInfo = new FileInfo(fullPath); |
| 718 | variable-initializer | 변수의 초기값을 지정합니다: fileInfo = new FileInfo(fullPath) |
| 720 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _applyHistoryCache.TryGetValue(fullPath, out var cached) |
| 720 | if | 조건에 따라 분기합니다: if (_applyHistoryCache.TryGetValue(fullPath, out var cached) && cached.Length == fileInfo.Length && cached.LastWriteTimeUtc == fileInfo.LastWriteTimeUtc && cached.ContentSha256 == contentSha256) |
| 725 | return | 호출자에게 값 또는 제어를 반환합니다: return cached.Rows; |
| 728 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.ValidateRequiredHeaders( fullPath, "Review Offset 적용 이력", ApplyHistoryRequiredHeaderGroups) |
| 732 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<int>() |
| 732 | local-declaration | 지역 변수를 선언합니다: var lineNumbers = new List<int>(); |
| 732 | variable-initializer | 변수의 초기값을 지정합니다: lineNumbers = new List<int>() |
| 733 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Read(fullPath, lineNumbers) |
| 733 | local-declaration | 지역 변수를 선언합니다: var sourceRows = CCsvParser.Read(fullPath, lineNumbers); |
| 733 | variable-initializer | 변수의 초기값을 지정합니다: sourceRows = CCsvParser.Read(fullPath, lineNumbers) |
| 734 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<ST_REVIEW_OFFSET_SOURCE_APPLICATION>(sourceRows.Count) |
| 734 | local-declaration | 지역 변수를 선언합니다: var rows = new List<ST_REVIEW_OFFSET_SOURCE_APPLICATION>(sourceRows.Count); |
| 734 | variable-initializer | 변수의 초기값을 지정합니다: rows = new List<ST_REVIEW_OFFSET_SOURCE_APPLICATION>(sourceRows.Count) |
| 735 | variable-initializer | 변수의 초기값을 지정합니다: index = 0 |
| 735 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 0; index < sourceRows.Count; index++) |
| 737 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 738 | local-declaration | 지역 변수를 선언합니다: var row = sourceRows[index]; |
| 738 | variable-initializer | 변수의 초기값을 지정합니다: row = sourceRows[index] |
| 739 | local-declaration | 지역 변수를 선언합니다: var lineNo = lineNumbers[index]; |
| 739 | variable-initializer | 변수의 초기값을 지정합니다: lineNo = lineNumbers[index] |
| 740 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeStoredSourceIdentity(CCsvParser.RequireText( row, "Review Offset 적용 이력", lineNo, "SOURCE_RESULT_FILE")) |
| 740 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.RequireText( row, "Review Offset 적용 이력", lineNo, "SOURCE_RESULT_FILE") |
| 740 | local-declaration | 지역 변수를 선언합니다: var source = NormalizeStoredSourceIdentity(CCsvParser.RequireText( row, "Review Offset 적용 이력", lineNo, "SOURCE_RESULT_FILE")); |
| 740 | variable-initializer | 변수의 초기값을 지정합니다: source = NormalizeStoredSourceIdentity(CCsvParser.RequireText( row, "Review Offset 적용 이력", lineNo, "SOURCE_RESULT_FILE")) |
| 745 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.RequireText( row, "Review Offset 적용 이력", lineNo, "OFFSET_FILE").Trim() |
| 745 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.RequireText( row, "Review Offset 적용 이력", lineNo, "OFFSET_FILE") |
| 745 | local-declaration | 지역 변수를 선언합니다: var offsetFile = CCsvParser.RequireText( row, "Review Offset 적용 이력", lineNo, "OFFSET_FILE").Trim(); |
| 745 | variable-initializer | 변수의 초기값을 지정합니다: offsetFile = CCsvParser.RequireText( row, "Review Offset 적용 이력", lineNo, "OFFSET_FILE").Trim() |
| 750 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: offsetFile.Equals(Path.GetFileName(offsetFile), StringComparison.Ordinal) |
| 750 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(offsetFile) |
| 750 | if | 조건에 따라 분기합니다: if (!offsetFile.Equals(Path.GetFileName(offsetFile), StringComparison.Ordinal) &#124;&#124; !offsetFile.EndsWith("_reviewoffset.csv", StringComparison.OrdinalIgnoreCase)) |
| 751 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: offsetFile.EndsWith("_reviewoffset.csv", StringComparison.OrdinalIgnoreCase) |
| 753 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException( $"Review Offset 적용 이력 {lineNo}행의 OFFSET_FILE이 올바르지 않습니다: {offsetFile}") |
| 753 | throw | 예외를 발생/전달합니다: throw new InvalidDataException( $"Review Offset 적용 이력 {lineNo}행의 OFFSET_FILE이 올바르지 않습니다: {offsetFile}"); |
| 757 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.RequireText( row, "Review Offset 적용 이력", lineNo, "APPLIED_AT") |
| 757 | local-declaration | 지역 변수를 선언합니다: var appliedAtText = CCsvParser.RequireText( row, "Review Offset 적용 이력", lineNo, "APPLIED_AT"); |
| 757 | variable-initializer | 변수의 초기값을 지정합니다: appliedAtText = CCsvParser.RequireText( row, "Review Offset 적용 이력", lineNo, "APPLIED_AT") |
| 762 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.TryParse( appliedAtText, CultureInfo.InvariantCulture, DateTimeStyles.RoundtripKind, out var appliedAt) |
| 762 | if | 조건에 따라 분기합니다: if (!DateTimeOffset.TryParse( appliedAtText, CultureInfo.InvariantCulture, DateTimeStyles.RoundtripKind, out var appliedAt)) |
| 768 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException( $"Review Offset 적용 이력 {lineNo}행의 APPLIED_AT이 올바르지 않습니다: {appliedAtText}") |
| 768 | throw | 예외를 발생/전달합니다: throw new InvalidDataException( $"Review Offset 적용 이력 {lineNo}행의 APPLIED_AT이 올바르지 않습니다: {appliedAtText}"); |
| 772 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Add(new( source, offsetFile, appliedAt, fullPath)) |
| 772 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new( source, offsetFile, appliedAt, fullPath) |
| 779 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.ToArray() |
| 779 | local-declaration | 지역 변수를 선언합니다: var result = rows.ToArray(); |
| 779 | variable-initializer | 변수의 초기값을 지정합니다: result = rows.ToArray() |
| 780 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateApplyHistoryCache(fullPath, result) |
| 781 | return | 호출자에게 값 또는 제어를 반환합니다: return result; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["LoadApplyHistory"]
 N0["L710 if"]
 M -->|포함| N0
 N1["L720 if"]
 M -->|포함| N1
 N2["L735 for"]
 M -->|포함| N2
 N3["L750 if"]
 N2 -->|포함| N3
 N4["L762 if"]
 N2 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AppendApplyHistory` · L784–795

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:784–795](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L784-L795)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.ReviewOffset.CReviewOffsetFile.AppendApplyHistory(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>, Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| historyPath | string | None | False /  |
| existingRows | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION> | None | False /  |
| application | Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:255–259](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L255-L259) | AppendApplyHistory | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:345–345](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L345-L345) | AppendApplyHistory | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 791 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 794 | WriteApplyHistory | resolved | void Drilling.File.ReviewOffset.CReviewOffsetFile.WriteApplyHistory(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:797 |
| 794 | existingRows.Concat([application]).ToArray | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>.ToArray<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>() |
| 794 | existingRows.Concat | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>.Concat<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>(System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 791 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 794 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WriteApplyHistory(historyPath, existingRows.Concat([application]).ToArray(), cancellationToken) |
| 794 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: existingRows.Concat([application]).ToArray() |
| 794 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: existingRows.Concat([application]) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `WriteApplyHistory` · L797–824

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:797–824](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L797-L824)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.ReviewOffset.CReviewOffsetFile.WriteApplyHistory(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| historyPath | string | None | False /  |
| rows | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION> | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:508–508](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L508-L508) | WriteApplyHistory | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:517–517](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L517-L517) | WriteApplyHistory | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:556–556](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L556-L556) | WriteApplyHistory | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:794–794](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L794-L794) | WriteApplyHistory | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 802 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 803 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |
| 804 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 805 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 806 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 806 | Guid.NewGuid | resolved | System.Guid System.Guid.NewGuid() |
| 809 | CCsvParser.Write | resolved | void Drilling.File.Parser.CCsvParser.Write(string, System.Collections.Generic.IReadOnlyList<string>, System.Collections.Generic.IEnumerable<System.Collections.Generic.IReadOnlyDictionary<string, string>>) · Drilling.File/Parser/CCsvParser.cs:58 |
| 812 | rows.OrderBy(row => row.AppliedAt).Select | resolved | System.Collections.Generic.IEnumerable<System.Collections.Generic.IReadOnlyDictionary<string, string>> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>.Select<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION, System.Collections.Generic.IReadOnlyDictionary<string, string>>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION, System.Collections.Generic.IReadOnlyDictionary<string, string>>) |
| 812 | rows.OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>.OrderBy<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION, System.DateTimeOffset>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION, System.DateTimeOffset>) |
| 813 | cancellationToken.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 814 | System.IO.File.Move | resolved | void System.IO.File.Move(string, string, bool) |
| 815 | UpdateApplyHistoryCache | resolved | void Drilling.File.ReviewOffset.CReviewOffsetFile.UpdateApplyHistoryCache(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:826 |
| 815 | rows.ToArray | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>.ToArray<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>() |
| 819 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 821 | System.IO.File.Delete | resolved | void System.IO.File.Delete(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 802 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 803 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(historyPath) |
| 803 | local-declaration | 지역 변수를 선언합니다: var directory = Path.GetDirectoryName(historyPath) ?? throw new InvalidOperationException("Review Offset 적용 이력 경로가 올바르지 않습니다."); |
| 803 | variable-initializer | 변수의 초기값을 지정합니다: directory = Path.GetDirectoryName(historyPath) ?? throw new InvalidOperationException("Review Offset 적용 이력 경로가 올바르지 않습니다.") |
| 804 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Review Offset 적용 이력 경로가 올바르지 않습니다.") |
| 804 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Review Offset 적용 이력 경로가 올바르지 않습니다.") |
| 805 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(directory) |
| 806 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory, $".{Guid.NewGuid():N}.tmp") |
| 806 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid() |
| 806 | local-declaration | 지역 변수를 선언합니다: var temporary = Path.Combine(directory, $".{Guid.NewGuid():N}.tmp"); |
| 806 | variable-initializer | 변수의 초기값을 지정합니다: temporary = Path.Combine(directory, $".{Guid.NewGuid():N}.tmp") |
| 807 | try | 예외 처리 범위입니다: try |
| 809 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.Write( temporary, ApplyHistoryHeaders, rows.OrderBy(row => row.AppliedAt).Select(ToApplyHistoryCsvRow)) |
| 812 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.OrderBy(row => row.AppliedAt).Select(ToApplyHistoryCsvRow) |
| 812 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.OrderBy(row => row.AppliedAt) |
| 813 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellationToken.ThrowIfCancellationRequested() |
| 814 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Move(temporary, historyPath, overwrite: true) |
| 815 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateApplyHistoryCache(historyPath, rows.ToArray()) |
| 815 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.ToArray() |
| 817 | finally | 종료 정리 구간입니다: finally |
| 819 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(temporary) |
| 819 | if | 조건에 따라 분기합니다: if (System.IO.File.Exists(temporary)) |
| 821 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Delete(temporary) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["WriteApplyHistory"]
 N0["L807 try"]
 M -->|포함| N0
 N1["L817 finally"]
 N0 -->|포함| N1
 N2["L819 if"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateApplyHistoryCache` · L826–847

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:826–847](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L826-L847)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.File.ReviewOffset.CReviewOffsetFile.UpdateApplyHistoryCache(string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| historyPath | string | None | False /  |
| rows | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:780–780](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L780-L780) | UpdateApplyHistoryCache | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:815–815](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L815-L815) | UpdateApplyHistoryCache | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 830 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 833 | new FileInfo | resolved | System.IO.FileInfo.FileInfo(string) |
| 834 | fileInfo.Refresh | resolved | void System.IO.FileSystemInfo.Refresh() |
| 835 | new | resolved | Drilling.File.ReviewOffset.CReviewOffsetFile.ST_APPLY_HISTORY_CACHE.ST_APPLY_HISTORY_CACHE(long, System.DateTime, string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION>) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:58 |
| 838 | FileDigest | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.FileDigest(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:638 |
| 845 | _applyHistoryCache.Remove | resolved | bool System.Collections.Generic.Dictionary<string, Drilling.File.ReviewOffset.CReviewOffsetFile.ST_APPLY_HISTORY_CACHE>.Remove(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 830 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(historyPath) |
| 830 | local-declaration | 지역 변수를 선언합니다: var fullPath = Path.GetFullPath(historyPath); |
| 830 | variable-initializer | 변수의 초기값을 지정합니다: fullPath = Path.GetFullPath(historyPath) |
| 831 | try | 예외 처리 범위입니다: try |
| 833 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FileInfo(fullPath) |
| 833 | local-declaration | 지역 변수를 선언합니다: var fileInfo = new FileInfo(fullPath); |
| 833 | variable-initializer | 변수의 초기값을 지정합니다: fileInfo = new FileInfo(fullPath) |
| 834 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fileInfo.Refresh() |
| 835 | assignment | 값을 대상에 대입합니다: _applyHistoryCache[fullPath] = new( fileInfo.Length, fileInfo.LastWriteTimeUtc, FileDigest(fullPath), rows) |
| 835 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new( fileInfo.Length, fileInfo.LastWriteTimeUtc, FileDigest(fullPath), rows) |
| 838 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FileDigest(fullPath) |
| 841 | catch | 지정 예외를 처리합니다: catch  |
| 845 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _applyHistoryCache.Remove(fullPath) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateApplyHistoryCache"]
 N0["L831 try"]
 M -->|포함| N0
 N1["L841 catch"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ToApplyHistoryCsvRow` · L849–858

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:849–858](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L849-L858)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<string, string> Drilling.File.ReviewOffset.CReviewOffsetFile.ToApplyHistoryCsvRow(Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<string, string> |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| row | Drilling.Common.Review.ST_REVIEW_OFFSET_SOURCE_APPLICATION | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 852 | new Dictionary<string, string> | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 856 | row.AppliedAt.ToString | resolved | string System.DateTimeOffset.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 852 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, string>(StringComparer.OrdinalIgnoreCase) { ["SOURCE_RESULT_FILE"] = row.SourceResultFile, ["OFFSET_FILE"] = row.OffsetFile, ["APPLIED_AT"] = row.AppliedAt.ToString("O", CultureInfo.InvariantCultur… |
| 852 | return | 호출자에게 값 또는 제어를 반환합니다: return new Dictionary<string, string>(StringComparer.OrdinalIgnoreCase) { ["SOURCE_RESULT_FILE"] = row.SourceResultFile, ["OFFSET_FILE"] = row.OffsetFile, ["APPLIED_AT"] = row.AppliedAt.ToString("O", CultureInfo.InvariantCulture)  |
| 854 | assignment | 값을 대상에 대입합니다: ["SOURCE_RESULT_FILE"] = row.SourceResultFile |
| 855 | assignment | 값을 대상에 대입합니다: ["OFFSET_FILE"] = row.OffsetFile |
| 856 | assignment | 값을 대상에 대입합니다: ["APPLIED_AT"] = row.AppliedAt.ToString("O", CultureInfo.InvariantCulture) |
| 856 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.AppliedAt.ToString("O", CultureInfo.InvariantCulture) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetApplyHistoryPath` · L860–870

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:860–870](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L860-L870)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.ReviewOffset.CReviewOffsetFile.GetApplyHistoryPath(string, System.DateTimeOffset) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipeId | string | None | False /  |
| appliedAt | System.DateTimeOffset | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:248–248](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L248-L248) | GetApplyHistoryPath | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:342–342](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L342-L342) | GetApplyHistoryPath | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:496–496](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L496-L496) | GetApplyHistoryPath | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 862 | appliedAt.ToLocalTime | resolved | System.DateTimeOffset System.DateTimeOffset.ToLocalTime() |
| 863 | Path.Combine | resolved | string System.IO.Path.Combine(params System.ReadOnlySpan<string>) |
| 864 | GetRecipeOffsetDirectory | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.GetRecipeOffsetDirectory(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:996 |
| 866 | local.Year.ToString | resolved | string int.ToString(string?, System.IFormatProvider?) |
| 867 | local.Month.ToString | resolved | string int.ToString(string?, System.IFormatProvider?) |
| 868 | local.Day.ToString | resolved | string int.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 862 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: appliedAt.ToLocalTime() |
| 862 | local-declaration | 지역 변수를 선언합니다: var local = appliedAt.ToLocalTime(); |
| 862 | variable-initializer | 변수의 초기값을 지정합니다: local = appliedAt.ToLocalTime() |
| 863 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine( GetRecipeOffsetDirectory(recipeId), ApplyHistoryDirectoryName, local.Year.ToString("0000", CultureInfo.InvariantCulture), local.Month.ToString("00", CultureInfo.InvariantCulture), local.Day.ToString("00", C… |
| 863 | return | 호출자에게 값 또는 제어를 반환합니다: return Path.Combine( GetRecipeOffsetDirectory(recipeId), ApplyHistoryDirectoryName, local.Year.ToString("0000", CultureInfo.InvariantCulture), local.Month.ToString("00", CultureInfo.InvariantCulture), local.Day.ToString("00", Cult |
| 864 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetRecipeOffsetDirectory(recipeId) |
| 866 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: local.Year.ToString("0000", CultureInfo.InvariantCulture) |
| 867 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: local.Month.ToString("00", CultureInfo.InvariantCulture) |
| 868 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: local.Day.ToString("00", CultureInfo.InvariantCulture) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NormalizeSourceIdentity` · L872–897

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:872–897](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L872-L897)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.ReviewOffset.CReviewOffsetFile.NormalizeSourceIdentity(string, bool) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sourceResultFile | string | None | False /  |
| requireExistingFile | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:192–192](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L192-L192) | NormalizeSourceIdentity | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:230–230](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L230-L230) | NormalizeSourceIdentity | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:300–300](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L300-L300) | NormalizeSourceIdentity | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:335–335](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L335-L335) | NormalizeSourceIdentity | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 874 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 876 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 879 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 879 | sourceResultFile.Trim | resolved | string string.Trim() |
| 880 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 882 | new FileNotFoundException | resolved | System.IO.FileNotFoundException.FileNotFoundException(string?, string?) |
| 887 | Path.GetRelativePath | resolved | string System.IO.Path.GetRelativePath(string, string) |
| 888 | Path.IsPathRooted | resolved | bool System.IO.Path.IsPathRooted(string?) |
| 889 | relativePath.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 890 | relativePath.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 891 | relativePath.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 893 | relativePath.Replace | resolved | string string.Replace(char, char) |
| 896 | fullPath.Replace | resolved | string string.Replace(char, char) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 874 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(sourceResultFile) |
| 874 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(sourceResultFile)) |
| 876 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("Review Offset 적용 출처 파일이 비어 있습니다.") |
| 876 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("Review Offset 적용 출처 파일이 비어 있습니다."); |
| 879 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(sourceResultFile.Trim()) |
| 879 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: sourceResultFile.Trim() |
| 879 | local-declaration | 지역 변수를 선언합니다: var fullPath = Path.GetFullPath(sourceResultFile.Trim()); |
| 879 | variable-initializer | 변수의 초기값을 지정합니다: fullPath = Path.GetFullPath(sourceResultFile.Trim()) |
| 880 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(fullPath) |
| 880 | if | 조건에 따라 분기합니다: if (requireExistingFile && !System.IO.File.Exists(fullPath)) |
| 882 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FileNotFoundException( "Review Offset 적용 출처 파일을 찾을 수 없습니다.", fullPath) |
| 882 | throw | 예외를 발생/전달합니다: throw new FileNotFoundException( "Review Offset 적용 출처 파일을 찾을 수 없습니다.", fullPath); |
| 887 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetRelativePath(_applicationRoot, fullPath) |
| 887 | local-declaration | 지역 변수를 선언합니다: var relativePath = Path.GetRelativePath(_applicationRoot, fullPath); |
| 887 | variable-initializer | 변수의 초기값을 지정합니다: relativePath = Path.GetRelativePath(_applicationRoot, fullPath) |
| 888 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.IsPathRooted(relativePath) |
| 888 | if | 조건에 따라 분기합니다: if (!Path.IsPathRooted(relativePath) && !relativePath.Equals("..", StringComparison.Ordinal) && !relativePath.StartsWith($"..{Path.DirectorySeparatorChar}", StringComparison.Ordinal) && !relativePath.StartsWith($"..{Path.Alt…) |
| 889 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: relativePath.Equals("..", StringComparison.Ordinal) |
| 890 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: relativePath.StartsWith($"..{Path.DirectorySeparatorChar}", StringComparison.Ordinal) |
| 891 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: relativePath.StartsWith($"..{Path.AltDirectorySeparatorChar}", StringComparison.Ordinal) |
| 893 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: relativePath.Replace('\\', '/') |
| 893 | return | 호출자에게 값 또는 제어를 반환합니다: return relativePath.Replace('\\', '/'); |
| 896 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fullPath.Replace('\\', '/') |
| 896 | return | 호출자에게 값 또는 제어를 반환합니다: return fullPath.Replace('\\', '/'); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["NormalizeSourceIdentity"]
 N0["L874 if"]
 M -->|포함| N0
 N1["L880 if"]
 M -->|포함| N1
 N2["L888 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NormalizeStoredSourceIdentity` · L899–905

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:899–905](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L899-L905)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.ReviewOffset.CReviewOffsetFile.NormalizeStoredSourceIdentity(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sourceResultFile | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:740–744](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L740-L744) | NormalizeStoredSourceIdentity | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 901 | sourceResultFile.Trim().Replace | resolved | string string.Replace(char, char) |
| 901 | sourceResultFile.Trim | resolved | string string.Trim() |
| 902 | Path.IsPathRooted | resolved | bool System.IO.Path.IsPathRooted(string?) |
| 903 | Path.GetFullPath(normalized).Replace | resolved | string string.Replace(char, char) |
| 903 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 901 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: sourceResultFile.Trim().Replace('\\', '/') |
| 901 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: sourceResultFile.Trim() |
| 901 | local-declaration | 지역 변수를 선언합니다: var normalized = sourceResultFile.Trim().Replace('\\', '/'); |
| 901 | variable-initializer | 변수의 초기값을 지정합니다: normalized = sourceResultFile.Trim().Replace('\\', '/') |
| 902 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.IsPathRooted(normalized) |
| 902 | conditional-expression | 조건에 따라 결과식을 선택합니다: Path.IsPathRooted(normalized) ? Path.GetFullPath(normalized).Replace('\\', '/') : normalized |
| 902 | return | 호출자에게 값 또는 제어를 반환합니다: return Path.IsPathRooted(normalized) ? Path.GetFullPath(normalized).Replace('\\', '/') : normalized; |
| 903 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(normalized).Replace('\\', '/') |
| 903 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(normalized) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RequireRecipeId` · L907–916

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:907–916](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L907-L916)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.ReviewOffset.CReviewOffsetFile.RequireRecipeId(string, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipeId | string | None | False /  |
| operation | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:191–191](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L191-L191) | RequireRecipeId | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:228–228](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L228-L228) | RequireRecipeId | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:299–299](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L299-L299) | RequireRecipeId | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:323–323](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L323-L323) | RequireRecipeId | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:366–366](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L366-L366) | RequireRecipeId | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 909 | NormalizeRecipeId | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.NormalizeRecipeId(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1085 |
| 910 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 912 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 909 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeRecipeId(recipeId) |
| 909 | local-declaration | 지역 변수를 선언합니다: var normalized = NormalizeRecipeId(recipeId); |
| 909 | variable-initializer | 변수의 초기값을 지정합니다: normalized = NormalizeRecipeId(recipeId) |
| 910 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(normalized) |
| 910 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(normalized)) |
| 912 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"{operation} 실패. Recipe ID가 비어 있습니다.") |
| 912 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"{operation} 실패. Recipe ID가 비어 있습니다."); |
| 915 | return | 호출자에게 값 또는 제어를 반환합니다: return normalized; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RequireRecipeId"]
 N0["L910 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateArchivePath` · L918–929

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:918–929](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L918-L929)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.ReviewOffset.CReviewOffsetFile.CreateArchivePath(string, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| rollbackDirectory | string | None | False /  |
| fileName | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:495–495](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L495-L495) | CreateArchivePath | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 920 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 921 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 926 | Path.GetFileNameWithoutExtension | resolved | string? System.IO.Path.GetFileNameWithoutExtension(string?) |
| 927 | Path.GetExtension | resolved | string? System.IO.Path.GetExtension(string?) |
| 928 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 928 | Guid.NewGuid | resolved | System.Guid System.Guid.NewGuid() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 920 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(rollbackDirectory, fileName) |
| 920 | local-declaration | 지역 변수를 선언합니다: var path = Path.Combine(rollbackDirectory, fileName); |
| 920 | variable-initializer | 변수의 초기값을 지정합니다: path = Path.Combine(rollbackDirectory, fileName) |
| 921 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(path) |
| 921 | if | 조건에 따라 분기합니다: if (!System.IO.File.Exists(path)) |
| 923 | return | 호출자에게 값 또는 제어를 반환합니다: return path; |
| 926 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileNameWithoutExtension(fileName) |
| 926 | local-declaration | 지역 변수를 선언합니다: var name = Path.GetFileNameWithoutExtension(fileName); |
| 926 | variable-initializer | 변수의 초기값을 지정합니다: name = Path.GetFileNameWithoutExtension(fileName) |
| 927 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetExtension(fileName) |
| 927 | local-declaration | 지역 변수를 선언합니다: var extension = Path.GetExtension(fileName); |
| 927 | variable-initializer | 변수의 초기값을 지정합니다: extension = Path.GetExtension(fileName) |
| 928 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(rollbackDirectory, $"{name}_{DateTimeOffset.Now:yyyyMMdd_HHmmss_fff}_{Guid.NewGuid():N}{extension}") |
| 928 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid() |
| 928 | return | 호출자에게 값 또는 제어를 반환합니다: return Path.Combine(rollbackDirectory, $"{name}_{DateTimeOffset.Now:yyyyMMdd_HHmmss_fff}_{Guid.NewGuid():N}{extension}"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CreateArchivePath"]
 N0["L921 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadSnapshotFile` · L933–940

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:933–940](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L933-L940)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Drilling.File.ReviewOffset.CReviewOffsetFile.ReadSnapshotFile(string, string, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

원본 XML 주석:

````xml
/// <summary>Read an existing Review CSV without selecting or publishing an active version.
    /// The CSV has no Recipe identity; recipeId is the caller's explicitly confirmed model context.</summary>
````

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipeId | string | None | False /  |
| path | string | None | False /  |
| token | System.Threading.CancellationToken | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionBackend.cs:1328–1328](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CManualInspectionBackend.cs#L1328-L1328) | Drilling.File.ReviewOffset.CReviewOffsetFile.ReadSnapshotFile | False |
| [tests/ManualInspection/BackendReadHarness/OffsetCsvTransferCases.cs:32–32](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/OffsetCsvTransferCases.cs#L32-L32) | CReviewOffsetFile.ReadSnapshotFile | False |
| [tests/ManualInspection/BackendReadHarness/OffsetCsvTransferCases.cs:179–179](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/OffsetCsvTransferCases.cs#L179-L179) | CReviewOffsetFile.ReadSnapshotFile | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 935 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 935 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 936 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 937 | Path.GetExtension(full).Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 937 | Path.GetExtension | resolved | string? System.IO.Path.GetExtension(string?) |
| 938 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 939 | Load | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Drilling.File.ReviewOffset.CReviewOffsetFile.Load(string, string, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:944 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 935 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(recipeId) |
| 935 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("Review CSV의 현재 모델을 확인하세요.") |
| 935 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(recipeId)) |
| 935 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("Review CSV의 현재 모델을 확인하세요."); |
| 936 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(path) |
| 936 | local-declaration | 지역 변수를 선언합니다: var full = Path.GetFullPath(path); |
| 936 | variable-initializer | 변수의 초기값을 지정합니다: full = Path.GetFullPath(path) |
| 937 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetExtension(full).Equals(".csv", StringComparison.OrdinalIgnoreCase) |
| 937 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetExtension(full) |
| 937 | if | 조건에 따라 분기합니다: if (!Path.GetExtension(full).Equals(".csv", StringComparison.OrdinalIgnoreCase)) |
| 938 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("Review Offset CSV 파일을 선택하세요.") |
| 938 | throw | 예외를 발생/전달합니다: throw new InvalidDataException("Review Offset CSV 파일을 선택하세요."); |
| 939 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Load(recipeId, full, token) |
| 939 | return | 호출자에게 값 또는 제어를 반환합니다: return Load(recipeId, full, token); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadSnapshotFile"]
 N0["L935 if"]
 M -->|포함| N0
 N1["L937 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lastParsed` · L942–942

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:942–942](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L942-L942)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA? Drilling.File.ReviewOffset.CReviewOffsetFile._lastParsed |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA? |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Load` · L944–994

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:944–994](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L944-L994)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Drilling.File.ReviewOffset.CReviewOffsetFile.Load(string, string, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipeId | string | None | False /  |
| path | string | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:104–104](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L104-L104) | Load | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:151–151](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L151-L151) | Load | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:488–488](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L488-L488) | Load | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:490–490](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L490-L490) | Load | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:939–939](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L939-L939) | Load | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 950 | OpenStableRead | resolved | System.IO.FileStream Drilling.File.ReviewOffset.CReviewOffsetFile.OpenStableRead(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:636 |
| 951 | Digest | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.Digest(System.IO.Stream) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:637 |
| 952 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 953 | new FileInfo | resolved | System.IO.FileInfo.FileInfo(string) |
| 954 | TryParseSavedAt | resolved | System.DateTimeOffset? Drilling.File.ReviewOffset.CReviewOffsetFile.TryParseSavedAt(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1066 |
| 956 | Volatile.Read | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA? System.Threading.Volatile.Read<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA?>(ref readonly Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA?) |
| 958 | cached.SavedAt.EqualsExact | resolved | bool System.DateTimeOffset.EqualsExact(System.DateTimeOffset) |
| 960 | new CCsvParser.CsvCursor | resolved | Drilling.File.Parser.CCsvParser.CsvCursor.CsvCursor(string, string, System.Collections.Generic.IEnumerable<System.Collections.Generic.IEnumerable<string>>) · Drilling.File/Parser/CCsvParser.cs:351 |
| 961 | new OffsetColumns | resolved | Drilling.File.ReviewOffset.CReviewOffsetFile.OffsetColumns.OffsetColumns(Drilling.File.Parser.CCsvParser.CsvCursor) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1001 |
| 963 | new List<int> | resolved | System.Collections.Generic.List<int>.List() |
| 964 | new List<ST_REVIEW_OFFSET_ROW> | resolved | System.Collections.Generic.List<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.List() |
| 966 | csv.Read | resolved | bool Drilling.File.Parser.CCsvParser.CsvCursor.Read() · Drilling.File/Parser/CCsvParser.cs:385 |
| 968 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 974 | parsed.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.Add(Drilling.Common.Review.ST_REVIEW_OFFSET_ROW) |
| 974 | ToOffsetRow | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW Drilling.File.ReviewOffset.CReviewOffsetFile.ToOffsetRow(Drilling.File.Parser.CCsvParser.CsvCursor, Drilling.File.ReviewOffset.CReviewOffsetFile.OffsetColumns, System.DateTimeOffset) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1012 |
| 975 | lineNumbers.Add | resolved | void System.Collections.Generic.List<int>.Add(int) |
| 979 | new CReviewOffsetValidationException | resolved | Drilling.Common.Recipe.CReviewOffsetValidationException.CReviewOffsetValidationException(string, int, string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1322 |
| 983 | CReviewOffsetData.FreezeRows | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> Drilling.Common.Recipe.CReviewOffsetData.FreezeRows(System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>, string, System.Collections.Generic.IReadOnlyList<int>?, System.Threading.CancellationToken) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1218 |
| 984 | new ST_REVIEW_OFFSET_FILE_DATA | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 990 | Volatile.Write | resolved | void System.Threading.Volatile.Write<Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA?>(ref Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA?, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA?) |
| 993 | new CReviewOffsetValidationException | resolved | Drilling.Common.Recipe.CReviewOffsetValidationException.CReviewOffsetValidationException(string, int, string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1322 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 946 | try | 예외 처리 범위입니다: try |
| 950 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenStableRead(path) |
| 950 | using-declaration | 정리할 자원을 선언합니다: using var immutable = OpenStableRead(path); |
| 950 | variable-initializer | 변수의 초기값을 지정합니다: immutable = OpenStableRead(path) |
| 951 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Digest(immutable) |
| 951 | local-declaration | 지역 변수를 선언합니다: var contentSha256 = Digest(immutable); |
| 951 | variable-initializer | 변수의 초기값을 지정합니다: contentSha256 = Digest(immutable) |
| 952 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 953 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FileInfo(path) |
| 953 | local-declaration | 지역 변수를 선언합니다: var fileInfo = new FileInfo(path); |
| 953 | variable-initializer | 변수의 초기값을 지정합니다: fileInfo = new FileInfo(path) |
| 954 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryParseSavedAt(fileInfo.Name) |
| 954 | local-declaration | 지역 변수를 선언합니다: var savedAt = TryParseSavedAt(fileInfo.Name) ?? fileInfo.LastWriteTime; |
| 954 | variable-initializer | 변수의 초기값을 지정합니다: savedAt = TryParseSavedAt(fileInfo.Name) ?? fileInfo.LastWriteTime |
| 956 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Read(ref _lastParsed) |
| 956 | local-declaration | 지역 변수를 선언합니다: var cached = Volatile.Read(ref _lastParsed); |
| 956 | variable-initializer | 변수의 초기값을 지정합니다: cached = Volatile.Read(ref _lastParsed) |
| 957 | if | 조건에 따라 분기합니다: if (cached is not null && cached.FilePath == fileInfo.FullName && cached.RecipeId == recipeId && cached.SavedAt.EqualsExact(savedAt) && cached.ContentSha256 == contentSha256) |
| 958 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cached.SavedAt.EqualsExact(savedAt) |
| 959 | return | 호출자에게 값 또는 제어를 반환합니다: return cached; |
| 960 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CCsvParser.CsvCursor(path, "Review Offset", RequiredHeaderGroups) |
| 960 | local-declaration | 지역 변수를 선언합니다: var csv = new CCsvParser.CsvCursor(path, "Review Offset", RequiredHeaderGroups); |
| 960 | variable-initializer | 변수의 초기값을 지정합니다: csv = new CCsvParser.CsvCursor(path, "Review Offset", RequiredHeaderGroups) |
| 961 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new OffsetColumns(csv) |
| 961 | local-declaration | 지역 변수를 선언합니다: var columns = new OffsetColumns(csv); |
| 961 | variable-initializer | 변수의 초기값을 지정합니다: columns = new OffsetColumns(csv) |
| 962 | local-declaration | 지역 변수를 선언합니다: var hasMeasurementState = columns.State >= 0; |
| 962 | variable-initializer | 변수의 초기값을 지정합니다: hasMeasurementState = columns.State >= 0 |
| 963 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<int>() |
| 963 | local-declaration | 지역 변수를 선언합니다: var lineNumbers = new List<int>(); |
| 963 | variable-initializer | 변수의 초기값을 지정합니다: lineNumbers = new List<int>() |
| 964 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<ST_REVIEW_OFFSET_ROW>() |
| 964 | local-declaration | 지역 변수를 선언합니다: var parsed = new List<ST_REVIEW_OFFSET_ROW>(); |
| 964 | variable-initializer | 변수의 초기값을 지정합니다: parsed = new List<ST_REVIEW_OFFSET_ROW>() |
| 965 | local-declaration | 지역 변수를 선언합니다: CReviewOffsetValidationException? invalid = null; |
| 965 | variable-initializer | 변수의 초기값을 지정합니다: invalid = null |
| 966 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: csv.Read() |
| 966 | while | 조건을 먼저 확인하며 반복합니다: while (csv.Read()) |
| 968 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 971 | continue | 다음 반복으로 진행합니다: continue; |
| 971 | if | 조건에 따라 분기합니다: if (invalid is not null) |
| 972 | try | 예외 처리 범위입니다: try |
| 974 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parsed.Add(ToOffsetRow(csv, columns, savedAt)) |
| 974 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToOffsetRow(csv, columns, savedAt) |
| 975 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lineNumbers.Add(csv.LineNumber) |
| 977 | catch | 지정 예외를 처리합니다: catch (InvalidDataException error) |
| 979 | assignment | 값을 대상에 대입합니다: invalid = new CReviewOffsetValidationException(path, csv.LineNumber, error.Message) |
| 979 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CReviewOffsetValidationException(path, csv.LineNumber, error.Message) |
| 982 | if | 조건에 따라 분기합니다: if (invalid is not null) |
| 982 | throw | 예외를 발생/전달합니다: throw invalid; |
| 983 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.FreezeRows(parsed, path, lineNumbers, token) |
| 983 | local-declaration | 지역 변수를 선언합니다: var rows = CReviewOffsetData.FreezeRows(parsed, path, lineNumbers, token); |
| 983 | variable-initializer | 변수의 초기값을 지정합니다: rows = CReviewOffsetData.FreezeRows(parsed, path, lineNumbers, token) |
| 984 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_REVIEW_OFFSET_FILE_DATA( recipeId, fileInfo.FullName, fileInfo.Name, savedAt, rows) { ContentSha256 = contentSha256, HasMeasurementStateMetadata = hasMeasurementState } |
| 984 | local-declaration | 지역 변수를 선언합니다: var result = new ST_REVIEW_OFFSET_FILE_DATA( recipeId, fileInfo.FullName, fileInfo.Name, savedAt, rows) { ContentSha256 = contentSha256, HasMeasurementStateMetadata = hasMeasurementState }; |
| 984 | variable-initializer | 변수의 초기값을 지정합니다: result = new ST_REVIEW_OFFSET_FILE_DATA( recipeId, fileInfo.FullName, fileInfo.Name, savedAt, rows) { ContentSha256 = contentSha256, HasMeasurementStateMetadata = hasMeasurementState } |
| 989 | assignment | 값을 대상에 대입합니다: ContentSha256 = contentSha256 |
| 989 | assignment | 값을 대상에 대입합니다: HasMeasurementStateMetadata = hasMeasurementState |
| 990 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Write(ref _lastParsed, result) |
| 991 | return | 호출자에게 값 또는 제어를 반환합니다: return result; |
| 993 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CReviewOffsetValidationException(path, 0, error.Message) |
| 993 | catch | 지정 예외를 처리합니다: catch (InvalidDataException error) |
| 993 | throw | 예외를 발생/전달합니다: throw new CReviewOffsetValidationException(path, 0, error.Message); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Load"]
 N0["L946 try"]
 M -->|포함| N0
 N1["L957 if"]
 N0 -->|포함| N1
 N2["L966 while"]
 N0 -->|포함| N2
 N3["L971 if"]
 N2 -->|포함| N3
 N4["L972 try"]
 N2 -->|포함| N4
 N5["L977 catch"]
 N4 -->|포함| N5
 N6["L982 if"]
 N0 -->|포함| N6
 N7["L993 catch"]
 N0 -->|포함| N7
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetRecipeOffsetDirectory` · L996–999

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:996–999](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L996-L999)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.ReviewOffset.CReviewOffsetFile.GetRecipeOffsetDirectory(string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipeId | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:85–85](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L85-L85) | GetRecipeOffsetDirectory | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:139–139](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L139-L139) | GetRecipeOffsetDirectory | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:303–303](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L303-L303) | GetRecipeOffsetDirectory | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:412–412](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L412-L412) | GetRecipeOffsetDirectory | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:470–470](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L470-L470) | GetRecipeOffsetDirectory | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:622–622](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L622-L622) | GetRecipeOffsetDirectory | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:653–653](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L653-L653) | GetRecipeOffsetDirectory | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:864–864](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L864-L864) | GetRecipeOffsetDirectory | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 998 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 998 | SanitizeFileName | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.SanitizeFileName(string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1095 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 998 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_recipeRoot, $"{SanitizeFileName(recipeId)}_reviewoffset") |
| 998 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SanitizeFileName(recipeId) |
| 998 | return | 호출자에게 값 또는 제어를 반환합니다: return Path.Combine(_recipeRoot, $"{SanitizeFileName(recipeId)}_reviewoffset"); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Cell` · L1003–1003

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1003–1003](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L1003-L1003)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.File.ReviewOffset.CReviewOffsetFile.OffsetColumns.Cell |
| 접근/수식자 | Public / public, readonly |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:46713:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1003 | csv.Column | resolved | int Drilling.File.Parser.CCsvParser.CsvCursor.Column(string) · Drilling.File/Parser/CCsvParser.cs:366 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1003 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: csv.Column("CELLID") |
| 1003 | variable-initializer | 변수의 초기값을 지정합니다: Cell = csv.Column("CELLID") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Shot` · L1004–1004

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1004–1004](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L1004-L1004)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.File.ReviewOffset.CReviewOffsetFile.OffsetColumns.Shot |
| 접근/수식자 | Public / public, readonly |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:46713:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1004 | csv.Column | resolved | int Drilling.File.Parser.CCsvParser.CsvCursor.Column(string) · Drilling.File/Parser/CCsvParser.cs:366 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1004 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: csv.Column("SHOTID") |
| 1004 | variable-initializer | 변수의 초기값을 지정합니다: Shot = csv.Column("SHOTID") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `X` · L1005–1005

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1005–1005](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L1005-L1005)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.File.ReviewOffset.CReviewOffsetFile.OffsetColumns.X |
| 접근/수식자 | Public / public, readonly |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:46713:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1005 | csv.Column | resolved | int Drilling.File.Parser.CCsvParser.CsvCursor.Column(string) · Drilling.File/Parser/CCsvParser.cs:366 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1005 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: csv.Column("REVIEWOFFSETX") |
| 1005 | variable-initializer | 변수의 초기값을 지정합니다: X = csv.Column("REVIEWOFFSETX") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Y` · L1006–1006

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1006–1006](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L1006-L1006)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.File.ReviewOffset.CReviewOffsetFile.OffsetColumns.Y |
| 접근/수식자 | Public / public, readonly |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:46713:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1006 | csv.Column | resolved | int Drilling.File.Parser.CCsvParser.CsvCursor.Column(string) · Drilling.File/Parser/CCsvParser.cs:366 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1006 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: csv.Column("REVIEWOFFSETY") |
| 1006 | variable-initializer | 변수의 초기값을 지정합니다: Y = csv.Column("REVIEWOFFSETY") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Space` · L1007–1007

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1007–1007](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L1007-L1007)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.File.ReviewOffset.CReviewOffsetFile.OffsetColumns.Space |
| 접근/수식자 | Public / public, readonly |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:46713:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1007 | csv.Column | resolved | int Drilling.File.Parser.CCsvParser.CsvCursor.Column(string) · Drilling.File/Parser/CCsvParser.cs:366 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1007 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: csv.Column("COORDINATE_SPACE") |
| 1007 | variable-initializer | 변수의 초기값을 지정합니다: Space = csv.Column("COORDINATE_SPACE") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `State` · L1008–1008

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1008–1008](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L1008-L1008)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.File.ReviewOffset.CReviewOffsetFile.OffsetColumns.State |
| 접근/수식자 | Public / public, readonly |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:46713:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1008 | csv.Column | resolved | int Drilling.File.Parser.CCsvParser.CsvCursor.Column(string) · Drilling.File/Parser/CCsvParser.cs:366 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1008 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: csv.Column("MEASUREMENT_STATE") |
| 1008 | variable-initializer | 변수의 초기값을 지정합니다: State = csv.Column("MEASUREMENT_STATE") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `InitializedAt` · L1009–1009

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1009–1009](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L1009-L1009)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.File.ReviewOffset.CReviewOffsetFile.OffsetColumns.InitializedAt |
| 접근/수식자 | Public / public, readonly |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:46713:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1009 | csv.Column | resolved | int Drilling.File.Parser.CCsvParser.CsvCursor.Column(string) · Drilling.File/Parser/CCsvParser.cs:366 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1009 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: csv.Column("MEASUREMENT_INITIALIZED_AT") |
| 1009 | variable-initializer | 변수의 초기값을 지정합니다: InitializedAt = csv.Column("MEASUREMENT_INITIALIZED_AT") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ToOffsetRow` · L1012–1050

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1012–1050](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L1012-L1050)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW Drilling.File.ReviewOffset.CReviewOffsetFile.ToOffsetRow(Drilling.File.Parser.CCsvParser.CsvCursor, Drilling.File.ReviewOffset.CReviewOffsetFile.OffsetColumns, System.DateTimeOffset) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| row | Drilling.File.Parser.CCsvParser.CsvCursor | None | False /  |
| columns | Drilling.File.ReviewOffset.CReviewOffsetFile.OffsetColumns | None | False /  |
| savedAt | System.DateTimeOffset | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:974–974](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L974-L974) | ToOffsetRow | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1016 | CCsvParser.ReadRequiredInt | resolved | int Drilling.File.Parser.CCsvParser.ReadRequiredInt(string, string, int, string, bool) · Drilling.File/Parser/CCsvParser.cs:208 |
| 1016 | row.Field(columns.Cell).ToString | resolved · 동적 구현 선택 가능 | string System.ReadOnlySpan<char>.ToString() |
| 1016 | row.Field | resolved | System.ReadOnlySpan<char> Drilling.File.Parser.CCsvParser.CsvCursor.Field(int) · Drilling.File/Parser/CCsvParser.cs:399 |
| 1017 | row.Field(columns.Shot).Trim().ToString().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 1017 | row.Field(columns.Shot).Trim().ToString | resolved · 동적 구현 선택 가능 | string System.ReadOnlySpan<char>.ToString() |
| 1017 | row.Field(columns.Shot).Trim | resolved | System.ReadOnlySpan<char> System.ReadOnlySpan<char>.Trim() |
| 1017 | row.Field | resolved | System.ReadOnlySpan<char> Drilling.File.Parser.CCsvParser.CsvCursor.Field(int) · Drilling.File/Parser/CCsvParser.cs:399 |
| 1019 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1023 | Number | resolved | double Number(System.ReadOnlySpan<char>, string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1020 |
| 1023 | row.Field | resolved | System.ReadOnlySpan<char> Drilling.File.Parser.CCsvParser.CsvCursor.Field(int) · Drilling.File/Parser/CCsvParser.cs:399 |
| 1024 | Number | resolved | double Number(System.ReadOnlySpan<char>, string) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1020 |
| 1024 | row.Field | resolved | System.ReadOnlySpan<char> Drilling.File.Parser.CCsvParser.CsvCursor.Field(int) · Drilling.File/Parser/CCsvParser.cs:399 |
| 1025 | row.Field(columns.Space).Trim | resolved | System.ReadOnlySpan<char> System.ReadOnlySpan<char>.Trim() |
| 1025 | row.Field | resolved | System.ReadOnlySpan<char> Drilling.File.Parser.CCsvParser.CsvCursor.Field(int) · Drilling.File/Parser/CCsvParser.cs:399 |
| 1026 | spaceText.ToString().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 1026 | spaceText.ToString | resolved · 동적 구현 선택 가능 | string System.ReadOnlySpan<char>.ToString() |
| 1028 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1029 | row.Field(columns.State).Trim | resolved | System.ReadOnlySpan<char> System.ReadOnlySpan<char>.Trim() |
| 1029 | row.Field | resolved | System.ReadOnlySpan<char> Drilling.File.Parser.CCsvParser.CsvCursor.Field(int) · Drilling.File/Parser/CCsvParser.cs:399 |
| 1030 | stateText.ToString().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 1030 | stateText.ToString | resolved · 동적 구현 선택 가능 | string System.ReadOnlySpan<char>.ToString() |
| 1032 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1034 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1035 | row.Field(columns.InitializedAt).Trim | resolved | System.ReadOnlySpan<char> System.ReadOnlySpan<char>.Trim() |
| 1035 | row.Field | resolved | System.ReadOnlySpan<char> Drilling.File.Parser.CCsvParser.CsvCursor.Field(int) · Drilling.File/Parser/CCsvParser.cs:399 |
| 1039 | DateTimeOffset.TryParseExact | resolved | bool System.DateTimeOffset.TryParseExact(System.ReadOnlySpan<char>, System.ReadOnlySpan<char>, System.IFormatProvider?, System.Globalization.DateTimeStyles, out System.DateTimeOffset) |
| 1041 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1044 | new ST_REVIEW_OFFSET_ROW | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1015 | local-declaration | 지역 변수를 선언합니다: var rowNo = row.LineNumber; |
| 1015 | variable-initializer | 변수의 초기값을 지정합니다: rowNo = row.LineNumber |
| 1016 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCsvParser.ReadRequiredInt(row.Field(columns.Cell).ToString(), "Review Offset", rowNo, "CELLID") |
| 1016 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.Field(columns.Cell).ToString() |
| 1016 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.Field(columns.Cell) |
| 1016 | local-declaration | 지역 변수를 선언합니다: var cellId = CCsvParser.ReadRequiredInt(row.Field(columns.Cell).ToString(), "Review Offset", rowNo, "CELLID"); |
| 1016 | variable-initializer | 변수의 초기값을 지정합니다: cellId = CCsvParser.ReadRequiredInt(row.Field(columns.Cell).ToString(), "Review Offset", rowNo, "CELLID") |
| 1017 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.Field(columns.Shot).Trim().ToString().ToUpperInvariant() |
| 1017 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.Field(columns.Shot).Trim().ToString() |
| 1017 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.Field(columns.Shot).Trim() |
| 1017 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.Field(columns.Shot) |
| 1017 | local-declaration | 지역 변수를 선언합니다: var shotId = row.Field(columns.Shot).Trim().ToString().ToUpperInvariant(); |
| 1017 | variable-initializer | 변수의 초기값을 지정합니다: shotId = row.Field(columns.Shot).Trim().ToString().ToUpperInvariant() |
| 1018 | if | 조건에 따라 분기합니다: if (shotId.Length == 0) |
| 1019 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"Review Offset validation failed. Row {rowNo} / SHOTID cannot be empty.") |
| 1019 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"Review Offset validation failed. Row {rowNo} / SHOTID cannot be empty."); |
| 1023 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number(row.Field(columns.X), "REVIEWOFFSETX") |
| 1023 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.Field(columns.X) |
| 1023 | local-declaration | 지역 변수를 선언합니다: var offsetX = Number(row.Field(columns.X), "REVIEWOFFSETX"); |
| 1023 | variable-initializer | 변수의 초기값을 지정합니다: offsetX = Number(row.Field(columns.X), "REVIEWOFFSETX") |
| 1024 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number(row.Field(columns.Y), "REVIEWOFFSETY") |
| 1024 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.Field(columns.Y) |
| 1024 | local-declaration | 지역 변수를 선언합니다: var offsetY = Number(row.Field(columns.Y), "REVIEWOFFSETY"); |
| 1024 | variable-initializer | 변수의 초기값을 지정합니다: offsetY = Number(row.Field(columns.Y), "REVIEWOFFSETY") |
| 1025 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.Field(columns.Space).Trim() |
| 1025 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.Field(columns.Space) |
| 1025 | local-declaration | 지역 변수를 선언합니다: var spaceText = row.Field(columns.Space).Trim(); |
| 1025 | variable-initializer | 변수의 초기값을 지정합니다: spaceText = row.Field(columns.Space).Trim() |
| 1026 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: spaceText.ToString().ToUpperInvariant() |
| 1026 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: spaceText.ToString() |
| 1026 | local-declaration | 지역 변수를 선언합니다: var space = spaceText switch { "SCANNER" => "SCANNER", "DESIGN" => "DESIGN", _ => spaceText.ToString().ToUpperInvariant() }; |
| 1026 | switch-expression | 값별 결과식을 선택합니다: spaceText switch { "SCANNER" => "SCANNER", "DESIGN" => "DESIGN", _ => spaceText.ToString().ToUpperInvariant() } |
| 1026 | variable-initializer | 변수의 초기값을 지정합니다: space = spaceText switch { "SCANNER" => "SCANNER", "DESIGN" => "DESIGN", _ => spaceText.ToString().ToUpperInvariant() } |
| 1027 | if | 조건에 따라 분기합니다: if (space is not ("" or "SCANNER" or "DESIGN")) |
| 1028 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"Review Offset row {rowNo}: invalid COORDINATE_SPACE {space}.") |
| 1028 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"Review Offset row {rowNo}: invalid COORDINATE_SPACE {space}."); |
| 1029 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.Field(columns.State).Trim() |
| 1029 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.Field(columns.State) |
| 1029 | local-declaration | 지역 변수를 선언합니다: var stateText = row.Field(columns.State).Trim(); |
| 1029 | variable-initializer | 변수의 초기값을 지정합니다: stateText = row.Field(columns.State).Trim() |
| 1030 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stateText.ToString().ToUpperInvariant() |
| 1030 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stateText.ToString() |
| 1030 | local-declaration | 지역 변수를 선언합니다: var state = stateText switch { "MEASURED" => "MEASURED", "INITIALIZED" => "INITIALIZED", _ => stateText.ToString().ToUpperInvariant() }; |
| 1030 | switch-expression | 값별 결과식을 선택합니다: stateText switch { "MEASURED" => "MEASURED", "INITIALIZED" => "INITIALIZED", _ => stateText.ToString().ToUpperInvariant() } |
| 1030 | variable-initializer | 변수의 초기값을 지정합니다: state = stateText switch { "MEASURED" => "MEASURED", "INITIALIZED" => "INITIALIZED", _ => stateText.ToString().ToUpperInvariant() } |
| 1031 | if | 조건에 따라 분기합니다: if (state is not ("" or "MEASURED" or "INITIALIZED")) |
| 1032 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"Review Offset row {rowNo}: invalid MEASUREMENT_STATE {state}.") |
| 1032 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"Review Offset row {rowNo}: invalid MEASUREMENT_STATE {state}."); |
| 1033 | if | 조건에 따라 분기합니다: if (state == "INITIALIZED" && (offsetX != 0 &#124;&#124; offsetY != 0)) |
| 1034 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"Review Offset row {rowNo}: 초기화된 측정 Offset은 X/Y 모두 0이어야 합니다.") |
| 1034 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"Review Offset row {rowNo}: 초기화된 측정 Offset은 X/Y 모두 0이어야 합니다."); |
| 1035 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.Field(columns.InitializedAt).Trim() |
| 1035 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.Field(columns.InitializedAt) |
| 1035 | local-declaration | 지역 변수를 선언합니다: var initializedAtText = row.Field(columns.InitializedAt).Trim(); |
| 1035 | variable-initializer | 변수의 초기값을 지정합니다: initializedAtText = row.Field(columns.InitializedAt).Trim() |
| 1036 | local-declaration | 지역 변수를 선언합니다: DateTimeOffset? initializedAt = null; |
| 1036 | variable-initializer | 변수의 초기값을 지정합니다: initializedAt = null |
| 1037 | if | 조건에 따라 분기합니다: if (initializedAtText.Length > 0) |
| 1039 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.TryParseExact(initializedAtText, "O", CultureInfo.InvariantCulture, DateTimeStyles.None, out var parsedAt) |
| 1039 | if | 조건에 따라 분기합니다: if (state != "INITIALIZED" &#124;&#124; !DateTimeOffset.TryParseExact(initializedAtText, "O", CultureInfo.InvariantCulture, DateTimeStyles.None, out var parsedAt)) |
| 1041 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"Review Offset row {rowNo}: invalid MEASUREMENT_INITIALIZED_AT.") |
| 1041 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"Review Offset row {rowNo}: invalid MEASUREMENT_INITIALIZED_AT."); |
| 1042 | assignment | 값을 대상에 대입합니다: initializedAt = parsedAt |
| 1044 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_REVIEW_OFFSET_ROW(cellId, shotId, offsetX, offsetY) { IsDesignCoordinate = space == "DESIGN", IsMeasurementOffsetInitialized = state == "INITIALIZED", MeasurementInitializedAt = state == "INITIALIZED" ? initialize… |
| 1044 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_REVIEW_OFFSET_ROW(cellId, shotId, offsetX, offsetY) { IsDesignCoordinate = space == "DESIGN", IsMeasurementOffsetInitialized = state == "INITIALIZED", MeasurementInitializedAt = state == "INITIALIZED" ? initializedAt |
| 1046 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate = space == "DESIGN" |
| 1047 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized = state == "INITIALIZED" |
| 1048 | assignment | 값을 대상에 대입합니다: MeasurementInitializedAt = state == "INITIALIZED" ? initializedAt ?? savedAt : null |
| 1048 | conditional-expression | 조건에 따라 결과식을 선택합니다: state == "INITIALIZED" ? initializedAt ?? savedAt : null |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ToOffsetRow"]
 N0["L1018 if"]
 M -->|포함| N0
 N1["L1026 switch-expression"]
 M -->|포함| N1
 N2["L1027 if"]
 M -->|포함| N2
 N3["L1030 switch-expression"]
 M -->|포함| N3
 N4["L1031 if"]
 M -->|포함| N4
 N5["L1033 if"]
 M -->|포함| N5
 N6["L1037 if"]
 M -->|포함| N6
 N7["L1039 if"]
 N6 -->|포함| N7
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Number` · L1020–1022

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1020–1022](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L1020-L1022)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Number(System.ReadOnlySpan<char>, string) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| field | System.ReadOnlySpan<char> | None | False /  |
| name | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1023–1023](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L1023-L1023) | Number | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1024–1024](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L1024-L1024) | Number | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1020 | double.TryParse | resolved | bool double.TryParse(System.ReadOnlySpan<char>, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 1022 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 1022 | field.ToString | resolved · 동적 구현 선택 가능 | string System.ReadOnlySpan<char>.ToString() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1020 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(field, NumberStyles.Float, CultureInfo.InvariantCulture, out var value) |
| 1020 | conditional-expression | 조건에 따라 결과식을 선택합니다: double.TryParse(field, NumberStyles.Float, CultureInfo.InvariantCulture, out var value) ? value : throw new InvalidDataException($"{name} 값이 숫자가 아닙니다: '{field.ToString()}'.") |
| 1022 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException($"{name} 값이 숫자가 아닙니다: '{field.ToString()}'.") |
| 1022 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: field.ToString() |
| 1022 | throw | 예외를 발생/전달합니다: throw new InvalidDataException($"{name} 값이 숫자가 아닙니다: '{field.ToString()}'.") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ToCsvRow` · L1052–1064

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1052–1064](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L1052-L1064)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<string, string> Drilling.File.ReviewOffset.CReviewOffsetFile.ToCsvRow(Drilling.Common.Review.ST_REVIEW_OFFSET_ROW) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<string, string> |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| row | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1054 | new Dictionary<string, string> | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 1056 | row.CellId.ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 1058 | FormatDouble | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.FormatDouble(double) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1090 |
| 1059 | FormatDouble | resolved | string Drilling.File.ReviewOffset.CReviewOffsetFile.FormatDouble(double) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1090 |
| 1062 | .ToString | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1054 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, string>(StringComparer.OrdinalIgnoreCase) { ["CELLID"] = row.CellId.ToString(CultureInfo.InvariantCulture), ["SHOTID"] = row.ShotId, ["REVIEWOFFSETX"] = FormatDouble(row.ReviewOffsetX), ["REVIEWOFF… |
| 1054 | return | 호출자에게 값 또는 제어를 반환합니다: return new Dictionary<string, string>(StringComparer.OrdinalIgnoreCase) { ["CELLID"] = row.CellId.ToString(CultureInfo.InvariantCulture), ["SHOTID"] = row.ShotId, ["REVIEWOFFSETX"] = FormatDouble(row.ReviewOffsetX), ["REVIEWOFFSET |
| 1056 | assignment | 값을 대상에 대입합니다: ["CELLID"] = row.CellId.ToString(CultureInfo.InvariantCulture) |
| 1056 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.CellId.ToString(CultureInfo.InvariantCulture) |
| 1057 | assignment | 값을 대상에 대입합니다: ["SHOTID"] = row.ShotId |
| 1058 | assignment | 값을 대상에 대입합니다: ["REVIEWOFFSETX"] = FormatDouble(row.ReviewOffsetX) |
| 1058 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatDouble(row.ReviewOffsetX) |
| 1059 | assignment | 값을 대상에 대입합니다: ["REVIEWOFFSETY"] = FormatDouble(row.ReviewOffsetY) |
| 1059 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatDouble(row.ReviewOffsetY) |
| 1060 | assignment | 값을 대상에 대입합니다: ["COORDINATE_SPACE"] = row.IsDesignCoordinate ? "DESIGN" : "SCANNER" |
| 1060 | conditional-expression | 조건에 따라 결과식을 선택합니다: row.IsDesignCoordinate ? "DESIGN" : "SCANNER" |
| 1061 | assignment | 값을 대상에 대입합니다: ["MEASUREMENT_STATE"] = row.IsMeasurementOffsetInitialized ? "INITIALIZED" : "MEASURED" |
| 1061 | conditional-expression | 조건에 따라 결과식을 선택합니다: row.IsMeasurementOffsetInitialized ? "INITIALIZED" : "MEASURED" |
| 1062 | assignment | 값을 대상에 대입합니다: ["MEASUREMENT_INITIALIZED_AT"] = row.IsMeasurementOffsetInitialized ? row.MeasurementInitializedAt?.ToString("O", CultureInfo.InvariantCulture) ?? "" : "" |
| 1062 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString("O", CultureInfo.InvariantCulture) |
| 1062 | conditional-expression | 조건에 따라 결과식을 선택합니다: row.IsMeasurementOffsetInitialized ? row.MeasurementInitializedAt?.ToString("O", CultureInfo.InvariantCulture) ?? "" : "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryParseSavedAt` · L1066–1083

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1066–1083](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L1066-L1083)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.DateTimeOffset? Drilling.File.ReviewOffset.CReviewOffsetFile.TryParseSavedAt(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.DateTimeOffset? |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| fileName | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:415–415](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L415-L415) | TryParseSavedAt | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:954–954](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L954-L954) | TryParseSavedAt | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1068 | Path.GetFileNameWithoutExtension | resolved | string? System.IO.Path.GetFileNameWithoutExtension(string?) |
| 1070 | name.EndsWith | resolved | bool string.EndsWith(string, System.StringComparison) |
| 1075 | DateTimeOffset.TryParseExact | resolved | bool System.DateTimeOffset.TryParseExact(string?, string?, System.IFormatProvider?, System.Globalization.DateTimeStyles, out System.DateTimeOffset) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1068 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileNameWithoutExtension(fileName) |
| 1068 | local-declaration | 지역 변수를 선언합니다: var name = Path.GetFileNameWithoutExtension(fileName); |
| 1068 | variable-initializer | 변수의 초기값을 지정합니다: name = Path.GetFileNameWithoutExtension(fileName) |
| 1069 | local-declaration | 지역 변수를 선언합니다: var marker = "_reviewoffset"; |
| 1069 | variable-initializer | 변수의 초기값을 지정합니다: marker = "_reviewoffset" |
| 1070 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: name.EndsWith(marker, StringComparison.OrdinalIgnoreCase) |
| 1070 | if | 조건에 따라 분기합니다: if (name.EndsWith(marker, StringComparison.OrdinalIgnoreCase)) |
| 1072 | assignment | 값을 대상에 대입합니다: name = name[..^marker.Length] |
| 1075 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.TryParseExact( name, "yyyyMMdd_HHmmss_fff", CultureInfo.InvariantCulture, DateTimeStyles.AssumeLocal, out var savedAt) |
| 1075 | conditional-expression | 조건에 따라 결과식을 선택합니다: DateTimeOffset.TryParseExact( name, "yyyyMMdd_HHmmss_fff", CultureInfo.InvariantCulture, DateTimeStyles.AssumeLocal, out var savedAt) ? savedAt : null |
| 1075 | return | 호출자에게 값 또는 제어를 반환합니다: return DateTimeOffset.TryParseExact( name, "yyyyMMdd_HHmmss_fff", CultureInfo.InvariantCulture, DateTimeStyles.AssumeLocal, out var savedAt) ? savedAt : null; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryParseSavedAt"]
 N0["L1070 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NormalizeRecipeId` · L1085–1088

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1085–1088](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L1085-L1088)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.ReviewOffset.CReviewOffsetFile.NormalizeRecipeId(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:83–83](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L83-L83) | NormalizeRecipeId | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:133–133](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L133-L133) | NormalizeRecipeId | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:399–399](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L399-L399) | NormalizeRecipeId | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:464–464](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L464-L464) | NormalizeRecipeId | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:909–909](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L909-L909) | NormalizeRecipeId | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1087 | CRecipeId.FromName | resolved | string Drilling.Common.Recipe.CRecipeId.FromName(string?) · Drilling.Common/Recipe/CRecipeId.cs:6 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1087 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeId.FromName(value) |
| 1087 | return | 호출자에게 값 또는 제어를 반환합니다: return CRecipeId.FromName(value); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FormatDouble` · L1090–1093

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1090–1093](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L1090-L1093)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.ReviewOffset.CReviewOffsetFile.FormatDouble(double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:639–639](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L639-L639) | FormatDouble | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1058–1058](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L1058-L1058) | FormatDouble | False |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1059–1059](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L1059-L1059) | FormatDouble | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1092 | value.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1092 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.ToString("0.000000", CultureInfo.InvariantCulture) |
| 1092 | return | 호출자에게 값 또는 제어를 반환합니다: return value.ToString("0.000000", CultureInfo.InvariantCulture); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SanitizeFileName` · L1095–1103

[Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1095–1103](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L1095-L1103)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.File.ReviewOffset.CReviewOffsetFile.SanitizeFileName(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.File/ReviewOffset/CReviewOffsetFile.cs:238:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:998–998](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L998-L998) | SanitizeFileName | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 1097 | Path.GetInvalidFileNameChars | resolved | char[] System.IO.Path.GetInvalidFileNameChars() |
| 1098 | new string | resolved | string.String(char[]?) |
| 1098 | value .Select(character => invalidChars.Contains(character) ? '_' : character) .ToArray | resolved | char[] System.Collections.Generic.IEnumerable<char>.ToArray<char>() |
| 1098 | value .Select | resolved | System.Collections.Generic.IEnumerable<char> System.Collections.Generic.IEnumerable<char>.Select<char, char>(System.Func<char, char>) |
| 1099 | invalidChars.Contains | resolved | bool System.ReadOnlySpan<char>.Contains<char>(char) |
| 1102 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 1097 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetInvalidFileNameChars() |
| 1097 | local-declaration | 지역 변수를 선언합니다: var invalidChars = Path.GetInvalidFileNameChars(); |
| 1097 | variable-initializer | 변수의 초기값을 지정합니다: invalidChars = Path.GetInvalidFileNameChars() |
| 1098 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value .Select(character => invalidChars.Contains(character) ? '_' : character) |
| 1098 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new string(value .Select(character => invalidChars.Contains(character) ? '_' : character) .ToArray()) |
| 1098 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value .Select(character => invalidChars.Contains(character) ? '_' : character) .ToArray() |
| 1098 | local-declaration | 지역 변수를 선언합니다: var sanitized = new string(value .Select(character => invalidChars.Contains(character) ? '_' : character) .ToArray()); |
| 1098 | variable-initializer | 변수의 초기값을 지정합니다: sanitized = new string(value .Select(character => invalidChars.Contains(character) ? '_' : character) .ToArray()) |
| 1099 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: invalidChars.Contains(character) |
| 1099 | conditional-expression | 조건에 따라 결과식을 선택합니다: invalidChars.Contains(character) ? '_' : character |
| 1102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(sanitized) |
| 1102 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(sanitized) ? "UNLINKED" : sanitized |
| 1102 | return | 호출자에게 값 또는 제어를 반환합니다: return string.IsNullOrWhiteSpace(sanitized) ? "UNLINKED" : sanitized; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.File/ReviewOffset/CReviewOffsetFile.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
